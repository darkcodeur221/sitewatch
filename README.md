Le schema de architecture technique de sitewatch
┌──────────────────────────────────────────────────────────────────────┐
│                         SITEWATCH                                    │
│                                                                      │
│                  Utilisateur / Swagger / Client HTTP                 │
│                               │                                      │
│                               ▼                                      │
│                    ┌──────────────────────┐                          │
│                    │       FastAPI        │                          │
│                    │    Orchestration     │                          │
│                    └──────────┬───────────┘                          │
│                               │                                      │
│          ┌────────────────────┼───────────────────┐                  │
│          ▼                    ▼                   ▼                  │
│   ┌─────────────┐   ┌──────────────────┐  ┌───────────────────┐      │
│   │  models.py  │   │      api.py      │  │  dependencies.py  │      │
│   │             │   │                  │  │                   │      │
│   │ Pydantic    │   │ GET /health/db   │  │ Depends / yield   │      │
│   │ Site        ├──►│ GET /verification│◄─┤ Injection         │      │
│   │ Verification│   │ GET .../erreurs  │  │ Cycle de vie      │      │
│   │ Validation  │   │ POST /sites      │  │ Erreurs 503       │      │
│   └─────────────┘   └─────────┬────────┘  └─────────▲─────────┘      │
│                               │                     │                │
│                               │            ┌────────┴────────┐       │
│                               │            │   database.py   │       │
│                               │            │                 │       │
│                               │            │ Connexion       │       │
│                               │            │ PostgreSQL      │◄──.env│
│                               │            └────────┬────────┘       │
│                               ▼                     │                │
│                    ┌──────────────────┐             │                │
│                    │   stockage.py    │             │                │
│                    │                  │             │                │
│                    │ INSERT / SELECT  │             │                │
│                    │ Transactions     │             │                │
│                    │ Commit / Rollback│             │                │
│                    └───────▲──┬───────┘             │                │
│                            │  │                     │                │
│                            │  ▼                     ▼                │
│                            │ ┌─────────────────────────────┐         │
│                            │ │         PostgreSQL          │         │
│                            │ │                             │         │
│                            │ │  ┌────────┐ ┌─────────────┐ │         │
│                            │ │  │ sites  │ │verifications│ │         │
│                            │ │  └────────┘ └─────────────┘ │         │
│                            │ │                             │         │
│                            │ │  UNIQUE / CHECK / NOT NULL  │         │
│                            │ └─────────────────────────────┘         │
│                            │                                         │
│   ┌────────────────────────┴────────────────────────────────────┐    │
│   │                  MOTEUR DE SURVEILLANCE                     │    │
│   │                                                             │    │
│   │                       main.py                               │    │
│   │                   Orchestration                             │    │
│   │                    │       │                                │    │
│   │          ┌─────────┘       └───────────┐                    │    │
│   │          ▼                             ▼                    │    │
│   │   ┌──────────────┐           ┌──────────────────┐           │    │
│   │   │  fichier.py  │           │ surveillance.py  │           │    │
│   │   │ Lecture JSON │           │ Requêtes HTTP    │           │    │
│   │   │ Écriture JSON│           │ Statuts          │           │    │
│   │   └──────┬───────┘           │ Temps de réponse │           │    │
│   │          │                   │ Exceptions       │           │    │
│   │          ▼                   └─────────┬────────┘           │    │
│   │      sites.json                        │                    │    │
│   │                                        ▼                    │    │
│   │                                    requests                 │    │
│   │                                        │                    │    │
│   │                                        ▼                    │    │
│   │                                    Sites web                │    │
│   └─────────────────────────────────────────────────────────────┘    │
│                                                                      │
│   ┌─────────────────────────────────────────────────────────────┐    │
│   │                 QUALITÉ LOGICIELLE                         │    │
│   │                                                             │    │
│   │                        pytest                               │    │
│   │                          │                                  │    │
│   │         ┌────────────────┼─────────────────┐                │    │
│   │         ▼                ▼                 ▼                │    │
│   │   test_model.py     test_api.py     test_stockage.py        │    │
│   │   Opérationnel      À construire    À construire            │    │
│   │                                                             │    │
│   │              Git / GitHub / .venv / Linux                    │    │
│   └─────────────────────────────────────────────────────────────┘    │
│                                                                      │
│   ┌─────────────────────────────────────────────────────────────┐    │
│   │              FUTURE COUCHE AGENTIQUE                        │    │
│   │                     À développer                            │    │
│   │                                                             │    │
│   │    Agent IA ──► LangGraph ──► Tools ──► API SiteWatch        │    │
│   │        │                                                    │    │
│   │        ├── API LLM                                          │    │
│   │        ├── Structured Output                                │    │
│   │        ├── Mémoire                                          │    │
│   │        └── RAG / pgvector                                   │    │
│   └─────────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────────┘
