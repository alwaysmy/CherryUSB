# 给 Gemini 的对抗审查请求：v2 补丁集的 DWC2 错误路径缺陷

> 2026-12-07。基于 `private/fix/spec-audit-v2`（`6c32a253`）。
> 请**先反驳**，再决定是否接受。

## 一、我声称的缺陷

`port/dwc2/usb_hc_dwc2.c` 里 0004 补丁新增的两条 `dma_buf == NULL` 错误路径：

```c
/* dwc2_control_urb_init(), INDATA 分支 */
if (datalen > 0 && dma_buf == NULL) {
    urb->errorcode = -USB_ERR_NOMEM;
    dwc2_chan_free(chan);     /* ← A */
    dwc2_urb_waitup(urb);     /* ← B */
    return;
}

/* dwc2_bulk_intr_urb_init() */
if ((urb->ep->bEndpointAddress & 0x80) && datalen > 0 && dma_buf == NULL) {
    urb->errorcode = -USB_ERR_NOMEM;
    dwc2_chan_free(chan);
    dwc2_urb_waitup(urb);
    return;
}
```

`dwc2_chan_free()` 的实现里：

```c
static void dwc2_chan_free(struct dwc2_chan *chan)
{
    ...
    if (chan->urb) {
        ...
        chan->urb->hcpriv = NULL;   /* ← 把 urb->hcpriv 清空 */
        chan->urb = NULL;
    }
    chan->inuse = false;
    ...
}
```

而 `dwc2_urb_waitup()` 的实现里：

```c
static inline void dwc2_urb_waitup(struct usbh_urb *urb)
{
    struct dwc2_chan *chan;
    chan = (struct dwc2_chan *)urb->hcpriv;   /* ← NULL */
    if (urb->timeout) {
        usb_osal_sem_give(chan->waitsem);     /* ← NULL 解引用 */
    } else {
        dwc2_chan_free(chan);
    }
    ...
}
```

所以 A 先执行会把 `hcpriv` 置 NULL，B 再执行就解引用 NULL。

**实证**：我用真实代码（不是推理）在 mingw 上编了一个探针，直接调用这两个函数：

```
[PROBE] before: hcpriv=0000000000412680
[PROBE] after chan_free: hcpriv=0000000000000000
Segmentation fault (EXIT=139)
```

## 二、可达性论证（请反驳）

我声称这条路径**不是理论上的**：

1. `CONFIG_USBHOST_DWC2_IN_BOUNCE_NUM` 默认 **4**（v2 从 2 提到 4）。
2. `dwc2_in_bounce_prepare()` 在 `xferlen <= 512` 且 4 个槽位全被占用时，
   走到底部 `return NULL;`。
3. 也就是说：**只要并发有 4 路小包 IN 正在传输**，第 5 路就会拿到 NULL。

我构造的并发场景：hub 中断 IN（1B）+ CDC-ECM 通知 IN（16B）+ MSC CSW（13B）+ 串口中断 IN（16B）
= 4 路占满，此时再插一个 MSC 设备读 CSW 就崩。

**实证**：

```
[PROBE A] pool=0x0F 64B IN -> dma=NULL => error path taken (xferlen=512)
```

请反驳：
- 这个 4 路并发在真实枚举/传输时序下真的可能同时存在吗？
- `dwc2_chan_free` 的调用时机是否可能让我误判（比如实际不会两个都调）？

## 三、我认为的正确写法

**只调 `dwc2_urb_waitup(urb)`**，删掉 `dwc2_chan_free(chan)`：

- `timeout == 0` 时，`urb_waitup` 内部会调 `dwc2_chan_free(chan)`；
- `timeout > 0` 时，`urb_waitup` 做 `sem_give`，由 `usbh_submit_urb` 在 `sem_take` 返回后
  统一 `dwc2_chan_free(chan)`（那里有注释 "we can free chan when waitsem is done"）。

这与 IRQ 路径（`dwc2_inchan_irq_handler` 等）的写法一致——它们都只调 `urb_waitup`。

**实证**：删掉那行后，探针不再崩，30 项测试仍全过：

```
[PROBE FIXED] survived; chan->urb=(nil) inuse=0
EP0 10/10, enum 5/5, MSC 7/7, DFU/MSC/DWC2 8/8
```

## 四、请补充测试模型

现有 30 项测试**没有覆盖这条错误路径**——因为测试都是直接调
`dwc2_in_bounce_prepare()` 检查返回值，从没走到 `dwc2_control_urb_init` /
`dwc2_bulk_intr_urb_init` 里那个 `if (dma_buf == NULL)` 分支。

请指正：应该怎么补一条**能在未修复代码上失败**的用例？我的想法是：

```c
/* 占满 4 个 bounce 槽，然后调用 bulk init，断言不崩溃且 errorcode == -USB_ERR_NOMEM */
g_dwc2_hcd[0].bounce_inuse_mask = 0x0F;
dwc2_bulk_intr_urb_init(&bus, chidx, &urb, small_buf, 64);
CHECK(urb.errorcode == -USB_ERR_NOMEM, ...);
```

但这需要 mock 掉 `dwc2_chan_init`/`dwc2_chan_transfer`（会访问寄存器）。
你觉得是加 mock 更好，还是把错误处理逻辑抽成一个可单测的小函数更好？

## 五、另一个次要问题

0004 的前置契约会误伤 HID report descriptor：

```c
setup->wLength = buflen;  /* usbh_hid_get_report_descriptor */
```

若 `buflen` 落在 (512, 非 64 倍数]，比如 600，`usbh_submit_urb` 的前置检查返回
`-USB_ERR_INVAL`，`lshid` 命令用不了。

请判断：
- 这是可接受副作用（`lshid` 只是调试命令），还是应该扩 bounce 池 / 在 HID 层做长度对齐？
- 文档里是否需要显式列出"IN 请求长度必须 MPS 倍数或 ≤ bounce"这条契约？
