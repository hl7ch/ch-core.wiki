see also for news on google [group hl7ch-fhir](https://groups.google.com/forum/?#!forum/hl7ch-fhir) and on [fhir zulip d-a-ch channel](https://chat.fhir.org/#narrow/stream/27-german-(d-a-ch)).

# 17.12.2018 Telco II - HL7.ch Arbeitsgruppe FHIR - CH Core Patient & Practitioner, Priorization

Date and Time: 17.12.2018 4:00 PM Europe/Amsterdam GMT+0100

**Agenda**
- Housekeeping (5min)
- Update to [CH Core Patient](http://build.fhir.org/ig/hl7ch/ch-core/StructureDefinition-ch-core-patient.html) (15 min)
    - religiousData from eCH, [Profile](http://build.fhir.org/ig/hl7ch/ch-core/StructureDefinition-ch-core-patient-religion.html), [eCH Code System](http://build.fhir.org/ig/hl7ch/ch-core/CodeSystem-ech-11-religion.html)
    - [Frau Brönnimann by BFH](http://build.fhir.org/ig/hl7ch/ch-core/Patient-ElisabethBroennimannByBFH.html) 
    - Vergleich mit [HCIM Patient - nl.zorg.Patient](https://zibs.nl/wiki/Patient-v3.1.1(2018EN))
         - HCIM Patient: NL-CM:0.1.31 Verwendung von MultipleBirthIndicator in der Schweiz?
         - HCIM Patient: NL-CM:0.1.32 Verwendung von DeathIndicator, NL-CM:0.1.33 DateOfDeath in der Schweiz?
- CH Core Practitioner (20 min)
    - First draft [Profile](http://build.fhir.org/ig/hl7ch/ch-core/StructureDefinition-ch-core-practitioner.html)
    - [Dr. med. Hanspeter Wenger by BFH](http://build.fhir.org/ig/hl7ch/ch-core/Practitioner-HanspeterWengerByBFH.html)
    - Relation to organisation tbd
    - PracitionerRole tbd
    - ZSR Number discussion
    - NamingSystem OID für K-Nummer? The K number is issued to service providers who perform services for the health insurance companies in an employment relationship. See [Sasis](https://www.sasis.ch/de/780)
    - NamingSystem OID für NIF-Nummer? Providers of benefits covered by the invalidity insurance receive their own identification number (NIF). See [ZAS](https://www.zas.admin.ch/zas/de/home/partenaires-et-institutions-/paiement-des-prestations-individuelles-avs-ai/information-a-l-attention-des-fournisseurs-de-prestations.html)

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
    - [US Core](http://build.fhir.org/ig/HL7/US-Core-R4/) hat folgende Ressourcen profiliert:
       * New US Core Diagnostic Report Profile for Report and Note exchange
       * New US Core DocumentReference Profile
       * US Core AllergyIntolerance Profile
       * US Core CarePlan Profile
       * US Core CareTeam Profile
       * US Core Condition Profile
       * US Core Device Profile
       * US Core DiagnosticReport Profile
       * US Core DocumentReference Profile
       * US Core Encounter Profile
       * US Core Goal Profile
       * US Core Immunization Profile
       * US Core Location Profile
       * US Core Medication Profile
       * US Core MedicationRequest Profile
       * US Core MedicationStatement Profile
       * US Core Organization Profile
       * US Core Patient Profile
       * US Core Practitioner Profile
       * US Core PractitionerRole Profile
       * US Core Procedure Profile
       * US Core Result Observation Profile
       * US Core Smoking Status Observation Profile
       * In addition US Core uses the Vital Signs Profile from the FHIR Specification.
    - Kann [CDA-CH V2 Hüftgelenkersatz](http://e-health-wiki.ch/index.php/Ehscda:CDA-CH_2017_(specification)#Storyboard_.22H.C3.BCftgelenkersatz.22) eine Grundlage sein?
    -  [Marcos E-Mail](https://groups.google.com/d/msgid/hl7ch-fhir/4f3e2de1-5dd5-4752-89ef-22e4b9670904%40googlegroups.com):Zuweisung durch einen [ Niedergelassener Arzt ] an ein [ Krankenhaus ] zu spezifischer Untersuchung mit Verständigung 
       der  [ Versicherung ] unter Information an [ Patient ] sowie Rück-Übermittlung des Ergebnisses an [ Niedergelassener Arzt ] und Kopie an [ Patient ]
    - Implementierungsleitfäden Austauschformate [eHealth Suisse Wiki](http://e-health-wiki.ch/index.php/EHealth_Suisse_Wiki)
- AOB (5 min), F2F am 7.1 in Zürich?

Telco Infos:

Dial-in number (CH): 044 513 30 38
Access code: 816942#
[International dial-in numbers](https://fccdl.in/i/oliver_egger)
Online meeting ID: oliver_egger
[Join the online meeting](https://join.freeconferencecall.com/oliver_egger)


# 3.12.2018 Telco HL7.ch Arbeitsgruppe FHIR - CH Core Kickoff

**Meeting notes (OE)**

- Presentation of fhir.ch
- FHIR CH Core Implementation Guide setup
    -  CI Build of Implementation Guide
    -  Documentation, Development Setup, local build
- CH Core Patient 
    Fragen: 
    - Braucht es 3.3.4  religionData für den Schweizer Patient?
        ja: innerhalb des Spitals zum Beispiel für Seelsorgers
        ja: Pallativcare
    - Frau Brönnimann als Beispiel? Francois schickt Beispiel

    Fragen: Versicherungsdaten wo werden die abgelegt? Marco: Wären die nicht in der Coverage? und Claim? http://hl7.org/fhir/financial-module.htm

    Roeland: nach CH Core Patient auch CH Core Practitioner abiilden 
    
    Agenda im Kontext von CH Core Practitioner auch Relation zu Organsitionen anschauen, auch zusammen mit PractitionerRole

    Als weiteren Anwendungsfall sollten wir auch abbilden: Hospitalisationsfall und ambulanter Fall.
    - Hyoptheses beides als Encounter (rekursive)
    - Bzw. eine priorisierte Liste erstellen, welche Anwendungsfälle wir in einer 1. Phase abbilden wollen.
    - EpisodeOfCare -> medizinisher Fall
    - Fall im Spital stationär solange wie er dauert
        
    Weiterer Anwendungsfall:   
    - Nach dem CH Patient einen CH Profil Versicherten definieren und dort drin käme dann die Coverage/Patient plus weiteres ist.
    - Marcel Hanselmann: eCH hat Fachgruppe Administratives  

    Marco: Fokus Interoperabilität 

    Emmanuel: Etappen definieren für die nächsten Ressourcen, Liste füllen aus den Anwendungszenarien, klar priorisieren 1. Etappe, 2. Etappe

Participants: Roeland Luykx, Juerg Bleuer, Marco Descher, Andy Phan, Peter Bloch, Marcel Hanselmann, Thomas Huster, Emmanuel Eschmann, Walter Wellauer, Cyrill Zadra, Gabriel Tanguay, François von Kaenel, Oliver Egger

# Upcoming Meetings:

 7.01.2019 Telco HL7.ch Arbeitsgruppe FHIR

21.01.2019 Telco HL7.ch Arbeitsgruppe FHIR

 4.02.2019 Telco HL7.ch Arbeitsgruppe FHIR

History:

2018-11-06 Kickoff FHIR Core development through HL7 Switzerland TC meeting [slides](https://www.hl7.ch/default/assets/File/Technisches_Komitee/20181106_HL7ch_TCMeeting.pdf) 

