---
public: true
title: 'Using kigou to make AI responses easier to scan'
created: 2026-12-16
---

# Using kigou to make AI responses easier to scan

[AI agents](AgenticCoding) tend to produce big walls of text. Recently I started using this prompt to make AI responses more ‘scannable’:

:::me
Format your writing for easy scanning. Use kigou (e.g. hishigata, shikaku, yajirushi, komejirushi, marusuuji), jisage and futoji. Don't pack multiple things in one line just to save vertical space.
:::

This instantly improved the writing:

:::figure[Before and after in normal text chat]{.framed}
![](https://im.dt.in.th/ipfs/bafybeicwo4jwwneinygvnxevovp36y3iodrrl6gtboumg44yfqbkzchewm/pasted-1797413732437.png)
:::

:::figure[Before and after in a PR body]{.framed}
![](https://im.dt.in.th/ipfs/bafybeigvdz7pgyckjfj535vpdsiojhdm5myfkss6i27qvpnlicasybginy/pasted-1797413776470.png)
:::

I also published it as an [agent skill](https://github.com/dtinth/kigou), but even so, [the skill itself is just 3 sentences above](https://github.com/dtinth/kigou/blob/main/skills/kigou/SKILL.md).

## Background

Although I cannot read Japanese, when I travel to Japan, I couldn't help but notice that writings in Japanese have many symbols of various shapes ([・○●◎◇◆□■](https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93731901_01.pdf#page=18)), numbers enclosed in circles (①②③), arrows (→⇒⇔), indentation, etc. It made the visual hierarchy very clear.

I also learned about [the concept of leitwörter (leading words) from Matt Pocock's X post](https://x.com/mattpocockuk/status/2066922013000671731). So I thought, if Japanese has a name for these kind of stuff, then I can drop it in a prompt which should hopefully steer AI models to establish visual hierarchy with these symbols Japanese-style.

I discussed about it with my agent and came up with the prompt. Unfortunately I couldn't find a single word for it that precisely meant what I want, so I had to use a few more words:

- **kigou (記号)** means symbols, but it also include punctuation marks like “、” and “。”. So I enumerate further with examples to be more precise:
    - hishigata (菱形) for diamond ◆◇
    - shikaku (四角) for square ■□
    - yajirushi (矢印) for arrows
    - komejirushi (米印) for reference mark ※, commonly used for marking sidenotes
    - marusuuji (丸数字) for circled numbers like ①②③
- **jisage (字下げ)** for indentation
    - In Japanese writing, this is usually done with the full-width space character (U+3000) rather than normal tabs or spaces.
    - Problems with tabs and spaces: On web pages, they collapse into a single space.
    - Using the Japanese word instead of the English word “indentation” brings this connotation, so indentation works more reliably.
- **futoji (太字)** for bold text, usually used with headings.
