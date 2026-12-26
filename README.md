# AI Content Creation System | Approval & Publishing Workflows

A multi-stage content workflow that takes source articles through research, AI-assisted drafting, human approval, scheduled or immediate publishing, and status tracking.

## Problem

Creating content for several networks involves repeatable but fragmented tasks: topic research, adapting text to different formats, approving posts, scheduling, and monitoring execution.

## Build walkthrough

**[How I Auto-Create Viral Content to IG, X, FB & LinkedIn (Make.com + AI)](https://www.youtube.com/watch?v=dJF9veP2OhQ)** (2025-04-23)

The tutorial builds an RSS-based content system with configurable sources, Perplexity research, relevance scoring and filtering, channel-specific copy, Flux image generation, and Airtable approval/scheduling buttons that trigger separate webhooks.

### Video chapters

- [03:40 — Choose RSS and spreadsheet sources](https://www.youtube.com/watch?v=dJF9veP2OhQ&t=220s)
- [15:42 — Research and score topics](https://www.youtube.com/watch?v=dJF9veP2OhQ&t=942s)
- [26:42 — Filter by relevance](https://www.youtube.com/watch?v=dJF9veP2OhQ&t=1602s)
- [32:38 — Generate visuals with Flux](https://www.youtube.com/watch?v=dJF9veP2OhQ&t=1958s)
- [44:45 — Set up content records](https://www.youtube.com/watch?v=dJF9veP2OhQ&t=2685s)
- [50:32 — Approve and schedule via webhooks](https://www.youtube.com/watch?v=dJF9veP2OhQ&t=3032s)

## Architecture

**Stack:** Make.com, RSS, Google Sheets, Airtable, Perplexity, OpenAI, Slack, social platform APIs

```mermaid

flowchart LR
    S[RSS sources and topics] --> R[Extract and research articles]
    R --> Q[Score and filter relevance]
    Q --> A[AI drafts and image generation]
    A --> B[(Airtable content records)]
    B --> H[Human approval]
    H --> P[Immediate or scheduled publish]
    P --> N[Social platforms]
    P --> L[Slack and record status]

```

## Design choices

- Separate content generation from approval and publishing so generated drafts do not automatically become public.

- Store structured content records in Airtable, allowing immediate and scheduled workflows to share state.

- Use channel-specific approval and publishing workflows instead of building one undifferentiated automation.

### Implementation details from the walkthrough

- Score article relevance before spending more model calls on channel-specific drafts.
- Generate image and caption assets as separate outputs, then store them with status in the content database.
- Human approval and scheduled publication are demonstrated as separate transitions; this is not evidence of a measured production success rate.

## Repository contents and reproduction

- `workflow-templates/` contains redacted historical workflow exports with the original module topology preserved; private mappings, credentials and long prompt values have been stripped or replaced.
- `workflow-specs/` contains machine-readable module and connection inventory.
- The templates are **not guaranteed to import or run without reconfiguration**; use the exact build video to restore the necessary settings and test before connecting live services.

### Reproduction steps

1. Configure a low-risk test RSS feed, source list and content database.

2. Recreate or configure the generation, approval and publishing workflows; replace your own account settings and content prompts.

3. Test with a draft-only environment before connecting live social handles.

## Suggested verification cases

These are recommended tests for the sanitized demo, not historical measured evaluation results.

- Evaluate source grounding, tone, and channel-specific format compliance.

- Check approve/reject transitions and scheduling logic; prevent duplicate posts on retries.

- Test missing media, failed API calls and status-update errors.

## Status

Historical Digital Peak Strategy tutorial resources. The public copy separates demonstration logic from account credentials and private source materials. No quantified production outcomes or deployment scale are claimed for this individual demo. Public materials are redacted demonstration references; the full archived resource is retained privately.

The exact tutorial is verified by the recorded walkthrough; the underlying project files were recovered from a local extracted folder rather than independently checked against the original ZIP.
