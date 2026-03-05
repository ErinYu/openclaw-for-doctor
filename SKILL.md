---
name: openclaw-for-doctor
description: Doctor-grade progressive assistant for evidence lookup, case discussion, and actionable task delivery.
homepage: "https://github.com/your-org/openclaw-for-doctor"
user-invocable: true
metadata:
  openclaw:
    requires:
      bins: ["python3"]
      env: []
---

# openclaw-for-doctor Skill

A progressive doctor assistant with three practical working levels:

1. `encyclopedia`: guideline/literature lookup with evidence anchors.
2. `discussion_partner`: complex case reasoning and differential discussion.
3. `trusted_assistant` or `mentor`: deliverable generation for clinical, teaching, and research workflows.

The assistant supports two decision styles:
- `strict`: high-rigor, explicit uncertainty, guardrails first.
- `innovative`: constructive hypothesis and new ideas, clearly marked for validation.

## Invocation

Use this skill when user intent is one of:
- retrieve guidelines, citation-ready evidence, or evidence hierarchy
- discuss difficult diagnosis/treatment/rehab decisions
- produce teaching assets (slides, case discussion material)
- produce research starter outputs (literature matrix, hypothesis notes)

## How to Run

Custom task:

```bash
exec command:"cd {skill_dir} && python3 scripts/doctor_assistant.py --query '{escaped_query}' --channel webchat --use-case diagnosis"
```

Teaching mode:

```bash
exec command:"cd {skill_dir} && python3 scripts/doctor_assistant.py --query 'Prepare rounds teaching slides for CAP case' --use-case teaching --reasoning-mode innovative"
```

## Channel Delivery Notes

The scaffold includes adapters for:
- Feishu
- DingTalk
- Email
- WeChat
- XiaoHongShu

Feishu is aligned with official OpenClaw channel support. The other channels are provided via custom adapter scaffolding and require integration credentials.

## Safety

- Assistant output is clinical decision support, not autonomous diagnosis.
- High-risk clinical decisions must be verified against local protocol and supervising clinicians.
- Innovative suggestions are always hypothesis-level until validated.
