# Architecture

## Principles
- Intent clarity: each Call to action maps to a distinct user goal
- Time-to-value: guided onboarding reaches a first insight fast
- Evidence-first insights: claims are provable with replay + event evidence
- Privacy by design: masking and synthetic data for sandbox

## Core components
- Call to action Router: distinct paths for Start with Atlas, Book a Demo, Sign In
- Sandbox Experience: preloaded replays, events, and AI summaries
- Connector Wizard: guided steps + checklist toward first insight
- Data Quality Analyzer: schema coverage, freshness, and missing fields
- Evidence Panel: event sequences, UI nodes, replay clips, confidence
- Proof Strip Manager: early testimonials and quantified outcomes

## Data flow (conceptual)
Landing -> Call to action -> Sandbox or Demo -> Connector -> Data Quality -> Insights -> Evidence Panel

## Interfaces (placeholder)
CtaIntent
- intent_id
- label
- target_path
- success_metric

SandboxDataset
- dataset_id
- replay_count
- event_count
- summary_snippet

ConnectorChecklistItem
- step_id
- label
- completed

DataQualityReport
- coverage_score
- missing_fields
- freshness_minutes
- blocking_issues

EvidencePanel
- claim_id
- event_sequence
- ui_nodes
- replay_clip_ref
- confidence

## Scalability considerations
- Cache sandbox assets per tenant
- Paginate evidence panel data for large sessions
- Precompute data quality checks on ingestion

## Security and privacy
- Synthetic sandbox data by default
- Mask sensitive UI fields in replays
- Auditable access to evidence panels
