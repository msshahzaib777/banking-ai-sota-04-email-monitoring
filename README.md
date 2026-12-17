# 04 Email Monitoring (Sent and Received)

Use case: email monitoring (sent and received).

## 1. Problem framing

Confirm the business goal first; it is one of three:
- **Inbound security:** phishing, BEC, malicious attachments.
- **Outbound / DLP and conduct:** customer data or confidential documents sent outside, policy breaches, insider risk.
- **Operational triage:** route customer and branch emails to the right queue, extract case data, draft replies.

The agent classifies intent and risk, extracts entities (CNIC, account numbers, amounts), explains the flag and routes it. Deterministic DLP rules (regex for CNIC/IBAN/card numbers) run first.

## 2. SOTA summary

LLM classifiers reach above 90% on phishing benchmarks, but newer work shows older datasets overstate performance and that LLM detectors can be attacked with prompt injection hidden in the email itself. Current direction: LLM intent classification (threat category, not just binary), multilingual and LLM-generated phishing, and a small fine-tuned classifier for volume with an LLM for borderline cases.

## 3. Recommended approach

1. Rules + existing gateway (Exchange/M365 or on-prem) for known-bad and DLP patterns.
2. Small fine-tuned encoder or small LLM (Granite / Qwen small) for intent and risk at volume.
3. Large model only on flagged or ambiguous emails, with prompt-injection hardening (treat email body as data, structured output only).
4. Urdu and Roman-Urdu test set is required; most published datasets are English.

## 4. Papers

| Year | Paper | Key point | Tag |
|---|---|---|---|
| 2025 | Hasan et al., "Phishing Email Detection Using Large Language Models" (LLM-PEA framework), [arXiv 2512.10104](https://arxiv.org/abs/2512.10104) | Above 90% detection; LLM detectors are themselves attackable | [V] |
| 2025 | E-PhishGen, AISec '25, [arXiv 2509.01791](https://arxiv.org/abs/2509.01791) | Phishing detection "still unsolved"; new 16.6k email, 3-language dataset | [V] |
| 2025 | Eilertsen et al., LLM intent-based phishing classification, [arXiv 2506.14337](https://arxiv.org/abs/2506.14337) | Threat categories beyond binary | [V] |
| 2025 | Lee, "Enhancing Phishing Email Identification with LLMs", [arXiv 2502.04759](https://arxiv.org/abs/2502.04759) | Compares four LLMs, analyses false positives | [V] |
| 2025 | Rosati and Aldini, NLP + ML + LLM phishing detection, [CEUR-WS Vol-4198](https://ceur-ws.org/Vol-4198/paper1.pdf) | Hybrid pipeline | [V] |
| 2024 | ChatSpamDetector, [arXiv 2402.18093](https://arxiv.org/abs/2402.18093) | LLM with reasoning for phishing | [V] |
| 2024 | "Lateral Phishing With Large Language Models: A Large Organization Comparative Study", [arXiv 2401.09727](https://arxiv.org/abs/2401.09727) | Detector F1 98.96 | [V] |

## 5. Case studies

- Cloudflare: LLM-driven email phishing detection in production, [blog](https://blog.cloudflare.com/email-security-phishing-gap-llm/) [V].
- No bank-published email-DLP LLM case study found in this pass.

## 6. POC metrics

Precision and recall per class, false-positive rate per 1,000 emails, analyst minutes per flag, prompt-injection attack success rate (red-team set), Urdu/Roman-Urdu accuracy.

## 7. Risks and open questions

- Privacy and staff-monitoring policy: needs HR and legal sign-off.
- Scope (inbound security vs DLP vs triage) changes the design completely. Agree it with the business owner.
- Volume: confirm daily email count for GPU sizing.

---
Part of [banking-ai-sota](https://github.com/msshahzaib777/banking-ai-sota): state-of-the-art notes for AI use cases in banking.
