Convert learning content into gamified experiences for the MooMoo Grange platform.
Automatically selects the right game pattern per subject.

## Arguments
- $ARGUMENTS: Subject name or command
  - Sentence collection subjects: "국어", "영어", "도서", "역사", "사회", "과학"
  - Math thinking: "수학"
  - Photo-to-escape-room: "방탈출" (또는 "escape-room")
  - Process all: "all"

## Paths

| Item | Path |
|------|------|
| Obsidian vault | `~/Library/Mobile Documents/iCloud~md~obsidian/Documents/JP-SB/00_kb/raw/06-homeschool/` |
| Platform repo | `/tmp/storyline-study/` (Joseph1981/storyline-study) |
| Deploy | grange.moomooranch.net (Vercel auto-deploy) |

---

## Design Philosophy

Every game MUST follow these principles. Non-negotiable.

### 7 Game-Like Learning Principles (d-school / Institute of Play)

| # | Principle | How we apply |
|---|-----------|-------------|
| 1 | Everyone is a participant | Assign meaningful roles (탐정, 연구원, 기자, 목자 등) |
| 2 | Challenge is constant | "Need to know" tension — resources just out of reach |
| 3 | Learning happens by doing | The game action itself IS the learning act |
| 4 | Feedback is immediate | See progress/gaps DURING play, not after |
| 5 | Failure = iteration | Wrong answers teach via explanation, not punishment |
| 6 | Everything interconnected | Cause-effect, systems thinking, pattern recognition |
| 7 | It feels like play | Inquiry and creativity, not compliance |

### Mission-Quest Structure (RealWorld Studio + d-school hybrid)

```
Game (과목)
 └─ Mission (스토리 단위 + 학습목표)
      └─ Quest (개별 게임 라운드)
           ├─ Player Action (플레이어가 하는 행동)
           ├─ Conditional Reaction (조건별 피드백)
           └─ Wrong Answer Reaction (오답 피드백)
```

- **"Need to Know"** framing — students discover WHY through gameplay
- Use "mission/quest/playtest" language, NOT "unit/activity/test"
- Mission lock/unlock for progression gating (이전 미션 완료 → 다음 미션 해제)

### Assessment via Play
- Game action = assessment (no quiz feeling)
- Assess BOTH content AND competencies (systems thinking, pattern recognition)
- Rubric: novice(1) → apprentice(2) → master(3)

### Systems Thinking Integration
- All explanations include "왜?" with cause-effect reasoning
- Non-target distractors test STRUCTURE, not surface features
- Show patterns and interconnections across concepts

---

## Game Pattern Selection

**The skill automatically selects the game pattern based on subject.**

### Pattern A: 문장 수집 (Sentence Collection)

**Subjects:** 국어, 영어, 도서(성경/고전), 역사, 사회, 과학

**Why this pattern works:** "이 문장이 맞는지 판별하는 행위" 자체가 문해력 학습.

**Reference implementation:** `/tmp/storyline-study/lib/koreanMissions.ts`

**Core mechanic:**
- 10 sentence cards per mission (5 target + 5 non-target)
- Tap to select → immediate feedback
- Score: START=50%, CORRECT=+10%, WRONG=-15%, WIN=100%, LOSE=0%
- 3 hint types: 👂 ear(3회) / 👃 nose(2회) / 🐄 rumination(2회)
- XP reward tied to difficulty: 100(novice) / 150(apprentice) / 200(master)

**Sentence design rules:**
- Target: clearly demonstrate concept with WHY explanation
- Non-target: **plausible distractors** testing structural understanding
- Every explanation must teach with cause-effect reasoning
- Age-appropriate Korean for the grade level

**Mission briefing rules:**
- Assign a ROLE: "너는 지금 [역할]이야!"
- "Need to know" framing: why does this matter?
- MooMoo ranch / 목자 narrative context

**Difficulty scaling:**
- 1 (novice): Clear distinction, concrete examples
- 2 (apprentice): Subtler distinctions, deeper understanding
- 3 (master): Edge cases, systems thinking required

**Minimum targets:**
- 10+ missions per subject (100+ sentence cards)
- ~5 missions per semester balance
- At least 1 difficulty-3 per grade

### Pattern B: 수학 사고력 (Math Thinking)

**Subject:** 수학 only

**Why a different pattern:** 수학은 "판별"이 아니라 "추론하고 조합하는" 과목. 문장 수집에 억지로 끼우면 수학의 본질이 죽음.

**Reference implementation:** `/tmp/storyline-study/lib/mathTricks.ts`

**Design philosophy:**
- 헤세(Hesse)식 암산: 패턴 인식 → 내면화 → 조합
- 규칙은 단순, 복잡성은 사고에서 나옴 (체스처럼)
- 답을 "선택"이 아닌 "만들어내는" 행위
- 계산/추론 과정 자체가 게임플레이

**Sub-patterns (mix and match per mission):**

#### B-1: 헤세 암산 트릭 (Hesse Mental Math)
- Step-by-step visual trick reveal
- Auto-generated practice problems
- Existing type: `MathTrick` with `TrickStep[]` and `genProblem()`
- Categories: addition, multiplication, squaring, division, pattern

#### B-2: 패턴 체인 (Pattern Chain)
- 연쇄 암산: "답→다음 문제 입력" 체인
- 작업 기억(working memory) + 패턴 유지 훈련
- 중간 결과를 머릿속에 유지하면서 다음 단계 진행
- Timer pressure (optional) for advanced levels

#### B-3: 포토메모리 (Kim's Game / Spy Memory)
- 보고 → 기억하고 → 머릿속에서 돌리는 전 과정이 게임플레이
- Levels:
  - L1: 숫자 5개, 3초 → 순서 기억
  - L2: 수식 1개, 5초 → 시각→계산 변환
  - L3: 패턴 카드 3장, 5초 → 패턴 청킹
  - L4: 구구단 표 일부, 3초 → 공간+숫자 기억
  - L5: 복합 수식 체인 → 작업 기억 극한

#### B-4: 분해 퍼즐 (Decomposition Puzzle)
- 같은 식을 여러 방법으로 풀기
- "어떤 경로가 더 빠른가?" 비교
- 유연한 사고, 패턴 청킹 훈련
- Example: 48×5 = (50×5)−(2×5) vs (48×10)÷2

#### B-5: 수식 조합 (Number Crafting)
- 주어진 숫자+연산자로 목표값 만들기
- 역추론, 유연한 계산
- Example: "3, 5, 7, 2로 24 만들어라"

#### B-6: 균형 맞추기 (Balance Scale)
- 양팔저울처럼 등식 완성
- 등호 이해, 대수적 사고
- Example: "□ + 3 = 5 + □"

#### B-7: 전략 퍼즐 (Strategy Puzzle)
- 님 게임, 경로 최적화
- 선택의 결과 예측, 전략적 사고
- 체스/바둑 사고방식 적용

**Math difficulty scaling:**
- 1 (novice): Single-step, small numbers, generous time
- 2 (apprentice): Multi-step, larger numbers, pattern recognition
- 3 (master): Chain operations, working memory limit, strategy required

### Pattern C: Photo-to-Escape-Room (책장 사진 → 거실 방탈출)

**Trigger:** $ARGUMENTS == "방탈출" or "escape-room"

**Why this pattern:** 디지털 화면 안에서 끝나는 방탈출은 책 읽기 학습이 사라진다. 실물 책을 *진짜로* 펼쳐 읽고 본문에서 답을 추출해야 하는 하이브리드 구조로 강제.

**Reference case:** [Baxter Missing Mystery](https://grange.moomooranch.net/games/escape/today-baxter-missing) (2026-04-25)

**Reference implementation:** `/tmp/storyline-study/lib/escapeRooms.ts` (extend `TODAY_ROOMS` array, all puzzles use existing `cipher` mechanism)

**Methodology doc:** Obsidian wiki `06-homeschool/systems/photo-to-escape-room-method.md`

**Inputs (3 required):**
| Input | Format | Source |
|-------|--------|--------|
| Bookshelf photos | HEIC/JPG 5-10 frames | `~/Downloads/방탈출게임용/` (or specified) |
| Child profiles | wiki page | `06-homeschool/profiles/{child}.md` |
| Mechanism catalog | wiki page | `01-moomoo-business/labs/ops-lab/experiments/2026-04-22_escape-room-mechanisms-for-storyline-study.md` |

**Non-negotiable principles:**
1. **Physical book + tablet hybrid** — answer comes from book content, not from page number coordinates
2. **Strength differentiation, no twin comparison** — Sharon=narrative track / Erin=observation·numbers / Aaron+parent=English read-aloud
3. **Independent localStorage per child** — each pad logs in with its own profile
4. **Reading comprehension only** — use *only* "Section 2: Reading Comprehension" of the mechanism catalog
5. **1 hour cap** — family attention window
6. **Meta-narrative book** — find one book whose back-cover copy unifies the entire story (e.g. *Owl Diaries* → "Baxter is missing" became the spine)

**6-stage skeleton:**

| # | Slot | Book category | Recommended cipher prompt |
|---|------|---------------|---------------------------|
| Opening | briefing | Meta-narrative book | Read aloud back-cover copy |
| 1 | Sharon track | Picture book (theme-heavy) | "What did the protagonist learn? One English word." |
| 2 | Aaron+parent | Foreign folktale (number facts) | "How many ___ in the story? Number." |
| 3 | Erin track | Series episode (specific volume) | "Name of the [object] introduced in this volume." |
| 4 | Aaron+parent | English picture book | "Write the protagonist's first English line, exact." |
| 5 | Twins coop | Knowledge book + map | Geographic ordering or matching |
| Finale | All three | Core-value book | "What did the protagonist do to the very end?" |

**Output structure (data-only — no new components):**
```typescript
// Append to lib/escapeRooms.ts
const TODAY_ROOMS: EscapeRoom[] = [
  {
    id: "today-{slug}",
    era: "today",   // ensure Era type & ERAS array include "today"
    emoji: "🦇",
    title: "...",
    titleEn: "...",
    hook: "...",
    difficulty: 2,
    xpReward: 300,
    year: "YYYY-MM-DD",
    briefing: "...",          // meta-narrative + role assignment
    historicalContext: "...", // book list + design rationale
    puzzles: [
      // 6× CipherPuzzle (existing mechanism, no UI changes)
    ],
  },
];
```

**Hub surface:**
- Add amber/gold featured banner to `/app/games/escape/page.tsx` (filter `r.era === "today"`)
- Add card with `🦇` emoji to `/app/games/page.tsx` GAMES array (first position)
- Both surfaces auto-deduplicate via `getAllRooms()`

**Answer-checking caveat:**
- AI cannot verify book-specific answers → mark `answer` field with reasonable guess + `hint: "※ JP: verify against your copy"` annotation
- Parent reviews answers before play, edits in source

**Design philosophy:**
- "Game = real book reading" — the puzzle is a *reading comprehension question* in disguise
- Anti-fragile to book editions — answers can be edited per family library
- The escape room is the *frame*; the actual learning is "you opened that book and read three pages of it"

### Pattern D: Future Extensions (not yet implemented)

- **매칭/연결형**: Drag-and-drop matching for 과학 분류, 지리, 연표
- **서사 분기형**: Choose-your-own-adventure for 성경, 역사 시뮬레이션

---

## Pipeline Steps

### 1. Determine Game Pattern
- If $ARGUMENTS is 국어/영어/도서/역사/사회/과학 → Pattern A (문장 수집)
- If $ARGUMENTS is 수학 → Pattern B (수학 사고력)
- If $ARGUMENTS is 방탈출/escape-room → Pattern C (Photo-to-Escape-Room) — skip steps 2-4 below; jump to 5C
- If $ARGUMENTS is "all" → Process each subject with its matching pattern

### 2. Scan Source Material
- `{VAULT_PATH}/$ARGUMENTS/` 에서 PDF 검색
- Skip PDFs that already have a corresponding .md file
- If "all", scan all subject subfolders

### 3. Convert to MD
For each new PDF:
- Extract ALL text content (every page, table, sidebar)
- Save as .md in the same directory
- Preserve structure: headings, lists, tables

### 4. Analyze Curriculum (Backwards Design)
Read all .md files and identify — START with learning goals, work backwards:
- Subject, grade level, semester
- Unit titles and **enduring understandings**
- Key concepts: what must students KNOW and DO?
- Important terms, cause-effect relationships, common misconceptions
- **"Need to know" challenge** per unit

### 5A. Generate Missions — Pattern A (Sentence Collection)

**File:** `/tmp/storyline-study/lib/{subject}Missions.ts`

Follow `koreanMissions.ts` pattern exactly:
- Export types matching KoreanMission structure
- Each mission = 10 sentences (5 target + 5 non-target)
- 3 hints per mission (👂/👃/🐄)
- Score constants: START=50, CORRECT=+10, WRONG=15, WIN=100, LOSE=0
- Mission briefing with role + "need to know" framing
- Every sentence.explanation with cause-effect reasoning

**Subject themes:**

| Subject | Emoji | Color gradient | Title | Role examples |
|---------|-------|---------------|-------|--------------|
| 국어 | 🐑 | amber→yellow | 목자의 음성 | 작가, 편집자, 기자 |
| 영어 | 📖 | blue→indigo | Voice Hunter | Explorer, detective |
| 도서 | 📚 | purple→violet | 지혜의 서재 | 사서, 학자, 현자 |
| 역사 | 🏛️ | orange→red | 역사 탐험대 | 역사가, 고고학자, 시간여행자 |
| 사회 | 🌍 | green→emerald | 사회 탐험대 | 기자, 시민, 탐정 |
| 과학 | 🔬 | cyan→blue | 과학 탐험대 | 연구원, 의사, 발명가 |

### 5B. Generate Missions — Pattern B (Math Thinking)

**File:** `/tmp/storyline-study/lib/mathTricks.ts` (extend existing)

Follow existing `MathTrick` type structure:
- Each trick = TrickStep[] with visual token reveals
- Auto-generated practice via genProblem()
- Categories: addition, multiplication, squaring, division, pattern
- Hesse quotes for inspiration

For NEW sub-patterns (B-2 through B-7), create new files:
- `/tmp/storyline-study/lib/mathPatternChain.ts`
- `/tmp/storyline-study/lib/mathPhotoMemory.ts`
- `/tmp/storyline-study/lib/mathDecompose.ts`
- `/tmp/storyline-study/lib/mathNumberCraft.ts`
- `/tmp/storyline-study/lib/mathBalance.ts`
- `/tmp/storyline-study/lib/mathStrategy.ts`

Each file exports:
- Type definitions for the sub-pattern
- Mission/puzzle data arrays
- Random problem generators
- Difficulty scaling (1-3)

### 5C. Generate Escape Room — Pattern C (Photo-to-Escape-Room)

**Trigger:** $ARGUMENTS == "방탈출" or "escape-room"

**Steps:**

1. **Confirm location, players, duration** with the user (집/도서관, 누구·연령, 30분/1시간/2시간)
2. **Load learner context** — read `06-homeschool/profiles/{child}.md` for each participant. Identify strengths, character anchors, twin-comparison flags
3. **Vision analysis on bookshelf photos**:
   ```bash
   # Convert HEIC if needed
   for f in <photo-dir>/*.HEIC; do
     sips -s format jpeg "$f" --out "/tmp/{name}.jpg" -Z 1600
   done
   ```
   Then read each JPG with the Read tool. Catalog 10–15 usable books.
4. **Identify the meta-narrative spine** — find one book whose back-cover copy can unify the entire 1-hour story (e.g. "pet bat is missing" → 6 stages all chase that thread)
5. **Confirm core principles with user before building**:
   - Physical book + tablet hybrid? (default yes)
   - Each child on own pad? (default yes)
   - Anti-comparison strength tracks? (default yes for twins)
6. **Map 6 stages** — one stage per book, using ONLY "Section 2: Reading Comprehension" mechanisms from the mechanism catalog
7. **Append to `lib/escapeRooms.ts`**:
   - Ensure `Era` type includes `"today"`
   - Ensure `ERAS` array has `{ id: "today", label: "오늘의 게임", emoji: "📅" }` at top
   - Append room object to `TODAY_ROOMS` array
   - Ensure `getAllRooms()` aggregates `TODAY_ROOMS`
8. **Surface on hubs**:
   - `/app/games/escape/page.tsx` — featured amber/gold banner showing the latest `era === "today"` room
   - `/app/games/page.tsx` — insert today card as first item in GAMES array with `🦇` (or matching) emoji
9. **Mark answers** — for any answer that depends on the family's specific book edition, set the `answer` field to the most likely value and add `hint: "※ JP: verify against your copy"` annotation
10. **Type check, commit, push** — `tsc --noEmit` clean → conventional commit `feat(escape): add today's escape room — {slug}` → `git push origin main` (per repo CLAUDE.md auth)
11. **Record in Obsidian**:
    - New `06-homeschool/lessons-wiki/YYYY-MM-DD-{slug}.md` with full process diary
    - Append to `06-homeschool/log.md`
    - Update `06-homeschool/INDEX.md` lesson row

### 6. Create Game Pages

If pages don't already exist for this subject:

**Pattern A subjects:**
- Hub: `/app/games/{subject}/page.tsx` — copy from `/app/games/korean/page.tsx`
- Gameplay: `/app/games/{subject}/[id]/page.tsx` — copy from `/app/games/korean/[id]/page.tsx`
- Update imports, title, emoji, theme colors

**Pattern B (수학):**
- Hub: `/app/games/math/page.tsx` (already exists)
- Gameplay: `/app/games/math/[id]/page.tsx` (already exists)
- New sub-pattern pages as needed under `/app/games/math/`

### 7. Update Navigation & Routing
- Add game card to `/app/games/page.tsx` GAMES array
- Add nav link to ALL 4 components if not present:
  - `components/DocsHeader.tsx`
  - `components/TopHUD.tsx`
  - `components/DocsFooter.tsx`
  - `components/SiteFooter.tsx`
- Add redirect in `next.config.ts`: `/learn/{subject}` → `/games/{subject}`

### 8. Verify
- Run `tsc --noEmit` — zero type errors required
- Fix any errors before reporting

### 9. Report
Show summary:
- Game pattern used (A or B)
- Missions/puzzles created per grade/semester
- Total content pieces (sentence cards / math problems)
- Difficulty distribution
- Files created/modified
- Any PDFs that failed to convert

---

## Critical Rules

1. **NEVER copy-paste** problems from PDFs — transform into game format
2. **NEVER say "wrong"** — explain WHY in every feedback
3. **Game action = learning** — the act itself IS the learning, not decoration
4. **Rules stay SIMPLE** — complexity comes from problem-solving, not rule overhead
5. **Reuse existing patterns** — don't invent new mechanics unless the subject demands it
6. **Subject determines pattern** — 문장 수집 for literacy, 사고력 for math. Never force-fit.
7. **Do NOT commit or push** — let the user review first
8. **Math is NOT multiple choice** — thinking skills, not answer selection
