# EmoTrust — Emotion-Based Trust Recovery Platform

> **TL;DR**: A mobile platform that analyzes emotional authenticity in written messages using GPT-4 and a KoBERT regression model, producing a trust score that reflects sincerity rather than surface-level sentiment.

---

## Problem Statement

In interpersonal conflict resolution, generic sentiment analysis ("positive" vs. "negative") fails to capture whether an expression of emotion is genuine — a critical distinction in trust rebuilding.

- Existing sentiment tools classify polarity but not authenticity
- Trust recovery requires measurable, explainable evidence of emotional sincerity over time
- A mobile-first interface lowers the barrier for non-technical users to engage with the analysis

---

## Approach

- **Two-stage scoring**: GPT-4 performs open-ended emotion and authenticity analysis in natural language; KoBERT regression converts that into a continuous trust score (0–1), separating linguistic understanding from score calibration
- **Why KoBERT for regression?** Pre-trained on Korean text, it captures the semantic nuance of Korean emotional expression better than multilingual alternatives; fine-tuned as a regression head on domain-specific trust assessment data
- **Blockchain token system (planned)**: Trust scores accumulated over time would be recorded on-chain to create a tamper-proof history of trust recovery progress

---

## Key Results

| Component | Detail |
|-----------|--------|
| Emotion analysis | GPT-4 (OpenAI API) — open-ended, multi-dimensional |
| Trust scoring | KoBERT regression model (`kobert_regression.pt`) |
| Platform | iOS + Android via Expo |
| Blockchain | web3.py v6.17.0, eth-account (simulated, not yet deployed) |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React Native, Expo |
| Backend | FastAPI, uvicorn, Python |
| LLM | OpenAI GPT-4 |
| ML Model | KoBERT (fine-tuned regression, PyTorch) |
| Blockchain | web3.py v6.17.0, eth-account |
| Document Processing | PyMuPDF (pymupdf ≥ 1.20.0) |

---

## Project Structure

```
emotrust-app/
├── backend/         # FastAPI server — GPT-4 + KoBERT inference endpoints
├── frontend/        # React Native + Expo mobile app
└── data/
    └── kobert_regression.pt   # Fine-tuned model (download separately)
```

---

## Getting Started

```bash
# Backend
cd backend
pip install -r requirements.txt
# .env: OPENAI_API_KEY=your_key
uvicorn main:app --reload

# Download KoBERT model
# https://drive.google.com/file/d/1AKTZDQAEtLW9OHQA9hH5rGyYPJdcZcKb/view
# Place at: backend/data/kobert_regression.pt

# Frontend
cd frontend
npm install
npx expo start
```

---

## Limitations & Future Work

- KoBERT regression is trained on limited domain data; trust score calibration needs validation on a broader dataset
- Blockchain integration is currently simulated — on-chain deployment requires gas cost design decisions
- Future: longitudinal trust tracking dashboard; multi-turn conversation context for scoring

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

## Author

**Seoyeon Kim** | Undergraduate Researcher  
[GitHub](https://github.com/gksmfly) · [Email](mailto:gimhaneul24@gmail.com)
