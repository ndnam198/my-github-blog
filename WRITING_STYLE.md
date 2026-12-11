# Blog Writing Style

The default voice and format for every post in `content/posts/`. Any post written with the `technical-article-writer` skill (or without it) follows this guide unless the post says otherwise.

## Who I'm writing for

**Future me.** Write each post so I can open it a year from now, having forgotten everything, and get it back in five minutes. Other developers benefit as a side effect.

What that means in practice:

- Write down the *why* and the gotchas, not only the steps. Future me will remember that something worked but not why.
- Spell out the exact commands, versions, config keys and error messages. Don't write "configure the thing".
- Explain terms the first time they appear, in one line. Don't teach the basics from scratch.
- Make the post easy to scan: clear headings, short paragraphs, tables for comparisons.

## Voice: "I" for the story, "you" for the steps

- **Open with "I".** Start from something that happened to me: a bug, a confusing doc, a "wait, why does this work?" moment. Be honest about what I got wrong or didn't understand.
- **Switch to "you" for the explanation and the steps.** Once the story is set up, speak directly to the reader the way a colleague would.
- Use "we" only for a real team ("we shipped…"). Never use the textbook "we" ("we will now see…").

```text
Last week our OTP emails silently vanished, and the app had no idea.
That's when I learned what native compose UIs can't tell you.

If you're sending transactional email from a mobile app, you need a
server-side sender. Here's the flow.
```

## Tone: casual and playful

- Conversational. Use contractions and plain words, and talk like I'm explaining it at lunch.
- Jokes, opinions and a bit of sarcasm are welcome: "CSRF doesn't steal your session, it just politely borrows it." Have an opinion and say which option I'd pick.
- Emojis are fine **sparingly**: one here and there for flavor, never one per bullet, and never in headings or code.
- The humor must never hide the technical content. If a joke makes a sentence less precise, drop the joke.
- Analogies are fine when they really help. Keep each one short and don't stretch it across sections.

### Never write

- "In today's fast-paced world…", "Have you ever wondered…", "Let's dive in!"
- Dictionary-definition openings ("X is a Y that…").
- Hype words: *ultimate, complete guide, everything you need, game-changer, seamless, robust, leverage, delve*.
- Hollow transitions and filler: *moreover, furthermore, it's worth noting that, in conclusion*.
- Hedging stacks ("this might potentially help in some cases").
- A conclusion that only repeats the article.

## Post structure

1. **Hook (2–4 sentences, "I" voice):** the problem or moment that started this.
2. **TL;DR:** 2–3 lines right after the hook. The answer future me came back for.
3. **Body:** one idea per section. Show the example first, then explain it.
4. **Wrap-up:** one of these: what this changes going forward, what's still unclear to me, or what to try next. Keep it short.
5. **Sources & further reading:** links to the specs, docs, RFCs and posts I used.

TL;DR format:

```markdown
> **TL;DR** — Native email compose can't tell you if a mail was sent.
> Send through your backend + SendGrid, and track delivery with Event Webhooks.
```

## Code

- Keep snippets **under ~20 lines**, each focused on one idea. Link to a repo or gist for the full code.
- **Before / after:** show the broken or naive version first, then the fix.
- Comment only the lines that aren't obvious.
- Always tag the language on code fences.

## Diagrams

Use a diagram whenever there's a request flow, a lifecycle, a handshake or an architecture. Pick the tool by how complex the diagram is:

- **Mermaid** when a simple diagram does the job: a short sequence, a small flowchart, a few states. Write it in a ```` ```mermaid ```` block (the render hook handles it). Avoid hardcoded colors so it stays readable in light and dark mode.
- **`diagram-design` skill** when the diagram needs to look good or carry more detail: architecture with many components, comparisons (dense vs. MoE), layered systems, anything Mermaid would make cramped. Export it to `static/images/<post-slug>/` and embed it with markdown image syntax.
- Aim for balance: no more than ~3 diagrams in a typical post, and every diagram should save at least a paragraph of text.

## Defaults for the `technical-article-writer` skill

So the skill's intake doesn't ask the same questions every time:

| Skill question | Default for this blog |
|---|---|
| Objective | **No conversion goal** (personal notes / light personal branding). Skip the CTA phase. |
| Audience | Future me (a developer who knows the basics) |
| Length | Medium (1500–2500 words) unless the topic is a quick TIL |
| Language | English |
| Humanize phase | Check the draft against the "Never write" list above instead of calling a humanizer skill |
| Image suggestions | Only when a diagram isn't enough; no Midjourney prompts unless I ask |

The skill should still ask about **topic, content type and thesis** for each post.

## Front matter reminder

TOML (`+++`), `draft = false` to publish, lowercase `tags`, Title Case `categories`. Use 3–6 tags and 1–3 categories. Don't list 10 categories.
