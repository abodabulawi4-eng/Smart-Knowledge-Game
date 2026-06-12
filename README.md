# Quiz Game — Graduation Project

## Overview
Quiz Game is the **graduation project**. It is a full-stack quiz and learning game system built with an ASP.NET Core backend and integrated AI services. The project includes traditional quiz-game logic, authentication, admin management, security logging, AI-generated questions, AI player evaluation, and model-call monitoring.

This is not just a simple quiz app. The uploaded structure shows a large graduation-level system with web application logic, database entities, validation, security modules, and separate Python AI services.

## Graduation Project Note
This project should be presented as:

> **Graduation Project: AI-Powered Quiz Game Platform**

The graduation-project value is in combining:

- Full-stack web development.
- AI-generated educational questions.
- Machine learning-based round winner evaluation.
- Secure authentication.
- Admin monitoring.
- Database design.
- Game logic.
- Human assessment and AI evaluation workflow.

## AI Focus
The AI part is strong and split into two services:

### Model 1: AI Question Generator
Located in:

```text
QuizGame/ai-services/ai_qg_model/
```

This service generates quiz questions for selected categories. The backend expects exactly six AI-generated questions per game:

- 2 easy questions
- 2 medium questions
- 2 hard questions

The question generator uses a Transformer-style sequence-to-sequence model. The uploaded code references:

```text
UBC-NLP/AraT5v2-base-1024
```

It also includes support for:

- LoRA fine-tuning.
- PEFT adapters.
- Quantization-related configuration.
- Tokenizer/model loading.
- Inference generation.
- Post-processing validators.
- Distractor bank.
- Dataset preparation.
- Batch generation.

### Model 2: Round Winner Evaluator
Located in:

```text
QuizGame/ai-services/round_winner_evaluator/
```

This model predicts:

```text
round_winner ∈ {P1, P2, TIE}
```

It uses behavioral numeric signals only and is designed to avoid data leakage.

The service includes:

- Scikit-learn pipeline.
- Feature engineering.
- Training script.
- Evaluation script.
- Prediction script.
- FastAPI router.
- Leakage-prevention rules.
- Metrics output.
- Confusion matrix export.

## AI Results / Model Performance
Quiz Game has two separate AI components. They must be presented separately because one is a generative NLP model and the other is a predictive tabular ML model.

### 1. AI Question Generation Model Results
| Item | Value |
|---|---|
| Base model | `UBC-NLP/AraT5v2-base-1024` |
| Model family | Arabic T5 / Seq2Seq Transformer |
| Fine-tuning method | QLoRA / LoRA adapters |
| Trainable parameters | **1,769,472** |
| Total parameters | **369,278,208** |
| Trainable percentage | **0.479%** |
| Raw dataset | `dataset_TRIN.xlsx` |
| Raw dataset size | **29,601 rows × 15 columns** |
| Inference paragraph dataset | **541 rows × 4 columns** |
| Latest train split | **10,662 rows** |
| Latest validation split | **1,368 rows** |
| Older train/validation/test split | **7,701 / 949 / 953** |
| Epochs | **4** |
| Effective batch size | **16** |
| Learning rate | **2e-4** |
| Best checkpoint selection | `eval_loss` |
| Final validation eval loss | **0.3448052406311035** |
| Earlier final validation eval loss | **0.3818243741989136** |
| Structural evaluation subset | **128 samples** |
| Beam search | **4 beams** |

Available structural generation metrics from logs:

| Metric | Value |
|---|---:|
| Exact JSON match accuracy | **0.0** |
| JSON valid accuracy | **0.0** |
| Full payload accuracy | **0.0** |

The honest description is: this is a fine-tuned Arabic MCQ generator with a real AraT5/QLoRA pipeline and saved validation loss. It should not be marketed as having strong structural accuracy because the available structural accuracy logs are zero.

### 2. Round Winner Evaluator Results
| Item | Value |
|---|---|
| Selected model | `HistGradientBoostingClassifier` |
| Baseline/candidate model | `RandomForestClassifier` |
| Task | Predict `P1`, `P2`, or `TIE` |
| Dataset | `final_dataset.csv` |
| Dataset size | **50,010 records × 38 columns** |
| Selected numeric features | **18** |
| Train/validation/test split | **80% / 10% / 10%** |
| Train records | **40,008** |
| Validation records | **5,001** |
| Test records | **5,001** |
| Epochs | Not applicable for scikit-learn tabular models |

#### Validation Performance
| Metric | Value |
|---|---:|
| Accuracy | **0.9672** |
| Macro-F1 | **0.9618** |
| Precision | Not explicitly provided |
| Recall | Not explicitly provided |

#### Test Performance
| Metric | Value |
|---|---:|
| Accuracy | **0.9696** |
| Macro-F1 | **0.9648** |
| Precision | Not explicitly provided |
| Recall | Not explicitly provided |

#### Baseline Comparison
| Model | Validation Macro-F1 | Validation Accuracy |
|---|---:|---:|
| `HistGradientBoostingClassifier` | **0.9618** | **0.9672** |
| `RandomForestClassifier` | **0.8822** | **0.9218** |

The selected model is `HistGradientBoostingClassifier` because it clearly outperformed the Random Forest baseline on Validation Macro-F1.

## Main Web Application
The ASP.NET Core project is located in:

```text
QuizGame/QuizGame/
```

It contains controllers, services, entities, DTOs, view models, validators, and security modules.

## Main Features
- User registration and login.
- JWT authentication.
- Cookie token support for MVC pages.
- Password reset support.
- MFA / OTP-related user security files.
- Traditional quiz game mode.
- AI game mode.
- AI-generated questions.
- AI category catalog.
- Admin dashboard.
- Admin AI monitoring.
- Manual assessment recording.
- AI evaluation results.
- Game/player scoring.
- Security logs.
- Penetration test logs.
- Model call logs.
- Global exception middleware.
- FluentValidation request validation.

## AI Backend Integration
The ASP.NET Core backend integrates with AI services using configured HTTP clients:

```text
AiQuestionGeneratorClient
AiPlayerEvaluatorClient
```

The AI settings are loaded from:

```text
AiServiceSettings
```

The backend calls external AI services, validates returned outputs, logs raw requests/responses, and persists AI results into the database.

## AI Question Validation Logic
The backend does not blindly trust the AI model output. It validates:

- Response must include questions.
- Exactly 6 questions must be returned.
- The distribution must be 2 easy, 2 medium, and 2 hard.
- Each question must have exactly 4 options.
- Each question must include a correct option.
- Difficulty must be valid.
- Correct option must be one of A, B, C, or D.

This is important because production AI systems need output validation.

## AI Evaluation Workflow
1. Game is created.
2. Category is selected.
3. Backend calls AI Question Generator.
4. Generated questions are validated.
5. Questions and options are persisted.
6. Players answer questions.
7. Behavioral features are engineered.
8. Round Winner Evaluator predicts P1 / P2 / TIE.
9. AI result is saved.
10. Admin can monitor AI model calls and outcomes.

## Technology Stack
### Backend
- ASP.NET Core
- C#
- Entity Framework Core
- SQL Server
- JWT Authentication
- FluentValidation
- MVC / Razor Views
- HttpClient integration

### AI Services
- Python
- PyTorch
- HuggingFace Transformers
- AraT5
- PEFT / LoRA
- Scikit-learn
- FastAPI
- Joblib
- Pandas / NumPy

### Frontend
- Razor Views
- CSS
- JavaScript
- AI game UI assets

## Project Structure
```text
QuizGame/
├── ai-services/
│   ├── ai_qg_model/
│   │   ├── src/qg/
│   │   │   ├── api/
│   │   │   ├── data/
│   │   │   ├── eval/
│   │   │   ├── inference/
│   │   │   ├── models/
│   │   │   ├── postprocess/
│   │   │   └── training/
│   │   └── docs/
│   └── round_winner_evaluator/
│       ├── model2/
│       └── tests/
└── QuizGame/
    ├── Controllers/
    ├── Data/
    ├── Middleware/
    ├── Models/
    ├── Services/
    │   ├── AiClients/
    │   ├── Implementations/
    │   └── Interfaces/
    ├── Validators/
    ├── ViewModels/
    └── Views/
```

## Important Database Entities
The project includes many AI-specific entities, such as:

- `AiGeneratedQuestion`
- `AiQuestionOption`
- `AiEvaluationResult`
- `AiFeatureSnapshot`
- `AiManualAssessment`
- `AiModelCallLog`
- `AiPlayerMetric`

These entities show that AI is part of the system design, not an afterthought.

## Running the ASP.NET Core App
Restore packages:

```bash
dotnet restore
```

Apply migrations:

```bash
dotnet ef database update
```

Run:

```bash
dotnet run
```

## Running AI Question Generator
From the AI service directory:

```bash
cd ai-services/ai_qg_model
pip install -r requirements.txt
python main.py
```

## Running Round Winner Evaluator
```bash
cd ai-services/round_winner_evaluator
pip install -e .[dev]
python -m model2.train --data final_dataset.csv --artifacts ./artifacts
```

Prediction example:

```bash
python -m model2.predict --artifacts ./artifacts --json "{\"p1_rt_mean\": 1.2, \"p2_rt_mean\": 1.5}"
```

## Strengths
- Strong graduation-project scope.
- Real separation between web app and AI services.
- AI output validation is implemented.
- AI model calls are logged.
- Includes both generative AI and predictive ML.
- Includes security, authentication, admin, and monitoring modules.
- The project is much stronger than a basic quiz CRUD application.

## Limitations
- Deployment needs orchestration because the ASP.NET app and Python AI services are separate.
- AI service URLs must be configured correctly.
- Generated question quality depends on dataset and fine-tuning quality.
- More screenshots and demo documentation should be added.
- Production monitoring should include latency, failure rate, and model version tracking.

## Future Improvements
- Add Docker Compose for the web app and AI services.
- Add live AI model status page.
- Add adaptive difficulty based on player performance.
- Add personalized learning recommendations.
- Add LLM-based explanation after each answer.
- Add analytics dashboard for weak topics.
- Add model versioning and rollback.

## Summary
Quiz Game is the strongest full-system project in the uploaded files. As a graduation project, it combines software engineering, AI services, database design, security, validation, and gameplay. The AI parts are meaningful because they generate questions and evaluate player performance instead of being only decorative.
