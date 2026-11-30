# Changelog

All notable changes to `n8n-hubspot-customer-health-score-composite-engine` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v1.0.0] - 2026-11-30

### Added
- **5-Pillar Composite Health Scoring Engine:** Implemented weighted 0–100 scoring across Product Usage (`0.30`), Support Ticket Velocity (`0.20`), NPS (`0.15`), Invoice Payment Timeliness (`0.20`), and Executive Sponsor Engagement (`0.15`).
- **Red / Yellow / Green Tier Classifier:** Added configurable threshold cutoffs (`Green >= 75`, `Yellow >= 45`, `Red < 45`) with transition tracking against `chs_health_tier`.
- **Pre-Flight Configuration Guardrail:** Added validation node enforcing that pillar weights sum to `1.00` (`±0.001`) and threshold tiers do not overlap before issuing API requests.
- **Safety Gates & Staged Rollout Controls:** Added `HEALTH_ENGINE_DRY_RUN=true` default mode and `HEALTH_ENGINE_TEST_PREFIX` filtering for safe sandbox validation.
- **SHA-256 Payload Idempotency:** Added deterministic 16-character payload fingerprinting (`chs_last_payload_hash`) to prevent redundant HubSpot `PATCH` calls and property history bloat.
- **Rate-Limit Batching & Retry Backoff:** Added `splitInBatches` iterator paired with configurable cool-down delays and HTTP retry settings for HubSpot Search API compliance.
- **Tier-Downgrade Slack Alerting:** Added Block Kit downgrade notifications triggered exclusively on downward health transitions (`Green -> Yellow`, `Green -> Red`, `Yellow -> Red`).
- **Complete Repository Documentation:** Added full architectural `README.md`, `DISCLAIMER.md`, `.env.example`, `.gitignore`, and sanitized `examples/sample-output.md`.