# NFC 触启版 Rev B · SO8 手焊与居中线圈过渡版（历史）

![NFC Rev B 预览](preview.jpg)

> Rev B 第一次把两件关键事做齐：线圈真正收缩到板子中央并藏在正面蓝油下；芯片改为 SO8 外伸脚 NT3H2111，可以用普通电烙铁逐脚焊。它仍是一个重要的过渡稿——芯片＋0805 电容的圆形 `NFC TOUCH` 徽章放在眼睛下方，靠近嘴部，后由 Rev C 整体移到右侧文字旁。

## 特征

- 顶层中央四匝圆角线圈约 56 × 44 mm、0.40 mm 线宽、0.30 mm 净距，蓝油下透出虹膜般的浅蓝环；估算 L≈2.11 µH。
- U1：NXP NT3H2111W0FT1(X)，SO8／SOIC-8 1.27 mm pitch，手焊友好；C1：2.2 pF C0G/NP0 0805，纯无源 RF 模式。
- 背面白丝印保留原邀请函；底层只一条盖油跨接线和两个过孔。
- 正面中央下方增加圆形 NFC TOUCH 徽章，盖住了一部分脸部下方线稿；因此后来改版为 Rev C 的右侧文字旁胶囊。
- 本包为独立生成的原生兼容 Gerber 资料，**不是嘉立创EDA原生 `.eprj2` 工程**；如需原生工程请用 [Rev C](../nfc-rev-c-native/)。

## 归档文件

- [预览 `preview.jpg`](preview.jpg)
- [完整资料包 `ruilema-nfc-rev-b-complete-package.zip`](ruilema-nfc-rev-b-complete-package.zip)：制板与贴片 Gerber、BOM、布局 JSON、正反面预览与掩模、NDEF 有效载荷、监听脚本、生成脚本与详细设计说明。

当前推荐版本：[NFC 触启版 Rev C · 嘉立创EDA原生工程](../nfc-rev-c-native/)。
