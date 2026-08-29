# Capstone CareerCrafter AI

CareerCrafter AI is an evidence-grounded application coach created for a Generative AI Product Management capstone. It helps candidates tailor and submit an application for a target role while preventing unsupported claims, then previews interview preparation grounded in the same verified experience.

## Live prototype

[Open the CareerCrafter AI prototype](https://abhinavchittora-copilot.github.io/Capstone_Career-Crafter-AI/)

![CareerCrafter AI candidate experience](assets/preview.png)

## What the prototype demonstrates

- Separate Candidate and FuturePath Admin login experiences
- A senior-level uploaded CV and clean candidate-facing confirmed experience
- A direct Candidate journey from a blank target role through fit, application, and submission
- Evidence-scoped matching across supported, transferable, and missing requirements
- Source-backed resume suggestions and cover-letter drafting
- Cite-or-abstain behavior when candidate evidence is insufficient
- An Admin surface with concise evidence-readiness status, AI operations, and coach review
- Claim-level evidence mapping, high-level RAG traces, and responsible-AI gates
- Post-submission interview questions tailored to the job description and verified CV
- Responsive, accessible Liquid Glass interaction design

## Trust model

The job description is query context, never proof that a candidate has a skill. Candidate evidence is isolated by profile, generated factual claims must map to retrieved evidence, and unsupported requirements are left out. The candidate initiates the prototype submission; no real ATS submission occurs.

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

The MVP focuses on one job: turning verified candidate experience into a credible, role-specific application. The question-only interview preview demonstrates the next product step. Live company interviews, voice/video interviewing, real ATS submission, skill pathways, and networking tools remain outside this prototype.
