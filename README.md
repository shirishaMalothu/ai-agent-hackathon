
# SkillLens AI — Skill Assessment & Personalised Learning Plan Agent
AI-Powered Skill Assessment Agent 

Q: What It Does?

A resume tells you what someone *claims* to know — not how well they actually know it.

"SkillLens AI" takes a Job Description and a candidate's resume, automatically extracts the required skills, then "conversationally interviews the candidate" on each skill via a real AI-powered chat. It identifies genuine proficiency levels, uncovers gaps, and generates a "personalised 8-week learning plan" with curated resources.

## Live Demo

🚀 **[Open the app](index.html)** — runs entirely in the browser, no backend needed.

## Features

| Feature | Description |
|---|---|
| 🧠 Skill Extraction | Auto-extracts 5-6 key skills from any JD |
| 💬 Conversational Assessment | 2-3 adaptive questions per skill, follow-ups based on answers |
| 📊 Honest Scoring | Scores 1-10 per skill, scored by Claude based on actual answers |
| 🎯 Gap Analysis | Identifies critical/medium/low gaps vs job requirements |
| 📚 Learning Plan | Personalised 8-week plan with real resources (free + paid) |
| ⚡ Instant Results | Overall match %, hiring recommendation, AI verdict |

## Architecture

┌─────────────────────────────────────────────────────────────┐
│                        BROWSER (Frontend)                    │
│                                                              │
│  ┌──────────┐    ┌───────────────┐    ┌──────────────────┐  │
│  │  SETUP   │───▶│  ASSESSMENT   │───▶│  RESULTS & PLAN  │  │
│  │  (JD +   │    │  CHAT AGENT   │    │  (Scores, Plan,  │  │
│  │  Resume) │    │  (Adaptive)   │    │   Summary)       │  │
│  └──────────┘    └───────┬───────┘    └──────────────────┘  │
│                          │                                   │
└──────────────────────────┼───────────────────────────────────┘
                           │ API Calls
                           ▼
              ┌────────────────────────┐
              │   Claude AI API        │
              │  (claude-sonnet-4)     │
              │                        │
              │  3 Agents:             │
              │  1. Skill Extractor    │
              │  2. Question Generator │
              │  3. Scorer + Planner   │
              └────────────────────────┘

### Agent Pipeline (Step-by-Step)

Step 1: SKILL EXTRACTION
  Input: Job Description text
  Agent: Claude extracts top 5-6 skills as structured JSON
  Output: ["Python", "FastAPI", "Docker", "AWS", "PostgreSQL"]

Step 2: CONVERSATIONAL ASSESSMENT (per skill)
  Loop for each skill:
    Q1: Foundational question based on resume + skill
    User answers →
    Q2: Follow-up based on Q1 answer (adaptive)
    User answers →
    SCORE: Claude scores 1-10 based on both answers

Step 3: GAP ANALYSIS + LEARNING PLAN
  Input: All scores + original JD + resume
  Agent: Claude generates structured JSON with:
    - Overall match percentage
    - Per-skill gap classification (low/medium/high)
    - 8-week learning plan with real resources
    - AI hiring verdict
  Output: Rendered results dashboard

### Scoring Logic

Each skill is scored on a **1-10 scale**:

| Score | Label | Meaning |
|---|---|---|
| 8-10 | Strong | Can use in production, goes beyond basics |
| 5-7 | Partial | Knows concepts, limited real-world depth |
| 3-4 | Beginner | Surface awareness only |
| 1-2 | Gap | No meaningful exposure |

The scoring prompt instructs Claude to evaluate:
- Correctness of answers
- Depth beyond surface-level knowledge
- Practical experience signals
- Compared to what the JD actually requires

## Tech Stack

- **Frontend**: Pure HTML + CSS + Vanilla JavaScript (zero dependencies)
- **AI**: Anthropic Claude API (`claude-sonnet-4-20250514`)
- **Deployment**: Static file — runs in browser, no server needed
- **Cost**: Only Claude API usage (~$0.01-0.05 per full assessment)

## Local Setup (2 minutes)

### Option 1: Direct Browser (Easiest)
```bash
```
git clone https://github.com/YOUR_USERNAME/skilllens-ai
cd skilllens-ai
open index.html   # Mac
# OR
start index.html  # Windows

The app runs fully in the browser — Claude API calls are made directly from the frontend.

### Option 2: Local Server
```bash
```
cd skilllens-ai
python -m http.server 8080
# Open http://localhost:8080
```
```
### Getting an API Key
1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Create an account → get API key
3. The app prompts for it on first use (or edit `API_KEY` in `index.html`)


## Sample Input / Output

### Input: Job Description
```
```
Senior Python Backend Engineer
Required: Python (4+ years), FastAPI, PostgreSQL, Docker, AWS, REST API design
Nice to have: Machine Learning (scikit-learn, pandas), Redis
```

### Input: Resume
```
Ravi Kumar | 2.5 years experience
Skills: Python, Django, PostgreSQL (basic), MySQL, Git, Heroku
Experience: Django REST APIs for 50k-user e-commerce app, Flask freelance projects
```

### Output: Skill Scores
```json
{
  "overall": 58,
  "skills": [
    { "name": "Python", "score": 7, "gap": "low", "note": "Solid Django/Flask, needs FastAPI exposure" },
    { "name": "PostgreSQL", "score": 5, "gap": "medium", "note": "Knows basics, lacks query optimization" },
    { "name": "Docker", "score": 2, "gap": "high", "note": "No containerization experience" },
    { "name": "AWS", "score": 3, "gap": "high", "note": "Only basic EC2, no Lambda/S3/RDS" },
    { "name": "FastAPI", "score": 3, "gap": "high", "note": "Used Django, never FastAPI" }
  ]
}
```

### Output: Learning Plan (excerpt)
```json
{
  "plan": [
    {
      "week": "Week 1-2",
      "focus": "FastAPI & Modern Python APIs",
      "resources": [
        { "title": "FastAPI Official Tutorial", "type": "free", "url": "https://fastapi.tiangolo.com/tutorial/", "time": "10 hrs" },
        { "title": "Build APIs with FastAPI - YouTube", "type": "free", "url": "https://youtube.com/...", "time": "4 hrs" }
      ],
      "outcome": "Build a CRUD API with FastAPI + PostgreSQL"
    },
    {
      "week": "Week 3-4",
      "focus": "Docker & Containerization",
      "resources": [
        { "title": "Docker Get Started", "type": "free", "url": "https://docs.docker.com/get-started/", "time": "8 hrs" }
      ],
      "outcome": "Dockerize your FastAPI app with docker-compose"
    }
  ]
}
```

---

## File Structure

```
skilllens-ai/
├── index.html          # Complete app (single file)
├── README.md           # This file
├── ARCHITECTURE.md     # Detailed architecture notes
└── samples/
    ├── sample-jd.txt   # Sample job description
    └── sample-resume.txt # Sample resume
```

---

Q: Why This Approach Works?

1. **Conversational > Forms**: Unlike static scoring rubrics, conversation adapts to each candidate. A follow-up question reveals whether the first answer was genuine knowledge or guesswork.

2. **Adjacent skill focus**: The learning plan intentionally targets skills *adjacent* to what the candidate already knows (e.g., Django → FastAPI, Heroku → Docker → AWS), making learning realistic and fast.

3. **Structured AI pipeline**: Each Claude call has a focused job (extract, question, score, plan) — this is more reliable than one giant prompt.

4. **Zero backend**: The entire pipeline runs in the browser, making deployment instant and free.


## Demo Video Script (3-5 min)

1. **(0:00-0:30)** Open the app, explain the problem — resumes lie
2. **(0:30-1:30)** Paste sample JD + resume, click Start → watch skills get extracted
3. **(1:30-3:00)** Walk through 2-3 skill assessments live — show adaptive questions
4. **(3:00-4:00)** Show results — scores, gap analysis, 8-week plan
5. **(4:00-5:00)** Explain architecture, scoring logic, adjacent skill philosophy

