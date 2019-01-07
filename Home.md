see also for news on google [group hl7ch-fhir](https://groups.google.com/forum/?#!forum/hl7ch-fhir) and on [fhir zulip d-a-ch channel](https://chat.fhir.org/#narrow/stream/27-german-(d-a-ch)).

# Upcoming Meetings:

 21.01.2019 Telco HL7.ch Arbeitsgruppe FHIR, 4:00 PM - 5:00 PM
 ImpactHub Zurich, Meetingroom C2, Sihlquai 131, 8005 Zürich, Switzerland

# 7.01.2019 Telco or F2F HL7.ch Arbeitsgruppe FHIR, 4:00 PM - 5:00 PM
 ImpactHub Zurich, Meetingroom C2, Sihlquai 131, 8005 Zürich, Switzerland

## Meeting Notes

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

# 17.12.2018 Telco II - HL7.ch Arbeitsgruppe FHIR - CH Core Patient & Practitioner, Priorization

## Meeting Notes

- Housekeeping (5min)
- Update to [CH Core Patient](http://build.fhir.org/ig/hl7ch/ch-core/StructureDefinition-ch-core-patient.html) (15 min)
    - religiousData from eCH, [Profile](http://build.fhir.org/ig/hl7ch/ch-core/StructureDefinition-ch-core-patient-religion.html), [eCH Code System](http://build.fhir.org/ig/hl7ch/ch-core/CodeSystem-ech-11-religion.html)
    - [Frau Brönnimann by BFH](http://build.fhir.org/ig/hl7ch/ch-core/Patient-ElisabethBroennimannByBFH.html) 
    - Vergleich mit [HCIM Patient - nl.zorg.Patient](https://zibs.nl/wiki/Patient-v3.1.1(2018EN))
         - HCIM Patient: NL-CM:0.1.31 Verwendung von MultipleBirthIndicator in der Schweiz? Walter will clarify how the attribute is used within hospital settings.
         - HCIM Patient: NL-CM:0.1.32 Verwendung von DeathIndicator, NL-CM:0.1.33 DateOfDeath in der Schweiz?
    - Roeland: Question about identifiers like EPR-SPID and AHVN13. The identifiers have legal restrictions how and when the 
      can be used in Switzerland. Should this e specifically mentioned? Should the identifier by removed from the CH-Core
      patient profile? No resolution yet - will open a ticket.
    - Emmanuel: Is the patient profile final? -> No, we are in the development of the profiles and feedback is always more 
      then welcome. We need to plan for next year either a public comment phase or ballot this implementation guide. 
      We would also like to get feedback from implementers.

- CH Core Practitioner (20 min)
    - First draft [Profile](http://build.fhir.org/ig/hl7ch/ch-core/StructureDefinition-ch-core-practitioner.html)
    - [Dr. med. Hanspeter Wenger by BFH](http://build.fhir.org/ig/hl7ch/ch-core/Practitioner-HanspeterWengerByBFH.html)
    - Relation to organisation tbd
    - PracitionerRole tbd
    - ZSR Number discussion
    - NamingSystem OID für K-Nummer? Clarify with [Sasis](https://www.sasis.ch/de/780), Marcel: Correct text to The K number is issued to service providers  in an employment relationship who perform services at the expense of the health insurance companies.
    - NamingSystem OID für NIF-Nummer? Providers of benefits covered by the invalidity insurance receive their own identification number (NIF). See [ZAS](https://www.zas.admin.ch/zas/de/home/partenaires-et-institutions-/paiement-des-prestations-individuelles-avs-ai/information-a-l-attention-des-fournisseurs-de-prestations.html)
    - Walter: Should we profile the qualifications? Marcel: For physicians FMH defines the qualification in the [wbo](https://www.fmh.ch/files/pdf21/wbo_d.pdf), probably not a closed ValueSet because we do not know all the qualifications for the different practitioner types

- Planning of Resource profiling for CH-Core, Priority of resource profiling and which uses cases we want to cover (15 min)
    - TC Meeting Ressourcen schon in der Schweiz im Einsatz:  
       * Patient
       * Practitoner/Organisation
       * Observation, Questionnaire, Questionnaire Response
       * Medication Request
       * Immunization
       * Episode of Care
       * Task
       * Clinical Impression
    - [US Core](http://build.fhir.org/ig/HL7/US-Core-R4/) 
    - Kann [CDA-CH V2 Hüftgelenkersatz](http://e-health-wiki.ch/index.php/Ehscda:CDA-CH_2017_(specification)#Storyboard_.22H.C3.BCftgelenkersatz.22) eine Grundlage sein?
    -  [Marcos E-Mail](https://groups.google.com/d/msgid/hl7ch-fhir/4f3e2de1-5dd5-4752-89ef-22e4b9670904%40googlegroups.com):Zuweisung durch einen [ Niedergelassener Arzt ] an ein [ Krankenhaus ] zu spezifischer Untersuchung mit Verständigung 
       der  [ Versicherung ] unter Information an [ Patient ] sowie Rück-Übermittlung des Ergebnisses an [ Niedergelassener Arzt ] und Kopie an [ Patient ]
    - Implementierungsleitfäden Austauschformate [eHealth Suisse Wiki](http://e-health-wiki.ch/index.php/EHealth_Suisse_Wiki)
    - Discussion: 
        * Marco: would like a Use Case Scenario which could be also protyped with their primary system
        * Walter: Bottom-up (coming from profiles) and Use Case Scenario need be both to be taken into account. 
        * Oliver: Use Case Scenario with Insurance (Versicherung) is in Switzerland not made with HL7 standards
        * The [CDA-CH V2 Hüftgelenkersatz](http://e-health-wiki.ch/index.php/Ehscda:CDA-CH_2017_(specification)#Storyboard_.22H.C3.BCftgelenkersatz.22) does not involve the patient as participant
        * Walter: Referral Use Case -> synergy, test case for the CH-ORF Profile?
        * Stefan: Add internal referral (operation) also to the Use Case, including Devices and consumables
        * Stefan: Could also include Patient Reported Outcomes (PRO)
        * Marco, Stefan: Maybe a part of the group could work on a specific Use Case?
        * Discussion needs to be continued, bottom up approach and test it with CH:ORF as a possible next step?

- AOB: F2F am 7.1 in Zürich with possibility to join by telco

Participants: Stefan Iseli, Marco Descher, Emmanuel Eschmann, Marcel Hanselmann, Linus Betschart,
Patrick Abt, Roeland Luykx, Walter Wellauer, Oliver Egger

# Upcoming Meetings:


21.01.2019 Telco HL7.ch Arbeitsgruppe FHIR

 4.02.2019 Telco HL7.ch Arbeitsgruppe FHIR

History:

17.12.2018 Telco II - HL7.ch Arbeitsgruppe FHIR - CH Core Patient & Practitioner, Priorization

3.12.2018 Telco Arbeitsgruppe FHIR CH Core Kickoff [Meeting notes](https://github.com/hl7ch/ch-core/wiki/3.12.2018-Telco-Arbeitsgruppe-FHIR---CH-Core-Kickoff)

2018-11-06 Kickoff FHIR Core development through HL7 Switzerland TC meeting [slides](https://www.hl7.ch/default/assets/File/Technisches_Komitee/20181106_HL7ch_TCMeeting.pdf) 

