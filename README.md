# 瑞了吗？· 原神 × 瑞幸同人 PCB 纪念杯环

原神 × 瑞幸同人群友企划：把「瑞了吗?」做成一块真正可以打样的双面 PCB 纪念挂件／杯环。仓库同时收录**全彩丝印版、青花线稿纯单色版、以及建立在线稿版上的 NFC 触启系列**，所有版本保留同一块 100 × 59.3 mm 异形轮廓和 Ø4 mm 挂绳孔。

![彩色丝印全彩版双面外观](editions/color-enamel/preview.jpg)

> **选哪版？** 想要眼睛特写与蓝金下午茶请柬的完整色彩 → [彩色丝印版](editions/color-enamel/)；只需要普通白油墨、普通 OSP／绿油也能做 → [青花线稿纯单色版](editions/blue-white-line-osp/)；想加手机 NFC 触启且用烙铁手焊 → [NFC 触启版 Rev C · 嘉立创EDA原生工程](editions/nfc-rev-c-native/)。

## 三个主要版本

| 版本 | 外观与工艺 | 工程 / 制板文件 |
|---|---|---|
| **彩色丝印全彩版** | 正面：角色眼睛特写、蓝紫渐变竖牌、白色圆润粗体「瑞了吗?」。背面：暖象牙白下午茶邀请函、皇家蓝金边、桑多涅、茶具、蓝丝带；挂耳为深蓝珐琅金边咖啡玫瑰扣。双面全彩 UV，需要嘉立创EDA彩色丝印专用层。 | **嘉立创EDA专业版原生工程**；官方导出的彩色专用 Gerber（FCTS／FCBS 等）；完整打样包与可编辑美术素材包。**无元器件、无 BOM。** |
| **青花线稿纯单色版（OSP）** | 把两面图都转为普通白色丝印线稿：正面是蓝晒工程图般的眼睛轮廓＋实心白字标题；背面是白描邀请函、人物、茶具，挂耳重画为十二瓣玫瑰花窗。只用普通 Top/Bottom Silkscreen，不需彩色丝印、不需沉金，建议蓝油白字，也适配绿油白字。 | 普通 RS-274X 标准 Gerber 九件套（GTO／GBO 为高密度 0.160 mm 圆光圈描线）；完整交付包含可再编辑黑白掩模、脚本与预览。**该版为独立脚本生成的标准 Gerber，没有另做 `.eprj2` 原生工程。** |
| **NFC 触启版 Rev C** | 在蓝白线稿基础上加入居中四匝平面线圈，右侧竖排「了吗」旁放细长 `NFC TOUCH` 胶囊徽章，SO8 芯片＋0805 C0G 调谐电容可普通烙铁手焊。正面眼／嘴线稿保留，背面邀请函不变。 | **嘉立创EDA专业版 V4.1.128 原生 `.eprj2`**；官方导出标准 Gerber；BOM、布局、核验图、NDEF 与监听脚本。实验硬件，**实物尚未打样验证**。 |

### 外观对比

| 彩色丝印全彩版 | 青花线稿纯单色版 | NFC 触启版 Rev C |
|---|---|---|
| ![全彩版双面](editions/color-enamel/preview.jpg) | ![线稿版双面](editions/blue-white-line-osp/preview-blue.jpg) | ![NFC Rev C 双面](editions/nfc-rev-c-native/preview.jpg) |

## 彩色丝印全彩版

![全彩版双面预览](editions/color-enamel/preview.jpg)

- [原生工程 `ruilema-color-editable.eprj2`](editions/color-enamel/ruilema-color-editable.eprj2)：嘉立创EDA专业版 V4.1.128，双面真彩图片对象在顶层／底层彩色丝印，板框与 Ø4 mm 孔已验证。
- [官方制板包 `ruilema-color-official-gerber.zip`](editions/color-enamel/ruilema-color-official-gerber.zip)：必须整包上传。真正的图像在嘉立创专用 `Fabrication_ColorfulTopSilkscreen.FCTS`、`Fabrication_ColorfulBottomSilkscreen.FCBS` 等彩色层里，普通 Gerber 查看器可能只显示板框或空白。
- [完整打样资料包](editions/color-enamel/ruilema-color-complete-package.zip)、[开源美术素材包](editions/color-enamel/ruilema-color-open-artwork-assets.zip)。
- 下单要点：FR-4、2 层、1.6 mm、推荐 1 oz；白油、沉金、**字符工艺必须选「嘉立创EDA彩色丝印」**，不选 SMT。金色是彩印模拟，不是金属镀层；实际颜色受 UV 印刷影响。背面邀请函是根据实物照片做透视矫正后 AI 重绘、再人工适配的同人近似版，不是官方原图；细节与原版可能有差异。

## 青花线稿纯单色版（普通丝印／OSP）

![青花线稿蓝油白字](editions/blue-white-line-osp/preview-blue.jpg)

- [普通丝印 Gerber `ruilema-blue-white-osp-gerber.zip`](editions/blue-white-line-osp/ruilema-blue-white-osp-gerber.zip)：真正普通双面丝印，包含 GTO、GBO、GKO 等九个标准文件；没有 FCTS／FCBS 彩色加密层，也没有沉金设计。
- [完整交付包](editions/blue-white-line-osp/ruilema-blue-white-complete-package.zip)：含正反面线稿母版、黑白丝印掩模、生成脚本、预览和说明。
- 下单要点：2 层 FR-4、普通字符打印／网版印刷（免费档）、OSP 或抗氧化，不需要沉金；蓝油＋白字是主打，历史券若只支持绿油，可参考[绿油白字替代示意](editions/blue-white-line-osp/preview-green-variant.jpg)，同一套 Gerber 通用。无元器件、无焊盘、无 BOM。
- 轮廓线是图像经 LAB 轮廓提取、平滑与细化的单色版画语言；部分渐变和亮部会转成断续线，并非官方矢量书法。底层以顶视镜像存储，翻转实物后文字方向正常。

## NFC 触启版系列

### Rev C · 当前推荐（原生 EDA＋可手焊 SO8）

![NFC Rev C 正面胶囊与标题细节](editions/nfc-rev-c-native/detail-nfc-title-capsule.png)

- [原生工程](editions/nfc-rev-c-native/ruilema-rev-c-native-editable.eprj2)、[官方导出制板包](editions/nfc-rev-c-native/ruilema-rev-c-official-gerber.zip)、[完整资料包](editions/nfc-rev-c-native/ruilema-rev-c-complete-package.zip)、[BOM](editions/nfc-rev-c-native/BOM.csv) 与 [中文详细说明](editions/nfc-rev-c-native/DESIGN-NOTES-zh.md)。
- U1：NXP NT3H2111W0FT1(X) SO8／SOIC-8，1.27 mm 脚距，普通电烙铁可逐脚焊；纯无源 RF 模式仅 pin1 LA、pin8 LB 接线圈端，pin2–7 悬空。C1：2.2 pF C0G/NP0 0805 微调预留。
- 顶层居中四匝铜层螺旋约 56 × 44 mm，估算电感约 2.11 µH；浅蓝铜影在正面蓝油下形成科技虹膜。底层仅一条盖油跨接线、两个盖油过孔与机械孔图形；背面邀请函白丝印与纯线稿版渲染逐像素一致。
- 嘉立创EDA原生导出顶铜 2409 条 D01；与独立理想几何 IoU≈0.99942。**这是实验设计：无源标签实际谐振、手机读距与启动行为待实物验证。** 绘图机与主机脚本需按自身安装调整，NDEF 本身不会执行 EXE。
- 在原生 EDA 工程里查看／编辑或从该工程走 PCB 下单入口；官方制板包仅作为下载与核验。

### 历史原型（不推荐直接打首批）

- [Rev A 实验版](editions/nfc-rev-a/)：原始 NFC 触启构想，天线绕板四周且背面艺术被改动；NTAG216F HXSON4 底置无引脚封装，需要钢网／热风而非普通烙铁。保留作为设计迭代记录。
- [Rev B · SO8 居中线圈版](editions/nfc-rev-b/)：改为居中正面线圈与可手焊 NT3H2111 SO8，但芯片圆形徽章仍位于脸部下方、靠近嘴部，后由 Rev C 移到文字旁。保留供对比与复现实验。

## 通用机械规格

| 参数 | 三版共用 |
|---|---|
| 外廓 | 100.0 × 59.3 mm；主体约 100 × 51 mm、R5 圆角，正面上右半圆挂耳与主体一体 |
| 穿绳孔 | Ø4.0 mm 非金属化通孔；正面中心约 (88.5, 7.3) mm，背面镜像后视觉在左上 |
| 母版 | 4000 × 2372 px ≈ 1016 DPI（40 px/mm） |
| 板材建议 | 2 层 FR-4、1.6 mm、1 oz；纯装饰版无贴片、无钢网、无阻抗要求 |
| 表面 | 全彩＝白油＋沉金＋彩色丝印；线稿＝任意颜色油墨＋OSP／普通喷锡；NFC Rev C＝蓝油白字，OSP／普通喷锡均可 |

## 仓库结构与验证

```text
.
├── README.md
├── CHECKSUMS.sha256
└── editions/
    ├── color-enamel/            全彩版：native .eprj2、专用彩色 Gerber、美术源文件
    ├── blue-white-line-osp/     青花纯线稿：普通 GTO/GBO、OSP Gerber、掩模与脚本
    ├── nfc-rev-c-native/        当前 NFC：EDA原生工程、官方导出、预览、BOM、验证
    ├── nfc-rev-b/               历史：居中线+SO8，徽章靠脸
    └── nfc-rev-a/               历史：首版绕边天线+底部无引脚封装
```

- 全彩版：官方 EDA 原生导出，EDA DRC 126 项通过；轮廓 100.000 × 59.300 mm、Ø4 mm 孔同心。普通查看器看不到专用彩色层属正常。
- 线稿版：普通 GTO／GBO 经 PyGerber 严格解析并渲染；ZIP CRC 完整。
- NFC Rev C：所有最终官方导出层经 PyGerber 严格解析和渲染；详细数据见其版本目录。其他历史版状态以各自包内说明为准。
- `CHECKSUMS.sha256` 可在仓库根执行 `sha256sum -c CHECKSUMS.sha256`（Linux）或 PowerShell `Get-FileHash` 核对。Git 应使用 LF 检出以保持文本文件哈希。

## 同人声明

这是非官方、非商业的爱好者同人项目，不代表米哈游、瑞幸咖啡或其联名方认可或授权。相关角色、品牌与标识权利归各自权利人；邀请函图像是基于实物照片重绘的近似同人版本。仓库未附独立开源许可证文件；如无明确许可，请勿将角色素材或工程用于商业销售。
