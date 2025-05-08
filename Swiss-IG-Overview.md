
Overview of the [Swiss FHIR Implementation Guides](https://fhir.ch/) from HL7 Switzerland and eHealth Suisse, showing their dependencies.

![image](https://github.com/user-attachments/assets/6600e8bc-0299-423d-ab03-8c3094ee70de)

***

**Rendered with:**   
[PlanText UML Editor](https://www.planttext.com/) -> [shared link](https://www.planttext.com?text=fPPDSvim48Rl_0fDScaFcRI7NZ8UDpPsOcRiCSLEfZqgQ8qP2uaAuTR_llh0WDs8U30da9vzjQoqBpmM4WjPPjGhTYdBiS0PYdcMSmPChkI10X8GIymI2fvNpw0RVuPyBk06uK85242typJPoZ1bkpDi3I8pc5GtRcowc4uC1XaGD_OwyYssnt47Dg8KH788cEJg1hFOPefJTyWoUZ8C5nit1EkbRxEKF7PZqMXojnG4X6459bm_kFdvQDpYANwxW8yWvq8U0uHvSaS4uSgWQLvqx44OJP_jw-K2aauGFSs2wCXkjgahsvVNUkrotwp-2oZbVyx0rSIlm8B4NQ2f5VAnn9GdLOWfMMo7dB7J5pJNrSMIYmDgbH1ALSGgRBKxZ6a9xRXWDaN1Ea1XyDCUvZpzgmyptWDJoxwBJdvKAFdTGj5xx69c3tMs9TsYcR-goBZu01sFvg51tp3DMwXd-d1mTrVrRS18Ybcaciup0th6zc0pyu06CQTSFDH3G-KLUhbSy4rAeHZS6s3OQDW6lKv3zsil1NtGhXAeKp1sS9r4gprx2Tbsg9DvvfG0YpZnzAFPBcD6lRHhRxfGvplwTFlroxVFjS0nXyRaUkLnb6cyhsUfJcpWLB4fd7KYyygsx-ifvDcHitsRS9A0qAxGPDEC3MFEDbnawXl7_zz-Otezt-QOfj5eagmrwg7k52exxvL4KuLBbJvAnNujUYLZRFT4PW4aBREm5BdwGp5Mwvn6dlRNhcbjgcvrOwJkQNqzAezLVrF_0000)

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
core <-- emed #IndianRed : <color:IndianRed>parent profiles</color>
core <-- vacd #IndianRed : <color:IndianRed>parent profiles</color>
core <-- ai #IndianRed : <color:IndianRed>parent profiles</color>
ips <-- ai #IndianRed : <color:IndianRed>parent profiles</color>
core <-- orf #IndianRed : <color:IndianRed>parent profiles</color>
core <-- labreport #IndianRed : <color:IndianRed>parent profiles</color>
uvsdc <-- orf #GoldenRod
orf <-- etoc #IndianRed : <color:IndianRed>parent profiles</color>
radorder <-- etoc #IndianRed : <color:IndianRed>? (#105)</color>
orf <-- radorder #IndianRed : <color:IndianRed>parent profiles</color>
orf <-- laborder #IndianRed : <color:IndianRed>parent profiles</color>
uvordercatalog <-- laborder #GoldenRod
uvips <-- eulab #GoldenRod 
eulab <-- labreport #DodgerBlue : <color:DodgerBlue>conforms to</color>
core <-- ips #IndianRed : <color:IndianRed>parent profiles</color>
uvips <-- ips #GoldenRod : <color:GoldenRod>conforms to</color>
core <-- epreg #IndianRed : <color:IndianRed>parent profiles</color>
labreport <-- epreg #IndianRed : <color:IndianRed>conforms to</color>
core <-- eprfhir #IndianRed : <color:IndianRed>parent profiles</color>
pixm <-- eprfhir #MediumPurple
pdqm <-- eprfhir #MediumPurple 
mhd <-- eprfhir #MediumPurple 
mcsd <-- eprfhir #MediumPurple
balp <-- eprfhir #MediumPurple

@enduml
```