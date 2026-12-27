# CampusConnect (EduSuccess AI + Collision Engine)

![Kotlin](https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)
![Android SDK](https://img.shields.io/badge/Android-Min%2026%20%7C%20Target%2035-3DDC84?logo=android&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115.0-009688?logo=fastapi&logoColor=white)
![NVIDIA NIM](https://img.shields.io/badge/NVIDIA%20NIM-Nemotron%20VL-76B900?logo=nvidia&logoColor=white)
![Databricks Genie](https://img.shields.io/badge/Databricks-Genie%20API-FF3621?logo=databricks&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgrest%20%2B%20Realtime-3ECF8E?logo=supabase&logoColor=white)

> **Intelligent Campus Discovery, Peer & Faculty Collision Matching, and Role-Based AI Learning Suite**

**CampusConnect** is a native Android application (Kotlin + Jetpack Compose) paired with a Python FastAPI service (`backend campus/`). It brings together two integrated experiences inside one cohesive platform:

1. **EduSuccess AI (15-Screen Academic & Analytics Suite):** Role-based journeys for **Students**, **Teachers**, **Counsellors**, and **Institution Admins** featuring adaptive lessons, multilingual voice tutoring (`EduVoice AI`), two-stage handwritten assignment OCR & math grading (`NVIDIA NIM Vision`), dropout risk scoring, and intervention workflows.
2. **Campus Connect (Collision Engine & AI Advisor):** Explainable peer, mentor, and placement discovery powered by a **4-tier AI cascade** (**Databricks Genie Space API → OpenAI → NVIDIA NIM → Smart Local Search Engine**), match explanations, AI conversation starters, and real-time in-app messaging backed by **Supabase**.


> **One app, two connected missions:** Personalize learning and assessment support while helping students find relevant peers, mentors, and placement insights.
---

## System Architecture Flowchart

```mermaid
flowchart TD
    User["User (Student / Teacher / Counsellor / Admin)"] --> UI["Android App - Jetpack Compose & Material 3"]

    subgraph Android["Android Client (com.example.collisionengine)"]
        UI --> Nav["AppNavigation & ScreenSwitcherModal"]
        Nav --> EduUI["EduSuccess 15 Screens (Home, Lesson, Voice, Grading, Analytics, Risk, Copilot)"]
        Nav --> CampusUI["Campus Connect Screens (Research AI, Explanation, Conversation, Chat, Simulator)"]

        EduUI --> EduRepo["EduDataRepository (Reactive Compose State)"]
        EduUI --> Grader["AssignmentAiGrader (2-Stage OCR + Math Grading)"]
        EduUI --> WebVoice["WebView Audio Bridge (elevenlabs_voice.html)"]

        CampusUI --> ResearchVM["ResearchViewModel"]
        ResearchVM --> Cascade["CampusAiAdvisorClient (4-Tier Cascade)"]
        ResearchVM --> LocalMatcher["LocalDatasetClient & CampusGenieSearchEngine"]
        CampusUI --> SupaClient["SupabaseClient (Profiles & Live Chat)"]
    end

    subgraph Assets["Bundled Synthetic Assets (Offline-Ready)"]
        CSV["15 EduSuccess CSV Datasets (students, attendance, risk_scores, rubrics, etc.)"]
        JSON["5 Campus JSON Datasets (Students, Faculty, Projects, Research, Placement)"]
    end

    subgraph Cloud["External AI, Data & Backend Services"]
        Genie["Databricks Genie Space API"]
        Nvidia["NVIDIA NIM API (nemotron-3.5-super-vl-120b / llama-3.2-90b-vision)"]
        OpenAI["OpenAI Chat Completions API"]
        Supabase["Supabase (PostgreSQL + Postgrest + Realtime)"]
        Eleven["ElevenLabs Conversational Voice Agent"]
        FastAPI["FastAPI Backend (backend campus/main.py)"]
    end

    EduRepo --> CSV
    LocalMatcher --> JSON

    Cascade -->|Tier 1| Genie
    Cascade -->|Tier 2| OpenAI
    Cascade -->|Tier 3| Nvidia
    Cascade -->|Tier 4 Fallback| LocalMatcher

    Grader -->|Vision OCR & Grading| Nvidia
    Grader -->|Fallback| OpenAI
    WebVoice --> Eleven
    SupaClient --> Supabase
    FastAPI --> Genie
```

---

## Application & User Flow Diagram

```mermaid
flowchart LR
    S1["1. Onboarding (Screen1Onboarding)"] --> S2["2. Role Sign-In (Screen2SignIn)"]

    S2 -->|Student| S3["3. Student Home Dashboard"]
    S2 -->|Teacher| S7["7. Teacher Portal & Classroom Analytics"]
    S2 -->|Counsellor| S9["9. Intervention Copilot"]

    S3 --> S4["4. Personalized Lesson (YouTube & Khan Academy)"]
    S3 --> S5["5. EduVoice AI (EN / KN / HI / TA)"]
    S3 --> S6["6. AI Assignment OCR & Grading"]
    S3 --> S11["11. My Progress & S15. Celebration"]
    S3 --> S14["14. Navigation Drawer & S12. Offline / S13. Prediction"]
    S3 -->|Campus Connect Bot| R["Research AI Advisor (ResearchScreen)"]

    S7 -->|Select Student| S8["8. Student Risk Analysis"]
    S8 -->|View Recommendations| S9
    S9 -->|Institution View| S10["10. Admin Dashboard"]

    R -->|Tap Matched Peer / Faculty| E["Collision Explanation Screen (Score & Breakdown)"]
    E -->|Start Conversation| C["AI Icebreaker Generator (ConversationScreen)"]
    C -->|In-App Chat| CH["Real-Time Chat (ChatScreen via Supabase)"]
```

---

## AI Advisor Cascade & OCR Grading Flow Diagram

```mermaid
sequenceDiagram
    actor U as User
    participant App as Android UI & ViewModel
    participant Advisor as CampusAiAdvisorClient
    participant Genie as Databricks Genie API
    participant LLM as OpenAI / NVIDIA NIM
    participant Local as CampusGenieSearchEngine
    participant Grader as AssignmentAiGrader

    rect rgb(240, 248, 255)
        Note over U,Local: Flow A - Campus Connect AI Advisor Query Cascade
        U->>App: Enter research or placement query
        App->>Advisor: getAdvice(query)
        Advisor->>Genie: POST start-conversation & poll status
        alt Genie returns valid response
            Genie-->>Advisor: Genie answer & insights
        else Genie unconfigured or unavailable
            Advisor->>LLM: Try OpenAI key, then NVIDIA NIM (nemotron-3.5-super-vl-120b)
            alt Cloud LLM succeeds
                LLM-->>Advisor: Structured advice & mentor guidance
            else Offline or API keys missing
                Advisor->>Local: answerQuery(query) over local JSON assets
                Local-->>Advisor: Synthesized advice & decision analysis
            end
        end
        Advisor-->>App: (answerText, source)
        App->>Local: extractProfilesForQuery(query, answerText)
        App-->>U: Render response + tappable ProfileMatch cards
    end

    rect rgb(245, 255, 245)
        Note over U,Grader: Flow B - Two-Stage Handwritten Assignment OCR & Grading
        U->>App: Upload or select sample handwritten assignment
        App->>Grader: Grade submission against rubric
        Grader->>LLM: Stage 1 - NVIDIA Vision OCR (image -> transcribed steps)
        Grader->>LLM: Stage 2 - Verify math & score against rubric
        Grader-->>App: AiSubmissionAnalysis (score, feedback, OCR text)
        App-->>U: Display breakdown & sync marks to EduDataRepository
    end
```

---

## Key Features

### 1. EduSuccess AI (15-Screen Role-Based Suite)
- **Role-Based Dashboards:** Dedicated flows for Students (`Screen3StudentHome`), Teachers (`Screen7ClassroomAnalytics`), Counsellors (`Screen9InterventionCopilot`), and Institution Admins (`Screen10InstitutionManagement`), plus a quick `ScreenSwitcherModal` gallery.
- **Handwritten Assignment AI Grader (`AssignmentAiGrader`):** Two-stage OCR transcription and mathematical grading using **NVIDIA NIM Vision Instruct** (`nvidia/nemotron-3.5-super-vl-120b-a12b` with automatic fallback to `meta/llama-3.2-90b-vision-instruct`), OpenAI fallback, and local rubric synchronization back to the student dashboard.
- **Multilingual Voice Tutor (`Screen5EduVoiceAI`):** Live conversational teacher UI in `WebView` (`elevenlabs_voice.html`) supporting English, Kannada (`ಕನ್ನಡ`), Hindi (`हिंदी`), and Tamil (`தமிழ்`) with microphone permissions and session history.
- **Adaptive Lessons (`Screen4PersonalizedLesson`):** Concept-mapped lessons with topic-specific YouTube and Khan Academy deep links plus global search.
- **Early Warning & Intervention (`Screen8StudentRisk`, `Screen9InterventionCopilot`, `Screen13PredictionReport`):** Dropout risk analysis across attendance, quiz attempts, engagement logs, and assignment submissions, paired with teacher-assigned tasks that sync directly to the student home screen.
- **Offline-First Synthetic Datasets:** Runs smoothly offline out of the box using 15 structured CSV datasets bundled in `app/src/main/assets/`.

### 2. Campus Connect (Collision Engine & AI Advisor)
- **4-Tier AI Advisor Cascade (`CampusAiAdvisorClient`):** Automatically routes queries through **Databricks Genie Space API → OpenAI → NVIDIA NIM → Local Search Engine**, ensuring resilient responses both online and offline.
- **Explainable Match Cards & Collision Breakdown (`ExplanationScreen`):** Shows *why* peers or faculty match (shared methodologies, hardware stack, domain overlap, placement targets) alongside match scores.
- **AI Icebreaker & Real-Time Messaging (`ConversationScreen` & `ChatScreen`):** Generates personalized outreach intros and supports in-app messaging via **Supabase Postgrest + Realtime**.
- **What-If Collaboration Simulator (`WhatIfSimulatorScreen` & `POST /api/simulate`):** Evaluates team skill coverage, project feasibility, missing skills, relevant faculty, and potential outcomes (Hackathon, Research, Startup).

### 3. FastAPI Backend (`backend campus/`)
- **`GET /`** — Service metadata & Genie configuration status.
- **`GET /api/health`** — Health check and active Databricks host status.
- **`POST /api/ask`** — Dispatches natural language queries to Databricks Genie Space API (polling until completion and extracting SQL, thoughts, and suggested follow-ups) with an intelligent local knowledge-graph simulation fallback when unconfigured.
- **`POST /api/simulate`** — Computes team collaboration coverage, feasibility, missing skills, and faculty recommendations.

---

## Tech Stack

| Layer | Technologies & Libraries |
| :--- | :--- |
| **Android UI** | Kotlin `2.0.21`, Jetpack Compose (BOM `2026.02.01`), Material 3, Navigation Compose `2.7.7`, Lifecycle ViewModel Compose `2.8.4` |
| **Android Build** | Gradle `8.9`, Android Gradle Plugin `8.7.3`, Min SDK `26` (Android 8.0), Target/Compile SDK `35`, Java `17` bytecode / JDK `21` daemon |
| **AI & Data Platforms** | Databricks Genie Space API, NVIDIA NIM API (`nemotron-3.5-super-vl-120b-a12b`, `llama-3.2-90b-vision-instruct`), OpenAI API, ElevenLabs Voice WebView |
| **Database & Realtime** | Supabase Kotlin SDK `3.0.0` (`postgrest-kt`, `realtime-kt`, `ktor-client-cio`, `kotlinx-serialization-json`), Gson `2.10.1` |
| **Backend Service** | Python 3.11+, FastAPI `0.115.0`, Uvicorn `0.31.0`, Pydantic `2.9.2`, HTTPX `0.27.2`, python-dotenv `1.0.1` |
| **Bundled Datasets** | 5 Campus JSON files (`Students`, `Faculty`, `Projects`, `Research`, `Placement`) + 15 EduSuccess CSV files (`students`, `classes`, `concepts`, `assignments`, `submissions`, `grading_results`, `rubrics`, `risk_scores_demo`, `student_risk_features`, `attendance`, `engagement_logs`, `quiz_attempts`, `question_bank`, `interventions`, `voice_sessions`) |

---

## Project Structure

```text
CampusConnect/
├── app/
│   ├── build.gradle.kts                                   # Android config + BuildConfig key injection from local.properties
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── assets/                                        # 15 EduSuccess CSVs, 5 Campus JSONs, elevenlabs_voice.html
│       └── java/com/example/collisionengine/
│           ├── MainActivity.kt                            # Initializes LocalDatasetClient & EduDataRepository
│           ├── data/
│           │   ├── edusuccess/                            # EduDataRepository, AssignmentAiGrader
│           │   ├── model/ & models/                       # ChatMessage, ProfileMatch, Student, Faculty, etc.
│           │   ├── network/                               # CampusAiAdvisorClient, DatabricksClient, NvidiaClient, SupabaseClient
│           │   ├── repository/                            # MockCollisionRepository
│           │   └── state/                                 # GlobalProfileState
│           └── ui/
│               ├── navigation/                            # AppNavigation & Screen routes
│               ├── edusuccess/                            # Screens 1–15 + ScreenSwitcherModal + EduComponents
│               ├── research/, results/, explanation/      # Campus Connect AI discovery & match breakdown
│               ├── conversation/, chat/, messages/        # AI icebreaker & Supabase real-time chat
│               ├── home/, placement/, profile/, simulator/# Core navigation & What-If Simulator
│               └── theme/                                 # Material 3 Color, Theme, Typography
├── backend campus/
│   ├── main.py                                            # FastAPI REST endpoints (/api/ask, /api/simulate, /api/health)
│   ├── services/genie.py                                  # Databricks Genie Space polling + simulated fallback
│   ├── test_genie.py                                      # Genie service tests
│   ├── requirements.txt
│   └── .env.example
├── dataset/                                               # Source academic & placement JSON datasets
├── gradle/                                                # Gradle wrapper & libs.versions.toml
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── local.properties.example                               # Template for SDK path & API keys
├── test_nvidia_api.py                                     # Standalone NVIDIA NIM API verification script
├── IMPLEMENTATION_PLAN.md
├── PROJECT_TRACKER.md
└── README.md
```

---

## Setup & Run

### 1. Clone the Repository
```bash
git clone https://github.com/D-Harsha-vardhan/CampusConnect.git
cd CampusConnect
```

### 2. Configure API Keys (Optional — Offline Fallbacks Included)
Copy [local.properties.example](local.properties.example) to `local.properties` in the project root (`local.properties` is gitignored):

```properties
sdk.dir=C\:\\Users\\YOUR_USERNAME\\AppData\\Local\\Android\\Sdk
NVIDIA_API_KEY=nvapi-your-nvidia-nim-key
OPENAI_API_KEY=sk-your-openai-key
DATABRICKS_HOST=https://your-workspace.cloud.databricks.com
DATABRICKS_TOKEN=dapi-your-databricks-token
DATABRICKS_SPACE_ID=your-genie-space-id
```

> **Note:** You can also enter or update your OpenAI, NVIDIA NIM, and Databricks Genie keys directly inside the app UI at runtime (saved in `SharedPreferences`).

### 3. Run the Android App
1. Open **Android Studio** (Jellyfish / Ladybug or newer recommended).
2. Select **File → Open** and choose the cloned `CampusConnect` root directory.
3. Ensure the Gradle JDK in **Settings → Build, Execution, Deployment → Build Tools → Gradle** is set to **JDK 17 or JDK 21** (if running `./gradlew` from terminal without `JAVA_HOME` set, configure `org.gradle.java.home` in your user `~/.gradle/gradle.properties`).
4. Sync Gradle and click **Run 'app'** (`Shift + F10`) on an emulator or Android device (API 26+).

### 4. Run the FastAPI Backend (Optional)
```bash
cd "backend campus"
pip install -r requirements.txt
cp .env.example .env   # Fill in DATABRICKS_HOST, DATABRICKS_TOKEN, GENIE_SPACE_ID if using live Genie
python main.py
```
Interactive API docs will be available at `http://localhost:8000/docs`.

### 5. Test NVIDIA NIM API Connectivity (Optional)
```bash
set NVIDIA_API_KEY=nvapi-your-key   # On Windows PowerShell: $env:NVIDIA_API_KEY="nvapi-..."
python test_nvidia_api.py
```

---

## Roadmap
See [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md) and [PROJECT_TRACKER.md](PROJECT_TRACKER.md) for phase-by-phase architecture notes and progress tracking:
- **Live Databricks Delta Sharing:** Transition remaining mock tables to live Databricks REST / Delta endpoints.
- **Expanded Multi-Agent Workflows:** Deeper Genie SQL analytics integration across student risk and placement telemetry.
- **Collision Network Graph:** Interactive campus interest cluster visualization.

---

## License
Distributed under the MIT License.
