# NEXORA Technologies — Updated Infrastructure Overview (Conceptual)

**Status:** Scenario-derived, high-level diagram for Milestone 02  
**Warning:** This is not a verified network topology or cloud architecture. Providers, regions, network segmentation, exact data flows, service configurations and several storage locations remain unknown.

```mermaid
flowchart TB
    EMP[Employees / Hybrid Work<br/>Windows endpoints HW-01]
    DEV[Software Development<br/>12-person function]
    OPS[IT & Operations<br/>8-person function]
    MGMT[Management, HR, Sales & Support<br/>15-person group]

    GH[GitHub service SV-02<br/>Source code INF-02]
    M365[Microsoft 365 SV-03<br/>Employee / corporate information INF-04<br/>Exact placement of other records unknown]
    CLOUD[Cloud hosting SV-01<br/>Provider and region unknown]
    APP[Business applications SW-02<br/>Application configuration INF-03]
    PG[PostgreSQL SW-01<br/>Customer information INF-01]
    UB[Ubuntu development / internal servers HW-02]
    NET[Network infrastructure HW-03<br/>Components / topology unknown]
    IAM[IAM capability SV-05<br/>Product and implementation unknown]
    MON[Security monitoring tool/capability SW-04<br/>Actual implementation unknown]
    LOG[System and security logs INF-07<br/>Storage / collection unknown]
    BACKUP[Backup / recovery service SV-04<br/>Technology / coverage unknown]
    DATA[Backup data INF-08<br/>Location and contents vary; highest classification inherited]

    EMP --> DEV
    EMP --> OPS
    EMP --> MGMT
    DEV --> GH
    DEV --> UB
    OPS --> UB
    OPS --> CLOUD
    OPS --> PG
    OPS --> IAM
    NET -. connectivity / configuration unknown .-> EMP
    NET -. connectivity / configuration unknown .-> UB
    NET -. connectivity / configuration unknown .-> CLOUD
    CLOUD --> APP
    CLOUD --> PG
    APP --> INF3[Application / deployment information INF-03]
    PG --> INF1[Customer information INF-01]
    CLOUD -. logs / telemetry details unknown .-> LOG
    UB -. logs / telemetry details unknown .-> LOG
    LOG -. collection / review unknown .-> MON
    INF1 -. backup coverage unknown .-> BACKUP
    INF3 -. backup coverage unknown .-> BACKUP
    M365 -. backup coverage unknown .-> BACKUP
    BACKUP --> DATA
    M365 -. corporate / employee records .-> INF4[Employee information INF-04]
```

## Known scenario boundaries
- NEXORA administers its cloud tenant and workloads; the cloud provider manages underlying infrastructure (scenario assumption).
- PostgreSQL is cloud-hosted and administered by IT & Operations (scenario baseline).
- Customer information is in cloud PostgreSQL; source code/development artefacts are in GitHub; employee/corporate information is in Microsoft 365; backups are in designated backup storage.
- Exact provider names, regions, residency, network layout, IAM product, monitoring platform, backup technology and detailed log/support/operational-record locations are unknown.
- Third-party provider internal operations and physical data-centre security are out of scope; relevant dependencies/interfaces remain in scope.
