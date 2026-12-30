# CEOInterviews

Find what business and policy leaders have said in public, in their own words. This plugin connects Claude to the CEOInterviews transcript database and adds five skills. Every quote comes with a speaker, a date and a link to the transcript.

## Skills

| Skill | What it does | Try asking |
|---|---|---|
| `executive-quotes` | Finds what a person or company said on a topic | "What has Jensen Huang said about data center power this year?" |
| `weekly-watchlist-digest` | Covers what your companies said in the past week | "Build my weekly digest for NVDA, WMT, JPM, MU and TGT" |
| `management-call-prep` | Prepares you to meet management, with questions | "Prep me for a meeting with Target's CFO" |
| `messaging-change` | Shows what changed in management's message | "How has Micron's message on memory supply changed?" |
| `peer-comparison` | Compares several companies on one topic | "Compare how the big banks talk about consumer credit" |

## Recurring tasks

Each skill can offer to run on a schedule: a weekly digest, a weekday alert on one executive, a weekly look-ahead for management meetings, a check after earnings, or a monthly peer comparison. Nothing is scheduled until you say yes. Scheduled tasks need a paid Claude plan.

## Install

In Claude Code:

```
/plugin install ceointerviews --marketplace codelucas/ceointerviews-plugin
```

## Requirements

A CEOInterviews account, which is free to create at https://ceointerviews.ai. Claude asks you to sign in the first time. Accounts without a plan have a small free allowance. The weekly digest and call prep read many transcripts, so they work best on a paid plan.

## What it connects to

The plugin contains instructions only. It runs no code on your computer. It connects to one server, `https://mcp.ceointerviews.ai/mcp`, which receives your search terms and filters along with your account. All of its tools are read-only.

- Privacy policy: https://ceointerviews.ai/privacy_policy/
- Terms: https://ceointerviews.ai/terms_of_service/
- Contact: lucas@ceointerviews.ai

The skills report what executives said. They don't give investment advice.
