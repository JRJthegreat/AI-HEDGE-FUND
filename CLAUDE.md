# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

### Setup
```bash
poetry install
cp .env.example .env  # then fill in API keys
```

### Run the hedge fund (CLI)
```bash
poetry run python src/main.py --ticker AAPL,MSFT,NVDA --show-reasoning
poetry run python src/main.py --ticker AAPL --start-date 2024-01-01 --end-date 2024-03-01 --analysts warren_buffett,michael_burry
```

### Run the backtester
```bash
poetry run python src/backtester.py --ticker AAPL,MSFT --start-date 2024-01-01 --end-date 2024-12-31
```

### Web app
```bash
cd app && ./run.sh
# Backend: FastAPI on port 8000; Frontend: React/Vite on port 5173
```

### Tests
```bash
pytest                              # all tests
pytest tests/test_cache.py          # specific file
pytest tests/backtesting/           # backtesting suite
```

### Formatting & linting
```bash
black .       # 420-char line length (configured in pyproject.toml)
isort .       # alphabetical import sort (black profile)
flake8 .
```

## Architecture

### Data flow
```
CLI/Web input → run_hedge_fund() → LangGraph StateGraph
  → parallel analyst agent nodes (up to 19)
  → risk_manager node (volatility, correlations, position limits)
  → portfolio_manager node (final buy/sell/short/cover/hold decisions)
  → JSON trade decisions
  → (optional) BacktestEngine: iterates daily bars, executes trades, computes metrics
```

### Agent framework (`src/agents/`)
Every agent is a LangGraph node. Each receives `AgentState` and returns analyst signals as `{signal, confidence, reasoning}` per ticker. Agents call `call_llm()` (in `src/utils/llm.py`) with a Pydantic model for structured output. The graph is built dynamically in `src/graph/main.py` based on the analyst list passed at runtime.

`AgentState` (defined in `src/graph/state.py`) carries:
- `messages` — accumulates `BaseMessage` objects (annotated add)
- `data` — tickers, portfolio state, `analyst_signals` dict
- `metadata` — model_name, model_provider, show_reasoning flag

### LLM layer (`src/llm/`, `src/utils/llm.py`)
`call_llm()` wraps all LLM calls with structured Pydantic output, JSON fallback extraction, and up to 3 retries. Supports 14 providers: OpenAI, Anthropic, Groq, Google Gemini, DeepSeek, xAI, Moonshot Kimi, GigaChat, Ollama, Azure OpenAI, OpenRouter. Provider/model is configurable per-run and stored in `AgentState.metadata`.

### Data layer (`src/data/`, `src/tools/api.py`)
Data source is [financialdatasets.ai](https://financialdatasets.ai). `src/tools/api.py` provides `get_prices()`, `get_financial_metrics()`, `search_line_items()`, `get_company_news()`, `get_insider_trades()` — all with transparent SQLite-backed in-memory caching (`src/data/cache.py`) and exponential backoff rate limiting (60s → 150s).

### Backtesting engine (`src/backtesting/`)
`BacktestEngine` in `engine.py` orchestrates daily bar iteration. Components:
- `portfolio.py` — position tracking (long/short, cost basis, realized P&L)
- `trader.py` — order execution logic
- `metrics.py` — Sharpe, Sortino, max drawdown, long/short ratios
- `valuation.py` — mark-to-market daily
- `benchmarks.py` — SPY comparison
- `controller.py` — manages agent state per backtest date

### Web app (`app/`)
FastAPI backend with SQLAlchemy + Alembic migrations (models: flows, flow_runs, api_keys). React/Vite frontend. Backend routes: `/hedge_fund`, `/flows`, `/flow_runs`, `/language_models`, `/health`.

### `v2/`
In-progress quantitative rewrite — separate from main `src/` flow, not yet integrated.

## Key env vars
```
FINANCIAL_DATASETS_API_KEY   # required for market data
OPENAI_API_KEY / ANTHROPIC_API_KEY / GROQ_API_KEY  # at least one LLM provider
```
Use `--ollama` flag to run fully local with no API keys.
