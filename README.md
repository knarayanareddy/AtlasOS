# AtlasOS

**Design specification for a self-hosted, offline-first personal geospatial memory system.**

> **Status: design only.** This repository contains one comprehensive design
> document. No application code, containers, tests, or CI workflow are present
> yet. The design below describes the intended system, not a working build.

## What AtlasOS is meant to do

AtlasOS is a single-user, local geospatial memory tool. It ingests personal
location data (geotagged photos, GPX tracks, browser history, and notes), stores
it in a local spatial database, shows it on a locally served map, and lets the
user ask natural-language questions about their own geographic history.

Core promise: **"Zero Google. Zero tracking. Own your geographic memory."**

## Planned architecture

| Layer | Planned technology | Role |
|---|---|---|
| Frontend | Svelte 5 + MapLibre GL JS 4 | Local map UI, layers, filters, natural-language search |
| Backend API | Go 1.22+ on `:8090` | REST API, ingestion, geocoding client, query builder |
| Personal database | SQLite + SpatiaLite | Places, tracks, photos, layers, saved queries, geocode cache |
| Tile server | Martin on `:3000` | Offline vector tiles from local MBTiles |
| Geocoder | Nominatim in Docker on `:8080` | Local forward and reverse geocoding |
| Natural language | Ollama on host `:11434` | Local LLM turns questions into structured query JSON |
| Optional layer | OpenAQ v3 | Opt-in air-quality data; the only runtime outbound API |

Data flow: raw sources → Go ingestors → local geocoder → SpatiaLite → REST API
→ Svelte/MapLibre. Natural-language queries go from the API to Ollama, then to
a validated query builder and SQL against SpatiaLite.

## Documents

- [`AtlasOSdesigndoc.md`](AtlasOSdesigndoc.md) — single-source design reference:
  vision and non-goals, repository layout, Docker Compose, SpatiaLite schema,
  geocoder, tile server, Go API, ingestion, natural-language query engine,
  layers, Svelte frontend, state flow, privacy/security boundary, observability,
  testing, build/run/deployment, phased build plan, and open decisions.

## Security and privacy design rules

- The system is meant to run locally with no inbound public exposure and no
  outbound internet access after initial setup.
- Backend, frontend, Martin, and Nominatim should be limited to internal or
  loopback networks. Do not expose the API or database to the LAN.
- The v1 API is designed with **no authentication** because it is localhost-only
  and single-user. Add authentication before any non-loopback deployment.
- Ollama runs on the host; keep its endpoint local. OpenAQ is opt-in, sends only
  bounding-box coordinates, and is never used during ingestion or queries.
- Store the SpatiaLite database outside containers in a bind-mounted volume.
  Use OS-level disk encryption (FileVault or LUKS) for personal location data.
- Uploaded files are temporary and deleted after processing. Browser history
  copies are read from a temporary copy and deleted; originals are not modified.
- Keep the optional `OPENAQ_API_KEY` in environment variables. Do not commit
  real keys or personal location data.

## Environment and setup (planned)

The design document lists the intended `.env` values: `NOMINATIM_PBF_URL`,
`NOMINATIM_REPLICATION_URL`, `OPENAQ_API_KEY`, and `ATLAS_ENV`, plus host
Ollama with a pulled model. Setup, tile download, and import commands are in
Section 18 of the design document. They are not yet implemented here.

## Next steps

1. Create the repository layout, Docker Compose file, Go backend, and Svelte
   frontend described in the design document.
2. Implement SpatiaLite migrations and the read-only API with bbox queries.
3. Add ingestion for GPX, EXIF photos, and GeoJSON layers, then local geocoding.
4. Add the constrained natural-language query path through local Ollama.
5. Add backend and frontend tests and a CI workflow that runs them.
