AtlasOS — Comprehensive System Design Document
Version 1.0 | Single-Source-of-Truth Implementation Reference
TABLE OF CONTENTS

    Project Vision & Goals
    Non-Goals & Explicit Exclusions
    System Architecture Overview
    Repository Structure
    Infrastructure & Docker Compose
    Database Layer — SpatiaLite Schema
    Geocoder Service
    Tile Server — Martin + MBTiles
    Backend API — Go HTTP Server
    Data Ingestion Layer
    Natural Language Query Engine
    Layer Engine
    Frontend — Svelte + MapLibre GL JS
    State Management & Client Data Flow
    Privacy, Security & Network Boundary
    Error Handling & Observability
    Testing Strategy
    Build, Run & Deployment
    Phased Build Plan
    Open Issues & Design Decisions

1. Project Vision & Goals
1.1 Mission Statement

AtlasOS is a self-hosted, offline-first, privacy-preserving personal geospatial memory system. It ingests data from multiple personal sources (photos, GPS tracks, browser history, notes), stores it in a local spatial database, renders it on a locally-served map, and allows the user to query their own geographic life history using natural language.

The core promise: "Zero Google. Zero tracking. Own your geographic memory."
1.2 Pillars
Pillar	Meaning
Offline-first	The full system runs without an internet connection after initial setup
Privacy-preserving	No data leaves the machine; LLM inference runs locally
Personal memory	Optimized for personal recall and longitudinal self-analytics, not global POI search
Extensible	New ingestion formats, layers, and query types can be added modularly
Performant	Spatial queries on tens of thousands of points should return in <100ms
1.3 What AtlasOS Replaces / Augments
Source	What it replaces
Google Maps Timeline	Your personal movement history, locally stored
Apple Photos Map	Geotagged photo visualization, no cloud required
Google My Maps	Custom layers, ratings, notes, all private
Strava	GPS track import and visualization
Notion / Obsidian maps	Location extraction from text notes
2. Non-Goals & Explicit Exclusions

    Not a real-time routing engine (no OSRM/GraphHopper/Valhalla in scope; "route" intent = show historical routes)
    Not a multi-user / collaborative system (single user, single machine)
    Not a cloud-hosted product (no SaaS, no remote deployment in scope)
    Not a Google Maps clone (no real-time POI freshness, no crowdsourced edits, no ads)
    Not a replacement for the OSM editing ecosystem

3. System Architecture Overview
3.1 Component Map

text

┌─────────────────────────────────────────────────────────────────────┐
│                         USER BROWSER                                │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │  Svelte Frontend  │  MapLibre GL JS  │  NL Query UI           │ │
│  └────────────────────────────────────────────────────────────────┘ │
└──────────────────────────────┬──────────────────────────────────────┘
                               │ HTTP (localhost)
           ┌───────────────────┼─────────────────────┐
           ▼                   ▼                     ▼
  ┌─────────────────┐  ┌──────────────┐   ┌──────────────────┐
  │  Go API Server  │  │ Martin Tile  │   │  Ollama (local   │
  │  :8090          │  │ Server :3000 │   │  LLM)  :11434    │
  └────────┬────────┘  └──────┬───────┘   └──────────────────┘
           │                  │
           ▼                  ▼
  ┌──────────────────┐  ┌──────────────────────────────────────┐
  │  SpatiaLite DB   │  │  MBTiles Files (local OSM tiles)     │
  │  atlas.db        │  │  /data/tiles/*.mbtiles               │
  └──────────────────┘  └──────────────────────────────────────┘
           │
           ▼
  ┌──────────────────┐
  │ Nominatim Docker │
  │ (Geocoder) :8080 │
  └──────────────────┘

3.2 Data Flow Summary

text

Raw Data Sources (EXIF / GPX / Browser / Text)
        │
        ▼
  Ingestion Layer (Go ingestors)
        │
        ▼
  Geocoder (local Nominatim → cached)
        │
        ▼
  SpatiaLite Personal Atlas DB
        │
        ├──→ Go REST API → Svelte UI → MapLibre GL JS
        │
        └──→ NL Query → Ollama → JSON → Query Builder → SQL → SpatiaLite

3.3 Technology Stack Reference
Layer	Technology	Version Target	Purpose
Backend API	Go	1.22+	REST API, ingestion orchestration, query engine
Personal DB	SQLite + SpatiaLite	SQLite 3.45+, SpatiaLite 5.1	Spatial data storage, R*Tree indexing
Geocoder	Nominatim (Docker)	5.3	Forward + reverse geocoding from local OSM PBF
Tile server	Martin	latest stable	
5
Serve vector tiles on the fly from MBTiles files
Base map data	OSM MBTiles (region extract)	Geofabrik	Offline vector tiles
Map renderer	MapLibre GL JS	4.x	WebGL vector tile renderer in browser
Frontend framework	Svelte	5.x	Reactive UI components
NL parsing	Ollama (local LLM)	latest	Local inference for NL → structured JSON
Containerization	Docker + Docker Compose	24+	Service orchestration
4. Repository Structure

The following is the canonical directory layout the agent must create and maintain:

text

atlasOS/
├── README.md
├── docker-compose.yml
├── .env.example
├── Makefile
│
├── backend/
│   ├── main.go                        # Entry point, router setup
│   ├── go.mod
│   ├── go.sum
│   ├── config/
│   │   └── config.go                  # Loads env, validates config struct
│   ├── db/
│   │   ├── db.go                      # SpatiaLite connection, init
│   │   ├── migrate.go                 # Schema migration runner
│   │   └── migrations/
│   │       ├── 001_init_spatialite.sql
│   │       ├── 002_places.sql
│   │       ├── 003_tracks.sql
│   │       ├── 004_photos.sql
│   │       ├── 005_layers.sql
│   │       ├── 006_saved_queries.sql
│   │       └── 007_geocode_cache.sql
│   ├── handlers/
│   │   ├── places.go                  # CRUD for places
│   │   ├── tracks.go                  # CRUD for tracks
│   │   ├── photos.go                  # CRUD + search for photos
│   │   ├── layers.go                  # Layer management
│   │   ├── ingest.go                  # Ingestion trigger endpoints
│   │   ├── query.go                   # NL query endpoint
│   │   ├── search.go                  # Spatial + text search
│   │   └── health.go                  # Health check
│   ├── ingestors/
│   │   ├── exif.go                    # Photo EXIF GPS extractor
│   │   ├── gpx.go                     # GPX track importer
│   │   ├── geojson.go                 # GeoJSON layer importer
│   │   ├── browser_history.go         # Browser history geo-extractor
│   │   └── text_ner.go                # Text → place NER extractor
│   ├── geocoder/
│   │   ├── nominatim.go               # Nominatim HTTP client
│   │   ├── reverse.go                 # Reverse geocode (lat/lon → address)
│   │   ├── forward.go                 # Forward geocode (text → lat/lon)
│   │   └── cache.go                   # SQLite-backed geocode result cache
│   ├── nlquery/
│   │   ├── parser.go                  # Calls Ollama, returns ParsedQuery
│   │   ├── query_builder.go           # ParsedQuery → SQL
│   │   ├── executor.go                # Runs SQL, returns GeoJSON FeatureCollection
│   │   └── types.go                   # ParsedQuery, Intent, Filter structs
│   ├── layers/
│   │   ├── engine.go                  # Layer fetch orchestrator
│   │   └── openaq.go                  # OpenAQ v3 air quality adapter
│   ├── middleware/
│   │   ├── cors.go
│   │   ├── logging.go
│   │   └── recover.go
│   └── models/
│       ├── place.go
│       ├── track.go
│       ├── photo.go
│       ├── layer.go
│       └── query.go
│
├── frontend/
│   ├── package.json
│   ├── vite.config.ts
│   ├── tsconfig.json
│   ├── svelte.config.js
│   ├── index.html
│   └── src/
│       ├── main.ts
│       ├── App.svelte
│       ├── lib/
│       │   ├── map/
│       │   │   ├── MapWrapper.svelte      # MapLibre GL JS mount
│       │   │   ├── PlaceMarker.svelte     # Single place pin
│       │   │   ├── TrackLayer.svelte      # GPX line layer
│       │   │   ├── PhotoCluster.svelte    # Photo cluster layer
│       │   │   └── HeatmapLayer.svelte    # Heatmap overlay
│       │   ├── panels/
│       │   │   ├── PlaceDetail.svelte     # Place detail panel
│       │   │   ├── LayerControls.svelte   # Layer toggle sidebar
│       │   │   ├── SearchBar.svelte       # Text + NL search bar
│       │   │   ├── FilterPanel.svelte     # Date, category, tag filters
│       │   │   └── PhotoTimeline.svelte   # Chronological photo strip
│       │   ├── modals/
│       │   │   ├── AddPlace.svelte
│       │   │   ├── EditPlace.svelte
│       │   │   ├── IngestWizard.svelte
│       │   │   └── Settings.svelte
│       │   └── api/
│       │       ├── places.ts
│       │       ├── tracks.ts
│       │       ├── photos.ts
│       │       ├── layers.ts
│       │       ├── search.ts
│       │       └── nlquery.ts
│       └── stores/
│           ├── map.ts                     # Map viewport state
│           ├── places.ts                  # Places store
│           ├── tracks.ts                  # Tracks store
│           ├── photos.ts                  # Photos store
│           ├── layers.ts                  # Active layers store
│           └── ui.ts                      # Panel open/close state
│
├── data/
│   ├── tiles/                             # Place .mbtiles files here
│   ├── atlas.db                           # SpatiaLite DB (git-ignored)
│   ├── imports/                           # Drop files here for ingestion
│   │   ├── photos/
│   │   ├── gpx/
│   │   └── geojson/
│   └── thumbnails/                        # Generated photo thumbnails
│
├── martin/
│   └── config.yaml                        # Martin tile server config
│
├── nominatim/
│   └── docker-compose.nominatim.yml       # Nominatim-specific compose
│
└── scripts/
    ├── download_tiles.sh                  # Download MBTiles for a region
    ├── setup_db.sh                        # Initialize SpatiaLite DB
    └── seed_sample_data.sh                # Insert sample data for dev

5. Infrastructure & Docker Compose
5.1 docker-compose.yml (complete spec)

YAML

version: "3.9"

services:

  # ── 1. Go API Backend ─────────────────────────────────────────────
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: atlas_backend
    restart: unless-stopped
    ports:
      - "8090:8090"
    volumes:
      - ./data:/data                 # SpatiaLite DB + imports + thumbnails
    environment:
      - ATLAS_DB_PATH=/data/atlas.db
      - ATLAS_NOMINATIM_URL=http://nominatim:8080
      - ATLAS_OLLAMA_URL=http://host.docker.internal:11434
      - ATLAS_TILE_URL=http://martin:3000
      - ATLAS_PORT=8090
      - ATLAS_ENV=production
    depends_on:
      - nominatim
      - martin
    networks:
      - atlas_net

  # ── 2. Martin Tile Server ─────────────────────────────────────────
  martin:
    image: ghcr.io/maplibre/martin:latest
    container_name: atlas_martin
    restart: unless-stopped
    ports:
      - "3000:3000"
    volumes:
      - ./data/tiles:/tiles:ro
      - ./martin/config.yaml:/config.yaml:ro
    command: ["--config", "/config.yaml"]
    networks:
      - atlas_net

  # ── 3. Nominatim Geocoder ──────────────────────────────────────────
  nominatim:
    image: mediagis/nominatim:5.3
    container_name: atlas_nominatim
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      - PBF_URL=${NOMINATIM_PBF_URL}           # e.g. geofabrik region URL
      - REPLICATION_URL=${NOMINATIM_REPLICATION_URL}
      - NOMINATIM_PASSWORD=nominatim_secret
    volumes:
      - nominatim_data:/var/lib/postgresql/14/main
      - nominatim_flatnode:/nominatim/flatnode
    shm_size: "1gb"
    networks:
      - atlas_net

  # ── 4. Frontend (Vite dev server, swap for nginx in prod) ─────────
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: atlas_frontend
    restart: unless-stopped
    ports:
      - "5173:5173"
    environment:
      - VITE_API_URL=http://localhost:8090
      - VITE_TILE_URL=http://localhost:3000
    networks:
      - atlas_net

volumes:
  nominatim_data:
  nominatim_flatnode:

networks:
  atlas_net:
    driver: bridge

5.2 .env.example

env

# Nominatim OSM Data Source (pick your region from geofabrik.de)
NOMINATIM_PBF_URL=https://download.geofabrik.de/europe/monaco-latest.osm.pbf
NOMINATIM_REPLICATION_URL=https://download.geofabrik.de/europe/monaco-updates/

# Ollama runs on the HOST machine, not in Docker
# Install: https://ollama.com/download
# Pull model: ollama pull mistral

# Optional: OpenAQ v3 API key (free tier available)
OPENAQ_API_KEY=

# App Environment
ATLAS_ENV=development

5.3 Nominatim Hardware Requirements
19
A minimum of 2GB of RAM is required or installation will fail. For a full planet import, 128GB of RAM or more are strongly recommended. For a single-country or city-region import (recommended for personal use), 4–8GB RAM is sufficient.
25
For larger imports (e.g., Europe), `shm-size` needs to be set to at least 1GB or more — half the size of your available RAM is recommended.
5.4 martin/config.yaml
2
Martin can serve vector tiles from MBTile files, PMTile files (both local and over HTTP), and PostGIS databases, and can combine multiple tile sources into one.

YAML

# martin/config.yaml
listen_addresses: "0.0.0.0:3000"

mbtiles:
  sources:
    osm_base:
      path: /tiles/osm.mbtiles
    # Additional MBTiles files auto-detected from /tiles/

sprites:
  - /tiles/sprites

fonts:
  - /tiles/fonts

# CORS for local frontend
http:
  cors:
    allowed_origins:
      - "http://localhost:5173"
      - "http://localhost:8090"

6. Database Layer — SpatiaLite Schema
6.1 Why SpatiaLite
14
SpatiaLite is a spatial extension to SQLite, providing vector geodatabase functionality. It is similar to PostGIS, Oracle Spatial, and SQL Server with spatial extensions, although SQLite/SpatiaLite adopt a simpler personal architecture.
14
The whole SQL engine is directly embedded within the application itself: a complete database simply is an ordinary file which can be freely copied and transferred from one computer/OS to a different one without any special precaution.
14
SpatiaLite is needed for advanced spatial queries and to support multiple map projections.
6.2 Spatial Index — R*Tree
10
SQLite's Spatial Index is based on the R*Tree algorithm. An R*Tree defines a tree-like structure based on rectangles (the R in R*Tree stands exactly for Rectangle).
10
A spatial query defines an arbitrary search frame (also a rectangle); the R*Tree is quickly scanned identifying any overlapping index rectangle, and finally any individual geometry falling within the search frame is identified.
16
Using SpatiaLite you can query your database using complex spatial functions like `ST_Intersection`, `ST_Difference`, `ST_Buffer`, etc.
6.3 Migration Files (full SQL)
001_init_spatialite.sql

SQL

-- Initialize SpatiaLite metadata tables
SELECT InitSpatialMetaData(1);

002_places.sql

SQL

CREATE TABLE IF NOT EXISTS places (
    id            TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),
    name          TEXT NOT NULL,
    description   TEXT,
    category      TEXT NOT NULL DEFAULT 'uncategorized',
    -- rating: 0 (unrated) to 5
    rating        INTEGER NOT NULL DEFAULT 0 CHECK (rating BETWEEN 0 AND 5),
    visit_count   INTEGER NOT NULL DEFAULT 1,
    tags          TEXT,                      -- JSON array string e.g. '["coffee","work"]'
    notes         TEXT,
    -- Data provenance
    source        TEXT NOT NULL DEFAULT 'manual',
                  -- Values: 'manual' | 'exif' | 'gpx' | 'browser' | 'ner' | 'import'
    source_ref    TEXT,                      -- e.g. filename, URL, GPX track ID
    -- Timestamps
    first_visited_at  TEXT,                  -- ISO8601
    last_visited_at   TEXT,                  -- ISO8601
    created_at        TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ','now')),
    updated_at        TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ','now')),
    -- Nominatim resolved data (cached after geocoding)
    osm_id        TEXT,
    osm_type      TEXT,
    display_name  TEXT,
    country_code  TEXT,
    -- Soft delete
    deleted_at    TEXT DEFAULT NULL
);

SELECT AddGeometryColumn('places', 'geom', 4326, 'POINT', 'XY');
SELECT CreateSpatialIndex('places', 'geom');

CREATE INDEX IF NOT EXISTS idx_places_category ON places(category);
CREATE INDEX IF NOT EXISTS idx_places_rating   ON places(rating);
CREATE INDEX IF NOT EXISTS idx_places_source   ON places(source);
CREATE INDEX IF NOT EXISTS idx_places_deleted  ON places(deleted_at);

-- FTS for full-text search over name + description + notes
CREATE VIRTUAL TABLE IF NOT EXISTS places_fts USING fts5(
    id UNINDEXED,
    name,
    description,
    notes,
    tags,
    display_name,
    content='places',
    content_rowid='rowid'
);

CREATE TRIGGER places_fts_insert AFTER INSERT ON places BEGIN
    INSERT INTO places_fts(id, name, description, notes, tags, display_name)
    VALUES (new.id, new.name, new.description, new.notes, new.tags, new.display_name);
END;

CREATE TRIGGER places_fts_update AFTER UPDATE ON places BEGIN
    DELETE FROM places_fts WHERE id = old.id;
    INSERT INTO places_fts(id, name, description, notes, tags, display_name)
    VALUES (new.id, new.name, new.description, new.notes, new.tags, new.display_name);
END;

CREATE TRIGGER places_fts_delete AFTER DELETE ON places BEGIN
    DELETE FROM places_fts WHERE id = old.id;
END;

003_tracks.sql

SQL

CREATE TABLE IF NOT EXISTS tracks (
    id              TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),
    name            TEXT NOT NULL,
    description     TEXT,
    activity_type   TEXT DEFAULT 'unknown',
                    -- Values: 'walk' | 'run' | 'cycle' | 'drive' | 'hike' | 'unknown'
    distance_m      REAL,                      -- total distance in metres
    duration_s      INTEGER,                   -- total duration in seconds
    elevation_gain_m REAL,
    started_at      TEXT,                      -- ISO8601
    ended_at        TEXT,                      -- ISO8601
    source          TEXT NOT NULL DEFAULT 'gpx',
    source_ref      TEXT,                      -- original filename
    created_at      TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ','now')),
    updated_at      TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ','now')),
    deleted_at      TEXT DEFAULT NULL
);

-- Simplified linestring for rendering
SELECT AddGeometryColumn('tracks', 'geom', 4326, 'LINESTRING', 'XY');
SELECT CreateSpatialIndex('tracks', 'geom');

-- Individual timestamped points for timeline + elevation profile
CREATE TABLE IF NOT EXISTS track_points (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    track_id    TEXT NOT NULL REFERENCES tracks(id) ON DELETE CASCADE,
    sequence    INTEGER NOT NULL,
    elevation_m REAL,
    speed_mps   REAL,
    timestamp   TEXT                            -- ISO8601
);

SELECT AddGeometryColumn('track_points', 'geom', 4326, 'POINT', 'XY');
SELECT CreateSpatialIndex('track_points', 'geom');

CREATE INDEX IF NOT EXISTS idx_track_points_track_id ON track_points(track_id);
CREATE INDEX IF NOT EXISTS idx_track_points_sequence ON track_points(track_id, sequence);

004_photos.sql

SQL

CREATE TABLE IF NOT EXISTS geotagged_photos (
    id              TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),
    filename        TEXT NOT NULL,
    original_path   TEXT NOT NULL,
    thumbnail_path  TEXT,
    -- EXIF data
    taken_at        TEXT,                       -- ISO8601 from EXIF DateTimeOriginal
    camera_make     TEXT,
    camera_model    TEXT,
    altitude_m      REAL,
    exif_json       TEXT,                       -- Full EXIF blob as JSON string
    -- Reverse geocoded location
    display_name    TEXT,
    country_code    TEXT,
    -- Linking
    place_id        TEXT REFERENCES places(id) ON DELETE SET NULL,
    track_id        TEXT REFERENCES tracks(id) ON DELETE SET NULL,
    -- Provenance
    source          TEXT NOT NULL DEFAULT 'exif',
    created_at      TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ','now')),
    updated_at      TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ','now')),
    deleted_at      TEXT DEFAULT NULL
);

SELECT AddGeometryColumn('geotagged_photos', 'geom', 4326, 'POINT', 'XY');
SELECT CreateSpatialIndex('geotagged_photos', 'geom');

CREATE INDEX IF NOT EXISTS idx_photos_taken_at  ON geotagged_photos(taken_at);
CREATE INDEX IF NOT EXISTS idx_photos_place_id  ON geotagged_photos(place_id);
CREATE INDEX IF NOT EXISTS idx_photos_deleted   ON geotagged_photos(deleted_at);

005_layers.sql

SQL

CREATE TABLE IF NOT EXISTS layers (
    id              TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),
    name            TEXT NOT NULL,
    description     TEXT,
    layer_type      TEXT NOT NULL,
                    -- Values: 'geojson' | 'wms' | 'openaq' | 'custom'
    source_url      TEXT,                       -- URL or local path
    style_json      TEXT,                       -- MapLibre layer style JSON
    visible         INTEGER NOT NULL DEFAULT 1, -- boolean
    z_order         INTEGER NOT NULL DEFAULT 0,
    created_at      TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ','now')),
    updated_at      TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ','now'))
);

-- For user-uploaded GeoJSON layers: store features in DB
CREATE TABLE IF NOT EXISTS layer_features (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    layer_id        TEXT NOT NULL REFERENCES layers(id) ON DELETE CASCADE,
    properties_json TEXT,
    created_at      TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ','now'))
);

SELECT AddGeometryColumn('layer_features', 'geom', 4326, 'GEOMETRY', 'XY');
SELECT CreateSpatialIndex('layer_features', 'geom');

006_saved_queries.sql

SQL

CREATE TABLE IF NOT EXISTS saved_queries (
    id              TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),
    nl_text         TEXT NOT NULL,              -- Original user NL query
    parsed_intent   TEXT,                       -- JSON: ParsedQuery struct
    query_sql       TEXT,                       -- Compiled SQL (cached)
    result_count    INTEGER,
    last_run_at     TEXT,
    created_at      TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ','now'))
);

007_geocode_cache.sql

SQL

CREATE TABLE IF NOT EXISTS geocode_cache (
    cache_key       TEXT PRIMARY KEY,           -- SHA256 of query or "lat,lon,radius"
    cache_type      TEXT NOT NULL,              -- 'forward' | 'reverse'
    input           TEXT NOT NULL,
    result_json     TEXT NOT NULL,              -- Full Nominatim response JSON
    hit_count       INTEGER NOT NULL DEFAULT 1,
    created_at      TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ','now')),
    expires_at      TEXT                        -- NULL = never expires
);

CREATE INDEX IF NOT EXISTS idx_geocode_cache_type ON geocode_cache(cache_type);

6.4 SRID Convention

All geometries MUST use SRID 4326 (WGS84 lat/lon).
13
An R*Tree spatial index is an ordered hierarchy of overlapping rectangles allowing for quick spatial filtering, but it works only if all rectangles adopt the same identical reference system — all geometries in the same column must absolutely share the same SRID.
6.5 SpatiaLite Loading in Go

Go

// db/db.go
import (
    "database/sql"
    _ "github.com/mattn/go-sqlite3"
)

func Open(path string) (*sql.DB, error) {
    db, err := sql.Open("sqlite3", path+"?_foreign_keys=on&_journal_mode=WAL")
    if err != nil {
        return nil, err
    }
    // Load SpatiaLite extension
    if _, err = db.Exec("SELECT load_extension('mod_spatialite')"); err != nil {
        return nil, fmt.Errorf("load mod_spatialite: %w", err)
    }
    return db, nil
}

The binary must be built with CGO enabled: CGO_ENABLED=1 go build ./...

The mod_spatialite.so (Linux) / mod_spatialite.dylib (macOS) must be present on the host or inside the container. Include it in the backend Dockerfile:

Dockerfile

FROM golang:1.22-bookworm AS builder
RUN apt-get update && apt-get install -y libsqlite3-dev libspatialite-dev gcc
WORKDIR /app
COPY . .
RUN CGO_ENABLED=1 GOOS=linux go build -o atlas-server ./main.go

FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y libspatialite7 libsqlite3-0 && rm -rf /var/lib/apt/lists/*
COPY --from=builder /app/atlas-server /usr/local/bin/atlas-server
EXPOSE 8090
ENTRYPOINT ["atlas-server"]

7. Geocoder Service
7.1 Nominatim Setup
21
The fastest way to set up a free geocoding and reverse geocoding service on your local machine is by installing Nominatim using Docker. Once Nominatim is up and running, a quick geocoding example can check that it works.
18
Run with: `docker run -it -e PBF_URL=https://download.geofabrik.de/europe/monaco-latest.osm.pbf -p 8080:8080 --name nominatim mediagis/nominatim:5.3`

After the import completes (time varies by region),
21
the free geocoding service is operational at http://localhost:8080.
7.2 geocoder/nominatim.go — Client Spec

Go

package geocoder

import (
    "context"
    "encoding/json"
    "fmt"
    "net/http"
    "net/url"
)

type NominatimClient struct {
    BaseURL    string
    HTTPClient *http.Client
    Cache      *GeoCache
}

// NominatimResult mirrors Nominatim v1 /search and /reverse JSON fields
type NominatimResult struct {
    PlaceID     int64   `json:"place_id"`
    OsmType     string  `json:"osm_type"`
    OsmID       int64   `json:"osm_id"`
    Lat         string  `json:"lat"`
    Lon         string  `json:"lon"`
    DisplayName string  `json:"display_name"`
    Category    string  `json:"category"`
    Type        string  `json:"type"`
    Importance  float64 `json:"importance"`
    Address     struct {
        Road        string `json:"road"`
        City        string `json:"city"`
        Town        string `json:"town"`
        Village     string `json:"village"`
        County      string `json:"county"`
        State       string `json:"state"`
        PostCode    string `json:"postcode"`
        Country     string `json:"country"`
        CountryCode string `json:"country_code"`
    } `json:"address"`
}

func (c *NominatimClient) Forward(ctx context.Context, query string, limit int) ([]NominatimResult, error)
func (c *NominatimClient) Reverse(ctx context.Context, lat, lon float64) (*NominatimResult, error)

7.3 geocoder/cache.go — Caching Strategy

    Cache key (forward): SHA256("forward:" + normalised(query))
    Cache key (reverse): SHA256("reverse:" + fmt.Sprintf("%.4f,%.4f", lat, lon)) — 4 decimal places ≈ 11m precision
    TTL: NULL (never expires) for reverse geocoding of static personal data; 30-day TTL for forward queries
    Hit count is incremented on each cache hit; useful for debugging
    Results are stored as raw JSON strings to avoid repeated serialisation

7.4 Geocoder Error Handling
Error Type	Strategy
Nominatim unavailable	Return cached result if exists; else return geocode_failed flag, store as display_name = NULL
Empty result set	Store null result in cache (prevents repeated failed lookups)
Rate limiting (N/A local)	Not applicable for local Nominatim, but add 100ms polite delay between batch calls
Timeout	5-second context timeout per request; log and continue
8. Tile Server — Martin + MBTiles
8.1 Overview
2
Martin is a tile server and a set of tools able to generate vector tiles on the fly from large PostgreSQL databases, and serve tiles from PMTiles and MBTiles files. Martin optimizes for speed and heavy traffic, and is written in Rust.
4
Martin tries to work out of the box with minimal configuration, keeping common setups close to zero-config.
8.2 MBTiles Download Script

Bash

#!/usr/bin/env bash
# scripts/download_tiles.sh
# Usage: ./scripts/download_tiles.sh <region>
# Example: ./scripts/download_tiles.sh europe/monaco

REGION=${1:-"europe/monaco"}
DEST="./data/tiles/osm.mbtiles"

echo "Downloading MBTiles for region: $REGION"
curl -L "https://download.maptiler.com/osm-2017-07-03-v3.6.1-${REGION}.mbtiles" \
     -o "$DEST" \
     --progress-bar

echo "Tiles saved to $DEST"
echo "Start Martin with: docker compose up martin"

    Note: Free MBTiles region extracts are available from OpenMapTiles (maptiler.com) for personal use. Larger regions require a paid download or self-generation with martin-cp.

8.3 Tile Request Flow
4
The Martin server resolves source IDs from its catalog, checks its cache, and if not found, queries the data store, generates the MVT tile, post-processes it, stores it in cache, and returns it to the client.

The MapLibre frontend will call:

text

GET http://localhost:3000/osm_base/{z}/{x}/{y}

8.4 MapLibre Tile Source Config (Frontend)

TypeScript

// src/lib/map/MapWrapper.svelte
const map = new maplibregl.Map({
  container: 'map',
  style: {
    version: 8,
    sources: {
      osm: {
        type: 'vector',
        tiles: [`${import.meta.env.VITE_TILE_URL}/osm_base/{z}/{x}/{y}`],
        minzoom: 0,
        maxzoom: 14,
      }
    },
    layers: [
      // Water, land, roads, buildings — standard OSM style layers
      // Use a MapLibre-compatible OSM style spec (e.g. OSM Bright clone)
    ]
  },
  center: [0, 0],
  zoom: 2
});

9. Backend API — Go HTTP Server
9.1 Router Setup (main.go)

Use net/http with gorilla/mux or the standard library ServeMux (Go 1.22+ pattern-based routing). No heavy frameworks.

Go

func main() {
    cfg := config.Load()
    db  := db.MustOpen(cfg.DBPath)
    gc  := geocoder.New(cfg.NominatimURL, db)
    nlq := nlquery.New(cfg.OllamaURL, db)
    la  := layers.New(cfg.OpenAQKey)

    mux := http.NewServeMux()

    // Health
    mux.HandleFunc("GET /health", handlers.Health)

    // Places
    mux.HandleFunc("GET  /api/v1/places",          handlers.ListPlaces(db))
    mux.HandleFunc("POST /api/v1/places",           handlers.CreatePlace(db, gc))
    mux.HandleFunc("GET  /api/v1/places/{id}",      handlers.GetPlace(db))
    mux.HandleFunc("PUT  /api/v1/places/{id}",      handlers.UpdatePlace(db))
    mux.HandleFunc("DELETE /api/v1/places/{id}",    handlers.DeletePlace(db))

    // Tracks
    mux.HandleFunc("GET  /api/v1/tracks",           handlers.ListTracks(db))
    mux.HandleFunc("POST /api/v1/tracks",           handlers.CreateTrack(db))
    mux.HandleFunc("GET  /api/v1/tracks/{id}",      handlers.GetTrack(db))
    mux.HandleFunc("DELETE /api/v1/tracks/{id}",    handlers.DeleteTrack(db))

    // Photos
    mux.HandleFunc("GET  /api/v1/photos",           handlers.ListPhotos(db))
    mux.HandleFunc("GET  /api/v1/photos/{id}",      handlers.GetPhoto(db))
    mux.HandleFunc("DELETE /api/v1/photos/{id}",    handlers.DeletePhoto(db))

    // Layers
    mux.HandleFunc("GET  /api/v1/layers",           handlers.ListLayers(db, la))
    mux.HandleFunc("POST /api/v1/layers",           handlers.CreateLayer(db))
    mux.HandleFunc("PUT  /api/v1/layers/{id}",      handlers.UpdateLayer(db))
    mux.HandleFunc("DELETE /api/v1/layers/{id}",    handlers.DeleteLayer(db))

    // Search
    mux.HandleFunc("GET  /api/v1/search",           handlers.Search(db))
    mux.HandleFunc("GET  /api/v1/search/spatial",   handlers.SpatialSearch(db))

    // NL Query
    mux.HandleFunc("POST /api/v1/query",            handlers.NLQuery(nlq))
    mux.HandleFunc("GET  /api/v1/query/saved",      handlers.ListSavedQueries(db))

    // Ingest
    mux.HandleFunc("POST /api/v1/ingest/photos",    handlers.IngestPhotos(db, gc))
    mux.HandleFunc("POST /api/v1/ingest/gpx",       handlers.IngestGPX(db, gc))
    mux.HandleFunc("POST /api/v1/ingest/geojson",   handlers.IngestGeoJSON(db))
    mux.HandleFunc("POST /api/v1/ingest/browser",   handlers.IngestBrowser(db, gc))

    handler := middleware.Chain(mux,
        middleware.CORS,
        middleware.Logger,
        middleware.Recover,
    )

    log.Printf("AtlasOS API listening on :%s", cfg.Port)
    log.Fatal(http.ListenAndServe(":"+cfg.Port, handler))
}

9.2 Full REST API Specification
Places
Method	Path	Body / Query Params	Response
GET	/api/v1/places	?bbox=minLon,minLat,maxLon,maxLat &category=coffee &rating_min=3 &tag=work &limit=100 &offset=0	GeoJSON FeatureCollection
POST	/api/v1/places	{ name, lat, lon, category, rating, tags[], notes, first_visited_at }	Place object
GET	/api/v1/places/{id}	—	Place object
PUT	/api/v1/places/{id}	Partial update fields	Place object
DELETE	/api/v1/places/{id}	—	204 No Content
Tracks
Method	Path	Body	Response
GET	/api/v1/tracks	?bbox=... &activity_type=run &after=ISO8601 &before=ISO8601	GeoJSON FeatureCollection
POST	/api/v1/tracks	{ name, activity_type, started_at, geojson_linestring }	Track object
GET	/api/v1/tracks/{id}	—	Track with track_points[]
DELETE	/api/v1/tracks/{id}	—	204 No Content
Photos
Method	Path	Query	Response
GET	/api/v1/photos	?bbox=... &after=ISO8601 &before=ISO8601 &limit=50 &offset=0	GeoJSON FeatureCollection
GET	/api/v1/photos/{id}	—	Photo object
DELETE	/api/v1/photos/{id}	—	204 No Content
Search
Method	Path	Query	Response
GET	/api/v1/search	?q=coffee+shop	Combined { places, tracks, photos }
GET	/api/v1/search/spatial	?lat=48.85&lon=2.35&radius_m=500&types=places,photos	GeoJSON FeatureCollection
NL Query
Method	Path	Body	Response
POST	/api/v1/query	{ "text": "Find coffee shops I rated 4+ stars near the Eiffel Tower" }	{ "sql": "...", "results": GeoJSON, "intent": ParsedQuery, "saved_id": "..." }
GET	/api/v1/query/saved	—	SavedQuery[]
Ingest
Method	Path	Body	Response
POST	/api/v1/ingest/photos	multipart/form-data with photos[] files	{ imported: N, failed: M, errors: [] }
POST	/api/v1/ingest/gpx	multipart/form-data with gpx file	{ track_id, points_imported }
POST	/api/v1/ingest/geojson	{ layer_name, geojson: FeatureCollection }	{ layer_id, features_imported }
POST	/api/v1/ingest/browser	{ history: [{ url, title, visited_at }] }	{ locations_extracted, places_created }
9.3 Standard Response Envelope

All non-GeoJSON API responses use this envelope:

JSON

{
  "data": { ... },
  "error": null,
  "meta": {
    "total": 42,
    "limit": 20,
    "offset": 0,
    "took_ms": 12
  }
}

Error response:

JSON

{
  "data": null,
  "error": {
    "code": "PLACE_NOT_FOUND",
    "message": "Place with id abc123 not found",
    "details": {}
  },
  "meta": {}
}

9.4 Common Spatial Query Pattern (Go)

Go

// handlers/places.go — spatial bbox query example
func queryPlacesByBBOX(db *sql.DB, minLon, minLat, maxLon, maxLat float64) ([]models.Place, error) {
    sql := `
        SELECT p.id, p.name, p.category, p.rating, p.tags, p.notes,
               AsGeoJSON(p.geom) as geom_json
        FROM places p
        WHERE p.deleted_at IS NULL
          AND p.rowid IN (
              SELECT rowid FROM SpatialIndex
              WHERE f_table_name = 'places'
                AND search_frame = BuildMBR(?, ?, ?, ?)
          )
        ORDER BY p.name ASC
    `
    rows, err := db.Query(sql, minLon, minLat, maxLon, maxLat)
    // ... scan rows into []models.Place
}

10. Data Ingestion Layer
10.1 EXIF Photo Ingestion (ingestors/exif.go)

Library: github.com/rwcarlsen/goexif/exif

Algorithm:

text

For each image file in upload:
  1. Open file, decode EXIF
  2. Extract: LatLng, DateTime (DateTimeOriginal preferred > DateTime fallback)
  3. If no GPS data → mark as non-geotagged, skip spatial insert
  4. Normalise datetime to UTC ISO8601
  5. Generate thumbnail (max 400px wide, JPEG, 80% quality) → save to /data/thumbnails/{id}.jpg
  6. Check cache_key = SHA256("reverse:" + "%.4f,%.4f") for existing geocode
  7. If not cached → call Nominatim Reverse(lat, lon) → cache result
  8. Deduplication: check existing photos WHERE original_path = ? OR (taken_at = ? AND ST_Distance(geom, MakePoint(lon,lat,4326)) < 5)
  9. If duplicate → skip, log
  10. INSERT into geotagged_photos with full geometry and EXIF JSON blob
  11. Batch commit every 100 records

EXIF Fields to Extract:
EXIF Field	DB Column
GPS.LatLng	geom
DateTime.DateTimeOriginal	taken_at
IFD.Make	camera_make
IFD.Model	camera_model
GPS.Altitude	altitude_m
All fields	exif_json (serialised)
10.2 GPX Track Ingestion (ingestors/gpx.go)

Library: github.com/tkrajina/gpxgo/gpx

Algorithm:

text

1. Parse GPX file → get Track → Segments → Points
2. For each track:
   a. Name = gpx.Name or filename stem
   b. Compute: total distance (Haversine sum), duration (last.ts - first.ts), elevation gain
   c. Build LINESTRING from all trkpt elements in order
   d. INSERT into tracks
3. For each trkpt:
   a. INSERT into track_points (sequence, elevation_m, speed_mps, timestamp, geom)
4. Reverse geocode start point → set display_name for track
5. Deduplication: check for existing track WHERE source_ref = filename AND started_at = ?

GPX to LINESTRING conversion:

Go

coords := make([]string, 0, len(points))
for _, pt := range points {
    coords = append(coords, fmt.Sprintf("%f %f", pt.Longitude, pt.Latitude))
}
wkt := fmt.Sprintf("LINESTRING(%s)", strings.Join(coords, ", "))
geomSQL := fmt.Sprintf("GeomFromText('%s', 4326)", wkt)

10.3 GeoJSON Import (ingestors/geojson.go)

text

1. Parse GeoJSON FeatureCollection
2. Validate: each feature must have geometry + type
3. CREATE layer record with name = provided layer_name
4. For each feature:
   a. Extract geometry → WKT via GeomFromGeoJSON()
   b. Serialize properties → properties_json
   c. INSERT into layer_features
5. Return layer_id + count

10.4 Browser History Geo-Extraction (ingestors/browser_history.go)

Supported inputs:

    Chrome: History SQLite file (copy, never open the live file)
    Firefox: places.sqlite (copy)
    Generic: JSON export [{ "url": "...", "title": "...", "visited_at": "..." }]

Algorithm:

text

1. Parse history entries
2. For each entry:
   a. Skip: localhost, 192.168.*, 10.*, internal, private browsing artifacts
   b. Extract domain → attempt forward geocode ONLY IF domain is a known maps/travel domain
      - google.com/maps → parse q= param → extract place query
      - maps.apple.com → parse q= param
      - airbnb.com, booking.com → extract city from title heuristics
      - tripadvisor.com → extract city from URL path
   c. For map domains: call forward geocode on extracted query
   d. For other entries: apply lightweight NER (see 10.5) on title field
   e. If geocode succeeds + confidence > threshold:
      - Check dedup: existing place within 100m with same source
      - INSERT into places with source='browser', source_ref=url
3. Return count of extracted locations

10.5 Text NER Geo-Extraction (ingestors/text_ner.go)

Strategy: Use Ollama for extraction (same local LLM as NL query engine).

Prompt template:

text

You are a geographic entity extractor.
Given the following text, extract all place names (cities, countries, streets, landmarks, neighborhoods, POIs).
Return ONLY a JSON array of strings. No explanation. No markdown.
Examples: ["Paris", "Eiffel Tower", "Rue de Rivoli", "Tokyo", "Brooklyn Bridge"]
Text: {{ .text }}

Pipeline:

text

1. Chunk text into ≤2000 token segments
2. For each chunk → call Ollama API
3. Parse JSON array from response
4. For each place name:
   a. Forward geocode via Nominatim (cached)
   b. If result confidence > 0.3 → candidate location
   c. Dedup by normalised name + country_code
5. Return candidate locations for user confirmation (not auto-inserted)

    Design decision: Text NER results go through a user confirmation step before INSERT. Browser history results with high-confidence geocodes (importance > 0.5) auto-insert.

10.6 Ingestion Deduplication Rules
Source pair	Dedup Rule
EXIF vs EXIF	original_path exact match OR taken_at ± 2s + distance < 5m
GPX vs GPX	source_ref (filename) exact match OR started_at exact match + distance of start < 50m
Browser vs Browser	source_ref (URL) exact match
Manual vs Any	Never auto-dedupe manual entries
Any vs Any (spatial)	Warn if inserting place within 10m of existing place with same category
11. Natural Language Query Engine
11.1 Ollama Integration

Ollama runs on the host machine (not in Docker) to have access to GPU if available. The backend calls it via HTTP.

Model recommendation: mistral or llama3 (both available via ollama pull)

Ollama API call:

Go

// nlquery/parser.go
type OllamaRequest struct {
    Model  string `json:"model"`
    Prompt string `json:"prompt"`
    Format string `json:"format"` // "json"
    Stream bool   `json:"stream"` // false
}

type OllamaResponse struct {
    Response string `json:"response"`
}

func (p *Parser) Parse(ctx context.Context, nlText string) (*ParsedQuery, error) {
    prompt := buildParsePrompt(nlText)
    body, _ := json.Marshal(OllamaRequest{
        Model:  p.model,
        Prompt: prompt,
        Format: "json",
        Stream: false,
    })
    resp, err := p.client.Post(p.baseURL+"/api/generate", "application/json", bytes.NewReader(body))
    // ... parse response into ParsedQuery
}

11.2 ParsedQuery Type (nlquery/types.go)

Go

type Intent string

const (
    IntentFind    Intent = "find"
    IntentShow    Intent = "show"
    IntentAnalyze Intent = "analyze"
    IntentCompare Intent = "compare"
    IntentRoute   Intent = "route"
)

type SubjectType string

const (
    SubjectPlaces SubjectType = "places"
    SubjectPhotos SubjectType = "photos"
    SubjectTracks SubjectType = "tracks"
    SubjectAll    SubjectType = "all"
)

type SpatialFilter struct {
    Type      string    `json:"type"`       // "near" | "within_bbox" | "along_track"
    PlaceName string    `json:"place_name"` // "Eiffel Tower", "my home"
    RadiusM   float64   `json:"radius_m"`
    Lat       float64   `json:"lat"`
    Lon       float64   `json:"lon"`
}

type TemporalFilter struct {
    After  string `json:"after"`   // ISO8601 or relative "2023-01-01"
    Before string `json:"before"`
    Year   int    `json:"year"`
    Month  int    `json:"month"`
}

type ParsedQuery struct {
    Intent    Intent        `json:"intent"`
    Subject   SubjectType   `json:"subject"`
    Spatial   *SpatialFilter `json:"spatial,omitempty"`
    Temporal  *TemporalFilter `json:"temporal,omitempty"`
    Filters   map[string]any `json:"filters,omitempty"`
    // e.g. {"category": "coffee", "rating_min": 4, "tag": "work"}
    Limit     int           `json:"limit"`
    Visualize string        `json:"visualize"` // "pins" | "heatmap" | "line" | "cluster"
    RawText   string        `json:"raw_text"`
}

11.3 LLM Prompt Template

text

You are a geospatial query parser. Convert the user's natural language query into structured JSON.

Available intents: find, show, analyze, compare, route
Available subjects: places, photos, tracks, all
Available visualizations: pins, heatmap, line, cluster

Rules:
- "my home", "home", "my place" → place_name = "home" (will be resolved from saved places)
- "near", "close to", "around" → spatial.type = "near"
- "in [year]" → temporal.year = [year]
- "last [month]" → compute temporal.after and temporal.before relative to today
- rating_min is inclusive
- Default limit = 50 unless user specifies

Respond ONLY with valid JSON matching this schema:
{
  "intent": "find",
  "subject": "places",
  "spatial": { "type": "near", "place_name": "Eiffel Tower", "radius_m": 500 },
  "temporal": { "year": 2023 },
  "filters": { "category": "coffee", "rating_min": 4 },
  "limit": 50,
  "visualize": "pins"
}

User query: {{ .query }}

11.4 Query Builder (nlquery/query_builder.go)

The query builder is a deterministic function (no LLM involvement) that maps a ParsedQuery to SQL.

Go

func Build(pq *ParsedQuery, db *sql.DB, gc *geocoder.NominatimClient) (string, []any, error) {
    switch pq.Subject {
    case SubjectPlaces:
        return buildPlacesQuery(pq, db, gc)
    case SubjectPhotos:
        return buildPhotosQuery(pq, db, gc)
    case SubjectTracks:
        return buildTracksQuery(pq, db, gc)
    case SubjectAll:
        return buildUnionQuery(pq, db, gc)
    }
}

func buildPlacesQuery(pq *ParsedQuery, db *sql.DB, gc *geocoder.NominatimClient) (string, []any, error) {
    var clauses []string
    var args []any

    // Base
    q := `SELECT id, name, category, rating, tags, notes, AsGeoJSON(geom) as geom_json FROM places WHERE deleted_at IS NULL`

    // Spatial filter
    if pq.Spatial != nil {
        lat, lon, err := resolveSpatialReference(pq.Spatial.PlaceName, db, gc)
        if err != nil { return "", nil, err }
        clauses = append(clauses, `AND rowid IN (
            SELECT rowid FROM SpatialIndex WHERE f_table_name = 'places'
            AND search_frame = BuildCircleMBR(?, ?, ?)
        ) AND ST_Distance(geom, MakePoint(?, ?, 4326)) <= ?`)
        args = append(args, lon, lat, pq.Spatial.RadiusM, lon, lat, pq.Spatial.RadiusM)
    }

    // Temporal filter
    if pq.Temporal != nil {
        if pq.Temporal.Year != 0 {
            clauses = append(clauses, "AND strftime('%Y', first_visited_at) = ?")
            args = append(args, fmt.Sprintf("%d", pq.Temporal.Year))
        }
        if pq.Temporal.After != "" {
            clauses = append(clauses, "AND first_visited_at >= ?")
            args = append(args, pq.Temporal.After)
        }
        if pq.Temporal.Before != "" {
            clauses = append(clauses, "AND first_visited_at <= ?")
            args = append(args, pq.Temporal.Before)
        }
    }

    // Attribute filters
    if cat, ok := pq.Filters["category"]; ok {
        clauses = append(clauses, "AND category = ?")
        args = append(args, cat)
    }
    if rMin, ok := pq.Filters["rating_min"]; ok {
        clauses = append(clauses, "AND rating >= ?")
        args = append(args, rMin)
    }
    if tag, ok := pq.Filters["tag"]; ok {
        clauses = append(clauses, "AND tags LIKE ?")
        args = append(args, fmt.Sprintf(`%%%s%%`, tag))
    }

    // Limit
    limit := 50
    if pq.Limit > 0 { limit = pq.Limit }
    q = q + " " + strings.Join(clauses, " ") + fmt.Sprintf(" LIMIT %d", limit)

    return q, args, nil
}

11.5 resolveSpatialReference — Alias Resolution

Go

// Special aliases → look up in places DB first
var spatialAliases = map[string]string{
    "home":     "home",
    "my home":  "home",
    "work":     "work",
    "office":   "work",
}

func resolveSpatialReference(placeName string, db *sql.DB, gc *geocoder.NominatimClient) (lat, lon float64, err error) {
    // 1. Check saved place aliases
    if alias, ok := spatialAliases[strings.ToLower(placeName)]; ok {
        // SELECT lat/lon WHERE tags LIKE '%"home"%'
        return lookupSavedPlace(db, alias)
    }
    // 2. Check local places DB by name
    if place, err := lookupPlaceByName(db, placeName); err == nil {
        return place.Lat, place.Lon, nil
    }
    // 3. Forward geocode via Nominatim
    results, err := gc.Forward(context.Background(), placeName, 1)
    if err != nil || len(results) == 0 {
        return 0, 0, fmt.Errorf("cannot resolve location: %s", placeName)
    }
    lat, _ = strconv.ParseFloat(results[0].Lat, 64)
    lon, _ = strconv.ParseFloat(results[0].Lon, 64)
    return lat, lon, nil
}

12. Layer Engine
12.1 Layer Types
Type	Source	Rendering
places	SpatiaLite places table	Pins / clusters via MapLibre
photos	SpatiaLite geotagged_photos	Thumbnail markers / clusters
tracks	SpatiaLite tracks	LineString layers
geojson	User-uploaded or layer_features table	MapLibre GeoJSON source
openaq	OpenAQ v3 API (online only)	Circle markers with colour scale
heatmap	Derived from places / photos density	MapLibre heatmap layer
12.2 OpenAQ v3 Integration (layers/openaq.go)

    Important: OpenAQ v1 and v2 endpoints were retired on January 31, 2025. Use v3 only.

Base URL: https://api.openaq.org/v3

Relevant endpoints:

    GET /v3/locations?bbox={minLon},{minLat},{maxLon},{maxLat}&limit=100 — get monitoring stations in current map view
    GET /v3/sensors/{sensor_id}/measurements?date_from=...&date_to=...&limit=1 — latest reading for a sensor

Layer update strategy:

    OpenAQ data is fetched on-demand when the openaq layer is toggled on
    Fetched data is cached in-memory for 15 minutes (map viewport-keyed)
    No OpenAQ data is stored persistently (it's a live enrichment layer, not personal data)
    If OPENAQ_API_KEY is not set → layer is disabled with a UI tooltip explaining why

Response → MapLibre GeoJSON transformation:

Go

type OpenAQFeature struct {
    Type     string      `json:"type"` // "Feature"
    Geometry struct {
        Type        string    `json:"type"` // "Point"
        Coordinates [2]float64 `json:"coordinates"` // [lon, lat]
    } `json:"geometry"`
    Properties struct {
        LocationID int     `json:"location_id"`
        Name       string  `json:"name"`
        Parameter  string  `json:"parameter"`  // "pm25", "no2", etc.
        Value      float64 `json:"value"`
        Unit       string  `json:"unit"`
        LastUpdated string `json:"last_updated"`
        AQIColor   string  `json:"aqi_color"`   // computed: green/yellow/orange/red
    } `json:"properties"`
}

13. Frontend — Svelte + MapLibre GL JS
13.1 Svelte App Architecture

text

App.svelte
├── MapWrapper.svelte          (full-screen base map)
│   ├── PlaceMarker.svelte     (per-place popup + pin)
│   ├── TrackLayer.svelte      (linestring rendering)
│   ├── PhotoCluster.svelte    (supercluster.js photo clustering)
│   └── HeatmapLayer.svelte
├── SearchBar.svelte           (top bar: text + NL input)
├── LayerControls.svelte       (left sidebar: layer toggles)
├── PlaceDetail.svelte         (right panel: selected place)
├── PhotoTimeline.svelte       (bottom strip: chronological photos)
└── FilterPanel.svelte         (date range, category, rating sliders)

13.2 MapLibre GL JS Integration

TypeScript

// src/lib/map/MapWrapper.svelte
import maplibregl from 'maplibre-gl';
import 'maplibre-gl/dist/maplibre-gl.css';
import { onMount, onDestroy } from 'svelte';
import { mapStore } from '../../stores/map';

let mapContainer: HTMLDivElement;
let map: maplibregl.Map;

onMount(() => {
    map = new maplibregl.Map({
        container: mapContainer,
        style: buildStyle(),       // local OSM style
        center: [0, 51.5],
        zoom: 10,
        attributionControl: true,
    });

    map.on('load', () => {
        addPersonalLayers(map);    // places, tracks, photos
        mapStore.set({ map, loaded: true });
    });

    map.on('moveend', () => {
        const bounds = map.getBounds();
        loadVisibleData(bounds);   // fetch from API on viewport change
    });
});

onDestroy(() => map?.remove());

13.3 Place Markers — Popup Spec

Each place renders as a coloured circle marker. On click, a popup appears with:

HTML

<!-- PlaceMarker popup HTML template -->
<div class="place-popup">
  <div class="place-popup__header">
    <span class="place-popup__category-badge">{category}</span>
    <span class="place-popup__rating">{'★'.repeat(rating)}</span>
  </div>
  <h3 class="place-popup__name">{name}</h3>
  <p class="place-popup__address">{display_name}</p>
  <p class="place-popup__notes">{notes}</p>
  <div class="place-popup__meta">
    <span>Visited {visit_count}×</span>
    <span>Last: {last_visited_at | dateFormat}</span>
  </div>
  <div class="place-popup__actions">
    <button on:click={openDetail}>View Detail</button>
    <button on:click={editPlace}>Edit</button>
  </div>
</div>

13.4 Category → Colour Mapping

TypeScript

// src/lib/map/categoryColors.ts
export const CATEGORY_COLORS: Record<string, string> = {
    coffee:      '#6F4E37',
    restaurant:  '#E74C3C',
    work:        '#3498DB',
    home:        '#2ECC71',
    hotel:       '#9B59B6',
    landmark:    '#F39C12',
    park:        '#27AE60',
    shopping:    '#E67E22',
    transport:   '#1ABC9C',
    health:      '#EC407A',
    uncategorized: '#95A5A6',
};

13.5 Photo Clustering

Use supercluster npm package for client-side photo clustering:

TypeScript

// src/lib/map/PhotoCluster.svelte
import Supercluster from 'supercluster';

const cluster = new Supercluster({ radius: 60, maxZoom: 16 });
cluster.load(photos.map(p => ({
    type: 'Feature',
    geometry: { type: 'Point', coordinates: [p.lon, p.lat] },
    properties: { id: p.id, thumbnail: p.thumbnail_path }
})));

// On zoom/move: get clusters for viewport
const zoom = Math.floor(map.getZoom());
const bbox = map.getBounds().toArray().flat() as [number,number,number,number];
const clusters = cluster.getClusters(bbox, zoom);

13.6 NL Query UI (SearchBar.svelte)

svelte

<script lang="ts">
    import { postNLQuery } from '../api/nlquery';
    import { queryResultStore } from '../../stores/query';

    let input = '';
    let loading = false;
    let error = '';

    const EXAMPLE_QUERIES = [
        "Find coffee shops I rated 4 stars or higher",
        "Show photos from my trip to Japan in 2023",
        "Where did I walk the most in 2024?",
        "Find places near my home I visited last winter",
    ];

    async function submit() {
        if (!input.trim()) return;
        loading = true; error = '';
        try {
            const result = await postNLQuery(input);
            queryResultStore.set(result);
        } catch (e) {
            error = e.message;
        } finally {
            loading = false;
        }
    }
</script>

<div class="search-bar">
    <input
        type="text"
        bind:value={input}
        placeholder="Ask your atlas anything... e.g. 'Find coffee shops near home'"
        on:keydown={e => e.key === 'Enter' && submit()}
    />
    <button on:click={submit} disabled={loading}>
        {loading ? '⏳' : '🔍'}
    </button>
    {#if error}<span class="error">{error}</span>{/if}
    <div class="example-queries">
        {#each EXAMPLE_QUERIES as q}
            <button class="chip" on:click={() => { input = q; submit(); }}>{q}</button>
        {/each}
    </div>
</div>

13.7 PhotoTimeline (PhotoTimeline.svelte)

A horizontally scrollable strip at the bottom of the map showing photos sorted by taken_at:

    Each photo shows a 80px × 80px thumbnail
    On click → fly map to photo location + highlight pin
    Filtered by active temporal filter (date range picker)
    Lazy loads as user scrolls (IntersectionObserver based)

14. State Management & Client Data Flow
14.1 Svelte Stores

TypeScript

// stores/map.ts
import { writable } from 'svelte/store';
export const mapStore = writable<{ map: maplibregl.Map | null, loaded: boolean }>({
    map: null, loaded: false
});
export const viewportStore = writable<{ bounds: LngLatBounds | null, zoom: number }>({
    bounds: null, zoom: 2
});

// stores/places.ts
export const placesStore  = writable<Place[]>([]);
export const selectedPlace = writable<Place | null>(null);

// stores/ui.ts
export const panelOpen    = writable<'place' | 'filter' | 'ingest' | null>(null);
export const activeFilter = writable<FilterState>({ categories: [], ratingMin: 0, dateRange: null });

14.2 Data Loading Pattern

text

Map 'moveend' event
        │
        ▼
Extract current bbox from map.getBounds()
        │
        ├──→ GET /api/v1/places?bbox=...      → update placesStore
        ├──→ GET /api/v1/photos?bbox=...      → update photosStore
        └──→ GET /api/v1/tracks?bbox=...      → update tracksStore

Data is replaced (not accumulated) per viewport change to keep memory bounded. The store only holds what's visible in the current bbox + 20% buffer.
14.3 NL Query Result Rendering

text

POST /api/v1/query
        │
        ▼
{ results: GeoJSON, intent: ParsedQuery, visualize: "pins" }
        │
        ├── if visualize == "pins"    → add "query-results" source + layer to MapLibre
        ├── if visualize == "heatmap" → add heatmap layer
        ├── if visualize == "line"    → add line layer (for tracks result)
        └── if visualize == "cluster" → add cluster layer
        │
        ▼
Fly map to fit GeoJSON bounds
Show result count badge in SearchBar
Store result in savedQueries

15. Privacy, Security & Network Boundary
15.1 Network Isolation Rules

These rules are enforced in the backend config and Docker network:
Service	Allowed outbound	Blocked outbound
backend	nominatim:8080 (internal), host.docker.internal:11434 (Ollama)	All public internet
martin	None	All
nominatim	Geofabrik (during initial import only)	All after import
frontend	localhost:8090 (API), localhost:3000 (tiles)	All public internet
15.2 OpenAQ Exception

OpenAQ is the only external API that makes outbound calls during runtime. It is:

    Opt-in only (requires OPENAQ_API_KEY set AND user to toggle the layer on)
    Called with only bounding box coords (no personal data)
    Never called during NL queries or ingestion

15.3 Database Security

    SpatiaLite file is stored at /data/atlas.db — bind-mount volume, not inside container
    No authentication on API in v1 (single-user, localhost only)
    WAL journal mode enabled for crash safety
    Recommended: encrypt the /data/ directory using OS-level disk encryption (FileVault / LUKS)

15.4 Ingest File Handling

    Uploaded files are written to /data/imports/ (temp), processed, then deleted
    Thumbnails are stored at /data/thumbnails/{id}.jpg
    Original photo files are not copied into the atlas — only metadata + path reference
    Browser history ingestion: the Chrome/Firefox SQLite file is copied to a temp path, read, then the copy is deleted — the original is never modified

16. Error Handling & Observability
16.1 Backend Logging

Use structured JSON logging with log/slog (Go 1.21+):

Go

slog.Info("ingestion complete",
    "source", "exif",
    "imported", 142,
    "failed", 3,
    "duration_ms", elapsed.Milliseconds(),
)

Log levels: DEBUG (dev), INFO (prod default), WARN, ERROR
16.2 Error Codes Reference
Code	HTTP	Meaning
PLACE_NOT_FOUND	404	Place ID does not exist
GEOCODE_FAILED	200*	Geocoding returned no result (*not a fatal error)
INGEST_PARSE_ERROR	400	Could not parse uploaded file
NL_PARSE_ERROR	422	Ollama returned invalid JSON or timed out
QUERY_BUILD_ERROR	422	ParsedQuery could not be translated to SQL
SPATIAL_INDEX_ERROR	500	SpatiaLite spatial index failure
NOMINATIM_UNAVAILABLE	503	Nominatim container unreachable
OLLAMA_UNAVAILABLE	503	Ollama host unreachable
16.3 Ingestion Progress Reporting

For long-running ingestions (e.g., 1000+ photos), use Server-Sent Events (SSE):

text

GET /api/v1/ingest/photos/progress/{job_id}

data: {"job_id":"abc","total":1000,"processed":247,"failed":3,"status":"running"}
data: {"job_id":"abc","total":1000,"processed":1000,"failed":5,"status":"complete"}

Frontend subscribes with EventSource and updates a progress bar in the IngestWizard modal.
16.4 Health Check

text

GET /health

{
  "status": "ok",
  "components": {
    "database":   { "status": "ok", "places": 342, "tracks": 18, "photos": 1204 },
    "nominatim":  { "status": "ok",  "url": "http://nominatim:8080" },
    "ollama":     { "status": "ok",  "model": "mistral" },
    "tiles":      { "status": "ok",  "sources": ["osm_base"] }
  }
}

17. Testing Strategy
17.1 Backend Unit Tests
Package	What to test
ingestors/exif	EXIF extraction from known test images (with + without GPS)
ingestors/gpx	GPX parsing, distance/duration calculation, WKT generation
geocoder/cache	Cache hit/miss, key generation, expiry logic
nlquery/parser	Mock Ollama → verify ParsedQuery struct populated correctly
nlquery/query_builder	Given ParsedQuery inputs → verify correct SQL string output
db/migrate	Migrations run idempotently; all tables + spatial indexes created
17.2 Backend Integration Tests

    Stand up in-memory SpatiaLite DB (:memory:?_loc=auto + mod_spatialite)
    Test full POST /api/v1/places → GET /api/v1/places?bbox=... round-trip
    Test spatial radius query returns correct results
    Test FTS search returns correct results

17.3 Frontend Unit Tests

Use Vitest + @testing-library/svelte:

    SearchBar: typing + Enter fires API call mock
    PlaceDetail: renders name, category, rating, notes from props
    FilterPanel: updating filters emits correct filter state
    nlquery.ts: API client correctly serializes request + parses response

17.4 E2E Tests

Use Playwright:

    Open app → map loads with tiles
    Add a place by clicking map → verify pin appears
    Ingest a test GPX file → verify track appears
    Type NL query → verify results appear on map
    Toggle OpenAQ layer → verify markers appear (mock API)

18. Build, Run & Deployment
18.1 Makefile

Makefile

.PHONY: dev build test lint clean setup download-tiles

# Initial setup
setup:
	cp .env.example .env
	mkdir -p data/tiles data/imports/photos data/imports/gpx data/imports/geojson data/thumbnails
	docker compose pull
	@echo "Edit .env to set NOMINATIM_PBF_URL, then run: make import-nominatim"

# Download tiles for a region
download-tiles:
	./scripts/download_tiles.sh $(REGION)

# Import Nominatim data (first run only, takes minutes to hours)
import-nominatim:
	docker compose up -d nominatim
	@echo "Nominatim is importing OSM data. Check logs: docker compose logs -f nominatim"

# Start all services
dev:
	docker compose up --build

# Start without rebuilding
start:
	docker compose up

# Run backend tests
test-backend:
	cd backend && CGO_ENABLED=1 go test ./...

# Run frontend tests
test-frontend:
	cd frontend && npm run test

# Lint
lint:
	cd backend && golangci-lint run ./...
	cd frontend && npm run lint

# Build production images
build:
	docker compose build

# Stop all services
stop:
	docker compose down

# Clean data (DESTRUCTIVE)
clean-data:
	@read -p "Delete all atlas data? [y/N] " yn; [ "$$yn" = "y" ] && rm -rf data/atlas.db data/thumbnails/* data/imports/*

18.2 First-Run Checklist

text

□ 1. Clone repo
□ 2. Run: make setup
□ 3. Edit .env: set NOMINATIM_PBF_URL to your region
□ 4. Run: make download-tiles REGION=europe/monaco
□ 5. Run: make import-nominatim (wait for import to complete)
□ 6. Install Ollama on host: https://ollama.com/download
□ 7. Pull LLM: ollama pull mistral
□ 8. Run: make dev
□ 9. Open: http://localhost:5173

18.3 Backend Dockerfile

Dockerfile

FROM golang:1.22-bookworm AS builder
RUN apt-get update && apt-get install -y \
    libsqlite3-dev libspatialite-dev gcc libgeos-dev libproj-dev \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=1 GOOS=linux go build -o atlas-server .

FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y \
    libspatialite7 libsqlite3-0 libgeos-c1v5 libproj25 \
    && rm -rf /var/lib/apt/lists/*
COPY --from=builder /app/atlas-server /usr/local/bin/atlas-server
EXPOSE 8090
ENTRYPOINT ["atlas-server"]

18.4 Frontend Dockerfile

Dockerfile

FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80

19. Phased Build Plan
Phase 1 — Core Atlas (Weeks 1–3)

Goal: A working map with a local base tile layer, ability to manually add/edit/delete places, and the full SpatiaLite schema initialized.
Task	Owner file(s)	Done when
Initialize repo + Makefile + docker-compose	Root	make dev starts without errors
SpatiaLite DB + all migrations	db/migrate.go + migrations/*.sql	All 7 migrations apply cleanly
Martin tile server + MBTiles download	martin/config.yaml + script	Tiles served at localhost:3000
MapLibre GL JS renders base map	MapWrapper.svelte	Map visible in browser
Places CRUD API (all 5 endpoints)	handlers/places.go	All endpoints return correct JSON
Place pin rendering on map	PlaceMarker.svelte	Pins appear for manually added places
Place detail panel	PlaceDetail.svelte	Click pin → panel opens with metadata
Add/edit place modal	AddPlace.svelte, EditPlace.svelte	Can add and edit places via UI
Spatial bbox query + FTS search	handlers/search.go	Search bar returns relevant results
Health check endpoint	handlers/health.go	/health returns all-green
Phase 2 — Data Ingestion (Weeks 4–6)

Goal: Import photos via EXIF, GPX tracks, and basic GeoJSON layers.
Task	Owner file(s)	Done when
Nominatim Docker + Go client	geocoder/nominatim.go	/search?q=paris returns results
Geocode cache	geocoder/cache.go	2nd call for same query hits cache
Reverse geocoding on photo import	geocoder/reverse.go	Imported photos have display_name
EXIF photo ingestion	ingestors/exif.go	Upload 10 photos → pins appear on map
Thumbnail generation	ingestors/exif.go	Thumbnails saved + served
Photo clusters on map	PhotoCluster.svelte	Cluster dots visible, expand on zoom
PhotoTimeline strip	PhotoTimeline.svelte	Bottom strip shows imported photos
GPX track ingestion	ingestors/gpx.go	Upload .gpx → track line on map
Track detail panel	handlers/tracks.go	Click track → metadata panel
GeoJSON layer import	ingestors/geojson.go	Upload GeoJSON → custom layer visible
Layer toggle sidebar	LayerControls.svelte	Toggle on/off any layer
Ingestion wizard UI	IngestWizard.svelte	Drag-drop + progress bar works
SSE progress reporting	handlers/ingest.go	Progress bar updates during import
Phase 3 — Natural Language Query (Weeks 7–9)

Goal: Users can ask questions in plain English and see results on the map.
Task	Owner file(s)	Done when
Ollama integration + parse prompt	nlquery/parser.go	Raw NL → valid ParsedQuery JSON
Spatial alias resolution	nlquery/query_builder.go	"near home" resolves to saved place
Query builder (places)	nlquery/query_builder.go	Places query returns correct SQL
Query builder (photos)	nlquery/query_builder.go	Photo temporal + spatial queries work
Query builder (tracks)	nlquery/query_builder.go	Track queries work
Query executor + GeoJSON output	nlquery/executor.go	Results rendered on map
SavedQueries DB + endpoint	db/migrations/006_saved_queries.sql	Queries are saved + retrievable
NL query UI	SearchBar.svelte	User can type + see results
Result visualisation routing	MapWrapper.svelte	Pins / heatmap / line per intent
Example query chips	SearchBar.svelte	Example chips in UI work
Fallback for Ollama unavailable	nlquery/parser.go	UI shows clear error, no crash
Phase 4 — Layers & Analysis (Weeks 10–11)

Goal: Add enrichment layers and basic spatial analytics.
Task	Owner file(s)	Done when
Browser history ingestion	ingestors/browser_history.go	Chrome export → locations created
Text NER extractor	ingestors/text_ner.go	Paste text → extracted locations shown
NER confirmation UI	IngestWizard.svelte	User confirms before insert
OpenAQ v3 adapter	layers/openaq.go	Toggle layer → AQ markers appear
Heatmap layer	HeatmapLayer.svelte	Heatmap of places density
FilterPanel — date range	FilterPanel.svelte	Filter by date range works
FilterPanel — category + rating	FilterPanel.svelte	Filter by category and rating
Tags management	handlers/places.go	Add/remove tags on place
Phase 5 — Polish & PWA (Weeks 12–13)

Goal: App is stable, performant, tested, and installable as a PWA.
Task	Done when
PWA manifest + service worker	App installable, works offline
Responsive mobile layout	Usable on phone browser
Full backend unit test coverage	go test ./... passes
Frontend Vitest tests	npm run test passes
Playwright E2E suite	Core user flows automated
README.md with setup guide	New user can set up in <30min
Settings page (region selector, model selector, data export)	Settings modal functional
Data export (GeoJSON export of all personal data)	Export button produces valid GeoJSON
20. Open Issues & Design Decisions
#	Issue	Current Decision	Revisit Trigger
1	Nominatim vs. Pelias vs. photon	Nominatim Docker (mediagis image) — most complete, well-maintained	If import times become unacceptable for large regions
2	Routing intent	"route" intent = show historical tracks only, not compute new routes	Add OSRM/Valhalla in Phase 6 if routing demand exists
3	Multi-device sync	Out of scope v1. Single machine only	Design CRDTs + sync protocol in separate spec when needed
4	Encryption at rest	OS-level disk encryption recommended, no app-level encryption in v1	Add SQLCipher if sensitive deployment required
5	NER auto-insert vs confirmation	NER results require user confirmation; browser history auto-inserts high-confidence results	Tune confidence threshold based on real-world testing
6	Ollama model choice	mistral default; llama3 as alternative	Benchmark both for NL→JSON accuracy on spatial queries
7	Photo originals storage	Reference path only, no copy	Add optional local copy + encrypted vault in Phase 6
8	MBTiles region selection	User-selected region via env variable	Add a region selector UI in Settings Phase 5
9	Nominatim full planet vs region	Region only (per user's location);
19
full planet install requires at least 1TB of hard disk space	Only offer full planet import as advanced option with explicit warnings
10	SpatiaLite vs PostGIS for personal DB	SpatiaLite —
14
SQLite/SpatiaLite adopt a simpler personal architecture; single file, zero server	If query complexity or dataset size exceeds SpatiaLite limits (>10M rows), migrate to PostGIS

This document is the single source of truth for AtlasOS v1.0. Every design decision above should be implemented as specified. Deviations must be documented as ADRs (Architecture Decision Records) in /docs/adr/ before implementation.
