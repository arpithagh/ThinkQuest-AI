# 🎮 ThinkQuest AI

**AI-driven, procedurally generated math learning games to help students practice and master math.**

ThinkQuest AI lets a teacher describe a game in plain English — *"Create a fast-paced runner game for multiplication with hard difficulty"* — and turns it into a playable, adaptive math game in seconds. Students play, the system silently tracks their mastery of each skill, and difficulty re-tunes itself in real time using a Bayesian Knowledge Tracing model and a trained Random Forest classifier — not just `if accuracy > 80` heuristics.

---

## ✨ Highlights

- 🗣️ **Prompt-to-game generation** — an LLM (Groq Llama 3.3 70B, falling back to Gemini) parses a teacher's natural-language request into a structured game config (game type, operations, difficulty, theme, speed).
- 🎲 **Procedural question generation** — unlimited questions for addition, subtraction, multiplication, division, comparison, and AI-generated word problems, plus an extended topic catalog covering fractions, decimals, percentages, algebra, trigonometry, geometry, calculus, statistics, and probability.
- 🧠 **Real adaptive learning, not just thresholds** — a **Bayesian Knowledge Tracer** estimates per-skill mastery, and a **scikit-learn RandomForest** predicts the probability of a correct next answer; together they drive live difficulty adjustments.
- ⚡ **Dual-layer difficulty engine** — a lightweight client-side engine adjusts pacing instantly during play, while the server-side ML model is the authoritative, persistent record used across sessions.
- 🎮 **Five distinct game mechanics** sharing one backend: a grid-unlock puzzle, a lane-switching runner, a shooter, a quiz, and a Phaser-powered "Kangaroo Hop" game.
- 👩‍🏫 **Live multiplayer sessions** — teachers generate a join code, students join from any device, and a real-time leaderboard updates as they play.
- 📊 **Analytics dashboard** — accuracy trends, per-operation/difficulty breakdowns, daily activity heatmaps, and an AI-generated performance summary per student.
- 🛟 **Graceful degradation everywhere** — every AI call (question generation, hints, reports, level design) has a deterministic, offline fallback if the LLM or ML stack is unavailable.
- 🔒 **Anti-cheat by design** — correct answers are stripped server-side before being sent to the browser.

---

## 🕹️ The Games

| Game | File | Mechanic |
|---|---|---|
| 🧩 Puzzle Quest | `puzzle_game.html` | Solve problems to unlock tiles and navigate a grid to the goal |
| 🏃 Runner | `runner_game.html` | Switch lanes to land on the correct-answer gate |
| 👽 Alien Blaster | `alien_blaster.html` | Shoot the correct answer before it gets away |
| ❓ Quiz | `quiz_game.html` | Classic timed multiple-choice quiz |
| 🦘 Kangaroo Hop | `kang.html` (Phaser 3) | Match shapes/answers as they scroll past |

Each game pulls questions from the same backend, runs its own visual theme (space / ocean / jungle / fantasy / candy), and feeds answers back into the shared adaptive-learning pipeline.

---

## 🏗️ Architecture

```
ai_math_game/
├── backend/
│   ├── app.py                  # Flask entry point, SQLite session stores, blueprint wiring
│   ├── ai_client.py             # Unified Groq → Gemini → local-fallback AI client
│   ├── prompt_parser.py         # Natural-language prompt → structured game config
│   ├── math_pcg.py              # Procedural math question generator
│   ├── student_model.py         # SQLite-backed student/performance data layer
│   ├── adaptive_ai.py           # Difficulty orchestration (ML-first, rule-based fallback)
│   ├── ml_adaptive.py           # Bayesian Knowledge Tracing + RandomForest predictor
│   ├── models/                  # Trained model artifacts (performance_model.pkl)
│   └── routes/
│       ├── api_routes.py        # Question/answer/report/analytics endpoints
│       └── session_routes.py    # Multiplayer session create/join/stats/end
├── frontend/
│   ├── teacher_prompt.html      # Teacher dashboard: topic picker, game launcher, live session UI
│   ├── puzzle_game.html/js
│   ├── runner_game.html/js
│   ├── alien_blaster.html
│   ├── quiz_game.html
│   ├── kang.html + kang_game.js (Phaser 3)
│   ├── adaptive_difficulty.js   # Shared client-side DDA engine
│   ├── question_fallback.js     # Offline question generator (used if API is unreachable)
│   ├── session_join.html        # Student join screen
│   ├── analytics_dashboard.html # Teacher analytics
│   └── style.css / kangaroo.css
├── database/
│   └── init_db.py               # Creates students.db (students, performance, difficulty_tracking)
├── ACADEMIC_DOCUMENTATION_NEW.md
└── requirements.txt
```

### How a session flows

1. **Teacher** picks a topic or writes a prompt → `PromptParser` (LLM) builds a game config, enriched with theme assets and speed presets.
2. **Launch Session** creates a 6-character join code, persisted in SQLite (`GameSessionStore`).
3. **Students** join via `session_join.html` with the code + their name; a stable `student_id` is generated and registered.
4. **In-game loop**: `generate_question` → server picks current difficulty → `MathQuestionGenerator` produces a question (correct answer stripped before sending) → student answers → `submit_answer` records the result, runs the adaptive model, and updates difficulty for next time.
5. **Adaptive difficulty** runs on two layers simultaneously:
   - **Client** (`adaptive_difficulty.js`): a rolling score of accuracy/speed/streak adjusts pacing instantly, question to question.
   - **Server** (`ml_adaptive.py`): a Bayesian Knowledge Tracer updates per-skill mastery, and a RandomForest predicts next-question success — together they decide whether to persist a difficulty change.
6. **Teacher dashboard** polls `session_stats` for a live leaderboard; **analytics dashboard** queries the full performance history for deeper reporting.

---

## 🧠 The Adaptive Learning Model

- **Bayesian Knowledge Tracing (Corbett & Anderson, 1994)** — for each `(student, operation)` pair, tracks `P(know)` using four parameters: prior knowledge, learning rate, guess probability, and slip probability. Updated via Bayes' rule after every answer.
- **RandomForestClassifier (scikit-learn)** — trained on 5,000 synthetic student trajectories, predicts `P(correct on next question)` from 8 features: rolling accuracy, average response time, current streak, total questions answered, difficulty level, BKT mastery, recent accuracy, and time trend.
- **Decision rule**: mastery ≥ 0.60 *and* `P(correct)` ≥ 0.65 → promote difficulty. Mastery < 0.35 *and* `P(correct)` < 0.40 → demote. Otherwise maintain.
- **Fallback**: if scikit-learn / the trained model is unavailable, the system automatically drops to simple accuracy/response-time thresholds (`accuracy ≥ 80%` → increase, `≤ 50%` → decrease).

---

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- A modern browser (Chrome, Firefox, Safari, Edge)
- *(Optional)* a Groq or Gemini API key for AI-generated questions, hints, and reports — the system runs fully offline otherwise, using deterministic fallbacks

### Installation

```bash
# 1. Clone the repo
git clone https://github.com/arpithagh/ThinkQuest-AI.git
cd ThinkQuest-AI/ai_math_game

# 2. Install dependencies
pip install -r requirements.txt

# 3. (Optional) configure AI provider
echo "GROQ_API_KEY=your_key_here" > backend/.env
# or: echo "GEMINI_API_KEY=your_key_here" > backend/.env

# 4. Initialize the database
cd database && python init_db.py && cd ..

# 5. Start the server
cd backend && python app.py
```

Then open **http://localhost:5000** in your browser.

---

## 🎯 Usage

### For Teachers
1. Open the dashboard at `http://localhost:5000`.
2. Pick a topic/subtopic, or type a prompt like:
   > *"Build a relaxed ocean-themed puzzle for practicing addition and subtraction"*
3. Choose **Quick Test** to play solo, or **Launch Session** to get a shareable join code and watch a live leaderboard as students play.

### For Students
- Join a session at `session_join.html?code=XXXXXX`, or open a game link directly.
- Play any of the five games — questions adapt to your performance automatically.

### Example Prompts to Try
- *"Division practice in a Space theme with fast gameplay and no hints"*
- *"Fast-paced runner game for multiplication and division practice with adaptive difficulty"*
- *"Create a fast-paced kangaroo game for addition and subtraction"*

---

## 🔌 API Overview

| Endpoint | Purpose |
|---|---|
| `POST /api/parse_prompt` | Parse a teacher's natural-language prompt into a game config |
| `POST /api/create_session` / `GET /api/get_session/<id>` | Multiplayer session lifecycle |
| `POST /api/join_session` | Student joins a session |
| `POST /api/generate_question` | Get the next question (answer never sent to client) |
| `POST /api/submit_answer` | Submit an answer, trigger adaptive difficulty update |
| `GET /api/session_stats/<id>` | Live leaderboard for the teacher dashboard |
| `POST /api/ai_hint` / `POST /api/ai_report` | AI-generated hints and post-game feedback |
| `GET /api/analytics/<student_id>` | Full performance analytics for a student |
| `GET /api/analytics/all_students` | Class-wide leaderboard |

---

## 🛠️ Tech Stack

**Backend:** Python · Flask · Flask-CORS · SQLite · scikit-learn · joblib · Groq / Gemini APIs
**Frontend:** HTML5 · CSS3 · JavaScript (ES6+) · Canvas API · Phaser 3
**AI/ML:** Bayesian Knowledge Tracing · RandomForest classifier · LLM-based prompt parsing & content generation

---

## 🔮 Roadmap

- [ ] Multiplayer-safe database (move beyond SQLite for concurrent classroom sessions)
- [ ] Unit tests for the BKT/RandomForest adaptive logic
- [ ] Reconcile client-side vs. server-side difficulty signals into a single source of truth
- [ ] Curriculum-standard alignment and exportable progress reports
- [ ] Voice control / accessibility improvements

---

## 📄 License

Created for educational purposes. Feel free to use, modify, and distribute for learning and teaching.

---

Happy learning! 🎓
