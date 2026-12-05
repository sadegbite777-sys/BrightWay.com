# EduSpark study app

The browser app includes quizzes and flashcards for Science, Mathematics, English, PHE,
Civic Education, Music, Geography, History, Computer Studies, Web Development, and
Programming Fundamentals. Gemini generates a detailed explanation, 30 distinct quiz
questions, and 30 flashcards for each selected topic. Each topic can also generate a
four-part video lesson that plays inside the app.

The supporting examples are organized by responsibility rather than mixed into the
browser scripts:

| Language | Location | Responsibility |
| --- | --- | --- |
| Python | `backend/python/` | FastAPI health and lesson study-pack endpoints |
| Rust | `backend/rust/` | Spaced-repetition card scheduling |
| TypeScript | `backend/typescript/` | Validated session XP and streak rewards |
| Go | `backend/go/` | Concurrent study-room score API |
| Dart | `mobile/flutter/lib/` | Accessible animated flashcard widget |
| SQL | `database/schema.sql` | PostgreSQL users, lessons, reviews, and mastery data |

The Python API keeps the Gemini key on the server. Generated packs are cached in the
browser for the current page session; generated videos are saved locally under
`backend/python/generated-videos/` and served back to the in-app video player.

## Run the browser app

Run the API and serve the app over localhost as described below. No frontend build
step is required.

## Run the AI study app

Create a Gemini API key in Google AI Studio. In PowerShell, set it only in the
terminal session running the backend; do not put it in browser JavaScript or commit
it to the project. Then:

```powershell
cd backend\python
python -m pip install -r requirements.txt
$env:GEMINI_API_KEY = "your-key"
python -m uvicorn main:app --reload
```

The text model defaults to `gemini-2.5-flash` and the video model to
`gemini-omni-1.2-flash`. Override either with `GEMINI_TEXT_MODEL` or
`GEMINI_VIDEO_MODEL` if your account uses different available models.

In a second PowerShell window, serve the frontend from the project root:

```powershell
cd "C:\path\to\Interactive quiz and flash cards"
python -m http.server 5500
```

Open `http://localhost:5500` in your browser. Each video lesson generates up to
four real video clips (up to 15 seconds each) and plays them sequentially. The
prompt asks Gemini to show a recurring on-screen AI teacher with spoken
narration, alongside topic-specific examples. Every lesson has a direct video
action that uses its own content without first generating the full study pack.
This works across the listed subjects, including science, languages, humanities,
health, arts, computing, and programming. Video generation can take several
minutes and uses Gemini API quota. It uses the Gemini Interactions API with
`gemini-omni-1.2-flash`; a key with access to this model is required. The app
displays Gemini's rejection reason instead of substituting sample content, and
keeps any clips that finished before a later clip failed.

Run the Python API tests from `backend\python\` with `python -m pytest`.

## Run the Go study-room API

From `backend/go/`:

```powershell
go test ./...
go run .
```

The service listens on port 8080. It exposes `GET /health`, `GET /room`, and
`POST /room` with a JSON body such as `{"userId":"student-1","points":10}`.

The Rust crate has unit tests with `cargo test` from `backend/rust/`. The TypeScript
rewards module is dependency-free. The Flutter widget is intended to be imported
into a Flutter app. Apply `database/schema.sql` to a PostgreSQL database with
permission to create the `pgcrypto` extension.
