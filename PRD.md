# Product Requirements Document (PRD): OpenClaw Structured Digest

## 1. Executive Summary

OpenClaw Structured Digest is a deterministic, modular CLI plugin designed natively for the OpenClaw ecosystem. It solves the problem of erratic, hallucinated AI news summaries by enforcing a rigid pipeline: deterministic fetching and filtering, LanceDB-backed deduplication, and strictly constrained LLM summarization. It delivers highly personalized, multi-module (news, stocks, sports, weather) daily digests directly to a user's inbox via highly customizable HTML email templates.

## 2. Target Market & User Personas

**Primary User:** The "Homelabber / Power User" who runs a local or self-hosted OpenClaw instance. They are comfortable with terminal interfaces, value their time, and want a predictable morning briefing without babysitting an AI agent.

**Secondary User:** Developers and analysts who need automated intelligence gathering on highly specific, niche topics (e.g., tracking specific GitHub repos, niche biotech news, or market tickers) with zero noise.

## 3. Problem Statement

Current OpenClaw users attempting to generate daily digests face significant friction:

- **Agentic Instability:** Asking an autonomous agent to "research the news and write a digest" results in loops, hallucinations, and wildly different formatting every day.
- **Deployment Friction:** Existing deterministic solutions require users to spin up complex Docker Compose stacks, manage independent vector databases, and wire up custom API gateways.
- **The "Wall of Text" Problem:** Standard AI summaries lack visual hierarchy, making them difficult to scan on mobile devices during a morning commute.
- **Siloed Information:** Users have to check separate apps for weather, market performance, and news because most tools only handle RSS.

## 4. Value Proposition

- **Zero-Friction Setup:** Installs as a native OpenClaw plugin. It piggybacks entirely on OpenClaw's existing dependencies (specifically the pre-installed LanceDB memory core and scheduler), requiring exactly zero database configuration from the user.
- **Absolute Predictability:** Uses deterministic logic (metadata, keywords, vector similarity) to filter content, only invoking the LLM for the final text summarization.
- **Modular "Morning Briefing":** Seamlessly weaves structured data (weather, stocks, sports scores) alongside unstructured summaries (RSS, Substack, Reddit) into a single, beautiful email.

## 5. High-Level Architecture (The Content Pipeline)

To ensure clarity for test case development, here is the logical flow of the system:

1. **Ingestion (Deterministic):** At a scheduled time, the system pulls data from configured modules (RSS feeds, stock APIs, weather endpoints).
2. **Filtering & Dedup (Deterministic):** The system cross-references fetched articles against OpenClaw's native LanceDB. If an article's vector signature matches something sent in the last 72 hours, it is dropped. Keyword filters (e.g., "Must include: AI", "Must exclude: Crypto") are applied strictly.
3. **Synthesis (LLM):** The surviving, curated text is sent to the LLM with strict boundaries (e.g., "Write exactly 3 bullets per article. Max 50 words per bullet.").
4. **Formatting (Deterministic):** The LLM's raw text, along with the structured weather/stock data, is injected into a user-defined HTML email template.
5. **Delivery:** The final HTML payload is dispatched via the user's configured SMTP settings.

## 6. Core Features & Requirements

### 6.1. Seamless Installation & Environment Integration

- **Requirement:** The tool must install via the standard OpenClaw plugin manager (e.g., `openclaw plugin install structured-digest`).
- **Requirement:** The tool must automatically detect and utilize OpenClaw's native LanceDB instance for deduplication without prompting the user for connection strings or port numbers.
- **Requirement:** Upon installation, running `openclaw digest init` generates a default, heavily commented YAML configuration file and a default HTML email template in the user's standard config directory.

### 6.2. Modular Data Sources

- **Requirement:** Users can add independent data "modules" to their digest via the CLI.
- **Supported Modules for V1:**
  - **News/RSS:** Accepts URLs.
  - **Weather:** Accepts Zip Code or City/Country.
  - **Stocks/Markets:** Accepts a list of ticker symbols.
  - **Sports:** Accepts team names or league identifiers.
- **CLI UX Example:** `openclaw digest module add weather --zip 10001`

### 6.3. Advanced, Deterministic Topic Filtering

- **Requirement:** Users must be able to define inclusion and exclusion topics to override the LLM's judgment.
- **Requirement:** Filtering must occur before the LLM sees the data to save compute/token costs.
- **Configuration Elements:** Users can specify `keywords_include`, `keywords_exclude`, and `max_articles_per_source` in their config file.

### 6.4. Granular Summary Constraints

- **Requirement:** The user must be able to control the verbosity of the output.
- **Configuration Elements:**
  - `length_per_article`: Configurable as "brief" (1 sentence), "standard" (3 bullets), or "deep_dive" (2 paragraphs).
  - `max_topics_total`: A hard cap on the total number of news items included in the email to prevent digest fatigue.

### 6.5. Custom HTML Email Formatting

- **Requirement:** The output must be rendered into a responsive HTML email template.
- **Requirement:** The tool must ship with a default, dark-mode/light-mode compatible template that looks professional on mobile devices.
- **Requirement:** Users can provide a path to a custom HTML/CSS template (using standard variables like `{{weather_block}}`, `{{market_block}}`, `{{news_articles}}`) in their configuration.

## 7. User Experience (UX) & Workflows

### Scenario A: The 60-Second Onboarding

1. User runs `openclaw plugin install structured-digest`.
2. User runs `openclaw digest init`. The CLI creates a default config and prompts for an SMTP email address and password/app-token.
3. User runs `openclaw digest add https://techcrunch.com/feed`.
4. User runs `openclaw digest run --dry-run`. The CLI successfully outputs a preview of the structured HTML to the terminal.
5. User goes to sleep. At 7:00 AM, the OpenClaw scheduler natively triggers the tool, and the user wakes up to a perfectly formatted email.

### Scenario B: Adding a Market and Weather Module

1. User wants to track their portfolio and morning commute weather.
2. User types `openclaw digest module add market --tickers AAPL,MSFT,NVDA`.
3. User types `openclaw digest module add weather --zip 02138`.
4. The next morning's email automatically features a "Markets" table and a "Weather" widget at the top of the email, above the AI-summarized news.

## 8. Out of Scope (For V1)

- Hosting or providing the LLM API itself (relies on OpenClaw's configured models).
- Providing an SMTP relay service (users must use their own Gmail/Fastmail/SendGrid credentials).
- Complex graphical user interfaces (GUI) beyond the OpenClaw terminal and the final email output.

---

**Date:** March 14, 2026  
**Author:** John Billington  
**Status:** Planning MVP Implementation
