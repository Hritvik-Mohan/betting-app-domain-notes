# Core Domain Knowledge

_Source: Betting App Overview.pdf. This file is a domain-based chunk extracted and cleaned from the uploaded document._

---

What is the core domain knowledge do I need to get?

For this system, core domain knowledge means understanding how the betting
business works before touching architecture or code.
Think of it in 8 buckets.
1. Betting primitives
You need to understand the basic objects in the domain:
Term
Meaning
Event
A real-world match/race/game, e.g. India vs Australia
Market
A bettable question, e.g. “Who wins?”
Selection
One possible answer, e.g. India, Australia, Draw
Odds
Price offered for a selection
Stake
Amount user bets
Payout
Total amount returned if bet wins
Profit
Payout minus stake
Bet slip
User’s selected bets before confirmation
Accepted bet
Bet confirmed by the system
Settlement
Final decision: won, lost, void, half-won, etc.
Example:
This is the vocabulary everything else builds on.
2. Odds and probability
This is the most important math domain.
Event: India vs Australia
Market: Match Winner
Selections: India / Australia
Odds: India 1.85, Australia 2.05
Stake: ₹1,000 on India
Potential payout: ₹1,850
Potential profit: ₹850

You need to know:
Core formula:
Example:
But bookmakers do not usually offer fair odds. They add margin.
Example:
That margin is one of the operator’s main revenue sources.
3. Betting market types
You need to understand what users are actually betting on.
Core markets
Market
Meaning
Match winner / moneyline
Who wins the event
Draw no bet
Bet void if draw happens
Decimal odds
Fractional odds
American odds
Implied probability
Fair odds
Bookmaker margin
Overround / vig / juice
Favourite-longshot bias
Implied probability = 1 / decimal odds
Odds 2.00 = 50% implied probability
Odds 1.50 = 66.67% implied probability
Odds 4.00 = 25% implied probability
Team A odds = 1.90 → 52.63%
Team B odds = 1.90 → 52.63%
Total implied probability = 105.26%
Bookmaker margin = 5.26%

Market
Meaning
Double chance
Cover two outcomes
Handicap / spread
Give one side an artificial advantage/disadvantage
Over/under / totals
Bet above or below a number
Correct score
Exact final score
Both teams to score
Whether both teams score
Player props
Player-specific outcomes
Outright winner
Tournament/league winner
Parlay / accumulator
Multiple bets combined
System bet
Combination subsets of multiple picks
Cash-out
Early settlement before event ends
Examples:
Without knowing market types, it is hard to design market schemas, settlement rules,
odds feeds, and risk controls.
4. Bet lifecycle and settlement rules
This is core product logic.
A bet is not just “placed” and “done.” It moves through states.
Over 2.5 goals
India -1.5 handicap
Player to score 50+ runs
Team A to win first half
Correct score 2-1
Created
Pending acceptance
Accepted
Open
Settlement pending
Won

You need to understand:
Concept
Meaning
Accepted
Operator has confirmed the bet
Rejected
Odds changed, market closed, risk rejected, or user
invalid
Void
Stake returned
Push
Tie/no win/no loss, common in spread/totals
Half-won / half-lost
Asian handicap style settlements
Dead heat
Shared winning outcome, common in racing
Rule 4 deductions
Racing payout adjustment after horse withdrawal
Abandoned event
Event cancelled/interrupted
Result correction
Official result changes after settlement
This matters because settlement is where real money moves.
For example:
But:
Lost
Void
Half-won
Half-lost
Cashed out
Settled
Cancelled
Bet: Over 2.5 goals
Final score: 2-1
Total goals = 3
Bet wins
Bet: Over 3.0 goals
Final score: 2-1
Total goals = 3
Bet is void/push
Stake returned

5. Sports-specific domain knowledge
Every sport has different market logic.
Cricket
Learn:
Cricket is complex because weather and format matter a lot.
Football/soccer
Learn:
Tennis
Learn:
Match winner
Toss winner
Innings runs
Player runs
Player wickets
Over-by-over markets
Rain rules
DLS method
Abandoned/no result
Super over rules
1X2
Asian handicap
Over/under goals
Both teams to score
Correct score
First goal scorer
Red cards
VAR suspensions
Extra time vs regular time
Match winner
Set winner
Game winner
Point-by-point state
Retirement rules
Tie-breaks
Best of 3 vs best of 5

Horse racing
Learn:
Domain rules differ by sport. Settlement logic must encode these rules precisely.
6. Bookmaking and trading
This is the operator-side domain.
You need to know how bookmakers think.
Concept
Meaning
Book
Total exposure across outcomes
Balanced book
Operator profits or loses less regardless of outcome
Liability
How much operator may have to pay
Exposure
Financial risk on a market/event
Sharp money
Bets from skilled/profitable bettors
Public money
Casual bettor flow
Line movement
Odds changing over time
Closing line
Final odds before event starts
Steam move
Rapid market-wide odds movement
Hedging
Reducing risk elsewhere
Layoff betting
Operator places offsetting bets
Win/place/show
Each-way betting
Pari-mutuel pools
Fixed odds racing
Dead heat
Non-runner
Rule 4 deductions
Exotic bets

Concept
Meaning
Limit setting
Max allowed stake/payout
The operator does not simply ask, “Who will win?”
It asks:
This is central to the Risk Engine.
7. Live betting domain
Live betting has its own domain knowledge.
You need to understand:
Examples of suspension triggers:
Sport
Suspension trigger
Football
Goal, penalty, red card, VAR
Cricket
Wicket, six, rain delay, review
Tennis
Point in progress, medical timeout
Basketball
Final seconds, foul review
What is the true probability?
What odds should we offer?
What margin do we want?
How much exposure do we already have?
Who is placing this bet?
Can this bettor exploit us?
Should we accept, reject, or reduce stake?
Suspension events
Bet delay
Stale odds
Latency abuse
Courtsiding
Dangerous attacks
VAR/review events
Feed delay
Feed correction
Manual trader intervention

Sport
Suspension trigger
Racing
Race off, photo finish, inquiry
Live betting is not just “update odds fast.” It is also:
That is why odds versioning, market suspension, and bet delay are domain-critical.
8. Payments, wallet, and gambling finance
You need betting-specific finance knowledge.
Important concepts:
Example:
Bonus terms can affect wallet logic:
Do not accept bets when the world has changed but the app has not caught up.
Cash balance
Bonus balance
Locked stake
Withdrawable balance
Non-withdrawable bonus
Turnover requirement
Pending withdrawal
Chargeback
Refund
Operator liability
Gross Gaming Revenue
Net Gaming Revenue
Hold percentage
User deposits ₹1,000
Gets ₹500 bonus
Cash balance = ₹1,000
Bonus balance = ₹500
Withdrawable balance may still be ₹1,000 or less depending on rules
Deposit match bonus
Free bet
Bonus stake not returned
Minimum odds condition
Wagering requirement

This is why wallet design for betting is more complex than a normal wallet.
9. Compliance and responsible gambling
For a real-money app, this is core domain, not optional.
You need to know:
A user may be blocked even if they have money and the market is open, because:
This domain directly affects bet placement, deposit, withdrawal, marketing, and account
status.
10. Fraud and abuse domain
You need to understand how users attack these systems.
Common abuse patterns:
Expiry date
Restricted markets
KYC
KYB
AML
Age verification
Sanctions screening
PEP screening
Geolocation
Self-exclusion
Deposit limits
Loss limits
Session limits
Cooling-off periods
Reality checks
Suspicious activity reporting
Responsible gambling intervention
KYC failed
User is underage
Location is not allowed
User self-excluded
Daily deposit limit exceeded
AML review pending
Account flagged for fraud

Abuse
Meaning
Bonus abuse
Creating accounts or patterns to exploit promotions
Multi-accounting
Same user using many accounts
Arbitrage betting
Betting all outcomes across books for locked profit
Matched betting
Using bonuses to create low-risk profit
Courtsiding
Exploiting live data delay
Chip dumping
Moving money through poker
Payment fraud
Stolen cards, chargebacks
Account takeover
Fraudster controls user account
Money laundering
Moving funds through betting activity
Collusion
Multiple users coordinating
This impacts:
11. Casino domain, if included
If you include casino games, learn these:
Risk scoring
Withdrawal review
Bonus eligibility
Stake limits
Account linking
Device fingerprinting
Manual review tools
RNG
RTP
House edge
Volatility
Hit frequency
Paytable
Reel strips
Bonus rounds
Max win

Casino domain is different from sportsbook domain.
Sportsbook:
Casino:
12. Exchange and pari-mutuel domain, if included
These are separate betting models.
Betting exchange
Learn:
Pari-mutuel / tote
Learn:
Game certification
Provably fair seeds
Predict real-world events.
Price uncertainty.
Manage exposure.
Generate random outcomes.
Define payout math.
Guarantee long-term house edge.
Certify fairness.
Back
Lay
Order book
Matching
Partial fill
Liquidity
Commission
Exposure netting
Market depth
Pool betting
Takeout
Dividend
Late money
Win/place/show

Sportsbook, exchange, and pari-mutuel should not be designed as the same product
internally.
13. The core domain model you should know
At minimum, understand these entities:
For parlays, add:
For live betting, add:
Exotics
Pool settlement
User
Account status
Wallet
Ledger entry
Event
Sport
Competition
Participant
Market
Selection
Odds
Odds version
Bet
Bet leg
Bet slip
Settlement
Result
Risk decision
Promotion
Limit
Audit event
Bet
  └── Bet legs
        ├── Event
        ├── Market
        ├── Selection
        └── Odds
Match state
Market status
Suspension reason
Feed event

14. The most important domain workflows
Master these workflows.
Bet placement
Settlement
Live odds update
Withdrawal
Odds version
Trader override
User selects market
→ User enters stake
→ System calculates potential payout
→ User submits bet
→ Validate account
→ Validate market
→ Validate odds version
→ Validate wallet
→ Validate risk
→ Lock stake
→ Accept bet
Official result arrives
→ Determine market outcome
→ Find open bets
→ Apply settlement rules
→ Move bet to won/lost/void
→ Update ledger
→ Notify user
Feed event arrives
→ Match state updates
→ Model recalculates probability
→ Odds engine adds margin
→ Risk engine adjusts exposure
→ Market version changes
→ Clients receive odds update
User requests withdrawal
→ Check balance

15. The shortest possible domain-learning checklist
Start with these 20:
If you understand these deeply, the system design becomes much easier.
→ Check KYC
→ Check AML/fraud
→ Check bonus restrictions
→ Approve/reject/manual review
→ Send payment
→ Reconcile
1. Event
2. Market
3. Selection
4. Odds
5. Stake
6. Payout
7. Implied probability
8. Overround
9. Bet lifecycle
10. Settlement rules
11. Void/push/half-win
12. Live betting suspension
13. Bet delay
14. Book/exposure/liability
15. Risk limits
16. Bonus/wagering requirements
17. Wallet balances
18. KYC/AML
19. Responsible gambling limits
20. Fraud/abuse patterns
