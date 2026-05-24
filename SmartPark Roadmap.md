# SmartPark Roadmap

SmartPark 
Prioritized Roadmap & Experiment Briefs 
Group 4  ·  Week 10  ·  Prof. Simone Tarantino 
    
Team Members  Sonal Singh · Bekithemba Nkomo · Givenet Makosa · Pauline Nhevera 
 
10 
Initiatives scored 
N=15 
User interviews 
N=3 
Usability tests 
2 
Experiments defined 
 
Part 1   Prioritized Backlog (RICE Scoring) 
 
We scored each initiative using the RICE framework — Reach (users affected per quarter, 1–10), Impact (effect size 0.5–
3), Confidence (evidence quality 50–100%), and Effort in person-weeks. Formula: RICE = (R × I × C) ÷ E. Confidence reflects 
data quality from Week 9 journey mapping: high-confidence findings scored 80–100%, medium 70–80%, weaker signals 
50–60%. 
 
No. Initiative Stage Reach Impact Conf. Effort RICE Target Metric Expected Δ 
1 Persistent sticky 
session banner MOT 2 10 3 80% 1.5 
pw 16.0 End Session 
discovery time 82s → <15s 
2 Pulsing 'End Session' 
nav icon MOT 2 10 3 80% 2.0 
pw 12.0 Session 
completion rate 
67% → 
≥90% 
3 Estimated cost 
calculator MOT 1 9 2 80% 2.0 
pw 7.2 Spot Details 
hesitation 18s → <10s 
4 3-screen onboarding 
flow MOT 3 7 2 70% 3.0 
pw 3.3 Time-to-first-
session 
4:12 → 
<2:30 
5 Persistent '?' help 
icon MOT 3 6 1.5 70% 1.0 
pw 6.3 Help-seeking 
attempts 
3 screens → 
1 tap 
6 Color legend tooltip MOT 1 8 1.5 70% 1.5 
pw 5.6 Legend study 
time 32s → <10s 
7 Spot type label 
clarification MOT 1 8 1 80% 1.0 
pw 6.4 Wrong spot tap 
rate 
67% → 
<20% 

No. Initiative Stage Reach Impact Conf. Effort RICE Target Metric Expected Δ 
8 Restriction text 
simplification MOT 1 7 1 70% 1.5 
pw 3.3 Restriction re-
reads 2 → 0 
9 Receipt download 
prompt Review 5 0.5 60% 0.5 
pw 3.0 Receipt 
download rate 0% → ≥30% 
10 Install-to-open 
analytics Discover 4 1 50% 2.0 
pw 1.0 Install 
conversion 
Establish 
baseline 
 
RICE Score Visualisation  (higher = higher priority) 
■ Score ≥ 10 (Critical)   ■ Score 5–9.9 (High)   ■ Score < 5 (Standard) 
#1 Sticky session banner  
 
16 
#2 Pulsing End Session icon   
 
12 
#3 Cost calculator   
 
7.2 
#7 Spot type labels   
 
6.4 
#5 Help icon   
 
6.3 
#6 Color legend tooltip   
 
5.6 
#4 Onboarding flow   
 
3.3 
#8 Restriction text   
 
3.3 
#9 Receipt download   
 
3 
#10 Analytics install   
 
1 
 
Part 2   Lean Roadmap (Now / Next / Later) 
 
Two developers, ~8 person-weeks per phase. Items ordered by RICE score within each column. 
 
Moments of Truth (MOT) — User Journey 
MOT 1 Decide → MOT 2 Manage → MOT 3 Start 

Which spot? Active session Onboarding 
 
NOW 
Weeks 1–3  ·  Critical fixes 
NEXT 
Weeks 4–7  ·  High-value adds 
LATER 
Weeks 8–12  ·  Enhancements 
#1 Sticky session banner 
RICE 16  ·  Dev A 
End Session discovery → <15s 
#3 Cost calculator 
RICE 7.2  ·  Dev A 
Spot Details hesitation → <10s 
#4 3-screen onboarding 
RICE 3.3  ·  Dev A + Design 
Time-to-first-session → <2:30 
#2 Pulsing End Session icon 
RICE 12  ·  Dev A 
Session completion → ≥90% 
#6 Color legend tooltip 
RICE 5.6  ·  Dev B 
Legend study time → <10s 
#8 Restriction text fix 
RICE 3.3  ·  Dev B 
Re-reads → 0 
#7 Spot type labels 
RICE 6.4  ·  Dev B 
Wrong spot tap → <20% 
 #9 Receipt download prompt 
RICE 3  ·  Dev B 
Download rate → ≥30% 
#5 Persistent help icon 
RICE 6.3  ·  Dev B 
3 screens → 1 tap 
 #10 Install analytics 
RICE 1  ·  Dev A 
Establish baseline 
 
 Why this order?  
NOW targets the Manage stage (MOT 2) because an unended session costs users real money — P-
002 spent over a minute hunting for End Session before giving up entirely. Items #7 and #5 are 
bundled in as low-effort, high-clarity fixes. NEXT addresses Decide-stage anxiety (MOT 1) and cost 
transparency once session management is solid. LATER handles quality-of-life improvements and 
analytics groundwork once core flows are stable. 
 
Part 3   Experiment Briefs 
 
Experiment 1  Persistent Session Banner + End Session Nav Icon 
Addresses MOT 2 (Manage Stage)  ·  Backlog Items #1 and #2 
 
Hypothesis 
 
There's no persistent way for users to reach their active session from any screen — and that's not just a usability 
inconvenience. In our second test, one participant spent 82 seconds cycling through Home, Payments, and Map before 
abandoning the task entirely. The other two didn't fail outright, but both mentioned anxiety about accidentally leaving a 
session running. 

 
We're testing a sticky banner on every screen ('Session Active: $X.XX | MM:SS | TAP TO END') alongside replacing the 
Payments nav icon with a pulsing red End Session icon during active sessions. If it works, discovery time should drop from 
82+ seconds to under 15, and session completion should climb from 67% to at least 90%. 
 
Design 
 
Moderated Figma hi-fi prototype test — not A/B, since we don't have the traffic volume to make a split meaningful. 3–5 
participants across our core personas: daily commuter (Alex Chen), gig driver (Marcus Thompson), tourist (Linda 
Rodriguez). Two 30-minute sessions, three core tasks each, one of which is ending an active session. 
 
Success Metrics 
 
Type Metric Baseline Target How We Measure 
Primary End Session 
discovery time 
82s+ or 
abandoned 
Under 15 
seconds 
Facilitator stopwatch + screen recording 
timestamp 
Primary Session 
completion rate 
67% (3 tests) ≥90%, no hints 
given 
Task success log: completed vs. attempted 
Guardrail Time-to-session-
start 
47s–4:12 across 
3 users 
Must not rise 
by >10% 
Stopwatch: login → active session 
Guardrail Navigation error 
rate 
1 in 3 
backtracked 
Must not get 
worse 
Wrong-screen tap count in recording 
 
What We're Capturing 
 
• Screen recordings with timestamp annotations across all tasks 
• Facilitator stopwatch log — time from session active to End Session tap 
• Path log — which screens/icons each participant tapped before finding End Session 
• Post-task Likert: 'How easy was it to end your session?' (1–5) 
• Think-aloud transcription for qualitative friction signals 
 
Risks & Decision Path 
 
Banner blindness is the main risk — persistent UI elements get ignored over time. The pulsing icon could also feel 
distracting for gig drivers who open and close the app constantly. With 3–5 participants we're banking on a large, obvious 
improvement, which is reasonable given how severe the current failure is. 
 
Decision What We Do 
SHIP ≥3 of 4 participants end session under 15s without hints, completion hits 90%, and guardrails 
hold. 

Decision What We Do 
ITERATE 
Discovery improves but stays above 15s. Or participants use the banner but ignore the nav icon 
— simplify to banner-only. Or time-to-start degrades — suggests the banner is adding cognitive 
load. 
KILL No measurable improvement and participants still can't find End Session. Pivot to auto -end with 
geofencing and a confirmation step. 
 
Experiment 2  Estimated Cost Calculator on Spot Details 
Addresses MOT 1 (Decide Stage)  ·  Backlog Item #3 
 
Hypothesis 
 
SmartPark's per-minute billing is the right model — 73% of the 15 interview participants cited meter overpayment as their 
main frustration. But introducing per-minute billing created a new problem: no cost ceiling is visible at the moment of 
decision. P-001 scrolled around Spot Details looking for a total estimate that didn't exist. All three usability participants 
paused on that screen, averaging 18 seconds before confirming a spot. 
 
We're testing a cost calculator on Spot Details: a duration input (defaulting to 30 min), an estimated total, and a meter 
comparison line that updates dynamically. Our prediction is that a cost anchor cuts hesitation in half — from 18 seconds 
to under 10 — and that most users engage with the calculator before confirming. 
 
Design 
 
Same format as Experiment 1 — moderated Figma prototype, 3–5 participants, ~30 minutes each. Task: 'You plan to park 
for 45 minutes. Find a spot and start a session.' We'll include at least one first-time user and one regular commuter since 
they bring different mental models to cost information. 
 
The calculator lives on Screen 4 (Spot Details): a duration slider defaulting to 30 min, an estimated total ('$4.50 for 30 
min'), and a comparison line ('Meter would cost $6.00 — you save $1.50') that updates as the duration changes. 
 
Success Metrics 
 
Type Metric Baseline Target How We Measure 
Primary Spot Details 
hesitation time 
18s average (1 
test) 
Under 10 
seconds 
Screen recording: screen load → Start Session 
tap 
Secondary Calculator 
engagement rate 
N/A — new 
feature 
≥60% interact 
with it 
Did user adjust the duration input? 
Secondary Savings 
comprehension 
N/A 3 of 4 state 
savings amount 
Post-task question: 'How much would you 
save?' 

Type Metric Baseline Target How We Measure 
Guardrail Session start rate All 3 eventually 
started 
Must stay at 
100% 
Task completion log 
Guardrail Cognitive load 
(Likert) 
Not measured 
in v1 
Ease rating ≥ 
4/5 
Post-task: 'Spot Details was easy to 
understand' 
 
What We're Capturing 
 
• Screen recordings with timestamps: screen load → first interaction → Start Session tap 
• Facilitator log: did the participant adjust the slider? Did they read the comparison line? 
• Think-aloud notes — listening for cost reasoning and trust signals 
• Post-task interview: 'Did the estimate change your decision? What would you change?' 
• Eye-tracking proxy: facilitator notes where participant looked first 
 
Risks & Decision Path 
 
The main risk is sticker shock — someone planning to park two hours might see a number that feels high even if it's 
cheaper than a meter. The meter comparison also depends on accurate local rate data; wrong numbers erode trust fast. 
There's also a chance the calculator makes an already-dense screen feel cluttered rather than clearer. 
 
Decision What We Do 
SHIP 3 of 4 show hesitation under 10s, calculator engagement ≥60%, guardrails hold. Ship with 30 -
min default and meter comparison. 
ITERATE 
Hesitation improves but stays above 10s — try a static estimate without the slider. Or confusion 
observed — simplify the comparison copy. Or sticker shock appears — add an anchor: 'Most 
sessions are ~22 min, about $3.30.' 
KILL No improvement and participants skip the calculator entirely. Pivot to social proof: 'Most users 
park 20–30 min and spend $3–$4.50.'
