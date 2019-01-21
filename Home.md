see also for news on google [group hl7ch-fhir](https://groups.google.com/forum/?#!forum/hl7ch-fhir) and on [fhir zulip d-a-ch channel](https://chat.fhir.org/#narrow/stream/27-german-(d-a-ch)).

## Upcoming Meeting:

 21.01.2019 Telco HL7.ch Arbeitsgruppe FHIR, 4:00 PM - 5:00 PM

Agenda:
- Housekeeping (Notes of last meeting)
- [FHIR R5 Roadmap](https://onfhir.hl7.org/2019/01/20/fhir-r5-roadmap/)
- Roeland and I collaborated at the HL7 WGM to provide a docker hapi fhir server for the miniconnectathon 4.4.2019 in Olten, see [github](https://github.com/ahdis/matchbox)
- ValueSets for Practitioners as discussed before two weeks are in revision at eHealth Suisse, on hold until clear 
- Ideas for mini-connectathon 4.4
  * hapi fhir server with ch-core examples and profils preloaded
  * feedback welcome for additional items

Participants: Tim Dorner, Emmanuel Eschmann, Maro Descher, Roeland Luykx

 4.02.2019 Telco HL7.ch Arbeitsgruppe FHIR

Telco Infos:

Dial-in number (CH): 044 513 30 38
Access code: 816942#
[International dial-in numbers](https://fccdl.in/i/oliver_egger)
Online meeting ID: oliver_egger
[Join the online meeting](https://join.freeconferencecall.com/oliver_egger)

## 7.01.2019 Telco or F2F HL7.ch Arbeitsgruppe FHIR, 4:00 PM - 5:00 PM, ImpactHub Zurich, Meetingroom C2, Sihlquai 131, 8005 Zürich, Switzerland

### Meeting Notes

- Housekeeping 
- FHIR Release 4 is published, see [hl7 blog](http://blog.hl7.org/hl7-publishes-fhir-release-4)
- [CH-Core](http://build.fhir.org/ig/hl7ch/ch-core/index.html) updated to FHIR Version 4.0.0
- Updated Implementation Guide Structure with tabs on top similar to FHIR specification (Content, Detailed Descriptions, Mappings, Examples, XML, JSON), Examples moved up from bottom table, see [Patient](http://build.fhir.org/ig/hl7ch/ch-core/StructureDefinition-ch-core-patient.html)
- Updated ValueSets with translations instead of providing them in CodeSystem, that way they show up in the ImplementationGuide, see [MaritalStatus](http://build.fhir.org/ig/hl7ch/ch-core/ValueSet-ch-core-maritalstatus.html)  
- AOB, Discussion

Weiterentwicklung CH:Core
- Usecase: Überweisungsschreiben CH:ORF was kann davon in CH:Core abgebildet werden als Core Ressourcen?
- Impfungen Input von Roeland/Arpage
- Austauschformat von CDA-CH eMedikation / Labor
- Abdeckung wie Argonaut Profile / US Core 

PractionerRole:
- code von EPD ValueSet [EprAuthorRole](https://art-decor.org/art-decor/decor-valuesets--ch-epr-?id=2.16.756.5.30.1.127.3.10.1&effectiveDate=2017-04-15T17:10:29&language=en-US)
- speciality von EPD ValueSet [EprAuthorSpeciality](https://art-decor.org/art-decor/decor-valuesets--ch-epr-?id=2.16.756.5.30.1.127.3.10.1.1.4&effectiveDate=2018-08-14T16:04:21&language=en-US), ev nur ein Teil für Ärzte
- Embed ZSR Nummer in PractionerRole (or Organization?), to be checked

Participants:
online: Dmytro Rud, Tim Dorner, Stefan Iseli, Roeland Luykx, Pero Grgic, Juerg Bleuer, Linus Betschart 
f2f: Emmanuel Eschmann, Walter Wellauer, Marcel Hanselmann, Oliver Egger



# History:

17.12.2018 Telco II - HL7.ch Arbeitsgruppe FHIR - CH Core Patient & Practitioner, Priorization  [Meeting notes](https://github.com/hl7ch/ch-core/wiki/7.12.2018-Telco-II---HL7.ch-Arbeitsgruppe-FHIR)

3.12.2018 Telco Arbeitsgruppe FHIR CH Core Kickoff [Meeting notes](https://github.com/hl7ch/ch-core/wiki/3.12.2018-Telco-Arbeitsgruppe-FHIR---CH-Core-Kickoff)

2018-11-06 Kickoff FHIR Core development through HL7 Switzerland TC meeting [slides](https://www.hl7.ch/default/assets/File/Technisches_Komitee/20181106_HL7ch_TCMeeting.pdf) 

