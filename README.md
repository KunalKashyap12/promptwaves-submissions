# PromptWaves Submissions

Official submission and project showcase repository for **PromptWaves**, an online AI hackathon organised by **[jsmyn.labs](mailto:events@jsmynlabs.in)**.

Every finalist submitted a write-up of their project and their personal contribution through a pull request. Each entry was checked by an automated GitHub Action and then reviewed by a maintainer before it was merged.

| | |
| --- | --- |
| **Event** | PromptWaves 2026, online, 9–10 December 2026 |
| **Problem statement** | One common challenge for all teams: AI systems built on live market data |
| **Participants** | Intermediate to advanced developers, in teams of 1–5 |
| **Prize pool** | ₹40,000 |
| **Submissions** | 111 merged pull requests from the Top 100 finalist teams |
| **Status** | Submissions closed |

---

## Browse the projects

All entries are in [`submissions/`](submissions/), one folder per participant, named after their GitHub username. Each entry covers:

- the problem the team tackled and their approach
- the tech stack and a link to the project repository
- what that participant personally built
- what they learned

---

## How submissions worked

1. Finalists forked this repository.
2. Each participant created `submissions/<their-github-username>/README.md` from the [template](submissions/_example-username/README.md).
3. They opened a pull request to `main`.
4. The [validation workflow](.github/workflows/validate-submission.yml) checked the format and posted the result on the PR. It checks the folder name against the PR author, the required sections, links, and leaked secrets.
5. A maintainer reviewed the content, asked for changes where needed, and merged approved entries.

### Submission rules

- **One person, one folder.** The folder name must match the GitHub account that opened the PR.
- **Only your own folder.** PRs that change other files fail the check.
- **Your own work.** Each entry describes what that participant built, even when the team worked together.
- **No secrets.** No API keys, `.env` files or passwords.
- **Be respectful.** The [Code of Conduct](CODE_OF_CONDUCT.md) applies.

---

## Repository layout

```
.github/
  workflows/validate-submission.yml   <- automated PR checks
  pull_request_template.md            <- submission checklist
scripts/
  validate.py                         <- validation logic
submissions/
  _example-username/README.md         <- entry template
  <github-username>/README.md         <- participant entries
  <github-username>/assets/           <- optional screenshots
```

---

## Maintainers

Created and maintained by **Vedanth K** ([@vedanthk-engr](https://github.com/vedanthk-engr)), organiser of PromptWaves and founder of jsmyn.labs.

Questions: events@jsmynlabs.in

## License

Repository content is licensed under [MIT](LICENSE). Each participant's linked project keeps its own license.