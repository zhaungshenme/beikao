# 内置题库来源与许可

本版共 2125 道题：保留原有 2000 道原创模拟题，新增 125 道有明确公开来源的题目译编。来源筛选中的“已有公开题”包含公开练习和历年试题，不表示全部是考试真题。各题 `source`、`referenceUrls` 与本清单共同记录出处。

软件根目录的 MIT 许可不替代第三方题目及其译编的许可。以下材料只构成可区分的题库部分；再次分发时须保留其作者、原来源、许可和变更记录，不能把整个混合题库声明为 MIT。

## JavaScript Questions：88 题

- 作者：Lydia Hallie，Copyright (c) 2019 Lydia Hallie。
- 来源：[JavaScript Questions](https://github.com/lydiahallie/javascript-questions)，固定版本 `a8b427b9f7f94f1a2965144ba544b475c5f65829` 的 [中文译本](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md)。原仓库始于 2019 年，是公开练习题集合，非本项目原创，也不是考试真题。
- 许可：[MIT 原许可副本](licenses/javascript-questions-MIT.txt)。中文题干和作者解析沿用该固定版本的中文译文；本项目整理 Markdown/HTML 外层排版、保留代码文本，补充独立浏览器普通非严格脚本的可见环境说明。题面明确模块或严格模式时以其说明为准，对象按日志调用时的属性值理解。
- 题号规则：`WEB-LH-NNN` 对应上游第 N 题，非连续选取。通用讲解注明作者原解及出处，整理时间不冒充原题发表时间。代码片段仅作文本显示。

## CNP3 网络教材练习：17 题

- 作者：Olivier Bonaventure，教材 *Computer Networking: Principles, Protocols and Practice* 第 2 版。
- 来源：[cnp3](https://github.com/obonaventure/cnp3)，固定版本 `155b3a61690f282a7c72fe117fcd3b83c7c09035` 的 [`book-2nd/mcq-ex/`](https://github.com/obonaventure/cnp3/tree/155b3a61690f282a7c72fe117fcd3b83c7c09035/book-2nd/mcq-ex)。这些是教材草稿中的原生选择题练习，不是正式考试真题。
- 许可：[上游 CC BY-SA 3.0 许可声明副本](licenses/cnp3-CC-BY-SA-3.0.txt)，[CC BY-SA 3.0 许可全文](https://creativecommons.org/licenses/by-sa/3.0/legalcode)。本项目的中文译编、固定抽样及译者解析亦按 CC BY-SA 3.0 提供。个别源文件标注 CC BY 3.0，本项目按教材根许可的 CC BY-SA 3.0 保守保留共享要求。
- 变更：从各原题既有正误选项池依原题配置作一次固定抽样，稳定选项顺序后中译，不生成新参数或新选项；译者编写解析并明确必要条件。NET-CNP3-014 补充原章节前题的逐位偶校验约定，供独立作答。抽样与翻译不表示原作者对本项目背书。
- 题号 `NET-CNP3-NNN` 是本项目稳定映射 ID，原题 key 和源文件链接见逐题索引；不依赖 ID 连续性。

## MIT OCW 6.858 历年试题译编：20 题

- 署名：MIT OpenCourseWare；6.858 *Computer Systems Security*；课程教师 Nickolai Zeldovich。原试题年份为 2011、2012、2013、2014，均来自该课程归档的 Quiz II 与官方 solutions。
- 来源：[官方历年试卷页](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/pages/exams/)。年份取自原卷，不把课程归档页的 2014 误作全部题目的年份。
- 许可：**[CC BY-NC-SA 4.0 许可全文副本](licenses/mit-ocw-CC-BY-NC-SA-4.0.txt)**；[MIT OCW 使用条款](https://ocw.mit.edu/pages/privacy-and-terms-of-use/)。本部分仅限非商业性使用，译编及其再改编须按同一许可共享，并保留署名与变更说明。软件的 MIT 许可不放宽这些要求。
- 变更：中文翻译，原多项判断小题独立呈现为二选一；四道原“是/否并说明理由”试题转为二选一，明确为题型译编；官方答案和译者说明区分呈现。SRP 题保留原卷全部五项假设；2013 Q2-05 将官方解答中的容量模型补入题面，作为编辑补充明确标注。RSA 侧信道题限定原论文攻击、查询量和题面条件，不泛化为所有实现。
- 题号 `MIT-YYYY-Q2-NN[字母]` 对应原卷年份、Quiz II 和原题/子题号。课程与作者未对本项目背书。

## 原有原创模拟题

原有 2000 题及其原解析、对应通用讲解保留。它们是原创模拟练习材料，不冒称已有题或官方真题；参考链接不转授目标网页或文档的版权。本次新增题审核不表示已重新逐题事实审核全部旧题。

## 逐题索引

各题在下表记录原题号及固定来源。译文或题型调整遵循上述对应来源的说明；表内额外备注记录该题独有的编辑变更。

<!-- approved-question-index -->

| 本项目题号 | 原题号与固定来源 | 许可 | 编辑记录 |
| --- | --- | --- | --- |
| WEB-LH-001 | [第 1 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L12) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-002 | [第 2 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L44) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-004 | [第 4 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L110) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-012 | [第 12 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L370) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-013 | [第 13 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L404) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-015 | [第 15 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L442) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-016 | [第 16 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L471) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-017 | [第 17 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L507) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-018 | [第 18 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L538) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-020 | [第 20 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L601) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-021 | [第 21 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L630) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-023 | [第 23 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L678) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-024 | [第 24 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L706) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-025 | [第 25 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L737) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-026 | [第 26 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L761) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-027 | [第 27 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L779) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-028 | [第 28 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L805) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-029 | [第 29 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L834) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-031 | [第 31 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L921) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-036 | [第 36 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L1079) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-038 | [第 38 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L1132) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-039 | [第 39 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L1169) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-040 | [第 40 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L1190) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-041 | [第 41 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L1219) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-042 | [第 42 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L1248) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-043 | [第 43 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L1271) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-044 | [第 44 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L1294) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-047 | [第 47 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L1399) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-048 | [第 48 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L1429) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-049 | [第 49 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L1456) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-050 | [第 50 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L1481) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-054 | [第 54 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L1613) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-055 | [第 55 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L1652) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-056 | [第 56 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L1693) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-058 | [第 58 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L1756) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-059 | [第 59 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L1785) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-060 | [第 60 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L1827) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-061 | [第 61 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L1853) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-063 | [第 63 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L1918) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-068 | [第 68 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L2114) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-069 | [第 69 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L2139) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-070 | [第 70 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L2166) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-073 | [第 73 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L2264) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-074 | [第 74 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L2298) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-078 | [第 78 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L2419) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-079 | [第 79 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L2468) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-081 | [第 81 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L2531) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-082 | [第 82 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L2564) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-083 | [第 83 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L2602) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-084 | [第 84 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L2639) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-086 | [第 86 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L2697) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-087 | [第 87 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L2726) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-088 | [第 88 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L2751) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-089 | [第 89 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L2788) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-091 | [第 91 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L2858) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-092 | [第 92 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L2885) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-093 | [第 93 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L2915) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-094 | [第 94 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L2951) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-095 | [第 95 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L2987) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-099 | [第 99 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L3141) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-101 | [第 101 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L3201) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-107 | [第 107 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L3418) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-109 | [第 109 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L3472) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-110 | [第 110 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L3502) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-113 | [第 113 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L3634) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-115 | [第 115 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L3686) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-116 | [第 116 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L3722) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-117 | [第 117 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L3763) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-122 | [第 122 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L3916) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-123 | [第 123 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L3944) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-125 | [第 125 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L4006) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-127 | [第 127 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L4070) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-129 | [第 129 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L4128) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-130 | [第 130 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L4158) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-131 | [第 131 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L4191) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-134 | [第 134 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L4311) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-136 | [第 136 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L4406) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-137 | [第 137 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L4433) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-138 | [第 138 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L4465) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-142 | [第 142 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L4624) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-145 | [第 145 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L4716) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-146 | [第 146 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L4744) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-147 | [第 147 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L4779) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-148 | [第 148 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L4815) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-149 | [第 149 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L4857) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-151 | [第 151 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L4924) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-153 | [第 153 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L4991) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| WEB-LH-155 | [第 155 题](https://github.com/lydiahallie/javascript-questions/blob/a8b427b9f7f94f1a2965144ba544b475c5f65829/zh-CN/README-zh_CN.md#L5056) | MIT | 中文译本排版整理、补充可见运行环境；作者原解保留。 |
| NET-CNP3-001 | [mcq-app:DNS1](https://github.com/obonaventure/cnp3/blob/155b3a61690f282a7c72fe117fcd3b83c7c09035/book-2nd/mcq-ex/mcq-app.rst#L19) | CC BY-SA 3.0 | 固定抽样、中译、译者解析。 |
| NET-CNP3-002 | [mcq-app:DNS2](https://github.com/obonaventure/cnp3/blob/155b3a61690f282a7c72fe117fcd3b83c7c09035/book-2nd/mcq-ex/mcq-app.rst#L40) | CC BY-SA 3.0 | 固定抽样、中译、译者解析。 |
| NET-CNP3-003 | [mcq-app:email1](https://github.com/obonaventure/cnp3/blob/155b3a61690f282a7c72fe117fcd3b83c7c09035/book-2nd/mcq-ex/mcq-app.rst#L66) | CC BY-SA 3.0 | 固定抽样、中译、译者解析。 |
| NET-CNP3-004 | [mcq-app:email2](https://github.com/obonaventure/cnp3/blob/155b3a61690f282a7c72fe117fcd3b83c7c09035/book-2nd/mcq-ex/mcq-app.rst#L86) | CC BY-SA 3.0 | 固定抽样、中译、译者解析。 |
| NET-CNP3-005 | [mcq-app:http3](https://github.com/obonaventure/cnp3/blob/155b3a61690f282a7c72fe117fcd3b83c7c09035/book-2nd/mcq-ex/mcq-app.rst#L275) | CC BY-SA 3.0 | 固定抽样、中译、译者解析。 |
| NET-CNP3-006 | [mcq-app:http4](https://github.com/obonaventure/cnp3/blob/155b3a61690f282a7c72fe117fcd3b83c7c09035/book-2nd/mcq-ex/mcq-app.rst#L300) | CC BY-SA 3.0 | 固定抽样、中译、译者解析。 |
| NET-CNP3-007 | [mcq-ipv6:ip6addre](https://github.com/obonaventure/cnp3/blob/155b3a61690f282a7c72fe117fcd3b83c7c09035/book-2nd/mcq-ex/mcq-ipv6.rst#L52) | CC BY-SA 3.0 | 固定抽样、中译、译者解析。 |
| NET-CNP3-008 | [mcq-ipv6:ipv6addrb](https://github.com/obonaventure/cnp3/blob/155b3a61690f282a7c72fe117fcd3b83c7c09035/book-2nd/mcq-ex/mcq-ipv6.rst#L89) | CC BY-SA 3.0 | 固定抽样、中译、译者解析。 |
| NET-CNP3-009 | [mcq-ipv6:ipv6addr](https://github.com/obonaventure/cnp3/blob/155b3a61690f282a7c72fe117fcd3b83c7c09035/book-2nd/mcq-ex/mcq-ipv6.rst#L714) | CC BY-SA 3.0 | 固定抽样、中译、译者解析。 |
| NET-CNP3-011 | [mcq-reliability:bitstuffing](https://github.com/obonaventure/cnp3/blob/155b3a61690f282a7c72fe117fcd3b83c7c09035/book-2nd/mcq-ex/mcq-reliability.rst#L21) | CC BY-SA 3.0 | 固定抽样、中译、译者解析。 |
| NET-CNP3-012 | [mcq-reliability:charstuffing](https://github.com/obonaventure/cnp3/blob/155b3a61690f282a7c72fe117fcd3b83c7c09035/book-2nd/mcq-ex/mcq-reliability.rst#L74) | CC BY-SA 3.0 | 固定抽样、中译、译者解析。 |
| NET-CNP3-014 | [mcq-reliability:errorcorrection](https://github.com/obonaventure/cnp3/blob/155b3a61690f282a7c72fe117fcd3b83c7c09035/book-2nd/mcq-ex/mcq-reliability.rst#L195) | CC BY-SA 3.0 | 固定抽样、中译、译者解析。题面补充原章节前题的逐位偶校验约定。 |
| NET-CNP3-015 | [mcq-sharing:ALOHA1](https://github.com/obonaventure/cnp3/blob/155b3a61690f282a7c72fe117fcd3b83c7c09035/book-2nd/mcq-ex/mcq-sharing.rst#L13) | CC BY-SA 3.0 | 固定抽样、中译、译者解析。 |
| NET-CNP3-016 | [mcq-sharing:CSMA](https://github.com/obonaventure/cnp3/blob/155b3a61690f282a7c72fe117fcd3b83c7c09035/book-2nd/mcq-ex/mcq-sharing.rst#L32) | CC BY-SA 3.0 | 固定抽样、中译、译者解析。 |
| NET-CNP3-017 | [mcq-sharing:CSMACD](https://github.com/obonaventure/cnp3/blob/155b3a61690f282a7c72fe117fcd3b83c7c09035/book-2nd/mcq-ex/mcq-sharing.rst#L49) | CC BY-SA 3.0 | 固定抽样、中译、译者解析。 |
| NET-CNP3-019 | [mcq-sharing:CSMACA](https://github.com/obonaventure/cnp3/blob/155b3a61690f282a7c72fe117fcd3b83c7c09035/book-2nd/mcq-ex/mcq-sharing.rst#L109) | CC BY-SA 3.0 | 固定抽样、中译、译者解析。 |
| NET-CNP3-020 | [network-stp:stp1](https://github.com/obonaventure/cnp3/blob/155b3a61690f282a7c72fe117fcd3b83c7c09035/book-2nd/mcq-ex/network-stp.rst#L26) | CC BY-SA 3.0 | 固定抽样、中译、译者解析。 |
| MIT-2012-Q2-01A | [2012 Quiz II 01A，PDF 第 2 页](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/1228a9016c6a2043ceeb4865949e9fc6_MIT6_858F14_q12-2_sol.pdf#page=2) | CC BY-NC-SA 4.0 | 题干及选项中文翻译；原多项判断小题分别呈现为二选一；保留官方答案；解释中明确区分官方答案和译者说明。 |
| MIT-2012-Q2-01B | [2012 Quiz II 01B，PDF 第 2 页](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/1228a9016c6a2043ceeb4865949e9fc6_MIT6_858F14_q12-2_sol.pdf#page=2) | CC BY-NC-SA 4.0 | 题干及选项中文翻译；原多项判断小题分别呈现为二选一；保留官方答案；解释中明确区分官方答案和译者说明。 |
| MIT-2012-Q2-01C | [2012 Quiz II 01C，PDF 第 2 页](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/1228a9016c6a2043ceeb4865949e9fc6_MIT6_858F14_q12-2_sol.pdf#page=2) | CC BY-NC-SA 4.0 | 题干及选项中文翻译；原多项判断小题分别呈现为二选一；保留官方答案；解释中明确区分官方答案和译者说明。 |
| MIT-2013-Q2-07A | [2013 Quiz II 07A，PDF 第 6 页](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/98dbe42dfbf8d6057a63cfb62411c384_MIT6_858F14_q13_2_sol.pdf#page=6) | CC BY-NC-SA 4.0 | 题干及选项中文翻译；原多项判断小题分别呈现为二选一；保留官方答案；解释中明确区分官方答案和译者说明。 |
| MIT-2013-Q2-07B | [2013 Quiz II 07B，PDF 第 6 页](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/98dbe42dfbf8d6057a63cfb62411c384_MIT6_858F14_q13_2_sol.pdf#page=6) | CC BY-NC-SA 4.0 | 题干及选项中文翻译；原多项判断小题分别呈现为二选一；保留官方答案；解释中明确区分官方答案和译者说明。 |
| MIT-2013-Q2-07C | [2013 Quiz II 07C，PDF 第 6 页](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/98dbe42dfbf8d6057a63cfb62411c384_MIT6_858F14_q13_2_sol.pdf#page=6) | CC BY-NC-SA 4.0 | 题干及选项中文翻译；原多项判断小题分别呈现为二选一；保留官方答案；解释中明确区分官方答案和译者说明。 |
| MIT-2013-Q2-07D | [2013 Quiz II 07D，PDF 第 6 页](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/98dbe42dfbf8d6057a63cfb62411c384_MIT6_858F14_q13_2_sol.pdf#page=6) | CC BY-NC-SA 4.0 | 题干及选项中文翻译；原多项判断小题分别呈现为二选一；保留官方答案；解释中明确区分官方答案和译者说明。 |
| MIT-2013-Q2-07E | [2013 Quiz II 07E，PDF 第 6 页](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/98dbe42dfbf8d6057a63cfb62411c384_MIT6_858F14_q13_2_sol.pdf#page=6) | CC BY-NC-SA 4.0 | 题干及选项中文翻译；原多项判断小题分别呈现为二选一；保留官方答案；解释中明确区分官方答案和译者说明。 |
| MIT-2013-Q2-07F | [2013 Quiz II 07F，PDF 第 6 页](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/98dbe42dfbf8d6057a63cfb62411c384_MIT6_858F14_q13_2_sol.pdf#page=6) | CC BY-NC-SA 4.0 | 题干及选项中文翻译；原多项判断小题分别呈现为二选一；保留官方答案；解释中明确区分官方答案和译者说明。 |
| MIT-2013-Q2-07G | [2013 Quiz II 07G，PDF 第 6 页](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/98dbe42dfbf8d6057a63cfb62411c384_MIT6_858F14_q13_2_sol.pdf#page=6) | CC BY-NC-SA 4.0 | 题干及选项中文翻译；原多项判断小题分别呈现为二选一；保留官方答案；解释中明确区分官方答案和译者说明。 |
| MIT-2013-Q2-04 | [2013 Quiz II 04，PDF 第 5 页](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/98dbe42dfbf8d6057a63cfb62411c384_MIT6_858F14_q13_2_sol.pdf#page=5) | CC BY-NC-SA 4.0 | 题干及选项中文翻译；原多项判断小题分别呈现为二选一；保留官方答案；解释中明确区分官方答案和译者说明。 |
| MIT-2013-Q2-05 | [2013 Quiz II 05，PDF 第 5 页](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/98dbe42dfbf8d6057a63cfb62411c384_MIT6_858F14_q13_2_sol.pdf#page=5) | CC BY-NC-SA 4.0 | 题干及选项中文翻译；原多项判断小题分别呈现为二选一；保留官方答案；解释中明确区分官方答案和译者说明。为独立答题，题干显式补入原官方解答给出的防火墙容量瓶颈模型，并标明补充。 |
| MIT-2013-Q2-06 | [2013 Quiz II 06，PDF 第 5 页](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/98dbe42dfbf8d6057a63cfb62411c384_MIT6_858F14_q13_2_sol.pdf#page=5) | CC BY-NC-SA 4.0 | 题干及选项中文翻译；原多项判断小题分别呈现为二选一；保留官方答案；解释中明确区分官方答案和译者说明。 |
| MIT-2013-Q2-16A | [2013 Quiz II 16A，PDF 第 13 页](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/98dbe42dfbf8d6057a63cfb62411c384_MIT6_858F14_q13_2_sol.pdf#page=13) | CC BY-NC-SA 4.0 | 题干及选项中文翻译；原多项判断小题分别呈现为二选一；保留官方答案；解释中明确区分官方答案和译者说明。 |
| MIT-2013-Q2-16B | [2013 Quiz II 16B，PDF 第 13 页](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/98dbe42dfbf8d6057a63cfb62411c384_MIT6_858F14_q13_2_sol.pdf#page=13) | CC BY-NC-SA 4.0 | 题干及选项中文翻译；原多项判断小题分别呈现为二选一；保留官方答案；解释中明确区分官方答案和译者说明。 |
| MIT-2013-Q2-16C | [2013 Quiz II 16C，PDF 第 13 页](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/98dbe42dfbf8d6057a63cfb62411c384_MIT6_858F14_q13_2_sol.pdf#page=13) | CC BY-NC-SA 4.0 | 题干及选项中文翻译；原多项判断小题分别呈现为二选一；保留官方答案；解释中明确区分官方答案和译者说明。 |
| MIT-2011-Q2-06 | [2011 Quiz II 06，PDF 第 5 页](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/339ef1f79bd24248a123a38795567efc_MIT6_858F14_q11-2_sol.pdf#page=5) | CC BY-NC-SA 4.0 | 原题要求是非判断并说明理由；保留是非判断、转换为二选一展示；中文翻译及译者解释；原解答的概率与预算限定不改为绝对不可能。 |
| MIT-2011-Q2-07 | [2011 Quiz II 07，PDF 第 5 页](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/339ef1f79bd24248a123a38795567efc_MIT6_858F14_q11-2_sol.pdf#page=5) | CC BY-NC-SA 4.0 | 原题要求是非判断并说明理由；保留是非判断、转换为二选一展示；中文翻译及译者解释；原解答的概率与预算限定不改为绝对不可能。 |
| MIT-2014-Q2-07 | [2014 Quiz II 07，PDF 第 8 页](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/2efbc3b1567745589cf4ba55cd6dc819_MIT6_858F14_q14_2_sol.pdf#page=8) | CC BY-NC-SA 4.0 | 原题要求是非判断并说明理由；保留是非判断、转换为二选一展示；中文翻译及译者解释；原解答的概率与预算限定不改为绝对不可能。 |
| MIT-2014-Q2-08 | [2014 Quiz II 08，PDF 第 8 页](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/2efbc3b1567745589cf4ba55cd6dc819_MIT6_858F14_q14_2_sol.pdf#page=8) | CC BY-NC-SA 4.0 | 原题要求是非判断并说明理由；保留是非判断、转换为二选一展示；中文翻译及译者解释；原解答的概率与预算限定不改为绝对不可能。 |
