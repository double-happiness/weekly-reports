# weekly-reports

个人研发周报归档仓库，纯 Markdown，无代码、无构建。

## 目录
- `YYYY-MM-DD.md`：每周周报，文件名取本周四日期（周期为上周四 ~ 本周四）
- `TEMPLATE.md`：周报模板（2026-09-11 定型），结构与写法口径以其文件头注释为准

## 写作约定
- 板块标题用二级标题：`## 上周计划核销`、`## 工作N：…`；加粗只用于段内强调
- 每个工作项六字段固定顺序：【当前阶段】【完成进度】【预计完成时间】【当前风险/卡点】【下周对应计划】【等待关系】
- 字段行末保留两个空格（Markdown 强制换行），工作项之间空一行，不加分隔线
- 正文禁止：提交次数、代码行数、文档份数、人日估算、本地文件路径、内部工作计划
- 文末备忘用 HTML 注释（`<!-- -->`），领导不可见，作为下周生成的输入

## 素材来源
- 扫描 `~/conference`、`~/im-sdk`、`~/code` 下所有 git 仓（提交标题 + 正文 + 新增文档 + 未提交改动 + worktree）
- 中文文件名需 `git -c core.quotepath=false`
- Anjaz 缺陷单：通过 MCP `anjaz`（只读工具）拉取负责人是我、由 open 变为 close 的 bug，按 close 时间落在统计区间内计，单号与 git 提交双向对账；单号写进正文（如 `W38-48078`）；本周已修复、待复测（Pending Test）的单也逐条写，单列「已修复待复测 N 起」，不计入闭环数

## 发布（每次生成周报后必做，不必再问）
自 2026-12-17 这期起执行；更早的周报不补传、不改动。

1. 本地：提交 `YYYY-MM-DD.md`
2. git 远端：直接 `git push origin main`，不 force push
3. Matrx Docs：在团队 Report 文件夹 https://docs.matrx.io/spaces/XwpO6gE9NYlAKmk6YSNHJ6/folder/VB8HAJv6Y3NtHeUfhHLHtn 的当周文档里放一份，走 MCP `matrx-docs`
   - 文档名 `周报 W<周数> <本周一 MMDD>`，例：`周报 W51 1214`；已有就追加自己的一段，没有就新建
   - 全组共用，只改自己的段落；只放正文，文末备忘（HTML 注释）不上传
   - 之后改周报，git 和文档两边一起改；改文档前先重读，文档上的手工修改以文档为准并同步回本地

## 禁改
- 已归档的历史周报不改动，除非用户明确要求
- `TEMPLATE.md` 结构只在用户明确要求时调整

## Git
- Conventional Commits，例：`docs: 添加 2026-10-16 周报`
