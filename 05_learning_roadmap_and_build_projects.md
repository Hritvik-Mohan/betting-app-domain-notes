# Learning Roadmap and Build Projects

_Source: Betting App Overview.pdf. This file is a domain-based chunk extracted and cleaned from the uploaded document._

---

Based on this, what topics or concepts do I need to learn
or read about to fully understand and build it?
To fully understand and build the system we discussed, learn it in layers. The uploaded
design frames the core correctly: the hardest parts are wallet correctness, odds
latency, risk controls, settlement accuracy, fraud prevention, and compliance.
1. Foundations
Start here before betting-specific topics.
Topic
Why it matters
Probability
Odds are just probabilities expressed as prices.
Expected value
Every bet has an expected return for user and operator.
Statistics
Needed for modeling match outcomes, risk, fraud, and
RTP.
Combinatorics
Useful for parlays, accumulators, exotic bets, casino
outcomes.
Random variables and distributions
Needed for Poisson, binomial, normal, Monte Carlo
models.
Time-series basics
Useful for live odds, market movement, fraud signals.
Must-know concepts:
Probability
Expected value
Variance
House edge
Implied probability
Overround / vig / juice
Risk of ruin

2. Betting and gambling domain concepts
You need to understand the business language before designing systems.
Concept
What to learn
Odds formats
Decimal, fractional, American odds
Market types
Match winner, totals, handicap, spread, props
Bet lifecycle
Created, accepted, open, won, lost, void, settled
Pre-match betting
Odds before event starts
Live/in-play betting
Real-time odds during event
Parlays/accumulators
Multiple selections combined into one bet
Cash-out
Early settlement based on current odds
Settlement rules
How wins/losses/voids are decided
Market suspension
Pausing bets during risky live events
Trader operations
Manual odds and market control
You should be able to explain this flow clearly:
3. Sports modeling and odds algorithms
This is the algorithmic heart of a sportsbook.
Confidence intervals
Bayesian updating
User sees odds
→ User places bet
→ System validates bet
→ Stake is locked
→ Event result arrives
→ Bet is settled
→ Wallet is credited or stake is lost

Topic
Use
Implied probability
Convert odds to probability
Fair odds
Convert probability to no-margin odds
Margin/overround
Add operator edge
Poisson models
Football/soccer score modeling
Dixon-Coles model
Improved football score model
Elo / Glicko ratings
Team/player strength modeling
Logistic regression
Win/loss probability
Markov chains
Tennis points, cricket state, basketball possessions
Monte Carlo simulation
Simulate matches or seasons
Bayesian updating
Update odds after new info
Market-implied probabilities
Infer real-world probability from bookmaker odds
Important formulas:
Example:
4. Live betting systems
Live betting is harder than pre-match betting.
Implied probability = 1 / decimal odds
Fair odds = 1 / true probability
Operator margin = sum(implied probabilities) - 1
Team A odds = 1.80 → implied probability = 55.56%
Team B odds = 2.10 → implied probability = 47.62%
Total = 103.18%
Bookmaker margin = 3.18%

Learn:
Topic
Why
Event-driven architecture
Live match events constantly update markets
Streaming systems
Odds and scores update in real time
WebSockets / SSE
Push odds to users
Latency control
Prevent stale-odds exploitation
Market suspension logic
Suspend during goals, wickets, penalties, VAR
Versioned odds
Every bet must reference the odds version accepted
Feed reliability
Sports data feed errors can cause financial loss
Core live betting flow:
Learn tools/concepts:
5. Wallet, ledger, and payments
This is one of the most important areas.
A betting wallet should be designed like a financial ledger, not like a simple balance field.
The design you shared highlights that every money movement should be immutable and
that settlement must be exactly-once/idempotent.
Sports feed update
→ Match state changes
→ Odds recalculated
→ Market version increments
→ Clients receive new odds
→ Bet placement validates latest version
Kafka / PubSub
Redis
WebSockets
Event ordering
Idempotent consumers
Backpressure
Replayable event logs

Learn:
Topic
Why
Double-entry accounting
Correct way to track money movement
Ledger design
Immutable money records
Idempotency keys
Prevent duplicate deposits, bets, payouts
Database transactions
Lock stake atomically
Reconciliation
Match internal ledger with payment provider
Payment webhooks
Handle async payment success/failure
Withdrawal flow
Risk, AML, approval, payout
Negative-balance prevention
Critical for real-money systems
Key principle:
You should deeply understand:
6. Distributed systems
A betting app is a distributed system with money at stake.
Learn:
Do not trust cached balance.
Do not update balance casually.
Always record immutable ledger entries.
Deposit
Withdrawal
Stake lock
Bet win payout
Bet loss transfer
Void refund
Bonus balance
Cash balance
Locked balance
Operator liability

Topic
Why
Microservices
Natural split: betting, wallet, odds, payments,
settlement
Strong vs eventual consistency
Wallet needs strong consistency; odds display can be
eventual
Transactions
Needed for wallet and bet placement
Sagas
Useful for multi-service workflows
Outbox pattern
Reliably publish events after DB writes
CQRS
Separate read-heavy odds browsing from write-heavy
bet placement
Event sourcing
Useful for bet lifecycle and audit
Retries
Must be safe with idempotency
Circuit breakers
Protect against provider failures
Rate limiting
Prevent abuse and traffic spikes
Core consistency rule:
7. Databases and data modeling
Learn how to model the core entities.
Important tables/entities:
Money and accepted bets require strong consistency.
Odds display, notifications, analytics can be eventually consistent.
users
wallets
ledger_entries
payment_transactions
events
markets
selections
odds_versions

You should know:
Topic
Why
Relational modeling
Best for bets, wallet, settlement
Indexes
Needed for user bet history, open bets, event markets
Row-level locks
Needed for wallet stake locking
Unique constraints
Needed for idempotency
Partitioning
Useful for large bet and ledger tables
Archival strategy
Compliance data grows quickly
Read replicas
Useful for history and reporting
Redis caching
Useful for hot odds and sessions
8. Risk engine and trading logic
This is what separates a betting platform from a normal app.
Learn:
Topic
Meaning
Exposure
How much the operator can lose on an outcome
Liability
Maximum payout obligation
Limit management
Max stake, max payout, user-specific limits
Sharp bettor detection
Identifying users who beat closing odds
Arbitrage detection
Users exploiting price differences
bets
bet_events
settlements
risk_decisions
responsible_gambling_limits
audit_logs

Topic
Meaning
Correlated bets
Bets that should not be independently priced
Market balancing
Moving odds to reduce exposure
Hedging
Laying off risk elsewhere
Trader override tools
Manual market/odds control
Example:
You should understand this formula:
For ₹1,000 at 1.85:
9. Settlement and state machines
Settlement must be designed very carefully.
Learn:
Topic
Why
State machines
Bets move through strict states
Idempotent settlement
Prevent double payout
Official result feeds
Settlement depends on trusted results
Manual review
Needed for disputed/corrected events
Reversal entries
Never delete money history
If too much money is placed on India,
the book may reduce India odds and improve Australia odds
to attract opposite-side action.
Liability = stake × (odds - 1)
Profit liability = 1000 × 0.85 = ₹850
Total payout = ₹1,850

Topic
Why
Void/half-win/half-loss
Common in betting settlement
Replayability
Recompute settlement if needed
Bet state machine:
Settlement must answer:
10. Fraud, abuse, and security
Betting apps attract abuse.
Learn:
Abuse type
Detection concepts
Multi-accounting
Device fingerprinting, IP clustering
Bonus abuse
Promotion pattern analysis
Payment fraud
Chargebacks, stolen cards, mule accounts
Latency abuse
Betting after real-world event but before app updates
Account takeover
Login anomaly detection
PENDING_ACCEPTANCE
ACCEPTED
OPEN
SETTLEMENT_PENDING
WON
LOST
VOID
CASHED_OUT
SETTLED
What market?
What result?
Which selection won?
Which bets are affected?
Was this already settled?
What ledger entries are required?

Abuse type
Detection concepts
Match fixing
Abnormal market movement
Collusion
Especially in poker/exchange products
Money laundering
Suspicious deposits/withdrawals
Security topics:
Admin security is especially important because admins can alter odds, suspend
markets, settle results, or approve withdrawals.
11. Compliance, KYC, AML, and responsible gambling
This is mandatory for legal real-money platforms.
Learn:
Topic
Why
KYC
Verify identity and age
AML
Detect laundering and suspicious activity
Sanctions screening
Block prohibited users
PEP checks
Higher-risk financial users
Geolocation controls
Betting legality depends on location
Self-exclusion
User can block themselves
OAuth / JWT / sessions
MFA
RBAC
Admin audit logs
Encryption at rest
Encryption in transit
Secrets management
WAF
Bot protection
Device fingerprinting
IP reputation
Risk-based authentication

Topic
Why
Deposit/loss limits
Harm prevention
Reality checks
Session warnings
Audit logs
Regulator/dispute evidence
Tax reporting
Operator and sometimes user obligations
Responsible gambling risk signals:
12. Product and business concepts
A technical design will be incomplete without business understanding.
Learn:
Concept
Meaning
Handle
Total amount wagered
GGR
Stakes minus winnings paid
NGR
GGR minus bonuses, taxes, fees
Hold percentage
GGR / handle
Bonus cost
Cost of promotions
CAC
Customer acquisition cost
LTV
Lifetime value
Churn
User drop-off
Rapid deposits
Increasing stake size
Chasing losses
Long sessions
Repeated failed deposits
Cancelled withdrawals
Frequent limit increases
High-risk late-night play

Concept
Meaning
VIP program
High-value user management
Liquidity
Important for exchanges/pools
Tax and license cost
Major business cost
Key business formula:
13. Casino-specific topics, if you extend beyond
sportsbook
For casino or gambling games, learn:
Topic
Why
RNG
Core of slots, roulette, dice
RTP
Long-term return to player
Volatility
Game risk/swing profile
Paytables
Mapping outcomes to payouts
Game certification
Fairness and compliance
Provably fair algorithms
Common in crypto gambling
Seed commitment
Used in crash/dice games
Session controls
Responsible gambling and fraud
Casino is less about sports prediction and more about:
GGR = total stakes - winnings paid
Hold % = GGR / total stakes
randomness
paytable math
certification
long-term expected return
anti-tampering

14. Betting exchange topics, if you extend later
If you build an exchange-style product, learn:
This is closer to designing a financial exchange than a sportsbook.
15. Recommended learning order
Phase 1: Core math
Phase 2: Sports betting domain
Phase 3: Backend engineering
Order books
Back/lay betting
Matching engines
Market depth
Commission
Exposure netting
Partial fills
Cross-matching
Liquidity providers
Settlement netting
Probability
Expected value
Implied probability
Odds conversion
Overround
Variance
Kelly criterion
Market types
Bet lifecycle
Settlement rules
Pre-match odds
Live betting
Cash-out
Parlays
Risk exposure
API design
Relational databases

Phase 4: Financial systems
Phase 5: Odds and modeling
Phase 6: Production system design
Phase 7: Regulation and safety
Transactions
Locks
Idempotency
Event-driven architecture
Kafka/PubSub
Redis
WebSockets
Microservices
Double-entry ledger
Wallet design
Payment webhooks
Reconciliation
Withdrawal approval
Audit trails
Fraud prevention
Poisson models
Elo ratings
Logistic regression
Markov chains
Monte Carlo simulation
Bayesian updating
Live probability models
Scalability
Consistency
Failure handling
Observability
Security
Admin tooling
Compliance reporting
Data warehouse
KYC
AML
Responsible gambling
Self-exclusion
Geolocation

16. Build projects to learn practically
Build these in order.
Project 1: Odds calculator
Build a small tool that:
Include decimal, fractional, and American odds.
Project 2: Simple pre-match betting engine
Features:
Use PostgreSQL and transactions.
Project 3: Ledger wallet
Build only the wallet.
Features:
Licensing
Tax reporting
Game certification
Input: probability
Output: fair odds, odds with margin, implied probability
Create event
Create market
Set odds
Place bet
Lock stake
Settle bet
Credit payout
Deposit
Withdraw
Lock stake
Release stake
Credit winnings
Void refund
Ledger history
Balance derived from entries
Idempotency keys

This is the most important project.
Project 4: Live odds simulator
Build:
Project 5: Risk engine
Add:
Project 6: Settlement engine
Add:
Project 7: Admin dashboard
Build:
Fake match feed
Odds recalculation
WebSocket odds push
Market suspension
Odds versioning
Bet rejection on stale odds
Max stake
Max payout
Market liability
User limits
Exposure dashboard
Risk approve/reject response
Official result event
Find open bets
Settle once
Handle duplicate result events
Void market
Manual correction
Reversal ledger entries
View events
Open/suspend markets
Change odds
View liability
Settle markets
Review withdrawals
View audit logs

17. Minimum tech stack to implement a serious prototype
A practical stack:
For a learning prototype, use:
18. What to read
Prioritize these categories:
1. System design
Designing Data-Intensive Applications
Microservices patterns
Event-driven architecture
Outbox pattern
Saga pattern
Idempotency
2. Financial systems
Double-entry accounting
Ledger architecture
Payment reconciliation
Exactly-once semantics in practice
3. Betting math
Odds and implied probability
Bookmaker margin
Backend: Java/Spring Boot, Go, or Node.js/NestJS
Database: PostgreSQL
Cache: Redis
Message broker: Kafka or RabbitMQ
Realtime: WebSockets
Frontend: React / Next.js
Mobile: React Native or Flutter
Infra: Docker, Kubernetes basics
Observability: Prometheus, Grafana, OpenTelemetry
Data: ClickHouse/BigQuery/Snowflake later
Backend: Node.js/NestJS or Java/Spring Boot
Database: PostgreSQL
Cache: Redis
Queue: RabbitMQ or Kafka
Frontend: React

Kelly criterion
Poisson football models
Elo ratings
Monte Carlo simulations
4. Real-time systems
Kafka
Redis pub/sub or streams
WebSockets
Event ordering
Backpressure
5. Compliance/security
KYC/AML basics
Responsible gambling controls
Audit logging
Fraud detection
Access control
19. The “must-master” shortlist
To build this well, master these 12 concepts:
Those 12 are the backbone of the whole system.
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
12. KYC/AML/responsible gambling basics
