# Foundation 2 - 网络爬虫与数据分析

> [!NOTE]
> 预计耗时：30 天

## 学习目的

AI 的训练来源是大量的数据，获取数据有两种方式，第一种是直接下载已有的数据集，第二种是利用网络爬虫爬取想要的数据。

与此同时，学习 AI 离不开数据分析，数据分析有三个最基本的工具：NumPy、Pandas 和 Matplotlib。

NumPy 是批量数值计算的基础库，对于理解向量化编程思想非常重要。

Pandas 可以理解为 Excel 的编程版。

Matplotlib 是 Python 生态中比较经典的可视化工具。

虽说未来我们会使用更高级的工具来替代 NumPy，但向量化的编程思想往往是基于 NumPy 的。

## 学习内容

- 爬虫初步学习
  - 网页抓包工具的使用
  - 网络请求的处理（`requests` / `httpx` 库的使用，以及基本的异步并发与加速比概念）
  - 数据的提取（XPath、bs4、……）
  - 操控浏览器（Playwright / DrissionPage / Selenium）的使用
  - 基本 API 调用

- 数据分析基本工具学习
  - NumPy 的基本应用：
    - 矩阵的基本操作
    - 广播机制
    - 简单图像处理
  - Pandas 的深度应用：
    - 数据读取与写入（`read_csv`、`to_csv` 等）
    - 数据清洗（处理缺失值、重复值、异常值）
    - 数据筛选与高级索引（`loc`、`iloc`、布尔索引）
    - 数据的处理与变换（`groupby`、`apply`、`merge`）
  - 数据可视化入门：
    - 学习使用 `matplotlib` 绘制常见的统计图形。
    - （选学）了解 `plotly`、`pyecharts` 等更现代、更具交互性的可视化库。

## 学习要求

- 爬虫不求深挖（毕竟我们不是专门搞爬虫的），能做到这几件事就行：用 `requests` 发请求、用 XPath / bs4 等提取数据、用浏览器自动化工具（Playwright / DrissionPage，或较老的 Selenium）应对反爬，以及看懂文档或抓包直接调 API。
- 掌握 `httpx` 异步并发的基本写法（配合 `asyncio.Semaphore` 控制并发度），并通过作业 1 理解 I/O 密集型任务与加速比。
- 数据分析重点在熟练用工具而不是推算法原理：会用 NumPy 做数组创建、广播和向量化运算（能不用循环就不用）；会用 Pandas 读写入、清洗、筛选和分组聚合；会用 Matplotlib 画出折线图、柱状图、散点图等基础图表。

## 推荐教程与参考资料

### Python 爬虫

爬虫推荐的教程包含内容较多，根据考核需求自行选择。

1. [B 站视频](https://www.bilibili.com/video/BV1Yh411o7Sz)（观看到「药企实战」实战之前即可，注意其中 Ajax 相关的讲解）
2. [50 分钟超快速入门 Python 爬虫](https://www.bilibili.com/video/BV1EHdUYEEEj)
3. [Python3 网络爬虫开发实战教程](https://cuiqingcai.com/5052.html)
4. [XPath 教程](https://www.runoob.com/xpath/xpath-syntax.html)
5. 浏览器自动化教程：[Playwright Python](https://playwright.dev/python/)、[Selenium](https://www.selenium.dev/documentation/)
6. 异步并发与请求库：[httpx 官方文档](https://www.python-httpx.org/)、[Python asyncio 文档](https://docs.python.org/zh-cn/3.12/library/asyncio.html)
7. DevTools 的使用（[Edge](https://learn.microsoft.com/zh-cn/microsoft-edge/devtools-guide-chromium/elements-tool/elements-tool)、[Chrome](https://developer.chrome.com/docs/devtools?hl=zh-cn)）

### 数据分析工具教程

1. NumPy 速成（CS231n）：[Python NumPy Tutorial](https://cs231n.github.io/python-numpy-tutorial/)

2. 菜鸟教程（中文）：
   - [Pandas 教程](https://www.runoob.com/pandas/pandas-tutorial.html)
   - [NumPy 教程](https://www.runoob.com/numpy/numpy-tutorial.html)

3. Kaggle（Kaggle Learn）：
   - [Kaggle Learn](https://www.kaggle.com/learn)
   - Pandas 和 Data Visualization 这两门课，非常适合动手学习，强烈推荐。

4. 深度探索（学有余力）：
   - [UC Berkeley Data 8](https://www.data8.org/)：伯克利大学数据科学入门课。
   - [UC Berkeley Data 100](https://ds100.org/)：更深入的数据科学原理与技术。

5. 官方手册：
   - [Pandas 官方文档](https://pandas.pydata.org/docs/)
   - [NumPy 官方文档](https://numpy.org/doc/stable/)

## 作业 - 爬虫

本轮作业的重点在于实现核心功能并成功运行，不必在细节上追求完美，更鼓励你大胆尝试，让程序先跑起来，can run is ok。

### 作业 1 - 爬取福大教务通知

网址：[https://jwch.fzu.edu.cn/jxtz.htm](https://jwch.fzu.edu.cn/jxtz.htm)

**Baymaxwish** 从小就有一个黑客梦，但是奈何死活学不到那种动动手指就可以黑掉别人手机的技术，这让他试图**偷窥浏览记录**的伟大愿景无法实现。

但是偶然一天，他发现了**爬虫**这个可以自动爬取网页上的数据的好玩技术。

疯狂地往各种网站发送请求并爬取大量信息的感觉……

让他觉得自己像一名真正的「**黑客**」一样。

「这不就是黑客吗！」

于是，为了成为一名顶尖「**黑客**」，他向某 211 大学的教务处发起了「攻击」。

以下是你的任务：

1. 获取教务通知及其具体内容（至少 500 条，我们要进行数据分析所以越多越好 :smirk:）
2. 提取通知信息中的「通知人」（如：质量办、计划科）、标题、日期、详情链接
3. 爬取通知详情的 HTML，可能存在「附件」，提取附件名、附件下载次数、附件链接
4. （bonus）将附件爬取下来
5. 上述内容一律要去除回车、括号等无用符号
6. 将爬取内容存储到 CSV 文件中
7. 改用 `httpx` 异步爬取，尽可能快地获取所有数据，要求越快越好，并简单计算一下加速比 $S = T_{\text{sync}} / T_{\text{async}}$

如，对于 [关于 2026 年元旦放假课程调整的通知](https://jwch.fzu.edu.cn/info/1036/14431.htm) 而言，你需要最终爬取以下内容：

```txt
通知人：教学运行
标题：关于 2026 年元旦放假课程调整的通知
发布时间：2025-12-29
详细链接：https://jwch.fzu.edu.cn/info/1036/14431.htm
正文：（略去，但你应该爬取）
附件信息：（留空）
```

当然这只是示例，你需要将之转为 csv 格式。

> [!TIP]
> 使用校园网爬取不会遭到任何反爬机制。实际项目中，像作业 1 这样完全没有反爬机制的情况非常少见，你更多会遇到作业 2 - 4 及 bonus 中描述的场景。
>
> 此外，对于附件下载次数等动态加载的内容，requests 是无法获取到的，你需要使用 Ajax 请求来获取，在这轮不可以使用浏览器模拟工具来获取。
>
> 思考：爬下来一个数据就存进文件中和爬完之后再批量存入文件中有什么差别？如果在爬虫程序进行到一半的时候网络连接中断应该怎么办？请思考这个问题并根据这段文字修改你的爬虫程序。

### 作业 2 - 使用操控浏览器的方法爬取知乎话题

网址：[知乎](https://www.zhihu.com/topic/19554298/top-answers)

「城里的图书馆，书又多又厚，看完一本要好久好久……可莉听说，在一个叫『知乎』的神秘地方，藏着好多好多『亮闪闪的宝物』！里面有关于『蜥蜴能不能被炸晕』和『最好的炸鱼地点』的超级大秘密！」

可莉挥舞着小拳头，眼睛里闪烁着好奇的火花。

但那个地方被一个看不见的「风墙」保护着，直接跑过去（requests）会被弹回来！琴团长说，那需要一种叫浏览器自动化的「温和」办法，就像派一个会隐身的嘟嘟可，悄悄地飞进去，把里面的「宝物」一个一个地抄在小本本上拿回来。

知乎是一个神秘的地方，有的板块大佬云集，有的板块满是糟粕，但无一例外的是，它们都具有较强的反爬机制，因此寻常的 requests 请求很容易被 ban。

于是操控浏览器的方法应运而生，通过操控浏览器可以有效避免反爬。

以下是你的任务：

0. 学习 Playwright / DrissionPage，学有余力可以了解更为古老的 Selenium
1. 仅要求对一个话题进行爬取（爬取 10 条问题，每个问题爬取 10 条回答即可），学有余力的可以从 [话题广场](https://www.zhihu.com/topics) 开始爬。
2. 将爬取内容存储到 CSV 文件中，格式为：问题名、问题具体内容、回答信息（只需要留下纯文字），学有余力的可以把评论也保留下来。

> [!TIP]
> 登录知乎可以采用扫码的方式，将拿到的 cookie 保存为 json 复用。
> 阅读 [免费额度秒变 40 万债务？学生误泄 Gemini API 密钥背上巨额账单](https://news.qq.com/rain/a/20250928A049ZA00) 思考 cookie 泄露的后果。
> 阅读 [git-study](../../commit/git-study.md) ，思考你的 cookie 应该放在哪。

### 作业 3 - 通过抓取接口爬取开源之夏 2026 项目列表

网址：[https://summer-ospp.ac.cn/org/projectlist](https://summer-ospp.ac.cn/org/projectlist)

[柠檬味氨水](https://github.com/weijianxian) 是一只可爱的猫娘，她对 bs4 的不优雅颇有微词。碰巧她曾经写过开源之夏，所以她知道，直接去解析那个网页的 HTML，就像在一大团乱糟糟的毛线球里找线头一样，真是太麻烦了喵！才不要用那种笨办法呢！(｡･`ω´･｡)

她记得很清楚，开源之夏的网站前端背后，藏着一个可以直接返回项目列表的整洁接口。我们只要找到那个接口，就能拿到干干净净、排排坐好的 JSON 数据，这才是最聪明的做法呀~♪

有些网页使用了前后端分离的技术，直接使用 requests 等库是无法获取到网页内容的，而使用浏览器模拟工具又显得过于重型。

幸运的是，这类网站一般会通过接口与后端进行数据交互，我们可以通过在浏览器控制台的 Network 中找到这些接口并进行请求，从而获取到我们想要的数据。

以下是你的任务：

1. 通过浏览器抓包工具找到开源之夏项目列表的接口，并使用 requests 等库进行请求，获取到项目列表
2. 获得每个项目的项目名、项目难度、技术领域标签
3. 获取每个项目的具体信息，包括项目简述、项目产出要求
4. 下载项目申请书的 PDF（bonus）

### 作业 4 - Open-Meteo

[2025 电工杯](https://new.saikr.com/vse/EECMCM2025) A 题的第三问要求结合天气数据分析，聪明的 [Gemini](https://gemini.google.com/) 为 ShaddockNH3 找到了一个好用的天气数据查询网站——

[Open-Meteo](https://open-meteo.com/en/docs/historical-weather-api)

该网站可以一次性获取许多天气数据，本次任务要求是只允许发起一次请求，来获取福州大学旗山校区（经度：119.198，纬度：26.05942）2024 年 1 月至 12 月的以下数据，并保存为 CSV 文件：

每小时天气变量（Hourly Weather Variables）：

- `temperature_2m`（温度，2 米）
- `relative_humidity_2m`（相对湿度，2 米）
- `apparent_temperature`（体感温度）
- `precipitation`（降水，雨 + 雪）
- `weather_code`（天气代码）
- `cloud_cover_total`（总云量）
- `wind_speed_10m`（风速，10 米）
- `wind_direction_10m`（风向，10 米）
- `shortwave_radiation_instant`（短波太阳辐射 GHI，即时）
- `is_day`（是白天还是黑夜）

每日天气变量（Daily Weather Variables）：

- `temperature_2m_mean`（平均温度，2 米）
- `temperature_2m_max`（最高温度，2 米）
- `temperature_2m_min`（最低温度，2 米）
- `precipitation_sum`（降水量）
- `sunshine_duration`（日照时长）

> [!TIP]
> 你可能需要科学环境才能访问此网站。
>
> 如果你觉得作业 4 太简单了，可以来看看 bonus 任务。

### Bonus - 爬取 B-Wiki 界面

网址：[https://wiki.biligame.com/blhx/%E5%88%86%E7%B1%BB:%E6%96%B9%E6%A1%88%E8%88%B0%E5%A8%98](https://wiki.biligame.com/blhx/%E5%88%86%E7%B1%BB:%E6%96%B9%E6%A1%88%E8%88%B0%E5%A8%98)

为了完成 ShaddockNH3 设计的 Agent 最终完整版项目，可怜的 [Gemini](https://gemini.google.com/) 被当成黑奴一样，天天被 ShaddockNH3 驱使着爬取 Wiki 的内容。

Wiki 是一个开放的知识库，通常由社区成员共同维护和编辑。它允许用户创建、修改和链接页面，以便共享信息和知识。Wiki 通常具有版本控制功能，可以跟踪页面的历史变化，并允许用户回滚到之前的版本。

API 是应用程序编程接口（Application Programming Interface）的缩写，是不同软件系统之间进行交互和通信的桥梁。它定义了一组规则和协议，允许一个软件应用程序访问另一个软件应用程序的功能或数据，而无需了解其内部实现细节。

事实上，在大多数情况下，爬虫不需要从零开始编写，而是可以直接使用网站提供的 API 进行数据获取。

以下是你可能需要用到的资料：

- [https://wiki.biligame.com/blhx/api.php](https://wiki.biligame.com/blhx/api.php)
- [MediaWiki](https://www.mediawiki.org/wiki/API:Action_API)

你的任务是通过 Wiki 的 API 获取 Wiki 中「方案舰娘」分类下的所有页面，不需要整理文本（洗数据非常麻烦，直接获取原始数据即可）。

你可能会遇到以下问题：

1. 比较抽象的是，Wiki 页面虽然显示允许爬虫，但某些类别的具体参数只有管理员才能访问。因此，你可以使用抓包工具，或通过试参、阅读相关文档来确认具体页面信息。
2. ~~当你实在找不到 API，红温了，直接上操控浏览器~~
3. API 的访问需要遵循礼仪，如 Wiki 的 API 建议每次访问间隔 1 秒以上，且当服务器繁忙时，最长等待 5 秒，否则放弃请求。此外，不可以采用并行请求的方式，否则会被 ban 掉 IP。
4. 如果你想从头开始做，不要看下面的内容。这里直接给出请求头，category 是「方案舰娘」：

```python
API_URL = "https://wiki.biligame.com/blhx/api.php"
OUTPUT_DIR = "name_you_like"

HEADERS = {
    'User-Agent': 'MyCrawler/1.0 (contact: your_email@example.com)',
    'Accept-Encoding': 'gzip',
}

CATEGORY_PREFIX_MAP = {
    "Category:方案舰娘": "PR",
}
```

以及请求参数

```python
params = {
    "action": "query",
    "list": "categorymembers",
    "cmtitle": category,
    "cmlimit": "500",
    "format": "json",
    "formatversion": "2",
    "maxlag": "5"
}
```

### Bonus - 历年培养方案

众所不周知，西二在线拥有福州大学转专业群的名义管辖权，但也只是名义。

不过既然挂了这个名，总得做点实事，毕竟飞跃手册就是西二在线创办的。

对想转专业的学弟学妹来说，了解一个专业最差的方式之一，就是阅读培养方案；但反过来说，培养方案又是最直接、最成体系的参考资料。

于是就有了这个看似简单其实很难的任务：爬取福州大学近二十年所有专业年份的培养方案。

这份作业技术上并不难，难的是思路。

> 提示：去各个学院爬他们的官网这条路是走不通的，可以尝试从福大高考高招获取历年专业代号。拿到代号之后，后续可以自己思考。

## 作业 - 数据分析

期末周的图书馆里，空气都变得好沉重呀……(´-ω-`) 每个人都埋在厚厚的书山里。但是呀，只要再坚持一下下，闪闪发光的寒假就要来临了哦！♪

[Cai](https://github.com/ACaiCat) 也是一只可爱的小猫娘，她也碰到了自己的「期末大魔王」！(＞人＜;) 她想整理一大堆从魔法森林里收集来的「闪光猫薄荷」（数据），想找出哪一种最受大家欢迎。她试着用最基础的魔法（纯 Python 的循环）一个一个地去数、去比较……结果呀，太阳都快下山了，她的小本本上才记了不到一小半，爪子都算酸了，真是让人着急呀！

此时，一个路过的魔法师告诉了 [Cai](https://github.com/ACaiCat) 一个秘密：

日常使用的 Python 语言，作为一门解释型语言，虽然具有极高的灵活性与易用性，但在执行大规模数值计算时，其运行速度往往成为性能瓶颈。为了解决这一问题，前人采用性能更为卓越的 C 语言，开发了一系列专为数据分析和科学计算而设计的高性能库，其中最具代表性的便是 NumPy 与 Pandas。

我们不需要关心这些库的底层实现，只需要了解背后运行的机理以及如何调用这些工具即可。因此，本轮作业不要求实现得非常精细，主要是工具的运用，会用就行了。

### 作业 1 - 福大教务处情报分析任务（Pandas）

将上面爬虫部分作业 1 爬取到的数据进行分析与可视化，你需要完成以下任务：

1. 请使用 Jupyter Notebook 的形式完成你的代码与分析报告，这能让你的分析过程一目了然
2. 「通知人」都有谁？统计所有出现过的「通知人」，并计算他们各自发布的通知数量占总数的比例
3. “课程调整”类的通知总共多少条，具体内容是什么？你需要将其筛选并且将之放入另一个 csv 文件
4. 附件下载次数与通知人的关系？分析附件的下载次数与通知人是否存在某种联系。比如，是不是某些特定部门发布的通知，附件下载量总是特别高
5. 通知发布的高峰期？统计每天发布的通知数量，分析一下，通常在学期的哪个时间段，通知会变得特别密集
6. 自由探索。根据你对数据的好奇心，自行思考一个你感兴趣的问题，并进行数据分析。（例如：通知的标题长度和阅读量 / 下载量有关吗？标题中出现哪些关键词会更受关注？）
7. 图表可视化。尝试使用 `matplotlib` 或其他可视化工具，将你在问题 3 和 4 中的分析结果以图表的形式呈现出来

> [!TIP]
> 对于爬虫部分作业 1 没爬取到的东西，可以不要求分析。

### 作业 2 - Logistic 函数（Matplotlib）

生物必修二里，有一张关于种群数量分析的「S」形曲线图，那条美丽的曲线就是大名鼎鼎的 Logistic 函数，它的数学表达式是：

$f(x) = \frac{L}{1 + e^{-k(x-x_0)}}$

其中：

- `L` 代表曲线的饱和值（最大值）。
- `k` 代表曲线的陡峭程度。
- `x0` 代表 S 形曲线中点的位置。

本次作业要求你完成这个函数的绘制。

1. 请使用 `matplotlib` 绘制一个标准的 Logistic 函数图像，其中参数设置为：`L=1`、`k=1`、`x0=0`。
2. 为了更好地理解，请尝试在同一张图或多张子图中，绘制不同 `L`、`k`、`x0` 参数下的 Logistic 函数，并用图例或文字简单说明，改变每个参数是如何影响函数形状的。

> [!TIP]
> 其实这个函数在深度学习里经常被使用到。

### 作业 3 - 矩阵操作

#### 作业 3.1 - numpy 的基本使用

你需要按照以下要求完成任务：

1. 数组创建：创建一个形状为 `(10, 10)` 的 NumPy 数组，命名为 `data_matrix`，使其包含从 0 到 99 的连续整数。
   - 应使用 `numpy.arange` 和 `numpy.reshape` 方法完成。

2. 子矩阵提取：从 `data_matrix` 中提取出位于中心的 `4x4` 子矩阵。

3. 条件筛选与赋值：
   - 在 `data_matrix` 中定位所有数值大于 75 的元素。
   - 使用布尔索引（Boolean Indexing）将这些元素的值全部重置为 0。此操作禁止使用任何形式的显式循环。

4. 向量化运算：对上一步处理后的 `data_matrix` 进行整体缩放，将矩阵中的所有元素乘以 `0.8`。此操作应直接在原数组上（in-place）完成。思考，再进行这一步之前，你应该对矩阵做什么操作？

5. 数据聚合与定位：
   - 找出最终矩阵中的最大值。
   - 确定该最大值在矩阵中的行和列索引。
   - 提示：可结合使用 `numpy.argmax` 和 `numpy.unravel_index` 来高效完成定位。

#### 作业 3.2 - 广播机制与向量化距离计算

考察对 NumPy 特性——广播（Broadcasting）机制的理解与应用，以实现高效的向量化计算。

你需要按照以下要求完成任务：

1. 数据生成：
   - 创建数组 `points_A`，形状为 `(5, 2)`，代表 5 个点的二维坐标。
   - 创建数组 `points_B`，形状为 `(8, 2)`，代表另外 8 个点的二维坐标。
   - 两个数组的数据均使用 `numpy.random.randint` 在 `[0, 100]` 区间内随机生成。

2. 距离矩阵计算：
   - 计算 `points_A` 中每个点到 `points_B` 中每个点的欧几里得距离，最终生成一个形状为 `(5, 8)` 的距离矩阵 `distance_matrix`。
   - `distance_matrix[i, j]` 应表示 `points_A[i]` 与 `points_B[j]` 之间的距离。
   - 核心要求：此过程严禁使用任何形式的显式 `for` 或 `while` 循环。必须利用 NumPy 的广播机制完成。
   - 提示：考虑使用 `numpy.newaxis` 或 `numpy.reshape` 调整数组维度以触发广播。欧几里得距离公式为 $\sqrt{\sum(p_i - q_i)^2}$。

3. 轴向数据聚合：
   - 对于 `points_A` 中的每一个点，从 `distance_matrix` 中找出其与 `points_B` 中所有点的最小距离。
   - 结果应为一个长度为 5 的一维数组。
   - 提示：研究 `numpy.min` 函数的 `axis` 参数。

4. 复合条件查询：
   - 找出 `points_B` 中，与 `points_A` 中至少一个点的距离小于 20 的所有点的索引。
   - 提示：综合运用布尔掩码、`numpy.any` 以及 `numpy.where`。

#### Bonus - 图像数据的数组表示与操作

你需要按照以下要求完成任务：

1. 数据初始化与维度变换：
   - 首先，通过 `numpy.random.randint(0, 256, size=(200, 300))` 创建一个二维数组，用以模拟一个 `200x300` 像素的灰度图像 `grayscale_image`。
   - 随后，将此二维灰度图像转换为一个 `(200, 300, 3)` 的三维 RGB 图像 `color_image`，要求 R、G、B 三个通道的数值与原始灰度值完全相同。
   - 提示：可使用 `numpy.stack` 或其他维度扩展技术。

2. 基于矩阵乘法的滤镜实现：
   - 为 `color_image` 实现一个「复古色（Sepia）」滤镜。该滤镜通过对每个像素的 `[R, G, B]` 向量应用一次线性变换实现。变换矩阵如下：

     ```python
     sepia_matrix = np.array([
         [0.393, 0.769, 0.189],
         [0.349, 0.686, 0.168],
         [0.272, 0.534, 0.131]
     ])
     ```

   - 要求：必须使用 NumPy 的矩阵乘法（`@` 或 `numpy.dot`）来完成对整个图像的变换，严禁使用循环遍历像素。
   - 计算结果可能会超出 `[0, 255]` 范围，需使用 `numpy.clip` 函数进行截断。

3. 基于元素级运算的色彩增强：
   - 实现一个简化的「过饱和」效果。其算法步骤如下：
     1. 根据公式 `L = 0.299*R + 0.587*G + 0.114*B` 计算图像每个像素的亮度 `L`（Luminance）。
     2. 对于每个颜色通道 `C`（C 为 R、G 或 B），应用饱和度增强公式 `C_new = L + alpha * (C_old - L)`，其中 `alpha` 为饱和度因子（例如，取 `1.5`）。
   - 核心要求：整个过程必须是向量化的元素级运算。
   - 同样，对最终结果进行 `[0, 255]` 的截断。

4. 利用数组切片添加特效：
   - 为原始的 `color_image` 添加一个宽度为 20 像素的水平渐变边框。
   - 左侧 20 像素的边框应从纯黑（值 = 0）线性渐变到图像的原始像素值。
   - 右侧 20 像素的边框应从图像的原始像素值线性渐变到纯白（值 = 255）。
   - 提示：`numpy.linspace` 可用于生成渐变序列。

5. 结果展示：
   - 使用 `matplotlib` 显示原始图像与处理后的图像，便于直观比较效果。
