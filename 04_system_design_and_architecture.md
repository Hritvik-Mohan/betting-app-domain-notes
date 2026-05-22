# System Design and Architecture

_Source: Betting App Overview.pdf. This file is a domain-based chunk extracted and cleaned from the uploaded document._

---

If I want to design this as a system design problem how
would I solve it?
Design it like a regulated real-money betting platform, not just a normal consumer
app. The hardest parts are not the UI; they are wallet correctness, odds latency, risk
controls, settlement accuracy, fraud prevention, and compliance.
Below is a good interview-style system design answer.
1. Clarify scope
Assume we are designing a sports betting app with:
User signup/login

KYC and age verification
Wallet deposits and withdrawals
Pre-match betting
Live/in-play betting
Odds display
Bet placement
Bet settlement after match result
Responsible gambling controls
Admin/trader dashboard
Audit logs and compliance reporting
Out of scope for first version:
Casino RNG games
Poker
Betting exchange
Crypto betting
Pari-mutuel horse racing pools
Those can be added later.
2. Core requirements
Functional requirements
Users should be able to:
1. Register and complete KYC.
2. Deposit money into wallet.
3. View sports, leagues, events, and markets.
4. See odds in real time.
5. Place bets.
6. Track open and settled bets.
7. Withdraw winnings.
8. Set responsible-gambling limits.
9. Self-exclude or pause account.
Operators should be able to:
1. Create/update markets.
2. Adjust odds.
3. Suspend markets.
4. Monitor risk exposure.
5. Set user limits.

6. Settle bets.
7. Resolve disputes.
8. Generate compliance reports.
Non-functional requirements
Requirement
Target
Availability
Very high during major matches
Latency
Odds updates under seconds; bet placement very fast
Correctness
Wallet and bet settlement must be exact
Consistency
Strong consistency for money and bet state
Scalability
Handle spikes during popular events
Auditability
Every money/bet action traceable
Security
KYC, fraud, payment, account safety
Compliance
Licensing, AML, responsible gambling, tax logs
3. High-level architecture
Mobile/Web App
   |
API Gateway
   |
Auth Service
User/KYC Service
Wallet/Ledger Service
Sports Data Service
Odds Service
Bet Placement Service
Risk Engine
Settlement Service
Payment Service
Bonus/Promotion Service
Responsible Gambling Service
Notification Service
Admin/Trading Console
Audit/Compliance Service

A more realistic architecture:
4. Main services
4.1 User and Auth Service
Handles:
Signup
Login
MFA
Sessions
Device tracking
Account status
Age restrictions
Region restrictions
Important user states:
   |
Databases + Message Bus + Cache + Data Lake
                 ┌──────────────────┐
                 │   Mobile / Web   │
                 └────────┬─────────┘
                          │
                 ┌────────▼─────────┐
                 │   API Gateway    │
                 └────────┬─────────┘
                          │
 ┌────────────────────────┼─────────────────────────┐
 │                        │                         │
 ▼                        ▼                         ▼
Auth/User Service   Betting Service          Wallet Service
KYC/AML Service     Odds Service             Ledger Service
Risk Service        Settlement Service       Payment Service
 │                        │                         │
 └──────────────┬─────────┴─────────────┬──────────┘
                ▼                       ▼
         Message Broker             Databases
       Kafka/PubSub/etc.       SQL + Redis + Object Store
                │
                ▼
      Data Warehouse / Analytics

A user should not be able to place real-money bets unless:
4.2 KYC / AML Service
Handles:
Identity verification
Age verification
Document verification
Sanctions screening
Politically exposed person checks
Suspicious transaction monitoring
Source-of-funds checks for high-value users
This service should be integrated before real-money activity.
Typical flow:
4.3 Wallet and Ledger Service
This is one of the most important parts.
Do not store balance as a single mutable number only. Use a ledger.
PENDING_KYC
ACTIVE
SUSPENDED
SELF_EXCLUDED
BLOCKED
CLOSED
user.status == ACTIVE
KYC passed
age verified
location allowed
wallet funded
not self-excluded
within betting limits
User signs up
→ Uploads identity info
→ KYC provider verifies
→ User marked ACTIVE or REJECTED
→ AML monitoring continues after account activation

Each money movement should be an immutable transaction.
Example ledger entries:
Transaction type
Debit
Credit
Deposit
Payment processor
User cash balance
Bet placed
User cash balance
Locked bet balance
Bet lost
Locked bet balance
Operator revenue
Bet won
Locked bet balance
User cash balance
Withdrawal
User cash balance
Payment processor
Bonus granted
Bonus liability
User bonus balance
Balance can be derived from the ledger.
Basic wallet tables:
Ledger entry example:
users
wallets
ledger_entries
payment_transactions
withdrawal_requests
ledger_entries (
  id,
  user_id,
  transaction_id,
  entry_type,
  account_type,
  amount,
  currency,
  debit_credit,
  created_at,
  reference_type,
  reference_id
)

Use strong consistency here. A relational database is usually preferred for the ledger.
Important principles:
Every transaction must be idempotent.
Every bet placement must atomically lock stake.
Every settlement must happen exactly once.
Never allow negative cash balance unless credit betting is explicitly supported.
Use transaction IDs and idempotency keys.
4.4 Sports Data Service
This ingests sports data from providers.
Inputs:
Fixtures
Teams
Players
Scores
Live match state
Results
Event status
Suspensions
Corrections
This service normalizes provider data into internal models.
Use a message bus for updates:
Provider feed
→ Feed ingestion
→ Validation
→ Normalization
→ Internal event state
→ Publish event updates
sports.event.created
sports.event.started
sports.score.updated
sports.event.suspended
sports.event.finished
sports.result.confirmed

4.5 Odds Service
The Odds Service calculates and publishes odds.
It receives:
Model probabilities
Trader overrides
Market movement
Risk adjustments
Live match state
Margin configuration
It outputs:
Odds per market
Market status
Market version
Suspension state
Example market:
The version is important. When users place bets, they place against a specific odds
version.
{
  "event_id": "match_123",
  "market_id": "winner_123",
  "market_type": "MATCH_WINNER",
  "status": "OPEN",
  "selections": [
    {
      "selection_id": "india",
      "odds": 1.85,
      "probability": 0.52
    },
    {
      "selection_id": "australia",
      "odds": 2.05,
      "probability": 0.45
    }
  ],
  "version": 84
}

5. Bet placement flow
This is the most important interview flow.
User flow
Bet placement request
Validation steps
The Bet Placement Service checks:
1. User is active.
2. KYC is complete.
3. User is in allowed jurisdiction.
4. User is not self-excluded.
5. Stake is within user limits.
6. Market is open.
7. Odds version is still valid.
8. Odds have not changed too much.
9. Wallet has sufficient balance.
10. Risk engine accepts the bet.
Important decision: what if odds changed?
User selects bet
→ App sends bet request
→ System validates user
→ System validates market
→ System checks odds version
→ Risk engine approves/rejects
→ Wallet locks stake
→ Bet is created
→ User receives confirmation
{
  "user_id": "u123",
  "market_id": "winner_123",
  "selection_id": "india",
  "odds": 1.85,
  "odds_version": 84,
  "stake": 1000,
  "currency": "INR",
  "idempotency_key": "abc-123"
}

Options:
Strategy
Meaning
Reject bet
User must accept new odds
Accept if odds improved
If user gets better odds, auto-accept
Accept within tolerance
Accept if change is within allowed range
Delay live bet
Add 2–8 second delay for in-play markets
For regulated live betting, apps often use short delays and market suspension around
important match events.
6. Bet state machine
Design every bet as a state machine.
Better version:
Example:
CREATED
→ ACCEPTED
→ OPEN
→ WON
→ LOST
→ VOID
→ CASHED_OUT
→ CANCELLED
→ SETTLED
PENDING_ACCEPTANCE
ACCEPTED
REJECTED
OPEN
SETTLEMENT_PENDING
WON
LOST
VOID
HALF_WON
HALF_LOST
CASHED_OUT
SETTLED

Use an append-only bet event log:
This helps with auditability and dispute resolution.
7. Settlement design
Settlement happens when the official result is confirmed.
Flow:
Settlement must be:
Idempotent
Auditable
Reversible through adjustment entries, not deletion
Based on official result source
Protected from duplicate processing
Example payout:
Bet placed
→ ACCEPTED
→ OPEN
→ event finishes
→ SETTLEMENT_PENDING
→ WON
→ payout credited
→ SETTLED
BET_CREATED
BET_ACCEPTED
STAKE_LOCKED
BET_SETTLEMENT_STARTED
BET_WON
PAYOUT_CREDITED
BET_SETTLED
Sports Data Service receives final result
→ Settlement Service finds affected markets
→ Determines winning selections
→ Finds open bets
→ Calculates payout
→ Updates bet state
→ Credits wallet
→ Emits notifications

Settlement transaction:
For losing bet:
For void bet:
8. Risk Engine
The Risk Engine protects the operator.
It checks:
Maximum stake per market
Maximum payout per bet
Maximum liability per event
User-specific limits
Suspicious betting patterns
Sharp bettor behavior
Correlated bets
Arbitrage patterns
Live latency exploitation
Bonus abuse
Risk calculation example:
stake = 1000
decimal odds = 1.85
payout = 1000 * 1.85 = 1850
profit = 850
Debit: locked bet balance ₹1000
Credit: user cash balance ₹1850
Debit/Credit difference handled by operator liability account
Debit: locked bet balance ₹1000
Credit: operator revenue ₹1000
Debit: locked bet balance ₹1000
Credit: user cash balance ₹1000
Current liability on India win: ₹50,00,000
New bet payout liability: ₹1,85,000
Market max liability: ₹55,00,000

Risk decision response:
Or:
9. Odds and risk interaction
Odds are not only probability-based. They are also risk-adjusted.
Example:
This makes Australia more attractive and India less attractive.
10. Live betting design
If current + new > max:
    reject or reduce max stake
{
  "decision": "APPROVE",
  "max_allowed_stake": 25000,
  "reason": null
}
{
  "decision": "REJECT",
  "reason": "MARKET_LIABILITY_LIMIT_EXCEEDED"
}
Raw probability model
→ Fair odds
→ Add margin
→ Adjust for exposure
→ Adjust for sharp money
→ Publish final odds
India true probability = 55%
Fair odds = 1 / 0.55 = 1.82
After margin = 1.76
Heavy money on India → reduce to 1.70

Live betting requires a more careful flow.
Use WebSockets or server-sent events for odds updates.
For bet placement during live events:
Dangerous events:
Goal
Wicket
Penalty
Red card
Injury
Match suspension
VAR review
Rain delay
During these events, markets are often suspended.
11. Data storage
Relational database
Use for:
Users
Wallets
Ledger
Bets
Settlements
Live feed update
→ Update match state
→ Recalculate probabilities
→ Update odds
→ Suspend risky markets if needed
→ Publish odds to clients
Odds Service → Redis/Kafka → WebSocket Gateway → User App
User submits bet
→ Market may be delayed
→ Check if dangerous event occurred
→ Reconfirm market status
→ Accept/reject

Payments
KYC status
Compliance records
Example: PostgreSQL/MySQL.
Cache
Use Redis for:
Current odds
Event status
User session
Rate limits
Hot market data
Message broker
Use Kafka/PubSub/RabbitMQ for:
Odds updates
Bet events
Settlement events
Wallet events
Notifications
Analytics streams
Object storage
Use for:
KYC documents
Audit exports
Regulatory reports
Feed snapshots
Data warehouse
Use for:
Risk analytics
User behavior
Fraud detection
Revenue reporting
Responsible-gambling analytics
12. Suggested database schema

users
events
markets
selections
users (
  id,
  name,
  email,
  phone,
  country,
  status,
  kyc_status,
  created_at,
  updated_at
)
events (
  id,
  sport,
  league,
  home_team,
  away_team,
  start_time,
  status,
  provider_event_id
)
markets (
  id,
  event_id,
  market_type,
  status,
  version,
  created_at,
  updated_at
)

bets
ledger_entries
responsible_gambling_limits
selections (
  id,
  market_id,
  name,
  odds,
  probability,
  status,
  version
)
bets (
  id,
  user_id,
  market_id,
  selection_id,
  stake,
  odds,
  odds_version,
  potential_payout,
  status,
  placed_at,
  settled_at
)
ledger_entries (
  id,
  user_id,
  transaction_id,
  account,
  direction,
  amount,
  currency,
  reference_type,
  reference_id,
  created_at
)

13. APIs
Get events
Response:
Get markets
Place bet
responsible_gambling_limits (
  user_id,
  daily_deposit_limit,
  weekly_deposit_limit,
  monthly_deposit_limit,
  daily_loss_limit,
  session_time_limit,
  self_excluded_until
)
GET /sports/{sport}/events
[
  {
    "event_id": "e123",
    "sport": "cricket",
    "league": "IPL",
    "home": "CSK",
    "away": "MI",
    "start_time": "2026-05-23T14:00:00Z"
  }
]
GET /events/{event_id}/markets
http
http

Request:
Response:
Get wallet
Deposit
Withdraw
POST /bets
{
  "market_id": "m123",
  "selection_id": "s456",
  "stake": 1000,
  "odds": 1.85,
  "odds_version": 84,
  "idempotency_key": "uuid"
}
{
  "bet_id": "b789",
  "status": "ACCEPTED",
  "stake": 1000,
  "odds": 1.85,
  "potential_payout": 1850
}
GET /wallet
POST /wallet/deposit
POST /wallet/withdraw
http
http
http
http

14. Consistency model
Use different consistency levels for different parts.
System
Consistency needed
Wallet/ledger
Strong consistency
Bet placement
Strong consistency
Odds display
Eventual consistency acceptable
Live score display
Eventual consistency acceptable
Analytics
Eventual consistency
Notifications
Eventual consistency
Compliance logs
Strong append-only durability
Key rule:
Money and accepted bets must never rely only on cache.
Cache can show odds, but final bet acceptance must validate against source-of-truth
state.
15. Concurrency problems
Problem 1: Same user places duplicate bet
Solution:
Idempotency key
Unique constraint on user + idempotency key
Return same bet if retried
Problem 2: Odds changed during bet placement
Solution:
Odds version check
Reject or re-quote
Problem 3: User balance changes during placement
Solution:

DB transaction
Row-level wallet lock
Atomic stake reservation
Problem 4: Settlement event processed twice
Solution:
Settlement idempotency key
Unique constraint on bet settlement
Bet state machine guard
Problem 5: Live event feed correction
Solution:
Correction event
Manual review workflow
Reversal ledger entries
Audit trail
16. Scaling strategy
Read-heavy odds traffic
Odds browsing is read-heavy. Use:
CDN for static data
Redis for hot odds
WebSocket fanout
Kafka topics per sport/event
Partition by sport/event/market
Write-heavy bet traffic
Bet placement is write-sensitive. Use:
Sharding by user ID or event ID
Strong DB transactions
Separate bet write path from odds read path
Queues for async analytics
Rate limits during major matches
Major event spike
Example: India vs Pakistan match.

Prepare by:
Pre-warming cache
Scaling WebSocket gateways
Partitioning hot markets
Increasing feed processing capacity
Limiting expensive synchronous checks
Gracefully degrading non-critical features
Critical path should be short:
Everything else can be async.
17. Security design
Important controls:
MFA for users and admins
Device fingerprinting
Rate limiting
Bot detection
WAF
Secure payment tokenization
Encryption at rest and in transit
Access control for admin tools
Immutable audit logs
Secrets management
Internal service authentication
Suspicious login detection
Admin tools need especially strict access control because traders/admins can alter
odds, settle markets, and affect money.
18. Responsible gambling design
Auth check
User status check
Market status check
Odds version check
Risk check
Wallet lock
Bet create

This should not be an afterthought.
Features:
Deposit limits
Loss limits
Stake limits
Session time reminders
Cooling-off periods
Self-exclusion
Reality checks
Risk scoring
Intervention workflows
Ban marketing to excluded users
Risk signals:
When risk is high:
19. Compliance and audit
Every regulated system needs auditability.
Log:
Login attempts
KYC status changes
Rapid deposit frequency
Increasing stake size
Chasing losses
Long sessions
Late-night repeated gambling
Failed deposits
Frequent limit increases
Cancelled withdrawals
High volatility play
Show warning
Block deposit
Force timeout
Restrict bonus
Escalate to review
Suspend account

Deposit attempts
Withdrawals
Bet placement
Odds shown at time of bet
Market suspension
Settlement decision
Manual admin action
Limit changes
Self-exclusion events
For every bet, store:
This is essential for disputes and regulator reviews.
20. Admin/trader dashboard
Internal users need tools to:
View upcoming events
Open/close/suspend markets
Adjust odds
Monitor exposure
See sharp money
Review suspicious users
Approve large withdrawals
Re-settle or void markets
Export reports
Trader view example:
User
Market
Selection
Stake
Odds
Odds version
Timestamp
Device/IP
Location
Risk decision
Wallet transaction IDs
Settlement source
Settlement timestamp

21. System design interview answer structure
Use this structure in an interview:
22. Failure scenarios
Payment succeeds but wallet credit fails
Solution:
Payment webhook is idempotent.
Store payment transaction.
Retry wallet credit.
Reconcile with payment processor.
Bet accepted but wallet lock fails
Solution:
Event: India vs Australia
Market: Match Winner
India odds: 1.85
Australia odds: 2.05
Total stake India: ₹75,00,000
Total stake Australia: ₹35,00,000
Liability India: ₹63,75,000
Liability Australia: ₹36,75,000
Suggested action:
- Lower India odds to 1.78
- Raise Australia odds to 2.15
1. Clarify product scope.
2. Define functional and non-functional requirements.
3. Draw high-level architecture.
4. Deep dive into bet placement.
5. Deep dive into wallet/ledger.
6. Deep dive into odds update/live betting.
7. Deep dive into settlement.
8. Explain risk, fraud, and compliance.
9. Discuss scaling and consistency.
10. Cover failure scenarios.

Bet should not become accepted unless stake lock succeeds.
Use DB transaction or saga with compensation.
Odds feed goes down
Solution:
Freeze affected markets.
Stop live betting.
Continue showing stale odds as suspended.
Alert traders.
Settlement feed gives wrong result
Solution:
Use official confirmation.
Delay settlement for risky markets.
Support reversal ledger entries.
Manual review.
Redis cache fails
Solution:
Fallback to DB for core flows.
Degrade odds browsing.
Do not accept bets from stale cache.
Kafka lag increases
Solution:
Bet placement can still work using source-of-truth DB.
Analytics/notifications may lag.
Settlement should monitor lag and pause if needed.
23. MVP vs production version
MVP
- User signup
- KYC stub
- Wallet ledger
- Manual deposits
- Pre-match odds
- Bet placement

Production
24. Best final architecture summary
The three most important design decisions are:
1. Ledger-first wallet design
Never treat balance as a casual mutable field.
2. Versioned odds and market state
Every bet must record the exact odds and version accepted.
3. Idempotent settlement
Every settlement and wallet credit must be safe to retry without double-paying.
That is the backbone of a strong betting-app system design answer.
- Manual settlement
- Basic admin panel
- Full KYC/AML
- Payment integrations
- Live odds feeds
- Risk engine
- Automated settlement
- Trader console
- Responsible gambling engine
- Fraud detection
- Regulatory reporting
- Multi-region scaling
Client App
  ↓
API Gateway
  ↓
Auth/User/KYC Services
  ↓
Bet Placement Service ── Risk Engine
  ↓                       ↓
Wallet/Ledger Service    Odds Service
  ↓                       ↑
Payment Service          Sports Data Feed
  ↓                       ↓
Settlement Service ← Event Result Service
  ↓
Notifications + Audit + Compliance + Analytics
