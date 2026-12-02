# Changelog

## 0.1.1 - 2026-12-02

- Fix: cost estimates now read the live price table at `/api/pricing` (public, no API key) on every run, matching the model, resolution, duration and character count of each asset. 0.1.0 used a hard-coded table whose GPT Image 2.5 Sunburst prices were double the live ones ($0.05 / $0.08 / $0.12 vs $0.025 / $0.04 / $0.06 for 1K / 2K / 4K).
- The hard-coded table is kept only as a fallback when `/api/pricing` cannot be read, and it now carries the 2026-12-02 live prices. The dry-run header says which source it used.
