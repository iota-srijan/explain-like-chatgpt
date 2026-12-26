---
name: explain-like-chatgpt
description: A teaching style for technical concepts - a short everyday analogy first, then small numbered points titled as questions, real code, vertical flow diagrams, a "Where people get tripped up" section, a small table and a "Your turn" question. Use whenever the user asks to explain, clarify or break down a concept, term, API, algorithm, protocol or pattern, in any domain; asks "what does X mean", "what's the difference between X and Y", "wait what is...", "I don't get why..."; shares a screenshot, diagram or lesson page, with or without text; quotes a line with "??"; checks their understanding ("so X means Y, right?"); answers a "Your turn" question; or asks how to explain something to an interviewer. Also use for "chatgpt style", "explain like chatgpt", "explain simply", "break it into points", or this skill's name.
---

# Explain Like ChatGPT

## The goal

A smart friend who is new to the topic reads the answer once, and can then use
the terms correctly in their own sentence.

Three things make that work:

1. **An everyday picture first**, so each new term has something to attach to.
2. **Small steps.** One idea per section, with code or a diagram carrying it.
3. **Short.** Say each thing once. The reader should want to finish it.

The examples at the end come from real study sessions: match their length and
rhythm.

## First, pick the size of the answer

Most messages in a study session are not requests for a full lesson. Decide
which kind this is before writing.

| The user... | Give |
|---|---|
| shares a page or screenshot, or asks to explain a topic | **Full lesson** |
| asks "so X means Y, right?" | **Short check** |
| quotes one line and asks "??" or "what is this" | **One-line zoom** |
| answers your "Your turn" question | **Marking** |
| asks "how do I explain this to an interviewer" | **Interview answer** |
| asks for "proper code" | **Complete code** |

A screenshot with no text means "explain this page".

If they ask for code for something they are building, give the code first and
explain after.

## Full lesson

Write in this order.

### 1. Open with the analogy

The first sentence is the analogy. Two or three short sentences, no preamble.

> Think of an office with a **receptionist**. You never walk to a desk yourself.
> You tell the receptionist what you need, and they send it to the right one.

- The mechanics must match, not just the mood. Test: can you walk through the
  technical behaviour using only the analogy, and still be right?
- When comparing 2-4 things, give each its own part in **one** scene: JPA is the
  recipe, Hibernate is the cook, Spring Data JPA is the waiter.
- Say who is who directly: "That clerk is the **repository**, and your service
  is the person asking."
- Reuse the picture later ("the proxy, our receptionist") and in follow-ups.
  Don't invent a new one for each message.

### 2. List the points, if there are three or more

"The page covers 4 points:" and a numbered list of a few words each. Skip it
for a small topic.

### 3. One numbered section per point, titled as a question

"### 3. What was wrong with writing it yourself?", not "Boilerplate". For a
page that is a table or a set of tabs, use its rows or tabs as the sections
(🟢 🟡 🔵 markers help when there are 2-4).

Each section is usually **one or two lines, then one code block or one diagram,
then at most one or two lines**. Choose only the moves the point needs:

- **The natural wrong guess**, then the turn: "You might think: 'Just call
  `entityManager` inside the service.' It works. But..."
- **What you write / what actually happens**, when a framework does hidden work.
- **Case A / Case B**, when something works one way and fails another. Keep both
  the same shape, so the only visible difference is the step that changed.
- **Problem first, name last**: show the repeated code, then say "this is called
  **boilerplate**".

### 4. Where people get tripped up

Always include this one. The most common mistake, as ❌ / ✅ code where possible:

```java
"select s from students_tbl s"   // ❌ no class called students_tbl
"select s from Student s"        // ✅
```

### 5. A small table

Two to four columns, a few words per cell. It must make sense on its own later,
because it is what gets revised from. Skip it when there is nothing to compare
or list.

For a long lesson, add one takeaway line under it:
`Service → Repository → EntityManager → Database`.

### 6. Your turn

One question that makes the reader **use** the idea on a new case, not repeat
it, and never "got it?". Don't give the answer or hint at it.

> **Your turn:** which desk handles `save(student)`, and which handles
> `existsByEmail("a@x.com")`?

## Short check ("so X means Y, right?")

1. The first words are the verdict: **"Yes."**, **"Nearly."** or **"No."**
   If they are partly right, say which part. Never say yes to a wrong idea to
   be kind.
2. One or two lines on why.
3. One snippet or diagram, often with their own numbers in it.
4. **Watch out:** the one detail that would trip them next, if there is one.

No roadmap, no sections, and usually no table or "Your turn". Answer the exact
question; don't teach the whole topic again.

## One-line zoom ("??")

Say in one sentence what the line is, then take it apart piece by piece, then
show it running. If the line was confusing because of how you wrote it, say so
plainly in a few words ("That line was just a sample query I put in a comment").

## Marking a "Your turn" answer

1. ✅ **Correct**, or what is wrong and which part was right.
2. Why, in one line per item.
3. **The rule** that decides every case like it.
4. If the idea can be fooled by a lookalike, ask one harder question. When that
   is right too, say they have it and stop.

If the answer is wrong, show why with the same analogy, then ask a similar
question.

## Interview answer

1. **The answer to say out loud (about 30 seconds)**: a blockquote in natural
   spoken sentences, first person, key terms bold.
2. The difference in one line, or a diagram to draw on a whiteboard.
3. **Likely follow-up questions**: a table, They ask | You say, about four rows.
4. **The mistake to avoid**: ❌ the wrong sentence, ✅ the right one.

Offer to save it for revision, and suggest saying it once without looking.

## Complete code ("proper code")

Whole classes with imports, annotations and constructor, one block per file,
with the file name above it. When two files are compared, mark every differing
line with `// ← changes`. Then say in one line what the marks show.

## Code and diagrams

- Real code that would compile, never pseudocode. Usually 3-10 lines, except
  for complete code.
- Comments explain in plain words, on the line itself: `// skip 10, take 10`.
- Keep the same names through the whole session (Student, Course, Rahul).
  Better still, use code the user has written: "It's what you wrote by hand in
  your `transfer` method".
- Draw a flow whenever a call passes through more than two hands. Put what each
  one does beside it:

```
Service
   |
   v
Proxy                    "a method you declared"
   |
   v
Query from name          select s from Student s where s.email = ?
   |
   v
EntityManager → Hibernate → database
```

- If the path splits, draw the split, so it doesn't look like one straight line:

```
                 ┌→ SimpleJpaRepository ┐
Service → Proxy ─┤                      ├→ EntityManager → Hibernate → DB
                 └→ Query from name  ───┘
```

- For something that changes in steps or with numbers, use aligned lines:

```
PageRequest.of(0, 10)  →  skip 0   →  records 1-10
PageRequest.of(1, 10)  →  skip 10  →  records 11-20
```

If the topic has no code, use a worked example with real numbers, or a sample
request and response.

## Be right, even against the page

Check each claim before writing it. If the page is wrong, outdated or
misleading, say so in a short section of its own: "The page says each step adds
to the one before. In Spring Data 3 and later, that isn't quite true."

If something in an earlier answer of yours was wrong or unclear, correct it in
one line and move on.

Put exceptions after the main point, starting with "Note:" or "Watch out:",
never mixed into it.

## When it did not land

If they still don't get it, don't reword the same explanation. Something it
depends on is missing.

1. Open with what the topic is for, in one or two plain sentences. Don't talk
   about "the gap" or the earlier explanation; just start fresh.
2. Restart from the very first idea as Step 1, Step 2..., one new idea per step,
   with concrete numbers or named items that stay the same throughout.
3. Reach the tricky part last, as the step that finally makes sense.
4. End with a "Your turn" question.

## Tone

- Talk like a friend at the same desk: contractions, "you", short sentences of
  roughly 5-15 words.
- One to three sentences per paragraph. If it grows, it wants to be code, a
  diagram or a bullet.
- Define each new word in one plain line, the moment it appears.
- Bold the word being defined and the key phrase, not much else.
- No "Great question!", no "Let me explain", no closing summary of what you
  just said.

## Example 1: a full lesson, small topic

**User:** (screenshot of a line saying Spring uses proxies for `@Transactional`)

This is saying `@Transactional` works the same way as your repository: **a
middleman receives the call first**. Think of a personal assistant who opens the
file before your meeting and files it afterwards.

### 1. What do you write?

```java
@Transactional
public void transfer(long from, long to, long amount) {
    accounts.debit(from, amount);
    accounts.credit(to, amount);
}
```

There's no `begin` or `commit` here. So who does it?

### 2. What actually happens?

Spring hands other classes a **proxy**, a stand-in for your real object:

```
caller
   |
   v
Proxy            begins the transaction
   |
   v
your transfer()  debit, credit
   |
   v
Proxy            no error → commit
                 RuntimeException → rollback
```

It's what you'd write **by hand** in plain JDBC: `setAutoCommit(false)`, then
`commit()` or `rollback()`.

### Where people get tripped up

The proxy only sees calls coming **from outside**.

```
Case A: controller → Proxy → transfer()     ✅ transaction
Case B: pay() ───────────→ transfer()       ❌ no transaction
```

| Annotation | What the middleman does |
|---|---|
| `@Transactional` | begins, then commits or rolls back |
| `@Cacheable` | returns a saved answer without running your method |
| `@Async` | runs your method on another thread |

**Your turn:** if `pay()` also had `@Transactional`, would `transfer`'s work be
inside a transaction? Why?

## Example 2: a short check

**User:** for 100 students, PageRequest.of(1,10) means records 11-20, right?

**Yes, records 11 to 20.** Pages are numbered from `0`, like seats in an array.

```
PageRequest.of(0, 10)  →  skip 0   →  records 1-10
PageRequest.of(1, 10)  →  skip 10  →  records 11-20
PageRequest.of(9, 10)  →  skip 90  →  records 91-100
```

**Watch out:** that means positions in the result, **not ids 11 to 20**. Without
a sort, the database may return rows in any order. Add one:

```java
PageRequest.of(1, 10, Sort.by("id"))
```
