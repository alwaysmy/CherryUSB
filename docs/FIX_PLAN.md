# 待修复计划（Fix Plan）

- 基线：`master` = `bd7516a`（2026-12-06）
- 来源：`docs/REVIEW.md`（健壮性/安全台账）、`docs/SPEC_COMPLIANCE.md`（USB-IF 规范台账，含 Gemini 外部复审与 TinyUSB 对照）
- 状态：`open` 未修 / `doing` 进行中 / `fixed` 已修（附 commit）/ `wontfix` / `verify` 待上板验证
- 原则：先修“可被打穿 + 枚举挂死”，再修功能失效，最后边缘项；每项修复必须补测试或上板证据。

## P0（先修，安全/内存破坏）

| ID | 位置 | 问题 | 修法要点 | 状态 |
|---|---|---|---|---|
| USB20-01 | `core/usbd_core.c:1176-1197` + ch32hs 端口 | EP0 OUT 超长包使 `residue` 下溢，可无限 DMA 写 | ① SETUP 阶段校验 `wLength <= sizeof(req_data)`；② 端口用 64B `ep0_rx_bounce` 承接 DMA；③ ISR 判 `nbytes > residue` 后 STALL **IN+OUT**；④ `req_data` 留 MPS 余量 | open |
| SEC-HOST-01 | `core/usbh_core.c:578,621` 等 | 主机按设备上报 `bNumInterfaces` 索引 `intf[8]`，越界读写 | 校验 `<= CONFIG_USBHOST_MAX_INTERFACES`；按**不同 `bInterfaceNumber` 去重计数**；访问前确认槽位已填充；解析循环加 `bLength>=2`、alt 上限 | open |

## P1（功能失效/枚举死锁）

| ID | 位置 | 问题 | 修法要点 | 状态 |
|---|---|---|---|---|
| EP0-08 | `core/usbd_core.c:1032-1038` | `wLength` 超缓冲只拦 OUT 且 STALL 方向错；IN 方向 handler 可能写爆 `req_data` | SETUP 阶段 IN/OUT 都先校验上限；按当前阶段方向 STALL | open |
| USB20-03 | `core/usbd_core.c:1092-1094` | 0 字节 IN + wLength>0 误置 `zlp_flag` → 双 ZLP → 状态阶段死等 | ZLP 判定加 `ep0_data_buf_len > 0`；与 DFU 联动验证 | open |
| CH9-01 | 同上 + `common/usb_def.h:35` | ZLP 判定用硬编码 64，FS 小 MPS 枚举挂死 | 核心记录 `ep0_mps`；bus reset/速度确定时更新；位运算取模；端口 `UEP0_MAX_LEN` 同步 | open |
| CLS-MSC-01 | `class/msc/usbh_msc.c:140-192` | 主机 MSC 无 Reset Recovery | 拆分：数据阶段 STALL → ClearHalt + 读 CSW；无效 CSW/Phase Error → 三步 Reset Recovery | open |
| HOST-SEC-02 | `port/dwc2/usb_hc_dwc2.c:506-527` | IN 的 XFRSIZ 上取整（硬件要求）会越过非对齐调用者缓冲 | **不要改 XFRSIZ**；MPS 对齐缓冲或 bounce buffer；完成时截断 `actual_length`；Cache Line 对齐 | open |
| CLS-DFU-01 | `class/dfu/usbd_dfu.c:212-227` | UPLOAD 末块漏写 `*len`，回送 EP0 残留 | 若启用 Upload：`*len = actual_length` 且与 USB20-03 联调；若禁用：直接 STALL | open（按产品） |

## P2（批量，按优先级）

### 设备框架（USB 2.0 §9）
| ID | 问题 | 状态 |
|---|---|---|
| CH9-02 | 复位不清 `remote_wakeup_enabled`/`intf_altsetting[]`/`is_suspend` | open |
| CH9-03 | 不支持远端唤醒仍接受 SET_FEATURE(DEVICE_REMOTE_WAKEUP) | open |
| CH9-04 | 未定义特性选择符静默 ACK | open |
| CH9-05 | TEST_MODE：HS 未编译、selector 未校验（设备只接受 1..4，5 仅 Hub）、`CLEAR_FEATURE` 会进测试模式 | open |
| CH9-06 | 端点接收者请求不校验端点存在性（ch32fs 越界寄存器写） | open |
| CH9-07 | `uint8_t stalled` 未初始化；ch32fs/ch58x 的 `usbd_ep_is_stalled` 不写值 | open |
| CH9-08/09 | 接口/alt 存在性不校验；SET_INTERFACE 先写后校验且丢弃返回值 | open |
| CH9-10 | SET_CONFIGURATION/复位不清 alt setting | open |
| CH9-13 | Get Descriptor(Configuration) 忽略索引，多配置设备第二配置不可用 | open |

### 主机/Hub
| ID | 问题 | 状态 |
|---|---|---|
| HOST-01 | 字符串描述符失败被当致命错误；未先读 LANGID | open |
| HOST-02 | 控制传输固定 500ms 总超时短于规范分阶段预算 | open |
| HOST-03 | 不评估 `bMaxPower` 就 SET_CONFIGURATION | open |
| HOST-04 | DWC2 控制 NAK 当 URB 错误，整包重发 SETUP | open |
| HUB-01 | Hub change bit0（Hub 状态变化）从不处理/ClearHubFeature | open |
| HUB-02 | change bitmap 固定 1 字节，≥8 端口 Hub 高位端口收不到 | open |
| HUB-04 | 中断 URB 返回 0/非 NAK 错误后不再重挂，热插拔停摆 | open |
| HUB-13 | MUSB 无 split；无 TT 预算管理 | open（按平台） |

### 类驱动
| ID | 问题 | 状态 |
|---|---|---|
| CLS-MSC-02..06 | bLUN 未校验；Bulk-Only Reset 不重挂 CBW；CSW dTag/长度不校验；数据阶段 STALL 不回读 CSW | open |
| CLS-CDC-01..04 | ACM SET_LINE_CODING 长度/下标；ECM 断开不补发速度通知；NCM 主机 RX/TX 边界 | open |
| CLS-UAC-01/02 | 未实现 subtype 返回成功+未初始化数据；Clock Source RANGE 空指针 | open |
| CLS-UVC-01..04 | SET_CUR 不保存（按产品）；GET_LEN 只回 1 字节；未实现 selector 返回成功；VC/VS 用 0/1 区分 | open（按产品） |

## P3（择机/顺手）

| ID | 问题 | 状态 |
|---|---|---|
| EP0-04 | Control OUT 短包（`residue>0`）未视为协议错误，异常主机可让设备死等 | open |
| CH9-18 | SET_ADDRESS 在 SETUP 阶段调用端口；ch32hs 已延迟，dwc2 立即写 DAD（待板测） | verify |
| CH9-19/20 | SET_CONFIGURATION(0) 不关端点；重配清 Halt 依赖端口（dwc2 不清） | open |
| CH9-21 | OUT 数据阶段错误 STALL 方向错（已并入 EP0-08/方向矩阵） | open |
| CH9-22/23/24 | SYNCH_FRAME 无钩子；描述符宏不强制 D7=1；地址 0 不上报挂起 | open |
| EP0-05 | 新 SETUP 打断时硬件 EP0 TX FIFO 是否 flush 需上板确认 | verify |
| EP0-06 | Early OUT status 依赖端口 NAK 行为 | verify |

## 明确“不修/按产品裁剪”

| 项 | 条件 | 处理 |
|---|---|---|
| CLS-UVC-01..04 | 产品不启用 UVC | 编译裁剪；启用且多格式时才修 |
| CLS-DFU-01 | `bitCanUpload=0` 禁用回读 | 对 DFU_UPLOAD 直接 STALL，不修上传流程 |
| CH9-01 的栈级动态 MPS | 全系 `bMaxPacketSize0=64` | 加描述符断言即可；不必动态化 |
| CH9-05 完整 HS TEST_MODE PHY | 无 HS 认证计划 | 只修 `CLEAR_FEATURE(TEST_MODE)` 分支（零成本） |
| PORT-GD01 | GD32 专属 | 保留在 `gd32-dwc2` 分支，不合入 |

## 验证要求

1. **主机侧单测**：优先把 EP0 状态机、`bNumInterfaces` 解析做成可在 PC 上跑的用例（参考 `tests/ch32_usbhs` 的思路），覆盖：OUT 超长、0 字节 IN、短包、SETUP 打断、wLength 超缓冲、多接口/多 alt。
2. **上板用例**：
   - `wLength=500` 的 OUT 最后一包发 64 字节；
   - `wLength=64` 的 IN 返回 0 字节；
   - IN 传输中途发新 SETUP；
   - `ClearFeature(HALT)` 后连续读写；
   - 三级 Hub 链枚举 + 大流量 bulk。
3. **回归**：每次修完更新 `docs/REVIEW.md` / `docs/SPEC_COMPLIANCE.md` 状态与 `CHANGELOG.md`，并附 commit / 测试输出。

## 建议提交顺序

1. `fix(core): ep0 out-of-bounds and zlp hardening`（USB20-01 + EP0-08 + USB20-03 + CH9-01）
2. `fix(host): validate bNumInterfaces and interface slots`（SEC-HOST-01）
3. `fix(msc): split data-stage stall from reset recovery`（CLS-MSC-01）
4. `fix(dwc2): mps-aligned IN buffers / bounce`（HOST-SEC-02）
5. P2 批次按类拆提交。
