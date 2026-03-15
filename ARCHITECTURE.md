# Architecture Overview

## Design Principles

1. **Deterministic First, AI Second** - Use logic/filters before invoking LLM
2. **Modular & Extensible** - Easy to add new data sources
3. **Offline-Capable** - Should work without internet (for testing)
4. **Zero Docker** - Leverage OpenClaw's existing infrastructure
5. **Unix Philosophy** - Do one thing well, composable

---

## System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   OpenClaw Scheduler                    │
│                  (cron: "0 7 * * *")                    │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│              Structured Digest Plugin                    │
│  ┌──────────────────────────────────────────────────┐  │
│  │         1. Ingestion (Deterministic)             │  │
│  │  ┌────────┬────────┬────────┬────────┐          │  │
│  │  │  RSS   │Weather │ Stocks │ Sports │          │  │
│  │  └───┬────┴───┬────┴───┬────┴───┬────┘          │  │
│  │      │        │        │        │               │  │
│  └──────┼────────┼────────┼────────┼───────────────┘  │
│         │        │        │        │                   │
│  ┌──────▼────────▼────────▼────────▼───────────────┐  │
│  │    2. Filtering & Dedup (Deterministic)         │  │
│  │  • Keyword include/exclude                      │  │
│  │  • LanceDB vector similarity check              │  │
│  │  • Drop duplicates from last 72 hours           │  │
│  └──────────────────┬──────────────────────────────┘  │
│                     │                                   │
│  ┌──────────────────▼──────────────────────────────┐  │
│  │        3. Synthesis (LLM-Powered)               │  │
│  │  • Strict constraints (3 bullets max)           │  │
│  │  • 50 words per bullet                          │  │
│  │  • No hallucinations (only summarize input)     │  │
│  └──────────────────┬──────────────────────────────┘  │
│                     │                                   │
│  ┌──────────────────▼──────────────────────────────┐  │
│  │     4. Assembly (Deterministic)                 │  │
│  │  • Inject into HTML template                    │  │
│  │  • Escape all user content                      │  │
│  │  • Validate output                              │  │
│  └──────────────────┬──────────────────────────────┘  │
│                     │                                   │
│  ┌──────────────────▼──────────────────────────────┐  │
│  │          5. Delivery (SMTP)                     │  │
│  │  • Use existing OpenClaw email skill            │  │
│  │  • Retry on failure (3x with backoff)           │  │
│  └─────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

---

## Key Design Decisions

### 1. CLI Framework: Commander.js

**Why:** 
- Industry standard for Node.js CLIs
- Clean syntax: `program.command('add').option('--url')`
- Built-in help generation
- Used by npm, pnpm, webpack

**Alternatives Considered:**
- `yargs` - too verbose
- Custom parser - reinventing the wheel

---

### 2. Config Format: YAML

**Why:**
- Human-readable
- Supports comments (critical for defaults)
- Standard for ops/devops tools
- `js-yaml` library is battle-tested

**Example:**
```yaml
# Your digest configuration
modules:
  rss:
    - url: https://news.ycombinator.com/rss
      keywords_include: [AI, machine learning]
      keywords_exclude: [crypto, NFT]
      max_articles: 5

  weather:
    zip: 94110
    units: fahrenheit

  stocks:
    tickers: [AAPL, MSFT, NVDA, TSLA]
    show_premarket: true

delivery:
  email: you@example.com
  time: "07:00"
  timezone: America/New_York

formatting:
  length_per_article: standard  # brief | standard | deep_dive
  max_topics_total: 10
  template: default  # or path to custom template
```

---

### 3. LanceDB Integration

**Auto-Discovery Pattern:**
```javascript
async function findLanceDB() {
  // 1. Check env var OPENCLAW_LANCEDB_PATH
  if (process.env.OPENCLAW_LANCEDB_PATH) {
    return process.env.OPENCLAW_LANCEDB_PATH;
  }
  
  // 2. Check OpenClaw config
  const openclawConfig = loadOpenClawConfig();
  if (openclawConfig.memory?.lancedbPath) {
    return openclawConfig.memory.lancedbPath;
  }
  
  // 3. Check default location
  const defaultPath = path.join(os.homedir(), '.openclaw/memory');
  if (fs.existsSync(defaultPath)) {
    return defaultPath;
  }
  
  throw new Error('LanceDB not found. Is OpenClaw installed?');
}
```

---

### 4. RSS Parser: rss-parser

**Why:**
- Handles 99% of RSS/Atom feeds
- 5M+ weekly downloads
- Actively maintained
- Returns clean JSON

**Alternative:** `feedparser` (Python) - but we're staying in Node.js ecosystem

---

### 5. HTML Templating: Handlebars

**Why:**
- Logic-less (security)
- Clean syntax: `{{variable}}`
- Built-in escaping (XSS protection)
- Widely used (Ember, Ghost, many email tools)

**Template Variables:**
```handlebars
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>{{{css}}}</style>
</head>
<body>
  {{#if weather}}
  <div class="weather-block">
    <h2>Weather</h2>
    {{{weather_block}}}
  </div>
  {{/if}}
  
  {{#if stocks}}
  <div class="stocks-block">
    <h2>Markets</h2>
    {{{stocks_block}}}
  </div>
  {{/if}}
  
  <div class="news-block">
    <h2>Top Stories</h2>
    {{{news_articles}}}
  </div>
</body>
</html>
```

---

### 6. Module Architecture

**Plugin Pattern:**
```javascript
// modules/base-module.js
class DigestModule {
  constructor(config) {
    this.config = config;
  }
  
  async fetch() {
    throw new Error('Subclass must implement fetch()');
  }
  
  async format(data) {
    throw new Error('Subclass must implement format()');
  }
}

// modules/weather-module.js
class WeatherModule extends DigestModule {
  async fetch() {
    const response = await fetch(`wttr.in/${this.config.zip}?format=j1`);
    return response.json();
  }
  
  async format(data) {
    return `
      <div class="weather">
        <p>${data.current_condition[0].temp_F}°F, ${data.current_condition[0].weatherDesc[0].value}</p>
      </div>
    `;
  }
}

module.exports = { WeatherModule };
```

**Registration:**
```javascript
const modules = {
  rss: RSSModule,
  weather: WeatherModule,
  stocks: StocksModule,
  sports: SportsModule
};

// User can add custom modules via plugins
```

---

## Security Architecture

### Input Sanitization

```javascript
function sanitizeRSSUrl(url) {
  try {
    const parsed = new URL(url);
    if (!['http:', 'https:'].includes(parsed.protocol)) {
      throw new Error('Only HTTP/HTTPS allowed');
    }
    return parsed.toString();
  } catch (err) {
    throw new Error(`Invalid URL: ${url}`);
  }
}
```

### HTML Escaping

```javascript
// Handlebars auto-escapes by default
// {{variable}} → escaped
// {{{variable}}} → raw (use only for trusted HTML blocks we generate)
```

### Credential Storage

```yaml
# ~/.openclaw/digest/config.yml
delivery:
  email: user@example.com
  smtp:
    host: smtp.gmail.com
    port: 587
    # Password stored in keychain or env var, NEVER in config file
```

**Access via:**
```javascript
const password = process.env.DIGEST_SMTP_PASSWORD || 
                 await keychain.getPassword('digest-smtp');
```

---

## Testing Strategy

### Fixture-Based Testing (Learned from digest-system)

```javascript
// tests/fixtures/rss-sample.json
{
  "items": [
    {
      "title": "AI Breakthrough",
      "link": "https://example.com/ai",
      "pubDate": "2026-03-15T08:00:00Z",
      "content": "..."
    }
  ]
}

// tests/rss-module.test.js
const fixture = require('./fixtures/rss-sample.json');
const module = new RSSModule({ url: 'test.xml' });
const result = await module.process(fixture);
assert.strictEqual(result.items.length, 1);
```

### Integration Test

```javascript
test('Full pipeline with fixtures', async () => {
  const digest = await runDigest({
    fixtureData: {
      rss: require('./fixtures/rss-sample.json'),
      weather: require('./fixtures/weather-sample.json'),
      stocks: require('./fixtures/stocks-sample.json')
    },
    dryRun: true
  });
  
  assert(digest.html.includes('AI Breakthrough'));
  assert(digest.html.includes('°F'));
  assert(digest.validation.passed);
});
```

---

## Performance Considerations

- **Parallel Fetching:** Fetch all modules concurrently
- **LanceDB Indexing:** Vector lookup in <100ms
- **LLM Caching:** Cache summaries for 24h (optional)
- **Target:** Full digest generation in <2 minutes

---

**Last Updated:** 2026-03-15  
**Status:** Planning
