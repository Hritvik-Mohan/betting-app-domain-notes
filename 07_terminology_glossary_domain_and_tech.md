# Terminology Glossary - Domain and Tech

_Source: Betting App Overview.pdf. This file is a domain-based chunk extracted and cleaned from the uploaded document._

---

What are the terminologies I need to know and
understand in this industry and domain and also from the
tech or architecture perspective?
Below is a glossary split into two parts:

1. Betting/gambling industry terminology
2. Technology/system architecture terminology
The key idea from the design we discussed is that a betting system is not just a normal
marketplace app. It combines real-money wallet correctness, odds versioning, risk
controls, settlement accuracy, fraud detection, and compliance.
1. Core betting domain terms
Term
Meaning
Event
A real-world game, match, race, or contest. Example:
India vs Australia.
Sport
Category of events, e.g. cricket, football, tennis, horse
racing.
League / Competition
Organized tournament or competition, e.g. IPL, Premier
League, Wimbledon.
Participant
Team, player, horse, driver, or competitor in an event.
Market
A bettable question on an event. Example: “Who will
win?”
Selection
One possible answer in a market. Example: India,
Australia, Draw.
Bet
A confirmed wager placed by a user.
Bet slip
Temporary basket of selections before the user
confirms the bet.
Stake
Amount of money risked by the user.
Payout
Total amount returned if the bet wins, usually stake
plus profit.
Profit / Winnings
Payout minus original stake.
Liability
Amount the operator may need to pay if a bet wins.
Exposure
Total financial risk the operator has on an event,
market, or outcome.
Settlement
Final process of marking a bet as won, lost, void, etc.

Term
Meaning
Result
Official outcome used for settlement.
Example:
2. Odds and pricing terminology
Term
Meaning
Odds
Price offered for a bet. Shows how much the user can
win.
Decimal odds
Common format where payout = stake × odds.
Example: 1.85.
Fractional odds
UK-style odds. Example: 5/2.
American odds
US-style odds. Example: +150 or -200.
Implied probability
Probability implied by the odds.
Fair odds
Odds without bookmaker margin.
True probability
Operator/model’s estimate of actual chance.
Overround
Total implied probability above 100%; represents
bookmaker margin.
Vig / Juice
Operator’s built-in commission or margin.
Margin
Operator edge built into odds.
Line
The price or number offered in a market.
Line movement
Odds changing over time.
Event: India vs Australia
Market: Match Winner
Selections: India / Australia
Stake: ₹1,000 on India
Odds: 1.85
Payout if India wins: ₹1,850
Profit: ₹850

Term
Meaning
Closing line
Final odds before event starts.
Steam move
Fast odds movement across the market, often due to
sharp money.
Favourite
Outcome expected to win, usually lower odds.
Underdog
Outcome less likely to win, usually higher odds.
Favourite-longshot bias
Tendency for longshots to be overpriced and favourites
underpriced in some markets.
Core formula:
Example:
3. Market type terminology
Term
Meaning
Moneyline / Match winner
Bet on who wins.
1X2
Football market: home win, draw, away win.
Draw no bet
Stake refunded if match ends in draw.
Double chance
Bet covers two of three outcomes.
Spread / Handicap
Artificial advantage/disadvantage applied to one side.
Asian handicap
Handicap market that can produce half-win, half-loss,
or void outcomes.
Over/Under / Totals
Bet whether total score/runs/goals exceeds a line.
Implied probability = 1 / decimal odds
Odds 2.00 = 50% implied probability
Odds 1.50 = 66.67% implied probability
Odds 4.00 = 25% implied probability

Term
Meaning
Prop bet
Bet on a specific event or player statistic.
Player prop
Player-specific prop, e.g. player to score 50+ runs.
Correct score
Bet on exact final score.
Both teams to score
Football market on whether both teams score.
Outright
Bet on tournament/league winner.
Futures
Long-term outcome bet, similar to outright.
Parlay / Accumulator
Multiple selections combined; all must win.
System bet
Multiple combinations of selections.
Each-way bet
Common in racing; part win bet, part place bet.
Win/place/show
Racing terms for finishing 1st, top 2/3, or top 3.
Exotic bet
Complex racing bet, e.g. exacta, trifecta, superfecta.
4. Bet lifecycle terminology
Term
Meaning
Created
Bet request has been initiated.
Pending acceptance
Bet is being validated.
Accepted
Operator has confirmed the bet.
Rejected
Bet was not accepted.
Open
Bet is active and waiting for result.
Suspended
Market temporarily not accepting bets.
Won
Bet outcome won.
Lost
Bet outcome lost.

Term
Meaning
Void
Bet cancelled and stake returned.
Push
Tie/no-win/no-loss result; stake returned.
Half-won
Part of stake wins, part is refunded.
Half-lost
Part of stake loses, part is refunded.
Cashed out
User exits the bet before final result.
Cancelled
Bet invalidated before normal settlement.
Settlement pending
Result known but payout processing not complete.
Settled
Final state; ledger entries completed.
Resettled
Bet settled again due to correction or dispute.
A strong system should treat this as a strict state machine, as described in the uploaded
design.
5. Live betting terminology
Term
Meaning
Live betting / In-play betting
Betting while the event is happening.
Pre-match betting
Betting before the event starts.
Bet delay
Intentional delay before accepting live bets.
Suspension trigger
Event that causes market suspension, e.g. goal, wicket,
red card.
Dangerous event
Live event that can instantly change odds.
Stale odds
Odds that no longer reflect current match state.
Latency abuse
Exploiting delay between real event and app update.

Term
Meaning
Courtsiding
Someone at venue uses faster information to exploit
live odds.
Feed delay
Delay in sports data provider feed.
Feed correction
Provider corrects a previous data point or result.
Trader override
Human operator manually changes odds or market
status.
Market version
Version number of current odds/market state.
Odds version
Exact odds snapshot accepted for a bet.
Important design concept:
This is one of the core design principles from the earlier system design.
6. Bookmaking and risk terminology
Term
Meaning
Book
Operator’s total position across outcomes.
Balanced book
Bets are distributed so operator has low risk regardless
of outcome.
Unbalanced book
One outcome creates large operator risk.
Exposure
Total amount at risk.
Liability
Amount operator may owe if outcome wins.
Max stake
Maximum amount user can bet.
Max payout
Maximum possible payout allowed.
Market limit
Max allowed exposure for a market.
Every accepted bet should record the exact odds version accepted.

Term
Meaning
User limit
User-specific stake/payout restriction.
Sharp bettor
Skilled bettor likely to find mispriced odds.
Recreational bettor
Casual bettor.
Public money
Bets from casual users, often on popular teams.
Sharp money
Bets from skilled users or syndicates.
Hedging
Reducing risk by taking opposite position elsewhere.
Layoff betting
Bookmaker places an offsetting bet with another
bookmaker/exchange.
Arbitrage
Betting all outcomes across platforms to lock profit.
Closing line value, CLV
Whether user beat the final market price. Used to
detect sharp users.
Liability formula:
For ₹1,000 at 1.85:
7. Wallet and payment terminology
Term
Meaning
Wallet
User’s money account inside the platform.
Cash balance
Real deposited/withdrawable funds.
Bonus balance
Promotional funds with restrictions.
Locked balance
Stake reserved for open bets.
Liability = stake × (odds - 1)
Liability = 1000 × 0.85 = ₹850
Total payout = ₹1,850

Term
Meaning
Withdrawable balance
Amount user can withdraw.
Non-withdrawable balance
Bonus or restricted funds.
Ledger
Immutable record of all money movements.
Ledger entry
Individual debit/credit transaction.
Double-entry accounting
Every money movement has matching debit and credit.
Deposit
Money added by user.
Withdrawal
Money removed by user.
Stake lock
Moving stake from available balance to locked balance.
Refund
Returning stake to user.
Payout credit
Crediting winnings after a bet wins.
Chargeback
Payment reversal by bank/card provider.
Reconciliation
Matching internal ledger with payment provider
records.
Payment webhook
Async notification from payment provider.
Idempotency key
Unique key to prevent duplicate payment/bet
processing.
Most important principle:
The uploaded design specifically emphasizes ledger-first wallet design and idempotent
settlement.
8. Bonus and promotion terminology
Do not treat balance as a simple mutable number.
Use an immutable ledger.

Term
Meaning
Signup bonus
Promotional bonus for new users.
Deposit match
Operator matches part of user deposit.
Free bet
Bet token where stake may not be returned.
Odds boost
Temporarily improved odds.
Cashback
Partial return of losses.
Loss rebate
Refund or bonus after losses.
Wagering requirement
Amount user must bet before withdrawal.
Turnover requirement
Same as wagering requirement.
Minimum odds condition
Bonus only counts on bets above certain odds.
Bonus abuse
Exploiting promotions unfairly.
Bonus expiry
Time limit for bonus use.
Restricted market
Market excluded from bonus use.
Example:
9. Casino-specific terminology
Term
Meaning
RNG
Random Number Generator.
RTP
Return to Player; long-term expected return percentage.
House edge
Operator’s long-term mathematical advantage.
Volatility
How swingy a game is.
Deposit ₹1,000, get ₹1,000 bonus.
Wagering requirement: 10x.
User may need to place ₹10,000 worth of qualifying bets before withdrawing bonu

Term
Meaning
Hit frequency
How often any win occurs.
Paytable
Mapping of outcomes to payouts.
Reel strips
Symbol arrangement for slots.
Bonus round
Special game feature or mode.
Max win
Maximum possible payout.
Provably fair
Cryptographic method to verify randomness in some games.
Server seed
Operator-side random seed.
Client seed
User-side seed.
Nonce
Number used once in randomness generation.
10. Exchange and pari-mutuel terminology
Betting exchange
Term
Meaning
Back
Bet for an outcome to happen.
Lay
Bet against an outcome.
Order book
List of back/lay offers.
Matching engine
System that matches opposing bets.
Partial fill
Only part of bet matched.
Liquidity
Available money to match bets.
Commission
Fee charged by exchange.
Market depth
Amount available at different odds levels.
Exposure netting
Calculating user liability across related positions.

Pari-mutuel / tote
Term
Meaning
Pool
Total money bet into a market.
Takeout
Operator cut from the pool.
Dividend
Payout per winning unit.
Tote
Pari-mutuel betting system.
Late money
Bets arriving near race start that shift dividends.
Dead heat
Multiple participants tied.
Non-runner
Horse withdrawn from race.
Rule 4
Racing deduction rule after withdrawal.
11. Compliance and responsible gambling terminology
Term
Meaning
KYC
Know Your Customer; identity verification.
KYB
Know Your Business; business verification.
AML
Anti-Money Laundering.
CDD
Customer Due Diligence.
EDD
Enhanced Due Diligence for high-risk users.
PEP
Politically Exposed Person.
Sanctions screening
Checking user against restricted lists.
Source of funds
Verifying where user’s money came from.
Geolocation
Ensuring user is in legal jurisdiction.
Self-exclusion
User blocks themselves from gambling.

Term
Meaning
Cooling-off period
Temporary break from gambling.
Deposit limit
Max deposit over time period.
Loss limit
Max losses over time period.
Stake limit
Max bet amount.
Reality check
Session duration or spend reminder.
Responsible gambling risk score
Score estimating user harm risk.
Suspicious Activity Report, SAR
Report for suspicious financial activity.
Audit trail
Complete record of user/admin/system actions.
12. Fraud and abuse terminology
Term
Meaning
Multi-accounting
Same person using multiple accounts.
Account takeover, ATO
Fraudster gains control of account.
Bonus abuse
Exploiting promotions.
Matched betting
Using offers to lock low-risk profit.
Arbitrage betting
Exploiting odds differences across platforms.
Syndicate betting
Group coordinating betting activity.
Botting
Automated betting/account activity.
Device fingerprinting
Identifying devices used by users.
IP clustering
Grouping users by network patterns.
Mule account
Account used to move money for someone else.
Payment fraud
Fraudulent deposits/withdrawals.

Term
Meaning
Chargeback fraud
Depositing, betting, then reversing payment.
Match fixing
Manipulating real event outcome.
Integrity monitoring
Detecting suspicious event/market activity.
13. Core architecture terminology
Term
Meaning
API Gateway
Entry point for client requests.
Auth Service
Login, sessions, MFA, tokens.
User Service
User profile, status, account state.
KYC Service
Identity and age verification.
Wallet Service
User balances and money movement.
Ledger Service
Immutable accounting records.
Odds Service
Calculates/publishes odds.
Bet Placement Service
Accepts/rejects bet requests.
Risk Engine
Evaluates exposure, limits, fraud, user risk.
Settlement Service
Settles bets after results.
Sports Data Service
Ingests fixtures, scores, results.
Payment Service
Deposits, withdrawals, payment provider integration.
Promotion Service
Bonuses, free bets, wagering rules.
Responsible Gambling Service
Limits, exclusions, harm detection.
Notification Service
Emails, push, SMS, in-app alerts.
Admin / Trading Console
Internal tool for operators/traders.

Term
Meaning
Audit Service
Records actions for compliance and disputes.
14. Distributed systems terminology
Term
Meaning
Microservice
Independently deployable service.
Monolith
Single application containing many modules.
Event-driven architecture
Services communicate via events.
Message broker
Kafka, RabbitMQ, Pub/Sub-style event transport.
Topic / Queue
Channel for messages/events.
Producer
Service publishing events.
Consumer
Service reading events.
Idempotency
Safe to retry without duplicate effect.
Exactly-once processing
Desired behavior where action happens once; usually
achieved through idempotency and transactions.
At-least-once delivery
Message may be delivered more than once.
Eventual consistency
Systems become consistent after delay.
Strong consistency
Reads/writes reflect latest committed state.
Saga pattern
Coordinates multi-service transaction with
compensating actions.
Outbox pattern
Stores events in DB before publishing reliably.
CQRS
Separate command/write model from query/read
model.
Event sourcing
Store state changes as events.

Term
Meaning
Backpressure
Slowing input when system is overloaded.
Circuit breaker
Stop calling failing dependency temporarily.
Retry policy
Rules for retrying failed operations.
Dead letter queue, DLQ
Queue for failed messages.
15. Database and storage terminology
Term
Meaning
Relational database
SQL DB, good for wallet/bets/settlement.
Transaction
Atomic group of DB operations.
ACID
Atomicity, Consistency, Isolation, Durability.
Row-level lock
Lock specific row during update.
Optimistic locking
Version-based conflict detection.
Pessimistic locking
Lock before modifying.
Unique constraint
Prevents duplicate rows.
Index
Speeds queries.
Partitioning
Split large tables for scale.
Read replica
Copy of database for read traffic.
Cache
Fast temporary storage, e.g. Redis.
Cache invalidation
Keeping cache fresh.
Write-ahead log
DB durability log.
Data warehouse
Analytics storage.
Object storage
Stores files, documents, exports.

Term
Meaning
Immutable log
Append-only history of changes.
16. Real-time architecture terminology
Term
Meaning
WebSocket
Two-way real-time connection with client.
Server-Sent Events, SSE
Server pushes updates to client.
Polling
Client repeatedly asks for updates.
Pub/Sub
Publish-subscribe messaging model.
Fanout
Sending one update to many users.
Hot market
Very popular market with heavy traffic.
Low latency
Minimal delay.
P99 latency
99th percentile response time.
Jitter
Variation in latency.
Heartbeat
Signal to keep/check connection alive.
Replay
Reprocessing previous events.
Ordering guarantee
Ensuring events are processed in correct sequence.
17. Security terminology
Term
Meaning
MFA
Multi-factor authentication.
RBAC
Role-based access control.
ABAC
Attribute-based access control.

Term
Meaning
JWT
Token format commonly used for auth.
OAuth
Authorization protocol.
Session management
Handling logged-in user sessions.
Encryption in transit
TLS/HTTPS.
Encryption at rest
Encrypt stored data.
Secrets management
Securely store API keys/passwords.
WAF
Web Application Firewall.
Rate limiting
Limit requests to prevent abuse.
Bot detection
Identify automated activity.
Audit logging
Record sensitive actions.
Least privilege
Give users/services minimum needed access.
PII
Personally identifiable information.
18. Observability and operations terminology
Term
Meaning
Logging
Recording application events.
Metrics
Numeric system measurements.
Tracing
Track request across services.
OpenTelemetry
Standard for traces/metrics/logs.
SLO
Service Level Objective.
SLA
Service Level Agreement.
SLI
Service Level Indicator.

Term
Meaning
Alerting
Notify team when system breaks.
Runbook
Step-by-step incident guide.
Incident response
Handling production failures.
Reconciliation job
Checks internal records vs external systems.
Audit export
Compliance/reporting file.
Data retention
How long data is stored.
Disaster recovery
Recovering after major outage.
RPO
Recovery Point Objective; acceptable data loss.
RTO
Recovery Time Objective; acceptable recovery time.
19. Data and analytics terminology
Term
Meaning
Handle
Total amount wagered.
GGR
Gross Gaming Revenue = stakes minus winnings paid.
NGR
Net Gaming Revenue after bonuses, taxes, fees.
Hold percentage
GGR / handle.
ARPU
Average revenue per user.
LTV
Lifetime value.
CAC
Customer acquisition cost.
Churn
Users who stop using product.
Retention
Users who keep returning.
Cohort
Group of users analyzed together.

Term
Meaning
Segmentation
Grouping users by behavior.
Risk score
Score estimating fraud, AML, or responsible-gambling
risk.
CLV / LTV model
Predicts user lifetime value.
Anomaly detection
Detect unusual activity.
20. The must-know shortlist
Learn these first.
Betting domain
Tech architecture
Event
Market
Selection
Odds
Stake
Payout
Implied probability
Overround
Bet lifecycle
Settlement
Void/push/half-win
Live betting
Market suspension
Odds version
Exposure
Liability
Sharp bettor
Bonus abuse
KYC/AML
Responsible gambling
API Gateway
Microservices
Wallet service
Ledger
Double-entry accounting

The three most important combined concepts
Idempotency
Database transactions
Row-level locking
Event-driven architecture
Kafka/RabbitMQ
Redis
WebSockets
Outbox pattern
Saga pattern
State machine
Audit logs
Strong consistency
Eventual consistency
Observability
1. Odds versioning
   The user must get exactly the odds accepted at bet time.
2. Ledger-first wallet
   Money movement must be immutable, auditable, and idempotent.
3. Settlement state machine
   Bet outcomes must be processed exactly once and be reversible through audit-
