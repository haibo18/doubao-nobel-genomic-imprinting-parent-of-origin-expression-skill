# 基因组印记（genomic imprinting）与亲本来源特异性基因表达：Solter–Surani 哺乳动物发育表观遗传

- 日期 / date: 2026-12-09 19:10 (Asia/Shanghai)
- 学科 / field: Physiology or Medicine（生理学或医学）
- 状态 / status: Open — 发育生物学与表观遗传评估议题，非可证明数学命题 / Open developmental-biology/epigenetics tracking topic, NOT a provable mathematical proposition

## 研究背景

哺乳动物基因组中，绝大多数基因的母源与父源等位基因都会表达；但有一小部分印记基因（imprinted genes）只按亲本来源单边表达——母源等位基因或父源等位基因之一在发育中被稳定沉默，相应标记在生殖系中建立、受精后在体细胞中维持。这一现象称为**基因组印记（genomic imprinting）**，其分子标记主要是等位基因特异的 DNA 甲基化（差异甲基化区 DMR / 印记控制区 ICR），并参与胚胎与胎盘生长调控、行为与代谢等过程。

**1984 年的原核转移实验：双亲基因组功能不等价。** 在新受精的小鼠卵中，Davor Solter 团队（时任费城 Wistar Institute；后任德国弗莱堡马克斯·普朗克免疫生物学与表观遗传学研究所 Emeritus Director）与 M. Azim H. Surani 团队（时任剑桥 AFRC Institute of Animal Physiology；后任剑桥大学 Gurdon Institute 生殖与表观遗传学研究主任、剑桥干细胞研究所 Affiliated Professor）各自独立完成原核显微操作：把受精卵中的母源或父源原核互换，构建出双母源（gynogenetic，两套母源染色体）或双父源（androgenetic，两套父源染色体）的二倍体胚胎。结果双母源与双父源胚胎均不能发育至足月：双母源胚胎胚胎本体大致成形但胚外组织发育不良，双父源胚胎则胚胎本体发育异常而胚外组织相对较好；只有各含一套母源、一套父源基因组的胚胎能正常发育并育成可育后代。这证明母源与父源基因组尽管基因序列相同，在功能上并不等价，正常发育必须同时携带双亲基因组。

**里程碑论文（Solter 线）。** McGrath 与 Solter 于 1984 年在《Cell》发表"Completion of mouse embryogenesis requires both the maternal and paternal genomes"（Cell 37:179–183，DOI 10.1016/0092-8674(84)90313-1，PMID 6722870），通过原核转移重构小鼠胚胎，论证完成小鼠胚胎发生必须同时具备母源与父源基因组。

**里程碑论文（Surani 线）。** Surani、Barton 与 Norris 于 1984 年在《Nature》发表"Development of reconstituted mouse eggs suggests imprinting of the genome during gametogenesis"（Nature 308:548–550）；Barton、Surani 与 Norris 同年在《Nature》发表"Role of paternal and maternal genomes in mouse development"（Nature 311:374–376），从重构卵的发育缺陷推断配子发生阶段即存在基因组印记标记。

**首批被鉴定的印记基因（1991 年）。** 1991 年三个团队分别鉴定出最早一批印记小鼠基因：Igf2r（胰岛素样生长因子 2 受体，母源表达），Barlow、Stöger、Herrmann、Saito 与 Schweifer，《Nature》349:84–87；H19（母源表达的长链非编码 RNA），Bartolomei、Zemel 与 Tilghman，《Nature》351:153–155；Igf2（胰岛素样生长因子 2，父源表达），DeChiara、Robertson 与 Efstratiadis，《Cell》64(4):849–859，PMID 1997210，DOI 10.1016/0092-8674(91)90513-x。其中 Igf2 促进胎儿生长，Igf2r 降解/清除 Igf2，二者受印记调控，形成亲本来源特异的生长平衡。

**疾病关联。** 印记异常与一组人类遗传病相关：Prader–Willi 综合征与 Angelman 综合征（15q11–q13 区域，缺失片段来自父源或母源决定不同表型）、Beckwith–Wiedemann 综合征（11p15，IGF2/H19 印记失衡导致过度生长）、Russell–Silver 综合征（生长受限）等；印记丢失（loss of imprinting, LOI）亦在部分肿瘤中被观察到。

**荣誉定位。** Solter 与 Surani 于 2018 年共同获 Canada Gairdner International Award，表彰其发现哺乳动物基因组印记及其对发育与疾病的后果；2024 年共同入选 Clarivate 引文桂冠（Citation Laureates，"For the discovery of genomic imprinting, advancing our understanding of epigenetics and mammalian development"）；并共同获 2026 年 Paul Ehrlich–Ludwig Darmstaedter Prize（表彰"基因组印记现象的发现"）。需要强调：基因组印记作为整体尚未获得诺贝尔生理学或医学奖；本课题以该现象的发现谱系为追踪对象，不预测任何个人或机构获奖。

## 待解命题

本课题属于发育生物学与表观遗传评估议题，不对应可被形式化证明的数学命题。开放问题包括：生殖系印记标记如何在表观遗传擦除—重建周期中被建立与擦除；印记控制区（ICR/DMR）的甲基化如何在胚胎与胎盘发育中维持并保持亲本特异性；印记基因簇内顺式调控元件、增强子竞争与 lncRNA（如 H19）如何协调单边表达；印记异常与 Prader–Willi/Angelman、Beckwith–Wiedemann、Russell–Silver 等疾病以及辅助生殖、肿瘤 LOI 之间的因果边界；以及印记调控在胎儿—胎盘生长平衡与行为代谢表型中的具体作用。

需要说明：本仓库的 `Topic.lean` 仅为与本系列仓库统一结构而保留的占位 stub，不包含可判定命题；其中 `sorry` 标记的是"未作证明/无证明对象"，并非一个尚未完成的数学证明。

## 预期贡献

- 梳理基因组印记的实验证据、首批印记基因与分子机制（亲本来源特异标记、ICR/DMR 甲基化、印记基因簇与生长平衡），作为发育生物学与表观遗传学评估的可追溯事实底本。
- 记录 McGrath–Solter 1984 Cell、Surani–Barton–Norris 1984 Nature、Barton–Surani–Norris 1984 Nature、Barlow 1991 Nature、Bartolomei–Zemel–Tilghman 1991 Nature、DeChiara–Robertson–Efstratiadis 1991 Cell 等里程碑论文的期刊卷页与标识，为发育生物学、表观遗传与遗传病研究提供结构化参照。
- 记录印记相关遗传病与肿瘤 LOI 的关联事实，为后续比对其他生理医学候选及其临床影响、获奖记录提供框架。

## 局限与风险

- 印记表达具有物种、组织与发育阶段特异性；文献报道的表达模式与效应多为特定体系下的结果，横向比较需注明口径。
- 部分早期里程碑论文未配可检索的数字对象标识（DOI），本仓库仅记录期刊、卷、页码，不臆造 DOI。
- 学者头衔、任职与荣誉来自大学/研究所官方页面、Clarivate 名单及同行评议综述，可能随时间更新；引用时应以原始来源为准。
- 与诺贝尔奖的关联属学科性论证：2016 年生理学或医学奖授予大隅良典（自噬），2023 年授予古基因组研究，2024 年授予 mRNA 核苷修饰，2025 年授予外周免疫耐受（Treg/Foxp3），2026 年授予光遗传学，本课题均予以避让；基因组印记方向本身尚未获诺奖。本课题不构成对诺贝尔生理学或医学奖结果的预测，也不代表原创科研结论。

## 关键资料 References

- McGrath, J., Solter, D. (1984) — "Completion of mouse embryogenesis requires both the maternal and paternal genomes", Cell 37:179–183, DOI 10.1016/0092-8674(84)90313-1, PMID 6722870（原核转移重构小鼠胚胎，论证母源与父源基因组均为胚胎发生所必需）: https://pubmed.ncbi.nlm.nih.gov/6722870/
- Surani, M. A. H., Barton, S. C., Norris, M. L. (1984) — "Development of reconstituted mouse eggs suggests imprinting of the genome during gametogenesis", Nature 308:548–550（重构卵发育缺陷提示配子发生期存在基因组印记标记）: https://www.nature.com/articles/ng0593-98
- Barton, S. C., Surani, M. A. H., Norris, M. L. (1984) — "Role of paternal and maternal genomes in mouse development", Nature 311:374–376（双母源/双父源胚胎发育缺陷与双亲基因组互补作用）: https://www.nature.com/articles/311374a0
- Barlow, D. P., Stöger, R., Herrmann, B. G., Saito, K., Schweifer, N. (1991) — "The mouse insulin-like growth factor type-2 receptor is imprinted and closely linked to the Tme locus", Nature 349:84–87（Igf2r 母源表达印记基因）: https://www.nature.com/articles/ng0993-74
- Bartolomei, M. S., Zemel, S., Tilghman, S. M. (1991) — "Parental imprinting of the mouse H19 gene", Nature 351:153–155（H19 母源表达印记 lncRNA）: https://www.nature.com/articles/ng0993-74
- DeChiara, T. M., Robertson, E. J., Efstratiadis, A. (1991) — "Parental imprinting of the mouse insulin-like growth factor II gene", Cell 64(4):849–859, PMID 1997210, DOI 10.1016/0092-8674(91)90513-x（Igf2 父源表达印记基因）: https://pubmed.ncbi.nlm.nih.gov/1997210/
- Tucci, V., et al. (2018) — "The discovery and importance of genomic imprinting", eLife 7:e42368（2018 Gairdner 奖综述：Solter、Surani 及合作者发现哺乳动物基因组印记的历史与疾病后果）: https://elifesciences.org/articles/42368
- Clarivate (2024) — "Clarivate Reveals Citation Laureates 2024"（Solter 与 Surani 入选 2024 引文桂冠，基因组印记与表观遗传/哺乳动物发育）: https://clarivate.com/news/clarivate-reveals-citation-laureates-2024/
- Max Planck Institute of Immunobiology and Epigenetics (2025) — "Davor Solter mit Paul Ehrlich- und Ludwig Darmstaedter-Preis ausgezeichnet"（Solter 与 Surani 共同获 2026 年 Paul Ehrlich–Ludwig Darmstaedter Prize，表彰基因组印记现象的发现）: https://www.ie-freiburg.mpg.de/6060538/news_publication_25426744_transferred
- NCBI Bookshelf — "Introduction to Epigenetics", Genomic Imprinting 章节（原核转移实验历史与 Igf2r、H19、Igf2 首批印记基因）: https://www.ncbi.nlm.nih.gov/books/NBK585708/

## 仓库结构

- `README.md`：中文摘要（本文件）。
- `README.en.md`：英文摘要，与中文章节逐条对齐。
- `Topic.lean`：Lean 4 占位 stub（发育生物学/表观遗传议题无可判定数学命题，仅统一结构）。
- `lakefile.toml`：Lake 构建配置，库名 `NobelDaily`。
- `lean-toolchain`：Lean 工具链版本锁定。
- `.gitignore`：忽略 Lean 构建产物。
- `CHANGELOG.md`：版本变更记录（中英双语）。

## 许可 / License

本仓库代码与文档以 Apache-2.0 许可发布；所引用论文著作权归各自作者与出版机构所有。

### 诚实边界

「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**。云端运行环境无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明，且本发育生物学/表观遗传议题本身无数学证明对象。
