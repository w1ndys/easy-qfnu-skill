# easy-qfnu-skill（曲奇 Skill）

面向 AI Agent 的曲阜师范大学校园查询 Skill，同时提供一个只依赖 Python 标准库的命令行工具。

本项目由个人兴趣开发，与学校官网无关。除“经用户明确确认后提交评教”外，所有功能均为只读查询。

## 支持能力

- 教务处通知与公告
- 新生入学考试题库搜索
- 预选课缓存查询、选课期间实时目录查询
- 公开课程与教师推荐查询
- 图书馆座位实时状态查询
- 强智教务登录、个人状态与课程成绩、课表、考试安排、培养方案查询
- 课表导出为日历文件
- 评教预览，以及在用户明确确认后提交评教

本工具不支持选课、预选课、占座、签到或签退，也不会提交反馈和课程推荐。

## 快速开始

需要 Python 3，无需安装依赖。在仓库根目录验证：

```bash
./scripts/easy-qfnu version
```

推荐直接在支持本 Skill 的 Agent 中使用，例如：“查一下最近的重要通知”“看看我本周的课表”。Agent 会按 `SKILL.md` 调用对应命令；完整规则和命令见 `SKILL.md`。

## 常用命令

```bash
# 教务处通知
./scripts/easy-qfnu jwc list --channel notices --limit 10
./scripts/easy-qfnu jwc search "选课"

# 预选课缓存与公开推荐
./scripts/easy-qfnu precourse search "音乐鉴赏"
./scripts/easy-qfnu recommendation search --course "高等数学"

# 选课期间实时目录（需要教务登录）
./scripts/easy-qfnu jwxt xk rounds
./scripts/easy-qfnu jwxt xk search --course "音乐鉴赏"

# 图书馆座位
./scripts/easy-qfnu library areas
./scripts/easy-qfnu library seats --area 12 --free-only
```

命令统一输出 JSON。

## 教务登录

使用强智教务前先登录：

```bash
./scripts/easy-qfnu jwxt captcha --out /tmp/jwxt-captcha.png
./scripts/easy-qfnu jwxt login --username <学号> --password <密码> --captcha <验证码>
./scripts/easy-qfnu jwxt status
```

验证码需要由 Agent 看图识别，或由用户读出。密码和会话文件默认不会保存；只有显式传入 `--save-credentials yes` 或设置 `QFNU_JWXT_SAVE_CREDENTIALS=yes` 才会保存凭据。不要把密码、Cookie 或 Token 提交到仓库。

登录后常用查询：

```bash
./scripts/easy-qfnu jwxt grades --semester 2025-2026-3
./scripts/easy-qfnu jwxt schedule --semester 2025-2026-3 --week 1
./scripts/easy-qfnu jwxt exams --semester 2025-2026-3
./scripts/easy-qfnu jwxt program
```

## 评教

先查看待评课程，再生成预览：

```bash
./scripts/easy-qfnu jwxt evaluations
./scripts/easy-qfnu jwxt evaluate --score 89
```

`--score` 表示目标总分，CLI 会选择最接近且满足教务限制的方案。教务要求各指标不能全部选择同一个选项，因此全同档组合会被排除；同一总分下若存在不同选法，会保留满足限制的方案。

预览不会提交。核对课程、教师、各指标选项和总分后，只有用户在当前对话中明确同意，才可加 `--confirm` 提交指定课程：

```bash
./scripts/easy-qfnu jwxt evaluate --score 89 --course 0 --confirm
```

## 数据说明

- 预选课缓存是后台定时快照，可能有延迟，不等同于实时选课结果。
- `jwxt xk search` 是选课期间的实时目录查询，但只查询，不提交选课。
- 图书馆结果只是实时快照，不会预约座位；状态为“空闲”的座位仍可能被他人占用。
- 教务、图书馆及公开查询服务均需网络访问。

## 仓库来源

源码、版本 Tag 和公开 Release：<https://github.com/w1ndys/easy-qfnu-skill>。
