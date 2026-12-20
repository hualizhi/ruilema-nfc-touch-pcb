# 彩色丝印全彩版 · 蓝珐琅金边玫瑰扣

![全彩版正反面成品预览](preview.jpg)

> 正面玩梗、背面赴约：一面是大头眼睛特写与蓝紫竖牌白字「瑞了吗?」，另一面是把挂耳做成蓝珐琅金边咖啡玫瑰扣的下午茶邀请函。**这是纯装饰彩印 PCB，无元器件、无焊盘、无 BOM、无需固件。**

## 双面设计

- **正面**：保留角色眼睛特写、原画配色与比例；右侧蓝紫渐变竖牌，圆润白色粗字「瑞了吗?」竖排，带深蓝投影，写入顶层彩色丝印。
- **背面**：暖象牙白纸底、皇家海军蓝与香槟金边框、椭圆洛可可画框、女仆立绘、白瓷茶壶与蓝白杯、蓝缎带、珍珠流苏；花体 `Invitation`、两行中文「这种天气就适合泡杯 / 浓浓的咖啡。」及 `Sandrone` 签名。
- **挂耳**：背面视觉左上为深蓝珐琅底、香槟金双重包边与珠圈的褶纹咖啡玫瑰扣，花心就是 Ø4.0 mm 非金属化穿绳孔。
- 邀请函是依据实物照片做透视矫正、AI 重绘、人工调色与尺寸适配后的同人近似图，不是官方平面原稿；细节、笔触与官方原件可能存在差异。

## 文件

| 文件 | 说明 |
|---|---|
| [预览 `preview.jpg`](preview.jpg) | 正反面成品同框外观 |
| [原生工程 `ruilema-color-editable.eprj2`](ruilema-color-editable.eprj2) | 嘉立创EDA专业版 V4.1.128 双面原生工程，含板框、挂孔、正面顶层彩图、背面底层彩图；约 4.0 MiB |
| [官方制板包 `ruilema-color-official-gerber.zip`](ruilema-color-official-gerber.zip) | 官方双面彩印导出；含 FCTS／FCBS／FCBO／FCBM 专用彩色层与普通钻孔、外框资料 |
| [完整打样资料包 `ruilema-color-complete-package.zip`](ruilema-color-complete-package.zip) | 原生工程＋官方制板包＋预览＋原始详细设计说明 |
| [开源美术素材包 `ruilema-color-open-artwork-assets.zip`](ruilema-color-open-artwork-assets.zip) | 4000 px 母版、背面透明 RGBA、导入用 JPG、效果图、邀请函重绘素材及生成脚本 |

## 制板与工艺

- 板子仍为 **2 层 FR-4、100 × 59.3 mm 异形、主体约 100 × 51 mm R5 圆角、正面上右半圆挂耳、Ø4 mm NPTH**；建议 1.6 mm、1 oz。
- **必须整包上传 `ruilema-color-official-gerber.zip`**。实际颜色存放在嘉立创EDA专用彩色层：`Fabrication_ColorfulTopSilkscreen.FCTS`、`Fabrication_ColorfulBottomSilkscreen.FCBS`、`Fabrication_ColorfulBoardOutlineLayer.FCBO`、`Fabrication_ColorfulBoardOutlineMark.FCBM`。普通 Gerber 查看器只显示空铜／外框／空白属正常，不能删掉这些内部文件。
- 选择白油、沉金与 **「嘉立创EDA彩色丝印」** 专用字符工艺，不选 SMT、不选钢网。金色由 UV 彩色油墨模拟，不是金属镀层。
- 原设计导出记录：EDA DRC 126 项通过；外框与孔由官方导出核对。实际出货颜色、报价与优惠券资格以板厂下单页为准。

## 已存验证与限制

原生 `.eprj2`、官方彩色 Gerber 包及开源美术母版均保留原始交付字节。此目录是纯装饰设计；UV 颜色与背面的细部还原度以实物打样为准。原详细说明随完整打样包分发。
