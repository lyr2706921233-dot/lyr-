# 个人论文资料库

把每篇论文的资料、操作记录和成果放在同一个项目目录。回看一张图或一张表时，从成果索引找到生成它的脚本或操作，再查当时用的数据来源和版本。

## 开始一篇论文

打开 [论文项目](projects/README.md)，用 [单篇论文模板](projects/_template/README.md) 建立项目。在 GitHub 网页上就可以创建和编辑文件。先记下研究问题，找到第一份数据时再填写来源表。

| 写作过程 | 更新的文件 |
| --- | --- |
| 找到数据、网页、文献或其他资料 | 在项目的 `sources.csv` 登记来源链接、获取日期和文件位置。 |
| 清洗数据、改变样本或调整分析方法 | 在 `worklog.md` 记下做了什么、为什么、用到的输入和产出的文件。 |
| 生成用于写作的图、表或结果 | 保存导出文件，在 `outputs.csv` 记下它的工作簿或脚本、输入版本和对应的日志。 |
| 定稿或投稿 | 在 `manuscript/` 保存重要稿件版本，在 `submission/` 记录投稿和返修。 |

## 跨论文资料索引

[资料索引](catalog.csv) 可登记多篇论文都可能用到的数据库、文献或方法。存放在 Zotero 或其他地方的资料，也可以只登记链接或位置。

1. 可以存入仓库的文件，放进对应目录。外部资料可以保留在原处。
2. 打开 [资料索引](catalog.csv)，填写标题和链接或路径。仓库内的文件使用相对路径，例如 `notes/访谈方法.md`。文献可以填写 DOI 链接。
3. 需要时填写类型、关联论文、标签和备注。标签可以用空格分隔，数据版本或获取日期可以记在备注里。

在 GitHub 网页上，可以用 **Add file → Upload files** 上传文件，再打开索引并点铅笔图标编辑。包含逗号的 CSV 字段需要用英文双引号包围。

## 共用资料目录

| 目录 | 可存放的内容 |
| --- | --- |
| [papers/](papers/) | 已有草稿或尚待归入项目的稿件 |
| [notes/](notes/) | 跨论文的阅读笔记、研究想法和方法记录 |
| [data/](data/) | 可在多个项目中使用的数据和数据说明 |

含个人信息或受访问限制的数据应保存在获准使用的位置。索引只填写允许记录的信息。

## 参考的归档实践

- TIER Protocol 4.0 将获取的数据、处理脚本、分析输入和结果分别归档，便于沿处理顺序追溯。[TIER Protocol 4.0](https://www.projecttier.org/tier-protocol/protocol-4-0/)
- 社会科学数据编辑的复现包模板记录数据获取条件、计算环境以及准备和分析步骤。[复现包 README 模板](https://social-science-data-editors.github.io/template_README/)
- Opportunity Insights 在 Economic Tracker 的数据仓库中单列数据字典、来源和处理文档，以及数据修订。[Economic Tracker](https://github.com/OpportunityInsights/EconomicTracker#reference-documents)
