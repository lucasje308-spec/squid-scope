# SquidScope · 夜海图谱

**[打开复核工作台](https://lucasje308-spec.github.io/squid-scope/?v=2)　·　[一键演示](https://lucasje308-spec.github.io/squid-scope/?v=2&tour=1&df=1)　·　[English demo](https://lucasje308-spec.github.io/squid-scope/?v=2&lang=en&tour=1&df=1)**

[![真实的西北太平洋地形，叠加模拟灯光和示意轨迹。点击试用交互地图。](assets/preview.png)](https://lucasje308-spec.github.io/squid-scope/?v=2&df=1&tour=1)

同样的复核名额，改变海格排序和跨区排期，会把注意力移到哪里？

- **[改信号](https://lucasje308-spec.github.io/squid-scope/?v=2&z=1)**　点海格，拖动金色灯光和蓝色历史 AIS 滑条，观察区内排名和入选范围。
- **[调名额](https://lucasje308-spec.github.io/squid-scope/?v=2&m=5)**　把 B 标签拖到 A，或用加减号。另一个月会反向调整，保证每月总量和各区全年总量不变。
- **[同图对照](https://lucasje308-spec.github.io/squid-scope/?v=2&sw=1)**　移动卷帘，或点对照表中的任一方案。换查格数是相对灯光均分方案新纳入的海格数。紫色箭头表示同区替换，青色虚线表示跨区替换。箭头仅连接清单中被替换的海格。
- **演示和分享**　拖动底部月份或播放全年，复制当前方案的链接，或导出带模拟标识的 PNG。桌面端可用 1、2、3 切换排序，C 开关卷帘，D 开关差异，Esc 退出。选中区域标签后，按 Shift 与另一区字母可转移一个名额。

### Real geography, simulated signals

The map links ranking within regions to scheduling across regions. [Adjust the signals](https://lucasje308-spec.github.io/squid-scope/?v=2&lang=en&z=1), move a review slot between tags, then [compare plans on the same map](https://lucasje308-spec.github.io/squid-scope/?v=2&lang=en&sw=1). Each transfer is balanced in another month. Counts describe substitutions relative to a lights-only ranking with even quotas.

**Scope** · The site is a teaching demonstration. All lights, tracks, candidate cells, schedules and scores are synthetic. Neither the paper's experiments nor its code, models or unpublished figures are included. No live vessel feed or prediction service is connected. All interactions stay in the browser.

**公开范围**　底图展示真实地形。海格、信号、排序和排期均为演示示例，不能用作实际作业建议。公开仓库只含交互网页、标志、预览图和说明。下载后直接打开 `index.html` 即可离线操作。

**Map credits** · Made with [Natural Earth 1:10m land](https://www.naturalearthdata.com/downloads/10m-physical-vectors/10m-land/). Relief rendered from NOAA National Centers for Environmental Information, [ETOPO 2022 15 Arc-Second Global Relief Model](https://doi.org/10.25921/fd45-gt74), accessed 14 December 2026. Only the shaded basemap and coastal mask are embedded in the page.
