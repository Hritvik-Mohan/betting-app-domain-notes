# Core Algorithms, Math, and Whitepapers

_Source: Betting App Overview.pdf. This file is a domain-based chunk extracted and cleaned from the uploaded document._

---

What is the core algorithms used? And are there any
whitepapers written in this context?
I’ll break this into two parts: the algorithm families used inside betting/gambling
systems, then credible papers/whitepapers and standards worth reading.
Yes. There are several core algorithm families, depending on whether the app is a
sportsbook, casino, horse-racing/tote, exchange, or fraud/risk platform.
1. The core algorithm stack
A. Probability estimation algorithms
These estimate the “true” probability of an outcome.
Used for:
Match winner
Total runs/goals
Handicap/spread
Correct score
Player props
Horse win/place/show
Live in-play markets
Common methods:
Algorithm family
Where used
Example
Poisson models
Football/soccer, low-scoring
sports
Estimate goal counts
Bivariate Poisson /
Dixon-Coles
Football scorelines
Adjusts correlation in low
scores
Elo / Glicko ratings
Tennis, esports, chess-like ranking
systems
Estimate relative strength
Logistic regression
Binary outcome markets
Win/loss probability

Algorithm family
Where used
Example
Gradient boosting /
random forests
Sports, racing, fantasy
Nonlinear prediction from
many features
Neural networks
Large-scale sports prediction,
personalization
Player/team probability
models
Bayesian models
Updating beliefs with new
evidence
Injuries, lineups, live game
state
Markov chains
Tennis, basketball possessions,
cricket states
State-by-state transition
modeling
Monte Carlo simulation
Any complex event
Simulate match/race
thousands of times
A classic football paper is Dixon and Coles, “Modelling Association Football Scores
and Inefficiencies in the Football Betting Market”, which uses a Poisson-regression
approach and examines bookmaker odds.
B. Odds conversion and margin algorithms
Once the model estimates probabilities, the app converts them into odds.
Simple fair odds:
If true probability is 50%, fair decimal odds are 2.00.
But bookmakers add margin:
Outcome
True probability
Fair odds
Offered odds
Team A
50%
2.00
1.91
Team B
50%
2.00
1.91
That difference is the vig, juice, or overround.
Algorithms here include:
OUP Academic +1
fair odds =
​p
1

Probability normalization
Margin allocation
Shin method / insider trading adjustment
Power method
Favourite-longshot bias correction
Market-implied probability extraction
No-arbitrage consistency checks
The goal is not just to predict the result. The goal is to price the bet so that the operator
has a statistical edge.
C. Live betting / in-play algorithms
Live betting is more complex because odds update continuously.
Inputs include:
Score
Time remaining
Possession
Wickets
Ball-by-ball data
Red cards
Injuries
Lineups
Weather
Market movement
Latency from official feeds
Typical models:
Markov state models
Bayesian updating
Survival models
Real-time expected goals/run-rate models
Monte Carlo simulations
Reinforcement-learning-style dynamic pricing systems
Time-decay models
A useful paper here is “Modelling prices of in-play football betting markets”, which
studies live football odds from 1,114 matches and models prices using Poisson
distributions.
Lund Univ…

In-play betting is similar to financial market making: every new event changes the
current “price” of the outcome.
D. Risk management algorithms
Sportsbooks are not only prediction engines. They are also risk desks.
Risk systems decide:
Whether to accept a bet
Maximum stake allowed
Whether odds should move
Whether a user should be limited
Whether the operator should hedge
Whether a market should be suspended
Core algorithms:
Exposure calculation
Liability modeling
Correlation detection
Portfolio risk optimization
Limit-setting algorithms
Sharp-bettor detection
Hedging algorithms
Arbitrage detection
Market movement monitoring
Example:
If too much money comes in on India winning, the bookmaker may reduce India’s odds
and increase Australia’s odds to attract money on the other side.
Modern online betting markets are increasingly analyzed as market-structure problems,
with fixed-odds bookmakers replacing older pari-mutuel models in many online sports
markets.
E. User profiling and segmentation algorithms
Apps classify users for risk, marketing, fraud, and responsible gambling.
Common models:
OUP Academic +1

Customer lifetime value prediction
Churn prediction
Bonus-abuse detection
VIP/high-value user scoring
Sharp bettor identification
Problem-gambling risk scoring
Deposit-frequency anomaly detection
Session-duration risk models
Inputs may include:
Bet frequency
Stake size
Deposit patterns
Loss-chasing behavior
Market selection
Odds selection
Withdrawal behavior
Bonus usage
Device/IP/payment patterns
This area is commercially sensitive, so public technical documentation is limited.
2. Casino and gambling-game algorithms
Casino apps use a different algorithmic core.
A. Random Number Generator, or RNG
Used in:
Slots
Roulette
Dice
Crash games
Virtual cards
Virtual sports
Instant-win games
The RNG chooses outcomes. The game logic maps RNG output to game events.
Regulated gambling systems require random outcomes to be statistically testable and
acceptably random. The UK Gambling Commission’s RTS 7 says random number
generation and game results must be “acceptably random,” demonstrable with

statistical analysis, and that adaptive compensated game behavior is not permitted.
B. RTP and volatility design
Casino games are designed around:
Concept
Meaning
RTP
Return to Player over the long run
House edge
Operator’s mathematical advantage
Volatility
How swingy the results are
Hit frequency
How often any win occurs
Max win
Maximum possible payout
Paytable
Reward mapping for outcomes
Example:
Slot RTP: 96%
House edge: 4%
The algorithm does not need to “cheat” individual users. The math already gives the
house a long-run edge.
C. Crash-game algorithm
Crash games are common in crypto/gambling products.
Typical logic:
1. Generate a random seed.
2. Combine server seed + client seed + nonce.
3. Produce a crash multiplier.
4. User must cash out before the crash.
5. If the game crashes before user exits, user loses.
Some use “provably fair” cryptographic commitments, where the server commits to a
seed before the round and reveals it afterward. But “provably fair” only proves a specific
randomness mechanism; it does not automatically prove the operator is licensed,
solvent, or legally compliant.
Gambling Commi… +1

3. Horse-racing / pari-mutuel algorithms
Horse racing often uses pari-mutuel pools, not fixed bookmaker odds.
Core algorithms:
Pool aggregation
Takeout calculation
Dividend calculation
Late-money adjustment
Odds projection
Exotic bet combinatorics
Kelly staking for professional bettors
Horse-performance prediction models
Pari-mutuel payout:
A recent UPenn thesis on Hong Kong horse racing used a gradient-boosted model
trained on odds, horse attributes, race context, and bettor-sentiment/bias features, then
used Kelly-based position sizing.
4. Betting exchange algorithms
An exchange is closer to a stock exchange.
Core algorithms:
Order book matching
Back/lay matching
Commission calculation
Market depth display
Cross-matching
Exposure netting
Liquidity management
Market suspension
Settlement
Example:
User A backs Team India at 2.0.
User B lays Team India at 2.0.
Exchange matches them and takes commission from winner.
payout =
​
amount bet on winning outcome
pool after takeout
Penn Digital Rep…

The operator has less outcome risk than a sportsbook because users are betting against
each other.
5. Fraud, abuse, and integrity algorithms
Betting platforms use fraud systems for:
Risk
Detection method
Multi-accounting
Device fingerprinting, IP clustering, payment matching
Bonus abuse
Pattern detection, graph linking
Arbitrage betting
Cross-market odds comparison
Courtsiding
Latency and suspicious live-bet timing
Match fixing
Abnormal market movement detection
Chip dumping
Poker graph analysis
AML
Transaction monitoring and suspicious activity scoring
Sportradar-style integrity systems monitor betting patterns across bookmakers to
detect abnormal market behavior and possible match fixing; public reporting has
described systems that aggregate odds and betting signals across hundreds of
bookmakers.
6. Bankroll and staking algorithms
These are used more by bettors, trading desks, and betting funds than casual apps.
Important concepts:
Expected value
Kelly criterion
Fractional Kelly
Risk of ruin
Portfolio allocation
Drawdown control
Monte Carlo bankroll simulation
WIRED

Kelly Criterion is one of the most famous betting formulas. It comes from John Kelly’s
1956 Bell Labs paper, originally connected to information theory and gambling; later it
became widely used in betting and investing.
The basic idea is:
Where:
 = fraction of bankroll to bet
 = net odds received
 = probability of winning
In real sports betting, many professionals use fractional Kelly because full Kelly can be
very volatile.
7. Recommended whitepapers, papers, and standards
Sports betting / odds modeling
Resource
Why it matters
Dixon & Coles, “Modelling Association
Football Scores and Inefficiencies in the
Football Betting Market”
Classic football betting model using Poisson
regression and bookmaker odds.
“Modelling prices of in-play football betting
markets”
Useful for understanding live betting and odds-
as-prices.
“A Systematic Review of Machine Learning
in Sports Betting”
Recent overview of ML methods such as
random forests, SVMs, neural networks, and
challenges in sports betting.
“Market Structure and Prices in Online
Betting Markets”
Explains how modern fixed-odds online betting
differs from traditional pari-mutuel sports
betting.
Football/soccer models
Stony Brook Univ… +1
f =
∗
​
b
bp −q
f ∗
b
p
q = 1 −p
OUP Academic +1
Lund University P…
arXiv
OUP Academic +1

Resource
Why it matters
Dixon-Coles model
Foundational for scoreline modeling and betting
inefficiencies.
Poisson Distribution in Football Betting
Predictions
Simpler introductory model for score
predictions and odds comparison.
Tennis / Markov models
Resource
Why it matters
“Monte Carlo Tennis: A Stochastic Markov
Chain Model”
Develops a Markov-chain model for match win
probabilities.
“Predicting the Outcome of Tennis Matches
From Point-by-Point Data”
Discusses hierarchical Markov-chain models
and live point-by-point updating.
“Predictive Modelling of Tennis Match
Outcomes using Markov Chains and
Logistic Regression”
Recent thesis applying Markov chains and
logistic regression to tennis outcomes.
Horse racing / pari-mutuel betting
Resource
Why it matters
“Winning the Race: Profitability in
Pari-Mutuel Horse Betting”
Uses gradient boosting, market odds, horse attributes,
bettor sentiment, and Kelly staking.
Pari-mutuel market-structure
papers
Useful for understanding pool betting, takeout, and price
formation.
Casino / RNG / compliance
Resource
Why it matters
UK Gambling Commission Remote
Gambling and Software Technical
Standards
Official technical standards for licensed remote
gambling operators.
UKGC RTS 7: Generation of Random
Outcomes
Specific standard for random outcomes and
RNG fairness.
OUP Academic
JNS
BPB
DCS Gla
Bard Digital Com…
Penn Digital Rep…
OUP Academic
Gambling Commi… +1
Gambling Commi… +1

Resource
Why it matters
GLI-19 Interactive Gaming Systems
Standard
Widely used industry standard for interactive
gaming systems.
Betting money management
Resource
Why it matters
Kelly Criterion / “A New Interpretation of
Information Rate”
Foundational betting bankroll theory.
Modified Kelly Criteria
Discusses why full Kelly may be too aggressive
and why fractional Kelly is often used.
8. Simplified architecture by algorithm type
Gaming Labs I…
Stony Brook Univ…
Sim…
Sportsbook
- Probability model
- Odds conversion
- Margin/overround engine
- Risk and exposure engine
- Live data feed processor
- Settlement engine
- User risk/fraud engine
Casino
- RNG
- Game math engine
- RTP/paytable engine
- Volatility design
- Session/ledger engine
- Certification/audit logs
Horse racing / pari-mutuel
- Pool aggregation
- Takeout engine
- Dividend calculation
- Odds projection
- Race outcome settlement

9. The deepest concepts to study first
For a serious understanding, study in this order:
1. Probability and expected value
2. Odds conversion and overround
3. Poisson models
4. Elo / rating systems
5. Markov chains
6. Monte Carlo simulation
7. Kelly criterion
8. Market making and risk management
9. RNG and RTP
10. Fraud detection and responsible-gambling analytics
That set covers most of the real algorithmic foundation behind betting and gambling
apps.
Exchange
- Back/lay order book
- Matching engine
- Commission engine
- Exposure netting
- Settlement engine
