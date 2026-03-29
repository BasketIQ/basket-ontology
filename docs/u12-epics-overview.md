# BasketIQ — Ontology Epics: U12 Overview

This document is the master index of all Epics related to the U12 knowledge graph implementation. Each Epic represents a complete vertical slice of functionality for the Sub12 category.

## Epic Map

```
U12 Knowledge Graph
├── Epic A: Entrenamientos (Coach day-to-day)
│   ├── A1 — PoC: First Query (exercises by type/phase) ✅ DEFINED
│   ├── A2 — Session Recommendation
│   ├── A3 — Session Registration (WhatsApp → Graph)
│   ├── A4 — Attendance Management
│   ├── A5 — Training Chronicle Generation
│   └── A6 — Pedagogical Progression Navigation
│
├── Epic B: Partidos (Match cycle)
│   ├── B1 — Match Preparation
│   ├── B2 — Opponent Scouting
│   ├── B3 — Game Chronicle Generation
│   └── B4 — Post-Match Analysis
│
└── Epic C: Retrospectivas (Tech Director / continuous improvement)
    ├── C1 — Monthly Summary Dashboard
    ├── C2 — Collective Graph Validation
    └── C3 — Board Report Generation
```

---

## Epic A: U12 — Entrenamientos (Coach)

**Goal:** Cover the full training lifecycle for a Sub12 coach via WhatsApp + Knowledge Graph.

| ID | Task | Description | Status |
|----|------|-------------|--------|
| A1 | PoC: First Query | Schema + seed data (10 dribbling drills) + MVP Cypher query + 3-level tests | 🔵 Next |
| A2 | Session Recommendation | Bot suggests exercises based on season phase, last sessions, and weekly focus | ⬜ Backlog |
| A3 | Session Registration | Coach dictates session ("today we did bote and 1v1") → NLU → graph update | ⬜ Backlog |
| A4 | Attendance Management | Log attendance, absences, justifications. Trend queries. | ⬜ Backlog |
| A5 | Training Chronicle | Auto-generate human-readable session summary for club portal | ⬜ Backlog |
| A6 | Pedagogical Progression | "What comes after exercise X?" - Navigate progression graph | ⬜ Backlog |

---

## Epic B: U12 — Partidos (Coach)

**Goal:** Support the full match cycle: preparation, scouting, chronicle and post-match analysis.

| ID | Task | Description | Status |
|----|------|-------------|--------|
| B1 | Match Preparation | "What should we train this week given Saturday's game?" | ⬜ Backlog |
| B2 | Opponent Scouting | Log and query opponent patterns | ⬜ Backlog |
| B3 | Game Chronicle | Auto-generate match summary from WhatsApp coach input | ⬜ Backlog |
| B4 | Post-Match Analysis | "What from our training showed up in the game?" - links sessions to outcomes | ⬜ Backlog |

---

## Epic C: U12 — Retrospectivas (Technical Director)

**Goal:** Close the continuous improvement loop. The Tech Director reviews, validates, and evolves the knowledge graph.

| ID | Task | Description | Status |
|----|------|-------------|--------|
| C1 | Monthly Summary | Dashboard: sessions, attendance, most used exercises, trends | ⬜ Backlog |
| C2 | Graph Validation | "Exercise X doesn't work for sub12" → update confidence scores | ⬜ Backlog |
| C3 | Board Report | Auto-generate monthly activity report for club board | ⬜ Backlog |

---

## Decision Log

All architectural decisions are documented in `epic-03-ontology-poc-sub12.md` (task A1).
Key decisions:
- **Graph DB:** Neo4j (Cypher) — not OWL2 (deferred to 2027/2028)
- **Cloud:** AuraDB Free (PoC) → GCP VM (Pilot)
- **Architecture:** Dual layer — Neo4j (Knowledge) + Firestore (Operational)
- **Evolution:** Confidence scores on relationships from Day 1
- **Feedback:** Vertical attack per scenario (WhatsApp, retrospectives, matches)
- **Testing:** 3 levels — Schema Integrity, Semantic Invariants, Query Regression
