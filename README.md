# Recruit-AI

Paste a job description and drop in a resume. An n8n agent reads the PDF, scores the candidate 0–100 against the role, and acts on it: an interview on the calendar, or a reply to the candidate. Every candidate lands in a Google Sheet.

**[Try the demo →](https://krishkhanvilkar.github.io/recruit-ai/)**

## Why

Founders at early-stage startups screen applications by hand, slowly and inconsistently. Most applicants never hear back, and that silence costs the company with exactly the people it wants to hire. Recruit-AI makes screening consistent and makes sure every applicant gets an answer.

## How it works

| Step | What happens |
|---|---|
| 1. Submit | The JD and the resume PDF go to an n8n workflow through a webhook. |
| 2. Extract | Gemini pulls the candidate's name, skills, experience and education out of the PDF. |
| 3. Score | The agent scores the fit 0–100 against the JD and recommends Interview or Reject, with its reasoning. |
| 4. Act | The candidate gets an email, a calendar event is created on approval, and the Sheet is updated. |

Each agent returns JSON in a fixed schema, so the next step never has to guess what it received.

## This repo

The front end: one `index.html`, no build step, served on GitHub Pages. It takes the upload and shows the score, the extracted profile and the agent's reasoning. The orchestration runs in n8n.

## Stack

n8n · Google Gemini · Gmail, Google Calendar and Google Sheets · HTML, CSS and vanilla JavaScript

## My role

Technical PM and AI orchestrator. I owned the requirements, scope and launch, and designed the n8n orchestration: a webhook-driven flow that routes each application through specialised LLM agents with schema-enforced outputs. Problem statement to production in 14 days; the pipeline scored 100+ applications against a technical rubric.
