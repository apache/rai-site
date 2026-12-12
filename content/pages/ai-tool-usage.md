Title: AI tool usage
license: https://www.apache.org/licenses/LICENSE-2.0

## What this page is (and is not)

This page covers practical **AI tool usage considerations** that apply alongside ASF legal requirements: choosing an appropriate tool for the work, protecting confidential or non-public material, understanding vendor indemnity and account risks, and handling external policies outside a vendor's terms.

This page is **not** ASF legal policy on whether generated output can be contributed under the Apache License 2.0. That question is governed by the [ASF Generative Tooling Guidance](https://www.apache.org/legal/generative-tooling.html), including its tool-terms checklist (condition 1), third-party material requirements (condition 2), and contributor obligations under the ICLA (including section 5).

When reviewing a vendor's terms, judge each clause by its **effect on the generated output and your right to contribute it under Apache-2.0**, not by how the clause is worded or labeled. A rule placed in an acceptable-use policy (AUP), service-terms section, or plan description can still restrict what you may do with generated output. Whether any restriction on output satisfies condition 1 is for ASF Legal (`legal-discuss@apache.org`) to decide, not this page.

| Question                                                                                                     | Where it lives                                                                          |
| ------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------- |
| Do the tool's terms allow contributing and releasing this output under ALv2?                                 | [ASF Generative Tooling Guidance](https://www.apache.org/legal/generative-tooling.html) |
| What operational, confidentiality, account, or tool-selection risks apply to using this service for my work? | This page (RAI best practices)                                                          |

## Why this is a RAI topic

AI tools, vendor plans, confidentiality controls, and project workflows evolve rapidly. RAI maintains living operational guidance on choosing and using AI tools safely, while legal questions about whether a tool's terms allow contributing generated output remain with ASF Legal.

Individual projects remain self-governing. Nothing here vetoes a commit or replaces PMC review.

## Checking your setup before you start

The [ASF Generative Tooling Guidance](https://www.apache.org/legal/generative-tooling.html#checking-tool-terms) explains the legal baseline for reviewing a tool's terms under condition 1. In day-to-day development, checking your setup takes three practical steps:

* **Identify every layer in your stack.** Governing terms often differ across consumer web apps, IDE extensions, direct API keys, and employer enterprise seats. If you run an open-source coding agent or local client backed by a commercial API or hosted model, check both the client's setup and the upstream model license or provider API terms, along with any beta, preview, or evaluation addenda.
* **Watch for red-flag wording anywhere in the terms.** Restrictions that affect generated output do not always live under an "Output Ownership" section. Look across service terms, plan descriptions, and AUPs for wording such as "personal, non-commercial, or evaluation use only", bans on using "service or outputs" to build competing products or models, obligations to preserve embedded watermarks or vendor notices, or limits on redistributing generated code.
* **Verify privacy and retention settings for the exact interface.** Opt-out controls for model training or data retention sometimes apply only to a web UI or only to API calls, rather than across all surfaces of the same account.

## Choosing a tool for your work

Many vendor terms forbid using their *service or outputs* to develop competing models or products, or to train or distill other models. Because a clause that restricts *outputs* can raise a condition 1 question under the [ASF Generative Tooling Guidance](https://www.apache.org/legal/generative-tooling.html), **do not assume a compete clause or AUP is outside Legal scope.** Whether a specific clause satisfies condition 1 is for `legal-discuss@apache.org` to decide.

From a practical tool-selection perspective, look at what you are building before choosing an assistant:

### 1. Ordinary Apache software

Most ASF work is libraries, servers, formats, data systems, build tools, and similar infrastructure (for example, Spark, HTTP Server, Kafka, Tomcat, or Maven) that sits outside a frontier AI vendor's product lane. Even for ordinary Apache software, verify the governing terms for your exact tool, tier, and feature under [What should I check in a generative AI tool's terms of use?](https://www.apache.org/legal/generative-tooling.html#checking-tool-terms). If a clause restricts how generated output may be used, ask on `legal-discuss@apache.org` before contributing.

### 2. Work in a vendor's product lane

Some vendors forbid using their *service or outputs* to develop (or help anyone develop) machine-learning models or products that compete with them, directly or indirectly.

If the Apache project you are touching is itself a general assistant, a coding-agent workspace, a hosted chatbot, or another product that a reasonable reader would put in that vendor's current catalog, **do not use that vendor as the assistant for that work.** Practical alternatives include switching to a vendor outside that product lane whose terms you can satisfy, using a permissively licensed open-weight model running locally or on self-hosted infrastructure, or writing the change by hand. If you have a question about whether a vendor's non-compete or output clause satisfies condition 1 for a contribution, raise it on `legal-discuss@apache.org`.

Examples that *may* sit in this bucket, depending on the vendor's current catalog: incubating agent workspaces, general-purpose coding agents, or hosted ASF-operated assistants.

### 3. Training, distillation, and synthetic corpora

Using a vendor's outputs as training data, preference data, or distillation targets for another model is restricted by almost every frontier vendor's terms. Do not use vendor outputs for those purposes unless the governing terms clearly allow it and any licensing implications have been checked under ASF Legal guidance. When building datasets or benchmarks, prefer open, appropriately licensed corpora instead of frontier vendor outputs.

## Other operational risks to watch for

Even after confirming that a tool's terms satisfy the ASF Generative Tooling Guidance, a vendor's service and your own environment raise practical considerations:

### Input confidentiality and training on prompts

Many hosted AI services use your prompts, uploaded files, and generated responses to train or improve their models, especially on free tiers, and some allow human reviewers to inspect them. Paid and enterprise tiers often provide stronger commitments or opt-out controls, but you need to verify what applies to your login.

Treat anything sent to a hosted AI service as potentially retained and read. Modern coding agents and IDE assistants often index or read files across the working directory automatically, not only text you manually paste. Keep credentials (such as `.env` files or API tokens), embargoed security patches and vulnerability reports, private mailing-list discussions, personal data, and other non-public ASF material out of third-party hosted tools unless sharing is authorized and the service's retention and training terms for your plan are appropriate.

Privacy and prompt-retention terms do not by themselves settle output licensing: a service with strong confidentiality commitments can still restrict its output, and any training or data-use clause that also limits your rights in generated output must still be evaluated under condition 1.

### Indemnity is not a licensing clearance

Some vendors offer IP indemnity to paying customers for claims arising from generated output, usually limited to specific paid tiers or covered features and conditional on using vendor mitigations. Free tiers are commonly excluded.

Vendor indemnity is a commercial benefit for the customer, not a clearance for ASF contributions. A tool with no indemnity can have acceptable output terms, and an indemnified tool can still restrict its output or reproduce third-party code.

### External rules outside the tool's terms

Contributors may be restricted from using a specific tool for reasons completely outside the vendor's terms: employer policies, institutional security reviews, data-residency or privacy rules, or export-control and sanctions laws. Those obligations bind the contributor personally even when the tool's output terms are otherwise compatible with Apache-2.0.

## Practical advice for contributors

1. **Read the terms that govern your own login.** Consumer, free, API, and enterprise tiers often differ, and vendor terms change frequently. Check the terms that apply to the exact tier, model, and features you actually use, and judge clauses by their effect on generated output rather than their section headings.
2. **Match the tool to the work.** Verify output terms under the [ASF Generative Tooling Guidance](https://www.apache.org/legal/generative-tooling.html#checking-tool-terms) for every contribution. Avoid using a vendor's assistant on projects in that vendor's product lane, and do not use vendor outputs as model training or distillation data unless explicitly permitted.
3. **You still own the commit.** Review the output, verify it is correct, and do not commit what you cannot explain. Follow the project's usual review rules.
4. **Disclose as the project asks.** See [Best practices](best-practices.html). Optional disclosure notes or trailers (such as `Generated-by:` or `Assisted-by:`) document how a patch was made and help maintainers review changes.
5. **Keep secrets and private lists out of prompts.** Sending embargoed security reports or private ASF discussions to a hosted vendor is an operational and confidentiality risk.
6. **Weigh account and commercial risks.** Terms that do not affect the output or your right to contribute it under Apache-2.0 (such as rate limits, account termination, or lack of vendor indemnity) remain personal operational risks to the contributor. If those terms are unacceptable to you, use another tool.

## Practical advice for PMCs

* Keep technical pull request review separate from unresolved foundation-wide vendor-terms questions. Avoid improvising ad-hoc legal rulings in individual project threads; instead, escalate unclear clauses (including AUP or non-compete clauses that mention generated outputs) to [legal-discuss@apache.org](https://www.apache.org/foundation/mailinglists.html#foundation-legal) using the checklist below.
* If your project sits in a vendor's product lane, note practical tool-selection recommendations plainly in `CONTRIBUTING.md` or `AGENTS.md` (for example, recommending alternative vendors or permissively licensed open-weight models for patches in that repository).
* Keep runtime vendor neutrality (which models the software supports calling) separate from which assistant a contributor used to write a patch.
* Point contributors to this page for operational setup, workspace hygiene, and tool selection, and to [legal-discuss@apache.org](https://www.apache.org/foundation/mailinglists.html#foundation-legal) when there is a question about whether output can be licensed under ALv2.

## Escalating unclear terms to ASF Legal

When a clause in a vendor's terms of use, AUP, or plan description raises a licensing question, sending a concrete, self-contained question to [legal-discuss@apache.org](https://www.apache.org/foundation/mailinglists.html#foundation-legal) helps ASF Legal give a clear answer that other projects can reuse rather than repeating informal debates in separate pull requests. Include five details:

1. **Exact tool, tier, and access path:** the tool name, plan (free, consumer, commercial, API, enterprise, or evaluation), and how you access it (web app, IDE plugin, direct API, or open-source client backed by a hosted model).
2. **Clause text and source:** a link to the governing terms (with effective date, if shown) and the exact quoted wording of the clause.
3. **Project context:** what the Apache project builds (for example, general infrastructure versus an AI agent, chatbot, or training framework).
4. **Timing:** whether you are evaluating a tool before using it or reviewing a contribution that has already been submitted.
5. **Specific concern:** which output right or downstream use under Apache-2.0 or the Open Source Definition appears restricted.

## Relationship to ASF Legal guidance

The authoritative legal baseline for contributing AI-generated content is the [ASF Generative Tooling Guidance](https://www.apache.org/legal/generative-tooling.html) (including [What should I check in a generative AI tool's terms of use?](https://www.apache.org/legal/generative-tooling.html#checking-tool-terms)), which covers tool-terms requirements (condition 1), third-party material requirements (condition 2), and contributor obligations under the ICLA (including section 5).

Updates to this page belong on `general@rai.apache.org`. Questions about whether a tool's terms or a given output meet ASF requirements belong on `legal-discuss@apache.org`.

## Further reading

* [ASF Generative Tooling Guidance](https://www.apache.org/legal/generative-tooling.html)
* [AI-generated code in Apache projects](ai-generated-code.html)
* [AI agents and AGENTS.md](agents-md.html)

*Back to [Best practices](best-practices.html).*
