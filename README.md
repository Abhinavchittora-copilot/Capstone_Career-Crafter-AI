# Capstone CareerCrafter AI

CareerCrafter AI is an evidence-grounded application coach created for a Generative AI Product Management capstone. It helps candidates tailor a resume and cover letter to a target role while preventing unsupported claims.

## Live prototype

[Open the CareerCrafter AI prototype](https://abhinavchittora-copilot.github.io/Capstone_Career-Crafter-AI/)

![CareerCrafter AI candidate experience](assets/preview.png)

## What the prototype demonstrates

- A direct Candidate journey from target role through fit, application, and approval
- Evidence-scoped matching across supported, transferable, and missing requirements
- Source-backed resume suggestions and cover-letter drafting
- Cite-or-abstain behavior when candidate evidence is insufficient
- A separate Internal Review surface for coach approval and AI operations
- Claim-level evidence mapping, retrieval traces, and responsible-AI gates
- Responsive, accessible Liquid Glass interaction design

## Trust model

The job description is query context, never proof that a candidate has a skill. Candidate evidence is isolated by profile, generated factual claims must map to retrieved evidence, and unsupported requirements are left out. Nothing is submitted automatically.

## Prototype disclosure

This is a deterministic, self-contained prototype built for product validation and demonstration. It simulates retrieval and generation locally in the browser and does not call an external AI model or transmit resume data.

## Run locally

```powershell
python -m http.server 8765
```

Then open `http://127.0.0.1:8765/`.

## Repository contents

- `index.html` - complete interactive prototype, including styles, data, and behavior
- `assets/preview.png` - current Candidate-view preview
- `assets/favicon.png` - CareerCrafter browser icon

## Capstone scope

The MVP focuses on one job: turning verified candidate experience into a credible, role-specific application. Mock interviews, skill pathways, automated submission, and networking tools are intentionally outside this prototype.
