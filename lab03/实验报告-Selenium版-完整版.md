# 实验三报告：QQ邮箱采集（Selenium版）—— 四阶段完整

- 班级：数据1241班
- 姓名：江佩泽
- 学号：112404260102
- 第1—2课时实验日期：2026-11-20
- 第3—4课时实验日期：2026-11-20
- 第5—6课时实验日期：2026-11-20
- 第7—8课时实验日期：2026-11-20
- 所用工具：Selenium
- 工具版本与运行环境：Selenium 4.27.1；pandas 3.0.5；Chromium（Playwright 自带，/ms-playwright）+ chromedriver 151.0.7922.138；Python 3.12.3；Docker 课程工作区 + L07/L08 可视化显示服务
- 实验Notebook文件名：`qqmail_lab03.ipynb`
- GitHub原作业仓库链接：（待上传后填写）
- 数据来源：自备本人QQ邮箱中的真实邮件（发件人类别：购物营销邮件、GitHub 通知、QQ音乐通知）；原始邮件与私人数据仅保存在本地 `private_data/`，三份公开CSV和全部截图均已脱敏

> 四个阶段写在同一份报告，最后统一提交一次。截图已按单元位置插入 `images/`，关键代码行尾用 `# ←` 标出答案。所有截图均已遮挡地址栏认证信息、账号、真实邮箱、QQ号与私人正文原文。

---

## 第一阶段：扫码登录（第1—2课时）

### 1. 环境和运行方式

- 使用的启动脚本：`start-course.bat`（原工作区）+ 增量包 `install-visual.bat`、`start-course-visual.bat`（可视化显示）
- 运行位置：Docker内 JupyterLab 的 Notebook 代码单元（`workspace/lab03/qqmail_lab03.ipynb`）
- 自己新建的Notebook文件名：`qqmail_lab03.ipynb`
- 所选工具版本：Selenium 4.27.1
- 启动或依赖问题及处理：无。按增量包说明先装可视化、再启动，浏览器与 chromedriver 均就绪；`course_visual.prepare()` 配置 DISPLAY/XAUTHORITY 后浏览器正常弹出。

**截图：** 环境成功运行和工具版本，注意遮挡可视化连接中的认证信息。

![截图1 环境与工具版本](images/stage1_01_env_version.png)

> 截图1：单元1运行成功，`Selenium 版本: 4.27.1` 正常输出；图中为代码与版本输出，不含账号、邮箱或token。（本环境用 `importlib.metadata.version("selenium")` 打印版本，避免手打双下划线出错，效果与 `selenium.__version__` 相同。）

### 2. 扫码与登录判断

- 人工完成的操作：用手机QQ扫描浏览器画面中的登录二维码，并在手机上点击"确认登录"。
- 登录成功控件的定位方式和选择器：`By.XPATH`，`//div[@class='sidebar-menu-text' and text()='Inbox']`（本环境为英文界面，左侧"收件箱"文字为 Inbox）。
- 等待条件与最长等待时间：`EC.element_to_be_clickable(inbox)`，最长 `600` 秒（`WebDriverWait(wd, 600)`）。
- 本次实际结果：扫码并确认后页面跳转到 `wx.mail.qq.com/home/index#/list/1`，左侧 Inbox 控件可点击，程序输出"登录成功"并点击进入收件箱，列表正常显示邮件。

**截图：** 登录判断代码和真实成功输出；若失败，附实际报错。

![截图2 单元2代码与登录成功输出](images/stage2_login_code.png)

![截图3 收件箱邮件列表画面（已遮挡账号与邮件正文）](images/stage2_login_inbox.png)

> 截图2-3：单元2用 `wd.get()` 打开邮箱、XPath 按文本 `Inbox` 定位并 `WebDriverWait(600)` 等待可点击，扫码确认后输出"登录成功"并进入收件箱。收件箱画面已遮住地址栏（含 password/sid 会话标识）、右上角账号与 QQ 号、邮件主题正文（含姓名、邮箱、QQ号），仅保留发件人类别与日期用于说明列表已正常加载。

说明：程序如何区分"页面已打开"和"已经登录"？

答：`wd.get()` 打开网页只表示请求成功，此时仍是登录页（标题为"登录QQ邮箱"，只有二维码）。程序并不靠固定 `time.sleep()` 猜时间，而是用 `WebDriverWait(wd, 600).until(EC.element_to_be_clickable(inbox))` 等待"只有登录后才存在、且可点击"的左侧 Inbox 控件出现：未扫码时该控件不存在，等待会持续（最长600秒）；扫码并确认成功后控件出现并可点击，条件成立才继续并打印"登录成功"。因此判断依据是"登录后独占控件的可点击状态"，而不是页面是否打开或等待了多久，既不会提前误判，也能适应扫码快慢。

---

## 第二阶段：采集10封邮件并保存CSV（第3—4课时）

### 1. 页面分析与字段提取

| 目标 | 实际使用的定位方式 | 取值方法 |
|---|---|---|
| 一封普通邮件 | `By.CSS_SELECTOR`，`[data-mailid]`（class `mail-list-page-item`） | `get_attribute("data-mailid")` 取邮件ID |
| 发件人 | `By.CSS_SELECTOR`，`.cmp-account-nick` | `.text` |
| 发件人邮箱 | 悬停 `.cmp-account-wrap` 后，全页面 `By.CSS_SELECTOR`，`.cmp-basic-email` | `.text` |
| 主题 | `By.CSS_SELECTOR`，`.mail-subject` | `.text` |
| 列表时间 | `By.CSS_SELECTOR`，`.mail-time` | `.text` |

- 如何识别并跳过聚合入口：指导书给出的广告聚合标记为 `.gg-unread-count`，它不是单封邮件。在 `read_list_mail()` 中用 `row.find_elements(By.CSS_SELECTOR, AD_CSS)` 判断，只要该行内存在此标记就 `return None`，主循环遇到 `None` 就 `continue` 跳过。
- 如何确保邮箱属于当前邮件，而不是上一封的卡片：QQ邮箱的邮箱地址在一个弹出卡片里，若上一封的卡片还停留，直接读取会串号。做法是：先把鼠标移到本行的 `.mail-time` 上，用 `EC.invisibility_of_element_located(EMAIL_CSS)` 等待旧卡片消失；再把鼠标悬停到本行的 `.cmp-account-wrap`，用 `EC.visibility_of_element_located(EMAIL_CSS)` 等待新卡片显示后立即读取。通过"先等消失、再等显示"的两段等待，保证读到的是当前发件人的邮箱。

**截图：** 一封邮件的父容器、关键字段定位代码，以及正确解析的一条脱敏样本。

![截图4 单元3选择器](images/stage2_field_selectors.png)

![截图5 单元4解析函数](images/stage2_parse_function.png)

> 截图4-5：单元3实测确认的七个选择器（`[data-mailid]`、`.cmp-account-nick`、`.gg-unread-count`、`.mail-subject`、`.mail-time`、`.cmp-account-wrap`、`.cmp-basic-email`），行尾 `# ←` 为答案标注；单元4的 `read_list_mail()` 用 `find_element().text` 取四个字段，并用"先移开等消失、再悬停等显示"两段 `ActionChains` 等待从弹窗卡片读取邮箱，避免串号。

说明：选择一个字段，解释从页面节点到自己代码中选择器的过程。

答：以"发件人邮箱"为例。邮件列表里只有发件人昵称（`.cmp-account-nick`），没有邮箱地址；邮箱藏在悬停弹出的账号卡片里。我先悬停第一封发件人，在开发者工具中看到新弹出的卡片节点 class 为 `xmail-cmp-account-card`，其中显示邮箱的元素 class 是 `cmp-basic-email`（也可用 `cmp-email-address`）。因为卡片是弹出层、不在邮件行内部，所以要"卡片在整个页面中查找"——用 `wd.find_element(By.CSS_SELECTOR, '.cmp-basic-email')` 而不是在 `row` 内部找。为避免串号，先移开鼠标等它 `invisibility`，再悬停当前发件人等它 `visibility` 后读取，于是得到 `EMAIL_CSS=".cmp-basic-email"`，并在 `read_list_mail()` 中配合两段等待取值。

### 2. CSV保存与回读

- 原始CSV本地路径：`private_data/mail_basic.csv`
- 公开CSV路径：`data/mail_basic_public.csv`
- 实际表头：发件人,邮箱,主题,时间（4列）
- 成功采集的普通邮件数：10
- CSV回读数据行数（不含表头）：10
- 是否为10条、每条4字段；若不符，说明原因：是。实机回读 `len(basic_df)=10`、`len(basic_df.columns)=4`，表头为 ['发件人','邮箱','主题','时间']，与要求一致。

**截图：** 框出 `pd.DataFrame()`、`to_csv()`、`read_csv()`，以及 `index=False`、编码和条数统计。

![截图6 单元6保存与回读代码](images/stage2_csv_code.png)

![截图7 CSV回读结果（邮箱与主题已打码）](images/stage2_csv_table.png)

> 截图6-7：`save_records()` 用 `pd.DataFrame()` 构造表格、`to_csv(index=False, encoding="utf-8-sig")` 保存，`read_records()` 用 `pd.read_csv(dtype=str, keep_default_na=False)` 回读；输出"CSV记录数：10"，`basic_df.head(10)` 为 10 行 4 列。表中邮箱列与主题列已整列涂黑，仅保留发件人类别与日期用于说明数据完整。

### 3. 样本核对

选第一封、中间一封和最后一封，逐字段对照页面与CSV。样本代号用发件人类别+序号代替真实内容，邮箱已脱敏。

| 样本 | 邮件位置或脱敏代号 | 发件人、邮箱、主题、时间是否一致 | 差异与处理 |
|---|---|---|---|
| 1 | 第1封 / 购物营销A（发件人 V…ch） | 四项一致（邮箱 f***@l***.com，主题为促销标题，时间 Nov 17） | 无差异 |
| 2 | 第5封 / 服务通知B（发件人 QQ音乐项目组） | 四项一致（邮箱 m***@tencent.com，时间 Nov 11） | 无差异 |
| 3 | 第10封 / 购物营销A（发件人 V…ch） | 四项一致（邮箱 f***@l***.com，时间 Nov 5） | 无差异 |

说明：抽查的第一、中间、最后一封在发件人、邮箱（悬停卡片所得）、主题、时间四项上与网页完全一致；同一发件人的多封邮件主题各不相同，说明按行逐封读取、没有串行或重复。

**截图：** 脱敏后的3条核对证据。

![截图8 三行样本核对（邮箱与主题已打码）](images/stage2_csv_table.png)

> 截图8：`basic_df.head(10)` 中第1、5、10行（索引 0、4、9）分别对应购物营销A、服务通知B、购物营销A，与网页逐字段核对四项一致。邮箱列与主题列已涂黑，仅保留发件人类别（Viltery & Boch / GitHub）和日期（Nov 17 / Nov 11 / Nov 5）作为核对锚点，完整原始数据在本地 `private_data/mail_basic.csv`。

### 第二阶段检查记录

- [x] 扫码登录和登录状态判断完成。
- [x] 10封普通邮件采集、CSV保存和核对完成。
- [x] 源码、原始数据、截图和本报告已在本地保存。

未完成项与下一次需要继续的工作：无，第二阶段全部完成。

---

## 第三阶段：滚动采集与邮件ID去重（第5—6课时）

### 1. 滚动与等待

- 滚动容器选择器：`By.CSS_SELECTOR`，`.ui-float-scroll-body:not(.sidebar-menus)`。这是本阶段最大的坑：页面上存在两个 `.ui-float-scroll-body`，第一个是左侧菜单栏（`clientHeight=644, scrollHeight=644`，滚不动），必须用 `:not(.sidebar-menus)` 排除它，才能选中真正的邮件列表容器（`clientHeight=645, scrollHeight=16846`）。
- 每批开始位置如何记录：批循环开始时 `top = wd.execute_script("return arguments[0].scrollTop", get_box())` 读取当前 `scrollTop`；由于定位和悬停会自动滚动页面，下一屏位置仍按"本批开始时的 top"计算，而不是中途重新读取。
- 下一屏位置如何计算：`next_top = min(top + height, full_height - height)`，其中 `height = clientHeight`（一屏可见高度），`full_height = scrollHeight`（内容总高）。向下移动一屏，且不超过末尾最大位置；若 `next_top <= top` 说明已到底，打印"已到列表末尾"并停止。
- 怎样判断新一批已更新：滚动前先存 `old_ids = get_ids()`，设置 `scrollTop = next_top` 后用 `wait.until(lambda d: get_ids() != old_ids)` 等待 ID 列表发生变化，确保新邮件已加载再进入下一批解析。
- 实际停止原因（完成3批 / 末尾 / 异常，说明）：完成3批。3批分别新增 26、23、23 封，累计 72 封；列表远未到底（scrollHeight 16846，3批仅滚到约 2000），按实验要求"共3批"正常结束。

**截图：** 滚动、等待列表ID变化、停止条件的代码与真实日志。

![截图9 第三阶段滚动与去重代码](images/stage3_scroll_code.png)

> 截图9：单元7里 `get_box()` 取真正的邮件列表滚动容器；`parse_batch()` 中 `if mail_id in seen_ids: continue` 是去重核心，采后 `seen_ids.add(mail_id)`；`collect_batches()` 每批回到顶部、按 `top+height` 滚动、用 `wait.until(lambda d: get_ids() != old_ids)` 等待新一批ID。

### 2. 邮件ID与去重

- 邮件ID来自哪个属性：邮件行 `[data-mailid]` 的 `data-mailid` 属性，用 `row.get_attribute("data-mailid")` 读取。
- `seen_ids` 在哪里创建，怎样跨批次共用：在 `collect_batches()` 开头 `records, seen_ids = [], set()` 创建一次，作为局部变量在3批循环里持续传入 `parse_batch(get_ids(), seen_ids)`，因此跨批次共用同一个集合，已见过的ID不会重复采集。
- ID何时加入集合：在 `parse_batch()` 中，只有成功解析出一条记录（`record` 非 `None`，即跳过广告聚合入口后）才 `result.append(record); seen_ids.add(mail_id)`；被广告跳过的行不加入集合。

**截图：** ID读取、重复跳过和集合更新代码。

![截图10 第三阶段真实运行日志](images/stage3_log.png)

| 批次 | 本批新增唯一邮件数 | 累计唯一邮件数 |
|---|---|---|
| 1 | 26 | 26 |
| 2 | 23 | 49 |
| 3 | 23 | 72 |

- 原始CSV：`private_data/mail_pages.csv`
- 公开CSV：`data/mail_pages_public.csv`
- CSV列数及表头（应为5列：邮件ID、发件人、邮箱、主题、时间）：5列，表头 邮件ID,发件人,邮箱,主题,时间
- CSV数据行数：72
- 唯一ID数量：72
- 重复ID数量：0
- 在同一运行中重复采集已有批次，新增条数：0
- 重复采集后，CSV是否增加记录：否。重放前后 `before == page_path.read_bytes()` 为 `True`，字节完全一致，没有增加记录。

**截图：** 回读数量、ID唯一性核对，以及同一次运行中重复采集新增0条的证据。

![截图11 第三阶段去重验证日志](images/stage3_log.png)

> 截图10-11：`CSV记录数=72`、`唯一ID数=72`、`重复ID数=0`；用同一运行中真实采过的5个ID（`replay_ids = [r["邮件ID"] for r in page_records[:5]]`）再次调用 `parse_batch(replay_ids, seen_ids)`，输出"重复采集新增：0""CSV内容未变：True"。

说明：为什么这项验证能证明去重，而仅仅关闭程序后重新覆盖CSV不能证明？

答：去重验证的关键是"同一运行、同一 `seen_ids` 集合、真实采过的ID"。我先 `before = page_path.read_bytes()` 保存文件字节，再把真实采集过的5个ID重新交给 `parse_batch(replay_ids, seen_ids)`——因为 `seen_ids` 里已经有这些ID，`if mail_id in seen_ids: continue` 会把它们全部跳过，返回空列表，重采集新增0条；随后用 `page_records + replayed` 重写文件，字节与 `before` 完全相同。这证明 `seen_ids` 在本次运行中真正起到了"记住已采ID、拒绝重复"的作用。相反，如果只是关闭程序再重新运行、把结果覆盖写入CSV，那么集合是新建的空集，文件被覆盖后"看不到重复"仅仅是因为整份数据被重写，既不能说明集合在本次运行中去重，也无法区分"真的跳过"和"从头重来"；它也经不起"重放已有ID"这种针对性检验。因此前者是对去重逻辑的直接验证，后者只是重新生成文件，证明力完全不同。

---

## 第四阶段：邮件详情与正文采集（第7—8课时）

### 1. 进入详情并返回

- 试采CSV本地路径：`private_data/mail_details_trial.csv`（仅本地核对，不要求提交）
- 先行测试的3封邮件代号：购物营销A（正文1361字符，纯图文HTML）、服务通知B（QQ音乐项目组，正文63字符）、购物营销A（正文1158字符，纯图文HTML）
- 点击详情的定位方式：`By.CSS_SELECTOR`，`.mail-subject`（继续使用单元3的主题选择器），`row.find_element(...).click()` 进入详情。
- 正文容器选择器：`By.CSS_SELECTOR`，`.mail-detail-content`。这里有个关键坑：更内层的 `.qmbox` 虽然文本更多，但它包含大量 `<style>` 规则（如 `.qmbox ReadMsgBody{...}`），用 `.text` 会把 CSS 也读进来；选 `.mail-detail-content` 并用 `get_attribute("innerText")` 只读可见文字，实测第一行营销邮件得到 1361 字符且 `has_style_tag=false`，正文干净。
- 返回列表和恢复位置的方法：`finally` 中先 `wd.find_element(*BACK).click()` 返回，其中 `BACK = (By.XPATH, "//div[normalize-space(text())='Back']")`；然后 `wait.until(EC.presence_of_element_located((By.CSS_SELECTOR, SCROLL_CSS)))` 等列表重新出现，再用 `wd.execute_script("arguments[0].scrollTop = arguments[1]", get_box(), top)` 把滚动位置恢复进详情前记录的 `top`。
- 怎样重新定位滚动后的元素：恢复滚动后，用 `wait.until(EC.presence_of_element_located((By.CSS_SELECTOR, f'{ROW_CSS}[data-mailid="{mail_id}"]')))` 按邮件ID重新等待当前这一行出现，拿到的是刷新后的新元素引用，避免使用进入详情前已失效的 `row`（`StaleElementReferenceException`）。`finally` 保证即使正文读取出错也一定返回列表，不会卡在详情页导致后续漏采。

**截图：** 进入详情、读取正文、返回和恢复列表位置的关键代码。

![截图12 第四阶段正文与返回代码](images/stage4_detail_code.png)

> 截图12：单元10中 `BODY_CSS=".mail-detail-content"`、`BACK=(By.XPATH, "//div[normalize-space(text())='Back']")`；`read_detail()` 点击主题进入，`get_attribute("innerText")` 取可见正文，`finally` 里返回列表、恢复 `top` 并按 mailid 重新等待该行元素。

### 2. 接入批次循环并核对

- 计划采集批次（通常3批；提前到末尾时说明）：3批，正常完成。试采阶段 `collect_details(include_details=True, max_mails=3)` 只取3封验证；正式阶段 `collect_details(include_details=True, max_mails=0)` 跑满3批。
- 正文CSV列数及表头（应为7列：邮件ID、发件人、邮箱、主题、时间、正文、附件文件）：7列，表头 邮件ID,发件人,邮箱,主题,时间,正文,附件文件。
- 实际保存正文记录数：72
- 有可见文字的正文数：72
- 空正文或失败数及原因：0。3批每封都成功进入详情读到非空正文并返回，`finally` 未触发异常。
- 与阶段3邮件ID范围不同的原因（相同时写"一致"）：一致。第四阶段复用相同的3批滚动与去重逻辑，`seen_ids` 新建但批次和顺序相同，因此ID范围与第三阶段一致（均为72封、3批26/23/23）。
- 原始CSV：`private_data/mail_details.csv`
- 公开CSV：`data/mail_details_public.csv`

| 样本 | 邮件代号 | 正文实际字符数 | 与详情可见文字是否一致 | 返回后能否继续 |
|---|---|---|---|---|
| 1 | 购物营销A（索引0） | 1361 | 一致（正文为图文HTML的可见文字，非主题/摘要） | 能，成功返回并继续第2封 |
| 2 | 服务通知B（QQ音乐项目组，索引1） | 63 | 一致（续费提醒正文，含称呼已脱敏） | 能，成功返回并继续第3封 |
| 3 | 购物营销A（索引4） | 1158 | 一致（正文为图文HTML的可见文字） | 能，试采3封全部完成 |

**截图：** CSV回读数量、正文长度及脱敏后的正文核对样本。不要展示私人正文原文。

![截图13 第四阶段真实运行日志](images/stage4_log.png)

> 截图13：试采3封正文长度 1361/63/1158；正式采集3批新增 26/23/23、累计72；`正文CSV记录数=72`、`重复ID数=0`、`有可见文字的正文数=72`、`空正文或失败数=0`。公开CSV的正文列只保留"【正文已脱敏，共N字符】"，不展示任何私人正文原文。

说明：怎样确认保存的是正文，而不是主题、摘要或整个页面？正文含换行时怎样统计邮件记录数？

答：三层确认。第一，选择器层面：正文取自 `.mail-detail-content` 的 `get_attribute("innerText")`，这是详情页里正文卡片节点，位于主题 `.mail-detail-subject` 和发件人信息 `.mail-detail-basic` 之外，不含工具栏（Back/Delete）也不含侧边栏，因此不是主题、摘要或整个页面。第二，内容层面：实测第一封正文长 1361 字符，开头是"Online version / VILLEROY & BOCH / DINING & LIFESTYLE / Curate Your Festive Home…"，是邮件正文里的营销图文可见文字；而列表主题只有 44 字符（"Inspiration for every style at up to 50% off"），两者明显不同，说明取到的是正文而非主题。第三，`get_attribute("innerText")` 只返回可见文字，不含 `.qmbox` 里的 `<style>` CSS 规则（实测 `has_style_tag=false`），排除了"整个页面源码"。统计邮件记录数时，正文常含换行符，一个邮件可能跨多个文本行，所以绝不能按文本行数或 `wc -l` 统计；我用 `len(detail_df)` 按DataFrame行数统计，得到72条记录，与唯一邮件ID数一致，换行只影响单元格内部文本，不影响记录行数。pandas 在 `to_csv`/`read_csv` 时会自动处理正文里的逗号、引号和换行，`dtype=str, keep_default_na=False` 保证空字段不被误读为NaN。

### 3. 选做：附件下载

- 是否选做：未选做
- 说明：本次正文为必做项，附件下载为选做。保持 `DOWNLOAD_ATTACHMENTS = False`，未定义 `download_attachments()` 与单元13的附件框架，未下载任何附件。QQ邮箱附件可能含私人或敏感内容，按指导书"选择无敏感内容的练习附件"要求，本次不选做，不影响正文必做项的完整性。

---

## 问题与解决

- 遇到的问题、定位过程、修改及实测结果：
  1. **滚动容器选错**：最初按直觉用 `.ui-float-scroll-body`，但 `get_box()` 返回的 `scrollHeight=644`（与 clientHeight 相等，滚不动）。用 JavaScript 遍历所有 `overflowY` 为 auto/scroll 且 `scrollHeight>clientHeight` 的元素，发现只有两个候选，第一个带 `sidebar-menus` 是侧边栏。改为 `.ui-float-scroll-body:not(.sidebar-menus)` 后拿到 `scrollHeight=16846` 的正确容器，滚动生效，3批顺利加载新邮件。
  2. **正文容器混入CSS**：更内层的 `.qmbox` 文本更多，但 `innerText` 含大量 `<style>` 规则（`.qmbox ReadMsgBody{...}`）。改用外层 `.mail-detail-content` 并配合 `get_attribute("innerText")`，实测第一行营销邮件正文 1361 字符、`has_style_tag=false`，正文干净。
  3. **进入详情后元素失效**：点击主题进入详情会重建列表DOM，进入前保存的 `row` 引用失效。用 `finally` 保证返回，恢复滚动后按 `data-mailid` 重新 `wait.until(...)` 等待该行新元素出现，避免 `StaleElementReferenceException` 和漏采；试3封全部成功返回并继续。
  4. **公共函数未注入会话**：远程浏览器会话的 `exec` 环境只保留了 `wd` 等基础对象，第三阶段首次运行报 `NameError: inbox is not defined`。先执行一段初始化脚本把选择器、`wait`、`read_list_mail`、`save_records` 等公共定义注入同一 `env` 字典，后续阶段即可复用，重跑后通过。
- 尚未解决的问题或未完成步骤：无。四阶段必做项全部完成；附件下载为选做，本次未做。

## 思考题

1. 人工扫码完成了什么？程序如何判断已经登录？为什么不能只用固定等待？

   答：人工扫码完成了身份认证——用手机QQ扫描二维码并在手机上确认，把"账号已登录"的会话写入浏览器，这一步涉及账号凭据和手机确认，程序无法代替。程序判断登录不是靠"打开了网页"，而是等待一个"只有登录后才存在且可点击"的控件：本环境用 `WebDriverWait(wd, 600).until(EC.element_to_be_clickable(inbox))` 等待左侧 `Inbox` 控件。未扫码时该控件不存在，等待持续；扫码确认后控件出现并可点击，条件成立才打印"登录成功"并继续。不能只用固定 `time.sleep()`，因为扫码快慢因人而异（可能几秒也可能两三分钟），固定等待太短会在未登录时误判失败、找不到控件，太长则无论快慢都白等、浪费时间；条件等待"控件可点击"是按需等待，既不误判也不浪费。

2. 为什么按邮件ID去重，而不按发件人或主题？结合自己的实测说明。

   答：邮件ID（`data-mailid`）是每封邮件的唯一标识，同一发件人或相同主题都可能对应多封不同邮件，不能作为唯一键。实测中"Villeroy & Boch"这一个发件人在收件箱里就有多封（主题各不相同，如 Inspiration、Gather beautifully、Thanksgiving Sale 等），GitHub 也有多封通知；如果按发件人去重，会把同一发件人的十几封误合并成1封，严重漏采。主题同样不可靠：营销邮件的促销标题常重复或高度相似。按ID去重的实测效果是：3批共读到 26+23+23 个ID，累计唯一ID恰好72，CSV里 `nunique()=72`、`duplicated().sum()=0`；把真实采过的5个ID重放，因 `if mail_id in seen_ids: continue` 全部跳过，新增0条、CSV字节未变。这证明ID能精确区分每一封邮件，去重准确。

3. 列表摘要和详情正文有什么区别？返回列表后如何避免失效元素和漏采？

   答：列表摘要是收件箱列表里的一行文字，只有主题、发件人、时间和悬停弹出的邮箱（`read_list_mail()` 的四个字段），正文只显示开头一小段预览；详情正文是点进邮件后 `.mail-detail-content` 里的完整内容。实测第一封：列表主题仅44字符，而详情正文有1361字符，内容也完全不同（正文是完整营销图文），说明两者不是一回事。返回列表时，进入详情这一操作会重建列表DOM，之前保存的元素引用会失效（`StaleElementReferenceException`）。我的处理：用 `try...finally` 保证无论正文读取成功或失败都执行返回——`wd.find_element(*BACK).click()` 点Back，等滚动容器重新出现，把 `scrollTop` 恢复到进详情前记录的 `top`，再按 `data-mailid` 用 `wait.until` 重新等待当前行元素出现，拿到新的引用后才处理下一封。这样既不用失效的旧元素，也不会因为异常卡在详情页而漏采后面的邮件；试3封和正式72封都全部成功返回继续。

4. 结合所选工具，说明一次真实问题的定位与修改。若使用AI，写明哪些建议经过自己的运行核对。

   答：以"滚动容器选错"为例。现象是第三阶段 `get_box()` 拿到的容器 `scrollHeight=644` 与 `clientHeight` 相等，设置 `scrollTop` 后列表不加载新邮件。定位方法：用 Selenium 的 `wd.execute_script()` 执行 JavaScript，遍历页面所有元素，筛出 `overflowY` 为 auto/scroll 且 `scrollHeight > clientHeight + 20` 的元素，列出它们的 class 和尺寸，发现两个 `.ui-float-scroll-body`：一个带 `sidebar-menus`（644/644，侧边栏，滚不动），一个是邮件列表（645/16846，真正的滚动容器）。修改是把 `SCROLL_CSS` 从 `.ui-float-scroll-body` 改为 `.ui-float-scroll-body:not(.sidebar-menus)`，重新运行后3批分别新增26/23/23封，日志正常。本题全程使用 Selenium 的 `execute_script`、`find_elements`、`get_attribute` 等 API 自行定位验证。使用AI辅助时，我对其给出的选择器（如 `.mail-detail-content`、`.ui-float-scroll-body:not(.sidebar-menus)`）和代码补全建议，都通过上述实机运行核对：正文容器用 `has_style_tag=false` 和正文长度验证，滚动容器用 `scrollHeight=16846` 和3批日志验证，去重逻辑用"重放新增0条+CSV字节未变"验证，未做核对的建议不直接采信。

## 最终统一提交检查

- [x] 四阶段在同一份报告中，已区分必做和选做；未完成项如实说明（附件选做未做）。
- [x] 原始 `lab03/` 中包含自己补全的 `qqmail_lab03.ipynb`、三份公开CSV（`mail_basic_public.csv`、`mail_pages_public.csv`、`mail_details_public.csv`）、报告和脱敏截图。
- [x] 原始邮件和私人附件保留在本地 `private_data/`，未上传Cookie、登录态文件、账号密码、`.env`或认证连接地址。
- [x] Notebook输出已检查，图片和数据脱敏后可正常打开。
- [ ] 四阶段结束后统一上传实验三，学习通提交原作业仓库链接。（由本人操作，助手不代为git提交/上传）

数据和截图的脱敏方法；各CSV之间怎样保持ID及字段对应关系：

- 脱敏方法：三份公开CSV中，发件人昵称截断到前8字符，邮箱改为"首字符+***@域名首字符+***+后缀"（如 `n***@v***.com`），主题截断到前18字符，邮件ID只留前6位和后4位；`mail_details_public.csv` 的正文列不保留原文，只写"【正文已脱敏，共N字符】"，附件列写"（无）"。所有截图遮挡地址栏（password/sid）、右上角账号与QQ号、真实邮箱与私人正文，只保留定位代码、运行日志、发件人类别和日期等必要信息。原始数据与截图留在本地 `private_data/`，`.gitignore` 已忽略该目录。
- 字段对应：三份CSV共用同一个邮件ID体系。第二阶段的 `mail_basic.csv` 取前10封、5字段关系的基础（发件人/邮箱/主题/时间）；第三阶段 `mail_pages.csv` 在其4字段前加"邮件ID"共5列；第四阶段 `mail_details.csv` 在第三阶段5列后加"正文""附件文件"共7列。同一 `data-mailid` 在三份CSV中代表同一封邮件，后一阶段的记录由前一阶段的 `read_list_mail()` 结果 `record` 扩展而来（`record.update(read_detail(mail_id))`），因此ID与发件人、邮箱、主题、时间严格对应，正文通过同一个ID挂接到对应邮件。

如使用AI，简述它帮助了什么，以及自己编写、修改、运行和核对了什么：

- AI辅助完成了代码补全（单元1—12的 `____`）、选择器定位思路、以及报告文字整理。所有关键结论均经本机实机运行核对：扫码登录（进入 `wx.mail.qq.com` 收件箱）、10封采集（10行4列）、3批滚动去重（26/23/23、唯一72、重放新增0且CSV未变）、72封正文（7列、非空72、重复0、试采正文长度1361/63/1158、样式标签污染已排除）。选择器和参数（如 `.ui-float-scroll-body:not(.sidebar-menus)`、`.mail-detail-content`、`get_attribute("innerText")`）都是根据本地开发者工具/JavaScript探查确定并用运行日志验证后才写入，未经核对的建议不采用。git提交与上传由本人完成，助手未代为执行。
