Title: AI agents and AGENTS.md
license: https://www.apache.org/licenses/LICENSE-2.0

## Practical guardrails for repository AGENTS.md files

Many Apache projects add an `AGENTS.md` file to their repositories to tell coding agents about build commands, test workflows, and code style. An `AGENTS.md` file can also set clear operational guardrails so agent-assisted workflows stay aligned with normal ASF human review and the [ASF Generative Tooling Guidance](https://www.apache.org/legal/generative-tooling.html).

The template below is a starting point that projects can adapt or trim to fit their workflow.

## What an AGENTS.md can (and cannot) do

An `AGENTS.md` file is effective at constraining **agent actions**: keeping an agent from publishing or merging unreviewed output, preventing it from impersonating a human contributor, and stopping it from stripping license headers during refactors.

An `AGENTS.md` file **cannot** make legal judgments on a contributor's behalf. Decisions under the [ASF Generative Tooling Guidance](https://www.apache.org/legal/generative-tooling.html) and the ICLA (such as verifying tool terms, evaluating third-party material, and making contributor representations) belong strictly to the human contributor. Instructing an agent to declare "no third-party material" or sign off as a contributor creates a misleading record rather than an actual check.

## Suggested starter rules for AGENTS.md

Copy what fits your project into `AGENTS.md` and remove anything your project does not enforce:

```markdown
## AI agents

These rules apply to anything you produce that may reach a public channel, including code, release notes, security advisories, documentation, website content, and issue or mailing-list replies.

- **Do not publish.** Write changes to a local branch or draft. Do not merge pull requests, push to release channels, or post public announcements on your own; a human committer must review and publish them.
- **Do not approve your own work.** A named human reviewer must review and merge or post changes, even if automation has write permissions.
- **You are not the contributor.** The human submitting the work makes the ICLA representations. Do not add `Signed-off-by:` for yourself, do not take the author line, and do not assert that output is original or free of third-party material.
- **Follow project disclosure practices.** Follow this project's convention (if any) for noting AI assistance in pull requests or commits without misrepresenting human authorship.
- **Never detach notices or license headers.** Preserve copyright notices, license headers, and attribution files when editing or refactoring code. If you copy or adapt third-party material, flag its source and license for human review instead of silently including it.
- **Stop when blocked.** If a task conflicts with these rules, stop and explain which rule applies instead of working around it.
```

## Why these guardrails matter

* **Human review before publication** keeps normal ASF committer oversight intact and satisfies the human-review expectation for public-facing AI-drafted text in the [ASF Generative Tooling Guidance](https://www.apache.org/legal/generative-tooling.html). The wording only helps when human review is genuine; rubber-stamping agent output unread defeats the purpose.
* **Keeping ICLA representations human** avoids false provenance trails. Committers remain responsible for what they submit and merge.
* **Preserving notices and license headers** prevents one of the most common mistakes coding agents make when formatting files, lifting helper functions across modules, or reorganizing repositories.

## What to leave out of AGENTS.md

Some responsibilities belong outside `AGENTS.md` because an agent cannot reliably verify or perform them:

* **Whether a tool's terms of use are acceptable.** That depends on the exact tool, tier, access path, and features chosen by the contributor before running the agent. See the [ASF Generative Tooling Guidance](https://www.apache.org/legal/generative-tooling.html#checking-tool-terms) and [AI tool usage](ai-tool-usage.html).
* **Whether generated output is copyrightable.** Copyrightability is unsettled across jurisdictions and is not something an agent can determine.
* **ICLA representations and Section 8 notifications.** Only the human contributor is a party to the ICLA and responsible for notifying the Foundation if an issue is discovered later.
* **Site-wide AI disclosure banners.** When automated workflows publish AI-generated public text without human review, visible disclosure belongs in the publishing pipeline rather than in an agent prompt.

## Tips for PMCs

* **Keep rules matched to reality.** Only keep rules in `AGENTS.md` that the project actually follows in practice, and revisit the file as your automation changes.
* **Scope publishing rules intentionally.** The starter rules above cover all public channels as a simple default; projects can narrow or expand them to match their own bot and CI workflows.
* **Treat AGENTS.md as a living workflow aid.** Update it as agent capabilities and community conventions evolve, and discuss shared patterns on `general@rai.apache.org`.

## Further reading

* [ASF Generative Tooling Guidance](https://www.apache.org/legal/generative-tooling.html)
* [AI-generated code in Apache projects](ai-generated-code.html)
* [AI tool usage](ai-tool-usage.html)

*Back to [Best practices](best-practices.html).*
