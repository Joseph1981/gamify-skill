# /gamify — Game Creation Skill for Claude Code

PDF 교과서를 과목별 최적 게임 패턴으로 자동 변환하는 Claude Code 커스텀 슬래시 커맨드.

## Usage

```bash
/gamify 국어        # Sentence collection pattern
/gamify 역사        # Sentence collection pattern
/gamify 수학        # Math thinking skills pattern
/gamify 방탈출       # Photo-to-escape-room pattern (NEW)
/gamify all         # Process all subjects
```

## Installation

Copy `gamify.md` to your Claude Code commands directory:

```bash
cp gamify.md ~/.claude/commands/gamify.md
```

Then use `/gamify <subject>` in any Claude Code session.

## Game Patterns

### Pattern A: Sentence Collection (문장 수집)

For literacy-based subjects: 국어, 영어, 도서, 역사, 사회, 과학

- 10 sentence cards per mission (5 correct + 5 distractors)
- Tap to judge → immediate feedback with explanation
- Score: +10% correct, -15% wrong
- 3 hint types with limited uses
- Role-based narrative briefings

### Pattern C: Photo-to-Escape-Room (책장 사진 → 거실 방탈출)

For homeschool families with mixed-age siblings (e.g. JP's Sharon·Erin·Aaron). 
Bookshelf photo → 1-hour family escape room blending **physical books + tablet input**.

- Input: 5–10 bookshelf photos (HEIC/JPG) + child profile data
- Output: 6-stage escape room deployed to storyline-study `/games/escape/today-{slug}`
- Mechanism: child opens a real book → reads → extracts a key word/sentence → enters answer on iPad → next stage unlocks
- Each child plays on their own pad (independent localStorage progress)
- Strength differentiation: narrative (oldest) / observation·numbers (twin) / English read-aloud (youngest + parent)
- Anti-comparison built in: twins solve different tracks that converge at the finale

**Reference case:** [Baxter Missing Mystery (2026-04-25)](https://github.com/moomoogrange/storyline-study) — 6 stages from Owl Diaries · Missing Piece · Pied Piper · 전천당 · Fly Guy · 먼나라 이웃나라 · GRIT.

**Methodology doc:** Obsidian wiki `06-homeschool/systems/photo-to-escape-room-method.md`.

### Pattern B: Math Thinking (수학 사고력)

For math only — no multiple choice. Thinking skills focused.

| Sub-pattern | Mechanic | Trains |
|-------------|----------|--------|
| Hesse Mental Math | Step-by-step trick reveal | Pattern chunking |
| Pattern Chain | Sequential mental math | Working memory |
| Photo Memory (Kim's Game) | See → hide → recall | Visual memory + calculation |
| Decomposition Puzzle | Multiple solution paths | Flexible thinking |
| Number Crafting | Build target from given numbers | Reverse reasoning |
| Balance Scale | Complete equations | Algebraic thinking |
| Strategy Puzzle | Nim game, path optimization | Strategic thinking |

## Design Philosophy

Based on:
- **d-school / Institute of Play** — 7 Game-Like Learning Principles
- **RealWorld Studio** — Mission Card game creation system
- **Hesse** — Mental arithmetic pattern recognition
- **Kim's Game** — Spy photo-memory training

### 7 Principles

1. Everyone is a participant (role assignment)
2. Challenge is constant ("need to know" tension)
3. Learning happens by doing (game action = learning)
4. Feedback is immediate
5. Failure = iteration (explain, don't punish)
6. Everything interconnected (systems thinking)
7. It feels like play

## Pipeline

1. **Pattern Selection** — subject determines game pattern automatically
2. **PDF Scan** — find new PDFs in Obsidian vault
3. **MD Conversion** — extract all text content
4. **Curriculum Analysis** — backwards design from learning goals
5. **Mission Generation** — create game content matching the pattern
6. **Page Creation** — generate Next.js game pages
7. **Navigation Update** — wire up routing and nav components
8. **Type Check** — `tsc --noEmit` must pass
9. **Report** — summary of what was created

## Platform

Built for [MooMoo Grange](https://grange.moomooranch.net) — a gamified homeschool learning platform.

## License

MIT
