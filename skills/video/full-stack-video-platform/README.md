# full-stack-video-platform

A build guide for a video upload and processing platform: FastAPI backend with JWT auth, Next.js and Remotion frontend, Prefect 2.x flows for transcoding and thumbnails, PostgreSQL, MinIO or S3 storage, all wired up with Docker Compose. It also carries notes on AI-generated shorts (script, voiceover, captions, Remotion assembly) and a Remotion render recipe.

## Example prompts

- "Scaffold a video platform in ./clipstack: FastAPI API with register, login and video upload, MinIO storage, a Prefect flow that transcodes to 720p and makes a thumbnail, and a Next.js frontend with a Remotion player. I want it running with docker-compose up."
- "My Prefect agent never picks up process_video_flow after an upload. Help me find out why."
- "Add narration characters and caption templates to the Video model and expose CRUD endpoints for both."

## Example output

```text
clipstack/
├── backend/
│   ├── main.py  auth.py  database.py  models.py  schemas.py
│   ├── routes/users.py        POST /api/users/, POST /api/token
│   ├── routes/videos.py       POST /api/videos/upload, GET /api/videos/, GET /api/videos/{id}
│   ├── utils/storage.py       upload_file, download_file, get_presigned_url
│   └── prefect/flows/video_processing.py
│        process_video_flow: transcode_video -> generate_thumbnail -> status=processed
├── frontend/src/components/   UploadForm, VideoPlayer (@remotion/player), VideoGrid
├── docker-compose.yml         backend, frontend, db, minio, prefectrest, prefectagent
└── .env.example

Verification:
$ docker-compose config                       # valid
$ cd backend && python -c "from main import app; print('FastAPI app imported successfully')"
FastAPI app imported successfully
$ cd frontend && npx tsc --noEmit             # no errors

Run `docker-compose up --build`, then open:
  API docs   http://localhost:8000/docs
  Frontend   http://localhost:3000
  Prefect    http://localhost:4200
  MinIO      http://localhost:9001
```

*Illustrative sample, not a recorded run.*
