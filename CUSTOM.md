# Custom Sandbox Notes

## What I changed

I added a real paper-trading sandbox mode on top of Meridian.

Before this change:
- `DRY_RUN=true` only prevented real transactions
- the bot could say what it *would* do
- it did **not** keep a virtual portfolio with cash, open positions, and daily profit tracking

After this change:
- `SANDBOX_MODE=true` gives Meridian a virtual SOL balance
- sandbox deploys open virtual positions
- sandbox closes return virtual cash
- open positions are marked-to-market using live pool data
- the bot stores daily equity snapshots so you can inspect day-by-day PnL

## How it works

Sandbox mode is not random fake data.

It uses:
- live pool state
- live active-bin / price context
- live fee/TVL pool metrics

Then it simulates:
- virtual cash balance
- virtual position value
- estimated fee accrual
- realized and unrealized PnL

The main flow is:
1. Start with `SANDBOX_INITIAL_BALANCE_SOL`
2. When the bot deploys, that amount is deducted from virtual cash
3. While the position is open, Meridian estimates current position value and fees
4. When the bot closes, value + fees are returned to virtual cash
5. Daily equity is recorded into state so you can review daily performance

## Important files

- `config.js`
  Adds sandbox config flags
- `state.js`
  Stores sandbox cash, equity, and daily snapshots
- `tools/wallet.js`
  Returns virtual wallet balances in sandbox mode
- `tools/dlmm.js`
  Simulates deploy / claim / close / open-position valuation
- `cli.js`
  Includes sandbox daily performance in the `performance` command

## How to enable it

Put this in `.env`:

```env
DRY_RUN=true
SANDBOX_MODE=true
SANDBOX_INITIAL_BALANCE_SOL=10

LLM_BASE_URL=http://127.0.0.1:3011/v1
LLM_API_KEY=local
LLM_MODEL=your-agent-slug
RPC_URL=your-solana-rpc
HELIUS_API_KEY=your-helius-key
```

Then run:

```bash
npm run dev
```

## How to check day-by-day PnL

Run:

```bash
node cli.js performance
```

Or use the package script:

```bash
npm run sandbox:performance
```

Look at:

- `sandbox.current_equity_usd`
- `sandbox.current_equity_sol`
- `sandbox.days`

Each item in `sandbox.days` includes:
- `date`
- `equity_usd`
- `equity_sol`
- `cash_sol`
- `open_positions`
- `pnl_usd`
- `pnl_pct`

## Limitation

This is a paper-trading sandbox, but it is still a simulation model.

That means:
- it is much better than plain `DRY_RUN`
- it tracks virtual money and virtual positions
- but it is still not identical to exact real on-chain LP accounting

So it is useful for:
- strategy rehearsal
- behavior testing
- daily performance tracking
- comparing whether the bot logic is making or losing virtual money

It is not perfect for:
- exact fee accounting
- exact slippage / routing / on-chain execution realism

## Helpful sandbox scripts

Reset sandbox data:

```bash
npm run sandbox:reset
```

This clears:
- `state.json`
- `lessons.json`

Check sandbox performance:

```bash
npm run sandbox:performance
```

Typical workflow:

```bash
npm run sandbox:reset
npm run dev
npm run sandbox:performance
```
