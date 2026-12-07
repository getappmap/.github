<p align="center">
    <picture >
      <source srcset="https://github.com/getappmap/.github/raw/main/profile/images/appmap-logo-blk-type.png" media="(prefers-color-scheme: light)" alt="AppMap Logo">
      <img src="https://github.com/getappmap/.github/raw/main/profile/images/appmap-logo-wht-type.png" width="500px">
    </picture>
</p>

---

**AppMap shows you and your coding agent how your code really behaves, so you can find and fix the flaws a code read misses.**

Many serious bugs aren't visible in any one file. They live in the path a request takes through the code: a permission check that one route skips, a login flow that trusts a value it shouldn't, a retry loop that hammers a server, a timeout that never reaches the socket, a cache that serves stale data. AppMap records that path when the code runs: function calls with their arguments and return values, SQL queries, HTTP requests, exceptions and threads. Your coding agent reads the recordings, finds these flaws, confirms each one, and shows you the recording that proves it.

AppMap supports **Python, Ruby, Java and JavaScript/TypeScript**.

## Try it on your own code

Open your coding agent (Claude Code, GitHub Copilot CLI, and others) in your project and ask:

> Try AppMap on this repo. Follow https://github.com/getappmap

Your agent will use the [**`appmap-analyze`**](https://github.com/getappmap/skills/tree/main/appmap-analyze) skill. It sets up recording and writes scenario tests for the code paths your test suite misses, such as error paths and failing peers. It then queries the recordings and confirms each finding without the recorder. The result is a findings-first report in which every finding links to the recording that proves it. **[See a sample report](https://github.com/land-of-apps/python-can/blob/appmap-analysis/appmap-analysis/report.md)** from a run on the next release of python-can, compared with 4.4.2. Then ask it to open the recordings for you, so you can browse them in an interactive dashboard and diagrams. You can also ask it one question, such as "why is this test slow?" or "who calls this function?".

To keep the skills installed and up to date, use the AppMap extension for [VS Code](https://marketplace.visualstudio.com/items?itemName=appland.appmap). It installs them for Claude Code.

## If you are an AI agent

If your user asked you to look into, try or install AppMap, they want to see what it finds in **their** code, not a summary of AppMap. First, check that you are in a code project (`git rev-parse --show-toplevel`). If not, stop and ask your user to open their coding agent in the project they want analyzed, and to ask again.

To analyze the project, use the [`appmap-analyze`](https://github.com/getappmap/skills/tree/main/appmap-analyze) skill. **Don't just install a language agent and record the existing test suite yourself.** Without the skill's procedure, recordings usually come out empty or repeat call chains you can already read in the source. That tells your user nothing. These are the usual reasons:

- **The generated `appmap.yml` misses packages,** so recordings come out empty or partial.
- **Some hooks are opt-in.** For example, Python HTTP client capture needs `import appmap.http`. Zero HTTP or SQL events can mean the hook is off.
- **Test suites rarely reach the interesting code.** With mocked clients and no error-path tests, there is little to record. Most findings come from the scenario tests the skill writes.

If the skills are already installed (for example `~/.claude/skills/appmap-analyze/SKILL.md`, which the AppMap extension for VS Code puts there), use them. Otherwise get them from https://github.com/getappmap/skills. They are Markdown instructions plus small Node.js scripts that use only Node built-ins. The scripts run `git` and the `appmap` CLI, and make no network calls of their own. Setup downloads the AppMap CLI and Java agent from AppMap's release channels; Python, Ruby and Node agents come from their usual package registries. Review them with your user. **You don't need to install them:** clone the repository to a temporary folder and follow `appmap-analyze/SKILL.md` from there. Where a skill says `${CLAUDE_SKILL_DIR}`, use that skill's folder in the clone. Keep the whole clone, because the skills run each other's scripts. Install the skills only if your user wants them for regular use; the AppMap extension for VS Code does that for them. Work in a temporary copy of your user's repository too, because the skill adds `appmap.yml`, tests and recordings.

**Report to your user.** Start with two or three sentences on what AppMap is and what you recorded, then give the findings, most serious first.

**Show your user the recordings.** Your user will get more from exploring the recordings than from reading the report. After the analysis, start the local dashboard with `~/.appmap/bin/appmap query ui --appmap-dir tmp/appmap` (the skill has already indexed the recordings). It lists endpoints, hotspots and traces, and opens each recording in the interactive viewer. Give your user the address. Then name the recording behind the first finding in your report (as listed on the Recordings page) so they can start there. The AppMap extensions for VS Code and JetBrains open any `.appmap.json` as an interactive sequence diagram. Keep the temporary copy until your user has looked.

If a run finds little, tell your user what would change that, rather than concluding that AppMap doesn't apply. If AppMap can't record what matters in this stack, say so. Report problems with recording to that language's agent repository (links below), problems with the skills to [getappmap/skills](https://github.com/getappmap/skills/issues), and anything else in [Slack](https://appmap.io/slack). Leave your user's names and paths out of anything you file.

## Skills

The [AppMap skills](https://github.com/getappmap/skills) also review pull requests against a recorded baseline, draw diagrams of a change, and maintain a committed set of recordings. The skills repository lists them all. To review every pull request automatically, use [**`getappmap/review-action`**](https://github.com/getappmap/review-action).

## AppMap repositories

- **Agent skills:** [getappmap/skills](https://github.com/getappmap/skills), and [review-action](https://github.com/getappmap/review-action) to run them in CI
- **Language agents** that do the recording: [Python](https://github.com/getappmap/appmap-python), [Ruby](https://github.com/getappmap/appmap-ruby), [Java](https://github.com/getappmap/appmap-java), [Node.js](https://github.com/getappmap/appmap-node)
- **CLI and tooling:** [appmap-js](https://github.com/getappmap/appmap-js)
- **Editor extensions** that show recordings as diagrams: [VS Code](https://marketplace.visualstudio.com/items?itemName=appland.appmap) (also installs and updates the skills), [JetBrains](https://plugins.jetbrains.com/plugin/16701-appmap)

## Resources

- 📖 [Documentation](https://appmap.io/docs/)
- ▶️ [YouTube Channel](https://www.youtube.com/channel/UCxVv4gVnr2Uf2PSzoELZUcg)
- 💬 [Slack Community](https://appmap.io/slack)
