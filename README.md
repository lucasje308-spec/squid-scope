# SquidScope · 画出灯光和船迹，先查哪片海？

**[在海图上自己画](https://lucasje308-spec.github.io/squid-scope/?v=6)　·　[加载可编辑的示例](https://lucasje308-spec.github.io/squid-scope/?v=6&example=1)　·　[English](https://lucasje308-spec.github.io/squid-scope/?v=6&lang=en)**

最多能核查三处海域，应该优先看哪里？我们的研究用机器学习结合卫星夜光与渔船历史航迹，帮助监测员安排各海区的鱿钓作业核查。

[![手绘灯光和船迹，规划核查区域的示意图](assets/preview.png)](https://lucasje308-spec.github.io/squid-scope/?v=6)

1. 选「点灯光」，在海面点击或拖动。选「画船迹」，按住画曲线，或依次点起点和终点。两种线索可以任意添加。
2. 点「生成核查方案」。地图会标出建议核查的区域。点编号可以看圈内有多少簇灯光、多少条船迹。
3. 点「只看灯光」，观察不使用船迹选址时会查哪里。再点「继续绘制」，改变灯光或船迹，重新规划。

可以撤销上一笔，也可以清空重画。键盘用户可在画布上用方向键移动，按回车点灯或设置船迹两端，按 Esc 取消。绘图仅保存在当前页面内存中，刷新即清空。下载 `index.html` 后也可离线使用。

### 演示如何选址

屏幕中的地形真实，灯光、船迹和核查安排均为模拟。网页用一条可复算的规则展示研究思路。论文的模型、实验结果、原始数据和研究代码均未发布。

- 画布内部为 360 × 288 单位。灯光笔每隔 11 单位放置一簇灯光，点击一次放置一簇。每簇用中心的一个光点计分。船迹沿长度均匀取样，每段不超过 4 单位，使用线段中点。陆地上的信号不计入。
- 候选圆心包括间距 18 单位的海上格点，以及两类信号各自在 28 单位方格内的局部中心。海岸边缺少候选时补入相应海面点。每圈半径固定为 36 单位。
- 从这些候选中求覆盖率最高的组合，最多选三处。光点覆盖率和船迹采样点覆盖率各占一半。只有一种输入时只计算该项。重复圈入的同一点只计一次，得分相同优先少圈一处。屏幕百分比四舍五入。
- 「只看灯光」按光点单独选址，仍用原图的两类线索计算总覆盖率，方便比较。覆盖率衡量画出的信号，无法据此推算实际渔获、作业时长、节油或经济效益。

### Draw your own map

Tap or drag to add lights. Switch to tracks and draw a path, or tap its endpoints. Ask the page to propose up to three review areas. Select a number to inspect its signals. Compare the result with a plan based on lights alone, then edit your drawing and try again.

This interactive illustration optimises coverage of your drawn signals across a finite set of equal-radius circles. Light and track coverage receive equal weight when both are present. Overlaps count once. The map uses real terrain and simulated inputs. No research data, research code or fitted model is included.

Map credits · [Natural Earth 1:10m land](https://www.naturalearthdata.com/downloads/10m-physical-vectors/10m-land/) and NOAA National Centers for Environmental Information, [ETOPO 2022 15 Arc-Second Global Relief Model](https://doi.org/10.25921/fd45-gt74).
