# START HERE — How to use this to actually score in H2 CSC

Read this whole page once. It takes about ten minutes and it will save you weeks.

This repo is a complete study system for **H2 China Studies in Chinese (中国通识, 9629)**, the Singapore-Cambridge A-Level. It was built by reverse-engineering how the paper is set and marked, then loading in the school corpus (lecture notes, model essays, past papers, the TNT question collection, the syllabus) so you study against the real standard instead of a vague idea of "know China well."

If you sit the same 9629 H2 paper, everything in here is aimed at one thing: the most marks per hour you put in.

---

## 1. The one idea everything is built on: study backwards from the marker

Normal revision runs forwards. You read your notes, the material starts to feel familiar, your confidence goes up, and you call that "ready." Then the paper asks something you never rehearsed, in a format you never practised, and the familiar feeling turns out to have been worth nothing.

Two things sink people in this subject and ordinary studying never catches either one:

- **Confident but wrong.** You're sure of an answer, and it's wrong. Re-reading your notes will never flag this, because your notes agree with you.
- **Right but guessing.** You landed the mark by luck. A score sheet can't tell that apart from real mastery, so you carry a fake strength into the exam.

Backcasting flips the direction. You start from the destination (how this exact paper rewards answers), then walk backwards to find the specific gap between what you write and what earns the mark. The system does three things on repeat: it shows you how the examiner thinks, it tests you with questions that each hide a real trap the marker actually uses, and it tracks every weak spot until you've genuinely closed it, not just read the explanation.

The rule that keeps it honest: **high scores on the practice questions are not the goal.** The questions are built to be hard. The goal is zero open gaps plus a real past paper passed under timed conditions. Nothing softer counts.

---

## 2. Know your target: how CSC is actually tested

You can't study backwards from a paper you don't understand. Here's the shape of it.

| Paper | What it is | Marks | Weight | Time |
|---|---|---|---|---|
| **1 案例分析** (Case Study) | A组: 1 case, 5 sources, 4 sub-questions (35). B组: 1 case, 4 sources, 1 extended question (25). | **60** | **40%** | 2h 45m |
| **2 问答题** (Essay) | A组: 1 compulsory essay (30). B组: choose 2 of 3 essays (30 each). | **90** | **60%** | 2h 30m |

Paper 1 A组 sub-marks run 6 / 9 / 8 / 12. Every essay is marked on 5 bands, 30 marks each. Each case is built on one of the four core themes below, and sources can be text or non-text (maps, photos, charts, data tables, cartoons, posters).

**The four themes (this is the entire content universe):**

1. **经济 Economy and sustainable development** — the planned-to-market transition, growth drivers, structural problems (export reliance, SOE inefficiency, banking debt), regional imbalance, energy and environment, and the strategies for each.
2. **治理 Governance and its challenges** — the party-state system, legitimacy (ideology plus performance), corruption and anti-corruption, rule of law, public services, responsiveness, ethnic minorities, central-local relations.
3. **社会 Society and its evolution** — demographics and ageing, urbanisation and migration, social structure, civil society, religious revival and pluralised values, and how the state manages all of it.
4. **外交 Diplomacy and international relations** — core interests (sovereignty, security, economics, ideology), key bilateral relationships (US, Japan, ASEAN), and global governance (economic organisations, the UN, climate).

**The exam is computer-based (机考) from 2025.** You get a physical paper to plan and annotate on, but you type your answers into a Digital Answer Booklet and submit through SEAB's e-exam system. Two practical consequences worth internalising early: your Chinese typing speed is a real variable across 150 marks, and you should plan on paper, then type, using the editing tools to restructure an essay rather than committing to it line by line.

Where the marks concentrate, and therefore where you start: **Governance and Society appear most often and carry the most pre-built scaffolding, Economy owns the compulsory P2 A组 slot fairly often, and Diplomacy is reliable but the thinnest on model answers.** More on order in section 7.

---

## 3. What's in this repo (the map)

Three layers. Learn to tell them apart and you'll always know where to look.

```
START_HERE.md          ← you are here
CSC_STUDY_PLAN.md      ← what to study, in what order (your day-by-day driver)
README.md              ← 30-second summary
CLAUDE.md              ← the rulebook the AI follows every session (you don't run this)
SYSTEM_MAP.md          ← a longer explainer of how the system thinks

system/                ← THE ENGINE. Leave it alone; the AI reads it.
   spec.md                the full logic, single source of truth
   subjects.md            the registry (CSC is 'applied' type)
   prompts/               the conversational entry points
   playbooks/             the step-by-step mechanics
   templates/             blank shapes so every generated file matches

CSC/H2/                ← THE CSC BRAIN + a fully worked example
   subject_examiner_guide.md      how the whole subject is tested (read this first)
   _tixing_methodology.md         the 7 question-types (题型) and how to answer each
   Governance/                    ONE topic, built end to end — your reference for "done"

inputs/CSC/H2/         ← THE RAW MATERIALS (the ground truth everything traces to)
   Economy/  Governance/  Society/  Foreign_Affairs/   (per-theme notes + model answers)
   _Cross_Topic/          past papers, the TNT essay collection, syllabus, answering guides
   official_docs/         the SEAB syllabus PDFs

gaps/CSC/H2/           ← where your rolled-up weak spots get written as you study
```

The short version: `system/` is the brain and you never touch it. `inputs/` is the raw fuel. Everything in `CSC/H2/` is what the AI produced from those two, and it's what you actually study from.

---

## 4. The single most valuable file in here

Open [CSC/H2/subject_examiner_guide.md](CSC/H2/subject_examiner_guide.md) before anything else.

This is the decoded model of how 9629 marks you: paper structure, mark allocations, the assessment objectives, the verbatim band descriptors, the content-node map for all four themes, the seven question-types, the traps the marker plants, and the phrasing that actually earns marks. When you study any topic, you open its section (Part 9) to see exactly how it gets examined, then you use Parts 4 to 8 to build answers to the mark scheme.

Everything in it carries a confidence tag. `[OFFICIAL]` is straight from the 2026 SEAB syllabus and can't be wrong. `[SCHOOL]` is teaching convention decoded from the marking SOPs and the school corpus. `[INFERRED]` is a cross-source pattern, and it tells you the ceiling. The guide is honest about its own limits: there's no public Cambridge past paper or examiner report for this subject, only a 2024 specimen, so the ceiling sits around 92 percent until you sit a real paper timed. Trust the tags.

Second file to know: [CSC/H2/\_tixing_methodology.md](CSC/H2/_tixing_methodology.md). CSC questions come in a fixed set of types (评价, 分析, 建议, and so on). Each type has a required answer shape. Miss the shape and you cap your own marks no matter how much you know. This file is that shape, per type.

---

## 5. How to run it with Claude Code (the actual workflow)

This system is designed to be driven by **Claude Code** (the AI coding tool). You open this folder in it, and the AI reads `CLAUDE.md` and `system/` automatically, so it already knows the rules. You just talk to it.

If you don't have Claude Code, the content in `CSC/H2/` and `inputs/CSC/H2/` is still worth a lot to read on its own. But the loop below is where the real gains are.

**Setup:** install Claude Code, then open this folder as your working directory. That's the whole setup. There's nothing to configure.

**The session flow.** These are the actual things you type. Go in order.

1. **Pick a topic.**
   > "I want to study Governance for CSC."

   The AI checks the subject guide, builds a topic guide grounded in the Governance notes and past papers, and proposes a breakdown into clusters (named sub-topics). It waits for you.

2. **Approve the breakdown, then pull one cluster.**
   > "Looks good. Generate cluster 1 with its study sheet."

   You get one cluster and a study sheet. One at a time, on purpose. Never let it dump all clusters at once; you'll drown.

3. **Study the cluster.** Read the study sheet properly. Copy the worked examples by hand. Then close it and re-derive the key points from memory. If you can't reproduce it without looking, you haven't encoded it yet.

4. **Get tested.**
   > "Give me adversarial questions on this cluster."

   Every question hides a real trap the marker uses. They're meant to be hard. Getting them wrong now is the point; that's cheaper than getting them wrong in November.

5. **Answer, and be honest about it.** Two ways to submit. Either paste a voice transcript of you talking through each answer (the AI reads it for hesitation, so it catches the "right but guessing" ones), or tag each answer **C** for confident or **U** for uncertain. The transcript is better, because you can't fake certainty you don't have when you're talking.

6. **Let it grade and track.** The AI marks against the standard, separates confident-and-wrong (the priority-one problem) from the rest, and updates your gap file. Then it builds the next set of questions aimed at exactly what you missed plus the parts of the syllabus you haven't been tested on yet.

7. **Repeat until the topic converges, then prove it.** When the gaps are closed, take a full model test on the topic, then sit a real past paper under timed conditions. The past paper is the honesty check. It decides whether you're actually ready.

Other useful things to say at any point:

> "Generate the next cluster."
> "Are we converged on Governance yet?"
> "Build me a P1 case-study drill from a past paper."
> "Re-test me on the gaps you flagged last session, from a new angle."

---

## 6. The daily loop that actually moves the needle

One cluster is roughly one study day. The unit looks like this:

- **Study** the sheet, copy the examples, then re-derive them from memory with the sheet closed.
- **Test** yourself on the adversarial questions, timed, no notes.
- **Grade** honestly. Log every miss. Flag anything you were confident and wrong about separately; that one's top priority.
- **Close the gap.** If you missed something, ask the AI to build a gap cluster on exactly those nodes, study it, and redo that question type. If you were clean, move on or go harder.

Underneath, every weak spot lives in one of three states, and this is the part that stops you fooling yourself:

- **ACTIVE** — open. You got it wrong, or got it right but hesitated. You get a concept doc and a re-test.
- **FRAGILE** — you know it, but shakily, or you guessed right. It comes back from a different angle.
- **CLOSED** — you've nailed it confidently, twice. It doesn't come back.

A gap only closes when you prove it, not when you read the explanation. Guessing right keeps it open. That single rule is the whole anti-bullshit core of the system, and it's why the marks you see here mean something.

---

## 7. The order that maximises marks (don't just start at theme 1)

Study in yield order, not syllabus order. This ranking comes straight from the examiner's guide:

1. **Governance first.** Highest frequency, and it already has the most pre-built logic chains in this repo (the whole Governance topic is worked out as your example). Best cold-start marks per hour. It's also the one topic built end to end here, so you can study it before building anything yourself.
2. **Society second.** Very high frequency. It owns the ageing-population "external factors" essay move that examiners reward, and it leans toward the P2 essay.
3. **Economy third.** Often the compulsory P2 A组 essay, so you can't skip it. It rests on a genuinely hard distinction (structural versus cyclical or technical problems) that's worth drilling properly.
4. **Diplomacy last.** Reliable in the paper, but the thinnest model-essay corpus, so it needs the most straight memorisation and gives the least scaffolding. Do it once the higher-yield themes are solid.

Run the **P1 case-study method** and the **cross-topic chains** alongside all four, not after them. Cross-topic linking is a scoring gate on the essays; without it, strong essays still get capped. The full day-by-day version of this lives in [CSC_STUDY_PLAN.md](CSC_STUDY_PLAN.md). Adjust the dates to your own sitting; the order and the logic hold regardless.

---

## 8. Go look at the worked example before you build anything

Open [CSC/H2/Governance/](CSC/H2/Governance/) and skim it. This is one topic taken all the way, and it shows you what "done" looks like so you're not building blind:

- `examiner_guide.md` — how Governance specifically gets examined.
- `pre_study_sheet.md` — the light first pass that activates what you already half-know and surfaces gaps before deep study.
- `clusters/` — three content clusters (Foundation and Power Structure, Constraining Unchecked Power, Managing Society), then four **gap clusters** that were spun up when testing exposed specific weaknesses (operational mechanics, TNT verbatim recall, tactical essay deployment, tier-four precision), then a **synthesis cluster** that ties the whole topic together.
- `master_status.md` — the running gap tracker. This is the objective record of what's actually weak, the thing normal revision can't give you.
- `tests/` — a full model test with a per-question breakdown of how each answer scored.

Notice the gap clusters especially. They aren't in the original plan. They appeared because testing found real holes, and the system built targeted material to close them. That's the loop working. When you study your own topics, expect the same: the plan is the skeleton, the gap clusters are where you actually get better.

---

## 9. Mark-scheme-first: use the model essays as the answer key

For CSC there's no published mark scheme, so the closest thing to one is the model-essay corpus, and this repo has it.

- **The TNT (2025 高二问答题集锦)** is the school's model-essay collection, the nearest thing to a complete answer key that exists. It's at `inputs/CSC/H2/_Cross_Topic/model_answers/`. Study the argument structure, not just the facts. When you encode a topic, encode the shape of the winning answer first, then fill in the content that produces it.
- **Per-theme model essays (范文)** sit in each theme's `model_answers/` folder.
- **The digested knowledge bases** are the fast way in. Each theme has one:
  - [inputs/CSC/H2/Governance/school_resources/政治-knowledge-base.md](inputs/CSC/H2/Governance/school_resources/政治-knowledge-base.md)
  - [inputs/CSC/H2/Economy/school_resources/经济-knowledge-base.md](inputs/CSC/H2/Economy/school_resources/经济-knowledge-base.md)
  - [inputs/CSC/H2/Society/school_resources/社会-knowledge-base.md](inputs/CSC/H2/Society/school_resources/社会-knowledge-base.md)
  - [inputs/CSC/H2/Foreign_Affairs/school_resources/外交-knowledge-base.md](inputs/CSC/H2/Foreign_Affairs/school_resources/外交-knowledge-base.md)
- **The answering-strategy guides** (评分标准与答题策略, plus the 朱 case-study SOP and the 沈 grading deck) are in `inputs/CSC/H2/_Cross_Topic/school_resources/`. These are how the marker allocates marks. Read them before you write, not after.

---

## 10. How you know you're ready (and how you know you're not)

The system won't let you call yourself ready on a feeling. Readiness needs all three of these at once:

- Zero ACTIVE gaps.
- Only a small number of FRAGILE ones.
- Full coverage, no untouched part of the syllabus.

Then, and only then, the real test: a **past paper under timed conditions.** The past papers are in `inputs/CSC/H2/_Cross_Topic/past_papers/` (multiple JCs and the 2024 specimen). If you score well on the practice questions but stumble on the timed paper, that's not bad luck; it means the model drifted from reality and you recalibrate. Two-thirds of your marks are application, and only a full paper exercises that.

---

## 11. What to trust, and what this won't do

**Trust:** the format, mark allocations, assessment objectives, band descriptors, and content-node map are `[OFFICIAL]` and solid. The system is honest about everything softer, and it surfaces the confident-but-wrong and lucky-guess weaknesses that ordinary revision hides.

**Know the limits:** there's no public Cambridge past paper or examiner report for 9629, only the 2024 specimen, so guides cap around 92 percent until a real timed paper proves them. The system will not predict your grade; it shows readiness gaps, not promises. It won't store your voice transcripts (they're read in-session and discarded). And it moves at your pace: it won't auto-start sessions or dump the whole plan on you.

One more, because it's marks on the table: this is a typed exam. Practise typing Chinese under time. It's part of the paper whether you rehearse it or not.

---

## 12. Your first thirty minutes

1. Open this folder in Claude Code.
2. Read Parts 1 to 3 of [CSC/H2/subject_examiner_guide.md](CSC/H2/subject_examiner_guide.md). That's the exam decoded.
3. Skim the [Governance worked example](CSC/H2/Governance/) so you know what a finished topic looks like.
4. Open [CSC_STUDY_PLAN.md](CSC_STUDY_PLAN.md) and set the dates to your own sitting.
5. Type this and start: **"I want to study Governance for CSC."**

That's it. The system takes over from there, one cluster at a time, until every gap is closed and a real paper says you're ready.

---

*A note on who this was built for. The examiner's guide names a specific candidate and a November 2026 sitting, because that's who it was first built for. The method, the decoded exam, the model essays, the knowledge bases, and the worked example apply to anyone on the 9629 H2 syllabus. Change the dates in the study plan to yours and the rest carries over unchanged.*
