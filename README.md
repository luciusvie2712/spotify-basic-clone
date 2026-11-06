# Spotify Basic Clone

A full-stack music library and player **learning project** built with React, Node.js, Express, MongoDB and Cloudinary.

> **Project status:** Educational prototype, not affiliated with Spotify. The media-management API currently has no authentication or authorization. Do not deploy it publicly without securing write endpoints, file uploads and access to stored media.

## Applications

| Folder | Purpose | Main technologies |
| --- | --- | --- |
| `spotify-client/` | Music listener interface | React, Vite, Axios |
| `spotify-admin/` | Song/album administration UI | React, Vite, Axios |
| `spotify-server/` | Media management REST API | Express, MongoDB, Mongoose, Cloudinary |

## Architecture

```text
Admin UI ─────┐
              ├──> Express REST API ───> MongoDB (catalog)
Listener UI ──┘           │
                         └────────────> Cloudinary (images/audio)
```

## API overview

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/add-song` | Upload song and artwork |
| GET | `/api/list-song` | List songs |
| DELETE | `/api/delete-song/:id` | Remove a song |
| POST | `/api/add-album` | Upload album and cover |
| GET | `/api/list-album` | List albums |
| GET | `/api/album/:id` | Album details |
| DELETE | `/api/delete-album/:id` | Remove an album |

The routes above are defined in `spotify-server/src/routes/api.routes.js`.

## Local setup

Requirements: Node.js, npm, a running MongoDB instance and Cloudinary credentials.

```bash
git clone https://github.com/luciusvie2712/spotify-basic-clone.git
cd spotify-basic-clone
```

Create `spotify-server/.env`:

```dotenv
PORT=5000
DB_URL=mongodb://127.0.0.1:27017/spotify-clone
CLOUND_NAME=your-cloudinary-cloud
CLOUND_API_KEY=your-cloudinary-api-key
CLOUND_API_SECRECT=your-cloudinary-api-secret
```

**Important:** The misspelled `CLOUND_*` names above intentionally match the current source in `spotify-server/src/config/cloundinary.js`. Do not rename them in `.env` without updating the source. Never commit real API secrets.

Start each process in **a separate terminal from the repository root**:

```bash
cd spotify-server && npm install && npm run dev
```

```bash
cd spotify-admin && npm install && npm run dev
```

```bash
cd spotify-client && npm install && npm run dev
```

The Vite applications display their local URLs after startup.

## Development checks

```bash
cd spotify-client && npm run lint && npm run build
cd ../spotify-admin && npm run lint && npm run build
```

The repository does not currently define an automated backend test command. These commands are documented, **not claimed as executed**.

## Known limitations and roadmap

- No authentication/authorization on media-management routes.
- No verified public demo or automated end-to-end coverage.
- Improve error handling, upload validation, security controls and automated tests before production use.
- Add screenshots and a recorded walkthrough once a working demo is verified.
