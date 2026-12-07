# USB 规范合规审查台账

- 审查基线：CherryUSB fork `master` = `5bd4b38`
- 审查日期：2026-11-30
- 审查方式：以 USB-IF 规范原文为唯一依据，逐条对照代码；每条结论附**章节号 + 原文摘句 + PDF 页码 + 代码位置**。
- 与 `docs/REVIEW.md` 的分工：REVIEW.md 记录**健壮性/安全**问题（越界、竞态、泄漏）；本文件记录**违反规范 MUST/SHALL/SHOULD** 的行为。同一处代码可能两边都有编号，文中交叉引用。
- 页码约定：USB 2.0 规范 `usb_20.pdf` 的 pdf 物理页 = 印刷页 + 28（例：§9.4.1 印刷 252 → pdf p.280）。其余规范页码为各自 PDF 物理页。

## 规范原件（本地）

| 规范 | 文件 | 抽取文本 |
|---|---|---|
| USB 2.0（含第 9 章设备框架、第 11 章 Hub） | `Z:/MyEBooksDocs/.../usb_20_20211008/usb_20.pdf` | `_spec_text/usb20.txt` |
| HID 1.11 | usb.org `hid1_11.pdf` | `_spec_text/hid11.txt` |
| MSC Bulk-Only Transport 1.0 | usb.org `usbmassbulk_10.pdf` | `_spec_text/usbmassbulk.txt` |
| CDC 1.2（CDC120） | usb.org CDC 1.2 包 | `_spec_text/cdc120.txt` |
| CDC ECM 1.2（ECM120） | 同上 | `_spec_text/ecm120.txt` |
| DFU 1.1 | usb.org `DFU_1.1.pdf` | `_spec_text/dfu11.txt` |
| UAC 1.0 | `.../USB/UAC/audio10.pdf` | `_spec_text/uac1.txt` |
| UAC 2.0 | `.../USB/UAC/Audio20 final.pdf` | `_spec_text/uac2.txt` |
| USBTMC 1.00 / USB488 1.00 | USBTMC 工程 docs | `_spec_text/usbtmc.txt`、`usb488.txt` |

> NCM 1.0 与 UVC 1.5 原文未获取，相关条目明确标“知识库条款，未本地核对”，不编造页码。

## 严重度

| 级别 | 定义 |
|---|---|
| P1 | 违反 MUST 且会破坏互操作（枚举失败、管道挂死、数据错误） |
| P2 | 违反 MUST，但主流主机通常容忍；合规测试必失败 |
| P3 | 违反 SHOULD，或仅在特定描述符/配置下成立的边缘项 |

## 汇总

| 域 | P0/P1 | P2 | P3 | 说明 |
|---|---|---|---|---|
| 设备框架（USB 2.0 第 9 章） | 1 | 11 | 12 | 标准请求/描述符/设备状态 |
| 协议与电气（第 5/7/8 章） | 2（其中 USB20-01 建议 P0） | 7 | 若干 | 控制传输/翻转/ZLP/挂起恢复；与 CH9 同根因的 4 条已合并 |
| 主机与 Hub（第 9 章主机职责 + 第 11 章） | 0（另附录 2 条内存安全：P0/P1） | 8 | 若干 | 枚举/Hub 端口状态机/split；主机时序与枚举顺序合规 |
| 类规范（HID/MSC/CDC/UAC/UVC/DFU） | 3 | 17 | — | 类请求与数据结构 |

## 补丁集状态（2026-12-07）

本轮 P0/P1 的 6 项修复已产出为原子补丁集，位于 **`private/fix/spec-audit-v2`**
（`patches/spec-audit-v2/0001..0006`），配套 `tests/host_spec_audit/` 32 项主机侧 ASan/UBSan 用例。

| 条目 | 补丁 | PC 单测 | 板测 | 结论 |
|---|---|---|---|---|
| USB20-01 | 0001 | 10/10 | 待 CH32V307 + GD32F350 | `verify` |
| EP0-08 / EP0-04 | 0001 | 同上 | 待 | `verify` |
| USB20-03 | 0001 | 同上 | 待 | `verify` |
| CH9-01 / USB20-02 | 0001 | 同上 | 待（MPS=8 用例在 GD32 dwc2 端口） | `verify` |
| SEC-HOST-01 | 0002 | 5/5 | **推迟（无主机板）** | `verify` |
| CLS-MSC-01 | 0003 | 7/7 | **推迟** | `verify` |
| HOST-SEC-02 | 0004 | 10/10 | **推迟（需 D-Cache 平台）** | `verify` |
| CLS-DFU-01 | 0005 | 2/2 | 待 CH32V307 + GD32F350 | `verify` |
| CLS-09/10/11/12 | 0006 | 2/2 | 待 | `verify` |

**本地独立复核（2026-12-07）**：32/32 通过；新增的 2 条 bounce 池耗尽用例在未修复代码上
**确实段错误**（非假测试）；补丁应用后 10 个改动文件交叉编译通过。

**已发现并已由上游修正的实现缺陷**（记录备查）：0004 首版在 `dma_buf == NULL` 错误路径
写成 `dwc2_chan_free(chan); dwc2_urb_waitup(urb);`，前者把 `urb->hcpriv` 置 NULL、后者再解引用
→ 必崩。已在 `82083cb8` 修正（删多余 `chan_free`，并把 bounce 分配前移到 `chan_init` 之前）。

**主机侧补丁（0002/0003/0004/0006-host）本轮无板验证**，按用户决定推迟；合入 master 前需至少
完成 D-Cache 平台的 H-15 用例。

---

# 一、设备框架（USB 2.0 第 9 章）

## P1

### CH9-01 EP0 的 ZLP 判定使用硬编码 64，而不是实际 `bMaxPacketSize0`
- **代码**：`core/usbd_core.c:1090-1098`；常量 `common/usb_def.h:35` `#define USB_CTRL_EP_MPS 64`
```c
if ((setup->wLength > g_usbd_core[busid].ep0_data_buf_len) &&
    (!(g_usbd_core[busid].ep0_data_buf_len % USB_CTRL_EP_MPS))) {
    g_usbd_core[busid].zlp_flag = true;
}
```
- **规范**：§5.5.3《Control Transfer Packet Size Constraints》pdf p.67 —— “The allowable maximum control transfer data payload sizes for full-speed devices is 8, 16, 32, or 64 bytes; for high-speed devices, it is 64 bytes…”。§9.4.3 pdf p.281 —— “If the descriptor is shorter than the wLength field, the device indicates the end of the control transfer by sending a short packet when further data is requested.”
- **违规**：EP0 的最大包长是设备描述符 `bMaxPacketSize0`（FS 可为 8/16/32/64），核心从未保存该值。FS 设备取 8/16/32 且返回长度为其整数倍但不是 64 的倍数时（如 MPS=8、字符串描述符 24 字节、主机请求 255 字节），不补 ZLP，主机永远等不到短包 → 控制传输超时。
- **影响**：枚举/字符串读取挂死（主机 5 s 超时）。默认模板 `bMaxPacketSize0=0x40` 不触发，属潜伏缺陷。
- **修改**：
  1. `struct usbd_core_priv` 增加 `uint8_t ep0_mps`，在 `usbd_event_reset_handler()` 中从 `bMaxPacketSize0` 记录并做 8/16/32/64 白名单校验（见 CH9-14）；
  2. ZLP 判定改用 `ep0_mps`：

```c
if ((setup->wLength > g_usbd_core[busid].ep0_data_buf_len) &&
    g_usbd_core[busid].ep0_mps &&
    ((g_usbd_core[busid].ep0_data_buf_len % g_usbd_core[busid].ep0_mps) == 0)) {
    g_usbd_core[busid].zlp_flag = true;
}
```
- **复核**：已核对代码与规范原文，确定。

## P2（16 条 → 摘要）

| 编号 | 代码 | 规范依据 | 违规与修法 |
|---|---|---|---|
| CH9-02 | `usbd_core.c:990-996` | §9.4.5 p.283 “The Remote Wakeup field … is reset to zero when the device is reset.” | 总线复位不清 `remote_wakeup_enabled`（也不清 `intf_altsetting[]`/`is_suspend`），GET_STATUS D1 残留旧值；修：reset handler 中清零 |
| CH9-03 | `usbd_core.c:498-514` | §9.4.9 p.286 “feature that cannot be set … causes a STALL” | `bmAttributes.D5=0`（不支持远端唤醒）仍接受 SET_FEATURE(DEVICE_REMOTE_WAKEUP)；修：先查 `remote_wakeup_support`（需提前解析，目前只在取配置描述符后赋值） |
| CH9-04 | 同上 | §9.4.9 p.286 + §9.2.7 p.275 | device 接收者收到未定义选择符（0、3…）静默 ACK；修：白名单 + `return false` |
| CH9-05 | `usbd_core.c:508-512`、`1154-1159` | §9.4.9 p.286 “must support TEST_MODE”（HS）、“invalid test selector → request error”、“lower byte of wIndex must be zero”、“must not happen until after status stage”；§9.4.1 p.280 “Test_Mode … cannot be cleared” | ①默认编译掉 `CONFIG_USBDEV_TEST_MODE` 仍 ACK（HS 违反 MUST）；②不校验 selector（普通设备只接受 1..4；5 = Test_Force_Enable 仅 Hub 下行口，0 与 6..3F 保留；厂商自定义 0xC0..0xFF 不支持则 STALL）与 wIndex 低字节；③`CLEAR_FEATURE(TEST_MODE)` 会置 `test_req`（公然进入测试模式）。执行时机本身合规；修：默认 HS 打开 + 校验 + 仅 SET 分支接受 |
| CH9-06 | `usbd_core.c:678-722` | §9.4.5 p.283 / §9.4.1 p.280 / §9.4.9 p.287 “endpoint that does not exist → Request Error” | 端点接收者三条请求不校验端点存在性；ch32fs/ch58x 的 `USB_GET_*_CTRL(ep_idx)` 为无界指针运算（`wIndex=0x7F` → 偏移 508 字节寄存器写）。修：核心维护有效端点位图，入口拒绝不存在端点 |
| CH9-07 | `usbd_core.c:680-699` + `port/ch32/ch32fs:170-173`、`ch58x:330-335` | §9.4.5 Figure 9-6 p.284 “If the endpoint is currently halted, then the Halt feature is set to one. Otherwise … zero.” | `uint8_t stalled;` 未初始化，端口 `usbd_ep_is_stalled()` 不写 `*stalled` 且返回值被丢弃 → D0 随机。修：`stalled=0` + 检查返回值 + 修两个端口实现 |
| CH9-08 | `usbd_core.c:592-596`、`649-658` | §9.4.4 p.282 / §9.4.5 p.283 / §9.4.10 p.287 | 接口不存在时 GET_STATUS/GET_INTERFACE 回 0/旧值而不是 Request Error；`intf_num` 越界即 REVIEW.md CORE-02。修：入口校验接口号 |
| CH9-09 | `usbd_core.c:654-658` | §9.4.10 p.287 “If the interface or the alternate setting does not exist … Request Error” | 先写 `intf_altsetting[]` 再调用 `usbd_set_interface()` 且丢弃返回值 → 永不 STALL，STALL 后状态已被污染。修：先校验 alt 存在，成功后再写数组 |
| CH9-10 | `usbd_core.c:535-549`、`990-996` | §9.2.3 p.273 “The default setting when a device is initially configured is alternate setting zero.”；§9.1.1.5 p.271 | SET_CONFIGURATION/复位都不清 `intf_altsetting[]`，GET_INTERFACE 报陈旧 alt。修：两处 `memset` |
| CH9-11 | `usbd_core.c:437-447` | §9.1.1.5 p.271 “Configuring a device or changing an alternate setting causes all of the status and configuration values associated with endpoints … to be set to their default values.”；§9.4.10 p.287 | alt=0 只关端点不重开 alt0 端点（仅适配“alt0 无端点”的 UAC/UVC 模型）；alt≠0 只开新端点不关旧 alt 独有端点。修：两遍扫描（先关该接口全部端点，再按目标 alt 打开） |
| CH9-13 | `usbd_core.c:202-216` | §9.4.3 p.281 “descriptor index … 0 to one less than the number of descriptors”；p.282 “does not support a requested descriptor → Request Error” | Get Descriptor(Configuration) 完全忽略 wValue 低字节，index=1..255 都返回配置 0 → 多配置设备第二配置不可用、SET_CONFIGURATION(2) 必 STALL。修：按 index 遍历配置链，越界 STALL |

## P3（摘要）

| 编号 | 问题 | 依据/修法 |
|---|---|---|
| CH9-12 | `usbd_set_interface()` 无“该 alt 是否存在”正向判据，零端点控制接口返回 false；当前返回值被丢弃，修 CH9-09 后会误 STALL | §9.4.10 p.287；返回值改三态（找到接口描述符=有效，与端点操作结果解耦） |
| CH9-14 | 复位时速度置 `USB_SPEED_UNKNOWN` 再取设备描述符，HS 下 EP0 包长可能非 64 | §9.6.1 p.289 “If the device is operating at high-speed, bMaxPacketSize0 must be 64”；改用 `usbd_get_port_speed()` 并校验白名单 |
| CH9-15 | GET_DESCRIPTOR(Device) 不要求 index=0 | §9.4.3 p.281 “For other standard descriptors … a descriptor index of zero must be used.” |
| CH9-16 | 字符串超 `CONFIG_USBDEV_REQUEST_BUFFER_LEN` 时整体 STALL，即使主机只读前 2 字节 | §9.4.3 p.281 “If the descriptor is longer than wLength, only the initial bytes … are returned.”；按 wLength 截断 |
| CH9-17 | 字符串描述符忽略 wIndex 的 LANGID | §9.6.7 p.301；单语言合规，多语言不支持 |
| CH9-18 | SET_ADDRESS 在 SETUP 阶段调用端口，规范要求 status stage 完成后生效 | §9.4.6 p.284；建议核心引入 pending address，在 IN_STATUS 完成时提交（dwc2 等直接写 DAD 的端口是否真破坏时序待板测） |
| CH9-19 | SET_CONFIGURATION(0) 不关非 EP0 端点、不清 alt/状态 | §9.4.7 p.285 + §9.1.1.5 p.271；置 0 分支遍历端点 close |
| CH9-20 | SET_CONFIGURATION/SET_INTERFACE 后 Halt 清零依赖端口副作用；dwc2 `ep_open` 用 `\|=` 不清 STALL 位 | §9.4.5 p.284 “The Halt feature is reset to zero after either a SetConfiguration() or SetInterface()”；端口 open 时显式清 STALL |
| CH9-21 | OUT 数据阶段超缓冲时 STALL 打在 IN 方向，主机只看到 NAK 而非 STALL | §9.2.7 p.275 “preferred that the STALL PID be returned at the next Data stage”；改 stall OUT 或先读完丢弃 |
| CH9-22 | SYNCH_FRAME 无实现钩子 | §9.4.11 p.288（条件性要求）；可转发给类 `class_endpoint_handler` |
| CH9-23 | 描述符宏不强制配置描述符 bmAttributes D7=1；`CONFIG_USBDEV_DESC_CHECK` 全库未实现 | §9.6.3 p.294 “D7 … must be set to one”；宏内 `\| 0x80` 或补校验 |
| CH9-24 | 地址为 0 时不上报挂起事件 | §9.1.1.6 p.271 “All devices must suspend … whether they have been assigned a non-default address or are configured.” |
| 补充（本次复核） | `usbd_get_descriptor()` 对 bcdUSB<0x0200 的设备仍返回 Other Speed 描述符 | §9.2.6.6 p.275 “A device with descriptor version numbers less than 0200H should cause a Request Error response if it receives these other_speed requests.”；应在 `usbd_get_descriptor()` 的 OTHER_SPEED 分支检查设备描述符 `bcdUSB` |

### 复核结论更正（相对初始审查报告）

- **CH9-11/19/22 的“违规”强度**：规范对 SET_CONFIGURATION(0) 未写显式 “shall disable endpoints”，CH9-19 属由 Address 状态语义推导，保留 P3。
- **CH9-06 的“端点存在性”**：`wIndex` 高低字节规则确实要求拒绝不存在端点；同时构成端口越界写（安全面见 REVIEW.md CORE-02 同族）。

---

# 二、类规范

## P1

### CLS-MSC-01 主机 MSC 无 Reset Recovery，一次 Phase Error 后设备永久不可用
- **代码**：`class/msc/usbh_msc.c:140-192`（数据阶段/CSW 出错直接 `goto __err_exit`，无 BOT Reset Recovery）
- **规范**：MSC BOT 1.0 §5.3.3.1 p.16 —— “The host shall perform a Reset Recovery when Phase Error status is returned in the CSW.”；§5.3.4 p.16 —— “For Reset Recovery the host shall issue in the following order: (a) a Bulk-Only Mass Storage Reset (b) a Clear Feature HALT to the Bulk-In endpoint (c) a Clear Feature HALT to the Bulk-Out endpoint”；§6.5 p.18 —— “If the host receives a CSW which is not valid, then the host shall perform a Reset Recovery.”
- **影响**：U 盘/读卡器在错误后进入 Phase Error，主机不做恢复 → 后续所有 SCSI 命令失败，只能重新插拔。
- **修改（已按 BOT 流程图拆分）**：
- **数据阶段 STALL**：只对 STALL 的 Bulk 管道 `ClearFeature(ENDPOINT_HALT)`，然后继续尝试读 CSW（BOT §5.3.3 p.15 流程图："Attempt to read CSW from Bulk-In endpoint → Clear the STALL condition"）；不得直接 Reset Recovery，否则会打断对不支持 SCSI 命令的合法 STALL 应答。
- **CSW 无效/签名或长度错误/bStatus=2（Phase Error）**：执行 §5.3.4 三步 Reset Recovery（Bulk-Only Reset → ClearFeature HALT Bulk-In → ClearFeature HALT Bulk-Out）→ 重新 arm CBW。

### CLS-UVC-01（P2，按产品裁剪）SET_CUR(PROBE/COMMIT) 不保存协商参数
- **代码**：`class/video/usbd_video.c:561-566`、`592-597`（`memcpy` 被注释掉）
```c
case VIDEO_REQUEST_SET_CUR:
    //memcpy((uint8_t *)&g_usbd_video[busid].probe, *data, sizeof(...));
    break;
```
- **规范**（知识库条款，未本地核对原文）：UVC 1.5 §4.3.1.1 —— 主机通过 SET_CUR(PROBE) 协商后以 GET_CUR 读回，设备必须保存并在 COMMIT 中使用协商值。
- **影响（外部复审修正）**：若设备只支持单一固定格式/帧率，回固件默认值可被主机接受；只有多格式/多分辨率切换时不保存才构成真故障。
- **修改**：先按 UVC 版本校验 `wLength`（1.0/1.1 Probe = 26 字节，1.5 = 48 字节；本栈结构体随 `USB_DEVICE_VIDEO_CLASS_VERSION_1_5` 扩展），只接受设备允许的字段并钳位 `dwMaxPayloadTransferSize` 等；非法长度 STALL。**不要直接取消注释盲拷 `sizeof(struct)`**。

### CLS-DFU-01 `dfuUPLOAD-IDLE` 漏写 `*len`，末块回送 EP0 残留数据
- **代码**：`class/dfu/usbd_dfu.c:212-227`
```c
uint16_t actual_length;
if (usbd_dfu_read(..., &actual_length) < 0) { ... }
else {
    if (actual_length < setup->wLength) {
        usbd_dfu_end_load();
        g_usbd_dfu.dfu_state = DFU_STATE_DFU_IDLE;
    } else { ... }
}   /* ← *len 从未赋值 */
```
- **规范**：DFU 1.1 §6.2（知识库 + 本地 §5.1 已核）—— 设备只能返回实际读取的字节数；短块用于标识传输结束。
- **影响**：最后一块（实际长度 < wLength）仍按 wLength 发送，把 EP0 缓冲区残留数据（上一次请求内容）当固件数据回给主机 → 升级镜像损坏/校验失败，且泄露残留内容。
- **修改**：`*len = actual_length;`（两个分支都要设），并把剩余字节清零非必需。

## P2（摘要，均已核对代码）

| 编号 | 代码 | 依据 | 违规/修法 |
|---|---|---|---|
| CLS-HID-01 | `usbd_hid.c:34-37/87-93` | HID 1.11 §7.2.4 p.62 “Set_Idle … silences a particular report … until a new event occurs or the specified amount of time passes.” | 类驱动 ACK SET_IDLE 但默认 weak 实现为空、不抑制上报；修：默认实现记录 idle 并在中断 IN 发送路径按 idle 间隔抑制，或明确文档要求应用覆盖（键盘类合规测试 Required） |
| CLS-HID-02 | `usbd_hid.c:18-21/77-85` | HID 1.11 §7.2 与 Appendix G（未实现请求应 STALL） | `usbd_hid_get_report` 等 weak 默认返回 0 字节成功，主机得到“成功但空数据”；Output 报告 ACK 后丢弃；修：默认返回 -1 让核心 STALL，由应用按需覆盖 |
| CLS-MSC-02 | `usbd_msc.c:468/492/521/554/622/651` | BOT §6.2.2 p.17（bLUN 必须 < 逻辑单元数） | 从不校验 `cbw.bLUN`，直接索引 `scsi_blk_nbr[]/scsi_blk_size[]`（默认 1 项）→ 越界读、块大小 0 时除零；修：CBWDecode 入口校验 bLUN ≤ max_lun，否则 Phase Error + STALL |
| CLS-MSC-03 | `usbd_msc.c:69-83` | BOT §3.1 p.7 “shall ready the device for the next CBW” | Bulk-Only Reset 只置 `stage=MSC_READ_CBW`，不中止在途传输/不重挂 CBW 读；修：复位时清 pending 状态并重新 `usbd_ep_start_read(CBW)` |
| CLS-MSC-04 | `usbh_msc.c:177-186` | BOT §6.3.1 p.17 | 主机不校验 `dCSWTag == dCBWTag`；CBW 的 dTag 恒为 0（应递增）；修：递增 tag 并校验回显，不匹配按无效 CSW 处理（触发 Reset Recovery） |
| CLS-MSC-05 | `usbh_msc.c:168-173` | BOT §6.3.1 p.17（CSW 固定 13 字节） | 不校验 CSW 实际长度=13；修：`nbytes == 13` 检查 |
| CLS-MSC-06 | `usbh_msc.c:147-165` | BOT §5.3.3 Figure 2 p.15-16 | 数据阶段 STALL 后不回读 CSW；修：STALL 后仍尝试读取 CSW 判断 Phase Error，再 Reset Recovery |
| CLS-CDC-01 | `usbd_cdc_acm.c:42/47-48` | CDC/PSTN 1.2 §6.3.13（SET_LINE_CODING wLength=7） | 不校验 `wLength==7`；`bParityType/bCharFormat` 未钳制就当日志数组下标（DEBUG 构建越界读）；修：长度校验 + 下标钳制 |
| CLS-CDC-02 | `usbd_cdc_ecm.c:267-283/158-170` | CDC 1.2 p.33 “the device must send a ConnectionSpeedChange notification immediately after every NetworkConnection notification is sent” | 断开（NetworkConnection=false）后不补发 ConnectionSpeedChange；修：断开路径也排队速度通知（速度可填 0） |
| CLS-CDC-03 | `usbh_cdc_ncm.c:302-328` | NCM 1.0（知识库，未本地核对） | `wNdpIndex/wLength/wDatagramIndex/wDatagramLength` 无边界校验，`wLength<8` 死循环、越界读；修：全部相对 `g_cdc_ncm_rx_length` 校验（详见 REVIEW.md CLS-01） |
| CLS-CDC-04 | `usbh_cdc_ncm.c:343-382` | 同上 | TX 不校验 buflen，NDP 头越界写；修：入口长度校验 |
| CLS-UAC-01 | `usbd_audio.c:261-264` | UAC1 §5.2.1 p.65 “If an audio function does not support a certain request, it must … stalling”；p.66 “unknown or non-Entity ID … must indicate a stall.” | 未知 descriptor subtype（如 extension unit）落到 `default: break; return 0` → ACK 且按 wLength 回未初始化数据；修：unknown subtype/selector 一律 `return -1` |
| CLS-UAC-02 | `usbd_audio.c:231-242` | UAC2 §5.2.1.1（知识库） | Clock Source GET_RANGE 时 `sampling_freq_table` 可能为 NULL（weak 默认不赋值）直接解引用；修：判空返回 -1，并校验 `12*num+2 ≤` EP0 缓冲 |
| CLS-UVC-02 | `usbd_video.c:578-581/609-612` | UVC 1.5 §4.3.1.3（知识库） | GET_LEN 只回 1 字节（应 2 字节小端）；修：写 2 字节、`*len=2` |
| CLS-UVC-03 | `usbd_video.c:37-66/76-88` | UVC 1.5 §4.3（知识库） | 未实现 selector/entity 返回成功 + 垃圾数据；修：未识别 `return -1` 走 STALL |
| CLS-UVC-04 | `usbd_video.c:653-662` | UVC 1.5（知识库） | 用 `intf_num==0/1` 区分 VC/VS，复合设备下请求错位；修：按描述符解析出的接口类型分发 |
| CLS-DFU-02 | `usb_dfu.h:134` + `usbd_dfu.c:38-39` | DFU 1.1 §5.1 p.17 “When bit 3 in bmAttributes (bitWillDetach) is set the device will generate a detach-attach sequence …” | 声明 bitWillDetach=1 但 DFU_DETACH 不断开/复位；修：要么实现 detach-attach，要么把该位清 0 |

---

# 三、协议与电气（USB 2.0 第 5/7/8 章）

## P0/P1

### USB20-01（建议按 P0 处理）EP0 OUT 超长数据包使 `residue` 无符号下溢，可被恶意主机驱动无限 DMA 写入
- **代码**：`core/usbd_core.c:1176-1197`（`usbd_event_ep0_out_complete_handler`）+ `port/ch32/ch32hs/usb_dc_usbhs.c:419-425`（ch32fs/ch58x 同型，EP0 OUT 分支同构）
```c
if (nbytes > 0) {
    g_usbd_core[busid].ep0_data_buf += nbytes;
    g_usbd_core[busid].ep0_data_buf_residue -= nbytes;   /* 无 nbytes <= residue 校验 */
    ...
    } else {
        usbd_ep_start_read(busid, USB_CONTROL_OUT_EP0,
                           g_usbd_core[busid].ep0_data_buf,
                           g_usbd_core[busid].ep0_data_buf_residue);   /* 下溢后变成巨大长度 */
    }
}
```
- **规范**：§5.5.3《Control Transfer Packet Size Constraints》pdf p.67 —— “If the endpoint receives a larger-than-expected data payload from the host, it halts the pipe.”；§8.5.3 pdf p.255 —— “If during a Data stage a command pipe is sent more data or is requested to return more data than was indicated in the Setup stage …, it should return STALL.”
- **违规链**：
  1. 控制 OUT 的 `wLength` 不是 EP0 MPS 整数倍时（如 wLength=8），核心按精确剩余长度 arm 读；
  2. EP0 硬件只认包边界、不认 `wLength`：主机发一个 64 字节 DATA 包（包本身合法，但超出 wLength）；
  3. 端口回调 `nbytes=64`，核心 `residue(8) -= 64` → `0xFFFFFFF8`；
  4. 核心用这个巨大长度重新 arm OUT，DMA 指针已前进 64 字节 → 主机可持续写入任意长度到 RAM（含函数指针/全局状态）。
- **影响**：恶意/异常主机可稳定造成任意地址写，属安全边界；正常主机不会发超长包，故日常不触发。
- **修改**（核心必须设防，不能只依赖主机合规）：
```c
if (nbytes > 0) {
    if (nbytes > g_usbd_core[busid].ep0_data_buf_residue) {
        /* §5.5.3: host sent more than expected -> stall OUT and reset state */
        g_usbd_core[busid].ep0_next_state = USBD_EP0_STATE_SETUP;
        usbd_ep_set_stall(busid, USB_CONTROL_OUT_EP0);
        return;
    }
    ...
}
```
  端口侧：EP0 OUT arm 时如硬件支持传输长度寄存器则写入剩余长度；不支持的端口（ch32hs）依赖核心钳制。
  **注意（复核补充）**：仅“事后钳制”不能阻止第一个超长包已经写入——硬件在核心看到 `nbytes` 之前就把最多 `MPS-1` 字节写进 `req_data`。若 `wLength` 接近缓冲末尾（如 505），首包即可越过 `req_data` 边界。因此还需：
  - 把 `req_data` 尺寸改为 `CONFIG_USBDEV_REQUEST_BUFFER_LEN + EP0_MPS`（留一个包的余量），或
  - 端口层提供真正的传输长度限制（ch32hs 的 EP0 无长度寄存器，只能靠缓冲余量）。
  两者至少做一项，否则只修下溢仍有一次性的越界写。
  **外部复审后推荐**：CH32 USBHS 这类 EP0 无长度寄存器的端口，用固定 64B 对齐的 `ep0_rx_bounce` 承接 DMA，ISR 先判 `nbytes > residue`，合法后再 `memcpy` 到 `ep0_data_buf`；控制传输不追求吞吐，64B 拷贝开销可忽略。
  另两点：① SETUP 入口先校验 `wLength <= sizeof(req_data)`，超长直接 STALL，绝不 arm RX；② 检出超长时同时 STALL `EP0_IN` 与 `EP0_OUT`（主机可能立刻转入 IN status，只 STALL OUT 会让它等不到 STALL）。

### USB20-03 IN 请求返回 0 字节且 wLength>0 时误置 `zlp_flag`，状态阶段永不武装
- **代码**：`core/usbd_core.c:1092-1094`（ZLP 判定）+ `1110-1158`（IN 完成处理）
```c
if ((setup->wLength > g_usbd_core[busid].ep0_data_buf_len) &&
    (!(g_usbd_core[busid].ep0_data_buf_len % USB_CTRL_EP_MPS))) {
    g_usbd_core[busid].zlp_flag = true;
}
```
- **规范**：§8.5.3《Control Transfers》pdf p.255-256 + §5.5.3 p.67 —— 数据阶段以短包/ZLP 结束，随后是反方向 status stage；device 不得在 status 之后再发数据包。
- **违规**：`ep0_data_buf_len == 0` 时 `0 % 64 == 0`，且 `wLength > 0`，误判为“需要补 ZLP”。实际流程：
  1. 首个 `start_write(NULL,0)` 是 **status stage**（IN 方向）；
  2. 完成后因 `zlp_flag` 又排一个 ZLP（第二个）；
  3. 主机拿到短包后转为 OUT status，不会再发 IN token → 第二个 ZLP 永不完成 → 负责 arm OUT status 的分支永不执行 → 主机 OUT status 一直 NAK 到超时。
- **触发**：任何 “wLength>0 且处理函数返回 0 字节” 的 IN 请求，例如 HID `GET_REPORT` 的 weak 默认实现返回 0、DFU UPLOAD 返回 0、未初始化响应队列的类请求。
- **修改**：ZLP 判定增加 `ep0_data_buf_len > 0`：
```c
if (g_usbd_core[busid].ep0_data_buf_len > 0 &&
    setup->wLength > g_usbd_core[busid].ep0_data_buf_len &&
    (g_usbd_core[busid].ep0_data_buf_len % ep0_mps) == 0) { ... }
```

## P2

| 编号 | 代码 | 依据 | 结论/修法 |
|---|---|---|---|
| USB20-02 | `usbd_core.c:1096` | §8.5.3.2 p.256 + §5.5.3 p.67 | 与 **CH9-01 同一根因**（硬编码 64），合并修复 |
| USB20-04 | `usbd_core.c:1032-1038` | §8.5.3 p.255、§8.5.3.4 p.256 “any IN or OUT” | 协议 STALL 只停 EP0 IN，EP0 OUT 仍 ACK/NAK；`wLength>缓冲` 的 OUT 请求只 STALL IN。修：按数据阶段方向 STALL 对应端点，统一 `usbd_ep_set_stall(OUT_EP0)` |
| USB20-05 | `usbd_core.c:998-1004` | §9.6.1 p.289 | 与 **CH9-14 同一根因**（UNKNOWN 速度取描述符），合并修复 |
| USB20-06 | `port/dwc2/usb_dc_dwc2.c:717-720/758-761` | §9.4.5 p.284 | 与 **CH9-20 同一根因**（dwc2 `ep_open` 只 `\|=` 不清 STALL），合并修复 |
| USB20-07 | `port/ch32/ch32hs/usb_dc_usbhs.c` ISR SETUP 分支 | §5.5.5 p.71 “A SETUP packet … aborts the current transfer” | 数据阶段中途收到新 SETUP 时，硬件把 SETUP 写到当前 `UEP0_DMA`（数据缓冲），ISR 仍用旧 `setup` 结构解析 → 未中止旧传输/重复执行旧请求。修：SETUP 分支先 `ep0_data_buf_residue=0`、`ep0_next_state=SETUP`、重建 `UEP0_DMA=&setup`，并丢弃旧传输；硬件写指针行为待板测（标“待核对”） |
| USB20-08 | `usbd_core.c:437-449` | §9.1.1.5 p.271、§9.4.10 p.287 | 与 **CH9-09/CH9-11 同一根因**（alt 处理与返回值），合并修复 |
| USB20-09 | `port/ch32/ch32hs:206-227` | §8.4.6.3 Table 8-6 p.237、§8.6.4 p.262 | `clear_stall` 同时清 AUTOTOG（本 fork PORT-09 修复后）而 OUT 侧无软件 toggle 记账；若硬件 AUTOTOG 行为与假设不符，ClearFeature(HALT) 后可能丢包或把重复包 NAK。**硬件语义待板测**，当前保留 PORT-09 写法（有 USBTMC 上板实证） |

## P3（摘要）

- SET_CONFIGURATION(0) 未禁用端点（同 CH9-19）、未知 SET_FEATURE 不回 STALL（同 CH9-04）、复位不清 remote wakeup/is_suspend（同 CH9-02）、Default 状态不报挂起（同 CH9-24）、EP0 Halt/不存在端点语义（同 CH9-06/CH9-07）。
- **重要更正（防止误报）**：§9.4.5 p.284 原文为 “regardless of whether an endpoint has the Halt feature set, a ClearFeature(ENDPOINT_HALT) request always results in the data toggle being reinitialized to DATA0.” —— **未 halt 的端点也复位 toggle 是规范要求**，CherryUSB 无条件 `clear_stall` 在这一层合规，不应作为缺陷上报。
- 章节编号更正：USB 2.0 正文是 8.5.4 中断 / 8.5.5 等时，不存在 8.5.6；7.1.6.2 是高速输入特性，终端匹配属板级/PHY 职责。

## 已核对合规项（协议层）

SETUP 恒 DATA0、数据阶段首包 DATA1、status 阶段 DATA1、wLength=0 无数据阶段、短包终止、ch32hs 的 SET_ADDRESS 延迟到 status 后生效、复位后可立即响应 SETUP、SET_CONFIGURATION 复位 toggle、主机侧枚举等待 ≥ TRSTRCY、dwc2 远程唤醒保持 10 ms 等 —— 逐条核对通过。

# 四、主机与 Hub（USB 2.0 第 9 章主机职责 + 第 11 章）

**规范侧结论：主机枚举主流程无 P1**。8→SET_ADDRESS→18→9 字节→全量配置→SET_CONFIGURATION 的顺序、控制传输三阶段/DATA1/短包/STALL、根端口复位时序、去抖 100 ms 均满足 MUST（§9.2.6.3 p.274：SET_ADDRESS 后最小 2 ms，CherryUSB 用 10 ms；§5.5.3 p.67：首次 8 字节读取用 64 MPS 合法，因为 8 字节请求必为短包）。

## P2（8 条，均已核对代码）

| 编号 | 代码 | 规范依据 | 违规/修法 |
|---|---|---|---|
| HOST-01 | `core/usbh_core.c:504-548` | §9.6.7 p.301（字符串描述符是可选能力） | 取不到 Manufacturer/Product/Serial 字符串时 `goto errout` 使整个枚举失败；且从不先读 LANGID（index 0）。修：字符串失败仅告警继续；先读 LANGID 再取字符串 |
| HOST-02 | `cherryusb_config_template.h:211-212`（默认 500 ms）+ `core/usbh_core.c:718-733` | §9.2.6.4 p.274（首包 500 ms + 每包 500 ms + 状态 50 ms 的预算） | 单个固定 500 ms 总超时短于规范允许的分阶段预算，慢设备/大配置描述符会被误判超时。修：按阶段分别计时 |
| HOST-03 | `core/usbh_core.c`（只解析 `bMaxPower`，无功耗评估） | §9.2.5.1 p.273 “Host Software shall not select that configuration” | 未评估设备配置功耗就 SET_CONFIGURATION；修：按根端口/集线器可用电流比较 `bMaxPower`，超限拒绝或告警 |
| HOST-04 | `port/dwc2/usb_hc_dwc2.c:1213-1236` + `core/usbh_core.c:717-733` | §8.5.3.1 p.254（控制传输各阶段独立重试） | DWC2 把控制传输中的 NAK 当 URB 错误上报，核心重发整个 SETUP → 控制 OUT 的数据可能被重复提交（如 SET_LINE_CODING 执行两次）。修：NAK 时在同一 stage 重试，不重发 SETUP |
| HUB-01 | `class/hub/usbh_hub.c:499-537` | §11.12.4 p.366 “The hub reports any changes in hub status in bit zero” | 只处理端口位（bit 1..n），bit 0 的 Hub 状态变化从不处理、从不 ClearHubFeature → 过流/全局变化持续上报且不恢复。修：先判 bit 0 并 `ClearHubFeature(C_HUB_CHANGE)` |
| HUB-02 | `usbh_hub.c:324`（URB 长度硬编码 1）+ `:499`（拷贝 2 字节） | §11.12.4 p.366 “bitmap size … round up to the nearest byte”，位图长度 = ceil((nports+1)/8) | 固定只读 1 字节：≥8 端口 Hub 的端口 8+ 变化永远收不到；且 URB 只收 1 字节、代码却读 2 字节。修：按 `hub->nports` 计算位图长度并填入 URB |
| HUB-04 | `usbh_hub.c:304-316` | §11.12.4 p.366（状态变化通过中断端点持续上报） | 中断 URB 返回 0 字节或除 NAK 外的错误后不再重挂 → 热插拔检测永久停摆。修：任何完成都重启 `int_timer`（除断开/删除） |
| HUB-13 | `port/musb/*`（无 split 实现） | §11.14/§11.17（TT / split 事务） | EHCI/DWC2 已实现 control/bulk/intr split，MUSB 端口完全没有，且全栈无 TT 预算/MTT 管理 → HS Hub 后面的 FS/LS 设备无法工作。修：至少文档标注限制；补 split 需按 IP 实现 |

> HOST-04 的“控制 OUT 重复提交”是功能/协议风险；是否真实重复取决于上层类请求是否可以安全重放（SET_LINE_CODING、DFU DNLOAD 不可重放）。

## 附录 A：主机侧内存安全（非规范条款，按 `docs/REVIEW.md` 口径）

| 编号 | 代码 | 问题 | 级别/修法 |
|---|---|---|---|
| HOST-SEC-01（原 R-02） | `core/usbh_core.c:578`、`:621`、`:804`、`:844`、`:935`、`:1074` | `bNumInterfaces` 取自设备配置描述符（uint8，最大 255），`parse_config_descriptor()` 只校验单个 `bInterfaceNumber < CONFIG_USBHOST_MAX_INTERFACES`，**不校验总数**也不核对实际描述符个数；`intf[]` 仅 `CONFIG_USBHOST_MAX_INTERFACES`（默认 8）项 → 恶意设备声明 `bNumInterfaces=255` 但只放 1 个接口描述符即可让枚举循环越界读写，`class_driver` 指针写到 `intf[]` 之外 | **P0**（按 REVIEW 判据）。修：解析末尾校验 `bNumInterfaces <= CONFIG_USBHOST_MAX_INTERFACES`，并按**不同 `bInterfaceNumber` 去重计数**等于 `bNumInterfaces`（不能按接口描述符总数：alternate setting 会重复同一接口号），访问 `intf[i]` 前确认槽位已填充；解析循环另需：`bLength >= 2`（防 bLength==0 死循环）、`bAlternateSetting < CONFIG_USBHOST_MAX_INTF_ALTSETTINGS`、端点数组上限，并允许非连续接口号（0 和 5 合法，未出现的槽位保持空） |
| HOST-SEC-02（原 R-01） | `port/dwc2/usb_hc_dwc2.c:506-527`（`dwc2_calculate_packet_num`）+ `:570-578` | IN 方向 `input_size = num_packets * ep_mps` **向上取整** → 控制 IN/批量 IN 的 XFRSIZ 大于 `wLength`，DWC2 最多多写 `MPS-1` 字节到调用者缓冲区（类驱动按精确长度分配的缓冲会被踩） | P1（Buffer DMA + 非对齐缓冲时 P0）。**修法已修正**：DWC2 要求 IN 的 XFRSIZ 为 MPS 整数倍（Intel DWC2 寄存器手册转述 + Linux dwc2 `xfer_len = num_packets * max_packet`），不能改成精确长度。改为缓冲侧：DMA IN 缓冲按 MPS 对齐，或对非对齐长度走 bounce buffer，完成后只 `memcpy(MIN(actual, caller_len))`；Slave FIFO 模式在弹出时截断；带 D-Cache 的 M7/RISC-V 还要按 Cache Line（32/64B）对齐，否则对 65B 缓冲做 invalidate 会踩坏相邻变量。传输完成结算时若实收 > 调用方原始长度，按溢出/Babble 截断上报 |

---

# 五、修复优先级建议

1. **P0/P1（先修）**：
   - **HOST-SEC-01**（`bNumInterfaces` 未校验 → 主机枚举越界读写，恶意设备可打穿）；
   - **USB20-01**（EP0 OUT 超长包 → residue 下溢 → 无限 DMA 写）；
   - **USB20-03**（0 字节 IN + wLength>0 → 双 ZLP → 状态阶段死等）；
   - **CH9-01/USB20-02**（EP0 ZLP 硬编码 64，FS 小 MPS 枚举挂死）；
   - **HOST-SEC-02**（DWC2 IN 传输 XFRSIZ 向上取整 → 最多多写 MPS-1 字节）；
   - **CLS-MSC-01**（主机无 Reset Recovery）、**CLS-UVC-01**（probe/commit 不保存）、**CLS-DFU-01**（UPLOAD 末块脏数据）。
2. **P2 第一批（设备框架 + Hub 高频路径）**：CH9-02/03/04/05/06/07（复位状态、特性选择符、端点校验、未初始化 stalled）、CH9-08/09/10（接口与 alt 状态）、USB20-04（STALL 方向）、HUB-01/02/04（Hub change bit0、位图长度、中断重挂）。
3. **P2 第二批（类驱动 + 主机）**：MSC bLUN/CSW、CDC 通知与线编码、UAC 未实现请求、UVC GET_LEN、HOST-01/02/03/04。
4. **P3**：按“是否影响现有产品形态”择机处理；建议至少修 CH9-18（SET_ADDRESS pending）与 CH9-20（重配清 Halt），它们会造成难排查的偶发枚举/管道问题。
5. **USB20-07 / USB20-09** 依赖芯片硬件语义，修前必须上板确认（勿仅凭规范推断改端口）。

# 七、外部复审（Gemini 4 Neon High）与采纳结论

复审日期：2026-11-30。输入：条目 1–9 的代码片段 + 规范原文 + 我们的修法。结论：**Gemini 抓出我们 3 处实质错误，我们否定其 1 处误判**。

## 7.1 逐条结论

| 条目 | Gemini 判定 | 本次复核 | 采纳动作 |
|---|---|---|---|
| 1 EP0 OUT 下溢 | 真违规，P0；修法不完整：首包 DMA 在进 ISR 前已越界；引用混淆 Halt 与 Protocol STALL | **成立** | 修法改为反弹缓冲（EP0 固定 64B DMA 暂存 + 长度校验后 memcpy）或 `req_data` 留 MPS 余量 + SETUP 处强制 `wLength` 上限；规范措辞改为 §5.5.3 “halts the pipe” + §8.5.3 “should return STALL”（SHOULD） |
| 2 ZLP 硬编码 64 | 条件性，P2（若产品全用 MPS=64 则不可达） | **成立（产品可达性）** | 栈级仍保留 P1（通用库缺陷），但标注“本产品若全系 bMaxPacketSize0=64 则不触发”。修法补：bus reset/速度确定时更新 `ep0_mps`、`ep0_mps==0` 除零保护、端口 `UEP0_MAX_LEN` 同步、EP0 TX 分包步长核查；MPS 必为 2 的幂，ISR 里用 `(len & (ep0_mps - 1)) == 0` 代替除法取模 |
| 3 双 ZLP | 真违规，P1；但称 `next_state=IN_STATUS` 方向错误 | **部分成立：双 ZLP 成立；方向判断是误判** | 代码复核：`usbd_event_ep0_in_complete_handler` 在 `next_state==IN_STATUS` 判断**之前**先处理 `setup->wLength && DIR_IN` → 置 `OUT_STATUS` 并 arm OUT。因此只加 `ep0_data_buf_len > 0` 即可；无需改 `next_state`。与 DFU 条目 8 联动（最后一块 0 字节会命中） |
| 4 bNumInterfaces 越界 | 真违规（内存安全），P0；合法多接口设备也能触发 | **成立** | 修法修正：校验 `bNumInterfaces <= CONFIG_USBHOST_MAX_INTERFACES` + **按不同 `bInterfaceNumber` 去重计数**（不能按接口描述符总数，alt setting 会重复）+ 访问前确认槽位已填充。P0 维持 |
| 5 DWC2 XFRSIZ 取整 | 条件性；原修法**错误**：IN 的 XFRSIZ 必须是 MPS 整数倍，是 DWC2 硬件要求 | **成立（已查证）** | 已查 Intel Agilex 7 DWC2 寄存器手册转述与 Linux `dwc2`：IN 的 `XFRSIZ` 必须为 MPS 整数倍。**撤销“改精确长度”修法**，改为缓冲侧：MPS 对齐的 DMA 缓冲 / bounce buffer，ISR 只拷贝 `MIN(actual, caller_len)`；严重度视是否 Buffer DMA + 非对齐缓冲，P1（可达时 P0） |
| 6 MSC 主机恢复 | 真违规，P1；但把“数据阶段 STALL”直接并入 Reset Recovery 是错的 | **成立** | 按 BOT p.15 流程图：数据阶段 STALL → 只 ClearFeature(HALT) 该管道 → 继续读 CSW；CSW 无效/Phase Error → 才做 §5.3.4 三步 Reset Recovery。修法拆分两条路径 |
| 7 UVC SET_CUR | 条件性；固定单格式下回默认值可接受；直接取消注释 memcpy 有长度/版本风险 | **成立** | 降为 P2（按是否启用 UVC）；修法必须先校验 `wLength` 与 UVC 版本（1.0/1.1 = 26B，1.5 = 48B；本栈结构体按 `USB_DEVICE_VIDEO_CLASS_VERSION_1_5` 条件扩展），只接受设备允许的字段 |
| 8 DFU UPLOAD | 条件性；启用回读则 P1，且与条目 3 强耦合 | **成立** | 若启用 Upload：`*len = actual_length` + 与条目 3 一起修；若禁用：对 DFU_UPLOAD 直接 STALL，不保留半实现 |
| 9 TEST_MODE | 真违规；但 Selector 5 仅 Hub 下行口，普通设备应只接受 1..4 | **成立（已查证）** | USB 2.0 §7.1.20 p.198：“Test_Force_Enable: downstream facing hub ports (and only downstream facing hub ports)”；设备接受 1..4，5/0/6..3F → STALL；`CLEAR_FEATURE(TEST_MODE)` 必须 STALL |

## 7.2 对我们两条“自我更正”的补充

- **A（ClearFeature 总复位 toggle）方向正确**，但需补三个边界：EP0 不在此列（Default Control Pipe 的 Halt 非必需，粗暴复位会影响 Status 的 DATA1）；等时端点不支持 HALT，应 STALL；未配置/不存在的端点应 STALL（同 CH9-06）。
- **B（8 字节描述符读取用 64 MPS）在 FS 成立**，但补两个盲区：LS 设备控制端点恒为 8，必须用 MPS=8；DWC2 DMA 模式下 8 字节缓冲若未按 MPS 对齐，畸形设备多发字节会直接 DMA 越界 → 与条目 5 同一缓冲契约。

## 7.3 严重度调整

| 条目 | 原 | 调整后 | 理由 |
|---|---|---|---|
| USB20-01 | P0 | **P0（维持）** | 确定性越界写；修法升级为反弹缓冲/余量 |
| HOST-SEC-01 | P0 | **P0（维持）** | 合法多接口设备也可触发 |
| HOST-SEC-02 | P1 | **P1（条件 P0）** | Buffer DMA + 非 MPS 对齐缓冲时等同越界写；Slave FIFO 模式可降 P2 |
| USB20-03 | P1 | **P1（维持）** | 双 ZLP 死锁；方向误判已澄清 |
| CH9-01 | P1 | **P1（栈级）/ P2（产品级）** | 全系 MPS=64 时不可达 |
| CLS-MSC-01 | P1 | **P1（维持）** | 但拆分数据阶段 STALL 与 Reset Recovery |
| CLS-UVC-01 | P1 | **P2（按产品裁剪）** | 单格式设备可回默认值；修法须版本/长度校验 |
| CLS-DFU-01 | P1 | **P1（启用 Upload）/ 不修（禁用）** | 与 USB20-03 联动 |
| CH9-05 | P2 | **P2（PHY 锁死风险，建议顺手修 CLEAR 分支）** | Selector 范围修正为 1..4（5 仅 Hub） |

## 7.4 修复顺序（合并 Gemini 建议）

1. **USB20-01**（反弹缓冲 + 长度校验 + SETUP wLength 上限）
2. **HOST-SEC-01**（bNumInterfaces 上限 + 去重接口计数 + 槽位有效）
3. **CLS-MSC-01**（拆分：STALL→ClearHalt→读 CSW；无效 CSW/Phase Error→Reset Recovery）
4. **USB20-03**（ZLP 加 len>0，且与 DFU 一起验证）
5. **HOST-SEC-02**（若 Host 使用 DWC2 Buffer DMA：MPS 对齐缓冲 / bounce buffer；否则降级）
6. 条件项：CH9-01（若存在非 64 的 bMaxPacketSize0）、CLS-UVC-01（若启用 UVC）、CLS-DFU-01（若启用 Upload）、CH9-05 的 CLEAR 分支（零成本，建议顺手）

---
# 八、EP0 控制传输状态机：8 个边界分支复核

> 2026-11-30 补充。对照 core/usbd_core.c 的 EP0 状态机与 ch32hs 端口逐条核对。结论：**3 条真问题、2 条误判/已满足、3 条软件已处理但依赖硬件行为需上板确认**。

| 编号 | 边界分支 | 结论 | 代码证据与动作 |
|---|---|---|---|
| EP0-01 | Control IN 恰好满 `wLength` 且为 MPS 整数倍 | **已满足（部分）** | 条件已是 `setup->wLength > ep0_data_buf_len`，等长时不会补 ZLP；外部意见说“漏了 len < wLength”不成立。仍缺 `len > 0` 与真实 MPS（见 CH9-01/USB20-03） |
| EP0-02 | `zlp_flag` 清除时机 | **已满足** | `usbd_core.c` in_complete 分支先 `zlp_flag = false` 再 `usbd_ep_start_write(NULL,0)`；SETUP 入口也清零。无重复 ZLP 风险；建议加回归用例 |
| EP0-03 | 按 MPS 分包 vs 整包提交 | **已满足** | 核心把 residue 交给端口，端口每包 ≤ MPS；in_complete 用 `zlp_flag` 区分“最后一包数据”和“ZLP 本身”；依赖 EP0-01 的 MPS 修正 |
| EP0-04 | Control OUT 主机发短包提前结束（`residue > 0`） | **真问题（P3）** | `usbd_core.c:1176-1197` 只在 `residue == 0` 时结束；`nbytes < ep_mps && residue != 0` 仍重新 arm，异常主机会让设备死等。修：视为协议错误，STALL OUT 并复位到 SETUP（合规主机最后一包短包时 residue 必为 0，不会误伤） |
| EP0-05 | 新 SETUP 打断进行中阶段 | **软件已复位；硬件 FIFO 待确认（P2 待板测）** | SETUP 入口已重置 `ep0_data_buf/residue/len/zlp_flag/next_state`；端口 SETUP 分支置 TX/RX NAK，但**未显式 flush EP0 TX FIFO**。需上板验证“IN 传输中途发新 SETUP”后不会发出旧字节；不同 DCD 能力不同，不能只靠软件状态复位 |
| EP0-06 | Control IN 期间主机提前发 OUT Status | **端口相关（已满足于 ch32hs，需端口契约）** | SETUP 后 `UEP0_RX_CTRL` 为 NAK，OUT status 会被 NAK 直到 in_complete 里 arm；不会提前消费。若某端口默认 ACK，会误把 early status 当数据完成 → 需在端口审计中确认 |
| EP0-07 | OUT 回调与 IN_STATUS ZLP 顺序 | **已满足（STALL 方向除外）** | `usbd_core.c:1185-1195` 先调 `usbd_setup_request_handler`，成功后才 arm IN ZLP；失败直接 STALL。但失败时只 STALL `EP0_IN`，OUT 数据阶段的错误方向不对（见 EP0-08/CH9-21） |
| EP0-08 | `wLength` 超出内部缓冲 | **真问题（P1）** | `usbd_core.c:1032-1038` 仅拦截 **OUT** 方向且 STALL 的是 **IN**；**IN 方向不拦截**，handler 若按 `wLength` 写 `*data`，可在 post-check 之前写爆 `req_data[512]`。修：SETUP 阶段两个方向都先校验 `wLength <= sizeof(req_data)`（并给 handler 传可用上限），超限按当前/下一阶段方向 STALL |

## 8.1 STALL 方向矩阵（补充 CH9-21）

| 出错位置 | 应 STALL 的方向 | 当前实现 | 结论 |
|---|---|---|---|
| SETUP 解析失败、无数据阶段（wLength=0） | IN（status） | IN | 正确 |
| SETUP 解析失败、IN 数据阶段（wLength>0, IN） | IN（data） | IN | 正确 |
| SETUP 解析失败、OUT 数据阶段（wLength>0, OUT） | OUT（data） | IN | **错误** |
| OUT 数据收齐后 handler 失败 | OUT（data）或双向 | IN | **错误** |
| IN 数据发送中出错 | IN（data） | IN | 正确 |
| `wLength` 超缓冲（OUT） | OUT（data） | IN | **错误** |
| 需要协议 stall 时（多数控制器） | 可同时置 IN+OUT，等下一 SETUP 自动清 | 仅 IN | 建议至少按阶段方向，必要时双向 |

## 8.2 结论

- 之前已覆盖：USB20-01（OUT 下溢）、USB20-03（0 字节 IN 双 ZLP）、CH9-21（STALL 方向）、CH9-18（SET_ADDRESS 时机）、CH9-06（端点存在性）。
- 本轮新增确认：**EP0-04**（OUT 短包提前结束）、**EP0-08**（IN 方向 wLength 超缓冲未拦截）、**EP0-05**（新 SETUP 的硬件 FIFO flush 待板测）。
- 误判/已满足：EP0-01 的“len < wLength 漏判”（代码已有）、EP0-02 的“先发 ZLP 后清标志”（代码已先清）、EP0-03/EP0-06/EP0-07 的顺序与 NAK 行为已满足。
- 上板回归建议：① IN 传输中途发新 SETUP；② `wLength=500` 的 OUT 最后发 64 字节包；③ `wLength=64` 的 IN 返回 0 字节；④ OUT 数据阶段发短包（residue>0）；⑤ ClearFeature(HALT) 后连续读写。

---
# 九、TinyUSB 对照审查（外部参照）

审查基线：TinyUSB `v0.20.0-924-g2c27ec9c8`（2026-05-30，工作区干净）；旧版 0.18.0 仅用于版本差异确认。详细原始报告：`_spec_text/findings-tinyusb.md`（subagent 产出，本节的 P1 均已回读代码复核）。

## 9.1 TinyUSB 侧确认问题

| 编号 | 结论 | 代码/依据 |
|---|---|---|
| TUSB-01（P1，仅启用 UVC 时） | 对 Camera Terminal / Processing Unit 已存在实体的类请求直接返回 `VIDEO_ERROR_NONE`，**不排队数据/状态阶段**；`videod_control_xfer_cb` 把 0 当“已处理”返回 true → 控制管道无人推进，主机超时 | `src/class/video/video_device.c:1025-1032` + `1446-1464` |
| TUSB-02（P1） | 主机 MSC 不校验 CSW 长度/签名/Tag；无 BOT Reset Recovery；数据阶段 STALL 走 `TU_ASSERT` 失败路径；Bulk-Only Reset 代码被 `#if 0` 掉 | `src/class/msc/msc_host.c:280-296`、`327-372`；违反 BOT §5.3.4 p.16、§6.3.1 p.17、§6.5 p.18 |
| TUSB-03（P2，条件） | 控制传输的“数据阶段完成”判据用 `xferred_bytes < CFG_TUD_ENDPOINT0_BUFSIZE`，而不是实际 EP0 MPS；默认 BUFSIZE=SIZE=64 时正确，若用户把 BUFSIZE 配成 ≠ MPS，会提前判完成/多发 ZLP | `src/device/usbd.c:853`、`925-929` |
| TUSB-18（P1 候选，待核对） | DWC2 设备 EP0 OUT 按 `GRXSTSP.BCNT` 直接写入 `xfer->buffer`，未夹紧到剩余长度；EP0 缓冲为 64B 时可吸收单包，但 `usbd_control_xfer_cb` 再按 `xferred_bytes` 拷贝到调用者缓冲时可能超出 `wLength`。需 DWC2 BCNT 语义 + 实测确认 | `src/portable/synopsys/dwc2/dcd_dwc2.c:929-942` |

## 9.2 性能/设计对照

| 维度 | CherryUSB | TinyUSB | 评价 |
|---|---|---|---|
| EP0 缓冲 | 默认 512B `req_data`；类数据通常一次拷贝进 EP0 缓冲 | 默认 64B（`CFG_TUD_ENDPOINT0_BUFSIZE = CFG_TUD_ENDPOINT0_SIZE`）；类数据→EP0→DPRAM，每包最多两次拷贝，`usbd_get_ctrl_buf()` 可省一次 | TinyUSB 省约 448B RAM；CherryUSB 长控制传输拷贝更少 |
| 0 字节 IN 的 ZLP | `zlp_flag` 在 len=0 时误置 → 双 ZLP（USB20-03） | 数据阶段完成判据 + `xferred_bytes=0` 短包 → **只发一个 ZLP** 后进 status | TinyUSB 正确，可借鉴 |
| 控制失败 STALL | 多数路径只 STALL `EP0_IN`（方向错误，见 EP0-08/CH9-21） | 数据阶段校验失败时**同时 STALL EP0_IN 与 EP0_OUT** | TinyUSB 更稳妥，建议借鉴 |
| rp2040 Bulk | 单缓冲 + 每包 `memcpy` | Bulk 端点 `2×round_up(MPS,64)` 双缓冲 + `EP_CTRL_DOUBLE_BUFFERED` | **仅 rp2040 端口级优化，不能推广为整体吞吐优势**；代价是 DPRAM 翻倍。DWC2 上两家都支持 DMA，实际吞吐取决于配置与回调路径（本次未实测） |
| 回调上下文 | 类回调直接在 DCD ISR 执行 | 默认把 `xfer_cb` 入队到 `tud_task()`，ISR 只入队（音频可用 `xfer_isr` 旁路） | TinyUSB ISR 更短，但多一次任务调度延迟，吞吐/延迟取决于任务优先级；CherryUSB 延迟更低，代价是 ISR 约束更重 |
| 动态内存 | 主机侧 `usb_osal_malloc` 分配类实例/配置描述符 | 全栈无 malloc（静态/调用者提供） | TinyUSB 内存可预测性更好 |
| 主机 DWC2 IN 的 `XFRSIZ` | 向上取整到 MPS（符合 DWC2 硬件要求） | **用精确 `edpt->buflen`**（`hcd_dwc2.c:645-649`、`:734`） | **不是 TinyUSB 优势**：与 Intel DWC2 寄存器手册“IN 的 XFRSIZ 应为 MPS 整数倍”和 Linux `dwc2` 的写法冲突；TinyUSB 在部分 DWC2 核上可能依赖硬件容忍度。设备侧 DWC2 用精确长度是正确的（DIEPTSIZ 语义不同） |

## 9.3 对 CherryUSB 的借鉴清单

1. **控制失败同时 STALL IN/OUT**（TinyUSB `usbd.c:938-942`）——直接修复 EP0-08/CH9-21 的方向问题。
2. **0 字节 IN 只发一个 ZLP** 的写法（TinyUSB 用短包判据，不用 `zlp_flag`）——修 USB20-03 时可参考。
3. **类回调入队到任务上下文**（TinyUSB `tud_task`）——降低 ISR 负载的长期方向，但会改变 CherryUSB 现有延迟特性，需单独评估。
4. **rp2040 Bulk 双缓冲**——高吞吐场景可借鉴；注意 DPRAM 预算。
5. **不要照搬 TinyUSB 主机 DWC2 的精确 XFRSIZ**——它恰好是 CherryUSB 当前写法（向上取整）正确的地方。

## 9.4 关于“吞吐”的更正（重要）

subagent 原始报告里“TinyUSB 吞吐更好”的结论**不成立**，本轮已核对并撤回：

- 该结论只基于 **rp2040 端口**的 Bulk 双缓冲，属端口级优化，不能代表 DWC2/STM32 等平台。
- **两家 DWC2 都支持 DMA**：CherryUSB `port/dwc2/usb_dc_dwc2.c` 有 `device_dma_enable`（DIEPDMA/DOEPDMA），主机 `usb_hc_dwc2.c` 用 `HCDMA`；TinyUSB 有 `CFG_TUD_DWC2_DMA_ENABLE` / `CFG_TUH_DWC2_DMA_ENABLE` 与 `HCDMA`。DMA 能力不是差异点，默认配置与回调路径才是。
- TinyUSB 的 **64B EP0 缓冲**（`CFG_TUD_ENDPOINT0_BUFSIZE`）与 **回调入队 `tud_task`** 会增加每包拷贝和调度延迟；CherryUSB 的 **512B EP0 缓冲 + ISR 内直接回调** 在 DWC2 上更可能有吞吐/延迟优势，与用户现场及社区反馈一致。
- 结论：**不要为了“学 TinyUSB”而改小 EP0 缓冲或把回调搬进任务队列**；这两项是 TinyUSB 的内存/ISR 设计取舍，不是吞吐优势。

## 9.5 这些做法到底符合什么规范？

| TinyUSB 做法 | USB 2.0 规范 | DWC2 硬件契约 | 性能代价 | 是否建议 CherryUSB 采纳 |
|---|---|---|---|---|
| 64B EP0 缓冲 | 合规（EP0 事务 ≤ MPS 即可） | 无冲突 | 多一次类→EP0 拷贝；RAM 省 448B | **不建议**（吞吐优先时） |
| 0 字节 IN 只发一个 ZLP | **合规且正确** | 无冲突 | 无 | **建议采纳**（修 USB20-03） |
| 控制失败同时 STALL IN+OUT | **合规且更稳** | 无冲突 | 无 | **建议采纳**（修 EP0-08/CH9-21） |
| rp2040 Bulk 双缓冲 | 合规 | 端口专用（非 DWC2） | DPRAM 翻倍，吞吐提升 | 仅在 rp2040 高吞吐场景参考 |
| 回调入队 `tud_task` | 合规 | 无冲突 | 增加调度延迟 | 不建议为吞吐采纳；可作为降低 ISR 负载的备选 |
| 全栈无 malloc | 合规 | 无冲突 | 无 | 可借鉴（主机侧内存可预测性） |
| **主机 DWC2 精确 `XFRSIZ`** | USB 规范不直接约束 | **与 DWC2 手册“IN 的 XFRSIZ 应为 MPS 整数倍”冲突**（Intel 寄存器手册转述 + Linux dwc2 写法） | 依赖硅片容忍度，可能 DMA 越界/异常 | **不要采纳**；CherryUSB 的向上取整才符合硬件契约 |
| ZLP 判据用 `CFG_TUD_ENDPOINT0_BUFSIZE` | 仅当 BUFSIZE == MPS 时合规；否则会提前结束控制传输 | 无冲突 | — | 不要采纳；用实际 `ep0_mps` |

## 9.6 结论（修订）

- TinyUSB 并非“全面更规范”：UVC 类请求挂起（P1）、主机 MSC 无 CSW 校验/Reset Recovery（P1）、ZLP 判据依赖 BUFSIZE（P2）都是真实缺陷；其主机 DWC2 的 XFRSIZ 写法也与硬件手册冲突。
- CherryUSB 需要向 TinyUSB 学的集中在**控制传输的防御性写法**（双 STALL、单 ZLP）和**ISR/内存设计**（回调入队、双缓冲、无 malloc）。
- 两家共有的问题：主机 MSC 恢复流程、UVC 类请求健壮性、DWC2 缓冲契约（只是表现形式不同）。

---
# 六、方法论备注

- 本轮所有 P1/P2 均已回读代码确认行号与逻辑；规范摘句均从本地 PDF 抽取文本中逐字摘录并标注 pdf 页。
- 标注“知识库条款”的条目（NCM/UVC 部分、DFU 状态机细节）尚未取得原文核对，修复前应以 USB-IF 原文复核。
- 本台账只记录“与规范不符”；内存安全、竞态、资源泄漏等见 `docs/REVIEW.md`。
