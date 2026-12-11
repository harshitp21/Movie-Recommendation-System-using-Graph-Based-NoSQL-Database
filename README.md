# Framewise: Graph-Powered Movie Recommendation System

A **BCSE302P Database Systems Lab** project combining a **Neo4j** relationship-first graph schema with a **Python Hybrid AI Recommendation Engine** (`ai_model/`) and a zero-build web interface (`index.html` + `server.py`).

> **Attribution Note:** Forked from the team coursework repository. Within this repository, Harshit Pandey (`@harshitp21`) built the `ai_model/` recommendation engines (SVD, TF-IDF, Graph Traversal, Hybrid Ensemble, and Evaluation Benchmark Suite) and `server.py` REST API.

---

## Problem Statement

Single-strategy recommenders suffer from well-known failure modes: pure collaborative filtering degrades on cold-start users, while pure content-based filtering traps users in narrow genre bubbles. **Framewise** models users, movies, genres, actors, directors, ratings, and social follows as a Neo4j property graph and blends **Collaborative Filtering (SVD)**, **Content-Based Filtering (TF-IDF)**, and **Graph Traversal** with explainable recommendation paths.

---

## Key Features

- **Neo4j Graph Schema & Cypher Queries (`database/`):**
  - 6 node labels (`User`, `Movie`, `Genre`, `Actor`, `Director`, `Review`) and 7 relationship types (`RATED`, `BELONGS_TO`, `ACTED_IN`, `DIRECTED_BY`, `FOLLOWS`, `WATCHLISTED`, `SIMILAR_TO`).
  - Seed script (`database/seed.cypher`) and 10 CRUD, recommendation, shortest-path, and PageRank-ready Cypher queries (`database/queries.cypher`).
- **Python Hybrid AI Engine (`ai_model/`):**
  - `collaborative.py`: Matrix factorization via truncated SVD (`NumPy`).
  - `content_based.py`: TF-IDF metadata vectorization and cosine similarity (`Scikit-learn`).
  - `graph_engine.py`: Shared-taste peer traversal and social follow recommendations (`(User)-[:RATED]->(Movie)<-[:RATED]-(Peer)-[:RATED]->(Rec)`).
  - `hybrid.py`: Weighted ensemble (`0.50 CF + 0.35 CB + 0.15 Graph`, dynamically re-weighted for cold-start users with `<= 2` ratings) with human-readable explanations.
  - `evaluate.py`: Offline evaluation computing `RMSE`, `MAE`, `Precision@3`, `Recall@3`, `NDCG@3`, and catalog `Coverage %`.
- **REST API + Interactive UI (`server.py`, `index.html`, `app.js`):** Serves the UI and live AI/benchmark JSON endpoints without Node/npm build tooling.

---

## Offline Model Benchmark (`python -m ai_model.train_and_demo`)

| Model | RMSE ↓ | MAE ↓ | Precision@3 ↑ | Recall@3 ↑ | NDCG@3 ↑ | Coverage % |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Collaborative (SVD) | 0.549 | 0.488 | 0.100 | 0.300 | 0.200 | 25.0% |
| Content-Based (TF-IDF) | 0.946 | 0.896 | 0.200 | 0.600 | 0.513 | 65.0% |
| Graph Traversal (Cypher) | 0.634 | 0.560 | 0.067 | 0.200 | 0.150 | 80.0% |
| **Hybrid AI Model** | **0.403** | **0.277** | 0.167 | 0.500 | 0.500 | 65.0% |

---

## Folder Structure

```text
Movie-Recommendation-System-using-Graph-Based-NoSQL-Database/
├── ai_model/
│   ├── data.py                 # Review 1 & expanded movie/user/rating datasets
│   ├── collaborative.py        # SVD collaborative filtering
│   ├── content_based.py        # TF-IDF content similarity
│   ├── graph_engine.py         # Graph-traversal & social recommendations
│   ├── hybrid.py               # Cold-start-aware hybrid ensemble + explanations
│   ├── evaluate.py             # RMSE, MAE, Precision@K, Recall@K, NDCG@K suite
│   └── train_and_demo.py       # CLI demo & benchmark runner
├── database/
│   ├── schema.cypher           # Constraints & indexes
│   ├── seed.cypher             # Sample graph dataset
│   └── queries.cypher          # 10 Cypher queries & analytics
├── server.py                   # ThreadingHTTPServer serving UI + AI JSON endpoints
├── index.html / app.js / styles.css
├── requirements.txt
└── README.md
```

---

## Installation & Running

### 1. Run the AI Web Server & Demo UI
```bash
git clone https://github.com/harshitp21/Movie-Recommendation-System-using-Graph-Based-NoSQL-Database.git
cd Movie-Recommendation-System-using-Graph-Based-NoSQL-Database
pip install -r requirements.txt
python server.py
```
Open `http://localhost:8000` in your browser.

**Available API Endpoints:**
- `GET /api/users`
- `GET /api/recommendations?userId=u1&model=hybrid&top_n=5` (`hybrid` | `collaborative` | `content` | `graph`)
- `GET /api/similar?movieId=m1`
- `GET /api/benchmark`

### 2. Run the CLI Demo & Benchmark Suite
```bash
python -m ai_model.train_and_demo
```

### 3. Load into Neo4j (Optional)
1. Start Neo4j Desktop or Neo4j Aura.
2. Execute `database/schema.cypher`, followed by `database/seed.cypher`, then run queries from `database/queries.cypher`.
