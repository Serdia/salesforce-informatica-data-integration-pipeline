# Project Details — Salesforce → Omni Data Migration

This document walks through each step of the project in detail.

---

## Table of Contents

1. [Background & Problem Statement](#1-background--problem-statement)
2. [REST v2 Connection Setup](#2-rest-v2-connection-setup)
3. [Swagger / API Configuration](#3-swagger--api-configuration)
4. [Business Service](#4-business-service)
5. [Mappings](#5-mappings)
6. [Mapping Tasks](#6-mapping-tasks)
7. [Task Flow](#7-task-flow)
8. [Key Design Decisions](#8-key-design-decisions)

---

## 1. Background & Problem Statement

**Source:** Salesforce — contains Agency and Agency Location records  
**Target:** Omni — a separate system that exposes data insertion via REST API

**The challenge:** Omni enforces referential integrity. You cannot insert an Agency Location without first providing the parent Agency's ID *as assigned by Omni* (not Salesforce). This means:

- A plain bulk insert won't work — you need the Omni-generated ID *after* the Agency insert
- The two inserts must happen in strict sequence
- The Agency ID must be captured mid-pipeline and passed to the Location insert

---

## 2. REST v2 Connection Setup

A **REST v2 connection** was created in Informatica IDMC to connect to the Omni API.

Configuration included:
- Base URL of the Omni API
- Authentication method (API key / OAuth — based on Omni's requirements)
- Connection tested and validated before use in mappings

📷 *[Insert screenshot: REST v2 connection configuration]*

---

## 3. Swagger / API Configuration

A **Swagger (OpenAPI) file** was imported into Informatica to define the available Omni API endpoints.

Four methods were configured:

| Method | Type | Purpose |
|--------|------|---------|
| `AgencyGET` | GET | Retrieve existing agencies from Omni |
| `AgencyPOST` | POST | Insert a new agency into Omni |
| `AgencyLocationGET` | GET | Retrieve existing agency locations from Omni |
| `AgencyLocationPOST` | POST | Insert a new agency location into Omni |

The Swagger file defines the request/response schema for each method, which Informatica uses to auto-map input/output fields in the Web Service transformation.

📷 *[Insert screenshot: Swagger file / API methods configured in Informatica]*

---

## 4. Business Service

A **Business Service** was created in Informatica using the imported Swagger definition.

The Business Service acts as a reusable component that wraps the REST API methods, making them available as **Web Service** activity steps inside mappings. This avoids hardcoding API calls in each mapping individually.

📷 *[Insert screenshot: Business Service configuration]*

---

## 5. Mappings

Four mappings were built in total.

---

### Mapping 1 — Read Agencies from Salesforce

- **Source:** Salesforce (Agency object)
- **Purpose:** Extract Agency records to be inserted into Omni
- Filters/transformations applied as needed before passing to the insert mapping

📷 *[Insert screenshot: Mapping 1]*

---

### Mapping 2 — Insert Agency into Omni, Capture ID, Write Back to Salesforce

- **Source:** Agency records from Salesforce
- **Web Service Activity:** Calls `AgencyPOST` via the Business Service
- **Key step:** Omni responds with a generated Agency ID — this ID is captured
- **Target 1:** Written to a **CSV flat file** for use as a lookup in Phase 2
- **Target 2:** Written **back to Salesforce** — the Omni Agency ID is stored on the original Salesforce Agency record for traceability and cross-system reference

📷 *[Insert screenshot: Mapping 2 — Web Service activity + CSV write + SF writeback]*

---

### Mapping 3 — Read Agency Locations from Salesforce

- **Source:** Salesforce (Agency Location object)
- **Purpose:** Extract Agency Location records
- Passes data downstream for the location insert mapping

📷 *[Insert screenshot: Mapping 3]*

---

### Mapping 4 — Insert Agency Locations into Omni & Write Back to Salesforce

- **Source:** Agency Location records + CSV file (containing Omni Agency IDs)
- **Lookup Transformation:** Joins Agency Location records with the CSV file on a shared key to retrieve the correct Omni Agency ID
- **Web Service Activity:** Calls `AgencyLocationPOST` with location data + parent Omni Agency ID
- **Key step:** Omni responds with a generated Agency Location ID
- **Target:** The new Omni Location ID is written **back to Salesforce**, stored on the original Agency Location record for cross-system traceability

📷 *[Insert screenshot: Mapping 4 — Lookup + Web Service activity + SF writeback]*

---

## 6. Mapping Tasks

Two **Mapping Tasks** (Data Tasks) were created to execute the key mappings:

### `dt_InsertAgency`
- Runs the Agency insert mapping
- Writes Omni-generated Agency IDs to a CSV file

### `dt_InsertLocations`
- Runs the Agency Location insert mapping
- Uses the lookup against the CSV file to resolve parent Agency IDs

📷 *[Insert screenshot: Mapping Task configurations]*

---

## 7. Task Flow

The **Task Flow `tf_InsertAgencyAndLocations`** orchestrates both mapping tasks with conditional logic.

### Flow Design

```
Start
  ↓
dt_InsertAgency
  ↓
[if success agencies]
  ├── Equals Success ──→ dt_InsertLocations ──→ [Join] ──→ dt_InsertSF ──→ End
  └── Otherwise ────────────────────────────→ [Join] ──→ dt_InsertSF ──→ End
```

### Logic Explained

| Step | Description |
|------|-------------|
| `Start` | Initiates the flow |
| `dt_InsertAgency` | Inserts agencies into Omni, generates IDs |
| `if success agencies` | Decision gate — checks if Agency insert succeeded |
| `Equals Success` path | Proceeds to insert Agency Locations (requires valid Agency IDs) |
| `Otherwise` path | Skips location insert safely if Agency insert failed |
| `dt_InsertSF` | Final step (e.g., update/log back to Salesforce) |
| `End` | Flow completes |

📷 *[Insert screenshot: Task Flow diagram — tf_InsertAgencyAndLocations]*

The conditional branching ensures that Agency Locations are **never inserted without a valid parent Agency ID**, protecting data integrity in Omni.

---

## 8. Key Design Decisions

**Why CSV for ID storage?**  
Informatica mappings are stateless by default. Using a CSV flat file as an intermediate store is a simple, reliable way to pass the Omni-generated Agency ID from the Agency insert mapping to the Location insert mapping without needing a database staging table.

**Why a Lookup transformation?**  
The Lookup on the CSV allows matching each Agency Location record (keyed by its Salesforce Agency ID) to the correct Omni Agency ID — ensuring the right parent ID is sent with each location record.

**Why a Task Flow with conditional branching?**  
If the Agency insert fails (e.g., API error, connectivity issue), proceeding to insert locations would result in orphaned records or API rejections. The `Equals Success` gate prevents wasted API calls and keeps Omni's data clean.

---

*Back to [README.md](./README.md)*
