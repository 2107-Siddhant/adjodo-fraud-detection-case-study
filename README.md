# ADJODO

**Siddhant Bharti** · Ziion Technology · AI/ML development · [Live product](https://adjodo.com/)

I built the APIs, a rule-based engine that explains why a conversion looks suspicious, and a bilingual support assistant.

## How can a reviewer tell why a conversion looks suspicious?

A publisher may send the same event twice, or a conversion may arrive unusually soon after a click. A reviewer needs to see which signals contributed to a risk score.

## My work

I built APIs and database models for authentication, campaigns, event tracking and conversions across CPI, CPC and CPA campaigns.

A configurable rule engine scores IP and device activity, duplicate events, conversion timing and network risk. Reviewers can inspect the assessment history alongside campaign and publisher analytics.

The assistant normalizes typos, retrieves relevant answers and reuses verified responses. Access checks protect account data, and unanswered questions go to a person.

## System overview

```text
Campaign event --> Duplicate and timing checks --> IP and device signals --> Risk score --> Review history
```

The fraud engine uses configurable rules. An assessment history gives reviewers a way to inspect past classifications. Campaign and publisher analytics show how fraud rates and traffic quality change over time.

**Technologies** · Python, Django REST Framework, PostgreSQL, Docker, Nginx, Gunicorn

## Evaluation ideas

A useful review exercise is to compare a legitimate shared network with repeated conversions from the same device. Which signals would justify escalation?

---

This case study describes my contribution. It contains no source code, customer records or internal configurations.

[GitHub](https://github.com/2107-Siddhant) · [LinkedIn](https://www.linkedin.com/in/siddhant-bharti-50415b23b/)
