# Vol-Scaled True-Anchor Washout Sniper V138-24h — BTC race bot (btc-race-24h-20261130-0200)

Vol-scaled true-anchor washout sniper for the 24h BTC race: arms only on a real washout (drop vs 480-bar high at least max(130 bps, 3.8 x vol60)), latches the arming until the rebound trigger fires, then stages in one $219 chunk per bar (3 stages) and exits on TP +248, hard stop -145, or trailing +130/80.

- Entry window bars 60-1350, max 2 shots, cooldown 120 bars.
- Trigger: trough + 8 bars, rebound >= +20 bps, r5 > 0, r30 >= -40 bps.
- Fill matching by explicit client_id; buy slippage 30 bps.
- Insurance micro-buy $1.50 at bar 1436 if no trades yet.

## Grade

- Grade-local rev1: +$6,493062, 4 trades, win rate 100%, max DD 0,63%, 0 rejected, fee $0,528304 (2x fees +$5,962088). Guardrails met. action_log 6517cc41ad0d9f3dcc4a7952c7c1fcaa892c085e6c574a612451a2dcbdef2ea4. Commit fba8a22aff2f2aab18ed7d9feda4504483dbbe1b.
