# Vellanki Phani Kartheek

**AI & Backend Engineer Intern · Hyderabad, India**

I build Python applications that turn text, video and structured data into decisions people can inspect. I'm interested in entry-level AI engineering and machine learning roles.

[LinkedIn](https://www.linkedin.com/in/phani-kartheek-b87722276/) · [Email](mailto:Phanikartheek18@gmail.com)

## Selected projects

| Project | Engineering question | Explore |
| --- | --- | --- |
| [VeloVision](https://github.com/Phanikartheek/VeloVision) | How can tracked vehicles be used to estimate speed from video? | [Speed estimator](https://github.com/Phanikartheek/VeloVision/blob/main/src/speed_estimator.py) · [Tests](https://github.com/Phanikartheek/VeloVision/blob/main/tests/test_speed_estimator.py) |
| [RecruitGuard](https://github.com/Phanikartheek/job) | How should job text and posting metadata contribute to a fraud risk score? | [Scoring logic](https://github.com/Phanikartheek/job/blob/main/backend/core/logic/scoring_logic.py) · [Tests](https://github.com/Phanikartheek/job/blob/main/backend/tests/test_scoring.py) |
| [AI Trip Planner](https://github.com/Phanikartheek/TRIP-PLANNER) | How can a planner flag itineraries that exceed a travel budget? | [Over-budget and within-budget tests](https://github.com/Phanikartheek/TRIP-PLANNER/blob/main/backend/tests/test_budget_ceiling_validation.py) |
| [Local document retrieval](https://github.com/Phanikartheek/RAG-PROJECT) | How can document search fall back to lexical matching when FAISS is unavailable? | [Retrieval code](https://github.com/Phanikartheek/RAG-PROJECT/blob/main/backend/app/rag/vector_store.py) |
| [CareerIQ Enterprise](https://github.com/Phanikartheek/CareerIQ-Enterprise) | How can résumé feedback separate keyword coverage, formatting and section structure? | [Résumé scoring](https://github.com/Phanikartheek/CareerIQ-Enterprise/blob/main/core/ats_engine.py) |
| [FocusMeet](https://github.com/Phanikartheek/AI-VIDEO-CONFERENCE) | How can meeting transcripts become structured summaries using Ollama? | [Summary worker](https://github.com/Phanikartheek/AI-VIDEO-CONFERENCE/blob/main/backend/ai_workers/summarizer.py) |

## A closer look at RecruitGuard

The scoring module gives job text a default weight of 70% and metadata 30%. That split is a design choice. To evaluate it, I'd compare missed fraudulent postings and false alarms on the same held-out examples across several weight settings.

## Technical focus

- **Machine learning** · scikit-learn, computer vision, information retrieval
- **Backend** · Python, FastAPI, PostgreSQL
- **Engineering practice** · pytest, Docker, GitHub Actions
