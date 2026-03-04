
# Salesforce → Omni Data Migration | Informatica IDMC

> Automated pipeline to migrate Agency and Agency Location data from Salesforce into Omni using REST API integration via Informatica Intelligent Data Management Cloud (IDMC).

<img width="1373" height="395" alt="image" src="https://github.com/user-attachments/assets/f3ac1f8c-e921-4c98-bd01-96d931bacf8b" />

---

## 🎯 Project Goal

Move Agency and Agency Location records from **Salesforce** into **Omni** while respecting Omni's referential integrity requirements — Omni requires a valid parent Agency ID to exist before an Agency Location can be inserted. This project automates that sequenced insert process end-to-end.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Informatica IDMC** | Cloud-based ETL/ELT orchestration platform |
| **Salesforce** | Source system |
| **Omni (REST v2)** | Target system, connected via REST API |
| **Swagger / OpenAPI** | API specification used to configure Omni endpoints |
| **CSV (flat file)** | Intermediate storage for generated Omni Agency IDs |
| **Informatica Task Flow** | Workflow orchestration (conditional logic, sequencing) |

---

## ⚙️ What Was Built

### 1. REST v2 Connection
Configured a REST v2 connection in Informatica to authenticate and communicate with the Omni API.

### 2. Swagger Configuration
Imported a Swagger file defining 4 Omni API methods:
- `AgencyGET` — retrieve agencies
- `AgencyPOST` — insert a new agency
- `AgencyLocationGET` — retrieve agency locations
- `AgencyLocationPOST` — insert a new agency location

### 3. Business Service
Created a Business Service in Informatica using the Swagger-defined methods, enabling the API endpoints to be used as Web Service activities inside mappings.

### 4. Mappings (4 total)
Built four mappings handling data extraction, transformation, ID capture, and insertion for both Agency and Agency Location entities.

### 5. Mapping Tasks (2 total)
- **`dt_InsertAgency`** — Inserts Agency records into Omni, captures the generated Omni Agency ID into a CSV file
- **`dt_InsertLocations`** — Reads Agency Locations from Salesforce, uses a lookup to match the Omni Agency ID, then inserts into Omni

### 6. Task Flow: `tf_InsertAgencyAndLocations`
Orchestrates the two mapping tasks in sequence with conditional branching:
- Runs `dt_InsertAgency` first
- On **success** → runs `dt_InsertLocations`
- **Otherwise** → skips location insert (safe failure path)

---

## 🔄 Pipeline Flow

```
── PHASE 1: Agency ──────────────────────────────────────────────────

Salesforce (Agency data)
        ↓
  dt_InsertAgency  ──→  Omni AgencyPOST  ──→  Omni generates Agency ID
                                                  ↓              ↓
                                          CSV flat file    Write back to Salesforce
                                          (for lookup)     (store Omni Agency ID)

── PHASE 2: Agency Location ─────────────────────────────────────────

Salesforce (Agency Location data)
        ↓
  dt_InsertLocations  ──→  Lookup: match Agency ID from CSV
                                    ↓
                           Omni AgencyLocationPOST  ──→  Omni generates Location ID
                                                                    ↓
                                                       Write back to Salesforce
                                                       (store Omni Location ID)
```

---

## 📂 Details

For a full step-by-step walkthrough including configuration screenshots, mapping logic, and design decisions, see **[DETAILS.md](./DETAILS.md)**.
