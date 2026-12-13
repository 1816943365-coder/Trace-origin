[![Trace-origin 追溯本源，数学建模选图与论文资源库](docs/cover.png)](https://1816943365-coder.github.io/Trace-origin/)

# Trace-origin · 数学建模选图与论文资源库

**[打开网站](https://1816943365-coder.github.io/Trace-origin/)　·　[逐问选图](https://1816943365-coder.github.io/Trace-origin/#analyze)　·　[换一种图](https://1816943365-coder.github.io/Trace-origin/#remix)　·　[学术绘图库](https://1816943365-coder.github.io/Trace-origin/#figures)　·　[版本记录](releases/v3.5.md)**

拿到数学建模赛题，每一问该画什么图？写到论文结果部分，怎样让读者看清两组数据的差距？Trace-origin 支持按小问选择图表，也能用同一份数据对比不同画法。**本地选图和绘图无需注册，也不用 API Key。**

A browser-based mathematical modeling toolkit for CUMCM and MCM/ICM teams. Compare chart designs, explore worked examples and export figures as SVG or PNG. The interface and paper collection are in Chinese.

## 先试一个例子

五个方案的运输成本是 **46、51、32、49、28 万元**。柱状图能看出总成本。如果想让读者比较 46、49 和 51 万元之间的差距，可以试试克利夫兰点图。

[![同一份运输成本数据的柱状图、点图、棒棒糖图和横向条形图轮播](docs/remix.gif)](https://1816943365-coder.github.io/Trace-origin/#remix)

1. 打开 [换一种图](https://1816943365-coder.github.io/Trace-origin/#remix)，选「类别对比」，展开「换成我的数据」。
2. 复制下方五行数据和表头，点「应用数据」，也可以导入 [示例 CSV](https://raw.githubusercontent.com/1816943365-coder/Trace-origin/main/docs/transport.csv)。
3. 试选点图或棒棒糖图，调整配色和标签，下载 SVG 或高清 PNG。

```csv
方案,运输成本（万元）
方案一,46
方案二,51
方案三,32
方案四,49
方案五,28
```

[查看静态对比图](docs/compare.png) · [查看可缩放的 SVG 示例](docs/cost-dot.svg)

## 按比赛进度找工具

| 你在做什么 | 从哪里开始 | 你能得到什么 |
| --- | --- | --- |
| 阅读赛题 | [逐问选图](https://1816943365-coder.github.io/Trace-origin/#analyze) | 拖入题目或粘贴题面，按小问查看推荐图型、使用位置和画法 |
| 查找论文先例 | [论文库](https://1816943365-coder.github.io/Trace-origin/#papers) | 在 66 篇数学建模论文中查找参考案例 |
| 挑选图表 | [学术绘图库](https://1816943365-coder.github.io/Trace-origin/#figures) | 浏览学术图表示例，查看适用场景和示例数据 |
| 修改论文插图 | [换一种图](https://1816943365-coder.github.io/Trace-origin/#remix) | 导入 CSV 或粘贴 Excel 表格，比较不同画法。也支持读取 DOCX 中保留完整缓存的原生图表 |

## 想换掉论文里的一张图？

打开「换一种图」，上传原图，点「DeepSeek 看图选图」。可以直接描述你希望读者注意什么。

> 五个方案的成本比较接近。请保留具体金额，突出差距，兼顾黑白打印。

系统最多展示三种替代画法。每张卡片会说明为什么推荐、放在哪里和怎么画。下面是使用模拟回复制作的流程示意，实际结果取决于输入图片和模型。

![DeepSeek 看图选图操作示意，从选择图片到核对标注、导出插图](docs/deepseek.gif)

**数据与费用**　只有确认发送后，看图功能才会将图片、偏好和可选图型清单直发 DeepSeek，并使用个人 API Key 计费。页面不保存密钥。逐问选图另有可选的团队口令模式。请先核对比赛规则，裁去敏感信息，不要在反馈里提交密钥、论文原文或未公开的赛题。

**准确性**　图中标注需要逐项核对。没有完整标注时，预览会使用示例数据。截图估读适用于线性坐标轴，可能产生误差，定稿请对照原始数据。

## 本地使用与反馈

下载 [index.html](https://raw.githubusercontent.com/1816943365-coder/Trace-origin/main/index.html) 并用浏览器打开即可试用本地绘图。完整的论文附件、云端功能和在线统计需要访问相应网络资源。网页引用的第三方组件见 [licenses.txt](licenses.txt)，论文及赛题的使用说明见 [团队与版权说明](https://1816943365-coder.github.io/Trace-origin/#about)。

如果它帮你选好了一张图，欢迎点 **Star** 收藏。想添加新图型或遇到问题，可以 [提交反馈](https://github.com/1816943365-coder/Trace-origin/issues/new/choose)。描述你想展示的差异，附几行模拟数据，就能帮助我们复现。

<details>
<summary>Star 趋势（第三方统计，早期数据可能为空）</summary>

[查看 Trace-origin 的 Star 历史](https://www.star-history.com/#1816943365-coder/Trace-origin&Date)

</details>
