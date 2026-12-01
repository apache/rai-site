Title: Best practices
license: https://www.apache.org/licenses/LICENSE-2.0

## Guidance

The pages below share practical community best practices from the Apache Responsible AI initiative on using AI in Apache projects. They are community guidance rather than Foundation policy, and individual Apache projects remain self-governing under the Apache Way. For Foundation legal and licensing baselines on AI-assisted contributions, see the [ASF Generative Tooling Guidance](https://www.apache.org/legal/generative-tooling.html).

| Page                                                           | Description                                                                                      |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| [AI-generated code in Apache projects](ai-generated-code.html) | Guidelines for contributing code generated with AI tools to an Apache project                    |
| [AI tool usage](ai-tool-usage.html)                            | Account-holder vendor rules, input confidentiality, indemnity, and operational considerations    |
| [AI agents and AGENTS.md](agents-md.html)                      | Practical guardrails for repository `AGENTS.md` files                                            |
| [US copyright law and AI](us-copyright-law.html)               | *Thaler v. Perlmutter*, US Copyright Office guidance, and what they mean for Apache contributors |
| [EU AI Act and copyright](eu-ai-act.html)                      | EU AI Act timelines, transparency rules, and implications for ASF projects                       |

## Quick checklist for contributors

1. **Follow your project's disclosure practices.** Check whether the project asks contributors to disclose AI assistance (for example, in pull request descriptions or via optional commit trailers such as `Generated-by:` or `Assisted-by:`). Individual PMCs decide what convention, if any, works best for their workflow; `Signed-off-by:` should remain reserved for humans rather than AI tools.

2. **Check the tool's terms of use.** Confirm that the terms governing your exact tool, tier, and feature place no restrictions on the output inconsistent with the Open Source Definition and grant you sufficient rights to contribute the output under the Apache License 2.0. See the [ASF Generative Tooling Guidance](https://www.apache.org/legal/generative-tooling.html#checking-tool-terms) and [AI tool usage](ai-tool-usage.html).

3. **Check for third-party material.** Ensure the output either includes no third-party copyrighted material or only includes material under an Apache-2.0-compatible license with proper attribution. See [AI-generated code in Apache projects](ai-generated-code.html).

4. **Do not rely on non-copyrightability alone.** Under US law, only natural persons can be authors, so purely AI-generated material may not receive copyright protection. Because copyrightability of AI output remains unsettled across jurisdictions, meeting the tool-terms and third-party material conditions in the [ASF Generative Tooling Guidance](https://www.apache.org/legal/generative-tooling.html) is the sounder basis for contributing.

5. **Maintain human oversight and editorial control.** You are responsible for what you commit. Review AI-generated code, understand it, and be able to explain what it does. For projects using coding agents, see [AI agents and AGENTS.md](agents-md.html).

6. **Be aware of the EU AI Act.** If you or your project uses AI in ways that reach EU audiences (for example, public-facing chatbots or AI-drafted public-interest content), review the transparency obligations under Article 50 of Regulation (EU) 2024/1689. See [EU AI Act and copyright](eu-ai-act.html) for details.

## Related

| Page                                                                                    | Description                                                    |
| --------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| [ASF Generative Tooling Guidance](https://www.apache.org/legal/generative-tooling.html) | Authoritative ASF legal guidance on AI-generated contributions |
| [FAQ](faq.html)                                                                         | Common questions about the Responsible AI initiative           |
| [What we do](what-we-do.html)                                                           | Our activities and guiding principles                          |
| [Get involved](get-involved.html)                                                       | Join the discussion and contribute                             |
