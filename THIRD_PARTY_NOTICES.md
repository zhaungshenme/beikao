# 第三方声明

备考在现有前端项目基础上开发，保留项目根目录的 [LICENSE](LICENSE)。该文件包含以下上游版权声明与 MIT 许可全文：

> Copyright (c) 2019 RuoYi-Vue-Plus

MIT 许可要求在软件的副本或实质性部分中保留版权声明及许可声明。发布或再次分发本项目时，请一并保留 `LICENSE` 与本文件。

## 上游来源

| 项目 | 来源 | 说明 |
| --- | --- | --- |
| RuoYi-Vue-Plus | [GitHub](https://github.com/dromara/RuoYi-Vue-Plus) · [Gitee](https://gitee.com/dromara/RuoYi-Vue-Plus) | 根许可证中的署名上游。 |
| plus-ui | [Gitee](https://gitee.com/JavaLionLi/plus-ui) | 原前端工程的仓库来源，保留其作者与许可证信息。 |
| exam-platform | [GitHub](https://github.com/Alanosy/exam-platform) | 原工程中的考试平台来源链接，作为沿用代码的来源说明保留。 |

以上说明用于保留现有来源与署名，不代表这些上游项目为备考背书，也不构成对未核验第三方素材的额外许可。再次分发具体第三方文件时，仍须遵守该文件及其上游附带的许可条件。

## 依赖与服务

Vue、Element Plus、Vite 及其他依赖的名称、版本由 `package.json` 与 `package-lock.json` 记录。它们按各自许可证提供；本项目的 MIT 声明不替代依赖包自带的版权及许可文件。

模型 API、DeepSeek Search／Fetch 和其他兼容服务由其各自服务商提供，使用条款、可用范围及费用由服务商决定。本项目不包含或转授模型服务账号、额度与密钥。

## 题库与个人内容

公开源码包随附 2125 道题及对应通用讲解：原有 2000 道原创模拟题，新增 125 道已有公开题译编。个人笔记、学习记录、私人模型回复与检索档案不随包发布。使用者自行导入的题库及外部检索资料不因本项目的源码许可证而获得重新分发许可。

新增第三方题目及其译编按以下许可提供，**不能将软件根目录的 MIT 许可套用于整个题库**：

| 题目来源 | 数量 | 署名与许可 | 本项目变更 |
| --- | ---: | --- | --- |
| [JavaScript Questions](https://github.com/lydiahallie/javascript-questions) | 88 | Copyright (c) 2019 Lydia Hallie；[MIT 许可副本](study/data/licenses/javascript-questions-MIT.txt) | 选取已有中文译本，整理排版，补充可见运行环境说明；保留作者原解及署名。 |
| [Computer Networking: Principles, Protocols and Practice，CNP3](https://github.com/obonaventure/cnp3) | 17 | Olivier Bonaventure；[CC BY-SA 3.0 上游许可声明](study/data/licenses/cnp3-CC-BY-SA-3.0.txt) · [许可全文](https://creativecommons.org/licenses/by-sa/3.0/legalcode) | 原题池固定抽样、中译与译者解析；必要时补原章节前题约定，明确记录变更。此部分译编按 CC BY-SA 3.0 共享。 |
| [MIT OpenCourseWare 6.858 Computer Systems Security](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/pages/exams/) | 20 | MIT OpenCourseWare；课程教师 Nickolai Zeldovich；[CC BY-NC-SA 4.0 许可全文副本](study/data/licenses/mit-ocw-CC-BY-NC-SA-4.0.txt) | 2011、2012、2013、2014 年 Quiz II 试题中文翻译、子题独立呈现及题型译编；区分官方答案与译者说明。此部分译编按 CC BY-NC-SA 4.0 共享。 |

CC BY-NC-SA 4.0 要求署名、限非商业性使用、相同方式共享；CNP3 的 CC BY-SA 3.0 要求署名、相同方式共享。再次分发第三方内容及其译编时，须保留相应许可、来源与变更记录。以上作者和机构未对备考提供背书。逐题题号、固定版本、来源链接及具体变更见 [题库来源清单](study/data/SOURCES.md)。题库原有模拟题和教材练习不冒称官方考试真题；题目参考链接不转授链接目标的版权。
