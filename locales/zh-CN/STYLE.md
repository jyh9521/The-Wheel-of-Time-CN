# Personal Chinese Translation Style

This document records the project owner's Chinese-language punctuation preference. Apply it to Simplified or Traditional Chinese catalogs selected by the project, and keep it out of locale-neutral engine logic. Other locales define their own punctuation policies.

## Required Sentence-Ending Rule

> 故事文本、人物对话以外的文本里，只要一句话中间没有逗号和顿号，这个句子的最后就不要加句号。

Operational interpretation:

1. Classify by content, not resource name. `story` and `dialogue` are exempt; `other` follows this rule. Resolve `unknown` before approval.
2. Judge each sentence separately, not an entire record, paragraph, or file.
3. A comma means `，` or `,`; an enumeration comma means `、`.
4. If a sentence contains none of these marks, omit its final full stop `。` (and an ASCII `.` when it genuinely functions as a sentence-ending full stop).
5. Having a comma or enumeration comma permits a normal style decision; it does not force adding a final full stop.
6. Preserve question marks, exclamation marks, and ellipses. Keep decimal points, version numbers, paths, file extensions, and other non-sentence dots intact.
7. Ignore verified invisible control/formatting tokens when finding the visible sentence ending, while preserving the tokens themselves.
8. A closing quote or bracket after a full stop does not hide the full stop from this rule. A colon or semicolon does not count as a comma.

This rule follows logical sentences, not layout lines. A newline or ellipsis alone does not prove that a new sentence begins; preserve both without discarding a comma earlier in the same sentence. Independent messages or ellipsis-ended sentences must be separated into verified spans when context establishes that boundary.

The plain-text checker treats `。！？!?` and clear ASCII sentence-ending periods at the current quote/bracket depth as boundaries. Punctuation inside a nested quote does not reset its enclosing sentence, and commas in a completed preceding sentence do not exempt the next one. Mixed narrative/UI content requires role-specific spans; ambiguous quotation or dot semantics require contextual review rather than global deletion.

## Examples

| Role | Before | Result |
|---|---|---|
| `other` | 保存成功。 | 保存成功 |
| `other` | 请选择一个存档。 | 请选择一个存档 |
| `other` | 提高攻击力；持续十秒。 | 提高攻击力；持续十秒 |
| `other` | 保存完成，请继续。 | 保存完成，请继续。 |
| `other` | 获得药草、铁矿石。 | 获得药草、铁矿石。 |
| `other` | 保存完成，请继续。按键返回。 | 保存完成，请继续。按键返回 |
| `other` | 「保存成功。」 | 「保存成功」 |
| `other` | 是否覆盖？ | 是否覆盖？ |
| `other` | 正在加载…… | 正在加载…… |
| `other` | 版本 1.2.3 | 版本 1.2.3 |
| `other` | 保存完成，〈换行〉请继续。 | 保留句号；换行属于同一句的排版 |
| `other` | 保存完成，请稍候……然后继续。 | 保留句号；省略号属于同一句 |
| `other` | 请确认，选择“成功！”按钮。 | 保留末尾句号；内层感叹号不切断外层句子 |
| `story` | 夜色渐深。 | 夜色渐深。 |
| `dialogue` | 我马上回来。 | 我马上回来。 |

System, tutorial, and item-description text normally uses `other`; a lore passage or spoken tutorial line may instead be `story` or `dialogue` according to actual content. Do not insert unnecessary commas merely to retain a final full stop.

## 本项目适配与验证

> [!NOTE]
> 2026-11-17 仅完成规范文档迁移，未修改现有译文、locale JSON、校验脚本或已发布产物。旧校验通过记录不代表已按新版逐逻辑句规则复核，差异说明见 [MIGRATION.md](../../docs/MIGRATION.md)。

后续修改相关文本时，先按内容角色分类，再补充游戏控制码与可见文本 span 的适配及正反例测试；在自动检查适配完成前采用人工逐条复核，不使用旧自动脚本批量回写。

测试用例至少应覆盖：中文/半角逗号、顿号、冒号/分号不豁免、同记录多句、换行/省略号不自动断句、嵌套引号、混合故事/系统片段、受保护 token、小数/版本号/文件名及歧义 ASCII 末尾点。遇到歧义标记为待复核，保留问号、感叹号、省略号与机器语法；每个有意例外需记录字符串 ID、理由与维护者确认。

`README.md` 与其他项目说明的解释性正文不受游戏文本句号规则约束；其中引用的游戏译文和翻译示例仍需遵循本规则，且错误/修改前示例须明确标注。

## 项目用语与排版

沿用 [TRANSLATING.md](../../TRANSLATING.md) 中规定的术语源、人物口吻、字体、换行、数值与单位约定。新增语言在各自的 `locales/<locale>/` 目录中维护风格规则，不把中文规则写入通用引擎代码。
