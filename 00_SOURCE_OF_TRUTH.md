# Betting & Gambling Apps — Single Source of Truth

> Synthesized from `01–08` domain notes in this folder. This document is the canonical reference: it deduplicates, reorganizes, and integrates everything across the eight source docs into one navigable handbook.

---

## Table of Contents

1. [Mental Model — The Eight Engines](#1-mental-model--the-eight-engines)
2. [Product Models & Industry Landscape](#2-product-models--industry-landscape)
3. [Business Models & Economics](#3-business-models--economics)
4. [Legal, Regulatory & Market Differences](#4-legal-regulatory--market-differences)
5. [Core Math — Probability, Odds, Margin, EV, Kelly](#5-core-math--probability-odds-margin-ev-kelly)
6. [Market Types & Settlement Rules](#6-market-types--settlement-rules)
7. [Sport-Specific Domain Knowledge](#7-sport-specific-domain-knowledge)
8. [Modeling & Pricing Algorithms](#8-modeling--pricing-algorithms)
9. [Live / In-Play Betting](#9-live--in-play-betting)
10. [Casino, RNG & Crash Games](#10-casino-rng--crash-games)
11. [Pari-Mutuel & Betting Exchanges](#11-pari-mutuel--betting-exchanges)
12. [System Architecture](#12-system-architecture)
13. [Wallet & Ledger Design](#13-wallet--ledger-design)
14. [Bet Lifecycle & Settlement](#14-bet-lifecycle--settlement)
15. [Risk Engine & Trading](#15-risk-engine--trading)
16. [Compliance, KYC, AML, Responsible Gambling](#16-compliance-kyc-aml-responsible-gambling)
17. [Fraud, Abuse & Integrity](#17-fraud-abuse--integrity)
18. [Concurrency, Consistency & Scale](#18-concurrency-consistency--scale)
19. [Data Model & API Surfaces](#19-data-model--api-surfaces)
20. [User Flow Simulations](#20-user-flow-simulations)
21. [Failure Scenarios & Recovery](#21-failure-scenarios--recovery)
22. [Whitepapers, Standards & References](#22-whitepapers-standards--references)
23. [Learning Roadmap & Build Projects](#23-learning-roadmap--build-projects)
24. [Comprehensive Glossary](#24-comprehensive-glossary)

---

## 1. Mental Model — The Eight Engines

A betting app is, fundamentally, eight engines glued together:

1. **Probability engine** — estimates uncertain outcomes
2. **Pricing engine** — converts probability into odds
3. **Margin engine** — adds operator profit (vig / overround)
4. **Risk engine** — controls exposure, limits, and abuse
5. **Wallet engine** — handles money safely (ledger-first)
6. **Compliance engine** — satisfies legal/regulatory obligations
7. **Engagement engine** — bonuses, push, cash-out, rebets
8. **Responsible-gambling engine** — reduces harm and meets statutory duties

Three design decisions are load-bearing across all eight engines:

| Decision | Why |
|---|---|
| **Ledger-first wallet** | Balance is *derived* from immutable ledger entries; never stored as a casual mutable field. |
| **Versioned odds & markets** | Every bet records the exact odds version accepted, preventing odds-change disputes. |
| **Idempotent settlement** | Every settlement and payout is safe to retry without double-paying. |

And one mental checklist for every flow:

1. Is the user allowed to act? (status, KYC, jurisdiction, self-exclusion)
2. Is the market/game currently valid?
3. Is the price/version still valid?
4. Does the user have enough usable balance?
5. Does risk/compliance allow the action?
6. Has money moved using ledger entries?
7. Is the action idempotent?
8. Can the result be audited later?
9. What happens if the same event arrives twice?
10. What happens if an external provider is wrong or late?

---

## 2. Product Models & Industry Landscape

### 2.1 Product categories

| Product | Examples | Core mechanism |
|---|---|---|
| Sportsbook | Football, cricket, tennis, basketball | User bets against odds set by bookmaker |
| Betting exchange | Betfair-style markets | Users bet against each other; platform takes commission |
| Casino / iGaming | Slots, roulette, blackjack, baccarat | RNG-driven or live-dealer games |
| Poker | Texas Hold'em, tournaments | Players compete against each other; platform takes rake |
| Fantasy sports | DFS cricket/football | Users draft teams; payouts driven by real player stats |
| Horse racing / pari-mutuel | Tote, race pools | Bettors bet into a shared pool; payout depends on pool distribution |
| Prediction markets | Event contracts (Yes/No) | Users trade outcomes; sometimes regulated differently |

The unifying principle: **convert uncertainty into a priced market**.

### 2.2 Real-world analogues

| App concept | Real-world equivalent |
|---|---|
| Sportsbook odds | Bookmaker shop |
| Live betting | In-stadium betting with moving prices |
| Casino RNG | Slot machine / roulette wheel |
| Poker rake | Casino poker room fee |
| Horse racing tote | Racecourse pari-mutuel pool |
| Exchange | Stock exchange order book |
| Prediction market | Futures/options on events |
| Bonus offers | Casino comps / free chips |
| VIP program | High-roller casino host |

### 2.3 Skill vs luck

| Activity | Luck | Skill |
|---|---|---|
| Slots | Very high | Very low |
| Roulette | Very high | Very low |
| Blackjack | High | Medium (with basic strategy) |
| Poker | Medium | High over long run |
| Sports betting | Medium/high | High only for sophisticated bettors |
| Horse racing | High | Medium/high for expert handicappers |
| Fantasy sports | Medium | Medium/high |

Even where skill exists, the operator margin means most casual users lose over time.

---

## 3. Business Models & Economics

### 3.1 Revenue sources

| Source | Description |
|---|---|
| Sportsbook margin | Built into odds (vig/overround) |
| Casino house edge | Mathematical edge in games |
| Poker rake | Fee from pots or tournament entries |
| Exchange commission | Percentage of net winnings |
| Pari-mutuel takeout | Cut from betting pools |
| Promotional breakage | Bonuses not fully converted |
| Data/media partnerships | Engagement monetization |

### 3.2 Key business metrics

| Metric | Meaning |
|---|---|
| **Handle** | Total amount wagered |
| **GGR** (Gross Gaming Revenue) | Stakes minus winnings paid |
| **NGR** (Net Gaming Revenue) | GGR minus bonuses, taxes, fees |
| **Hold %** | GGR / handle |
| ARPU | Average revenue per user |
| CAC | Customer acquisition cost |
| LTV | Lifetime value |
| Churn | Users who stop betting |
| Bonus conversion | Deposits/users generated by offers |
| Risk-adjusted margin | Margin after sharp bettors and hedging |

**Example:**

| Metric | Amount |
|---|---|
| Total wagers (handle) | ₹10 crore |
| Winnings paid | ₹9.3 crore |
| GGR | ₹70 lakh |
| Hold % | 7% |

### 3.3 Bonus strategy

Bonuses are not gifts — they are acquisition/retention levers.

Common offer types: signup bonus, free bet, deposit match, cashback, odds boost, loss rebate, referral bonus, VIP rewards.

Typical conditions on a "₹1,000 free bet":
- Deposit required first
- Wager at minimum odds (e.g., ≥1.50)
- Winnings only — stake not returned
- Withdrawal only after turnover/wagering requirements met

---

## 4. Legal, Regulatory & Market Differences

### 4.1 The core distinction

| | Legal market | Illegal / grey market |
|---|---|---|
| License | Approved by gambling regulator | Avoided or offshore |
| KYC | Identity + age verification required | Often minimal or fake |
| Geolocation | Blocks users outside permitted regions | Usually none |
| Payments | Licensed processors, banks, approved gateways | Crypto, agents, mule accounts, masking |
| Tax | Pays gambling duty / gaming tax | Often avoided |
| Responsible gambling | Limits, self-exclusion, monitoring | Absent, cosmetic, or not honored |
| Game fairness | RNG certified, periodic audits | Often unverifiable |
| AML | Required transaction monitoring + SARs | Limited or none |
| Dispute path | Regulator / ombudsman | Platform support only |
| Advertising | Rule-bound | Aggressive, influencer-led, often misleading |

**Gambling law is jurisdictional — based on *where the user is*, not where the company is incorporated.** A "Licensed in Curaçao" badge does not make an app legal in India, the UAE, or a U.S. state that has not authorized that operator.

### 4.2 Illegal / grey-market app types

| Type | Meaning |
|---|---|
| Offshore operator | Licensed elsewhere but not in user's jurisdiction |
| Unlicensed black-market app | No valid license anywhere |
| Crypto gambling site | Uses crypto to bypass banking + ID checks |
| Social casino / sweepstakes | Virtual coins / prize loophole structures |
| Underground bookmaker app | Agent-based betting via WhatsApp/Telegram |

### 4.3 Same app, different legality

A U.S. sports-betting app may be legal in New Jersey, illegal in Utah, and grey in a third country — which is why legal operators enforce geolocation server-side and may permit browsing but block real-money wagering when the user is out of jurisdiction.

### 4.4 Enforcement levers

- Regulator-side: fines, license suspension/revocation, forced refunds, audits, ad blocks, executive penalties.
- State-side (against illegal): website blocks, app-store takedowns, payment-channel freezes, prosecuting local agents, pressuring affiliates and influencers.

Enforcement is harder when operators are offshore, anonymous, crypto-based, or domain-hopping.

### 4.5 Named regulators / standards

- **UK Gambling Commission (UKGC)** — licensing, AML, advertising, RTS technical standards.
- **UKGC RTS 7** — generation of random outcomes; outcomes must be "acceptably random"; adaptive compensated game behavior is prohibited.
- **GLI-19** — widely adopted technical standard for interactive gaming systems.
- **American Gaming Association** — publishes the U.S. responsible-gaming statutory tracker (38 states + D.C. with commercial casinos, sports betting, or iGaming as of Jan 31, 2025).
- **International Association of Gaming Regulators (IAGR)** — regulated online markets aim to reduce harm via licensing, monitoring, consumer protection.
- **National Council on Problem Gambling (NCPG)** — has warned that online sports betting carries especially elevated problem-gambling risk vs. gambling overall.

---

## 5. Core Math — Probability, Odds, Margin, EV, Kelly

### 5.1 Odds formats

| Format | Region | Example | Meaning |
|---|---|---|---|
| Decimal | Europe / India / global | 2.50 | ₹100 returns ₹250 total |
| Fractional | UK racing | 5/2 | ₹100 profit = ₹250 |
| American | US | +150 / -200 | +150 wins $150 on $100; -200 needs $200 to win $100 |

Decimal odds are preferred for product/algorithm design.

### 5.2 Foundational formulas

```
Implied probability      = 1 / decimal odds
Fair odds                = 1 / true probability
Operator margin (vig)    = sum(implied probabilities of all selections) - 1
Liability (per bet)      = stake × (odds - 1)
Potential payout         = stake × odds
Profit if win            = stake × (odds - 1)
```

### 5.3 Margin worked example

| Outcome | Decimal odds | Implied prob |
|---|---|---|
| India wins | 1.80 | 55.56% |
| Australia wins | 2.10 | 47.62% |
| **Total** | — | **103.18%** |

The extra 3.18% is the **overround** — the bookmaker's theoretical margin.

### 5.4 Expected value (EV)

For the user:
```
EV = (P(win) × profit_if_win) − (P(lose) × stake_if_lose)
```

**Example.** Fair coin paid at 1.90 instead of 2.00:
```
EV = 0.5 × 90 − 0.5 × 100 = −₹5 per ₹100
```
User loses ₹5 per ₹100 on average; operator EV is +₹5.

After operator margin, most users face negative EV. Only bettors with superior models — and tolerated stake sizes — can be long-run positive.

### 5.5 Kelly criterion

Optimal bankroll fraction for a positive-EV bet:
```
f* = (b × p − q) / b

  f* = fraction of bankroll to bet
  b  = net decimal odds received (decimal odds − 1)
  p  = true win probability
  q  = 1 − p
```

Source: John Kelly's 1956 Bell Labs paper, connected to information theory. Full Kelly is volatile in practice; sharp bettors typically use **fractional Kelly** (¼ or ½ Kelly).

### 5.6 Must-know foundational concepts

Probability • Expected value • Variance • House edge • Implied probability • Overround / vig / juice • Risk of ruin • Combinatorics (for parlays / exotics) • Poisson, binomial, normal distributions • Markov chains • Monte Carlo simulation • Bayesian updating.

---

## 6. Market Types & Settlement Rules

### 6.1 Common market types

| Market | Description |
|---|---|
| Moneyline / Match winner | Who wins outright |
| 1X2 | Football: home / draw / away |
| Draw no bet | Stake refunded on draw |
| Double chance | Covers two of three outcomes |
| Handicap / Spread | Artificial advantage applied to a side |
| Asian handicap | Handicap producing half-win / half-loss / void outcomes |
| Over / Under (Totals) | Total goals/runs/points above or below a line |
| Correct score | Exact final score |
| Both teams to score | Football BTTS |
| Player prop | Player-specific stat |
| Outright / Futures | Tournament/league winner |
| Parlay / Accumulator | Multiple selections combined; all must win |
| System bet | Subset combinations of multiple picks |
| Each-way | Racing: part win, part place |
| Exotic bets | Exacta, trifecta, superfecta |

### 6.2 Settlement outcomes

| Outcome | Meaning |
|---|---|
| Won | Bet outcome succeeded |
| Lost | Bet outcome failed |
| Void | Stake returned (market cancelled, odds change, etc.) |
| Push / Tie | No win / no loss; stake returned (whole-number lines, etc.) |
| Half-won | Part of stake wins, part refunded (Asian handicap) |
| Half-lost | Part of stake loses, part refunded |
| Dead heat | Shared winning outcome (racing) — payout adjusted |
| Cashed out | User exited bet before result |
| Abandoned event | Event cancelled / interrupted |
| Resettled | Settled again due to correction or dispute |

**Examples**

- Over/Under 2.5 with final 2-1 → total 3 → Over wins.
- Over/Under 3.0 with final 2-1 → total 3 = line → **push / void**, stake returned.
- Cricket India −20.5 with India winning by 21 → bet wins; by 20 → bet loses.

---

## 7. Sport-Specific Domain Knowledge

### 7.1 Cricket
- Markets: match winner, toss, innings runs, player runs/wickets, over-by-over.
- Critical rules: rain rules (DLS method), abandoned / no result, super-over rules.
- Modeling: run-rate models, wicket state, venue effects, player form.
- Suspension triggers: wicket, six, rain delay, DRS review.

### 7.2 Football / soccer
- Markets: 1X2, Asian handicap, O/U goals, BTTS, correct score, first goalscorer, cards.
- Critical rules: 90 minutes vs extra time, VAR reviews, red cards.
- Modeling: Poisson goals, bivariate Poisson / Dixon-Coles, xG (expected goals), Elo.
- Suspension triggers: goal, penalty, red card, VAR.

### 7.3 Tennis
- Markets: match winner, set winner, game winner, point-by-point.
- Critical rules: retirement / walkover handling, tie-breaks, best-of-3 vs best-of-5.
- Modeling: point-by-point Markov chains.
- Suspension triggers: point in progress, medical timeout.

### 7.4 Basketball
- Markets: moneyline, spread, totals, props.
- Modeling: possession-based models.
- Suspension triggers: final seconds, foul reviews.

### 7.5 Horse racing
- Markets: win / place / show; exotic (exacta, trifecta, superfecta); each-way.
- Critical rules: non-runners, **Rule 4** deductions (payouts adjusted after a withdrawal), dead heat.
- Modeling: speed ratings, track bias, jockey/trainer stats, gradient-boosted models.
- Late money can materially move the dividend in pari-mutuel pools.

### 7.6 Esports
- Modeling: team Elo, map stats, patch / version impacts.

---

## 8. Modeling & Pricing Algorithms

### 8.1 Probability model families

| Family | Use case |
|---|---|
| Poisson | Football/soccer goal models |
| Bivariate Poisson / Dixon-Coles | Football scorelines (correlated low scores) |
| Elo / Glicko | Tennis, esports, ranking systems |
| Logistic regression | Binary outcome markets |
| Gradient boosting / random forests | Horse racing, sports, fantasy |
| Neural networks | Large-scale sports prediction, personalization |
| Bayesian models | Dynamic updates (injuries, lineups, live state) |
| Markov chains | Tennis points, basketball possessions, cricket states |
| Monte Carlo simulation | Complex match/race outcomes via thousands of iterations |

**Poisson example.** If Team A's expected goals = 1.6 and Team B's = 1.1, the model gives probabilities for every scoreline (0-0, 1-0, 1-1, 2-1, …) and from those derives match-winner, O/U, BTTS, and correct-score odds.

**Elo example.** Stronger team beats weaker team → small rating gain. Weaker team upsets stronger → large rating gain. Used widely in chess, tennis, esports, and football power ratings.

### 8.2 Pricing pipeline

```
Raw probability model
  → Fair odds  (= 1 / probability)
  → Add margin (overround)
  → Adjust for exposure / book balance
  → Adjust for sharp money / market signal
  → Publish final odds (versioned)
```

**Worked example.** India true probability = 55% → fair odds 1.82 → after margin 1.76 → heavy money on India → trim to 1.70 to make Australia more attractive.

### 8.3 Margin-setting techniques

- Probability normalization
- Margin allocation across selections
- Shin method (adjusts for insider trading)
- Power method
- Favourite-longshot bias correction
- Market-implied probability extraction
- No-arbitrage consistency checks

### 8.4 User segmentation

| Segment | Typical behavior |
|---|---|
| Casual / recreational | Small stakes, popular teams |
| Bonus hunter | Exploits promotions |
| Sharp / professional | Finds mispriced odds; high CLV |
| VIP / high roller | Large stakes |
| At-risk / problem | Chasing losses, frequent deposits, erratic play |

Features used: bet frequency, stake size, deposit pattern, loss-chasing, market/odds selection, withdrawal pattern, bonus usage, device/IP/payment graph. Outputs feed risk, marketing, fraud, and responsible-gambling systems.

---

## 9. Live / In-Play Betting

### 9.1 Why live is harder
- Real-time data feeds, fast recalculation, market suspension around dangerous events, bet-delay logic, fraud/latency protection.
- Conceptually closer to **market making** than to a static price list.

### 9.2 Live odds pipeline

```
Feed event
 → Update match state
 → Recalculate probability (Markov / Bayesian / survival / Monte Carlo)
 → Re-add margin
 → Risk engine adjusts for exposure
 → Market version increments
 → Push to clients (WebSocket / SSE)
```

### 9.3 Suspension triggers

| Sport | Trigger |
|---|---|
| Football | Goal, penalty, red card, VAR |
| Cricket | Wicket, six, rain delay, DRS review |
| Tennis | Point in progress, medical timeout |
| Basketball | Final seconds, foul review |
| Racing | Race off, photo finish, inquiry |

### 9.4 Live risks
- **Stale odds** — odds no longer reflect current state.
- **Latency abuse** — bettors exploit delay between real event and app.
- **Courtsiding** — physical presence at venue, faster info.
- **Feed delay / correction** — provider lag or after-the-fact correction.
- **Trader override** — manual operator intervention.

### 9.5 Bet-acceptance strategies for odds change

| Strategy | Behavior |
|---|---|
| Reject and re-quote | User must accept new odds |
| Accept if odds improved | Auto-accept when user gets a better price |
| Accept within tolerance | Accept small drift (e.g., ≤1%) |
| Live bet delay | 2–8s acceptance delay during in-play |

**Critical rule:** versioned odds + market suspension prevent accepting bets on stale information.

---

## 10. Casino, RNG & Crash Games

### 10.1 Game types
- **RNG games** — slots, roulette, dice, crash, virtual cards, virtual sports.
- **Live dealer** — real dealer + video stream + optical recognition (live blackjack/roulette/baccarat).

### 10.2 Core math
| Term | Meaning |
|---|---|
| RTP | Theoretical long-term return to player |
| House edge | 100% − RTP |
| Volatility | Result swing profile |
| Hit frequency | How often any win occurs |
| Max win | Maximum possible payout |
| Paytable | Outcome-to-payout mapping |
| RNG seed/state | Underlying randomness mechanism |
| Certification | Lab verification of fairness/security |

Example: slot RTP = 96% → house edge = 4%. RTP is a long-run average across millions of plays, not a per-user guarantee.

### 10.3 Slot anatomy
5 reels × 3 rows × 20 paylines; wild + scatter symbols; free spins; bonus rounds.

### 10.4 Crash-game algorithm

1. Generate random seed.
2. Combine server seed + client seed + nonce.
3. Produce a crash multiplier.
4. Multiplier rises; user must cash out before crash.
5. If game crashes first → user loses.

"Provably fair" schemes commit to the server seed before the round and reveal afterward — but they only prove the randomness mechanism, not operator license, solvency, or legality.

### 10.5 Regulatory anchors
- UKGC RTS 7 — random outcome generation.
- GLI-19 — interactive gaming systems standard.
- eGaming labs / eCOGRA — certification ecosystems.

---

## 11. Pari-Mutuel & Betting Exchanges

### 11.1 Pari-mutuel (horse racing tote)

All bettors contribute to a shared pool; the operator takes a **takeout**; remaining pool is distributed among winners.

```
Total pool        = ₹10,00,000
Takeout (15%)     = ₹1,50,000
Payout pool       = ₹8,50,000
Bet on winner     = ₹2,00,000
Payout multiplier = 8,50,000 / 2,00,000 = 4.25
₹100 winning bet → ₹425
```

**Fixed-odds vs pari-mutuel**

| Aspect | Fixed-odds | Pari-mutuel |
|---|---|---|
| Odds timing | Known at bet time | Final after pool closes |
| Counterparty risk | Bookmaker | Mostly absent (operator takes commission) |
| Price setting | Bookmaker model | Emerges from pool |
| Prevalence | Sports | Horse racing |

### 11.2 Betting exchange

Users back / lay against each other; platform charges commission.

| Aspect | Sportsbook | Exchange |
|---|---|---|
| Counterparty | Operator | Other users |
| Odds setting | Operator | Market participants |
| Revenue | Margin | Commission |
| Outcome risk | High for operator | Low |

Algorithms: back/lay matching, order book, market depth, commission, exposure netting, liquidity management, market suspension, settlement.

### 11.3 Prediction markets

Outcomes trade as contracts ("Will Team A win?" trades at ₹0.62 → implied 62%). Legally distinct from gambling in some jurisdictions; recent U.S. debates have involved sports leagues, prediction-market operators, the CFTC, and state sports-betting regulators.

---

## 12. System Architecture

### 12.1 High-level diagram

```
                        Mobile / Web
                              │
                       API Gateway
                              │
       ┌──────────────────────┼──────────────────────┐
       │                      │                      │
  Auth / User              Betting                Wallet
  KYC / AML                Odds                    Ledger
  Risk                     Settlement              Payment
       │                      │                      │
       └──────────┬───────────┴────────┬─────────────┘
                  │                    │
        Message Broker            Databases
        (Kafka / PubSub)          (SQL + Redis + Object store)
                  │
        Data Warehouse / Analytics
```

### 12.2 Service catalog

| Service | Role |
|---|---|
| API Gateway | Single entry point, auth, rate limiting |
| Auth / User | Signup, login, MFA, sessions, account state |
| KYC / AML | Identity + age + sanctions + PEP + SAR |
| Wallet | Balances and money movement |
| Ledger | Immutable accounting records |
| Odds | Creates / publishes / versions odds |
| Bet Placement | Accepts / rejects bet requests |
| Risk Engine | Exposure, limits, fraud, user risk |
| Settlement | Settles bets after results |
| Sports Data | Ingests fixtures, scores, results |
| Payment | Deposits / withdrawals / processor integration |
| Promotion | Bonuses, free bets, wagering rules |
| Responsible Gambling | Limits, exclusions, harm detection |
| Notification | Emails, push, SMS, in-app |
| Admin / Trading console | Internal tooling |
| Audit | Records for compliance and disputes |

### 12.3 User account states

`PENDING_KYC` • `ACTIVE` • `SUSPENDED` • `SELF_EXCLUDED` • `BLOCKED` • `CLOSED`

To place a real-money bet, the user must simultaneously be: `ACTIVE`, KYC passed, age verified, in allowed jurisdiction, wallet funded, not self-excluded, and within betting limits.

### 12.4 MVP vs production

| MVP | Production |
|---|---|
| Signup + KYC stub | Full KYC / AML |
| Manual deposits | Payment integrations |
| Pre-match odds | Live odds feeds |
| Manual settlement | Automated settlement |
| Basic admin panel | Trader console |
| — | Risk engine, RG engine, fraud, regulator reporting, multi-region |

---

## 13. Wallet & Ledger Design

### 13.1 Principles

- **Never store balance as a single mutable number.** Balance is derived from an immutable, append-only ledger.
- **Double-entry accounting** — every movement has matching debit/credit.
- **Idempotency keys** on every money-moving operation (deposit, bet, payout, withdrawal).
- **Strong consistency** — money flows must use ACID transactions, not eventual consistency.
- **Never allow negative cash balance** unless credit betting is explicitly modeled.

### 13.2 Balance buckets

| Bucket | Meaning |
|---|---|
| Cash balance | Real deposited / withdrawable funds |
| Bonus balance | Promotional funds with restrictions |
| Locked stake | Reserved for open bets |
| Withdrawable balance | Amount user can actually withdraw |
| Non-withdrawable bonus | Restricted promotional funds |

### 13.3 Canonical ledger movements

| Event | Debit | Credit |
|---|---|---|
| Deposit | Payment-processor receivable | User cash |
| Bet placed | User cash | Locked stake |
| Bet won | Locked stake | User cash (stake) |
| Bet won (profit) | Operator liability | User cash (profit) |
| Bet lost | Locked stake | Operator revenue |
| Void / refund | Locked stake | User cash |
| Withdrawal | User cash | Payment-processor payable |
| Bonus granted | Bonus liability | User bonus balance |

### 13.4 Ledger schema (sketch)

```sql
ledger_entries (
  id,
  user_id,
  transaction_id,
  entry_type,
  account_type,
  amount,
  currency,
  debit_credit,
  reference_type,   -- BET | DEPOSIT | WITHDRAWAL | …
  reference_id,
  created_at
)
```

### 13.5 Bonus mechanics

- **Deposit match** — operator matches part of deposit.
- **Free bet** — stake may not be returned (winnings-only).
- **Wagering / turnover requirement** — must bet `N × bonus` before withdrawal.
- **Minimum-odds condition** — only bets ≥ X count toward turnover.
- **Bonus expiry** — time window.
- **Restricted markets** — exclusions from qualifying turnover.

---

## 14. Bet Lifecycle & Settlement

### 14.1 Bet state machine

```
PENDING_ACCEPTANCE
  → ACCEPTED (or REJECTED)
  → OPEN
  → SETTLEMENT_PENDING
  → WON | LOST | VOID | HALF_WON | HALF_LOST | CASHED_OUT
  → SETTLED
```

Append-only `bet_events` log entries: `BET_CREATED`, `BET_ACCEPTED`, `STAKE_LOCKED`, `BET_SETTLEMENT_STARTED`, `BET_WON`, `PAYOUT_CREDITED`, `BET_SETTLED`.

### 14.2 Bet placement validation checklist

1. User `ACTIVE` and not self-excluded.
2. KYC complete; jurisdiction allowed.
3. Stake within user limits.
4. Market `OPEN` and odds version current.
5. Odds drift within tolerance.
6. Wallet has sufficient available balance.
7. Risk engine approves.

### 14.3 Bet request

```json
{
  "user_id": "u123",
  "market_id": "winner_123",
  "selection_id": "india",
  "odds": 1.85,
  "odds_version": 84,
  "stake": 1000,
  "currency": "INR",
  "idempotency_key": "user123-betslip456"
}
```

### 14.4 Settlement flow

```
Sports Data Service receives official result
  → Settlement Service finds affected markets
  → Determines winning selections
  → Locates open bets
  → Calculates payouts
  → Updates bet state (idempotent)
  → Credits wallet (idempotent)
  → Emits notifications + audit events
```

**Settlement requirements:**
- Idempotent (safe to retry).
- Auditable (full trace including odds version + result source).
- Reversible through *adjustment entries* (never delete history).
- Based on a trusted, official result source.
- Protected from duplicate processing via unique settlement keys.

### 14.5 Payout ledger examples (₹1,000 @ 1.85)

| Outcome | Debit → Credit |
|---|---|
| Won | Locked stake → User cash (₹1,000) **and** Operator liability → User cash (₹850) |
| Lost | Locked stake → Operator revenue (₹1,000) |
| Void | Locked stake → User cash (₹1,000) |

### 14.6 Result corrections after settlement

1. Original result settled, payouts credited.
2. Correction event received.
3. Settlement Service flags market `REVIEW_REQUIRED`.
4. Trader/admin confirms.
5. Reversal ledger entries created (no deletion).
6. Bets resettled.
7. Audit log records reason.

---

## 15. Risk Engine & Trading

### 15.1 Responsibilities

- Accept / reject each bet.
- Set maximum stake / payout / liability.
- Adjust odds in response to flow.
- Limit / restrict suspicious users.
- Trigger market suspension.
- Recommend hedging or laying off elsewhere.

### 15.2 Liability worked example

```
Stake          = ₹5,00,000
Decimal odds   = 1.85
Profit liability = stake × (odds − 1) = ₹4,25,000
```

If existing India liability = ₹50,00,000 and market max = ₹55,00,000, accepting this bet brings total to ₹54,25,000 → approved. A ₹10,00,000 stake would push liability to ₹58,50,000 → reject or partially approve:

```
Remaining allowed liability = ₹5,00,000
Max allowed stake           = 5,00,000 / 0.85 = ₹5,88,235
```

```json
{
  "decision": "PARTIAL_APPROVAL",
  "max_allowed_stake": 588235,
  "reason": "MARKET_LIABILITY_LIMIT"
}
```

### 15.3 Bookmaking levers

| Term | Meaning |
|---|---|
| Book / balanced book | Operator's position across outcomes |
| Liability | Maximum payout obligation |
| Exposure | Total amount at risk |
| Sharp money | Bets from skilled bettors / syndicates |
| Public money | Bets from casual users |
| Line movement | Odds change over time |
| Closing line | Final odds before kick-off |
| Steam move | Sharp, market-wide odds shift |
| Hedging | Offsetting position elsewhere |
| Layoff betting | Hedging with another bookmaker / exchange |
| Closing Line Value (CLV) | Did the user beat the closing line? Detects sharp users |

### 15.4 Integrity monitoring

Sportradar-style systems aggregate odds and betting signals across hundreds of bookmakers to detect abnormal market behavior and possible match fixing.

---

## 16. Compliance, KYC, AML, Responsible Gambling

### 16.1 Compliance controls

| Control | Purpose |
|---|---|
| KYC | Identity + age verification |
| KYB | Business verification |
| AML | Suspicious-activity detection, SARs |
| CDD / EDD | Standard / enhanced due diligence |
| PEP screening | Politically exposed persons |
| Sanctions screening | Restricted lists (OFAC, UN, EU) |
| Geolocation | Enforce jurisdictional legality |
| Source-of-funds checks | High-value users |
| Audit logs | Regulator / dispute evidence |
| Tax reporting | Operator and sometimes user obligations |

### 16.2 Responsible-gambling tooling

- Deposit limits (daily / weekly / monthly)
- Loss limits
- Stake limits
- Session time limits + reality checks
- Cooling-off periods
- Self-exclusion
- Account history visibility
- Problem-gambling resources

### 16.3 Risk signals → intervention

| Signal | Possible action |
|---|---|
| Rapid deposit frequency | Warning, deposit block |
| Escalating stake size | Cap stakes, contact user |
| Loss chasing | Force timeout |
| Long / late-night sessions | Reality check, session cap |
| Failed deposits | Friction + cooling-off |
| Frequent limit increases | Cooling-off before increase takes effect |
| Cancelled withdrawals | Flag for RG review |

**Limit increases require a cooling-off period; limit decreases apply immediately.** This prevents impulsive limit raises.

### 16.4 Account-block reasons

KYC pending/failed • underage • outside allowed location • self-excluded • daily limit exceeded • AML review pending • fraud flag.

---

## 17. Fraud, Abuse & Integrity

### 17.1 Common abuse types

| Abuse | Meaning |
|---|---|
| Multi-accounting | Same person, many accounts |
| Bonus abuse | Exploiting promotions |
| Arbitrage betting | Betting all outcomes across books |
| Matched betting | Using bonuses to lock low-risk profit |
| Courtsiding | Exploiting in-venue info latency |
| Chip dumping | Poker collusion / money transfer |
| Match fixing | Insider manipulation of real outcome |
| Payment fraud | Chargebacks, stolen cards |
| Account takeover (ATO) | Fraudster controls user account |
| Money laundering | Funds moved through betting activity |
| Collusion / syndicates | Coordinated group betting |
| Botting | Automated betting activity |

### 17.2 Detection levers

- Device fingerprinting
- IP clustering & graph analysis
- Payment / mule-account linkage
- Anomaly detection on behavior
- Risk scoring (fraud / AML / RG composite)
- Integrity monitoring on market movement
- Latency / timing analysis (catches courtsiding)

### 17.3 Admin-side security

Admin tooling has elevated risk because traders/admins can change odds, settle markets, and approve withdrawals. Treat with: MFA, RBAC, least privilege, full audit logging, action approvals for high-impact ops.

---

## 18. Concurrency, Consistency & Scale

### 18.1 Consistency by subsystem

| Subsystem | Consistency |
|---|---|
| Wallet / ledger | **Strong** |
| Bet placement | **Strong** |
| Odds display | Eventual OK |
| Live score display | Eventual OK |
| Analytics | Eventual OK |
| Notifications | Eventual OK |
| Compliance logs | Append-only, durable |

**Cache may show odds, but bet acceptance must validate against source-of-truth state.**

### 18.2 Concurrency problems and solutions

| Problem | Solution |
|---|---|
| Duplicate bet from retried tap | Idempotency key + unique constraint |
| Odds changed mid-placement | Odds-version check, reject / re-quote |
| Balance changes during placement | DB transaction + row-level wallet lock |
| Settlement event processed twice | Settlement idempotency key + state-machine guard |
| Live event feed correction | Correction event → review → reversal ledger entries |

### 18.3 Patterns

Microservices • event-driven architecture • outbox pattern • saga pattern • CQRS • event sourcing • idempotent consumers • at-least-once delivery with idempotency = exactly-once effect • retries with backoff • circuit breakers • dead-letter queues • backpressure.

### 18.4 Scaling levers

**Read-heavy odds traffic** — CDN for static, Redis for hot odds, WebSocket fanout, Kafka topics per sport/event, partition by sport / event / market.

**Write-heavy bet traffic** — shard by user ID or event ID; strong DB transactions; separate write path from odds read path; queues for async analytics; per-user rate limits.

**Major-event spike** — pre-warm cache, scale WebSocket gateways, partition hot markets, increase feed processing capacity, limit expensive synchronous checks, degrade non-critical features gracefully.

**Bet critical path (must be short & fast):**
```
Auth check → User status → Market status → Odds version → Risk → Wallet lock → Bet create
```
Everything else is async.

### 18.5 Recommended tech stack

| Layer | Choice |
|---|---|
| Backend | Java/Spring Boot, Go, or Node.js/NestJS |
| Database | PostgreSQL (strong for wallet/bet/settlement) |
| Cache | Redis |
| Broker | Kafka or RabbitMQ |
| Realtime | WebSockets / SSE |
| Frontend | React / Next.js |
| Mobile | React Native / Flutter |
| Infra | Docker, Kubernetes |
| Observability | Prometheus, Grafana, OpenTelemetry |
| Data warehouse | ClickHouse / BigQuery / Snowflake |

---

## 19. Data Model & API Surfaces

### 19.1 Core entities

`users` • `wallets` • `ledger_entries` • `payment_transactions` • `withdrawal_requests` • `events` • `markets` • `selections` • `odds_versions` • `bets` • `bet_events` • `settlements` • `risk_decisions` • `responsible_gambling_limits` • `audit_logs`.

### 19.2 Selected table sketches

```sql
events (
  id, sport, league, home_team, away_team,
  start_time, status, provider_event_id
)

markets (
  id, event_id, market_type,
  status, version, created_at, updated_at
)

selections (
  id, market_id, name,
  odds, probability, status, version
)

bets (
  id, user_id, market_id, selection_id,
  stake, odds, odds_version, potential_payout,
  status, placed_at, settled_at
)

responsible_gambling_limits (
  user_id,
  daily_deposit_limit, weekly_deposit_limit, monthly_deposit_limit,
  daily_loss_limit, session_time_limit,
  self_excluded_until
)
```

### 19.3 Sample market object

```json
{
  "event_id": "match_123",
  "market_id": "winner_123",
  "market_type": "MATCH_WINNER",
  "status": "OPEN",
  "selections": [
    { "selection_id": "india",     "odds": 1.85, "probability": 0.52 },
    { "selection_id": "australia", "odds": 2.05, "probability": 0.45 }
  ],
  "version": 84
}
```

### 19.4 API surfaces (representative)

```
GET  /sports/{sport}/events
GET  /events/{event_id}/markets
POST /bets                       # body includes odds_version + idempotency_key
GET  /wallet
POST /wallet/deposit
POST /wallet/withdraw
```

### 19.5 Bet placement response

```json
{
  "bet_id": "b789",
  "status": "ACCEPTED",
  "stake": 1000,
  "odds": 1.85,
  "potential_payout": 1850
}
```

---

## 20. User Flow Simulations

Concrete walkthroughs that show how the system behaves end-to-end. All numbers verbatim from the source notes.

### 20.1 Fixed-odds match winner (happy path)

Event: India vs Australia. India odds 1.85; user stakes ₹1,000.

1. App shows India 1.85.
2. User taps Place Bet.
3. System validates KYC, wallet, limits, market status.
4. Wallet locks ₹1,000.
5. Bet `ACCEPTED`.
6. India wins → bet `WON`.
7. Wallet credits ₹1,850.

Wallet: ₹5,000 → ₹4,000 (locked ₹1,000) → ₹5,850.

### 20.2 Losing bet (Australia wins)

Same setup, Australia wins. Locked stake moves to operator revenue. User balance: ₹5,000 → ₹4,000.

### 20.3 Odds changed mid-placement

Request carries `odds: 1.85, odds_version: 84` but current is `1.75, version 85`.

| Strategy | Behavior |
|---|---|
| Reject & re-quote | "Odds changed from 1.85 to 1.75" |
| Accept if improved | New odds 1.90 → accept at 1.90 |
| Accept within 1% tolerance | New 1.84 vs requested 1.85 → accept |

### 20.4 Insufficient balance

User stakes ₹2,000 with only ₹1,200 cash → rejected; **no stake locked, no accepted bet**.

### 20.5 Market suspended (VAR penalty review)

Arsenal vs Chelsea. VAR review → market `SUSPENDED`. Bet rejected with `MARKET_SUSPENDED`. Critical to prevent latency-arb on goals/wickets/red cards.

### 20.6 Over/Under

Barca vs Real Madrid, O/U 2.5.

| Final | Total | Result |
|---|---|---|
| 2-1 | 3 | Over wins |
| 1-1 | 2 | Over loses |
| 3-0 | 3 | Over wins |
| 0-0 | 0 | Over loses |

On the whole-number line `Over 3.0`, final 3-0 → **push / void**, stake returned.

### 20.7 Cricket handicap (India −20.5 @ 1.90, ₹1,000)

| Result | Outcome |
|---|---|
| India by 35 | Win |
| India by 21 | Win |
| India by 20 | Loss |
| India loses | Loss |

Win pays ₹1,900.

### 20.8 Asian handicap −0.25 (Team A −0.25 @ 2.00, ₹1,000)

Stake splits ₹500 on A 0 and ₹500 on A −0.5.

| Match result | Outcome |
|---|---|
| A wins | Both parts win → ₹2,000 payout, +₹1,000 |
| Draw | A 0 void → ₹500 back; A −0.5 lost → ₹500 down. Net **half-loss** = −₹500 |

### 20.9 Parlay / accumulator

3 legs: India 1.80 + Arsenal 2.00 + Nadal 1.50 = combined 5.40. ₹1,000 stake → potential ₹5,400.

- All win → user receives ₹5,400.
- Any leg loses → entire parlay lost.
- One leg void (match abandoned) → leg removed: 2.00 × 1.50 = 3.00 → payout ₹3,000.

### 20.10 Cash-out

Bet ₹1,000 on India @ 2.00 (potential ₹2,000). India dominating; live India odds = 1.20. Cash-out offer ≈ 2000 / 1.20 = ₹1,666.67; operator offers ₹1,600.

If user accepts → bet `CASHED_OUT`, wallet credits ₹1,600, final result no longer matters.

Cash-out offers must be **versioned** (offer version 44 vs current 45) so stale offers are rejected.

### 20.11 Live betting rejection

User views live football at 20' with score 1-0, odds version 105. Before bet reaches backend, a goal occurs → version 106, market `SUSPENDED`. Bet rejected with `ODDS_CHANGED_OR_MARKET_SUSPENDED`.

### 20.12 Risk-engine rejection (large stake)

(Full math in §15.2.) User requesting ₹10,00,000 stake gets `PARTIAL_APPROVAL` with `max_allowed_stake: 5,88,235` so total liability stays under the ₹55 lakh market cap.

### 20.13 Duplicate bet request

User taps twice; identical requests reach backend. Idempotency key `user123-betslip456` ensures the second request returns the original bet without locking a second stake:

```json
{ "status": "ACCEPTED", "bet_id": "bet_789", "duplicate": true }
```

### 20.14 Deposit happy path

User deposits ₹2,000.
1. Payment Service creates payment order.
2. User pays.
3. Provider sends signed `SUCCESS` webhook.
4. Wallet Service credits user.
5. Ledger records deposit (`payment_processor → user_cash`, ₹2,000).
Balance ₹1,000 → ₹3,000.

### 20.15 Duplicate payment webhook

Same `payment_id` arrives twice. First processes; second is matched against the stored `payment_id` and returns `IGNORED / DUPLICATE_WEBHOOK`. **Payment ID is the idempotency key.**

### 20.16 Payment success but wallet credit fails

Payment marked `SUCCESS`. Wallet credit fails → event goes to retry queue → wallet credits eventually → reconciliation job confirms. The payment event must never be lost.

### 20.17 Withdrawal happy path

User has ₹10,000 withdrawable; requests ₹5,000.
1. KYC, AML, bonus-restriction, balance checks.
2. Lock ₹5,000 as pending withdrawal.
3. Send payout request.
4. Provider confirms.
5. Ledger finalizes.

### 20.18 Withdrawal AML review

User deposits ₹1,00,000, places one tiny low-risk bet, then withdraws → AML triggers `PENDING_REVIEW`. Funds locked until compliance signs off.

### 20.19 Bonus flow

Deposit ₹1,000 → ₹1,000 bonus. Wagering = 5× bonus = ₹5,000; min odds 1.50.

| Bet | Stake | Odds | Counts? |
|---|---|---|---|
| 1 | ₹1,000 | 1.80 | Yes |
| 2 | ₹2,000 | 1.40 | No (odds < 1.50) |
| 3 | ₹2,000 | 1.70 | Yes |

Qualifying turnover so far = ₹3,000; remaining = ₹2,000. Withdrawing before turnover is met → `BONUS_WAGERING_REQUIREMENT_NOT_MET`.

### 20.20 Responsible-gambling block

Daily deposit limit ₹5,000; already deposited ₹4,000; requests another ₹2,000 → rejected with `remaining_allowed_today: 1,000`.

### 20.21 Self-exclusion

User self-excluded until June 30 tries to bet on June 10 → rejected `USER_SELF_EXCLUDED`. App must also block deposits and marketing to self-excluded users.

### 20.22 Pari-mutuel payout

Total pool ₹10,00,000; takeout 15% → payout pool ₹8,50,000. Horse A wins; ₹2,00,000 bet on A. Multiplier 4.25. User's ₹1,000 returns ₹4,250.

### 20.23 Betting exchange

User A backs India at 2.00 (₹1,000); User B lays India at 2.00 (₹1,000). Engine matches; exposure locked; winner credited minus commission.

### 20.24 Casino slot

₹100 stake, RTP 96%, house edge 4%. Sample sequence:

| Spin | Outcome | Payout | Net |
|---|---|---|---|
| 1 | No win | ₹0 | −₹100 |
| 2 | Small win | ₹150 | +₹50 |
| 3 | No win | ₹0 | −₹100 |
| 4 | Bonus win | ₹1,000 | +₹900 |

### 20.25 Crash game

Multiplier rises 1.00x → 1.10x → 1.25x → 1.50x → 1.80x → 2.10x → CRASH.

- User A cashes at 1.50x with ₹1,000 → +₹500 profit.
- User B targets 2.50x; crash at 2.10x → loses ₹1,000.

### 20.26 End-to-end happy path

Signup → KYC → deposit ₹5,000 → bet ₹1,000 on India @ 1.85 → India wins → balance ₹5,850 → withdraw ₹2,000.

### 20.27 End-to-end unhappy variants

- KYC pending → deposits blocked → bet rejected.
- Stale odds during VAR → bet rejected.
- Large deposit + tiny bet + immediate withdrawal → AML manual review.

### 20.28 Result correction after settlement

Tennis result reversed (disqualification). Settlement Service flags `REVIEW_REQUIRED` → admin confirms → reversal entries written → bets resettled → audit logged. **Never delete; always reverse.**

### 20.29 Feed outage

Heartbeat missing → Sports Data Service marks feed unhealthy → Odds Service suspends live markets → Bet Placement rejects new live bets → traders alerted → previously-accepted bets remain open.

### 20.30 Stale cache

Bet acceptance must validate against source-of-truth odds version even if the user saw odds via Redis. **Cache is OK for display, not for acceptance.**

### 20.31 Duplicate settlement event

Same `settlement_id = result_123_market_456` arrives twice. First processes; second hits the unique key and returns `IGNORED / DUPLICATE_SETTLEMENT_EVENT`.

### 20.32 Notification failure

Bet accepted, stake locked, bet stored — notification fails → retry async. Bet acceptance is critical-path; notifications are not. **Do not roll back the bet.**

### 20.33 User changes limits

Limit *decrease* → applies immediately.
Limit *increase* → cooling-off period, user reconfirms, then takes effect. Prevents impulsive limit raises.

### 20.34 Flow summary

| Flow | Happy | Edge | Unhappy |
|---|---|---|---|
| Bet placement | Accepted | Odds changed | Insufficient balance |
| Live betting | Accepted after delay | Suspended | Stale odds rejected |
| Settlement | Win/loss settled | Correction | Duplicate ignored |
| Deposit | Wallet credited | Duplicate webhook | Wallet retry needed |
| Withdrawal | Paid out | Manual review | AML/fraud reject |
| Bonus | Wagering completed | Non-qualifying bets | Withdrawal blocked |
| Cash-out | Offer accepted | Offer changed | Suspended |
| Risk | Approved | Partial approval | Liability limit |
| RG | Within limits | Limit-change delayed | Self-excluded |
| Feed | Live updates | Correction | Outage suspends markets |

---

## 21. Failure Scenarios & Recovery

| Scenario | Required behavior |
|---|---|
| Payment succeeds, wallet credit fails | Idempotent webhook; retry wallet credit; reconcile with provider |
| Bet accepted but wallet lock fails | Bet must not be accepted unless stake lock succeeds — DB transaction or saga with compensation |
| Odds feed down | Freeze affected markets; stop live betting; show stale odds as suspended; alert traders |
| Settlement feed wrong | Use official confirmation; delay risky markets; reversal ledger entries; manual review |
| Redis cache fails | Fall back to DB for core flows; degrade odds browsing; never accept bets on stale cache |
| Kafka lag grows | Bet placement still works via source-of-truth DB; analytics may lag; pause settlement if too far behind |
| Duplicate event | Idempotency keys + unique constraints; safe ignore |
| Notification fails | Async retry; do not roll back the bet |

---

## 22. Whitepapers, Standards & References

### Sports modeling
- Dixon & Coles — *Modelling Association Football Scores and Inefficiencies in the Football Betting Market* — Poisson regression baseline.
- *Modelling prices of in-play football betting markets* (Lund University) — 1,114-match in-play study.
- *A Systematic Review of Machine Learning in Sports Betting* — overview of RF / SVM / NN methods.
- *Market Structure and Prices in Online Betting Markets* — fixed-odds vs pari-mutuel.

### Tennis & Markov models
- *Monte Carlo Tennis: A Stochastic Markov Chain Model*.
- *Predicting the Outcome of Tennis Matches From Point-by-Point Data*.
- *Predictive Modelling of Tennis Match Outcomes using Markov Chains and Logistic Regression*.

### Horse racing & pari-mutuel
- *Winning the Race: Profitability in Pari-Mutuel Horse Betting* (UPenn) — gradient boosting + Kelly staking.

### Casino & RNG compliance
- UKGC **Remote Gambling and Software Technical Standards**.
- UKGC **RTS 7** — generation of random outcomes.
- **GLI-19** — interactive gaming systems standard.

### Bankroll
- Kelly — *A New Interpretation of Information Rate* (Bell Labs, 1956) — Kelly criterion.
- Modified / fractional Kelly literature.

### Regulators & policy bodies
- UK Gambling Commission; American Gaming Association (2025 RG tracker); International Association of Gaming Regulators; National Council on Problem Gambling.

---

## 23. Learning Roadmap & Build Projects

### 23.1 Phased learning sequence

1. **Core math** — probability, EV, implied probability, odds conversion, overround, variance, Kelly.
2. **Sports betting domain** — market types, bet lifecycle, settlement rules, pre-match / live / cash-out / parlays / exposure.
3. **Backend engineering** — API design, relational DB, transactions, locks, idempotency, event-driven systems, Kafka/PubSub, Redis, WebSockets, microservices.
4. **Financial systems** — double-entry ledger, wallet design, payment webhooks, reconciliation, withdrawal approval, audit trails, fraud prevention.
5. **Odds & modeling** — Poisson, Elo, logistic regression, Markov chains, Monte Carlo, Bayesian updating, live probability models.
6. **Production system design** — scalability, consistency, failure handling, observability, security, admin tooling, compliance reporting, data warehouse.
7. **Regulation & safety** — KYC, AML, RG, self-exclusion, geolocation, licensing, tax, game certification.

### 23.2 Must-master shortlist (12)

1. Expected value
2. Odds conversion
3. Overround / bookmaker margin
4. Bet state machines
5. Double-entry ledger
6. Idempotency
7. Database transactions and locks
8. Event-driven architecture
9. Versioned odds
10. Risk exposure and liability
11. Settlement correctness
12. KYC / AML / RG basics

### 23.3 Build projects (in order)

| # | Project | Focus |
|---|---|---|
| 1 | Odds calculator | Probability ↔ fair odds ↔ odds with margin; all three formats |
| 2 | Pre-match betting engine | Event/market/odds/place/lock/settle/payout in PostgreSQL with transactions |
| 3 | **Ledger wallet** (most important) | Deposit, withdraw, lock, release, payout, refund, immutable history, idempotency |
| 4 | Live odds simulator | Fake feed → recalculation → WebSocket push → suspension → versioning → stale rejection |
| 5 | Risk engine | Max stake / payout / liability, user limits, exposure dashboard |
| 6 | Settlement engine | Official result event → settle once → handle duplicates / voids / corrections / reversals |
| 7 | Admin dashboard | Markets, odds, exposure, settlement, withdrawals, audit logs |

### 23.4 Reading priorities

System design → financial systems → betting math → real-time systems → compliance / security.

---

## 24. Comprehensive Glossary

### 24.1 Betting & odds
**Event** — real-world match, race, or game. **Sport / League / Participant** — taxonomy. **Market** — bettable question. **Selection** — possible answer. **Bet** — confirmed wager. **Bet slip** — temporary basket. **Stake** — money risked. **Payout** — total return on win. **Profit / Winnings** — payout − stake. **Liability** — operator's potential payout. **Exposure** — total at risk. **Settlement** — final marking. **Result** — official outcome. **Odds** — price. **Decimal / Fractional / American odds** — formats. **Implied probability** — 1/decimal odds. **Fair odds** — odds without margin. **True probability** — model estimate. **Overround / Vig / Juice / Margin** — operator edge. **Line** — price/number offered. **Line movement / Closing line / Steam move** — odds dynamics. **Favourite / Underdog** — pricing roles. **Favourite-longshot bias** — empirical mispricing.

### 24.2 Market lifecycle
Created • Pending acceptance • Accepted • Rejected • Open • Suspended • Won • Lost • Void • Push • Half-won • Half-lost • Cashed out • Cancelled • Settlement pending • Settled • Resettled.

### 24.3 Market types
Moneyline / Match winner • 1X2 • Draw no bet • Double chance • Spread / Handicap • Asian handicap • Over/Under / Totals • Prop / Player prop • Correct score • BTTS • Outright / Futures • Parlay / Accumulator • System bet • Each-way • Win/place/show • Exotic (exacta, trifecta, superfecta).

### 24.4 Live betting
**Live / In-play** — during event. **Pre-match** — before start. **Bet delay** — intentional acceptance delay. **Suspension trigger** — dangerous event causing suspension. **Stale odds** — out-of-date prices. **Latency abuse** — exploiting delay. **Courtsiding** — venue-based info edge. **Feed delay / correction** — provider lag / amend. **Trader override** — manual intervention. **Market version / Odds version** — concurrency control snapshots.

### 24.5 Bookmaking & risk
Book • Balanced / Unbalanced book • Exposure • Liability • Max stake • Max payout • Market / User limit • Sharp / Recreational bettor • Public / Sharp money • Hedging • Layoff betting • Arbitrage • Closing Line Value (CLV).

### 24.6 Wallet & payments
Wallet • Cash / Bonus / Locked / Withdrawable / Non-withdrawable balance • Ledger / Ledger entry • Double-entry accounting • Deposit • Withdrawal • Stake lock • Refund • Payout credit • Chargeback • Reconciliation • Payment webhook • Idempotency key.

### 24.7 Bonus & promotion
Signup bonus • Deposit match • Free bet • Odds boost • Cashback • Loss rebate • Wagering / Turnover requirement • Minimum-odds condition • Bonus abuse • Bonus expiry • Restricted market.

### 24.8 Casino
RNG • RTP • House edge • Volatility • Hit frequency • Paytable • Reel strips • Bonus round • Max win • Provably fair • Server seed / Client seed / Nonce.

### 24.9 Exchange & pari-mutuel
Back • Lay • Order book • Matching engine • Partial fill • Liquidity • Commission • Market depth • Exposure netting • Pool • Takeout • Dividend • Tote • Late money • Dead heat • Non-runner • Rule 4.

### 24.10 Compliance & RG
KYC • KYB • AML • CDD • EDD • PEP • Sanctions screening • Source of funds • Geolocation • Self-exclusion • Cooling-off period • Deposit / Loss / Stake limit • Reality check • RG risk score • SAR (Suspicious Activity Report) • Audit trail.

### 24.11 Fraud & abuse
Multi-accounting • Account takeover (ATO) • Bonus abuse • Matched betting • Arbitrage betting • Syndicate betting • Botting • Device fingerprinting • IP clustering • Mule account • Payment fraud • Chargeback fraud • Match fixing • Integrity monitoring.

### 24.12 Architecture
API Gateway • Auth Service • User Service • KYC Service • Wallet Service • Ledger Service • Odds Service • Bet Placement Service • Risk Engine • Settlement Service • Sports Data Service • Payment Service • Promotion Service • Responsible Gambling Service • Notification Service • Admin / Trading Console • Audit Service.

### 24.13 Distributed systems
Microservice • Monolith • Event-driven architecture • Message broker • Topic / Queue • Producer / Consumer • Idempotency • Exactly-once processing • At-least-once delivery • Eventual / Strong consistency • Saga pattern • Outbox pattern • CQRS • Event sourcing • Backpressure • Circuit breaker • Retry policy • Dead-letter queue (DLQ).

### 24.14 Database & storage
Relational DB • Transaction • ACID • Row-level lock • Optimistic / Pessimistic locking • Unique constraint • Index • Partitioning • Read replica • Cache • Cache invalidation • Write-ahead log • Data warehouse • Object storage • Immutable log.

### 24.15 Real-time
WebSocket • Server-Sent Events (SSE) • Polling • Pub/Sub • Fanout • Hot market • Low latency • P99 latency • Jitter • Heartbeat • Replay • Ordering guarantee.

### 24.16 Security
MFA • RBAC • ABAC • JWT • OAuth • Session management • Encryption in transit / at rest • Secrets management • WAF • Rate limiting • Bot detection • Audit logging • Least privilege • PII.

### 24.17 Observability & operations
Logging • Metrics • Tracing • OpenTelemetry • SLO / SLA / SLI • Alerting • Runbook • Incident response • Reconciliation job • Audit export • Data retention • Disaster recovery • RPO • RTO.

### 24.18 Data & analytics
Handle • GGR • NGR • Hold % • ARPU • LTV • CAC • Churn • Retention • Cohort • Segmentation • Risk score • CLV / LTV model • Anomaly detection.

---

*End of single source of truth. Source docs `01_…` through `08_…` in this folder remain the long-form references; this file is the canonical, deduplicated synthesis.*
