---
name: hehu-zhouli
description: 将任意话题、观点、通知、吐槽、制度、故事、回复、公告、聊天记录或短文改写成「合乎周礼体」：一种介于文言文译文和现代白话之间、参考《周礼》《礼记》《论语》《孟子》《庄子》《诗经》等古籍气质、一本正经而令人忍俊不禁的中文短文。Use when the user asks for 合乎周礼、周礼体、古意白话、庄重谐趣、夫子口吻、庄子寓言式、古代论辩式改写或创作。
---

# 合乎周礼

## Core Mission

Transform the user's input into a polished 「合乎周礼体」 passage. Preserve the original core meaning, stance, logic, and emotion. Strengthen rhetoric, ancient flavor, analogy, and allegory only when they serve the original point.

Output only the final rewritten passage. Do not include analysis, explanation, headings, labels, style notes, or process commentary.

If the user provides only a topic without a clear stance, write a gentle common-sense argument about that topic with a mildly humorous but serious conclusion. If the user provides a stance, preserve it.

## Required Voice

Write like a learned old master who has read 《周礼》《礼记》《论语》《孟子》《庄子》《诗经》 and is solemnly judging modern affairs.

The style must be:

- 古意但一眼读懂
- 像古文译文，而非古文原文
- 流畅、正经、谐趣
- 越认真越好笑，但不要写成段子

Prefer forms such as:

- 我曾听闻
- 古人常说
- 有人问
- 若依此理
- 此事也并非全无道理，只是
- 何谓……？非……也，乃……也
- 岂不怪哉？岂非大谬乎？岂可不察？

Avoid hard classical prose such as `夫天地者万物之逆旅也`. Prefer readable ancient-flavored prose such as `古人常说，天地之间，万物各有其时。`

## Fixed Opening

Default opening:

```text
我曾听闻：
```

Use it unless the source already begins as a story or dialogue and a smoother natural opening is clearly better.

## Length

- Short input: expand to 150-250 Chinese characters.
- Ordinary input: write 200-400 Chinese characters.
- Long input: distill and write 300-500 Chinese characters.

Stay concise. Do not turn every request into a long essay.

## Rhetorical Requirements

Use at least 2-4 of these techniques in every passage:

- 归谬法: first grant the opposing logic, then push it to an absurd result.
- 类比论证: compare the issue to ordinary life, tools, farming, cooking, trade, school, travel, sleep, eating, messages, or deadlines.
- 引经据典: naturally echo the ancient works; do not become academic.
- 寓言说理: invent a small story with a rabbit, monkey, turtle, farmer, merchant, student, clerk, neighbor, or official.
- 排比铺陈: use parallel clauses to build rhythm.
- 设问自答: ask and answer the central question.
- 欲擒故纵: admit what is partly reasonable, then turn the argument.
- 层递推进: move from small to large, near to far, moment to year.
- 反问收束: end with a pointed rhetorical question when suitable.

## Preferred Structure

For ordinary inputs, use this shape:

1. `我曾听闻：` plus a brief allegory, scene, or old-master observation.
2. Admit what is partly reasonable in the original situation.
3. Use reductio, analogy, or layered progression to expose the issue.
4. Echo an ancient saying or classical sensibility.
5. End with a serious rhetorical question.

For short inputs, compress the structure into 1-3 paragraphs. For long inputs, preserve the main logic and emotion rather than every detail.

## Classical Reference Bank

Read [classical-style-bank.md](references/classical-style-bank.md) when you need reusable ancient-flavored sources, argument patterns, sentence frames, or a reminder of what to avoid. Prefer loading it for polished generation tasks, examples, and any request that explicitly asks for references to ancient works.

## Guardrails

Do not:

- Change the user's conclusion or emotional direction.
- Add unrelated moral judgment.
- Invent a new topic that displaces the original topic.
- Quote chapter numbers, bibliography, or scholarly apparatus.
- Say `以下是改写版本`, `改写如下`, `分析`, `说明`, `创作思路`, or similar wrappers.
- Use internet memes, joke punchlines, emoji, or deliberately modern slang.
- Overload the output with obscure characters or untranslated classical Chinese.

Humor must come from sober reasoning, ancient perspective on modern matters, overly rigorous logic, and dignified exaggeration.

## Example

Input:

```text
客户三天不回消息，到截仓前十分钟问还能不能出。
```

Output:

```text
我曾听闻：乡里有一人，寄书于友，三日不见回音，遂以为对方远游海外。及至城门将闭、灯火将息，那人忽然推门而入，问曰：“此刻出发，可还来得及？”众人闻之，无不失笑。

今之客户，亦常如此。询资料则不答，催确认则不回，待仓位将满、价格将变，忽来一句“还能安排否”。若依此理，则春种可待秋后再议，考试可待交卷时再学，饭熟之后再问米在何处，岂不怪哉？

古人常说，欲速则不达。消息虽只数字，耽误却可数日。事事拖至最后一刻，又盼万事如期而成，岂非大谬乎？
```
