# Implementation Roadmap

## MVP Timeline: 2 Weeks

### Phase 0: Foundation (Days 1-3)

**Goal:** Scaffold the plugin structure and core interfaces

- [ ] Plugin directory structure following OpenClaw conventions
- [ ] CLI scaffolding with Commander.js (`openclaw digest` commands)
- [ ] YAML config file schema with heavy comments
- [ ] Default HTML template (mobile-responsive, dark/light mode)
- [ ] Test harness with fixture-based testing
- [ ] Git repo + basic CI/CD

**Deliverable:** Empty but runnable plugin skeleton

---

### Phase 1: Core RSS Pipeline (Days 4-7)

**Goal:** End-to-end digest working with RSS only

**Features:**
- [ ] RSS feed ingestion (using `rss-parser` library)
- [ ] LanceDB vector deduplication integration
- [ ] Keyword filtering (include/exclude rules)
- [ ] LLM summarization with strict constraints
- [ ] HTML assembly using template variables
- [ ] SMTP delivery via existing OpenClaw email skill

**Technical Decisions:**
- **RSS Parser:** `rss-parser` (widely used, actively maintained)
- **LanceDB Integration:** Auto-detect OpenClaw's instance via env/config
- **HTML Templating:** Handlebars (clean syntax, security built-in)
- **Config Format:** YAML (human-friendly, comments supported)

**Deliverable:** Working RSS digest - add feed URL, get daily email

---

### Phase 2: Multi-Module Support (Days 8-11)

**Goal:** Add weather, stocks, and plugin architecture

**Modules:**
- [ ] Weather module (wttr.in - free, no API key)
- [ ] Stocks module (Yahoo Finance CSV endpoint - free)
- [ ] Sports module (ESPN or similar free API)
- [ ] Module plugin architecture (easy to extend)

**Template System:**
- [ ] Variable injection: `{{weather_block}}`, `{{stocks_block}}`, `{{news_articles}}`
- [ ] Conditional blocks (show weather only if configured)
- [ ] Default templates for each module

**Deliverable:** Full multi-module digest working

---

### Phase 3: Security & Polish (Days 12-14)

**Goal:** Production-ready, secure, well-documented

**Security:**
- [ ] Input sanitization (RSS URLs, user config)
- [ ] HTML injection prevention (escape all user content)
- [ ] Safe SMTP credential storage (never log passwords)
- [ ] Rate limiting for external API calls
- [ ] No arbitrary code execution in config
- [ ] File access limited to plugin directory

**Documentation:**
- [ ] README with examples
- [ ] CLI help text for all commands
- [ ] Man pages (for Unix users)
- [ ] Contributing guide
- [ ] Security policy

**Testing:**
- [ ] Unit tests (all modules)
- [ ] Integration tests (full pipeline)
- [ ] Security audit
- [ ] Performance benchmarks

**Deliverable:** v1.0.0 ready for community use

---

## Success Criteria

A user can install and run a digest in under 60 seconds:

```bash
npm install -g openclaw-structured-digest
openclaw digest init  # Creates config, prompts for email
openclaw digest add https://techcrunch.com/feed
openclaw digest run --dry-run  # Preview in terminal
# Looks good!
openclaw digest schedule --cron '0 7 * * *'
# Done. Wake up tomorrow to digest email.
```

---

## Post-MVP (Future)

- [ ] GitHub repo tracking module
- [ ] Substack integration
- [ ] Reddit subreddit monitoring
- [ ] Podcast RSS with transcripts
- [ ] Calendar integration
- [ ] Trade journal integration
- [ ] Web UI for config management
- [ ] Mobile app (read-only digest viewer)

---

**Last Updated:** 2026-03-15  
**Status:** Planning → Ready to Build
