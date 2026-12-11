# NSE F&O & Nifty 500 Research Terminal

Standalone interactive trading & research dashboard (completely separate from `nse-alphadesk`) that automatically fetches the latest NSE market data from GitHub (`arvinarora-ops/nse-alphadesk/main/market_data.json`) with cache-busting, periodic auto-sync, and tab-focus refresh.

## Live Dashboard Link

Open in any desktop, iPad, or mobile browser:
- https://arvinarora-ops.github.io/nse-fo-research-terminal/

## Data Source

- Primary (read-only): `https://raw.githubusercontent.com/arvinarora-ops/nse-alphadesk/main/market_data.json`
- Fallback (read-only): `https://arvinarora-ops.github.io/nse-alphadesk/market_data.json`
- Configurable inside the dashboard via **GitHub Feed / CSV** (also supports Google Sheets CSV upload/URL and chart/option-chain image attachments).

## Files

- `index.html` — Self-contained browser-ready single-file dashboard bundle.
- `nse_f_o_indices_research_dashboard.tsx` — Updated React/TypeScript source component.
