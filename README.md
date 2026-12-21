# Pet Clinic application

## Setup Instructions

### Prerequisites

1. **Install development tools:**
   - Install VSCode
   - Install Node.js v22 (both backends and both frontends are now Node-based)
   - Install an AI coding assistant of your choice (Copilot, Claude Code, Gemini, Cursor…)
      > If you are using [GitHub Copilot](.github/copilot-instructions.md), instructions are inside `.github/copilot-instructions.md`  
       > If you are using Claude Code, instructions are inside [CLAUDE.md](CLAUDE.md)  
       > If you are using Gemini, instructions are inside [GEMINI.md](GEMINI.md)

### Running with Docker
If you don't have Node, but you have docker, you can run the applications within docker as well. 

Backend runs on `:8080`, frontend on `:5173`:
```bash
docker compose up
```

### Running Unit Tests in Docker

With the containers running, use `docker compose exec` to run tests inside each container.

```bash
# Backend
docker compose exec backend npm test

# Frontend
docker compose exec frontend npm test
```
