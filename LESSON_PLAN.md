# Giuthi — Interactive AI Explorer: Lesson Plan

## A 6-Session Curriculum for Ages 10–17

---

## Course Overview

Students build an interactive AI visualization tool for **Giuthi**, a traditional Kikuyu mancala game from central Kenya. Unlike the simpler Shisima game (where students learn basic minimax), Giuthi introduces **relay sowing, captures, and a game tree too large to search completely** — making it the perfect vehicle for understanding *how AI actually thinks*.

### What Students Will Learn

| Concept | Shisima (prerequisite) | Giuthi (this course) |
|---------|------------------------|----------------------|
| Game tree search | Full search (tiny tree) | Partial search + heuristic |
| Alpha-beta pruning | Introduced | Visualized in real-time |
| Evaluation function | Win/loss only | Weighted heuristic factors |
| Game state | Simple (3 pieces on 8 spots) | Complex (48+ seeds in 12 pits) |
| AI behavior | Fixed | Adjustable via weight sliders |

### Prerequisites

- Completed the Shisima lesson (or understands basic minimax)
- Familiar with JavaScript arrays, loops, and functions
- Comfortable with HTML/CSS basics

---

## Cultural Context: Giuthi and the Kikuyu People

Giuthi (pronounced *gee-OO-thee*) is a mancala game played by the Kikuyu people of central Kenya. The name means "to move" or "to transfer" in Kikuyu, referring to the sowing of seeds.

### Cultural Discussion Points (Session 1)

- **Mancala family**: Giuthi belongs to the mancala family — one of the oldest game families in the world, played across Africa for over 1,000 years. Variants exist from Ethiopia to Ghana to South Africa.
- **Materials**: Traditionally played with seeds (mariga) or pebbles in holes dug in the ground, or carved wooden boards. No special equipment needed — accessibility is part of the design.
- **Social function**: Games like Giuthi were played in community gatherings, teaching counting, strategy, and patience. Elders often played with children, making it both entertainment and education.
- **Connection to other games**: Giuthi is related to Kiothi (another Kikuyu variant), Bao (Tanzania/Swahili coast), and Enkeshui (Maasai). Each adds different rules and complexity.
- **Math connection**: The sowing mechanic is essentially modular arithmetic — seeds cycle through pits in a fixed pattern. This connects to concepts in number theory.

---

## Session-by-Session Plan

---

### Session 1: Play Giuthi + Understand the Rules (90 min)

**Goal**: Students can play Giuthi correctly and understand the three core mechanics.

#### Materials
- Egg cartons (2 rows × 6 cups) or paper cups arranged in 2 rows
- 48 beads, beans, or pebbles
- The interactive Giuthi app (open `index.html` in a browser)

#### Activities

**1. Cultural introduction (15 min)**
- Show the map of Kenya, locate the Kikuyu region (central Kenya, around Nairobi)
- Discuss mancala games across Africa
- Explain: "Today we're learning a game that's been played in Kenya for hundreds of years. It teaches math, strategy, and patience."

**2. Learn the rules through play (45 min)**

Setup: 2 rows × 6 pits, 4 seeds per pit. One row per player.

Rules to teach in order:
1. **Sowing**: Pick up ALL seeds from one of your pits. Drop them one-by-one into subsequent pits. You can choose to go clockwise or counterclockwise.
2. **Starting requirement**: You can only start from a pit with 2 or more seeds (singletons can't be played).
3. **Relay sowing (multi-lap)**: If your LAST seed lands in a pit that already has seeds, pick up ALL the seeds in that pit and continue sowing in the OPPOSITE direction. This can chain multiple times!
4. **Capturing**: If your last seed lands in an EMPTY pit on YOUR side, AND you sowed into the opponent's territory during that move, you capture the seeds in the opposite pit. Also capture the last seed itself.
5. **Chain captures**: After capturing, check the next pit in the sowing direction. If it's also empty on your side and the opposite pit has seeds, capture those too. Continue until the chain breaks.
6. **Game end**: When neither player can make a legal move, remaining seeds go to whoever owns the pit. Most seeds wins.

Play in pairs. After 2-3 games, have students switch partners.

**3. Identify the mechanics (20 min)**

Ask students to categorize each rule as one of three types:
- **Sowing rules** (how seeds move)
- **Capture rules** (when you take seeds)
- **Ending rules** (when the game stops)

Have them write the rules in their own words. Compare with the app's behavior.

**4. Reflection (10 min)**
- "How is Giuthi different from Shisima?" (Much more complex state, seeds move vs. pieces move, captures, relay sowing)
- "Which rule was hardest to understand?" (Usually relay sowing or chain captures)
- "How many possible positions do you think the game has?" (Let them guess — the answer is enormous)

#### Assessment
- Students can correctly execute a relay sow when prompted
- Students can identify when a capture is legal
- Students can explain why singletons can't be played

---

### Session 2: From Rules to Code — Game State & Sowing (90 min)

**Goal**: Students understand how game state is represented in code and how sowing works algorithmically.

#### Activities

**1. Game state representation (20 min)**

Show how Giuthi's state is stored:
```javascript
game = {
  south: [4, 4, 4, 4, 4, 4],  // Player 1's pits
  north: [4, 4, 4, 4, 4, 4],  // Player 2's pits
  capturedSouth: 0,             // Seeds captured by Player 1
  capturedNorth: 0,             // Seeds captured by Player 2
  turn: 'S',                    // Whose turn
  turnCount: 0,                 // How many moves total
}
```

Compare with Shisima's state:
- Shisima: 3 pieces on 8 positions (simple)
- Giuthi: 48 seeds across 12 pits with captures (complex)

**Key teaching point**: The state must capture *everything* needed to make a decision. If you forget captured seeds, the AI won't know who's winning.

**2. The sowing order (30 min)**

The hardest part of coding mancala is the sowing path. In Giuthi:

- **Clockwise**: S[0] → S[1] → ... → S[5] → N[5] → N[4] → ... → N[0] → S[0] → ...
- **Counter-clockwise**: S[0] → N[0] → N[1] → ... → N[5] → S[5] → ... → S[1] → S[0] → ...

This is a circular path through all 2n pits. We model it as an array of "slots":
```javascript
// CW order: [{row:'S',index:0}, {row:'S',index:1}, ..., {row:'S',index:5},
//            {row:'N',index:5}, {row:'N',index:4}, ..., {row:'N',index:0}]
```

**Exercise**: Have students write out the CW and CCW sow orders for a 4-pit board on paper.

**3. Implementing sowing in code (25 min)**

Walk through `executeMove()` in the code (Section 3, lines 436–541):

1. Pick up all seeds from source pit (`hand = pits[row][index]`, set to 0)
2. Find the source pit's position in the sow order
3. Start from the NEXT slot, drop one seed per slot
4. Skip the source pit during the first lap
5. If hand empties into a non-empty pit → relay: pick up all, reverse direction
6. If hand empties into an empty pit on your side → check capture
7. Track whether we entered enemy territory (needed for capture legality)

**Key teaching point**: The `while (hand > 0)` loop with the inner `while` is a **nested loop** — the outer loop handles relay laps, the inner loop handles one lap of sowing. This is the first time many students see nested loops for a real purpose.

**4. Direction reversal (15 min)**

When a relay occurs, direction flips: CW → CCW, CCW → CW. This means the sow order array changes between laps.

**Exercise**: Trace through a relay manually. Start with south = [4, 3, 3, 3, 3, 0], sow CW from pit 0:
- Lap 1: Drop in S[1], S[2], S[3], S[4]. Last seed in S[4] (was 3, now 4). Relay!
- Pick up S[4] (4 seeds), reverse to CCW
- Lap 2: Drop in... (students trace the CCW path from S[4])

#### Assessment
- Students can trace a simple sow on paper (no relay)
- Students can trace a relay sow on paper
- Students can explain why the source pit is skipped on the first lap

---

### Session 3: Captures & Game-Over Logic (90 min)

**Goal**: Students understand capture rules in code and how the game ends.

#### Activities

**1. Capture condition checklist (15 min)**

A capture happens only if ALL of these are true:
1. ✅ Your last seed landed in an EMPTY pit on YOUR side
2. ✅ You sowed into enemy territory during this move
3. ✅ The opposite pit (enemy's matching pit) has seeds

If any condition fails, no capture. Have students create this checklist.

**2. Opposite pit mapping (10 min)**

In our code, opposite pits share the same index: `S[0] ↔ N[0]`, `S[1] ↔ N[1]`, etc.

This is simpler than some mancala variants where the mapping is mirrored. Have students verify with the board.

**3. Chain captures (25 min)**

After capturing one pit, check the next pit in the sowing direction:
- If it's also empty on your side → check opposite → capture if it has seeds
- Continue until: (a) your pit has seeds, or (b) opposite is empty

Walk through `performCaptures()` in the code (lines 561–615). Note the `while` loop with the `checkIndex--` traversal.

**Exercise**: Set up a chain capture scenario on the physical board. Have students predict the outcome, then verify in the app.

**4. Game-over detection (20 min)**

The game ends when neither player can make a legal move. This means:
- All pits have 0 or 1 seeds (no pit with ≥2)
- OR one player has no moves and the other also has no moves

At game end, remaining singletons go to whoever owns the pit.

**Code walk**: `isGameOver()` checks both players' move lists. `getFinalScores()` adds remaining seeds to captures.

**5. Why the game tree is huge (20 min)**

Compare game tree sizes:
- Shisima: ~3,360 positions (searchable to the end)
- Giuthi (6 pits, 4 seeds): estimated 10^15+ positions

**Exercise**: Calculate the branching factor:
- Average legal moves per turn: ~8-12 (eligible pits × 2 directions)
- At depth 5: 10^5 = 100,000 positions
- At depth 10: 10^10 = 10 billion positions

**Key teaching point**: This is WHY we need heuristics. We can't search to the end like in Shisima. We need to estimate how good a position is without knowing the final result.

#### Assessment
- Students can set up a capture scenario and verify it works in the app
- Students can explain why we need a heuristic for Giuthi but not for Shisima
- Students can estimate branching factor and tree size

---

### Session 4: The Evaluation Function — How AI Judges Positions (90 min)

**Goal**: Students understand what a heuristic evaluation function is and how its components interact.

#### Activities

**1. What is a heuristic? (15 min)**

Analogy: A restaurant critic can't eat every dish at every restaurant (that's like searching the full game tree). Instead, they use criteria:
- Food quality (most important)
- Service speed
- Atmosphere
- Price

Each factor gets a weight. The total score determines the rating.

Similarly, our AI can't search every possible future. Instead, it evaluates positions using weighted factors.

**2. The four evaluation factors (30 min)**

Our `evaluate()` function uses four factors (lines 702–738):

| Factor | What it measures | Default Weight | Why it matters |
|--------|-----------------|----------------|----------------|
| **Capture difference** | Net seeds captured (mine - theirs) | 5 | Most direct measure of winning |
| **Position (territory)** | Seeds on your side vs. theirs | 1 | More seeds = more future moves |
| **Mobility** | Number of legal moves available | 2 | More moves = more options |
| **Empty pits** | Empty pits on your side (vulnerability) | 1 | Empty pits can be captured into |

The formula: `score = (captures × w1) + (territory × w2) + (mobility × w3) - (empties × w4)`

**3. Experiment with weight sliders (25 min)**

The app has interactive sliders for each weight. Have students:

1. **Default weights**: Play a game against the AI at depth 3. Note the AI's style.
2. **Aggressive (capture=10, others=1)**: Play again. The AI should prioritize captures above all else. How does its play change?
3. **Defensive (empty=5, capture=1)**: Play again. The AI should avoid creating empty pits. How does it play?
4. **Mobile (mobility=10, capture=1)**: Play again. The AI should try to keep many playable pits.

**Discussion**: "Which weight setting was hardest to beat? Why?" There's no single right answer — this teaches that AI behavior emerges from parameter tuning.

**4. Code walk: evaluate() (20 min)**

Read through `evaluate()` together. Point out:
- The `isGameOver()` check at the top — if the game is over, we know the EXACT score
- The `weights` object — students can modify these values
- How each factor is computed from the game state
- How they're combined into a single number

**Key teaching point**: The evaluation function is the AI's "judgment." Changing it changes the AI's personality. This is how real game AI works — the search algorithm is generic, but the evaluation function is domain-specific.

#### Assessment
- Students can explain what each evaluation factor measures
- Students can predict how changing a weight will affect AI behavior
- Students can propose a new evaluation factor

---

### Session 5: Visualizing the Game Tree — How AI Thinks (90 min)

**Goal**: Students can read and interpret the game tree visualization and understand alpha-beta pruning.

#### Activities

**1. The game tree panel (20 min)**

When the AI thinks, it records every position it evaluates. The app displays this as a tree:
- Each node = a game position the AI considered
- Node color = score (green=good for AI, red=bad, grey=pruned)
- Connections show which move leads to which position
- Depth slider controls how many levels the AI searches

**Exercise**: Set depth to 2, make a move, and have the AI respond. Count the nodes. Then set depth to 4 and count again. Compare.

**2. The move evaluation panel (20 min)**

The app shows each top-level move the AI considered, with:
- The move itself (which pit, which direction)
- Whether it captures (and how many seeds)
- The minimax score
- The "best opponent response" the AI predicted

**Exercise**: Find a position where the AI chooses a capture move over a non-capture move. Verify the score difference makes sense.

**3. Alpha-beta pruning visualization (25 min)**

This is the key concept that Giuthi teaches better than Shisima:

In Shisima, the tree is small enough that pruning barely matters. In Giuthi, pruning is ESSENTIAL — without it, depth 4 would take minutes instead of seconds.

**How to see pruning in action:**
1. Set depth to 3
2. Make a move
3. Look at the tree panel — some branches are greyed out with "PRUNED" label
4. Compare node count with and without pruning

**The pruning principle**: Once the AI knows the opponent will choose a move that's worse for us than another option we've already found, there's no need to explore that branch further. It's like chess: "If my opponent can force a loss in this line, I won't even look at the rest of it."

**Restaurant analogy update**: You're choosing a restaurant. You've found one rated 8/10. You start checking another — the first review says "terrible service." You don't need to read the rest; you know it won't beat 8/10. You prune.

**4. Tree size estimation (10 min)**

The app shows estimated tree sizes:
- Depth 1: ~12 nodes
- Depth 2: ~144 nodes
- Depth 3: ~1,728 nodes
- Depth 4: ~20,736 nodes
- Depth 5: ~248,832 nodes

With pruning, actual nodes explored are typically 30-50% fewer.

**Exercise**: Calculate: if each node takes 1 microsecond to evaluate, how long does depth 5 take with vs. without pruning?

**5. Board size experiment (15 min)**

Change the board from 6 pits to 8 or 10 pits:
- Watch the branching factor increase
- Watch the tree size explode
- Watch the AI take longer to think

**Key teaching point**: This is why chess (branching factor ~35) and Go (branching factor ~250) are hard for AI. More options per move = exponentially more positions to consider.

#### Assessment
- Students can identify pruned branches in the tree visualization
- Students can explain why pruning reduces search time
- Students can predict that larger boards increase search time exponentially

---

### Session 6: Modify, Extend, Showcase (90 min)

**Goal**: Students modify the AI's behavior and present their findings.

#### Activities

**1. Modification challenges (50 min)**

Students choose one or more challenges:

**Challenge A: New evaluation factor (Intermediate)**
Add a 5th evaluation factor: "seed distribution" — reward positions where seeds are spread evenly (no pit has too many or too few).
```javascript
// Hint: calculate the standard deviation of seed counts
// Lower deviation = more even = better
```

**Challenge B: Opening book (Advanced)**
Hard-code the AI's first move to always play the pit with the most seeds going clockwise. Compare results with and without the opening book.

**Challenge C: Difficulty levels (Intermediate)**
Add an "Easy" mode where the AI randomly picks from its top 3 moves instead of always picking the best. Add a "Hard" mode that increases depth to 6.

**Challenge D: Board size experiment (Beginner)**
Change the board to 8 pits × 6 seeds. Play 5 games at each depth (1–5). Record win/loss/draw. Does deeper search always help? Are there positions where depth 2 beats depth 4?

**Challenge E: Custom heuristic (Advanced)**
Design your own evaluation function from scratch. What factors do you think matter most in Giuthi? Test your heuristic against the default one.

**2. Code review and presentation (40 min)**

Each student/group presents:
- What they modified
- Why they chose that modification
- Results: did it make the AI better, worse, or different?
- What they learned about AI from the experience

**Discussion questions:**
- "Is a deeper search always better?" (Not necessarily — deeper search with a bad heuristic can be worse than shallow search with a good one)
- "If you could change one thing about the evaluation function, what would it be?"
- "How does this connect to real AI like chess engines or self-driving cars?" (Chess engines use the same minimax + heuristic approach; self-driving cars use different AI but face the same tradeoff between search depth and evaluation quality)

#### Assessment
- Students complete at least one modification challenge
- Students can explain their modification's effect on AI behavior
- Students connect Giuthi AI concepts to broader AI applications

---

## Differentiation by Age

### Ages 10–12
- Focus on Sessions 1–3 (rules, state, sowing, captures)
- Lighter touch on evaluation function — use the sliders but don't deeply analyze the code
- Skip the tree visualization details (Session 5 can be simplified to "watch the AI think")
- Emphasize physical play with egg cartons before using the app

### Ages 13–15
- Full curriculum, all 6 sessions
- Spend extra time on Session 4 (evaluation function) — this is the key concept
- Modification challenges: focus on A, C, and D
- Connect to algebra: the evaluation function is a linear equation

### Ages 16–17
- Full curriculum with deeper code analysis
- Add complexity analysis: O(b^d) where b = branching factor, d = depth
- Modification challenges: focus on B and E (opening book, custom heuristic)
- Discuss the minimax theorem and Nash equilibrium
- Introduce Monte Carlo Tree Search as the next step beyond minimax (this is what AlphaGo uses)

---

## CSTA / ISTE Standards Alignment

| Standard | Covered In |
|----------|-----------|
| CSTA 2-A-4-2: Use data to highlight cause-effect relationships | Session 4 (evaluation weights) |
| CSTA 2-A-5-6: Develop programs using procedures/functions | Session 2 (sowing functions) |
| CSTA 2-CS-3-3: Identify how computer science impacts culture | Session 1 (Kenyan game culture) |
| CSTA 3A-A-3-3: Evaluate how decisions in algorithm design impact efficiency | Session 5 (pruning) |
| CSTA 3A-A-5-4: Classify problems as tractable vs. intractable | Session 3 (game tree size) |
| ISTE 4: Innovative Designer — iterate on solutions | Session 6 (modification challenges) |
| ISTE 5: Computational Thinker — develop algorithms | Sessions 2–5 |

---

## Assessment Rubric

| Criterion | Novice (1) | Developing (2) | Proficient (3) | Advanced (4) |
|-----------|-----------|----------------|----------------|--------------|
| **Rule comprehension** | Can play with prompting | Can play independently | Can explain rules to others | Can identify rule interactions |
| **Code understanding** | Reads code with help | Traces code execution | Explains code logic independently | Modifies code successfully |
| **AI concepts** | Knows minimax exists | Can describe minimax steps | Explains pruning + heuristic | Compares search strategies |
| **Modification quality** | Followed tutorial | Made simple changes | Made meaningful changes | Made creative extensions |
| **Presentation** | Reads from notes | Explains basic concepts | Explains with examples | Answers questions confidently |

---

## Teacher Resources

### Physical Materials
- Egg cartons (2 rows × 6 cups each) or wooden mancala boards
- 48 beads, beans, or pebbles per board
- Printed copies of the rules (1 per student pair)

### Digital Resources
- `index.html` — the complete interactive app (open in any browser)
- `starter/index.html` — student template with guided TODOs
- This lesson plan

### Background Reading for Teachers
- *Mancala Board Games* by L. Russ (UK: British Museum Press) — comprehensive reference
- Wikipedia: [Giuthi](https://en.wikipedia.org/wiki/Giuthi) — rules overview
- Mancala wiki at mancala.fandom.com — variant comparisons

### Cross-Curricular Connections
- **Math**: Modular arithmetic (sowing paths), combinatorics (game tree size), statistics (evaluation weights)
- **Social Studies**: African cultures, traditional games, oral traditions
- **Computer Science**: Algorithms, complexity theory, AI/ML foundations
- **Critical Thinking**: Strategy, planning, cause-effect reasoning

---

## Progression: What Comes Next

| Game | Complexity | New Concept | Status |
|------|-----------|-------------|--------|
| Shisima | ★☆☆☆☆ | Minimax basics, full game tree search | ✅ Done |
| **Giuthi** | ★★☆☆☆ | **Heuristic evaluation, alpha-beta visualization, relay sowing** | **This course** |
| Kiothi | ★★★☆☆ | State tracking, pre-game setup phase, position memory | Next |
| Bao la Kiswahili | ★★★★★ | Complex capture rules, "tax" moves, tournament-level AI | Future challenge |

After Giuthi, students understand:
- ✅ How AI searches game trees
- ✅ Why heuristics are needed for large games
- ✅ How pruning makes search efficient
- ✅ How evaluation functions shape AI "personality"

Kiothi will introduce **state tracking** (remembering which pits have been "activated") and a **pre-game setup phase** where players take turns placing seeds before sowing begins — adding a new strategic dimension.