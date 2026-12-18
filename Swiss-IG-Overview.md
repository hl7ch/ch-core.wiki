
Overview of the [Swiss FHIR Implementation Guides](https://fhir.ch/) from HL7 Switzerland and eHealth Suisse, showing their dependencies.

```mermaid
flowchart BT
  core["CH Core"]
  term["CH Term"]
  emed["CH EMED"]
  vacd["CH VACD"]
  ai["CH AllergyIntolerance"]
  orf["CH ORF"]
  etoc["CH eTOC"]
  radorder["CH RAD-Order"]
  laborder["CH LAB-Order"]
  labreport["CH LAB-Report"]
  ips["CH IPS"]
  epreg["CH EPREG"]
  eprfhir["CH EPR FHIR"]
  uvips["UV IPS"]
  uvsdc["UV SDC"]
  uvordercatalog["UV Order Catalog"]
  eulab["EU Laboratory Report"]
  pixm["IHE ITI PIXm"]
  pdqm["IHE ITI PDQm"]
  mhd["IHE ITI MHD"]
  mcsd["IHE ITI mCSD"]
  balp["IHE ITI BALP"]

  core --> term
  emed -->|parent profiles| core
  vacd -->|parent profiles| core
  ai -->|parent profiles| core
  ai -->|parent profiles| ips
  orf -->|parent profiles| core
  labreport -->|parent profiles| core
  orf --> uvsdc
  etoc -->|parent profiles| orf
  etoc -->|"? (#35;105)"| radorder
  radorder -->|parent profiles| orf
  laborder -->|parent profiles| orf
  laborder --> uvordercatalog
  eulab --> uvips
  labreport -->|conforms to| eulab
  ips -->|parent profiles| core
  ips -->|conforms to| uvips
  epreg -->|parent profiles| core
  epreg -->|conforms to| labreport
  eprfhir -->|parent profiles| core
  eprfhir --> pixm
  eprfhir --> pdqm
  eprfhir --> mhd
  eprfhir --> mcsd
  eprfhir --> balp

  classDef ch fill:#FFB6C1,stroke:#c0707e,color:#000
  classDef uv fill:#FFFFE0,stroke:#b8b86a,color:#000
  classDef eu fill:#87CEFA,stroke:#4a8db5,color:#000
  classDef ihe fill:#E6E6FA,stroke:#8f8fc0,color:#000
  class core,term,emed,vacd,ai,orf,etoc,radorder,laborder,labreport,ips,epreg,eprfhir ch
  class uvips,uvsdc,uvordercatalog uv
  class eulab eu
  class pixm,pdqm,mhd,mcsd,balp ihe
```
