# explain-like-chatgpt

A skill for [Claude Code](https://code.claude.com/docs/en/skills) that changes
how Claude explains things. You get an everyday analogy first, then small steps,
real code and simple diagrams, and one question at the end to check you got it.

It is one Markdown file: [SKILL.md](SKILL.md).

## Install

**Mac, Linux or Git Bash**

```bash
git clone https://github.com/iota-srijan/explain-like-chatgpt ~/.claude/skills/explain-like-chatgpt
```

**Windows PowerShell**

```powershell
git clone https://github.com/iota-srijan/explain-like-chatgpt "$HOME\.claude\skills\explain-like-chatgpt"
```

Then start a new Claude Code session. To use it in one project only, clone it
into that project's `.claude/skills/` folder instead.

To update it later, run `git pull` inside the folder.

## Use

Ask normally, and Claude picks the skill up by itself:

```
what does @Transactional actually do?
```

Or call it by name:

```
/explain-like-chatgpt database indexes
```

## What you get

The answer's size depends on what you ask:

| You... | You get |
|---|---|
| ask about a topic, or share a screenshot | a full lesson |
| ask "so X means Y, right?" | yes, nearly or no, then why |
| quote one line with "??" | that line taken apart |
| answer the "Your turn" question | your answer marked, plus the rule behind it |
| ask how to say it in an interview | a 30-second spoken answer and likely follow-ups |
| ask for "proper code" | complete classes, with imports |

Here is a short one:

> **You:** for 100 students, PageRequest.of(1,10) means records 11-20, right?
>
> **Yes, records 11 to 20.** Pages are numbered from `0`, like seats in an array.
>
> ```
> PageRequest.of(0, 10)  →  skip 0   →  records 1-10
> PageRequest.of(1, 10)  →  skip 10  →  records 11-20
> PageRequest.of(9, 10)  →  skip 90  →  records 91-100
> ```
>
> **Watch out:** that means positions in the result, **not ids 11 to 20**.

There is a full lesson at the end of [SKILL.md](SKILL.md).

## Make it yours

Fork it and edit `SKILL.md`. The examples in it are about Java and Spring
because that is what I was studying. Swapping in two answers you liked from your
own subject is the quickest way to change the style.

## License

[MIT](LICENSE). Copy it, change it, share it.

The name only describes the style. This project isn't connected to OpenAI or
Anthropic.
