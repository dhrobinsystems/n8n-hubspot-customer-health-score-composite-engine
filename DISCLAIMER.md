```markdown
# Disclaimer & Liability Limitation

**Repository:** `n8n-hubspot-customer-health-score-composite-engine`  
**Maintainer:** DH Robin Systems (`dhrobinsystems.com`)

---

## 1. Educational & Architectural Purpose Only

The n8n workflow definitions, scoring formulas, JavaScript snippets, configuration templates, and documentation in this repository are provided strictly for **educational, reference, and architectural demonstration purposes**. They do not constitute financial, legal, accounting, compliance, or guaranteed operational advice.

## 2. No Warranty & Limitation of Liability

To the maximum extent permitted by applicable law, this software and its accompanying documentation are provided **"AS IS"** and **"AS AVAILABLE"**, without warranty of any kind, express or implied, including but not limited to implied warranties of merchantability, fitness for a particular purpose, accuracy, non-infringement, or uninterrupted availability.

In no event shall the author, contributors, or **dhRobin Systems** be liable for any direct, indirect, incidental, special, exemplary, punitive, or consequential damages (including, without limitation, loss of revenue, customer churn, inaccurate account health classifications, corrupted CRM records, API rate-limit suspensions, missed escalations, or business interruption) arising out of or in any way connected with the use, misuse, modification, or inability to use this repository, even if advised of the possibility of such damages.

## 3. CRM Data Mutation, Rate-Limit & Alerting Risks

Automated CRM workflows interact directly with live customer records and operational communication channels. Specifically, deploying or modifying this workflow carries inherent operational risks, including:

- **Unintended CRM Overwrites:** Incorrect property mappings or disabled dry-run flags (`HEALTH_ENGINE_DRY_RUN=false`) may overwrite existing company scores, tiers, or custom properties across customer records.
- **Misleading Health Classifications:** Inaccurate upstream telemetry (stale product seat counts, unclosed support tickets, missing NPS values, or unsynced ERP invoice statuses) will produce distorted Red/Yellow/Green health scores.
- **API Rate-Limit Exhaustion:** Misconfigured batch sizes or cool-down delays may exceed HubSpot CRM Search API (`4 requests/second`) or Slack Web API rate limits, causing HTTP `429` throttling that impacts other production integrations.
- **Notification Noise & False Escalations:** Misconfigured threshold boundaries or test prefixes can trigger false tier-downgrade alerts in Slack channels or downstream renewal workflows.

You must validate all scoring logic, property mappings, and batch intervals in a non-production sandbox using `HEALTH_ENGINE_DRY_RUN=true` and `HEALTH_ENGINE_TEST_PREFIX=zzz_TEST_` prior to production activation.

## 4. Regulatory, Privacy & Platform Terms Compliance

You are solely responsible for ensuring that your deployment and processing of customer, support, billing, and stakeholder engagement data comply with:

- All applicable data-protection, privacy, and electronic-communications statutes (including GDPR, UK GDPR, CCPA/CPRA, PIPEDA, and CASL).
- Internal data-governance, information-security, and employee-monitoring policies governing CRM activity tracking.
- The Terms of Service, Acceptable Use Policies, and API Rate-Limit Policies of **HubSpot**, **Slack**, **n8n**, and any connected data warehouse or billing provider.

By downloading, importing, or executing any part of this repository, you acknowledge that you have read, understood, and accepted full responsibility for all operational outcomes.