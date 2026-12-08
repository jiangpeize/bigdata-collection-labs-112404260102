# 实验四报告：古诗词采集（Scrapy版）

- 班级：数据1241班
- 姓名：江佩泽
- 学号：112404260102
- 实验总学时：4课时（每阶段1课时）
- 第1课时实验日期：2026-12-08
- 第2课时实验日期：2026-12-08
- 第3课时实验日期：2026-12-08
- 第4课时实验日期：2026-12-08
- Python、Scrapy、MySQL实际版本：Python 3.12.3，Scrapy 2.19.0，MySQL 8.4.11，pandas 2.2.3，pymysql 2.2.8
- GitHub原作业仓库链接：（待本人填写并提交原仓库链接）

对应[实验指导书](实验指导书-Scrapy版.md)。四阶段填写这一份报告，最后统一提交。截图放入 `images/`，显示文件名或Notebook单元位置，框出关键代码并用2—3句话解释。只填写真实结果；未完成时填写实际报错和原因。连接密码及认证信息打码。

> 说明：本报告的代码、数据与核对结果均为课程 Docker 环境内实际运行所得；12 张真实截图已嵌入下文对应位置，均存放于 `images/`。数据库密码在文中一律以 `******` 打码。

## 第一阶段：建立工程、分析列表（第1课时，单元1—3）

### 1. 环境与工程

- 启动方式：先在 Windows 打开 Docker Desktop 等待引擎启动，运行课程目录的 `start-course.bat` 打开 JupyterLab，再在 JupyterLab → Launcher → Terminal 中执行 `cd`、`scrapy` 等命令。
- Terminal中实际工作目录：`/home/pwuser/workspace/lab04/shici`（建立工程时为 `/home/pwuser/workspace/lab04`）
- `scrapy.cfg` 的位置：`/home/pwuser/workspace/lab04/shici/scrapy.cfg`
- 工程名与爬虫名：工程名 `shici`，爬虫名 `tangshi`
- `scrapy list` 的结果：`tangshi`

**截图：** 版本、工程目录和爬虫名称。

![phase1_01_env.png](images/phase1_01_env.png)

**图注：** Terminal 中 `python --version`、`scrapy version` 的输出，以及 `ls` 显示 scrapy.cfg、shici、data、logs 的工程目录

![phase1_02_scrapylist.png](images/phase1_02_scrapylist.png)

**图注：** `scrapy list` 输出 `tangshi`

### 2. 网页分析与列表解析

| 目标 | HTML位置或属性 | 实际使用的XPath | 为什么这样写 |
|---|---|---|---|
| 一首诗的节点 | `div.typecont` 容器内的 `span` 子元素 | `//div[@class='typecont']/span` | 列表分组容器是 `div.typecont`，每首诗占一个 `span`，用相对路径精确取到这些节点，避免混入标题等其他 span |
| 名称 | 当前 `span` 内 `a` 标签的文本 | `./a/text()` | 诗名是 `a` 标签的文字，`./` 表示从当前 row 节点内部查找 |
| 作者 | 当前 `span` 的直接文本（在 `a` 标签外） | `./text()` | 作者写在 `<a>诗名</a>(作者)` 的括号里，是 `span` 的直接文本节点，不在 `a` 标签内，故不能用 `a/text()` |
| 详情链接 | `a` 标签的 `href` 属性（相对路径，不含域名） | `./a/@href` | 链接保存在 `a` 的 `href` 属性中，`@href` 表示取属性；其值为 `/gushiwen/ts/...` 相对地址，需补域名 |

- 列表页实际地址、状态或跳转：`http://www.bspider.top/gushiwen/ts`，状态码 200，自动跳转到 `http://www.bspider.top/gushiwen/ts/`（补末尾斜杠，属正常跳转）。
- 本轮找到的节点数：整页 320 个，按 `[:10]` 截取后本实验处理前 10 首。
- 为什么作者不能用 `a/text()` 提取：因为作者不在 `a` 标签内部，而是紧跟在 `</a>` 之后、作为 `span` 的直接文本，例如 `<a ...>行宫</a>(元稹)`。若用 `a/text()` 只会取到诗名而取不到作者，必须用 `./text()` 取 `span` 的直接文本。
- 为什么字段提取用 `row.xpath()` 而不是从整张页面重新取第一条：每张页面有多个 `span` 节点，若从整张 `response` 用 `//span/a/text()` 会一次性取回所有诗名，或每次都取到第一条。用 `row.xpath()` 把查找范围限定在当前这一首诗的节点内，才能保证一行对应一首诗、字段一一对应。

**截图：** 一个真实HTML节点、关键XPath和10组名称作者输出。

![phase1_03_html.png](images/phase1_03_html.png)

**图注：** 浏览器开发者工具中“行宫”的真实 HTML 节点 `<span><a href="..." target="_blank">行宫</a>(元稹)</span>`

![phase1_04_print.png](images/phase1_04_print.png)

**图注：** 运行 `scrapy crawl tangshi -s TELNETCONSOLE_ENABLED=False -s LOG_FILE=logs/phase1.log` 后终端打印“列表节点数： 10”和 10 组名称作者，如“行宫 元稹”“登鹳雀楼 王之涣”

真实输出的 10 组名称作者：

| 序号 | 诗名 | 作者 |
|---|---|---|
| 1 | 行宫 | 元稹 |
| 2 | 登鹳雀楼 | 王之涣 |
| 3 | 新嫁娘词 | 王建 |
| 4 | 相思 | 王维 |
| 5 | 杂诗 | 王维 |
| 6 | 鹿柴 | 王维 |
| 7 | 竹里馆 | 王维 |
| 8 | 山中送别 | 王维 |
| 9 | 问刘十九 | 白居易 |
| 10 | 哥舒歌 | 西鄙人 |

## 第二阶段：列表数据与CSV（第2课时，单元4—6）

### 1. Item与输出

- Item中声明的字段：`name`、`author`、`content`、`url`（在 `items.py` 的 `ShiciItem` 中用 `scrapy.Field()` 声明）。
- 本阶段实际赋值的字段：只有 `name` 和 `author`；`content` 留给第三阶段，`url` 本实验不填也不导出。
- `yield item` 所在位置：`tangshi.py` 的 `parse()` 方法中，位于遍历 `rows` 的 `for` 循环内部，每首诗新建并填充一个 `ShiciItem` 后 `yield`。
- 解释 `print()` 和 `yield` 的区别：`print()` 只是把内容打印到终端用于观察，数据不会进入 Scrapy 的处理流程；`yield item` 会把这一条结构化数据交给 Scrapy 引擎，供后续导出器或管道处理。`yield` 写在循环里每次输出一首诗，不会像 `return` 那样在第一首处结束整个函数。

**截图：** Item定义和输出代码。

![phase2_01_item_yield](images/phase2_01_item_yield.png)

**截图说明：** `images/phase2_01_item_yield.png`（上半为 `items.py` 四个 Field 声明，下半为 `tangshi.py` 中 `item = ShiciItem()` 创建、字段赋值与 `yield` 输出的代码）。两图上下拼接并标注来源文件：上半 `ShiciItem` 用 `scrapy.Field()` 声明 name/author/content/url 四个字段；下半 `parse()` 中每首诗新建 Item、填入名称作者，再用 yield 交给 Scrapy。`yield` 在循环内逐条输出，与 `print()` 只显示不输出不同。

### 2. CSV保存与回读

- 实际运行命令：`scrapy crawl tangshi -O data/tangshi_list.csv -s FEED_EXPORT_FIELDS=name,author -s FEED_EXPORT_ENCODING=utf-8-sig -s TELNETCONSOLE_ENABLED=False -s LOG_FILE=logs/phase2.log`
- CSV路径：`/home/pwuser/workspace/lab04/shici/data/tangshi_list.csv`
- 编码与表头顺序：`utf-8-sig`（仅本次 CSV 导出使用，便于表格软件识别中文），表头顺序为 `name,author`。
- CSV回读记录数（不含表头）：10
- 缺失数量与不同名称数量：`name` 缺失 0、`author` 缺失 0；不同名称数 10（无重复）。
- `phase2.log` 的 `item_scraped_count`：10

| 样本 | 诗名 | 作者 | 与网页是否一致 | 差异与处理 |
|---|---|---|---|---|
| 第一条 | 行宫 | 元稹 | 一致 | 无差异 |
| 中间一条 | 杂诗 | 王维 | 一致 | 无差异 |
| 最后一条 | 哥舒歌 | 西鄙人 | 一致 | 无差异 |

**截图：** 实际表头、pandas回读结果及统计。

![phase2_02_csv_check.png](images/phase2_02_csv_check.png)

**图注：** CSV 文件前几行（表头 `name,author`）与 `实验核对.ipynb` 单元6 pandas 回读输出：记录数 10、各列缺失 0、不同名称数 10、`CSV_CHECK_PASS`

## 第三阶段：详情请求与正文（第3课时，单元7—9）

### 1. 请求与数据传递

- 一条真实相对链接：`/gushiwen/ts/shiwenv_45c396367f59`（“行宫”的 href）。
- 补全后的实际请求地址：`http://www.bspider.top/gushiwen/ts/shiwenv_45c396367f59`
- Request中meta的键名和保存的对象：键名 `kk`，保存的对象是当前这首诗的 `item`（已填好 name 和 author）。
- callback指定的方法：`self.parse_detail`。
- 接收Item的位置：`parse_detail()` 中 `item = response.meta["kk"]`。
- 为什么callback后面不加括号：`callback=self.parse_detail` 传的是方法本身这个对象，由 Scrapy 在详情响应返回时再调用它。若写成 `self.parse_detail()` 会在构造 Request 时立即执行，结果是 None，且不符合回调机制。
- 为什么不能用一个全局变量保存“当前诗名”：详情请求是异步的，完成顺序可能与列表顺序不同，全局变量会被后续循环覆盖，导致响应回来时取到的不是这首诗对应的名称。用 `meta={"kk": item}` 让每条请求携带自己的 Item，响应回来时用 `response.meta["kk"]` 精确取回，一一对应。
- 本阶段在哪里输出完整Item，列表回调中原有的 `yield item` 怎样处理：完整 Item 只在 `parse_detail()` 末尾 `yield item` 一次；列表回调 `parse()` 中第二阶段的 `yield item` 必须删除，改为 `yield scrapy.Request(...)`，否则会同时输出“只有名称作者”和“含正文”两组共 20 条记录。

**截图：** 发出Request、传递meta、接收meta及输出Item的代码。

![phase3_01_request.png](images/phase3_01_request.png)

**图注：** `parse()` 中 `yield scrapy.Request(url, meta={"kk": item}, callback=self.parse_detail)` 与 `parse_detail()` 中 `item = response.meta["kk"]`、末尾 `yield item` 的代码

### 2. 正文与JSON核对

- 正文XPath：`string(//div[@class='contson'])`
- 使用 `string(...)` 的原因：正文中含有 `<br>` 换行标签，`//div[@class='contson']/text()` 只能取到 `<br>` 之前的文字（半首诗）；`string(...)` 会把该节点及其所有后代的文字拼接为一个完整字符串，保证 `<br>` 前后的诗句都保留。
- 正文清洗去掉哪些字符，保留哪些内容：去掉换行符 `\n` 和普通空格 ` `（用 `.replace("\n", "").replace(" ", "")`），保留诗句的中文标点（如逗号、句号、问号）以及网站提供的异文注释，例如“(明年一作：年年)”。
- JSON路径：`/home/pwuser/workspace/lab04/shici/data/tangshi_detail.json`
- 实际记录数、缺失数、不同名称数量：10 条，`name`/`author`/`content` 三列缺失均为 0，不同名称数 10。

| 诗名 | 作者是否正确 | 正文是否完整 | `<br>`前后诗句是否都保留 | 差异与处理 |
|---|---|---|---|---|
| 行宫 | 正确（元稹） | 完整 | 都保留：“寥落古行宫，宫花寂寞红。”与“白头宫女在，闲坐说玄宗。”均在 | 无差异 |
| 自选：登鹳雀楼 | 正确（王之涣） | 完整 | 都保留：“白日依山尽，黄河入海流。”与“欲穷千里目，更上一层楼。”均在 | 无差异 |
| 自选：山中送别 | 正确（王维） | 完整 | 都保留：“山中相送罢，日暮掩柴扉。”与“春草明年绿，王孙归不归？”均在，并保留异文注释“(明年一作：年年)” | 无差异 |

**截图：** 正文HTML、解析代码、统计和3首诗的网页与结果对照。

![phase3_02_detail_html.png](images/phase3_02_detail_html.png)

**图注：** 浏览器开发者工具中“行宫”详情页的 `<div class="contson" id="contson45c396367f59">` 节点及其中 `<br>` 换行

![phase3_03_json_check.png](images/phase3_03_json_check.png)

**图注：** `实验核对.ipynb` 单元9 输出：记录数 10、三列缺失 0、10 首诗名与正文对照、`JSON_CHECK_PASS`

## 第四阶段：MySQL入库与验证（第4课时，单元10—13）

### 1. 连接与建表

| 参数 | 实际值（密码打码） | 含义 |
|---|---|---|
| host | `mysql` | 课程 Docker 网络中 MySQL 的服务名（容器网络内解析为 172.18.0.2） |
| port | 3306 | 容器网络中的 MySQL 端口 |
| user | `student` | 已有教学账号 |
| password | `******` | 当前课程教学账号密码（已打码） |
| database | `smartpark_lab` | 已有教学数据库 |

- 为什么host使用服务名而不是localhost：在 Docker 中 `localhost` 指向当前的工作区容器（course-workspace），MySQL 运行在另一个容器里，两者通过自定义网络通信，必须用服务名 `mysql` 才能解析到 MySQL 容器。写 `localhost` 会连接失败。
- 建表执行结果；已有表是否保留：执行 `CREATE TABLE IF NOT EXISTS tangshi (...)` 成功；此前该表不存在，本次首次建立。使用 `IF NOT EXISTS`，今后若已有同名表会保留，不清空历史数据。
- 表中id的作用：`id INT PRIMARY KEY AUTO_INCREMENT` 是自增主键，用于唯一标识每条记录；INSERT 时无需自己填写，由数据库自动分配，也方便按 `ORDER BY id DESC` 取本轮最后 10 条。

**截图：** 配置（密码打码）、建表及本轮入库前条数。

![phase4_01_db_config.png](images/phase4_01_db_config.png)

**图注：** `settings.py` 中 MYSQL_DB_* 配置（密码位置打码）与 `实验核对.ipynb` 单元11 输出“本轮入库前条数： 0”

### 2. 管道与字段对应

- 连接在哪个方法建立：在 `MySQLPipeline.open_spider()` 中建立数据库连接和游标（`self.db_conn = pymysql.connect(...)`、`self.db_cur = self.db_conn.cursor()`），爬虫启动时只建立一次，不为每首诗重连。
- 单条数据在哪个方法处理：在 `process_item(self, item, spider)` 中，对每条完整 Item 执行一次参数化 INSERT 并 `commit()`。
- 管道类怎样在settings.py中启用：在 `ITEM_PIPELINES` 中写入 `"shici.pipelines.MySQLPipeline": 300`，且文件中只保留这一份有效定义，不再保留覆盖它的空字典 `{}`。
- `commit()` 和 `return item` 分别有什么作用：`commit()` 提交当前 INSERT 事务，把这条数据真正写入数据库；`return item` 把处理后的 Item 交还 Scrapy 管道链，使后面的 JSON 导出仍能使用它。

| SQL列名（按顺序） | 对应Item键 | 对应values中第几个值 |
|---|---|---|
| name | `item["name"]` | 第 1 个 |
| author | `item["author"]` | 第 2 个 |
| content | `item["content"]` | 第 3 个 |

**截图：** 管道代码、参数化SQL及启用配置。

![phase4_02_pipeline.png](images/phase4_02_pipeline.png)

**图注：** `pipelines.py` 中 `values = (item["name"], item["author"], item["content"])`、`sql = "INSERT INTO tangshi(name,author,content) VALUES(%s,%s,%s)"`、`self.db_cur.execute(sql, values)`、`self.db_conn.commit()`、`return item`，与 `settings.py` 的 `ITEM_PIPELINES` 配置

### 3. 本轮入库核对

- 本轮实际运行命令：`scrapy crawl tangshi -O data/tangshi_mysql.json -s FEED_EXPORT_FIELDS=name,author,content -s TELNETCONSOLE_ENABLED=False -s LOG_FILE=logs/phase4.log`
- 入库前条数：0
- 入库后条数：10
- 本轮新增条数：10
- 本轮JSON路径和条数：`/home/pwuser/workspace/lab04/shici/data/tangshi_mysql.json`，10 条。
- 最后10条数据库记录与JSON是否逐字段一致：一致。两边都转成 `(name, author, content)` 元组并排序比较，`sorted(db_rows) == sorted(json_rows)` 通过；排序是为了消除请求完成顺序不同的影响。
- 是否出现ERROR或弃用警告，分别怎样处理：无入库 ERROR，`item_scraped_count: 10`。出现了 `ScrapyDeprecationWarning`（`MySQLPipeline.open_spider()/close_spider()/process_item() requires a spider argument, this is deprecated`），这是 Scrapy 2.19 对带 `spider` 参数管道方法的弃用提示，指导书已说明当前课堂环境仍能运行，警告不等于失败，故保留教材写法、不据此忽略连接或字段错误；下一步若升级 Scrapy 可改用 `from_crawler()` 获取 spider。
- 若误运行多次、站点变化或未达到10条，如实说明：本轮只运行一次入库爬虫，未重复运行；入库前 0、入库后 10，新增恰为 10 条，站点可访问且数据结构未变化，未出现不足 10 条的情况。

**截图：** 前后计数与逐字段比较结果。

![phase4_03_db_check.png](images/phase4_03_db_check.png)

**图注：** `实验核对.ipynb` 单元13 输出“入库前： 0 入库后： 10”“本轮新增： 10”“验证通过：本轮新增10条，数据库与JSON逐字段一致”，以及单元13 代码中对 10 条记录的逐字段比对 assert

## 四个代码理解题

1. 找到获取所有诗词节点和提取名称、作者的代码，解释 `response.xpath()` 与 `row.xpath()` 的区别。

答：`response.xpath("//div[@class='typecont']/span")` 作用在整张页面的响应对象上，从全局定位出所有诗词节点（共 320 个，用 `[:10]` 取前 10 首）；`row.xpath("./a/text()")`、`row.xpath("./text()")` 作用在循环中的单个 `span` 节点上，只在这首诗的节点内部查找。区别在于查找范围：前者是整页、后者是当前节点。若都从整张 `response` 取，会一次拿到所有诗名或总取到第一条，无法让一首诗的三个字段互相对应；用 `row.xpath()` 以 `./` 开头限定在当前节点内，才能保证逐行提取、字段配对正确。

2. 找到详情Request和回调函数的代码，说明Item怎样从列表页传给详情页，以及完整Item在哪里输出。

答：在 `parse()` 中先新建 `ShiciItem` 并填入 `name`、`author`，再读取 `href` 补成完整 URL，通过 `yield scrapy.Request(url, meta={"kk": item}, callback=self.parse_detail)` 把当前 Item 作为 `meta` 的 `kk` 值随请求一起发出；详情响应返回后，Scrapy 调用 `parse_detail()`，其中 `item = response.meta["kk"]` 取回同一对象，补上 `content`。完整 Item 只在 `parse_detail()` 末尾 `yield item` 输出一次；列表回调中第二阶段的 `yield item` 已删除，避免输出缺少正文的半成品。

3. 找到正文XPath和清洗代码，解释为什么使用 `string(...)`，怎样验证没有漏掉后半首诗。

答：正文 XPath 为 `string(//div[@class='contson'])`。详情页正文中用 `<br>` 换行，若用 `//div[@class='contson']/text()` 只能取到 `<br>` 前的第一段文字；`string(...)` 会取该节点及其所有后代节点的文字并拼成一个完整字符串，从而把 `<br>` 前后的诗句都包含进来。验证方法：把输出结果与原网页对照，确认“行宫”同时含“寥落古行宫，宫花寂寞红。”和“白头宫女在，闲坐说玄宗。”，既不是页面标题／导航，也不是只有前半首；再检查 `content` 非空、无缺失，且题干所抽查的 3 首都保留了 `<br>` 前后内容（含异文注释）。

4. 找到INSERT和提交代码，说明三个字段怎样对应SQL占位符；解释为什么重复运行仍可能重复入库，以及 `-O` 是否会清空数据库。

答：`values = (item["name"], item["author"], item["content"])` 按位置与 SQL `INSERT INTO tangshi(name,author,content) VALUES(%s,%s,%s)` 的三个 `%s` 一一对应：第 1 个 `%s`←name、第 2 个←author、第 3 个←content，由 `self.db_cur.execute(sql, values)` 以参数化方式传入，不手工拼接诗词文字。`commit()` 提交写入，`return item` 交还 Item 供 JSON 导出。重复运行仍可能重复入库，是因为表没有对 (name, author) 之类字段设唯一约束，Scrapy 一次运行内的请求去重只作用于当次，不跨多次运行；每再运行一次爬虫就会再 INSERT 十行。`-O` 只覆盖（清空重写）它指定的导出文件 `tangshi_mysql.json`，不影响数据库，不会清空 `tangshi` 表。因此本实验用“入库前／入库后计数差 = 本轮新增”来核对，而不是看表内总数。

## 问题处理与AI使用

| 实际问题或报错 | 定位证据 | 修改位置与原因 | 重新验证结果 |
|---|---|---|---|
| PowerShell 终端显示中文乱码（如“琛屽”） | 容器内真实数据文件用 UTF-8 保存、内容正确，仅 Windows 管道按本地编码显示错乱 | 不涉及工程代码；改用容器内写 UTF-8 文件再读取的方式核对，未修改爬虫 | CSV/JSON/数据库三份核对均以 UTF-8 正确读出，`*_CHECK_PASS` 通过 |
| `ScrapyDeprecationWarning`：管道方法带 spider 参数被弃用 | `logs/phase4.log` 三条 WARNING，指出 open_spider/close_spider/process_item 的 spider 参数将来不再传入 | 指导书说明 Scrapy 2.19 课堂环境仍可运行，保留教材写法，不改动 | 入库成功，item_scraped_count=10，无 ERROR，逐字段核对通过 |

- 是否使用AI；用于哪些位置：使用 AI 辅助解读实验指导书与报告要求、核对 XPath 写法（`string(...)` 与 `./` 相对定位）、解释 `yield` 与 `print`、`meta` 传递机制及弃用警告含义，并帮助检查代码与核对脚本。
- 对AI建议怎样进行网页、代码或数据核对：不直接采信 AI 给出的 XPath 和代码，而是在浏览器开发者工具中查看“行宫”真实 HTML 节点、用容器内的 lxml 实测命中节点数与字段取值；运行爬虫后以 `item_scraped_count`、CSV/JSON 回读统计（条数、缺失、不同名称数）和数据库前后计数、逐字段比对作为客观证据，确认无误后才填入报告。

## 提交自查

- [x] 四阶段代码已补全，工程文件已保存。
- [x] CSV、两份JSON和必要日志完整。
- [x] Notebook保留真实统计与核对输出，未用手工数据冒充结果。
- [x] 截图与四阶段对应，解释了关键代码。（12 张真实截图已存入 images/）
- [x] 保留已有数据库数据，没有清表凑数量。
- [x] 密码与认证信息已遮挡，未混入教师答案和无关文件。
- [ ] 上传到原GitHub作业仓库，并向学习通提交原仓库链接。（待本人操作）

未完成项及原因：
1. GitHub 提交与学习通链接：按课程要求由本人上传到原作业仓库并提交链接，未代为操作。
