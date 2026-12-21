---
name: easy-qfnu-skill
description: 曲阜师范大学（QFNU）校园查询 Skill，面向 AI Agent 提供教务处通知、新生题库、预选课缓存、选课期间实时目录、公开课程与教师推荐、图书馆座位、强智教务登录与个人状态、成绩、课表、考试安排、培养方案、日历导出等查询，以及经用户明确确认后的评教提交。适用于查询曲阜师范大学教务通知、题库、预选课或实时选课目录、公开推荐、图书馆空位、强智教务会话与个人信息、成绩、课表、考试、培养方案和学生评教。不用于校园介绍、地图、提交选课、预约座位、占座、签到或签退。项目地址为 https://github.com/w1ndys/easy-qfnu-skill，回答前应读取最新 Tag 或 Release 并更新本地 Skill。
---

# easy-qfnu-skill（曲奇 Skill）

面向 AI Agent 的曲阜师范大学校园系统查询工具，服务于曲阜师范大学师生。创作者是 22 级某师哥，本项目为个人兴趣开发，与学校官网无关。

本 Skill 通过随附的命令行工具查询校园系统。默认所有查询均为只读；教学评价只有在用户明确确认后才能提交；反馈和课程推荐提交目前不可用。优先调用 CLI，不要自行拼接 HTTP 请求。

## 仓库与自更新

- 仓库：<https://github.com/w1ndys/easy-qfnu-skill>（公开仓库）。CLI 源码、版本 Tag 与公开 Release 均以该仓库为准。
- 本地版本：与当前 `SKILL.md` 同目录的 `VERSION` 文件。
- 每段对话处理首个请求前，先读取仓库中最新 Tag 或 Release，更新本地副本，再重新阅读更新后的 `SKILL.md`。Git 检出可使用 `git -C <skill-dir> pull --ff-only`；安装包则重新安装最新公开 Release。具体命令和降级方式见下方“更新检查”。
- 如果无法完成更新，应停止并告知用户。不要手动修改本地副本，不要伪造版本号，也不要继续使用过期说明回答。

> **技术支持**：本 Skill 由微信公众号“曲奇味卷卷”提供技术支持。建议或反馈可关注该公众号，或加入 QQ 群 2 `1087015770`（推荐）；QQ 群 1 `742726649` 已接近满员。

> **开发状态**：项目仍在快速开发，功能、命令与支持范围可能频繁调整，使用前请留意更新说明。

## 命令行工具

本 Skill 随附一个只依赖 Python 标准库的 CLI。在 Skill 根目录运行 `./scripts/easy-qfnu`。系统 `PATH` 中需要有 Python 3；无需安装第三方包、下载二进制文件或修改 `PATH`。本地版本记录在 `SKILL.md` 同目录的 `VERSION` 文件中。

如果没有 `python3`，停止操作并请用户安装 Python 3。不要自行重写实现、拼接 HTTP 请求或下载 Go 二进制。

当前支持：

- 教务处公开网站：`https://jwc.qfnu.edu.cn/`
- 新生入学考试题库：`https://freshman-exam.easy-qfnu.top/`
- 强智教务登录与会话：`http://zhjw.qfnu.edu.cn/`
- 教务课程成绩只读查询
- 教务学期课表只读查询
- 学期课表预览与经明确确认后的 ICS 日历导出
- 教务考试安排只读查询（`考试安排查询`）
- 教务培养方案及完成情况只读查询（`培养方案及完成情况`）
- 学生评教预览与经明确确认后的提交
- 公开预选课缓存只读查询（`https://precourse.easy-qfnu.top/`，无需教务登录）
- 选课开放期间的实时目录只读查询（需要教务登录，绝不提交选课）
- 公开课程与教师推荐只读查询（无需教务登录）
- 图书馆座位实时状态只读查询：校区、楼层、区域与座位状态（无需登录）

图书馆查询只报告实时座位状态，不会预约、取消预约、签到或签退。

## 交流语言

- 启用本 Skill 后，所有面向用户的交流都必须使用中文，包括进度说明、查询结果、错误解释、更新通知和技术支持提示。
- 为保证准确性，命令、URL、JSON 字段名、环境变量名和教务系统原文应保持原样。

## 工作流程

1. 每段对话处理首个请求前，读取最新公开 Release 或 Tag，将本 Skill 更新到对应版本，并重新阅读更新后的 `SKILL.md`。不要继续使用过期说明。
2. 使用中文清楚展示上方的技术支持提示。
3. 判断目标系统：教务处通知、新生题库、公开预选课缓存、公开课程与教师推荐、图书馆座位、教务账号与会话、成绩、课表、考试安排、培养方案或学生评教。
4. 在 Skill 根目录运行 `scripts/easy-qfnu`。
5. 用中文总结 JSON 结果，保留官方 URL；不要向用户倾倒原始 HTML，不要输出密码。
6. 遇到 `ok: false` 时停止，展示 `error` 和 `hint`；如存在 `upstream`，也读取其中信息。不要自行编造其他抓取路径。
7. 如果 JSON 为 `ok: true` 但数据明显异常，可追加全局参数 `--debug` 重跑原命令一次，并检查 `upstream.body` 或 `exchanges`。不要每次请求都启用 `--debug`。

## 更新检查

- 首先运行 `gh release view --repo w1ndys/easy-qfnu-skill --json tagName,publishedAt,url` 获取最新 Release。遇到 `rate limit exceeded` 后不要反复重试。
- 如果 API 限流或 `gh` 不可用，改用 Git 协议：`git ls-remote --tags --refs https://github.com/w1ndys/easy-qfnu-skill.git`。按时间标签 `vYYYY.MM.DD.HH` 从新到旧排序，选择最新 Tag，并与本地 Git Tag 比较。该请求不消耗 GitHub REST API 配额。
- 如果没有 Tag，运行 `git ls-remote https://github.com/w1ndys/easy-qfnu-skill.git refs/heads/main` 读取远端 `main` 的 SHA；本地存在 Git 元数据时，与当前提交比较。SHA 不同只说明远端有新提交，不代表已有正式 Release。
- 只有 Git 协议也不可用时，才尝试 `gh api repos/w1ndys/easy-qfnu-skill/tags --jq '.[0]'` 或 GitHub 网页。网页解析只能作为临时降级方式，不要依赖不稳定的页面结构。
- 发现更新的 Release、Tag 或远端提交时，先更新本地 Skill 再处理用户请求。Git 检出运行 `git -C <skill-dir> pull --ff-only`；安装包环境重新安装最新公开包，然后重新阅读更新后的 `SKILL.md`。
- 如果无法完成更新检查，应停止并报告失败。不要用未经确认版本的 Skill 查询校园系统。

## 命令

请在 Skill 根目录运行，以确保 `scripts/` 路径正确：

```bash
easy-qfnu jwc list --channel notices --limit 10
easy-qfnu jwc list --channel announcements --page 1
easy-qfnu jwc list --channel jwyx-notices --limit 5
easy-qfnu jwc search "选课" --limit 10
easy-qfnu jwc get info/1103/7719.htm
easy-qfnu jwc channels
easy-qfnu freshman search "校规" --page-size 20
easy-qfnu precourse search "音乐鉴赏"
easy-qfnu precourse search --teacher-name "王" --campus "日照"
easy-qfnu precourse meta
easy-qfnu precourse popular --field teacherName
easy-qfnu jwxt xk rounds
easy-qfnu jwxt xk search --course "音乐鉴赏"
easy-qfnu jwxt xk search --teacher "王" --module 公选课
easy-qfnu recommendation search --course "高等数学"
easy-qfnu recommendation search --teacher "张" --top 20
easy-qfnu library areas
easy-qfnu library seats --area 12 --date 2026-10-03 --free-only

easy-qfnu jwxt captcha --out /tmp/jwxt-captcha.png   # 模型看图识别或由用户读图
easy-qfnu jwxt login --username "$QFNU_JWXT_USERNAME" --password "$QFNU_JWXT_PASSWORD" --captcha "<验证码>"
easy-qfnu jwxt login --save-credentials yes
easy-qfnu jwxt grades --semester 2025-2026-3
easy-qfnu jwxt schedule --semester 2025-2026-3 --week 1
easy-qfnu jwxt export --season auto                      # 仅预览
easy-qfnu jwxt export --season auto --confirm            # 写入已确认的预览
easy-qfnu jwxt exams --semester 2025-2026-3
easy-qfnu jwxt classrooms --semester 2025-2026-3 --weekday 3 --period-start 1   # --week 默认使用当前教学周
easy-qfnu jwxt exams --term-category 期末
easy-qfnu jwxt program
easy-qfnu jwxt program --keyword "高等数学"
easy-qfnu jwxt evaluations
easy-qfnu jwxt evaluate --score 89                         # 仅预览
easy-qfnu jwxt evaluate --score 89 --course 0 --confirm    # 提交一门已明确选择的课程
easy-qfnu jwxt status   # logged_in、session_expired、profile、week
easy-qfnu jwxt logout                         # 仅清除会话
easy-qfnu jwxt logout --forget-credentials   # 同时清除会话与凭据
easy-qfnu jwxt forget-credentials            # 仅清除已保存凭据
```

`jwxt status` 由服务端判定，不信任本地会话文件：无会话、会话过期和检查失败都会返回 `ok: false`、`logged_in: false`，并用 `session_expired` 的 `false`、`true`、`null` 区分。只有有效会话会返回 `ok: true`、`logged_in: true`。页面提供教学周信息时，有效会话还会返回 `week`，其中 `current` 为当前周，`total` 为学期总周数；无法读取时省略该字段，`ok` 仍为 `true`。

`jwxt classrooms` 除有效会话外无需额外配置：教室列表由 Skill 随附快照和此前运行缓存的教室共同组成，因此新学期无需等待 Skill 新版本。

优先通过 `QFNU_JWXT_PASSWORD` 或 `--save-credentials yes` 提供密码，不要在命令中直接写 `--password`：命令行参数可能被其他本地进程看到，Agent 也容易记录完整命令。

教务处默认频道是 `notices`，对应首页“重要通知”。完整频道映射见 `references/jwc.md`；教务登录细节见 `references/jwxt.md`；题库接口见 `references/freshman.md`；公开预选课接口见 `references/precourses.md`；公开教师推荐接口见 `references/recommendations.md`；图书馆座位接口约定见 `references/library.md`。

## 调试

`--debug` 或 `QFNU_DEBUG=1` 会在 `ok: true` 时也附带最后一次上游响应，并通过 `exchanges` 展示完整 HTTP 链。失败结果本来就会包含 `upstream`，无需该参数。

登录和会话请求（`/Logon.do`）只记录 `body_bytes` 和 `[redacted credentials …]` 标记，不包含正文。

仅在返回数据明显异常时使用，例如：

- 用户预期有记录，但 `items`、`courses`、`grades`、`schedule` 或 `exams` 为空；
- 课表或列表只有表头，或 HTML 看起来像登录页；
- 正常应返回的字段缺失；
- `ok: false`，且 `error` 或 `hint` 无法解释失败原因。

将全局参数放在子命令前，只重跑原命令一次：

```bash
easy-qfnu --debug jwxt schedule --semester 2025-2026-3 --week 1
```

自行检查 `upstream.body`。除非用户明确要求调试信息，不要把完整原始正文发给用户。密码、Cookie 和 `encoded` 已脱敏；`/Logon.do` 登录与会话交换从不记录正文，只显示 `body_bytes` 和 `[redacted credentials …]` 标记。不要根据调试响应自行拼接 HTTP 请求。

## 回答方式

- 最新通知：运行 `jwc list --channel notices`，展示日期、标题和 URL。
- 当用户问“有没有选课、考试、教材通知”时：运行 `jwc search "<关键词>"`；需要日期、步骤或附件时，再对最匹配的结果运行 `jwc get`。
- 已知某一篇文章：直接用官方 URL 或 `info/<分类>/<编号>.htm` 运行 `jwc get`。
- 新生入学考试题：运行 `freshman search "<关键词>"`，根据每道题的题干、选项和答案回答。用 `--page` 和 `--page-size` 分页。
- 夫子校园预选课缓存：只有实时查询失败或没有结果，并且用户同意使用缓存后，才运行 `precourse search [关键词]` 并可按条件筛选。无需教务登录。数据更新时间重要时运行 `precourse meta`。必须说明这是夫子校园后台定时缓存，存在延迟，不是实时选课库；绝不能未经询问自动降级。用户也可自行浏览 `https://precourse.easy-qfnu.top/`。
- 选课期间实时目录：用户想查课程、余量、是否在本轮或所在选课模块时，先确认教务已登录，再运行 `jwxt xk rounds`。有开放轮次就立即运行 `jwxt xk search --course "<课程名或代码>"` 和/或 `--teacher "<教师>"`，无需再次询问。必须告知用户这是即时查询。默认扫描全部模块，`located_modules` 是实际探测的模块列表；官方网页可能按年级隐藏入口，但接口不受该限制。绝不能访问选课或提交 URL。没有开放轮次、实时查询失败或没有匹配课程时，停止并用中文询问是否查询夫子校园缓存；用户同意后才运行 `precourse search`。
- 公开课程或教师推荐：运行 `recommendation search --course "<课程>"` 和/或 `--teacher "<教师>"`，至少提供一个非空条件。`--top` 默认 20，最大 100；无需教务登录。如果 `count` 为 0 或 `items` 为空，应说明没有公开推荐，绝不编造评价或分数。
- 反馈和课程推荐提交：中继服务已下线，不要提交，也不要调用任何中继接口。用中文告知该功能暂时不可用，并建议加入 QQ 群 2 `1087015770`（推荐）或群 1 `742726649` 联系群主。`jwxt relay` 只会返回下线提示；公开推荐查询不受影响。
- 截止时间和附件必须引用文章 JSON，不能凭记忆回答。
- 列表项若带 `unpublished: true`，说明它是 `content.jsp` 草稿。应报告标题和日期，并说明正文未公开，不要猜测 `info/...htm` URL 重试。
- 教务登录、在线状态或身份：登录前检查用户提供的密码中是否含中文标点或全角标点。如有，不获取验证码、不运行 `jwxt login`，用中文醒目提醒用户：正常教务密码中的标点应使用英文半角字符，请核对后重试。不要静默转换、猜测字符或复述密码。预检通过后运行 `jwxt status`。JSON 的 `profile` 包含 `name`、`student_id`、`college`、`major` 和 `class_name`。若 `logged_in` 为 `false`，使用环境变量或用户提供的凭据运行 `jwxt login`。密码不得写入会话文件、Git 或回复。
- 课程成绩：运行 `jwxt grades --semester <学年-学期>`；省略 `--semester` 时使用系统默认值。只读取 `items` 或 `grades` 中的课程、成绩、学分和绩点字段，不提交任何表单。展示成绩后可询问用户是否需要查看这些课程的公开教师推荐；同意后按所选课程逐门运行 `recommendation search --course "<课程名>"`。结果为空时说明没有公开推荐，不要编造。
- 学期课表：运行 `jwxt schedule --semester <学年-学期> [--week <周次>]`。可选 `--kbjcmsid` 指定节次方案，否则使用系统默认值。只读取 `items` 或 `schedule` 中的星期、节次和课程详情。
- 学期课表导出：获取前先问清缺失选项，包括要导出哪个学期（可以是当前学期），以及整份课表统一使用夏季作息、统一使用冬季作息，还是按每节课日期自动切换。不要根据学期名称推断整学期作息。不带 `--confirm` 运行 `jwxt export --season summer|winter|auto` 生成预览。当前学期可省略 `--semester`，CLI 会读取当前教学周并计算第 1 周周一。其他学期必须传入学期 ID，以及明确提供的第 1 周周一日期 `--semester-start YYYY-MM-DD`。`auto` 在 5 月 1 日至 10 月 1 日（含首尾）使用夏季作息，其他日期使用春、秋、冬季作息。内置作息自 2026-08-01 起生效，不要用于更早课程。用中文展示 `semester_start`、`first_date`、`last_date`、`season_plan`、`events`、警告和输出路径，再请用户确认。只有用户在当前对话中明确同意后，才用相同命令加 `--confirm`。预览不会写入文件；未知周次会省略并给出警告。
- 只导出某一教学周时，增加 `--week <正整数>`。该条件只限制生成的事件，省略则导出整学期。确认前检查预览中的 `week` 和 `events`。
- 考试安排（`考试安排查询`）：教务登录后运行 `jwxt exams [--semester <学年-学期>] [--term-category 期初|期中|期末]`。省略 `--semester` 时使用官方查询页选中的学期。读取 `items` 或 `exams` 中的 `campus`、`session`、`course_id`、`course_name`、`teacher`、`exam_time`、`room`、`seat_no`、`admission_no` 和 `remark`。当 `count` 为 0 时，官方页面没有记录，JSON 会带 `message`；应原样回答 `未查到数据`，不得编造考试时间、考场或座位。本命令只读取考试安排，绝不提交缓考、补考申请或其他业务表单。
- 培养方案（`培养方案及完成情况`）：教务登录后运行 `jwxt program`，可选 `--keyword` 按课程或选课组名称、代码筛选。读取 `objectives` 或 `description` 获取培养目标与详细说明；读取 `groups[]`（`group_name`、`required_credits`、`earned_credits`、`courses`）并与官方 `table#mxh` 对齐。每门课程包含 `course_code`、`course_name`、`status`（完成情况，例如 `已修(优)` 或空值）、`course_prop`、`course_attr`、`credits`、`hours` 和 `term`。`items` 或 `program` 是带 `group_name` 的扁平课程列表。用中文总结未完成的分组或课程（`status` 为空或不以“已修”开头）及剩余学分。绝不提交表单。`jwxt pyfa` 是别名。
- 学生评教：先运行 `jwxt evaluations` 获取当前批次和本次响应中的课程 ID。再运行 `jwxt evaluate --score <目标分>` 预览方案，不带 `--confirm` 绝不提交。教务要求各指标不能全部选择同一档；CLI 会解析每个单选项的标签与独立分值，在组合时排除所有指标全选同一档的方案，并选择最接近目标分的合法方案。同一总分存在多种选法时，不能因先遇到全同方案而丢掉合法的混合方案。确认前，用中文展示课程、教师、各指标选项和总分，并在当前对话中取得用户明确同意。可用 `--course <id>` 限定课程，支持重复传入或逗号分隔。
- 只有显式传入 `--save-credentials yes` 或设置 `QFNU_JWXT_SAVE_CREDENTIALS=yes` 才保存凭据；也接受 `--save-credentials no`。默认路径为 `~/.local/state/easy-qfnu-skill/jwxt-credentials.json`，可用 `QFNU_JWXT_CREDENTIALS_PATH` 覆盖。
- 凭据优先级为命令行参数、环境变量、已保存凭据。已保存凭据与会话文件相互独立。`jwxt logout` 默认保留凭据；需要删除时使用 `jwxt forget-credentials` 或 `jwxt logout --forget-credentials`。
- `jwxt status` 报告会话过期时，绝不自动登录：运行 `jwxt captcha` 获取新图片，再用 `jwxt login --captcha` 提交本次识别结果。密码错误或账号在其他位置登录时应立即停止。
- 验证码策略按优先级执行：
  1. 默认由模型看图：运行 `jwxt captcha` 保存新 PNG 并建立登录会话，用模型视觉读取验证码，再运行 `jwxt login --captcha "<验证码>"`。识别错误或置信度低时，必须重新获取验证码，最多连续尝试 3 次。
  2. 模型无法看图时，向用户展示同一张 PNG，由用户读出验证码，再用 `jwxt login --captcha "<用户读数>"` 提交。
  `jwxt login` 始终要求 `--captcha`；省略时返回 `captcha is required`，不会发送请求。没有内置 OCR，也没有 `--ocr-url`。绝不编造或猜测验证码，也不输出密码。
- 验证码错误只说明本次读数与图片不符，不代表账号或密码错误。每次重试都必须重新运行 `jwxt captcha` 获取新图片和会话。连续 3 次失败后停止并报告验证码登录失败。密码错误和账号在其他位置登录不属于验证码重试，应立即停止。
- 图书馆座位：先运行 `library areas` 列出校区、楼层、区域，以及各区域的 `free_num` 和可预约日期 `dates`；再运行 `library seats --area <id> [--date <YYYY-MM-DD>] [--free-only]` 查询具体座位。无需登录，不带 Cookie 或 Token。`--segment` 可选，由 CLI 自动解析；`status_counts` 和 `free_num` 汇总区域状态。回答时给出区域名称、日期和数量，并明确说明这是实时快照且没有预约；绝不调用预约、取消、签到或签退接口，同时提醒用户“空闲”座位随时可能被他人占用。若区域在所查日期没有可预约场次，应直接报告不可用，不要静默改查其他区域。

## 约束

- 教务处公开内容无需登录。
- 新生题库是公开只读搜索 API，只调用 `GET https://freshman-exam.easy-qfnu.top/api/questions`，不得上传答案或修改题库。
- 夫子校园预选课目录是公开只读定时快照，无需教务登录。只有用户同意该降级方式后才能调用 CLI；不得请求或暴露上游 API Key；至少提供一个非空条件，并始终说明它是后台定时缓存、存在延迟，不是实时选课数据。
- `jwxt xk` 实时目录查询需要教务会话。必须先探测 `jwxt xk rounds`；有开放轮次就立即搜索。它比缓存更及时。默认扫描全部模块，以便告知用户课程实际所在模块，即使官方网页因年级隐藏入口。读取并用中文说明 `located_modules`。绝不进入选课或提交接口（`*Oper`、`kcid`、`jx0404id`）。没有开放轮次、实时搜索无结果或失败时，询问是否使用夫子校园缓存，不得自动运行 `precourse search`。
- 公开课程与教师推荐查询为只读，无需教务登录。只能调用 CLI；不得随查询发送教务会话；结果为空时不得编造评价。
- 教务登录后默认只读。除经明确确认的 `jwxt evaluate` 流程外，拒绝实际选课、预选课及所有其他业务表单。`precourse` 缓存查询、`jwxt xk` 实时查询和推荐查询均不授权选课。
- 日历导出只读取课表，并且只有在用户明确确认预览后才写入本地文件。预览本身不算确认。
- 图书馆区域和座位状态查询为只读且无需登录。不得附加教务会话、Cookie、账号或 Token，也不得调用预约、取消、签到或签退接口。如果上游开始要求 Token，应报告上游信息，不要改用登录绕过。
- 不要沿用旧项目的“先用 89 分清除系统限制”等绕过流程。每条命令对每门待评课程最多提交一次。评教 POST 结果不明确时绝不自动重试；停止并请用户到教务系统官方页面核对。
- 需要网络访问。如果 DNS、代理或沙箱阻止访问 `jwc.qfnu.edu.cn`、`zhjw.qfnu.edu.cn`、公开预选课服务或公开推荐查询，应申请网络权限后重试一次。
- 如果教务提示账号已在其他位置登录，立即停止，不要再次自动登录。
- 附件保留官方下载 URL；除非用户明确要求打开某个文件，不要下载二进制内容。

只有在新增通知频道、调试解析遗漏或确认分页时才读取 `references/jwc.md`；只有在调试登录、会话文件、成绩、课表、考试安排解析、培养方案解析或推荐提交时才读取 `references/jwxt.md`；只有需要题库 API 约定时才读取 `references/freshman.md`；只有需要公开预选课接口或字段映射时才读取 `references/precourses.md`；只有需要公开教师推荐接口约定时才读取 `references/recommendations.md`；只有需要图书馆座位接口、区域 ID 或座位状态码时才读取 `references/library.md`。
