## Overview
Overview of the [Swiss FHIR Implementation Guides](https://fhir.ch/) from HL7 Switzerland and eHealth Suisse, showing their dependencies.

![image](https://github.com/user-attachments/assets/fa59d299-adb8-48a4-b786-b59982f39a03)

## Image Source
**Rendered with:**   
[PlanText UML Editor](https://www.planttext.com/) -> [shared link](https://www.planttext.com?text=ZPN1Sfim54NtV8KcNViFkeWD96R67bDmCkrIGI-OiP2e46xzzqLF6E44aNg5TC-J7jAz-B7LLEckva5xhaH35Qr98Uj62X0wrrSEH46XgIWv1C6ea8TmIqAfu87GjYzGGBxjglAaqqgSFs17K3LYkd_mO_4-ZX236fWVUrs75hlGOW5RSmwgl2P2o_w1Yi9sIYj_oI5xGaQgTpy4nqDekzIoy6FPEbeT50E5hA9Cce6Vtwqt4vxJj__WCsYaqhS2XID_HPBcY5PDkt07QHO_szTh59IB87dQ9jcDVJzLlcvVNiUzkulR_HTmBlzy0FCe7C2M5KiWdXK9gQPSbaC97bbXfxoryGlPcTEbMgehcHmXTFqX3cNv-RhX7KphacrCacD2qkIdDNDJ_JLcfXSG_RQpQFHZGDdl2KhcsFtMche-iUL5wp0VoABz0jsiTocYRvGt4pJ077vVhORS9e9LL6J00XmRmKPmHh2Xcn5CiDoqkURFioEC2NFpzhP7uLbo1YAJB313R0UpvWh6FCs9jo8Nki-Q2zYqYpi3tMEk9-jXtDWwnabsOYYyvJ6Ih0Grs6buVqp1k3EPh8cAMz5TY8sZwzRjC2jF2sqsdORElTFsmAgkJZlLz1zvTAjN9e6nw99iVEbV7RtebytliRTf_uVq3m00)

**Raw source:**
```
@startuml
skinparam componentStyle rectangle

component "CH Core" as core #LightPink
component "CH Term" as term #LightPink
component "CH EMED" as emed #LightPink
component "CH VACD" as vacd #LightPink
component "CH AllergyIntolerance" as ai #LightPink
component "CH ORF" as orf #LightPink
component "CH eTOC" as etoc #LightPink
component "CH RAD-Order" as radorder #LightPink
component "CH LAB-Order" as laborder #LightPink
component "CH LAB-Report" as labreport #LightPink
component "CH IPS" as ips #LightPink
component "CH EPREG" as epreg #LightPink
component "CH EPR FHIR" as eprfhir #LightPink
component "UV IPS" as uvips #LightYellow
component "UV SDC" as uvsdc #LightYellow
component "UV Order Catalog" as uvordercatalog #LightYellow
component "EU Laboratory Report" as eulab #LightSkyBlue
component "IHE ITI PIXm" as pixm #Lavender
component "IHE ITI PDQm" as pdqm #Lavender 
component "IHE ITI MHD" as mhd #Lavender
component "IHE ITI mCSD" as mcsd #Lavender
component "IHE ITI BALP" as balp #Lavender

term <-- core #IndianRed
core <-- emed #IndianRed
core <-- vacd #IndianRed
core <-- ai #IndianRed
ips <-- ai #IndianRed
core <-- orf #IndianRed
uvsdc <-- orf #GoldenRod
orf <-- etoc #IndianRed
radorder <-- etoc #IndianRed
orf <-- radorder #IndianRed
orf <-- laborder #IndianRed
uvordercatalog <-- laborder #GoldenRod
uvips <-- eulab #GoldenRod
eulab <-- labreport #DodgerBlue
core <-- ips #IndianRed 
uvips <-- ips #GoldenRod
core <-- epreg #IndianRed
labreport <-- epreg #IndianRed
core <-- eprfhir #IndianRed
pixm <-- eprfhir #MediumPurple
pdqm <-- eprfhir #MediumPurple 
mhd <-- eprfhir #MediumPurple 
mcsd <-- eprfhir #MediumPurple
balp <-- eprfhir #MediumPurple

@enduml
```