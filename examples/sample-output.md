# Sample Execution Output & Payloads

This document illustrates sanitized outputs produced by `n8n-hubspot-customer-health-score-composite-engine` across dry-run validation, live HubSpot `PATCH` mutations, Slack downgrade notifications, and the final run audit summary.

---

## 1. Computed Composite Score Record (`Compute Weighted Composite Health Score`)

Sample output for a synthetic test account transitioning from `Green` (`81`) to `Yellow` (`64`) due to rising support ticket velocity and an overdue invoice:

```json
{
  "company_id": "9001002003",
  "company_name": "zzz_TEST_Beacon_Manufacturing_Inc",
  "owner_id": "40050060",
  "composite_score": 64,
  "previous_score": 81,
  "health_tier": "Yellow",
  "previous_tier": "Green",
  "is_tier_downgrade": true,
  "is_changed": true,
  "payload_hash": "a4f8c19e02b7d310",
  "breakdown": {
    "product_usage": 82,
    "support_velocity": 47,
    "nps": 75,
    "invoice_timeliness": 50,
    "exec_engagement": 62,
    "telemetry": {
      "active_seats": 41,
      "licensed_seats": 50,
      "tickets_30d": 5,
      "high_priority_tickets_30d": 1,
      "open_tickets": 2,
      "avg_days_past_due": 14,
      "overdue_invoices": 1,
      "exec_sponsors_tracked": 1
    }
  },
  "evaluated_at": "2026-11-30T06:00:14.281Z",
  "dry_run": false,
  "slack_channel": "YOUR_SLACK_CHANNEL_NAME",
  "hubspot_properties": {
    "score": "chs_composite_score",
    "tier": "chs_health_tier",
    "previous_tier": "chs_previous_health_tier",
    "breakdown": "chs_pillar_breakdown_json",
    "last_evaluated": "chs_last_evaluated_at",
    "payload_hash": "chs_last_payload_hash"
  }
}