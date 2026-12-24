# Calm

An output style for Claude Code. Claude works quietly, then gives you one short answer you can take in at a glance.

I made it because I was only reading the last two lines of Claude's answers.

## What an answer looks like

> 🟢 **Login button fixed**
>
> 🟩🟩🟩 3 of 3  
> ✅ Bug found  
> ✅ Fixed  
> ✅ Tested
>
> 👉 **You:** click it once

- 🟢 done, 🟡 needs you, 🔴 failed or at risk
- The progress bar appears only for work with three or more steps.
- The last line is always one action or one question, or "Nothing needed from you".
- Failures, risks, costs and skipped checks are never left out to keep it short.

Say "explain" or "more" for the full answer.

## Install

```bash
claude plugin marketplace add abhilashkusuma52/calm-output-style
```

```bash
claude plugin install calm@calm-output-style
```

Then start a new session.

**Calm turns on as soon as it is installed.** While the plugin is enabled, it replaces the output style you had chosen, including one set by a project.

## Turn it off

- For one session, say "normal mode".
- To remove it, run `claude plugin uninstall calm@calm-output-style`. Your own output style comes back.

## Install by hand

If you'd rather choose it yourself, copy `output-styles/calm.md` to `~/.claude/output-styles/`, delete the `force-for-plugin` line, and pick Calm with `/output-style`.

## Limits

- Claude follows it most of the time, not every time.
- It shapes the main chat. Subagents answer in their own way.
- It keeps Claude Code's own coding instructions, except where Claude Code runs on its shorter system prompt.
- Code, docs, commits and pull requests are written as usual.

The plugin is one text file of instructions. It has no code or hooks, and it collects nothing.

## Similar projects

[i-have-adhd](https://github.com/ayghri/i-have-adhd), [attention-control](https://github.com/aaddrick/attention-control) and [plainly](https://github.com/t10ko/plainly) work on the same problem in other ways.

This is a personal project, not made or endorsed by Anthropic.

MIT license.
