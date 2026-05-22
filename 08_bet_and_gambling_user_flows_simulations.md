# Bet and Gambling User Flows and Simulations

_Source: Betting App Overview.pdf. This file is a domain-based chunk extracted and cleaned from the uploaded document._

---

Can you give me some examples of how these bets or
gambles work? Like actual simulations or like a all kinds
of user flows, happy, edge cases, and not happy,
everything
Below are practical examples and simulations for how betting/gambling flows work from
both the user perspective and the system perspective. This connects directly to the
earlier design: wallet correctness, odds versioning, risk controls, settlement accuracy,
and idempotent payouts are the core hard parts.
1. Fixed-odds sportsbook example: match winner
Scenario
Event: India vs Australia
Market: Match Winner

User bets ₹1,000 on India.
Selection
Odds
India
1.85
Australia
2.05
User calculation
Happy path flow
Internal state changes
Ledger simulation
Stake = ₹1,000
Odds = 1.85
Potential payout = 1000 × 1.85 = ₹1,850
Potential profit = ₹1,850 - ₹1,000 = ₹850
User opens app
→ Sees India odds 1.85
→ Enters stake ₹1,000
→ App shows potential payout ₹1,850
→ User taps Place Bet
→ System checks KYC, wallet, limits, market status
→ System locks ₹1,000
→ Bet is accepted
→ India wins
→ Settlement engine marks bet WON
→ Wallet credits ₹1,850
→ User sees settled bet
Wallet before bet:
Cash balance = ₹5,000
Locked balance = ₹0
After bet accepted:
Cash balance = ₹4,000
Locked balance = ₹1,000
After India wins:
Cash balance = ₹5,850
Locked balance = ₹0

Step
Debit
Credit
Amount
Bet placed
User cash
Locked stake
₹1,000
Bet won
Locked stake
User cash
₹1,000
Payout profit
Operator liability
User cash
₹850
Final user balance: ₹5,850.
2. Losing bet example
Same event. User bets ₹1,000 on India at 1.85, but Australia wins.
Flow
Wallet
Ledger
Step
Debit
Credit
Amount
Bet placed
User cash
Locked stake
₹1,000
Bet lost
Locked stake
Operator revenue
₹1,000
User places ₹1,000 on India
→ Stake locked
→ Event finishes
→ Australia wins
→ Settlement engine marks bet LOST
→ Locked stake moves to operator revenue
Before bet:
Cash balance = ₹5,000
Locked balance = ₹0
After bet:
Cash balance = ₹4,000
Locked balance = ₹1,000
After loss:
Cash balance = ₹4,000
Locked balance = ₹0

Final user balance: ₹4,000.
3. Odds changed edge case
Scenario
User sees India at 1.85, enters ₹1,000, and taps Place Bet. But before the request
reaches the backend, odds change to 1.75.
Bet request
Current backend market state
Possible system behaviors
Option A: Reject and re-quote
Option B: Accept only if odds improved
If user requested 1.85 and current odds became 1.90, the system may accept because
the user gets better odds.
{
  "market_id": "match_winner_123",
  "selection_id": "india",
  "stake": 1000,
  "odds": 1.85,
  "odds_version": 84
}
{
  "market_id": "match_winner_123",
  "selection_id": "india",
  "odds": 1.75,
  "odds_version": 85
}
System detects stale odds version
→ Rejects bet
→ App shows: "Odds changed from 1.85 to 1.75"
→ User must accept new odds

Option C: Accept within tolerance
For serious systems, odds versioning is mandatory. Every accepted bet should store
the exact odds version used.
4. Insufficient balance unhappy path
Scenario
User tries to place ₹2,000 bet but has only ₹1,200.
Flow
Response
Important: the system should not create an accepted bet unless the stake lock
succeeds.
Requested odds = 1.85
Current odds = 1.90
User gets better price
→ Bet accepted at 1.90
Requested odds = 1.85
Current odds = 1.84
Tolerance = 1%
System accepts
User selects India at 1.85
→ Enters stake ₹2,000
→ Taps Place Bet
→ Wallet Service checks available cash balance
→ Available balance = ₹1,200
→ Bet rejected
→ No stake locked
{
  "status": "REJECTED",
  "reason": "INSUFFICIENT_BALANCE",
  "available_balance": 1200
}

5. Market suspended unhappy path
Scenario
Football match: Arsenal vs Chelsea
Market: Match Winner
User tries to bet during a penalty review.
Flow
Response
Why this matters:
6. Over/under bet example
Scenario
Football match: Barcelona vs Real Madrid
Market: Total Goals Over/Under 2.5
Selection
Odds
Over 2.5 goals
1.90
User sees Arsenal odds 2.10
→ VAR penalty review starts
→ Sports feed sends dangerous event
→ Market status becomes SUSPENDED
→ User taps Place Bet
→ Backend rejects bet because market is suspended
{
  "status": "REJECTED",
  "reason": "MARKET_SUSPENDED",
  "message": "Market temporarily unavailable"
}
If the system accepts bets during a goal, red card, wicket, penalty, or VAR mom
users with faster information can exploit stale odds.

Selection
Odds
Under 2.5 goals
1.95
User bets ₹1,000 on Over 2.5.
Settlement cases
Final score
Total goals
Result
2-1
3
Bet wins
1-1
2
Bet loses
3-0
3
Bet wins
0-0
0
Bet loses
Winning simulation
Flow
7. Over/under push example
Some lines use whole numbers, such as Over 3.0.
Scenario
Market: Over/Under 3.0 goals
User bets ₹1,000 on Over 3.0
Stake = ₹1,000
Odds = 1.90
Payout = ₹1,900
Profit = ₹900
User places Over 2.5
→ Match ends 2-1
→ Total goals = 3
→ Settlement rule: 3 > 2.5
→ Bet WON
→ User credited ₹1,900

Final score: 2-1
Total goals: 3
Result
Wallet
8. Handicap bet example
Scenario
Cricket match: India vs Australia
Market: India -20.5 runs
User bets ₹1,000 at odds 1.90.
This means India must win by more than 20.5 runs.
Settlement examples
Actual result
Bet result
India wins by 35 runs
Win
India wins by 21 runs
Win
India wins by 20 runs
Loss
India loses
Loss
Total goals = line
Bet is PUSH / VOID
Stake returned
No profit, no loss
Before bet:
Cash = ₹5,000
After bet:
Cash = ₹4,000
Locked = ₹1,000
After push:
Cash = ₹5,000
Locked = ₹0

Flow
9. Asian handicap half-win example
Scenario
Football market: Team A -0.25
User stake: ₹1,000
Odds: 2.00
A -0.25 means the stake is split:
If Team A wins
Both parts win.
If match draws
Team A 0 part is void: ₹500 returned
Team A -0.5 part loses: ₹500 lost
This is called a half-loss.
10. Parlay / accumulator example
Scenario
User bets India -20.5
→ India wins by 25 runs
→ 25 > 20.5
→ Bet WON
→ Payout = ₹1,000 × 1.90 = ₹1,900
₹500 on Team A 0
₹500 on Team A -0.5
Payout = ₹1,000 × 2.00 = ₹2,000
Profit = ₹1,000
Final return = ₹500
Net loss = ₹500

User combines 3 bets:
Leg
Selection
Odds
1
India wins
1.80
2
Arsenal wins
2.00
3
Nadal wins
1.50
Stake: ₹1,000
Combined odds
Happy path
Unhappy path
Edge case: one leg void
If India match is abandoned and that leg is void:
Combined odds = 1.80 × 2.00 × 1.50 = 5.40
Potential payout = ₹1,000 × 5.40 = ₹5,400
Potential profit = ₹4,400
India wins
→ Arsenal wins
→ Nadal wins
→ All legs won
→ Parlay WON
→ User receives ₹5,400
India wins
→ Arsenal draws/loses
→ Nadal wins
→ One leg lost
→ Entire parlay LOST
→ User loses ₹1,000
Original odds = 1.80 × 2.00 × 1.50 = 5.40
Void leg removed
New odds = 2.00 × 1.50 = 3.00
Payout = ₹1,000 × 3.00 = ₹3,000

11. Cash-out example
Scenario
User bets ₹1,000 on India at 2.00.
During the match, India becomes very likely to win. Current live odds for India become
1.20.
The app offers cash-out.
Approximate cash-out logic
The operator may apply margin and offer:
User flow
Edge case
User taps cash out at ₹1,600, but odds change before confirmation.
Cash-out should be versioned like odds.
Potential payout = ₹2,000
Potential profit = ₹1,000
Current value of bet ≈ potential payout / current odds
Current value ≈ 2000 / 1.20 = ₹1,666.67
Cash-out offer = ₹1,600
User places ₹1,000 at 2.00
→ India starts winning
→ App offers cash out ₹1,600
→ User accepts
→ Bet state becomes CASHED_OUT
→ Wallet credits ₹1,600
→ Final match result no longer matters for user
Cash-out offer version = 44
Current cash-out version = 45
New offer = ₹1,450
System rejects old offer
→ User must accept new offer

12. Live betting simulation
Scenario
Football match: Team A vs Team B
Initial odds:
Time
Score
Team A
Draw
Team B
0 min
0-0
2.20
3.30
3.00
20 min
1-0
1.55
3.80
6.00
70 min
1-1
2.80
2.20
3.20
85 min
2-1
1.15
6.50
18.00
User flow
Why rejected?
Because the state changed:
Correct response:
User opens live market at 20 min
→ Sees Team A odds 1.55
→ Enters ₹2,000
→ Goal alert arrives before bet reaches backend
→ Market suspended
→ Odds recalculated
→ Bet rejected
User saw:
Score = 1-0
Odds version = 105
Backend now has:
Score = 1-1
Odds version = 106
Market status = SUSPENDED

13. Risk engine rejection example
Scenario
User wants to bet ₹5,00,000 on India at 1.85.
Current operator exposure:
New bet liability:
Total liability if accepted:
This is below limit, so risk engine may approve.
Now suppose user wants ₹10,00,000.
Risk engine rejects or reduces allowed stake.
Response
{
  "status": "REJECTED",
  "reason": "ODDS_CHANGED_OR_MARKET_SUSPENDED"
}
Existing liability on India = ₹50,00,000
Market liability limit = ₹55,00,000
Stake = ₹5,00,000
Odds = 1.85
Profit liability = 5,00,000 × 0.85 = ₹4,25,000
₹50,00,000 + ₹4,25,000 = ₹54,25,000
New liability = 10,00,000 × 0.85 = ₹8,50,000
Total liability = ₹58,50,000
Limit = ₹55,00,000
{
  "decision": "PARTIAL_APPROVAL",
  "requested_stake": 1000000,
  "max_allowed_stake": 588235,

Why ₹5,88,235?
14. Duplicate bet request edge case
Scenario
User taps Place Bet. Network is slow. User taps again.
Two identical requests reach backend.
Bad system behavior
Correct system behavior
Use idempotency key.
Flow
  "reason": "MARKET_LIABILITY_LIMIT"
}
Remaining allowed liability = ₹5,00,000
Odds profit component = 0.85
Max stake = 5,00,000 / 0.85 = ₹5,88,235
Request 1 accepted
Request 2 also accepted
User accidentally places same bet twice
Wallet locks double stake
{
  "market_id": "m123",
  "selection_id": "india",
  "stake": 1000,
  "odds": 1.85,
  "idempotency_key": "user123-betslip456"
}
Request 1 arrives
→ Bet accepted
→ idempotency_key stored

Response to second request
15. Payment deposit happy path
Scenario
User deposits ₹2,000.
Flow
Ledger
Debit
Credit
Amount
Payment processor receivable
User cash balance
₹2,000
Wallet
Request 2 arrives
→ System sees same idempotency_key
→ Returns original bet response
→ No duplicate stake lock
{
  "status": "ACCEPTED",
  "bet_id": "bet_789",
  "duplicate": true
}
User selects deposit ₹2,000
→ Payment Service creates payment order
→ User completes payment
→ Payment provider sends webhook: SUCCESS
→ Payment Service verifies webhook signature
→ Wallet Service credits user
→ Ledger records deposit
→ User balance updates
Before deposit:
Cash balance = ₹1,000

16. Payment webhook duplicate edge case
Payment providers may send the same success webhook multiple times.
Bad behavior
Correct behavior
Use payment transaction ID as idempotency key.
Response
17. Payment success but wallet credit fails
Scenario
Payment provider confirms success, but Wallet Service is temporarily down.
Flow
After deposit:
Cash balance = ₹3,000
Webhook 1 credits ₹2,000
Webhook 2 credits ₹2,000 again
User gets ₹4,000
Webhook 1:
payment_id = pay_123
→ Credit wallet
→ Mark pay_123 processed
Webhook 2:
payment_id = pay_123
→ Already processed
→ Ignore safely
{
  "status": "IGNORED",
  "reason": "DUPLICATE_WEBHOOK"
}

Correct design principle
18. Withdrawal happy path
Scenario
User has ₹10,000 withdrawable balance and requests ₹5,000 withdrawal.
Flow
Wallet
Payment webhook received
→ Payment marked SUCCESS
→ Wallet credit attempt fails
→ Event goes to retry queue
→ System retries wallet credit
→ Wallet eventually credited
→ Reconciliation job confirms match
Never lose the payment event.
Do not rely only on synchronous wallet credit.
Use durable storage and retry.
User requests withdrawal ₹5,000
→ Check KYC complete
→ Check AML risk
→ Check bonus restrictions
→ Check withdrawable balance
→ Lock withdrawal amount
→ Send payout request
→ Payment provider confirms success
→ Ledger finalizes withdrawal
Before:
Cash balance = ₹10,000
Pending withdrawal = ₹0
After request:
Cash balance = ₹5,000
Pending withdrawal = ₹5,000
After payout success:

19. Withdrawal unhappy path: AML review
Scenario
User deposits ₹1,00,000, places one very low-risk bet, then immediately requests
withdrawal.
This may trigger AML review.
Flow
Response
20. Bonus flow example
Scenario
User deposits ₹1,000 and gets ₹1,000 bonus.
Bonus condition:
Cash balance = ₹5,000
Pending withdrawal = ₹0
User requests withdrawal
→ AML engine checks behavior
→ Pattern looks suspicious
→ Withdrawal status = MANUAL_REVIEW
→ Funds remain locked
→ Compliance team reviews source of funds
{
  "status": "PENDING_REVIEW",
  "reason": "COMPLIANCE_REVIEW_REQUIRED"
}
Wagering requirement = 5x bonus
Minimum odds = 1.50
Required turnover = ₹1,000 × 5 = ₹5,000

Wallet
User places qualifying bets
Bet
Stake
Odds
Counts toward
wagering?
Bet 1
₹1,000
1.80
Yes
Bet 2
₹2,000
1.40
No, odds too low
Bet 3
₹2,000
1.70
Yes
Qualifying turnover:
Edge case
User tries to withdraw bonus before wagering requirement is completed.
21. Responsible gambling block example
Scenario
User set a daily deposit limit of ₹5,000.
Today’s deposits:
Cash balance = ₹1,000
Bonus balance = ₹1,000
Withdrawable balance = ₹1,000
Bonus locked until turnover completed
₹1,000 + ₹2,000 = ₹3,000
Required = ₹5,000
Remaining = ₹2,000
{
  "status": "REJECTED",
  "reason": "BONUS_WAGERING_REQUIREMENT_NOT_MET",
  "remaining_turnover": 2000
}

Flow
Response
22. Self-exclusion unhappy path
Scenario
User self-excluded until June 30.
User tries to place a bet on June 10.
Flow
Response
Already deposited = ₹4,000
New deposit request = ₹2,000
Daily limit = ₹5,000
User requests ₹2,000 deposit
→ Responsible Gambling Service checks daily limit
→ 4,000 + 2,000 = 6,000
→ Exceeds limit
→ Deposit rejected
{
  "status": "REJECTED",
  "reason": "DAILY_DEPOSIT_LIMIT_EXCEEDED",
  "remaining_allowed_today": 1000
}
User taps Place Bet
→ User Service checks account state
→ status = SELF_EXCLUDED
→ Bet rejected
{
  "status": "REJECTED",

The app should also block deposits and marketing messages for self-excluded users.
23. Horse racing pari-mutuel example
This works differently from fixed odds.
Scenario
Total pool for Horse Race win market:
Pool distribution:
Horse
Amount bet
Horse A
₹2,00,000
Horse B
₹3,00,000
Horse C
₹5,00,000
Horse A wins.
Dividend
User bet ₹1,000 on Horse A.
Important difference
  "reason": "USER_SELF_EXCLUDED"
}
Total pool = ₹10,00,000
Operator takeout = 15%
Remaining payout pool = ₹8,50,000
Payout multiplier = payout pool / amount bet on winner
Payout multiplier = 8,50,000 / 2,00,000 = 4.25
Payout = ₹1,000 × 4.25 = ₹4,250
Profit = ₹3,250
Fixed odds:
User knows odds when placing bet.
JSON

24. Betting exchange example
Scenario
User A wants to back India.
User B wants to lay India.
User
Action
Odds
Stake
A
Back India
2.00
₹1,000
B
Lay India
2.00
₹1,000 liability/profit terms depend on
lay side
Simple interpretation
User A says:
User B says:
Exchange matches both users and takes commission from winner.
Flow
Pari-mutuel:
Final payout depends on total pool after betting closes.
I bet India will win.
If India wins, I receive ₹2,000 total.
If India loses, I lose ₹1,000.
I bet India will not win.
If India loses, I win User A's ₹1,000.
If India wins, I pay User A's profit.
Back order submitted
→ Lay order submitted
→ Matching engine matches odds
→ Exposure locked for both users
→ Event settles
→ Winner credited minus commission

25. Casino slot simulation
Scenario
Slot game:
This means over a very large number of spins:
Single spin flow
Example outcomes
Spin
Stake
Outcome
Payout
Net
1
₹100
No win
₹0
-₹100
2
₹100
Small win
₹150
+₹50
3
₹100
No win
₹0
-₹100
4
₹100
Bonus win
₹1,000
+₹900
RTP does not mean every user gets 96% back. It means the game is designed that way
over a very large number of plays.
26. Crash game simulation
Scenario
User bets ₹1,000. Multiplier starts at 1.00x and rises.
Stake = ₹100
RTP = 96%
House edge = 4%
Expected return to users = ₹96 per ₹100 staked
Expected operator edge = ₹4 per ₹100 staked
User taps Spin
→ Wallet locks/deducts ₹100
→ RNG generates outcome
→ Game maps outcome to paytable
→ User wins or loses
→ Ledger records result

User must cash out before crash.
Game path
User A
User B
Flow
27. Full end-to-end happy path
User journey
1.00x
1.10x
1.25x
1.50x
1.80x
2.10x
CRASH
Stake = ₹1,000
Cash out at 1.50x
Payout = ₹1,500
Profit = ₹500
Stake = ₹1,000
Waits for 2.50x
Game crashes at 2.10x
Payout = ₹0
Loss = ₹1,000
Round starts
→ Server commits randomness
→ Users place bets
→ Multiplier increases
→ User may cash out
→ Crash point reached
→ Non-cashed-out users lose
→ Round settles

Backend journey
28. Full end-to-end unhappy path
User journey
Or:
User signs up
→ Completes KYC
→ Deposits ₹5,000
→ Opens cricket event
→ Selects India to win at 1.85
→ Stakes ₹1,000
→ Bet accepted
→ India wins
→ Bet settled
→ User balance becomes ₹5,850
→ User withdraws ₹2,000
→ Withdrawal succeeds
Auth Service creates user
→ KYC Service approves identity
→ Payment Service receives deposit success
→ Wallet Service credits ledger
→ Odds Service provides market version
→ Bet Placement Service validates request
→ Risk Engine approves
→ Wallet Service locks stake
→ Bet Service stores accepted bet
→ Sports Data Service receives result
→ Settlement Service settles bet
→ Wallet Service credits payout
→ Payment Service processes withdrawal
→ Audit Service logs every step
User signs up
→ KYC pending
→ Deposits blocked
→ User tries to bet anyway
→ Bet rejected
User completes KYC
→ Deposits ₹5,000
→ Opens live football market

Or:
29. Full edge-case flow: result correction after settlement
Scenario
Tennis match originally reported:
Bets are settled. Later official feed corrects result:
Correct system flow
Important principle:
→ Sees stale odds
→ Places bet during VAR
→ Market suspended before acceptance
→ Bet rejected
User deposits ₹50,000
→ Places suspicious low-risk bets
→ Requests withdrawal immediately
→ AML review triggered
→ Withdrawal pending manual review
Player A won
Player B won due to disqualification correction
Original result received
→ Bets settled
→ Payouts credited
Correction received
→ Settlement Service detects already settled market
→ Market enters REVIEW_REQUIRED
→ Admin/trader confirms correction
→ System creates reversal ledger entries
→ Bets are resettled
→ Audit log records reason
Do not delete old ledger entries.
Add reversing adjustment entries.

30. Full edge-case flow: feed outage during live betting
Scenario
Sports data provider stops sending live updates.
Flow
Response to user
31. Full edge-case flow: Redis/cache stale
Bad design
Correct design
Rule:
Feed heartbeat missing
→ Sports Data Service marks feed unhealthy
→ Odds Service suspends live markets
→ Bet Placement Service rejects new live bets
→ Traders alerted
→ Existing accepted bets remain open
{
  "status": "REJECTED",
  "reason": "LIVE_MARKET_TEMPORARILY_UNAVAILABLE"
}
User sees odds from Redis
→ Bet Placement Service accepts using Redis only
→ Redis was stale
→ User gets wrong odds
User may view odds from Redis
→ Bet placement validates against source-of-truth odds version
→ If Redis stale, bet rejected or re-quoted
Cache is okay for display.
Source of truth is required for bet acceptance.

32. Full edge-case flow: settlement message processed
twice
Scenario
Kafka sends the same settlement event twice.
Bad behavior
Correct behavior
Response/log:
This is why idempotent settlement is a core design requirement.
33. Full edge-case flow: bet accepted but notification fails
Scenario
result_confirmed event arrives
result_confirmed event arrives again
First message credits ₹1,850
Second message credits ₹1,850 again
User gets double-paid
First message:
→ settlement_id = result_123_market_456
→ Settlement processed
→ Unique key stored
Second message:
→ Same settlement_id
→ Already processed
→ Ignored
{
  "status": "IGNORED",
  "reason": "DUPLICATE_SETTLEMENT_EVENT"
}

Bet is accepted, but push notification service is down.
Correct behavior
The bet should remain accepted. Notification failure should not roll back the bet.
Critical path:
34. Full edge-case flow: user changes limits
Scenario
User has daily deposit limit ₹10,000. They request to increase it to ₹50,000.
Responsible gambling rule
Limit decreases can apply immediately. Limit increases may require cooling-off.
Flow
This prevents impulsive limit increases.
35. Summary table of flows
Bet accepted
→ Stake locked
→ Bet stored
→ Notification event emitted
→ Notification fails
→ Retry later
Bet acceptance and wallet lock = critical
Notification = non-critical async side effect
User requests increase
→ System records pending limit change
→ Cooling-off period starts
→ User cannot use higher limit immediately
→ After cooling-off, user confirms
→ New limit applies

Flow
Happy path
Edge case
Unhappy path
Bet placement
Bet accepted
Odds changed
Insufficient balance
Live betting
Bet accepted after
delay
Market suspended
Stale odds rejected
Settlement
Win/loss settled
Result correction
Duplicate settlement
ignored
Deposit
Payment success,
wallet credited
Duplicate webhook
Payment success but
wallet retry needed
Withdrawal
Paid out
Manual review
AML/fraud rejection
Bonus
Wagering
completed
Some bets not
qualifying
Withdrawal blocked
Cash-out
Offer accepted
Offer changed
Market suspended
Risk
Stake approved
Partial approval
Liability limit exceeded
Responsible
gambling
User within limits
Limit change
delayed
Self-excluded user
blocked
Feed
Live updates
working
Feed correction
Feed outage suspends
markets
36. The mental model
For every betting/gambling flow, ask these questions:
That checklist covers most happy, edge, and unhappy paths in a real betting system.
1. Is the user allowed to act?
2. Is the market/game currently valid?
3. Is the price/version still valid?
4. Does the user have enough usable balance?
5. Does risk/compliance allow the action?
6. Has money been moved using ledger entries?
7. Is the action idempotent?
8. Can the result be audited later?
9. What happens if the same event arrives twice?
10. What happens if an external provider is wrong or late?
