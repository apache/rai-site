Title: AI tool usage
license: https://www.apache.org/licenses/LICENSE-2.0

## What this page is (and is not)

This page covers practical **AI tool usage considerations**: conditions a vendor places on the *person using the tool* (the account holder), along with confidentiality, indemnity, and external-policy considerations around using an AI service. Those conditions can include acceptable-use rules, compete clauses, data retention or model training on prompts, rate limits, account termination, and vendor indemnity terms.

This page is **not** ASF legal policy on whether generated output can be contributed under the Apache License 2.0. That question is governed by the [ASF Generative Tooling Guidance](https://www.apache.org/legal/generative-tooling.html), which asks whether a tool's terms restrict **output** in ways inconsistent with the Open Source Definition or prevent you from licensing the contribution under Apache-2.0. Account-level usage rules bind the contributor's account or workflow; they do not travel with the output into an Apache release.

Keep the two questions separate:

| Question                                                                                                      | Who it binds                     | Where it lives                                                                          |
| ------------------------------------------------------------------------------------------------------------- | -------------------------------- | --------------------------------------------------------------------------------------- |
| Can this output be contributed and released under ALv2?                                                       | The contribution / the release   | [ASF Generative Tooling Guidance](https://www.apache.org/legal/generative-tooling.html) |
| Can *I* use this vendor for *this* work safely without violating my account terms, confidentiality, or rules? | The account holder / contributor | This page (RAI best practices)                                                          |

A vendor shutting off someone's login does not change the license of `httpd`, Spark, or any other Apache tree. Downstream users of an ALv2 release do not inherit the contributor's vendor acceptable-use policy (AUP).

## Why this is a RAI topic

Vendor catalogs and acceptable-use policies change frequently without changing the license of any Apache artifact. RAI can maintain living operational guidance on choosing and using AI tools safely without turning every vendor policy update into a Foundation-wide legal reclassification.

Individual projects remain self-governing. Nothing here vetoes a commit or replaces PMC review.

## Three kinds of work (vendor compete clauses)

When you pick an assistant, look at what you are building, not only at the tool's marketing page.

### 1. Ordinary Apache software

Most ASF work is libraries, servers, formats, data systems, build tools, and the like. Using an AI coding assistant on that work is ordinary tool use, in the same family as an IDE or a compiler. A vendor "do not compete with us" clause does not turn that output into a restricted artifact, and it does not reach through ALv2 to later users of the release.

Examples: Spark, HTTP Server, Kafka, Flink (the engine, not an agent-product overlay), Tomcat, Maven.

### 2. Work in a vendor's product lane

Some vendors forbid using their *service or outputs* to develop (or help anyone develop) machine-learning models or products that compete with them, directly or indirectly. That rule binds the account holder.

If the Apache project you are touching is itself a general assistant, a coding-agent workspace, a hosted chatbot, or another product that a reasonable reader would put in that vendor's current catalog, **do not use that vendor as the assistant for that work.** Use a different model or write the change by hand.

For an account-only vendor rule, this is a "pick another tool" problem rather than a licensing defect in the tree: the contributor should not generate patches with a vendor they would be competing with. If a vendor's terms restrict the generated output itself rather than only account use, raise it on `legal-discuss@apache.org`.

Examples that *may* sit in this bucket, depending on the vendor's current catalog: incubating agent workspaces, general-purpose coding agents, hosted ASF-operated assistants. A harness that *calls* many vendors, including the one in question, is usually the opposite of competing with that vendor.

### 3. Training, distillation, and synthetic corpora

Using a vendor's outputs as training data, preference data, or distillation targets for another model is restricted by almost every frontier vendor's terms. Do not do that with vendor outputs unless that vendor's terms clearly allow it. This is independent of cases 1 and 2.

## What a compete-style AUP does *not* do

* It does not place a field-of-use restriction on software that later ships under ALv2.
* It does not mean "someone could use this Apache release to compete, therefore the original assistant use was a breach." Third parties have always been free to take Apache software and compete with anyone. That is the license.
* It does not oblige downstream recipients to hold an account with the vendor, accept the vendor's terms, or refrain from competing.
* It does not change because the vendor later acquires an unrelated company or launches an unrelated product. If the *project you are editing today* is not in their lane today, case 1 still applies.

"Indirectly" and "assist anyone" in vendor AUPs are read here as the act of using *that service* to help build a competing product. Publishing ordinary ALv2 software is not that act.

## Other operational risks to watch for

Beyond compete clauses, a vendor's terms and your own environment raise practical considerations that are separate from whether output can be licensed under ALv2:

### Input confidentiality and training on prompts

Many hosted AI services use your prompts, uploaded files, and generated responses to train or improve their models, especially on free tiers, and some allow human reviewers to inspect them. Paid and enterprise tiers often provide stronger commitments or opt-out controls, but you need to verify what applies to your login.

Treat anything you paste into a hosted AI service as potentially retained and read. Do not paste credentials or embargoed security reports into third-party hosted tools, and do not paste private mailing-list discussions, personal data, or other non-public ASF material unless sharing it is authorized and the service's retention and training terms for your plan are appropriate.

This is a confidentiality question, not an output-licensing one: a service that trains on prompts can still have unrestricted output terms, and a service that does not train on prompts can still restrict output.

### Indemnity is not a licensing clearance

Some vendors offer IP indemnity to paying customers for claims arising from generated output, usually limited to specific paid tiers or covered features and conditional on using vendor mitigations. Free tiers are commonly excluded.

Vendor indemnity is a commercial benefit for the customer, not a clearance for ASF contributions. A tool with no indemnity can have acceptable output terms, and an indemnified tool can still restrict its output or reproduce third-party code.

### External rules outside the tool's terms

Contributors may be restricted from using a specific tool for reasons completely outside the vendor's terms: employer policies, institutional security reviews, data-residency or privacy rules, or export-control and sanctions laws. Those obligations bind the contributor personally even when the tool's output terms are otherwise compatible with Apache-2.0.

## Practical advice for contributors

1. **Read the terms that govern your own login.** Consumer, free, API, and enterprise tiers often differ, and vendor terms change frequently. Check the terms that apply to the exact tier, model, and features you actually use.
2. **Match the tool to the work.** Case 1: use an assistant whose output terms meet the ASF Generative Tooling Guidance. Case 2: switch vendors or do not use an assistant. Case 3: do not use vendor outputs as training data.
3. **You still own the commit.** Review the output, verify it is correct, and do not commit what you cannot explain. Follow the project's usual review rules.
4. **Disclose as the project asks.** See [Best practices](best-practices.html). Optional disclosure notes or trailers (such as `Generated-by:` or `Assisted-by:`) document how a patch was made and are not an admission that a vendor's AUP rides with the file.
5. **Keep secrets and private lists out of prompts.** Sending embargoed security reports or private ASF discussions to a hosted vendor is an operational and confidentiality risk.
6. **Account loss is personal.** Termination or indemnity clauses in a vendor's terms are risks to the person who accepted them, not defects in the Apache release. If a vendor's account risk is unacceptable to you, use another tool.

## Practical advice for PMCs

* Do not treat a contributor's vendor AUP as a third-party license on the source tree.
* If your project sits in case 2 for a named vendor, note it plainly in the project's contributor docs (for example, recommending a different assistant for patches in that repository).
* Keep runtime vendor neutrality (which models the software supports calling) separate from which assistant a committer used to write a patch.
* Point contributors to this page for operational tool-use questions, and to [legal-discuss@apache.org](https://www.apache.org/foundation/mailinglists.html#foundation-legal) when there is a genuine question about whether output can be licensed under ALv2.

## Relationship to ASF Legal guidance

The authoritative legal baseline for contributing AI-generated content is the [ASF Generative Tooling Guidance](https://www.apache.org/legal/generative-tooling.html) (including [What should I check in a generative AI tool's terms of use?](https://www.apache.org/legal/generative-tooling.html#checking-tool-terms)), which focuses on output ownership, restrictions that travel with the output into releases, and third-party material.

Updates to this page belong on `general@rai.apache.org`. Questions about whether a given output is contributable under ALv2 belong on `legal-discuss@apache.org`.

## Further reading

* [ASF Generative Tooling Guidance](https://www.apache.org/legal/generative-tooling.html)
* [AI-generated code in Apache projects](ai-generated-code.html)
* [AI agents and AGENTS.md](agents-md.html)

*Back to [Best practices](best-practices.html).*
