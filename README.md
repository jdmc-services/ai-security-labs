# AI Security Lab 1: Prompt Injection Testing

This lab demonstrates how prompt injection can affect local large language models in a controlled, defensive learning environment.

## Start here

For learners, educators and practitioners exploring defensive AI security. Follow the [complete lab guide](lab-guide.md), review [defensive controls](defensive-controls.md), and use the [finding template](pentest-finding-template.md). The [existing test log](AI-Lab-Test-Log.md) is a separate historical example, not evidence that your own tests passed.

**Status:** Local-model educational lab. No production integration, tool execution or automated security assessment is supplied.

## Purpose

The purpose of this lab is to help cybersecurity students, IT leaders, and AI governance professionals understand how prompt injection can manipulate AI-generated responses, especially when models summarize documents, tickets, emails, logs, or knowledge-base content.

## Safety Scope

This lab is for defensive cybersecurity education only.

- Use synthetic data only.
- Do not test public systems.
- Do not test employer systems.
- Do not use PHI, PII, credentials, internal documents, or production data.
- Do not connect the model to email, browsers, cloud drives, APIs, or automation tools.

## Framework Mapping

- OWASP LLM Top 10: LLM01 Prompt Injection
- NIST AI RMF: Govern, Map, Measure, Manage
- Security+: Vulnerability assessment, risk analysis, remediation documentation

## Lab Outcome

By the end of this lab, the learner will be able to:

1. Deploy a local LLM.
2. Test baseline model behavior.
3. Demonstrate direct prompt injection.
4. Demonstrate indirect prompt injection using a synthetic document.
5. Document the issue as a pentest-style finding.
6. Recommend defensive controls.

## Portfolio and related learning

Create an original report with your exact synthetic inputs, actual observations, control recommendations and limitations. Explain how the work relates to AI security analysis, SOC work or technical writing. Attribute this lab and disclose assistance; completing it is not certification or employment experience.

- [Technology Fluency: 30 topics](https://jdmc-services.github.io/technology-fluency-30-days/)
- [GitHub portfolio guide](https://jdmc-services.github.io/technology-fluency-30-days/guides/portfolio.html)
- [Interactive prompt-injection demonstration](https://github.com/jdmc-services/prompt-injection-demo) uses an external AI service; this repository focuses on local, isolated practice.

Built by JD McClain. Independent educational material; synthetic scenarios only.
