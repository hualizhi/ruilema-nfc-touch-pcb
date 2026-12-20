# NFC 触启版 Rev A · 首轮概念实验（历史）

![NFC Rev A 预览](preview.jpg)

> 这是 NFC 触启系列的第一轮可打样实验稿，保留用于追溯设计迭代。**首批实物不建议按此版制作**：它的芯片封装不能靠普通烙铁方便手焊，而且为了容纳线圈重画了背面图案，后续版本已解决这些遗憾。

## 特征

- 天线是居中的圆角矩形螺旋，但外轮廓约 **96 × 47 mm**，几乎占满整板四周；与后续 Rev C 的 56 × 44 mm 居中四匝不同。
- U1 为 NXP NTAG216F，HXSON4 底置无引脚封装 2.0 × 1.5 × 0.5 mm；需要钢网／回流或热风返修，普通电烙铁不适合直接焊。
- 背面没有保留完整下午茶邀请函；改成蓝色底、线圈与 `原神，启动！` 等 NFC 主题图形。
- 为实验板：使用独立生成的 Gerber 资料，不是嘉立创EDA原生工程。电感、读距、启动与手机写入均未出货实测。

## 归档文件

- [预览 `preview.jpg`](preview.jpg)
- [完整实验资料包 `ruilema-nfc-rev-a-complete-package.zip`](ruilema-nfc-rev-a-complete-package.zip)：BOM、详细 README、正反面艺术、Gerber、贴片／制板包、布局 JSON、NDEF 载荷、PC 监听脚本及生成脚本。

后续请使用 [Rev B](../nfc-rev-b/) 了解改为居中线圈与 SO8 的过渡，或直接用当前推荐的 [Rev C 原生 EDA 手焊版](../nfc-rev-c-native/)。
