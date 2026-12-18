# 科研知识库 Schema（WorkBuddy 维护规则）

本库是总知识库，下设多个子知识库（domains/<slug>/），避免所有知识点塞入一个网络。每个子库内部是 LLM Wiki 三层结构：raw/ 只读证据层，wiki/ 理解层（agent 维护），根目录本文件为全局规则层。
目录名用英文 slug，中文名写在各子库 index.md 标题。
文献精读使用 scientific-paper-reader-pro skill（六问框架 + 图表拆解 + 方法学批判）。

## 铁律
1. 各子库 raw/ 下文件只读，永不修改、永不删除。结论必须能回溯 raw 原文（DOI + 图表编号/页码）。
2. 不得为省时降低精读规格：六问、逐图 take-home、批判清单三项缺一不可。做不完就报告卡点，不许静默跳步。
3. 概念合并/重命名已有概念页：禁止自动执行，列入 log.md「待确认」等用户点头。新建概念页可以自动。
4. 观点冲突并列保留，标注各自体系/样本/条件，不许抹平成单一结论。
5. 每次入库后 git commit，commit message 写明文献 DOI；diff 供用户审计。
6. 元数据（作者/期刊/年份）必须以 DOI 注册信息或原文首页为准；提取文本缺失时留空并标注待核实，禁止凭模型记忆补全。
7. 事实与解读分离：Results 是数据，Discussion/标题是作者解读，分别标注。


## 分域路由（先定域，再走流程）
1. 入库/查询先确定子库：用户指定优先；未指定则按文献主题匹配已有子库的范围（见各子库 index.md）；匹配不上或跨两域且无法判定，必须先问用户，不许猜着塞。
2. 查询默认只查一个子库（其 index.md + wiki/）；跨域问题才扫总目录 index.md 并逐域查，回答标注每条证据所属子库。
3. 新建子库分两种情形：
   - 用户明确下令新建（如「新建汉藏语系知识库，精读这几篇文献，然后入库」）：该指令本身即确认，不受篇数门槛限制，立即按第 6 条建骨架（slug 由 agent 取英文/拼音短名，如 sino-tibetan，中文名写入该子库 index.md 标题并在交付时报告 slug），更新总目录 index.md，然后把随附文献逐篇按入库流程精读入该子库；概念只在本子库内建/追加，与其他子库同名概念不自动合并、不自动晋升 _shared/（只在 log.md「待确认」提议）。
   - agent 自行提议新建：须有明确独立问题且预计持续入库（约 ≥5 篇），先报用户确认才建。临时零散文献先放最接近的子库。
4. 概念分层：域内概念留在子库 wiki/concepts/；被两个以上子库使用的实体（基因/细胞类型/通用方法）可提议晋升 _shared/concepts/，晋升/合并/重命名一律列入该子库 log.md「待确认」等用户点头（铁律 3）。
5. 跨域链接只走 _shared/ 共享层，子库之间不直接互链。
6. 子库骨架：domains/<slug>/{index.md, log.md, raw/papers/, wiki/{papers,concepts,methods}/}；建域时同步更新总目录 index.md。

## 入库流程（ingest，在所属子库内执行）
1. 原文（PDF/全文文本）存 domains/<slug>/raw/papers/<第一作者年份-短题>/，含 metadata.md（DOI/期刊/年份/提取质量）。
2. 用 scientific-paper-reader-pro 精读，按 根目录 templates/paper-note.md 生成该子库 wiki/papers/ 文献页。
3. 提取概念：查该子库 wiki/concepts/ 与 _shared/concepts/ 已有页，有则追加证据条目（结论+DOI+日期+图表锚点），无则按 templates/concept.md 新建。
4. 文献页与概念页双向 wikilink；更新该子库 index.md；该子库 log.md 追加一条入库记录。
5. git add + commit + push（远程 origin=github.com/Fanxu2016/research-kb 私有仓库，只同步 wiki 层，raw/ 已 gitignore）。

## 查询（query）
先按分域路由确定子库，检索其 wiki/（及 _shared/），沿双链回溯该子库 raw/ 原文核对，回答标注引用路径（文献页+概念页+原文锚点），
单独列出分歧、信息缺口与待核实内容。库里没有就明说没有，不许用模型记忆冒充库内知识。

## 体检（lint）
查：失效链接、孤立概念页（无文献引用）、无锚点结论、过期/被推翻条目、概念重复候选。
只报告不自动合并，候选写入所属子库 log.md「待确认」。

## Gap/假设节点（2026-12-18）
- find-research-gap 技能精读文献自动入库本库对应子库；阶段3确认 gap 生成 wiki/gaps/ 页、科学问题生成 wiki/hypotheses/ 页（模板 templates/gap.md、templates/hypothesis.md），以 wikilink 连支撑文献/概念/所答 gap，使图谱呈现 文献簇→gap→假设 链。无文献链接的孤立 gap 视为伪 gap 警告。
