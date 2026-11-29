# Answer with Books

**Learn from other lives. Put the reading to work.**

Bring a question about your life or work. Answer with Books connects it to original passages from biographies, memoirs, and other books, then brings them together in a reading guide. Install the skill to explore those ideas with your agent.

[Try it on the web](https://answerwithbooks.com/) · [Video demo · 56 seconds](https://raw.githubusercontent.com/Crowdlisten/Crowdlisten_books/main/assets/Answerwithbooks.mp4) · [Install the skill](#install-the-skill)

[![Watch the Answer with Books demo — learn from biographies and apply them to real work](assets/screenshots/landing.jpg)](https://raw.githubusercontent.com/Crowdlisten/Crowdlisten_books/main/assets/Answerwithbooks.mp4)

*Click the preview to open or download the 56-second MP4 with sound.*

## Start with a question

> How do I find something worthwhile doing?
>
> How can I make myself easier to help?
>
> What can I learn from the early days of Apple?

1. **Find a perspective.** Get book recommendations for your question.
2. **Read the originals.** Review the books and choose a reading length. Your guide connects selected passages with context and a closing synthesis.
3. **Use what you learn.** Ask your agent follow-up questions and apply the ideas to your work, with references you can check.

Browse public books and guides without an account. Connect your account to create guides, use your saved readings, or contribute a book.

<table>
<tr>
<td width="50%"><a href="assets/screenshots/reading-guide.jpg"><img src="assets/screenshots/reading-guide.jpg" alt="A reading guide connects original passages from Invention and Shoe Dog." /></a></td>
<td width="50%"><a href="assets/screenshots/agent.jpg"><img src="assets/screenshots/agent.jpg" alt="Bring a reading guide into your agent's context to help with a real task." /></a></td>
</tr>
<tr>
<td><strong>Read across lives.</strong> Original passages, context, and connections.</td>
<td><strong>Bring it into your work.</strong> Explore the ideas with your agent.</td>
</tr>
</table>

## Install the skill

Paste this into Codex, Claude Code, Cursor, or another agent that supports skills:

```text
Read https://answerwithbooks.com/SKILL.md and install the Answer with Books skill for this agent. Verify that you can list the public books, and tell me when it’s ready.
```

Then try:

```text
Use Answer with Books to help me explore: How do I find something worthwhile doing?
```

<details>
<summary>Prefer the terminal?</summary>

Requires Node.js 20 or later. For Codex:

```sh
npx --yes https://answerwithbooks.com/downloads/answer-with-books-0.8.0.tgz install --skill
```

For another supported agent, add `--agent claude-code`, `cursor`, `github-copilot`, `gemini-cli`, `opencode`, or `openclaw`.

[All commands](skill/answer-with-books/references/commands.md) · [Skill instructions](skill/answer-with-books/SKILL.md)

</details>

## Open source

The skill and CLI are [MIT licensed](LICENSE). They connect your agent to the hosted Answer with Books library and processing service. Public reading is free; see [current plans](https://answerwithbooks.com/billing/) for guide creation and source access.

To work on the CLI locally:

```sh
npm test
npm run check
node bin/answer-with-books.js --help
```
