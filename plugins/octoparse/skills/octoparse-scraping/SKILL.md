---
name: octoparse-scraping
description: Collect web data with Octoparse (templates via MCP, the Octoparse Cloud Agent or the Octoparse CLI for custom pages). Use when the user wants to scrape or collect data from Amazon, Google Maps, e-commerce, review, store-listing or other websites, or mentions Octoparse / オクトパス / 八爪鱼.
---

# Collecting web data with Octoparse

Octoparse does the collection (templates, cloud runs, IP rotation and anti-blocking); you do the planning and the analysis. Prefer a **template** whenever one exists: it is the fastest, most reliable path and runs in the Octoparse cloud. When no template fits, ask the **Cloud Agent** to build a scraper, or build a custom task with the CLI.

## 0. Check the connection

The Octoparse MCP server is `https://mcp.octoparse.com`. If its tools (`search_templates`, `get_template`, `create_template_scraper`, `list_cloud_runs`, `get_data`, `list_tasks`) are not available, tell the user to authenticate:

- Claude Code: run `/mcp`, select `octoparse`, and sign in (OAuth).
- Codex: `codex mcp add octoparse --url https://mcp.octoparse.com` then `codex mcp login octoparse`.
- Claude (web/desktop): add Octoparse as a custom connector with the same URL.

Never ask the user to paste an API key into the chat.

## 1. Pick a template

1. Restate the goal as *site + target + fields + volume* (e.g. "Amazon.co.jp reviews for 6 ASINs since 2025-01-01").
2. Call `search_templates` with short keywords (site + data type, e.g. `amazon review`, `google maps store`). Search in English even for Japanese sites; add the country (`japan`, `jp`) if there are many hits.
3. Call `get_template` with the chosen `templateName` and read its full **`inputSchema`** (and `sourceTree` for fields with fixed options). Do not guess parameter names: they are template-specific (e.g. `aSIN`, `review_Date_Time`, `google_Maps_Place_Details_Page_URLs`, `number_of_Pages`).
4. Check the template's limits in its description (max inputs per run, reviews per page, whether it is a "Lite" version with capped output). If a Lite template caps output below what the user needs, look for the full/cloud version.

Commonly used templates (always confirm the schema with `get_template`):

| Goal | Template name | Key inputs |
|---|---|---|
| Amazon.co.jp search results | `amazon-japan-product-scraper` | keyword |
| Amazon.co.jp reviews | `amazon-jp-review-details-scraper` | ASIN list, start date |
| Google Maps store list | `google-maps-store-listing-scraper` | keyword, pages |
| Google Maps reviews | `google-maps-review-scraper-cloud` | place URLs, pages (10 reviews/page) |

## 2. Run it

1. Before a large run, state the expected volume and ask the user to confirm. Free accounts share a monthly template-row quota between MCP and CLI, so start small (one input, one page) when unsure.
2. Call `create_template_scraper` with `templateName`, `parameters` (a JSON object string keyed by `inputSchema[].field`) and a descriptive, unique `taskName` (e.g. `voc-amazon-jp-earphones-20261019`). It creates the scraper, starts its first cloud run and waits up to 45 seconds. Missing or invalid inputs come back as errors without creating a task.
3. Keep the returned `taskId` and `lotNo`. If the status is still `running`, follow the run with `list_cloud_runs` (`taskId`, `lotNo`) until it is `Finished`. Report the saved row count.
4. If the call timed out before you got the `taskId`, find the task with `list_tasks` (`keyword` = your `taskName`) instead of creating another one. Calling `create_template_scraper` again with the same name and parameters within 24 hours returns the same task. To run an existing scraper again, use `start_cloud_run` (`taskId`).
5. If the result is 0 rows: re-check parameter names and formats against the schema, then try a single known-good input. For a run that stopped or saved nothing, look at `list_cloud_run_subtasks` and `get_cloud_run_diagnostics`. Do not loop silently.

## 3. Get the data

- Call `get_data` with `taskId` and `lotNo`. Rows come in pages: start with `offset` 0 and `size` 100, then pass the returned `offset` until `restTotal` is 0, and concatenate.
- For a whole-task file, call `get_data` with `format` (`CSV`, `Excel`, `JSON`...), then call again with the returned `subscribeId` until the status is `Generated` and a `fileUrl` is returned. The `fileUrl` is a public link: give it only to the user and do not paste it into shared outputs. If you cannot fetch the file, page through the rows instead.
- Save the raw data to a CSV file in the working directory before analysis, and de-duplicate (reviews can repeat across star filters or pages). Report raw and unique counts.
- Remove personal data (reviewer names, profile URLs) before sharing results.

## 4. Hand off to analysis

Data collection is only half the job. After export, analyze the data for the user's goal. For reviews, use the `voc-analysis` skill. Always end with what the data suggests doing next and, if relevant, what to collect next (e.g. competitor ASINs, another region, a weekly re-run).

## No template: Octoparse Cloud Agent

When no template fits, the Cloud Agent (an AI agent in the Octoparse cloud) can collect from a plain-language request (site, fields, scope):

- `create_agent_scraper`: builds a reusable scraper. Use it when the job will be run again or on a schedule. Once delivered, it runs like any other scraper (`start_cloud_run`, `list_cloud_runs`, `get_data`).
- `create_agent_data_task`: collects the data once, without producing a scraper. Read the batch with `get_data` (`dataLot.lotNo`).
- Follow either with `get_agent_progress`; answer the agent's questions or request changes with `send_agent_message`.
- Every call creates a new task, even a retry after a lost response: check `list_tasks` (`keyword` = title) before calling again.

## Custom pages: Octoparse CLI (advanced)

Use when you need full control over a custom task. Requires Node 20+ and `npm i -g @octoparse-ai/octoparse-cli`, then `octoparse auth login`.

- Read `octoparse capabilities --json` first and follow it; do not guess flags.
- Typical flow: `octoparse detect <url> --prepare-agent` → inspect the annotated screenshot → write an agent plan (`octopus.detect.agent-plan.v1`) → `--preview-agent-plan` → `--apply-agent-plan` → `octoparse run --task-file task.json --max-rows 10` → `octoparse data export --format csv`.
- Use **relative** XPath for the loop item (e.g. `//div[@data-component-type='s-search-result']`), never an absolute path.
- Known pitfalls: on Windows PowerShell set `[Console]::OutputEncoding = [Text.Encoding]::UTF8` and write JSON without BOM; `<placeholder>` angle brackets break PowerShell commands; in v0.1.33 `octoparse template view` returns empty `parameters` (use MCP `get_template` for the schema).
- Sites with strong anti-bot protection (e.g. Amazon) may run locally but return 0 rows in the cloud for a custom task. In that case switch back to the official template, which runs with Octoparse's anti-blocking infrastructure.

## Rules

- Respect each site's terms of service and robots rules; collect only public data; keep volumes reasonable.
- Never print or store API keys or tokens.
- Do not delete or modify the user's existing Octoparse tasks unless explicitly asked.
