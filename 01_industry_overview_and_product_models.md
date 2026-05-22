# Industry Overview and Product Models

_Source: Betting App Overview.pdf. This file is a domain-based chunk extracted and cleaned from the uploaded document._

---

I need to know all there is to know about betting apps or
gambling apps, how they work, what is the algorithms,
concepts or business-related or real-life betting it is
related to, like horse betting or gambling
I’ll cover the topic from first principles: how betting products are structured, the math
and algorithms underneath, business models, real-world analogues like horse racing,
and the regulatory/risk issues that shape them.
Below is a structured primer on betting/gambling apps: product types, mechanics,
math, algorithms, business models, real-world equivalents, and risks.
1. What “betting apps” usually include
Betting/gambling apps are not one thing. They usually fall into these categories:
Type
Examples
Core mechanism
Sportsbook
Football, cricket, tennis,
basketball betting
User bets against odds set by the
bookmaker
Exchange betting
Betfair-style markets
Users bet against each other;
platform takes commission
Casino/iGaming
Slots, roulette, blackjack,
baccarat
Random-number-generated
games or live dealer games
Poker
Texas Hold’em, tournaments
Players compete against each
other; platform takes rake
Fantasy sports
Daily fantasy cricket/football
Users draft teams; prizes based
on real player performance
Horse racing / pari-
mutuel
Tote betting, race pools
Bettors bet into a pool; payout
depends on pool distribution
Prediction markets
Event contracts, yes/no
markets
Users trade on outcomes; similar
to betting but sometimes
regulated differently

The underlying idea is always the same: turn uncertainty into a priced market.
2. How a sportsbook works
A sportsbook offers odds on real-world events:
Example:
India vs Australia cricket match
Outcome
Decimal odds
India wins
1.80
Australia wins
2.10
If a user bets ₹1,000 on India at 1.80 and India wins, they receive ₹1,800 total: ₹1,000
stake + ₹800 profit.
The sportsbook tries to price odds so that it earns a margin regardless of outcome. This
margin is called the overround, vig, juice, or bookmaker margin.
For decimal odds:
So:
Outcome
Odds
Implied probability
India
1.80
55.56%
Australia
2.10
47.62%
Total
—
103.18%
The extra 3.18% is the bookmaker’s theoretical margin.
3. Main odds formats
Format
Common region
Example
Meaning
Decimal
Europe, India, global
apps
2.50
₹100 returns ₹250 total
implied probability =
​
decimal odds
1

Format
Common region
Example
Meaning
Fractional
UK racing
3/2
₹100 profit = ₹150
American
US
+150 / -200
+150 wins ₹150 on ₹100; -200
needs ₹200 to win ₹100
Decimal odds are the easiest for product and algorithm design.
4. Main betting concepts
Pre-match betting
Bets placed before the event starts.
Examples:
Match winner
Total goals/runs
Handicap/spread
Player performance
Correct score
In-play or live betting
Odds change during the match.
Example:
If a football team scores early, its odds shorten immediately.
Live betting needs:
Real-time data feeds
Fast odds recalculation
Bet delay logic
Suspension when major events happen
Fraud and latency protection
Handicap / spread betting
Used to balance uneven teams.
Example:
Team A -1.5 goals

Team B +1.5 goals
Team A must win by 2 or more for the bet to win.
Over/under betting
User bets whether a total will be above or below a line.
Example:
Total goals over 2.5
Total runs over 320.5
Total corners under 9.5
Parlays / accumulators
Multiple bets combined.
Example:
India wins
Arsenal wins
Nadal wins
All must win. Payouts are larger, but probability falls quickly. These are usually very
profitable for operators.
Cash out
The app offers to settle a bet before the event ends.
Cash-out price is based on:
Current odds
Original stake
Operator margin
Risk exposure
User behavior
5. Horse racing and pari-mutuel betting
Horse racing often uses a different model called pari-mutuel betting.
Instead of the bookmaker setting fixed odds, all users bet into a pool.
Example:

Total win pool: ₹10,00,000
Platform/tote takeout: 15%
Remaining payout pool: ₹8,50,000
If ₹2,00,000 was bet on Horse A and Horse A wins:
So a ₹100 winning bet returns ₹425.
Important difference:
Fixed-odds sportsbook
Pari-mutuel racing
Odds known when bet is placed
Final odds depend on pool
Bookmaker takes counterparty risk
Operator mainly takes commission
Price set by bookmaker models
Price emerges from bettor pool
Common in sports betting
Common in horse racing
6. Casino app mechanics
Casino apps are usually based on either:
RNG games
Examples:
Slots
Roulette
Dice
Crash games
Virtual cards
These use certified random number generators. Regulators require random outcomes to
be unpredictable, statistically fair within the defined game rules, and protected from
manipulation. The UK Gambling Commission’s remote gambling technical standards
include specific requirements for random outcome generation, and GLI-19 is a widely
used technical standard for interactive gaming systems.
Live dealer games
payout multiplier =
​ =
2, 00, 000
8, 50, 000
4.25
Gambling Commi… +1

Examples:
Live blackjack
Live roulette
Live baccarat
These use:
Real dealers
Video streaming
Optical recognition
Game control systems
Betting windows
Settlement logic
Return to Player, or RTP
RTP is the theoretical percentage returned to players over a large number of plays.
Example:
Slot RTP = 96%
House edge = 4%
This does not mean every user gets 96% back. It means that across a very large
sample, the game is designed to return about 96% of stakes.
7. Core algorithms behind betting apps
7.1 Odds calculation
Sportsbooks estimate the probability of outcomes, then convert probabilities into odds.
Simple version:
If a model says India has a 60% chance:
Then the bookmaker adds margin, perhaps offering 1.60 instead of 1.67.
7.2 Probability models
Different sports use different models.
fair odds =
​
true probability
1
fair odds =
​ =
0.60
1
1.67

Sport/event
Common model concepts
Football/soccer
Poisson goals model, xG, Elo ratings
Cricket
Run-rate models, wicket state, venue, player form
Tennis
Point-by-point Markov models
Basketball
Possession-based models
Horse racing
Speed ratings, track bias, jockey/trainer stats
Esports
Team Elo, map stats, patch/version changes
7.3 Poisson model example
In football, goals are often modeled using a Poisson distribution.
If Team A is expected to score 1.6 goals and Team B 1.1 goals, the model estimates
probabilities for:
0–0
1–0
1–1
2–1
etc.
From that, the app derives:
Match winner odds
Over/under odds
Both teams to score odds
Correct score odds
7.4 Elo rating
Elo models estimate team/player strength.
Basic idea:
Stronger team beats weaker team → small rating gain
Weaker team beats stronger team → large rating gain
Elo is common in:
Chess
Tennis

Esports
Football power ratings
Fantasy prediction models
7.5 Live odds algorithms
Live betting models update probabilities in real time.
Inputs may include:
Score
Time remaining
Ball possession
Red cards
Wickets
Injuries
Weather
Market movement
Official data feed events
The algorithm continuously recalculates probabilities and odds.
7.6 Risk management algorithms
Sportsbooks do not only predict outcomes. They manage financial exposure.
They monitor:
How much money is bet on each side
Sharp bettors vs casual bettors
Suspicious betting patterns
Correlated bets
Maximum liability
Market-wide odds movement
If too much money comes on one side, they may:
Lower odds for that side
Raise odds for the opposite side
Limit certain users
Suspend a market
Hedge with another bookmaker/exchange
7.7 User segmentation
Operators often segment users by behavior:

Segment
Typical behavior
Casual bettor
Small stakes, popular teams
Bonus hunter
Exploits promotions
Sharp bettor
Finds mispriced odds
VIP/high roller
Large stakes
At-risk/problem user
Chasing losses, frequent deposits, erratic play
Responsible gambling systems are supposed to detect risky patterns such as repeated
deposits, chasing losses, long sessions, and escalating stakes. The National Council on
Problem Gambling has warned that online sports betting can be especially risky, with
problem gambling rates among sports bettors higher than among gamblers generally.
8. Business model of betting apps
Main revenue sources
Revenue source
Description
Sportsbook margin
Built into odds
Casino house edge
Mathematical edge in games
Poker rake
Fee taken from pots or tournament entries
Exchange commission
Percentage of net winnings
Pari-mutuel takeout
Cut from betting pools
Promotional breakage
Bonuses not fully converted by users
Data/media partnerships
Some operators monetize engagement and
partnerships
Key business metrics
National Counc…

Metric
Meaning
Handle
Total amount wagered
Gross Gaming Revenue, GGR
Stakes minus winnings paid
Net Gaming Revenue, NGR
GGR minus bonuses, taxes, fees
Hold percentage
GGR / handle
ARPU
Average revenue per user
CAC
Customer acquisition cost
LTV
Lifetime value
Churn
Users who stop betting
Bonus conversion
Deposits/users generated by offers
Risk-adjusted margin
Margin after sharp bettors and hedging
Example:
Metric
Amount
Total wagers
₹10 crore
Winnings paid
₹9.3 crore
GGR
₹70 lakh
Hold
7%
9. Why gambling apps use bonuses
Common offers:
Signup bonus
Free bet
Deposit match
Cashback
Odds boost
Loss rebate

Referral bonus
VIP rewards
These are not gifts. They are acquisition and retention tools.
Example:
A “₹1,000 free bet” may require:
Deposit first
Wager at minimum odds
Winnings only, not stake, returned
Withdrawal only after turnover requirements
Bonus systems are heavily optimized because customer acquisition in betting is
expensive.
10. Typical app architecture
A betting app has many backend systems:
System
Role
User account system
Signup, login, KYC
Wallet/ledger
Deposits, withdrawals, balance
Odds engine
Creates and updates odds
Bet placement engine
Accepts/rejects bets
Settlement engine
Pays wins/losses
Risk engine
Limits exposure and fraud
Bonus engine
Manages promotions
Data feed system
Sports/racing/live data
Casino game server
RNG or live game integration
Compliance module
KYC, AML, self-exclusion
Responsible gaming module
Limits, timeouts, risk detection
Admin console
Trading, support, reporting

A real-money betting system must be ledger-first. Every balance movement needs an
auditable transaction trail.
11. Data feeds
Sportsbook apps rely on official or third-party data providers.
Data includes:
Fixtures
Scores
Player stats
Injuries
Ball-by-ball data
Race results
Market suspension signals
Settlement confirmations
Live betting is extremely dependent on feed speed and reliability. If the feed is delayed,
users may exploit stale odds.
This is called latency arbitrage.
Example:
A tennis point is already over in the stadium, but the app has not updated yet. A fast
bettor tries to bet before the app suspends the market.
12. Fraud and abuse problems
Betting apps fight several kinds of abuse:
Abuse type
Meaning
Multi-accounting
Same user creates many accounts
Bonus abuse
Exploiting promotions
Arbitrage betting
Betting all outcomes across apps
Matched betting
Using bonuses to lock profit
Courtsiding
Exploiting live data delay

Abuse type
Meaning
Chip dumping
Poker collusion/money transfer
Match fixing
Athletes or insiders manipulate outcomes
Payment fraud
Chargebacks, stolen cards
AML risk
Laundering money through accounts
Because of these risks, regulated operators use KYC, AML monitoring, source-of-funds
checks, geolocation controls, and audit logs. Responsible gambling rules vary by
jurisdiction; the American Gaming Association’s 2025 guide tracks responsible gaming
statutes and regulations across U.S. states and D.C. with commercial casinos, sports
betting, or iGaming.
13. Algorithms in casino games
Casino game algorithms are different from sportsbook algorithms.
They focus on:
Random number generation
Payout tables
Volatility design
RTP control
Bonus features
Session integrity
Anti-tampering
Certification logs
Slot example
A slot may have:
5 reels
3 rows
20 paylines
Wild symbols
Scatter symbols
Free spins
Bonus rounds
The RNG picks reel stops. The payout table determines winnings.
American Gaming…

Important terms:
Term
Meaning
RTP
Long-term return percentage
Volatility
How swingy the game is
Hit frequency
How often any win occurs
Max win
Maximum possible payout
Paytable
Prize rules
RNG seed/state
Randomness mechanism
Certification
Lab verification of fairness/security
14. Betting exchange model
In a betting exchange, users bet against each other.
Example:
One user backs India at 2.00.
Another user lays India at 2.00.
The platform matches them and takes commission from the winner.
Sportsbook
Exchange
User bets against operator
User bets against other users
Operator sets odds
Market participants set odds
Operator earns margin
Platform earns commission
Operator has outcome risk
Platform has lower outcome risk
15. Prediction markets vs gambling apps
Prediction markets look similar to betting but are often structured as financial/event
contracts.

Example:
“Will Team A win?”
Yes contract trades at ₹0.62.
That implies roughly 62% market probability.
They are connected to betting because both price uncertain outcomes. But legally, they
may be treated differently depending on jurisdiction. Recent U.S. debate around sports
prediction markets has involved leagues, prediction market operators, the CFTC, and
state-regulated sports betting interests.
16. The math behind operator profit
A gambling app survives through positive expected value for the house.
Expected value:
For the user, most bets have negative EV after the operator margin.
Example:
A fair coin flip should pay 2.00.
If the app pays 1.90:
Win probability = 50%
Profit if win = ₹90 on ₹100
Loss if lose = ₹100
So the user loses ₹5 on average per ₹100 bet.
For the operator, this is +₹5 expected value.
17. Real-life equivalents
App concept
Real-world equivalent
Sportsbook odds
Bookmaker shop
Live betting
In-stadium betting with changing prices
AP News
EV = P(win) × profit −P(loss) × stake
EV = 0.5 × 90 −0.5 × 100 = −₹5

App concept
Real-world equivalent
Casino RNG
Slot machine / roulette wheel
Poker rake
Casino poker room fee
Horse racing tote
Racecourse pari-mutuel pool
Exchange betting
Stock exchange order book
Prediction market
Futures/options market for events
Bonus offers
Casino comps/free chips
VIP program
High-roller casino host system
18. Product psychology
Betting apps are designed for high engagement.
Common design elements:
Fast deposits
Push notifications
Live odds movement
“Almost won” experiences
Streaks
Loss-back offers
Personalized promotions
One-tap rebet
Cash-out animation
In-play micro-markets
These can increase engagement but also increase harm risk, especially when users
chase losses or bet impulsively. Public health organizations and regulators frequently
emphasize responsible-gambling features such as deposit limits, timeouts, self-
exclusion, and clear account history.
19. Compliance and regulation
Regulated betting apps usually need:
National Council … +1

Requirement
Purpose
Licensing
Legal permission to operate
KYC
Verify identity and age
AML checks
Detect money laundering
Geolocation
Ensure user is in legal jurisdiction
Responsible gambling tools
Limits, exclusions, risk alerts
Game certification
RNG/game fairness
Audit logs
Regulator review
Data security
Protect accounts and payments
Advertising controls
Avoid misleading or underage targeting
Tax reporting
Pay gaming duties and taxes
Standards vary widely by country and state. The UK Gambling Commission publishes
remote gambling and software technical standards, including rules for random
outcomes and remote game design, while U.S. requirements differ by state.
20. Simplified end-to-end example
A user opens a sports betting app and bets ₹1,000 on a cricket match.
Behind the scenes:
1. User logs in.
2. App verifies account, location, balance, and limits.
3. Odds engine shows India at 1.85.
4. User taps bet.
5. Bet engine checks whether odds changed.
6. Risk engine checks exposure and user limits.
7. Wallet locks ₹1,000.
8. Bet is confirmed.
9. Live data feed updates the match.
10. Settlement engine receives official result.
Gambling Commi… +1

11. If India wins, wallet credits payout.
12. Ledger records every transaction.
13. Compliance and responsible-gaming systems monitor behavior.
21. Important distinction: skill vs luck
Activity
Luck component
Skill component
Slots
Very high
Very low
Roulette
Very high
Very low
Blackjack
High
Medium if using basic strategy
Poker
Medium
High over long run
Sports betting
Medium/high
High only for sophisticated bettors
Horse racing
High
Medium/high for expert
handicappers
Fantasy sports
Medium
Medium/high
Even where skill exists, the operator margin means most casual users lose over time.
22. The simplest mental model
A betting app is a combination of:
1. Probability engine — estimates uncertain outcomes
2. Pricing engine — converts probability into odds
3. Margin engine — adds operator profit
4. Risk engine — controls exposure and abuse
5. Wallet engine — handles money safely
6. Compliance engine — satisfies legal rules
7. Engagement engine — keeps users active
8. Responsible gambling engine — reduces harm and meets obligations
That is the core of how gambling apps work.
