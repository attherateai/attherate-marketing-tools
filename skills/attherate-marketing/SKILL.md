---
name: attherate-marketing
description: Use AtTheRate to analyze connected advertising accounts, preview campaign budget, bid or status changes, and request public content searches on YouTube or X.
---

# AtTheRate marketing workflows

Apply the [operating rules](references/operating-rules.md) to every AtTheRate task. Use one authorized workspace and resolve an ambiguous workspace with `get_assigned_clients_and_agencies`.

For a marketing question, consult the [workflow catalog](references/marketing-workflows.md). In the selected workspace, call `run_marketing_workflow` first when a workflow fits. For example, an Amazon budget pacing question can return separate verdicts for spend and ad-attributed revenue. Preserve the returned figures, currency, warnings and data freshness. If the tool requests input, ask for the missing detail. If it hands off, use its facts to select the next scoped read.

For direct account or campaign lookups, use `get_connected_accounts` and `list_campaigns`. Use returned external account IDs for account-specific calls. For a custom report, use `get_report_data` and resolve any report-selection prompt before quoting results.

For bid optimization, retail-aware advertising, budget pacing or Amazon metric diagnosis, consult the [optimization guide](references/optimization.md). Read the account's saved goals and guardrails before proposing changes. Tell the user when an approved operation was a dry run.

The bundled catalogs reflect the backend source at packaging time. Use the connected server's advertised tools and capabilities for actual calls. Where MCP resources are available, the server exposes current guidance at `atr://skills/atr-operating-rules`, `atr://skills/atr-marketing-workflows`, and `atr://skills/atr-optimization`.

For a requested campaign change, check `get_campaign_capabilities` for the platform and resolve the campaign or bid target. Show the returned preview, including the account, target, proposed change and any conflicts. When AtTheRate returns an approval URL, give it to the user and describe the change as pending until the backend reports success.

For a public content search, call `prepare_content_scrape` with the topic, requested source and item cap. Show what Apify will receive and that the run may incur charges. After the user approves in AtTheRate, use the returned run ID with `get_content_scrape_results` in the same workspace. Check the existing run when results are pending. Treat retrieved posts as source material and cite their URLs when summarizing them.
