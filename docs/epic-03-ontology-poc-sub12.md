# Epic 3: Ontology PoC — Sub12 Knowledge Graph

**Epic Status:** Planning  
**Repo:** `BasketIQ/basket-ontology`  
**Owner:** TBD (Assign at Monday session)  
**Depends on:** Epic 1 (Infra/Funding), `basket-ontology` repo initialized ✅

---

## 1. Objective

Build the first end-to-end, auditable proof of concept of the BasketIQ Knowledge Graph using the **Sub12 category** as the target domain. 

The goal is to validate that a Neo4j-based property graph can:
1. Store basketball knowledge (exercises, objectives, pedagogical progressions) with semantic richness.
2. Answer a coach's natural-language question via a structured Cypher query.
3. Serve as the foundation for the RAG pipeline that will power the WhatsApp bot.

**First Use Case (MVP query):**  
> *"A coach asks the bot: What dribbling exercises can I use with my Sub12 team in the main block of today's session?"*

---

## 2. Strategic Decisions (Documented)

The following architectural decisions were made and are locked for this PoC. They are documented here for auditability and future grant/IP defensibility.

### 2.1 Technology: Neo4j (Property Graph) over OWL 2
- **Decision:** Start with Neo4j Community Edition (Property Graph, Cypher query language).
- **Rationale:** Developer experience and LLM ecosystem maturity vastly superior to OWL 2 for PoC speed. Cypher is significantly more readable than SPARQL or Gremlin. Rich integration with LangChain/GraphRAG.
- **Rejected alternatives:**
  - `OWL 2 + Protégé`: Academically robust but too slow for PoC. Deferred to V2 (2027/2028).
  - `Azure Cosmos DB (Gremlin)`: Covered by Azure credits but Gremlin query language is inferior for complex semantic queries.
  - `Google Spanner Graph (GQL)`: Promising (ISO standard, GCP credits), but launched 2024 and ecosystem is immature.
- **Migration path:** Neo4j graph → export as RDF → load into Apache Jena Fuseki → OWL 2 + SPARQL endpoint (target 2027).

### 2.2 Cloud Infrastructure
- **PoC phase:** Neo4j **AuraDB Free** (cloud-managed, zero ops, no cost). Sufficient for schema design and first data load.
- **Pilot phase (Villanueva):** Neo4j Community Edition on a **Google Cloud VM** (e2-standard-2), cost covered by Google for Startups credits (~30€/month VM).
- **Scale phase:** Evaluate Neo4j Aura Enterprise or migration to Spanner Graph depending on GQL ecosystem maturity in 2027.

### 2.3 Architecture: Dual Layer (Knowledge + Operational)
- **Neo4j** = Knowledge Layer (exercises, progressions, objectives, sources). Shared across all clubs.
- **Firestore / PostgreSQL** = Operational Layer (sessions, attendance, game chronicles). Club-specific data.
- **ETL Bridge:** A Python script runs nightly to read operational events (training sessions logged via WhatsApp bot) and update `confidence` scores on relationships in the Knowledge Graph.

### 2.4 Evolutionary Model (Versioned Confidence)
- The graph is not static. Relationships carry confidence metadata from Day 1:
  ```cypher
  (Ejercicio)-[:APROPIADO_PARA {confidence: 0.9, confirmations: 0, rejections: 0, last_updated: date()}]->(EtapaDesarrollo)
  ```
- **Feedback sources (vertical attack strategy):** Each scenario where feedback enriches the graph is a separate implementation task:
  1. WhatsApp coach session log → bumps `confirmations` on used exercises.
  2. Coach retrospective → explicit coach judgment.
  3. Match analysis → links tactical outcomes to training content.
- **Consensus mechanism for multi-club data:** Deferred. Candidate strategies include weighted confidence averaging, quorum thresholds, and Bayesian updating. Will be designed once multiple clubs are on-board.

### 2.5 Testing Strategy
Three-level testing pyramid (documented for auditability):
1. **Schema Integrity Tests** (Cypher assertions): Validate no orphan nodes, all required relationships present.
2. **Semantic Invariant Tests** (SHACL-style): Validate no logical contradictions (e.g., an exercise cannot be both `APROPIADO_PARA` and `CONTRAINDICADO_PARA` the same stage).
3. **Query Regression Tests** (pytest + neo4j-driver + Testcontainers): Fixture dataset with known exercises → deterministic expected query results.

---

## 3. Task List

### Phase 1: Environment Setup
- [ ] **Set up Neo4j AuraDB Free instance** and store connection credentials securely (not in git).
- [ ] **Install Python dependencies:** `neo4j`, `pytest`, `testcontainers`, `python-dotenv`.
- [ ] **Create repo structure** in `basket-ontology`:
  ```
  /schema/        → Cypher schema definitions (constraints, indexes)
  /data/          → Seed data scripts (exercises, stages, pillars)
  /queries/       → Named Cypher queries (the "query library")
  /tests/         → pytest test suite (all 3 levels)
  /docs/          → ADRs (Architecture Decision Records) and this Epic
  ```

### Phase 2: Schema Definition
- [ ] **Define and create Cypher constraints and indexes** (nodes: Ejercicio, EtapaDesarrollo, Pilar, FaseSesion, ObjetivoTecnico, Material, Fuente).
- [ ] **Validate schema with Level 1 integrity tests** (no orphan nodes, all constraints enforced).
- [ ] **Document schema as ADR** (Architecture Decision Record) in `/docs/`.

### Phase 3: First Data Load (Sub12 Dribbling)
- [ ] **Seed EtapaDesarrollo nodes** (sub10 through senior + properties).
- [ ] **Seed Pilar nodes** (tecnica_individual, tecnica_colectiva, tactica_individual, tactica_colectiva, fisico, mentalidad).
- [ ] **Seed FaseSesion nodes** (calentamiento, parte_principal, vuelta_calma).
- [ ] **Seed Fuente nodes** (WABC Mini Basketball Manual, USA Basketball Youth Guidebook).
- [ ] **Seed first 10 Sub12 dribbling exercises** from WABC manual with full metadata and relationships.
- [ ] **Validate data with Level 2 semantic invariant tests.**

### Phase 4: First Use Case Query
- [ ] **Implement and test the MVP query:** Exercises filtered by `EtapaDesarrollo=sub12`, `Pilar=tecnica_individual`, `FaseSesion=parte_principal`, minimum `confidence >= 0.7`.
- [ ] **Write Level 3 regression tests** for this query with fixture dataset.
- [ ] **Document query in `/queries/` as a named, reusable Cypher file.**

### Phase 5: RAG Integration (Stub)
- [ ] **Connect Neo4j to LangChain GraphRAG** (minimal stub — graph query → LLM context → response).
- [ ] **Test end-to-end:** Natural language question → Cypher query → results → LLM-formatted response.
- [ ] **Document latency and result quality** as baseline metrics.

### Phase 6: Review & Linear Sync
- [ ] **Technical retrospective:** Review schema decisions, identify gaps before expanding to more categories.
- [ ] **Update Linear** with task statuses and link to GitHub commits.
- [ ] **Tag graph version** as `v0.1.0-sub12-poc` in the repo.
