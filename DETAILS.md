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

<img width="1385" height="1241" alt="image" src="https://github.com/user-attachments/assets/2ccbf946-e63e-42db-afd8-aeb06f5d9a94" />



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

<img width="921" height="1134" alt="image" src="https://github.com/user-attachments/assets/4b0e24f4-a5af-4352-9e18-aeb7d71d20b0" />


---

## 4. Business Service

A **Business Service** was created in Informatica using the imported Swagger definition.

The Business Service acts as a reusable component that wraps the REST API methods, making them available as **Web Service** activity steps inside mappings. This avoids hardcoding API calls in each mapping individually.

<img width="605" height="802" alt="image" src="https://github.com/user-attachments/assets/e19f845c-06c2-4891-878e-36aaa8e3e939" />


---

## 5. Mappings

Three mappings were built in total.



### Mapping 1 — Read Agencies from Salesforce, Insert Agency into Omni, Capture ID, Write to csv file

- **Source:** Agency records from Salesforce
- **Web Service Activity:** Calls `AgencyPOST` via the Business Service
- **Key step:** Omni responds with a generated Agency ID — this ID is captured
- **Target:** Written to a **CSV flat file** for use as a lookup in Phase 2


<img width="1804" height="496" alt="image" src="https://github.com/user-attachments/assets/59135a50-f690-4082-abd1-6edfd9071112" />



### Mapping 2 — Read Agency Locations from Salesforce, Insert Agency Locations into Omni & Write Back to Salesforce

- **Source:** Agency Location records + CSV file (containing Omni Agency IDs)
- **Lookup Transformation:** Joins Agency Location records with the CSV file on a shared key to retrieve the correct Omni Agency ID
- **Web Service Activity:** Calls `AgencyLocationPOST` with location data + parent Omni Agency ID
- **Key step:** Omni responds with a generated Agency Location ID
- **Target:** The new Omni Location ID is written into csv file

<img width="1853" height="441" alt="image" src="https://github.com/user-attachments/assets/3e5d7119-4c9f-4f6f-b465-eaea77b68d00" />

### Mapping 3 — Read Agency and Agency Locations from csv files, Transform, Combine (Union), Insert into Salesforce

- **Source:** Agency Location records + CSV file (containing Omni Agency IDs)
- **Expression Transformation:** Transform agency and location data to be able to use Union.
- **Union:** Combine Agency and Locations data together for faster bulk insert into Salesforce
- **Target1:** csv file to store and analyze inserted data
- **Target2:** Salesforce Account object

<img width="1324" height="535" alt="image" src="https://github.com/user-attachments/assets/1e21da03-5ba1-4cbe-ab1c-b0904498a9d3" />

---

## 6. Mapping Tasks

Three **Mapping Tasks** (Data Tasks) were created to execute the key mappings:

### `dt_InsertAgency`
- Runs the Agency insert mapping
- Writes Omni-generated Agency IDs to a CSV file

### `dt_InsertLocations`
- Runs the Agency Location insert mapping
- Uses the lookup against the CSV file to resolve parent Agency IDs

<img width="2046" height="723" alt="image" src="https://github.com/user-attachments/assets/71bdb4b2-b31c-46b8-ac0c-5565a90039a1" />


---

## 7. Task Flow

The **Task Flow `tf_InsertAgencyAndLocations`** orchestrates both mapping tasks with conditional logic.

<img width="1334" height="536" alt="image" src="https://github.com/user-attachments/assets/bb4ea17e-775d-451c-b0f9-8301c01dde62" />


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
