# 瑞了吗？· NFC 触启纪念杯环

原神 × 瑞幸同人企划的 **PCB 纪念挂件／杯环**。青花线稿双面设计，正面居中四匝印刷天线，右侧文字旁的胶囊徽章内放一颗可用普通电烙铁手焊的 SO8 NFC 标签芯片，手机靠近可读写／写入 Android 应用记录。背面保留完整的桑多涅下午茶邀请函、茶具与十二瓣花纹挂耳。

> **当前发布：Rev C · 嘉立创EDA专业版原生工程版**。这是爱好者的实验硬件设计：设计文件、原生工程和官方导出制板包已经验证；实物尚未打样、谐振与手机读距仍需首板实测。

![瑞了吗 NFC 触启版 Rev C 双面外观示意](preview.jpg)

## 这一版改了什么

- **NFC 核心移到文字旁**：Rev B 的圆形徽章靠近脸部下方，Rev C 将其移到右侧竖排「了吗」旁边的细长胶囊内。正面的眼睛、嘴、脸部线稿保持原样。
- **芯片可手焊**：U1 为 NXP NTAG I²C plus `NT3H2111W0FT1` / `NT3H2111W0FT1X`，SO8／SOIC-8 窄体、1.27 mm 脚距、外伸引脚；配一颗 2.2 pF C0G/NP0 0805 微调电容。无需热风枪、无需电池、无需 MCU。
- **天线居中隐藏于蓝油下**：线宽 0.40 mm、净距 0.30 mm、节距 0.70 mm、四匝圆角矩形，外轮廓约 56 × 44 mm，估算电感约 2.11 µH。底层只有一条被蓝油盖住的跨接线、两个盖油过孔与 Ø4 mm 非金属化挂孔。
- **背面不变**：邀请函、人物、茶具、蝴蝶结、丝带和花纹挂耳仍然完整；原生导出的底部丝印与旧最终版渲染逐像素一致。
- **原生 EDA 工程**：PCB 在 **嘉立创EDA专业版 V4.1.128** 中新建、编辑、保存，最终制板包由其官方 Gerber 引擎导出。

![NFC 胶囊徽章和竖排标题](detail-nfc-title-capsule.png)

## 直接使用

| 想做什么 | 下载 |
|---|---|
| 继续在嘉立创EDA中查看、编辑或从账号内下单 | [原生工程 `ruilema-rev-c-native-editable.eprj2`](ruilema-rev-c-native-editable.eprj2) |
| 只要上传板厂的官方导出 Gerber ZIP | [官方制板包 `ruilema-rev-c-official-gerber.zip`](ruilema-rev-c-official-gerber.zip) |
| 想一次拿到全部设计资料、软件和制作脚本 | [完整资料包 `ruilema-rev-c-complete-package.zip`](ruilema-rev-c-complete-package.zip) |
| 配单／手焊 | [BOM.csv](BOM.csv) · [中文详细设计说明](DESIGN-NOTES-zh.md) |

> 原生工程是给嘉立创EDA专业版用的 `.eprj2`，不是图片。官方导出制板包的 SHA-256 为 `bb5bea0d82bf6d7c1b5a96fa1f7b6104689338572f9740f3103d4578628f27d7`；完整资料包包含原生工程、分层 Gerber、预览、NDEF 数据、监听脚本、制作脚本和核验记录。更多校验值见 [CHECKSUMS.sha256](../../CHECKSUMS.sha256)。

### 建议的下单参数

| 项目 | 建议 |
|---|---|
| 板子 | 2 层 FR-4，1.6 mm，1 oz 铜 |
| 外形 | 100 × 59.3 mm 圆角身体与挂耳；原生 GKO 已画板框；Ø4 mm 非金属化挂孔 |
| 阻焊／丝印 | 蓝色阻焊、白色普通单色丝印；不要选彩色丝印 |
| 表面处理 | OSP 或普通热风整平／沉锡均可；设计不依赖沉金做图案 |
| 贴装 | 裸板手焊即可；C1 可先不贴，按实测再调；不必购买钢网 |

### 手焊物料

| 位号 | 型号／参数 | 封装 | 数量 | 备注 |
|---|---|---|---|---|
| U1 | NXP NT3H2111W0FT1 或 NT3H2111W0FT1X | SO8／SOIC-8 SOT96-1，1.27 mm pitch | 1 | 纯无源 RF 标签模式，仅 pin1 LA、pin8 LB 接谐振回路；pin2–7 悬空 |
| C1 | 2.2 pF C0G/NP0，±0.25 pF 或 ±5%，≥50 V | 0805 | 1 | LA–LB 并联微调预留，可先 DNP |

SO8 在正面逆时针旋转 90° 摆放：**pin1 LA 在芯片左下，pin8 LB 在芯片左上**。上排其余为 SDA、VOUT、VCC；下排其余为 VSS、SCL、FD。焊盘按手焊友好加宽加长；用细烙铁头、助焊剂和吸锡带即可。建议多备 1–2 只练习。

## 工作原理

无源 NTAG I²C plus 的 RF 前端与片上 EEPROM 可从手机 NFC 场取电，不需要外部电源或 I²C 主控。本设计把这个原本带 I²C 的标签芯片只当无源 NFC Forum Type 2 标签使用：

```text
                Top copper: 4-turn printed spiral (about 2.11 uH estimated)
        outer terminal ──────────────────────────────────────┐
                                                            │
         bottom tented crossover + 2 plated vias            │
                                                            │
                  U1 pin1 LA  ──────┬── C1 2.2 pF ──┬──── U1 pin8 LB
                                    │                │
                           on-board printed coil ────┘   (the two nodes are the ends of the LC tank)
```

- 线圈、馈线与 C1 同在估算的 14.1–14.8 MHz 自谐振附近；实际值受铜厚、阻焊、寄生电容影响，建议以 VNA 或首板读距调 C1。估算不是实测。
- 手机可写一条 **Android Application Record**，包名 `com.miHoYo.Yuanshen`（中国大陆官服 Android）。NDEF 消息 49 字节；带 Type 2 TLV 头尾 `03 31 … FE` 共 52 字节。可用手机 NFC Tools／NXP TagWriter 写入，物料包中另有电脑端 PC/SC 读卡监听脚本（需 USB 读卡器）。Android 是否立即拉起游戏取决于系统 NFC 处理逻辑；无源标签本身不运行 EXE，也不是游戏外挂。
- 没有给 I²C、LED、能量采集供电，也没有电池或远端联网功能。

## 原生工程与验证

PCB 由嘉立创EDA专业版内置扩展 API 的原生图元编辑能力创建：板框、焊盘、过孔、顶层 1 条完整的 2401 点连续铜层 PolyLine、4 条馈线 PolyLine、底层跨线、以及双面普通丝印线条都在原生工程中。为保留复杂曲线，天线用铜层 PolyLine 而非自动布线 Track。

![嘉立创EDA原生工程已保存视图](native-easyeda-project.png)

最终官方导出文件由 `EasyEDA Pro v4.1.128` 的原生制造数据接口生成并保存。公开的核验结果：

- 所有 Gerber 层通过 PyGerber 2.4.3 严格解析和栅格渲染；官方 ZIP CRC 正确。
- 顶层铜：官方导出 **2409 条 D01** = 2400 段线圈曲线 + 9 段馈线，另有 13 个 Pad／Via Flash；与独立理想几何的像素 IoU 约 **0.99942**。
- 底层铜：只有一条 0.40 mm 跨接 Track、两枚 0.70 mm 盘／0.30 mm 钻孔金属化 Via，以及孔位图形；无背面 SMD。
- 孔：`Drill_NPTH_Through.DRL` 1 个 Ø4.000 mm 非金属化孔；金属化过孔 2 个 Ø0.300 mm。
- 背面丝印：原生导出 GBO 与先前定稿的青花线稿版 GBO 渲染比较，二进制 IoU **1.000000**，不同像素 **0**。源背面掩模未修改。
- 原生工程仍未做完整 EDA DRC/LVS；无源 RF、器件焊接、VNA、手机真机、实际读写均待实物验证。请不要将“文件检查通过”理解为“已实测可用”。

### 官方导出分层预览

| 顶层铜（含 Pad/Via） | 顶层丝印 |
|---|---|
| ![官方GTL](verification/native-export-copper-top.png) | ![官方GTO](verification/native-export-silkscreen-front.png) |

底层邀请函丝印来自原生项目重建，渲染与旧最终版一致：

![官方GBO](verification/native-export-silkscreen-back.png)

## 仓库文件

- `preview.jpg`、`detail-nfc-title-capsule.png`：外观与胶囊处细节示意；示意图的蓝／铜明暗仅用于说明布局，实物以板厂工艺为准。
- `native-easyeda-project.png`：本机原生工程保存后的实际 EDA 界面截图。
- `ruilema-rev-c-native-editable.eprj2`：嘉立创EDA专业版 V4.1.128 原生工程。
- `ruilema-rev-c-official-gerber.zip`：EDA 官方一键导出制造包，含 GTL、GBL、GTO、GBO、GTS、GBS、GTP、GKO、钻孔及飞针说明。
- `ruilema-rev-c-complete-package.zip`：完整资料包，额外包含制作脚本、NDEF 载荷、PC 监听脚本、布局 JSON、原生工程副本与详版说明。
- `BOM.csv`、`DESIGN-NOTES-zh.md`、`delivery-manifest.json`、`verification/`：配单、说明、核验图与记录；全仓库校验值在根目录 `CHECKSUMS.sha256`。

## 同人声明

这是非官方、非商业的同人纪念板。原神相关角色与标识权利属于米哈游；瑞幸咖啡及联名相关标识权利属于其各自权利人。仓库公开发布的是爱好者自行绘制的线稿、电路与工程文件，不代表任何官方合作、认可或产品质量承诺。仓库未附独立开源许可证；如无明确许可，请勿将角色素材或设计用于商业销售。
