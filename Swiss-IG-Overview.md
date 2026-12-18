
Overview of all [Swiss FHIR Implementation Guides published on fhir.ch](https://fhir.ch/) and their dependencies.

State: 18.12.2026, built from the `package.json` of the latest published version of each IG.
- **Solid arrow**: depends on the latest published version of that IG.
- **Dashed arrow with a version**: depends on an older version. These IGs still use an older CH Core and need an update.
- Labels on arrows to international packages show the pinned version (two different UV IPS versions are in use).
- Direct dependencies on CH Term are not drawn (every IG also gets CH Term through CH Core); the table lists them.

```mermaid
flowchart BT
  %% HL7 Switzerland
  term["CH Term<br>3.5.0"]
  core["CH Core<br>7.0.0"]
  orf["CH ORF<br>3.0.3"]
  ems["CH EMS<br>2.0.1"]
  emed["CH EMED<br>6.0.1"]
  ips["CH IPS<br>2.0.1"]
  alis["CH ALIS Connect<br>1.0.0"]
  labreport["CH LAB-Report<br>2.0.1"]
  etoc["CH eTOC<br>3.0.2"]
  vacd["CH VACD<br>7.0.0"]
  emr["CH EMR<br>1.0.0"]
  epreg["CH EPREG<br>1.0.2"]
  umzh["CH UMZH Connect<br>1.0.0"]
  idmp["CH IDMP<br>1.0.0-ballot"]
  ai["CH AllergyIntolerance<br>3.0.1"]
  laborder["CH LAB-Order<br>3.0.0"]
  radorder["CH RAD-Order<br>2.0.1"]
  cdamaps["CDA-FHIR-Maps<br>0.3.0"]
  %% HL7 Switzerland / Federal Office of Public Health
  eprfhir["CH EPR FHIR<br>5.0.0"]
  epl["CH EPL<br>1.0.1 (R5)"]
  crl["CH CRL<br>0.9.0"]
  %% Other publishers
  elm["CH ELM<br>1.16.0"]
  emedepr["CH EMED EPR<br>3.0.0"]
  swissnoso["Swissnoso<br>1.0.0"]
  mednet["MedNet Interface"]
  %% International
  uvips["UV IPS"]
  uvsdc["UV SDC"]
  uvcow["UV Clinical Order Workflows"]
  hl7cda["HL7 CDA"]
  eulab["EU Laboratory Report"]
  pixm["IHE ITI PIXm"]
  pdqm["IHE ITI PDQm"]
  mhd["IHE ITI MHD"]
  mcsd["IHE ITI mCSD"]
  balp["IHE ITI BALP"]

  core --> term
  orf --> core
  orf --> uvsdc
  ems --> core
  emed --> core
  ips --> core
  ips -->|2.0.1| uvips
  alis --> core
  labreport --> core
  labreport --> eulab
  labreport -->|1.1.0| uvips
  eulab --> uvips
  etoc --> orf
  etoc --> core
  vacd --> ips
  vacd --> core
  emr --> ips
  emr --> emed
  emr --> core
  emr -->|2.0.1| uvips
  epreg --> labreport
  epreg --> core
  umzh --> emed
  umzh --> etoc
  umzh --> orf
  umzh --> core
  umzh --> uvcow
  ai -.->|2.0.0| ips
  ai -.->|6.0.0| core
  laborder -.->|3.0.2| orf
  laborder -.->|6.0.0| core
  radorder -.->|3.0.2| orf
  radorder -.->|6.0.0| core
  cdamaps -.->|2.0.0| emed
  cdamaps --> hl7cda
  eprfhir -.->|6.0.0| core
  eprfhir --> pixm
  eprfhir --> pdqm
  eprfhir --> mhd
  eprfhir --> mcsd
  eprfhir --> balp
  crl -.->|2.0.0| core
  elm -.->|2.0.0| labreport
  elm -.->|2.0.0| ips
  elm -.->|6.0.0| core
  elm --> eulab
  elm -->|2.0.0| uvips
  emedepr -.->|6.0.0| emed
  emedepr -.->|6.0.0| core
  swissnoso -.->|2.0.0| core

  classDef hl7ch fill:#FFB6C1,stroke:#c0707e,color:#000
  classDef foph fill:#FFD8A8,stroke:#c08a4a,color:#000
  classDef other fill:#D3F0D3,stroke:#6aa86a,color:#000
  classDef uv fill:#FFFFE0,stroke:#b8b86a,color:#000
  classDef eu fill:#87CEFA,stroke:#4a8db5,color:#000
  classDef ihe fill:#E6E6FA,stroke:#8f8fc0,color:#000
  class term,core,orf,ems,emed,ips,alis,labreport,etoc,vacd,emr,epreg,umzh,idmp,ai,laborder,radorder,cdamaps hl7ch
  class eprfhir,epl,crl foph
  class elm,emedepr,swissnoso,mednet other
  class uvips,uvsdc,uvcow,hl7cda uv
  class eulab eu
  class pixm,pdqm,mhd,mcsd,balp ihe
```

Colours, as the IGs are grouped on [fhir.ch](https://fhir.ch/): pink = HL7 Switzerland (incl. ALIS Connect, UMZH Connect, Refdata); orange = HL7 Switzerland / Federal Office of Public Health; green = other publishers (FOPH, CARA, Swissnoso, Open Medical); yellow = HL7 International; blue = HL7 Europe; lavender = IHE.

| IG | Latest on fhir.ch | Publisher (fhir.ch) | Swiss IGs it depends on |
|---|---|---|---|
| CH Term | 3.5.0 | HL7 Switzerland | — |
| CH Core | 7.0.0 | HL7 Switzerland | CH Term 3.5.x |
| CH ORF | 3.0.3 | HL7 Switzerland | CH Core 7.0.0, CH Term 3.5.x |
| CH EMS | 2.0.1 | HL7 Switzerland | CH Core 7.0.0, CH Term 3.5.x |
| CH EMED | 6.0.1 | HL7 Switzerland | CH Core 7.0.0, CH Term 3.5.x |
| CH IPS | 2.0.1 | HL7 Switzerland | CH Core 7.0.0, CH Term 3.5.x |
| CH ALIS Connect | 1.0.0 | HL7 Switzerland / ALIS Connect | CH Core 7.0.0 |
| CH LAB-Report | 2.0.1 | HL7 Switzerland | CH Core 7.0.0 |
| CH eTOC | 3.0.2 | HL7 Switzerland | CH ORF 3.0.3, CH Core 7.0.0, CH Term 3.5.x |
| CH VACD | 7.0.0 | HL7 Switzerland | CH IPS 2.0.1, CH Core 7.0.0, CH Term 3.5.x |
| CH EMR | 1.0.0 | HL7 Switzerland | CH IPS 2.0.1, CH EMED 6.0.1, CH Core 7.0.0, CH Term 3.5.x |
| CH EPREG | 1.0.2 | HL7 Switzerland | CH LAB-Report 2.0.1, CH Core 7.0.0 |
| CH UMZH Connect | 1.0.0 | HL7 Switzerland / UMZH Connect | CH EMED 6.0.1, CH eTOC 3.0.2, CH ORF 3.0.3, CH Core 7.0.0, CH Term 3.5.x |
| CH IDMP | 1.0.0-ballot | HL7 Switzerland / Refdata Foundation | — |
| CH AllergyIntolerance | 3.0.1 | HL7 Switzerland | CH IPS 2.0.0, CH Core 6.0.0 |
| CH LAB-Order | 3.0.0 | HL7 Switzerland | CH ORF 3.0.2, CH Core 6.0.0, CH Term 3.3.x |
| CH RAD-Order | 2.0.1 | HL7 Switzerland | CH ORF 3.0.2, CH Core 6.0.0 |
| CDA-FHIR-Maps | 0.3.0 | HL7 Switzerland | CH EMED 2.0.0 |
| CH EPR FHIR | 5.0.0 | HL7 Switzerland / FOPH | CH Core 6.0.0, CH Term 3.3.x |
| CH EPL | 1.0.1 (R5) | HL7 Switzerland / FOPH | — |
| CH CRL | 0.9.0 | HL7 Switzerland / FOPH | CH Core 2.0.0 |
| CH ELM | 1.16.0 | Federal Office of Public Health | CH LAB-Report 2.0.0, CH IPS 2.0.0, CH Core 6.0.0, CH Term 3.3.x |
| CH EMED EPR | 3.0.0 | CARA | CH EMED 6.0.0, CH Core 6.0.0 |
| Swissnoso | 1.0.0 | Swissnoso | CH Core 2.0.0 |
| MedNet Interface | — (hosted at doc.mednet.swiss) | Open Medical | not published as a package on fhir.ch |

Publication order for a new CH Core: CH Term → CH Core → IGs that depend only on CH Core / CH Term → IGs that depend on those (eTOC, VACD, EMR, EPREG, ELM, …) → CH UMZH Connect. Wait until each version is on [packages2.fhir.org](https://packages2.fhir.org/) before publishing the IGs that depend on it.
