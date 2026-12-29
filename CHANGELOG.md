# Changelog

## 1.13.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.12.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.11.1 — work-in-progress checkpoint
Partial code improvement: removed default_factory=int from response schema id fields. 4/21 workout tests pass; 17 pass. Known issues documented in STATUS.md.

## 1.11.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.9.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.8.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.7.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.6.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.4.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.2.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.1.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.0.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-10-23

### Added
- Initial project skeleton with FastAPI backend and React frontend
- SQLite database with SQLAlchemy models for users, routines, exercises, workouts
- Health check endpoints (`/api/health`, `/api/health/db`)
- Dockerfiles for backend and frontend
- Docker Compose with Keycloak OIDC integration
- GitHub Actions CI workflow (backend tests, frontend typecheck/build/test, Docker builds)
- Keycloak realm export with passkey/WebAuthn support
- README with install/run/test instructions
- MIT License

### Security
- Non-root Docker users
- HttpOnly cookie-ready auth architecture
- PKCE for SPA authentication
- Environment-based configuration

## [Unreleased]

### Added
- Routine CRUD API (`/api/routines`) with full create, read, update, delete operations
- Routine exercises with phases (mobility, work, accessory, cooldown), sets, target reps, RPE, rest time
- Pydantic schemas for all models (routines, exercises, workouts, users)
- Backend tests for routine CRUD operations (10 tests passing)

### Planned
- Workout session logging with sets/reps/weight
- Exercise catalogue with muscle mapping
- Import from FitNotes/Strong/Hevy
- Muscle fatigue/detraining tracking
- OIDC authentication integration
- Optional AI Coach (LLM-backed)