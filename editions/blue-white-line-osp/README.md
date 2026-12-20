# 青花线稿纯单色版 · 普通丝印／OSP

![蓝油白字线稿版双面预览](preview-blue.jpg)

> 如果全彩版是一张彩色下午茶请柬，这版就像画在钴蓝釉白描瓷器上的青花稿／蓝晒工程图：白油墨单色线稿，用普通丝印工艺就能做，不需要彩印专用层，不需要沉金，也没有任何元器件。

## 设计

- **正面**：从原画提取、平滑和细化的眼睛轮廓线——睫毛、虹膜分块、高光、泪滴、下睑；大面积钴蓝是阻焊背景，细白线是普通丝印。右侧竖排 `瑞了吗?` 仍为 STHUPO 圆润实心白字，上下配小型星饰。
- **背面**：把邀请函、人物、茶具、花框、珍珠链、流苏、丝带、手写体 `Invitation`、两行中文与 `Sandrone` 转为白色版画式轮廓线。部分渐变转成断续轮廓是线稿化语言，并非官方矢量原稿。
- **挂耳**：背面视觉左上为专门重画的十二瓣旋转玫瑰窗纹章，中心是白色丝印孔环，外围细线圈、花瓣波纹、珠点层叠；与全彩版蓝金玫瑰扣形成单色／彩色姊妹设计。

![绿油白字替代配色；同一套Gerber通用](preview-green-variant.jpg)

## 文件

| 文件 | 说明 |
|---|---|
| [蓝油白字预览 `preview-blue.jpg`](preview-blue.jpg) | 主推配色，双面外观 |
| [绿油白字示意 `preview-green-variant.jpg`](preview-green-variant.jpg) | 同一套白丝印 Gerber 的替代阻焊效果；若券只包绿油可用 |
| [普通制板包 `ruilema-blue-white-osp-gerber.zip`](ruilema-blue-white-osp-gerber.zip) | 真普通双面丝印 RS-274X：GTO、GBO、GKO、GTL、GBL、GTS、GBS、GDD、附注；无加密彩色层 |
| [完整交付包 `ruilema-blue-white-complete-package.zip`](ruilema-blue-white-complete-package.zip) | 普通制板包、解压后九件套、蓝／绿预览、4000 px 线稿母版与可再编辑黑白掩模、Python 生成脚本、详细说明 |

## 工艺与兼容性

- 2 层 FR-4、100 × 59.3 mm、1.6 mm、1 oz；**普通字符打印或网版印刷（免费档）**，白字；OSP／抗氧化，不需要沉金；不选彩印、SMT、钢网或阻抗。
- 蓝油＋白字为主打青花观感；绿油＋白字是翡翠稿纸风；白油黑墨也能工作。颜色主要由阻焊与普通字符油墨决定，同一套 Gerber 可换配色。
- 普通 `Gerber_TopSilkscreenLayer.GTO`／`Gerber_BottomSilkscreenLayer.GBO` 由独立脚本从单色掩模用 Ø0.160 mm 圆形光圈、密集错位描线生成；约 0.18–0.22 mm 设计线宽，目标成品不低于 0.15 mm。底层 Top-view 为镜像，实际翻面阅读正常。
- 已用 PyGerber 严格解析并渲染 GTO、GBO、GKO，ZIP CRC 正常。未声称做过嘉立创EDA原生项目或完整官方 DRC；这一版的原始可编辑素材是位图掩模、脚本和标准 Gerber，而不是 `.eprj2`。若想用原生 EDA 工程，请见 [彩色版](../color-enamel/) 或 [NFC Rev C](../nfc-rev-c-native/)。
- 线稿版无焊盘、无器件、无 BOM。线稿包内 `scripts/` 在来源目录中原位于 `_work/`，是独立转换器，不依赖私有在线服务。
