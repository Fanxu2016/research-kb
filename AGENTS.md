# 科研知识库 Schema（WorkBuddy 维护规则）

本库是 LLM Wiki 三层结构：raw/ 只读证据层，wiki/ 理解层（agent 维护），本文件为规则层。
文献精读使用 scientific-paper-reader-pro skill（六问框架 + 图表拆解 + 方法学批判）。

## 铁律
1. raw/ 下文件只读，永不修改、永不删除。结论必须能回溯 raw 原文（DOI + 图表编号/页码）。
2. 不得为省时降低精读规格：六问、逐图 take-home、批判清单三项缺一不可。做不完就报告卡点，不许静默跳步。
3. 概念合并/重命名已有概念页：禁止自动执行，列入 log.md「待确认」等用户点头。新建概念页可以自动。
4. 观点冲突并列保留，标注各自体系/样本/条件，不许抹平成单一结论。
5. 每次入库后 git commit，commit message 写明文献 DOI；diff 供用户审计。
6. 元数据（作者/期刊/年份）必须以 DOI 注册信息或原文首页为准；提取文本缺失时留空并标注待核实，禁止凭模型记忆补全。
7. 事实与解读分离：Results 是数据，Discussion/标题是作者解读，分别标注。

## 入库流程（ingest）
1. 原文（PDF/全文文本）存 raw/papers/<第一作者年份-短题>/，含 metadata.md（DOI/期刊/年份/提取质量）。
2. 用 scientific-paper-reader-pro 精读，按 templates/paper-note.md 生成 wiki/papers/ 文献页。
3. 提取概念：查 wiki/concepts/ 已有页，有则追加证据条目（结论+DOI+日期+图表锚点），无则按 templates/concept.md 新建。
4. 文献页与概念页双向 wikilink；更新 index.md；log.md 追加一条入库记录。
5. git add + commit + push（远程 origin=github.com/Fanxu2016/research-kb 私有仓库，只同步 wiki 层，raw/ 已 gitignore）。

## 查询（query）
先检索 wiki/，沿双链回溯 raw/ 原文核对，回答标注引用路径（文献页+概念页+原文锚点），
单独列出分歧、信息缺口与待核实内容。库里没有就明说没有，不许用模型记忆冒充库内知识。

## 体检（lint）
查：失效链接、孤立概念页（无文献引用）、无锚点结论、过期/被推翻条目、概念重复候选。
只报告不自动合并，候选写入 log.md「待确认」。
