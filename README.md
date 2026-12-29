# like-a-idiot · UI/UX audit skill for AI agents

![A confused floppy disk asks why a busy user got a side quest. 60 checks, 8 demo gates.](docs/cover.png)

**like-a-idiot** is an open-source usability review skill for Claude Code, Codex, Cursor and other [Agent Skills](https://agentskills.io/specification) tools. Give it a screenshot, code or a working app and a task. It finds where a first-time user might get stuck, suggests the smallest fix and tells you how to test it.

“It’s obvious once I explain it” has a small problem in the second half.

[**Try the interactive checklist**](https://hemreduru.github.io/like-a-idiot/) · [Read all 60 checks](skills/like-a-idiot/references/checklist.md) · [Read a booking audit](skills/like-a-idiot/references/example.md) · [Download the skill](https://github.com/hemreduru/like-a-idiot/releases/latest/download/like-a-idiot.zip)

## Install

Run the [Skills CLI](https://skills.sh/docs) from your project.

```sh
npx skills add hemreduru/like-a-idiot --skill like-a-idiot
```

Or copy [the entire skill folder](skills/like-a-idiot) into your agent's skills directory. Keep `references/` with `SKILL.md`. The skill runs without scripts, API keys or extra services.

<details>
<summary>Install as a Claude Code or Codex plugin instead</summary>

Choose one installation method to avoid duplicate entries. Both catalogs below come from this repository.

**Claude Code** · Run inside Claude Code.

```text
/plugin marketplace add hemreduru/like-a-idiot
/plugin install like-a-idiot@like-a-idiot
```

**Codex** · Run in your terminal.

```sh
codex plugin marketplace add hemreduru/like-a-idiot
codex plugin add like-a-idiot@like-a-idiot
```

See the [Claude Code marketplace guide](https://code.claude.com/docs/en/plugins/create-marketplace) and [Codex plugin guide](https://developers.openai.com/plugins/build/plugins) for catalog management.

</details>

## The phone call test

The confirmation lasted two seconds. The phone call lasted three. Congratulations, Maya has two copies of the invoice.

<a href="https://hemreduru.github.io/like-a-idiot/phone-call.html">
  <picture>
    <source media="(max-width: 700px)" srcset="docs/before-after-mobile.png">
    <img src="docs/before-after.png" alt="Before, invoice 1042 still says Saved and offers Send invoice. After, a receipt shows the recipient and time. View sent email opens a copy without resending it.">
  </picture>
</a>

**[Try both versions →](https://hemreduru.github.io/like-a-idiot/phone-call.html)** Can you check whether Maya was emailed without sending her another copy? The demo keeps count. No real emails go out.

### Try the same audit on your app

```text
Use like-a-idiot to review our invoice flow. I clicked Send, took a call
and missed the notification. How can I tell who was emailed and when?
Flag any step that could send a duplicate. Review only.
```

**Check 06 · Verify completion.** “Saved” tells you the invoice exists. It says nothing about the email. Keep the confirmed send time and recipient on the invoice. Make viewing a copy the easiest next step.

**Retest** · Send once to a test inbox, miss the notification, then reopen the invoice. Ask a first-time user to check the recipient and time. The inbox should still contain exactly one message.

## How does it decide whether the UI is ready?

Give someone a goal. Let them do the talking. The moment you say “just click,” write down what you had to explain.

| Eight demo gates | What to watch for |
| --- | --- |
| 01–02 · Understand and start | Can they describe the screen and find the first step? |
| 03–04 · Finish on the right record | Can they finish unaided and identify the target? |
| 05–06 · Predict and verify | Do they know what will change and what actually happened? |
| 07–08 · Recover and resume | Can they fix an error or return after an interruption? |

The other 52 checks cover navigation, language, repeated work, forms, search, filters, dashboards, errors, mobile layouts, keyboard use and realistic data.

- **Hold** when any gate fails or the task risks lost work, a wrong action, a blocked user or an unexpected charge.
- **Needs verification** when a gate still lacks evidence.
- **Ready for demo** when every applicable gate passes and no blocker remains.

A 98% score would look lovely next to the button that charged someone twice.

## More prompts

| If you have… | Ask your agent… |
| --- | --- |
| A dashboard | “Use like-a-idiot to see if a new manager can tell today's figures from this month's totals.” |
| A mobile form | “Use like-a-idiot to review the address form with the keyboard open. Can I recover from a failed save?” |
| A pull request | “Use like-a-idiot to trace what Publish actually changes. Flag effects that the user can't predict.” |
| A staging build | “Use like-a-idiot for a full 60-check audit of one signup. Use test data and list unverified steps.” |

## FAQ

**Will it change my code?** An audit returns evidence, consequences, fixes and retests. Ask for implementation when you want edits.

**Can this replace usability testing?** Real people are still required to establish whether real people understand the interface. The skill helps you design that trial and report what happened.

**Is it an accessibility audit?** It includes practical keyboard, contrast, zoom and touch checks. A full accessibility conformance evaluation has a wider scope.

**Who's the idiot?** Whoever hid the most important action behind three dots and then scheduled onboarding to explain the dots. Sometimes that's me.

## Find the skill

[skills.sh](https://www.skills.sh/hemreduru/like-a-idiot/like-a-idiot) · [Agent-Skills.md](https://agent-skills.md/skills/hemreduru/like-a-idiot/like-a-idiot) · [Awesome Skills](https://www.awesomeskills.dev/en/skill/like-a-idiot-like-a-idiot) · [askill](https://askill.sh/skills/gh/hemreduru/like-a-idiot/@like-a-idiot)

[Skill instructions](skills/like-a-idiot/SKILL.md) · [MIT license](LICENSE) · Built by [@hemreduru](https://github.com/hemreduru)
