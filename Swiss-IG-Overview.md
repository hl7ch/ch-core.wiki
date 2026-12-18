Overview of all [Swiss FHIR Implementation Guides published on fhir.ch](https://fhir.ch/) and their dependencies.

State: 18.12.2026, built from the `package.json` of the latest published version of each IG.

How to read the diagram:
- **Levels**: Level 0 holds everything that has no drawn dependency (CH Term and the international packages). Every other box sits one level below the highest box it depends on. An IG can only be published after everything above it is published.
- **Arrows**: A → B means A depends on B. Only the nearest dependency is drawn (e.g. CH eTOC → CH ORF → CH Core; the direct CH eTOC → CH Core link is not drawn).
- **Colours**: red = CH base (CH Term, CH Core); pink = Swiss IG on the latest CH Core; grey dashed = Swiss IG still on an older CH Core; yellow = international package; white = not linked to the others (R5 IGs, MedNet).
- **★ / ☆**: the IG depends directly on HL7 Terminology (THO) ★ and on UV Extensions ☆. The IG Publisher adds both automatically, so they are shown as markers instead of arrows (R5 versions for CH IDMP and CH EPL).
- No version numbers in the diagram: the table below has the versions.

```mermaid
block-beta
  columns 17
  l0["Level 0"] ihe["IHE ITI PIXm, PDQm,<br>MHD, mCSD, BALP"] space:3 uvsdc["UV SDC"] space term["CH Term ★☆"] hl7cda["HL7 CDA"] space:2 uvcow["UV Clinical Order<br>Workflows"] space uvips["UV IPS"] space:3
  space:17
  l1["Level 1"] space:6 core["CH Core ★☆"] space:7 eulab["EU Laboratory<br>Report"] space
  space:17
  space:17
  l2["Level 2"] eprfhir["CH EPR FHIR ★☆"] crl["CH CRL"] swissnoso["Swissnoso ★"] ems["CH EMS ★☆"] orf["CH ORF ★☆"] alis["CH ALIS Connect ★☆"] space:2 emed["CH EMED ★☆"] space:3 ips["CH IPS ★☆"] space labreport["CH LAB-Report ★☆"] space
  space:17
  l3["Level 3"] space:2 laborder["CH LAB-Order ★☆"] radorder["CH RAD-Order ★☆"] etoc["CH eTOC ★☆"] space:2 cdamaps["CDA-FHIR-Maps"] emedepr["CH EMED EPR ★☆"] space:2 emr["CH EMR ★☆"] vacd["CH VACD ★☆"] ai["CH Allergy-<br>Intolerance ★☆"] elm["CH ELM ★☆"] epreg["CH EPREG ★☆"]
  space:17
  l4["Level 4"] space:10 umzh["CH UMZH Connect ★☆"] space:5
  space:17
  ln["Not linked<br>(R5 / external)"] idmp["CH IDMP (R5) ★☆"] epl["CH EPL (R5) ★☆"] mednet["MedNet<br>Interface"] space:13
  space:17
  lg["Legend"] k1["CH base<br>(CH Term, CH Core)"]:2 k2["Swiss IG on<br>the latest CH Core"]:2 k3["Swiss IG on<br>an older CH Core"]:2 k4["International<br>package"]:2 k5["Not linked"]:2 k6["★ = depends on THO<br>☆ = depends on UV Extensions<br>(added by the IG Publisher;<br>R5 versions for IDMP, EPL)"]:3 k7["A → B: A depends on B<br>only the nearest<br>dependency is drawn<br>versions: table below"]:3

  eulab --> uvips
  core --> term
  eprfhir --> core
  crl --> core
  swissnoso --> core
  ems --> core
  orf --> core
  alis --> core
  emed --> core
  ips --> core
  labreport --> core
  eprfhir --> ihe
  orf --> uvsdc
  ips --> uvips
  labreport --> eulab
  laborder --> orf
  radorder --> orf
  etoc --> orf
  cdamaps --> hl7cda
  cdamaps --> emed
  emedepr --> emed
  emr --> emed
  emr --> ips
  vacd --> ips
  ai --> ips
  elm --> ips
  elm --> labreport
  epreg --> labreport
  umzh --> etoc
  umzh --> emed
  umzh --> uvcow

  classDef lvl fill:#FFFFFF,stroke:#FFFFFF,color:#555
  classDef base fill:#E0475B,stroke:#7a1f2b,color:#fff
  classDef current fill:#FFB6C1,stroke:#a0505e,color:#000
  classDef old fill:#EEEEEE,stroke:#888,color:#333,stroke-dasharray:4 3
  classDef ext fill:#FFF8D6,stroke:#B8A960,color:#000
  classDef note fill:#FFFFFF,stroke:#B8A960,color:#555,stroke-dasharray:3 3
  classDef free fill:#FFFFFF,stroke:#888,color:#333
  class l0,l1,l2,l3,l4,ln,lg lvl
  class term,core base
  class ems,alis,orf,emed,ips,labreport,etoc,emr,vacd,epreg,umzh current
  class eprfhir,crl,swissnoso,laborder,radorder,cdamaps,emedepr,ai,elm old
  class ihe,uvsdc,uvips,eulab,hl7cda,uvcow ext
  class idmp,epl,mednet free
  class k6,k7 note
  class k1 base
  class k2 current
  class k3 old
  class k4 ext
  class k5 free
```

Publisher, as the IGs are grouped on [fhir.ch](https://fhir.ch/), is in the table below.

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
