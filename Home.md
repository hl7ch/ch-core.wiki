See also for news on google [group hl7ch-fhir](https://groups.google.com/forum/?#!forum/hl7ch-fhir) and on [fhir zulip switzerland channel](https://chat.fhir.org/#narrow/stream/214781-switzerland).

_Note: Agenda items from participants are very welcome and can be communicated in advance to Oliver Egger, project manager FHIR working group (oliver.egger@ahdis.ch)._

## HL7.ch FHIR Telco

### Wed, 13.1.2027, 2:00 PM - 3:00 PM

**Agenda:**

Please put an issue on the agenda for our calls (send an e-mail before) if you want to.

* CH Core  
   * Planning 2027

* CH Term
   * check https://github.com/hl7ch/ch-term/issues
   * new publication before Core publication
 
* Ballot 2027 plan (proposal)

   Planned new ballot cycle with updates for the following FHIR Implementation Guides:  
   STU Ballots: CH Core (8.0.0-ballot), others tbd  
   Informative Ballots: tbd

   * Wed, 21.04.2027 Call for candidates closes, draft IG list reviewed in telco
   * Tue, 25.05.2027 HL7 board decision on IG proposals from outside HL7.ch groups
   * Tue, 08.06.2027 IG delivery
   * Tue, 15.06.2027 TC meeting (virtual, tbc): Announcement of ballots
   * Mon, 21.06.2027 Publication of FHIR IGs
   * Mon, 02.08.2027 End of registration for voting / Start of ballot
   * Mon, 27.09. - Fri, 01.10.2027 DigiSuisseathon, Bern: testing of the ballot versions
   * Fri, 08.10.2027 End of voting procedure
   * Mon, 18.10.2027 Publication of interim result of voting procedure to participants
   * Tue, 09.11.2027 TC meeting (tbc): Status of ballot reconciliation
   * Tue, 30.11.2027 Publication of result of voting procedure, start of objection period
   * Tue, 14.12.2027 End of objection period, publication of the final versions afterwards

   Note: If you want to ballot an IG outside of a HL7.ch group, you need to be a member and get it accepted by the HL7 board by 25.05.2027, see https://github.com/hl7ch/ch-core/wiki/HL7.ch-FHIR-IG-Balloting

* Meetings/Events 
   * Next telco: 27.1.2027 

* AOB
   * 

* Participants: 


_**Google Meet (new link for 2026):**_   
https://meet.google.com/qhw-vjki-byt
[Per Telefon teilnehmen](tel:+41-43-430-91-33)
‪(CH) +41 43 430 91 33‬ PIN: ‪705 677 269‬#


***

## History:

### Wed, 16.12.2026, 2:00 PM - 3:00 PM

**Agenda:**

Please put an issue on the agenda for our calls (send an e-mail before) if you want to.

* CH Core  
   * Planning 2027

* CH Term
   * check https://github.com/hl7ch/ch-term/issues
   * new publication before Core publication
 
* Ballot 2027 plan
   * Objection period finished for CH Core 7.0.0 (STU 7), CH VACD 7.0.0 (STU 7), CH EMR	1.0.0 (STU 1), CH EMS 2.0.0 (STU 2), CH UMZH Connect 1.0.0, CH ALIS Connect 1.0.0: publication in the next days
   * CH IDMP still in comment resolution, objection period will be announced seperatly

* Meetings/Events 
   * Next telco: 13.1.2027 

* AOB
   * New feedback form for IG's (thanks @qligier ) https://fhir.ch/feedback/

* Participants: Benjamin Arfa, Daniel Vazquez Rivera, Dmytro Rud, Gabriel Hess, Michael Rebsamen, Oliver Egger, Pedro dos Santos, Roeland Luykx, Stefan Csomor, Walter Wellauer, Quentin Ligier

### Wed, 25.11.2026, 2:00 PM - 3:00 PM

**Agenda:**

Please put an issue on the agenda for our calls (send an e-mail before) if you want to.

* CH Core  
   * Final Issues before ballot
   * Consent
      * CH Core Consent: R5→R4 backport of multiple provisions – status and proposal [#490](https://github.com/hl7ch/ch-core/issues/490), PR [#492](https://github.com/hl7ch/ch-core/pull/492)
      * CHCoreEPRConsent: provision.type isn't allowed on root provision [#457](https://github.com/hl7ch/ch-core/issues/457), PR [#483](https://github.com/hl7ch/ch-core/pull/483) (root `provision.type` left unconstrained, see #490)

* CH Term
   * check https://github.com/hl7ch/ch-term/issues
 
* Ballot 2026 plan

  Planned new ballot cycle with updates for the following FHIR Implementation Guides:
  STU Ballots: CH Core, CH VACD, CH EMR, CH EMS
  Informative Ballots: CH IDMP, UMZH Connect, CH ALIS Connect

  - Tue, 01.12.2026 Publication of result of voting procedure, start of objection period
  - Tue, 15.12.2026 End of objection period

* Meetings/Events 
   * Next telco: 16.12.2026 

* Participants: 

Benjamin Arfa, Jan Hürlimann, Roeland Luykx, Stefan Csomor, Walter Wellauer, William Schaefermeier
### Wed, 04.11.2026, 2:00 PM - 3:00 PM

Please put an issue on the agenda for our calls (send an e-mail before) if you want to.

* CH Core  
   * Block vote
      * Breaking change on consentpolicycodes version [#454](https://github.com/hl7ch/ch-core/issues/454), PR [#481](https://github.com/hl7ch/ch-core/pull/481)
      * ECH0010AddressLineType should have been fixed in #381 [#455](https://github.com/hl7ch/ch-core/issues/455), PR [#482](https://github.com/hl7ch/ch-core/pull/482)
      * ECH011Name should have been fixed in #373 [#456](https://github.com/hl7ch/ch-core/issues/456), PR [#482](https://github.com/hl7ch/ch-core/pull/482)
   * Vaccination
      * CH Core Immunization - Definitions usage NUVA [#463](https://github.com/hl7ch/ch-core/issues/463), PR [#472](https://github.com/hl7ch/ch-core/pull/472)
      * CH Core Immunization - Definitions Immunoglobulin vs Immunsera [#464](https://github.com/hl7ch/ch-core/issues/464), PR [#472](https://github.com/hl7ch/ch-core/pull/472)
   * Invoice 5.0
      * CHCoreClaim isn't updated to generalInvoice 5.0 [#459](https://github.com/hl7ch/ch-core/issues/459), PR [#484](https://github.com/hl7ch/ch-core/pull/484)
      * CH Core Claim [#465](https://github.com/hl7ch/ch-core/issues/465), PR [#486](https://github.com/hl7ch/ch-core/pull/486)
   * General topics
      * Definitions indicationCode (CH Core Medication, CH Core Immunization...) [#462](https://github.com/hl7ch/ch-core/issues/462), PR [#485](https://github.com/hl7ch/ch-core/pull/485), [#472](https://github.com/hl7ch/ch-core/pull/472)
   * Consent
      * CHCoreEPRConsent: provision.type isn't allowed on root provision [#457](https://github.com/hl7ch/ch-core/issues/457), PR [#483](https://github.com/hl7ch/ch-core/pull/483)
      * Both General Consent examples show the same result [#458](https://github.com/hl7ch/ch-core/issues/458)
      * CH Core EPR-Consent - Definitions [#461](https://github.com/hl7ch/ch-core/issues/461)
      * CH Core General Consent [#466](https://github.com/hl7ch/ch-core/issues/466), PR [#487](https://github.com/hl7ch/ch-core/pull/487)

* CH Term
   * check https://github.com/hl7ch/ch-term/issues
 
* Ballot 2026 plan

  Planned new ballot cycle with updates for the following FHIR Implementation Guides:
  STU Ballots: CH Core, CH VACD, CH EMR, CH EMS
  Informative Ballots: CH IDMP, UMZH Connect, CH ALIS Connect

  - Tue, 01.12.2026 Publication of result of voting procedure, start of objection period
  - Tue, 15.12.2026 End of objection period

* Meetings/Events 
   * [Healthcare Breakfast am 10. November](https://0xlum.mjt.lu/nl3/O2_h3yiRsiHNDeLhI1Ym-Q?m=CAAACX7xB-YAAdbC7n4AAJrxw74AAAAAuUwAAQrmABk0uABqx2vkpAGSl1B5Q8Oa4iyHpwcHdAAVQvk&b=5406e138&e=2b2f28f0&x=CbL8Y4wjmDcuUw_-9oNlueLdYs5jEu-wjPMySfjAya4)
   * [HL7.TC Meeting](https://docs.google.com/forms/d/e/1FAIpQLSeNv7HqgRK74NdNRsOpfEQpyo6mOUW16P3vP2V-imDq2-RiTg/viewform) Zurich
   * Next telco: 25.11.2026 

* Participants: Clément Grossmann, Daniel Vazquez Rivera, Daniel Ratschiller, David M. Richter, Gabriel Hess, Marcel Hanselmann, Michael Rebsamen, Oliver Egger, Patrick Jolo, Roeland Luykx, Sahin Karakoc, Stefan Csomor, Victor Parmar, Walter Wellauer, Quentin Ligier


### Wed, 21.10.2026, 2:00 PM - 3:00 PM

**Agenda:**

Please put an issue on the agenda for our calls (send an e-mail before) if you want to.

* CH Core  
   * PR: 449 ch core immunization bindings documentation [#471](https://github.com/hl7ch/ch-core/pull/471)
   * PR: 448 ImmunizationRecommendation extension indication code extension sliced not on the right level [#470](https://github.com/hl7ch/ch-core/pull/470)
   * Non-unique binding keys [#453](https://github.com/hl7ch/ch-core/issues/453)
   * Invalid check digit invariants [#452](https://github.com/hl7ch/ch-core/issues/452)
   * ch-addr-2 doesn't allow addresses from Chile or China [#451](https://github.com/hl7ch/ch-core/issues/451)
   * CHCoreGeneralConsent: ban on grantee's alternate ref not effective [#450](https://github.com/hl7ch/ch-core/issues/450)
   * CH Core Immunization - default Valueset [#449](https://github.com/hl7ch/ch-core/issues/449)
   * Immunization Recommendation: indication code extension sliced on the resource root, but its context is ImmunizationRecommendation.recommendation [#448](https://github.com/hl7ch/ch-core/issues/448)
   * Composition EPR: remove slices for the deprecated extensions EPR Time and EPR DataEnterer [#447](https://github.com/hl7ch/ch-core/issues/447)

* CH Term
   * check https://github.com/hl7ch/ch-term/issues
 
* Ballot 2026 plan

  Planned new ballot cycle with updates for the following FHIR Implementation Guides:
  STU Ballots: CH Core, CH VACD, CH EMR, CH EMS
  Informative Ballots: CH IDMP, UMZH Connect, CH ALIS Connect

  - Tue, 01.12.2026 Publication of result of voting procedure, start of objection period
  - Tue, 15.12.2026 End of objection period

* Meetings/Events 
   * Next telco: 04.11.2026 
   * [Healthcare Breakfast am 10. November](https://0xlum.mjt.lu/nl3/O2_h3yiRsiHNDeLhI1Ym-Q?m=CAAACX7xB-YAAdbC7n4AAJrxw74AAAAAuUwAAQrmABk0uABqx2vkpAGSl1B5Q8Oa4iyHpwcHdAAVQvk&b=5406e138&e=2b2f28f0&x=CbL8Y4wjmDcuUw_-9oNlueLdYs5jEu-wjPMySfjAya4)
   * [HL7.TC Meeting](https://docs.google.com/forms/d/e/1FAIpQLSeNv7HqgRK74NdNRsOpfEQpyo6mOUW16P3vP2V-imDq2-RiTg/viewform) Zurich

* Participants: Clément Grossmann, Daniel Vazquez Rivera, Daniel Ratschiller, David M. Richter, Dmytro Rud, Fabian Schwarzer, Gabriel Hess, Ismael Embaby, Marcel Hanselmann, Oliver Egger, Patrick Jolo, Pedro dos Santos, Roeland Luykx, Stefan Csomor, Victor Parmar, Walter Wellauer, Quentin Ligier


### Wed, 07.10.2026, 2:00 PM - 3:00 PM

**Agenda:**

Please put an issue on the agenda for our calls (send an e-mail before) if you want to.

* CH Core  
   * Final Review Encounter/Fall: https://github.com/hl7ch/ch-core/issues/431, see ci-build: https://build.fhir.org/ig/hl7ch/ch-core/branches/issue431_fall_definition/en/StructureDefinition-ch-administrative-case.html
   * Ballot [Resolution Desk](https://github.com/hl7ch/ch-core/blob/ballot-7.0.0-resolution-desk/ballots/7.0.0-ballot.md)
   * Some simple fixes - typos, wording PR [#460](https://github.com/hl7ch/ch-core/pull/460)

* CH Term
   * check https://github.com/hl7ch/ch-term/issues
 
* Ballot 2026 plan

  Planned new ballot cycle with updates for the following FHIR Implementation Guides:
  STU Ballots: CH Core, CH VACD, CH EMR, CH EMS
  Informative Ballots: CH IDMP, UMZH Connect, CH ALIS Connect

  - Mon, 10.10.2026 Publication of interim result of voting procedure to participants
  - Tue, 01.12.2026 Publication of result of voting procedure, start of objection period
  - Tue, 15.12.2026 End of objection period

* Meetings/Events 
   * Next telco: 21.10.2026 
   * RSVP TC Meeting 10.11.2026 Zurich afternoon

* Participants: Daniel Vazquez Rivera, Dmytro Rud, Fabian Schwarzer, Gabriel Hess, Luis Fábregas-Ibáñez, Michael Rebsamen, Oliver Egger, Walter Wellauer, Quentin Ligier



### Wed, 9.09.2026, 2:00 PM - 3:00 PM

**Agenda:**

Please put an issue on the agenda for our calls (send an e-mail before) if you want to.

* CH Core  
   * Encounter/Fall: https://github.com/hl7ch/ch-core/issues/431, decided that this will be introduced in next years ballot version (8.0.0-ballot) and not in 7.0.0

* CH Term
   * check https://github.com/hl7ch/ch-term/issues
 
* Ballot 2026 plan

  Planned new ballot cycle with updates for the following FHIR Implementation Guides:
  STU Ballots: CH Core, CH VACD, CH EMR, CH EMS
  Informative Ballots: CH IDMP, UMZH Connect, CH ALIS Connect

  - Wed, 30.09.2026 End of voting procedure
  - Mon, 10.10.2026 Publication of interim result of voting procedure to participants
  - Tue, 01.12.2026 Publication of result of voting procedure, start of objection period
  - Tue, 15.12.2026 End of objection period

* Meetings/Events 
   * Next telco: 7.10.2026 (23.9 cancelled due to projectahton)
   * RSVP TC Meeting 10.11.2026 Zurich afternoon

* Participants: Benjamin Arfa, Clément Grossmann, David M. Richter, Fabian Schwarzer, Gabriel Hess, Les Parmars, Luis Fábregas Ibáñez, Oliver Egger, Patrick Jolo, Pedro dos Santos, Roeland Luykx, Stefan Csomor, Stephanie Widauer, Walter Wellauer, Quentin Ligier


### Wed, 26.08.2026, 2:00 PM - 3:00 PM

**Agenda:**

Please put an issue on the agenda for our calls (send an e-mail before) if you want to.

* CH Core  
   * -

* CH Term
   * check https://github.com/hl7ch/ch-term/issues

* O. Niederhauser: Presentation of an initial draft version of an FHIR Implementation Guide for pathology as a basis for discussion. 
 
* Ballot 2026 plan

  Planned new ballot cycle with updates for the following FHIR Implementation Guides:
  STU Ballots: CH Core, CH VACD, CH EMR, CH EMS
  Informative Ballots: CH IDMP, UMZH Connect, CH ALIS Connect

  - Wed, 30.09.2026 End of voting procedure
  - Mon, 10.10.2026 Publication of interim result of voting procedure to participants
  - Tue, 01.12.2026 Publication of result of voting procedure, start of objection period
  - Tue, 15.12.2026 End of objection period

* Meetings/Events 
   * Next telco: 9.9.2026 
   * RSVP TC Meeting 10.11.2026 Zurich afternoon

* Participants: Daniel Vazquez Rivera, Davis Richter, Denise Steiner, Dmytro Rud, Gabriel Hess, Luis Fábregas-Ibáñez, Marco Wedekind, Michael Rebsamen, Oliver Egger, Olivier Niederhauser, Patrick Jolo, Roeland Luykx, Stefan Csomor, Walter Wellauer, Quentin Ligier


**Agenda:**

Please put an issue on the agenda for our calls (send an e-mail before) if you want to.

* CH Core
   *  Support eCH-0021 V8.1.0: encode sex of parent (nameOfParent) via contact.gender, not the relationship code [#433](https://github.com/hl7ch/ch-core/issues/433) 
   *  Clarification Needed: Does CH Core Encounter Represent a Swiss “Fall”? [#431](https://github.com/hl7ch/ch-core/issues/431) 

* CH Term
   * check https://github.com/hl7ch/ch-term/issues
 
* Ballot 2026 plan

  Planned new ballot cycle with updates for the following FHIR Implementation Guides:
  STU Ballots: CH Core, CH VACD, CH EMR, CH EMS
  Informative Ballots: CH IDMP, UMZH Connect, CH ALIS Connect

  - Wed, 30.09.2026 End of voting procedure
  - Mon, 10.10.2026 Publication of interim result of voting procedure to participants
  - Tue, 01.12.2026 Publication of result of voting procedure, start of objection period
  - Tue, 15.12.2026 End of objection period

* Meetings/Events 
   * Next telco: 26.8.2026: O. Niederhauser Presentation of an initial draft version of an FHIR Implementation Guide for pathology as a basis for discussion. 
   * RSVP TC Meeting 10.11.2026 Zurich afternoon

* Participants: Benjamin Arfa, Clément Grossmann, Daniel Ratschiller, Daniel Vazquez Rivera, Denise Steiner, Dmytro Rud, Fabian Schwarzer, Gabriel Hess, Marco Wedekind, Michael Rebsamen, Oliver Egger, Roeland Luykx, Stefan Csomor, Stephanie Widauer, Walter Wellauer, Quentin Ligier


### Wed, 01.07.2026, 2:00 PM - 3:00 PM

**Agenda:**

Please put an issue on the agenda for our calls (send an e-mail before) if you want to.

* CH Core
   * Clarification Needed: Does CH Core Encounter Represent a Swiss “Fall”? [#431](https://github.com/hl7ch/ch-core/issues/431) 

* CH Term
   * check https://github.com/hl7ch/ch-term/issues
 
* Ballot 2026 plan

  Planned new ballot cycle with updates for the following FHIR Implementation Guides:
  STU Ballots: CH Core, CH VACD, CH EMR, CH EMS
  Informative Ballots: CH IDMP, UMZH Connect, CH ALIS Connect
   
  - Mon, 03.08.2026 End of [registration for voting](https://docs.google.com/forms/d/e/1FAIpQLSfIYRuGHPsYyU29979xRkzMLcb1IykTZ_JgSqAUtI81VmELKw/viewform) /Start of ballot
  - Wed, 30.09.2026 End of voting procedure
  - Mon, 10.10.2026 Publication of interim result of voting procedure to participants
  - Tue, 01.12.2026 Publication of result of voting procedure, start of objection period
  - Tue, 15.12.2026 End of objection period

* Meetings/Events 
   * Next telco: 12.8.2026 
   * RSVP TC Meeting 10.11.2026 Zurich afternoon

* Participants: Benjamin Arfa, Clément Grossmann, Daniel Ratschiller, Daniel Vazquez Rivera, Dmytro Rud, Fabian Schwarzer, Gabriel Hess, Marco Wedekind, Michael Rebsamen, Oliver Egger, Roeland Luykx, Stephanie Widauer, Varvara Mitropoulos, Walter Wellauer, Quentin Ligier


### Wed, 03.06.2026, 2:00 PM - 3:00 PM

**Agenda:**

Please put an issue on the agenda for our calls (send an e-mail before) if you want to.

* CH Core
   * Clarification Needed: Does CH Core Encounter Represent a Swiss “Fall”? [#431](https://github.com/hl7ch/ch-core/issues/431) 
   * CH Core Coverage Binding [#398](https://github.com/hl7ch/ch-core/issues/398)
   * Integrate CH Consent from R5 [#291](https://github.com/hl7ch/ch-core/issues/291)

* CH Term
   * check https://github.com/hl7ch/ch-term/issues
 
* Ballot 2026 plan

  Planned new ballot cycle with updates for the following FHIR Implementation Guides:
  STU Ballots: CH Core, CH VACD, CH EMR, CH EMS, UMZH Connect, CH ALIS Connect
  Informative Ballots: CH IDMP
   
  - Tue, 9.06.2026 IG delivery
  - Tue, 16.06.2026 TC meeting: Announcement of ballots
  - Mon, 22.06.2026 Publication of FHIR IG's
  - Mon, 03.08.2026 End of registration for voting /Start of ballot
  - Wed, 30.09.2026 End of voting procedure
  - Mon, 10.10.2026 Publication of interim result of voting procedure to participants
  - Tue, 01.12.2026 Publication of result of voting procedure, start of objection period
  - Tue, 15.12.2026 End of objection period

   Note: If you want to ballot an IG outside of a HL7.ch group you need to be a member and get it accepted by the HL7 board by end of May, see https://github.com/hl7ch/ch-core/wiki/HL7.ch-FHIR-IG-Balloting


* Meetings/Events 
   * Technical Meeting: Tue, 16.06.2026, 14-17 [link to registration](https://forms.gle/3zfeEJ2RPrwtGiHY6) and [meeting link](https://meet.google.com/jkk-unpv-xmr)
   * Next telco: 1.7.2026 

* Participants: Benjamin Arfa, Daniel Vazquez Rivera, David M. Richter, Dmytro Rud, Fabian Schwarzer, Luis Fábregas-Ibáñez, Michael Rebsamen, Oliver Egger, Roeland Luykx, Stefan Csomor, Walter Wellauer, Quentin Ligier

### Wed, 20.05.2026, 2:00 PM - 3:00 PM

**Agenda:**

Please put an issue on the agenda for our calls (send an e-mail before) if you want to.

* CH Core
   * Clarification Needed: Does CH Core Encounter Represent a Swiss “Fall”? [#431](https://github.com/hl7ch/ch-core/issues/431) deferred to next meeting
   * FOPH indicationCode [#432](https://github.com/hl7ch/ch-core/issues/432)
   * CH Core Coverage Binding [#398](https://github.com/hl7ch/ch-core/issues/398)
   * AHVN example [#428](https://github.com/hl7ch/ch-core/issues/428)
   * PR update dependencies [#435](https://github.com/hl7ch/ch-core/pull/435)

* CH Term
   * check https://github.com/hl7ch/ch-term/issues

* CH Consent R5 backport 
  - current R5 repo: https://github.com/hl7ch/ch-consent-r5/
  - adapted to R4 https://github.com/hl7ch/ch-core/tree/consent_r5
 
* Ballot 2026 plan

  Planned new ballot cycle with updates for the following FHIR Implementation Guides:
  STU Ballots: 
  CH Core, CH VACD, CH EMR, UMZH Connect IG, CH ALIS
  Informative Ballots: -
   
  - Tue, 9.06.2026 IG delivery
  - Tue, 16.06.2026 TC meeting: Announcement of ballots
  - Mon, 22.06.2026 Publication of FHIR IG's
  - Mon, 03.08.2026 End of registration for voting /Start of ballot
  - Wed, 30.09.2026 End of voting procedure
  - Mon, 10.10.2026 Publication of interim result of voting procedure to participants
  - Tue, 01.12.2026 Publication of result of voting procedure, start of objection period
  - Tue, 15.12.2026 End of objection period

   Note: If you want to ballot an IG outside of a HL7.ch group you need to be a member and get it accepted by the HL7 board by end of May, see https://github.com/hl7ch/ch-core/wiki/HL7.ch-FHIR-IG-Balloting


* Meetings/Events 
   * Next telco: 3.6.2026 
   * Technical Meeting: Tue, 16.06.2026, 14-17 [link to registration](https://forms.gle/3zfeEJ2RPrwtGiHY6) and [meeting link](https://meet.google.com/jkk-unpv-xmr)

* Participants: Daniel Vazquez Rivera, Daniel Ratschiller, David M. Richter, Dmytro Rud, Fabian Schwarzer, Gabriel Hess, Luis Fabregas, Michael Rebsamen, Oliver Egger, Patrick Jolo, Roeland Luykx, Rukshan Ranatunge, Stefan Csomor, Stefanie Widauer, Varvara Mitropoulos, Walter Wellauer, Quentin Ligier

### Wed, 6.05.2026, 2:00 PM - 3:00 PM

**Agenda:**

Please put an issue on the agenda for our calls (send an e-mail before) if you want to.

* CH Core
   * Clarification Needed: Does CH Core Encounter Represent a Swiss “Fall”? [#431](https://github.com/hl7ch/ch-core/issues/431) deferred to next meeting
   * FOPH indicationCode [#432](https://github.com/hl7ch/ch-core/issues/432)
   * CH Core Coverage Binding [#398](https://github.com/hl7ch/ch-core/issues/398)
   * CH Core MedicationStatement [#427](https://github.com/hl7ch/ch-core/issues/427)
   * CH Core Immunization [#430](https://github.com/hl7ch/ch-core/issues/430): Merged as voted in last meeeting

* CH Term
   * check https://github.com/hl7ch/ch-term/issues

* CH Consent R5 backport 
  - check status for extensions package
  - current R5 repo: https://github.com/hl7ch/ch-consent-r5/

* Ballot 2026 plan

  Planned new ballot cycle with updates for the following FHIR Implementation Guides:
  STU Ballots: 
  CH Core, CH VACD, CH EMR, UMZH Connect IG, CH ALIS
  Informative Ballots: -
   
  - Tue, 9.06.2026 IG delivery
  - Tue, 16.06.2026 TC meeting: Announcement of ballots
  - Mon, 22.06.2026 Publication of FHIR IG's
  - Mon, 03.08.2026 End of registration for voting /Start of ballot
  - Wed, 30.09.2026 End of voting procedure
  - Mon, 10.10.2026 Publication of interim result of voting procedure to participants
  - Tue, 01.12.2026 Publication of result of voting procedure, start of objection period
  - Tue, 15.12.2026 End of objection period

   Note: If you want to ballot an IG outside of a HL7.ch group you need to be a member and get it accepted by the HL7 board by end of May, see https://github.com/hl7ch/ch-core/wiki/HL7.ch-FHIR-IG-Balloting


* Meetings/Events 
   * Next telco: 20.5.2026 
   * Tue, 16.06.2026, 14-17 [link to registration](https://forms.gle/3zfeEJ2RPrwtGiHY6) and [meeting link](https://meet.google.com/jkk-unpv-xmr)

* Participants: Benjamin Arfa, Clément Grossmann, Daniel Vazquez Rivera, Daniel Ratschiller, David M. Richter, Dmytro Rud, Jens Villadsen, Marcel Hanselmann, Michael Rebsamen, Oliver Egger, Patrick Jolo, Robert Hauck, Roeland Luykx, Stefan Csomor, Walter Wellauer, Quentin Ligier


### Wed, 22.04.2026, 2:00 PM - 3:00 PM

**Agenda:**

Please put an issue on the agenda for our calls (send an e-mail before) if you want to.

* CH Core
   * Clarification Needed: Does CH Core Encounter Represent a Swiss “Fall”? [#431](https://github.com/hl7ch/ch-core/issues/431)
   * FOPH indicationCode [#432](https://github.com/hl7ch/ch-core/issues/432)
   * CH Core Address [#422](https://github.com/hl7ch/ch-core/issues/422)
   * CH Core Coverage Binding [#398](https://github.com/hl7ch/ch-core/issues/398)
   * CH Core MedicationStatement [#427](https://github.com/hl7ch/ch-core/issues/427)
   * CH Core Immunization [#430](https://github.com/hl7ch/ch-core/issues/430)

* CH Term
   * check https://github.com/hl7ch/ch-term/issues

* CH Consent R5 backport - waiting for extension package

* Meetings/Events 
   * Next telco: 6.5.2026 
   * HL7-IHE-Day, 30.04.2026,

* Participants: Benjamin Arfa, Daniel Vazquez Rivera, Dmytro Rud, Gabriel Hess, Jens Villadsen, Luis Fábregas-Ibáñez, Michael Rebsamen, Oliver Egger, Patrick Jolo, Roeland Luykx, Rolf Oberholzer, Stefan Csomor, Yolanda Sabuco, Quentin Ligier

### Wed, 11.03.2026, 2:00 PM - 3:00 PM


* CH Core
   * CH Core Address [#422](https://github.com/hl7ch/ch-core/issues/422)
   * CH Core Coverage Binding [#398](https://github.com/hl7ch/ch-core/issues/398)
   * CH Core MedicationStatement [#427](https://github.com/hl7ch/ch-core/issues/427)
   * CH Core Immunization [#425](https://github.com/hl7ch/ch-core/issues/425)

* CH Term
   * check https://github.com/hl7ch/ch-term/issues

* CH Consent R5 backport - waiting for extension package

* Meetings/Events 
   * Next telco: 22.4.2026 (except someone willing to take over 25.3 call)
   * HL7-IHE-Day, 30.04.2026, Olten, [Anmeldung](https://docs.google.com/forms/d/e/1FAIpQLSeDwRPqXQpDpACqHryvplje-JnN9WipPrjYisgJ9kl1JrQobg/viewform)


* Participants
   * Andreas Unseld, Benjamin Arfa, Daniel Vazquez Rivera, Daniel Ratschiller, Dmytro Rud, Fabian Schwarzer, Gabriel Hess, Marco Wedekind, Oliver Egger, Roeland Luykx, Walter Wellauer, Yelyzaveta Riabtseva, Yolanda Sabuco, Quentin Ligier

### Wed, 25.02.2026, 2:00 PM - 3:00 PM

**Agenda:**

Please put an issue on the agenda for our calls (send an e-mail before) if you want to.

* CH Core
   * CH Core Address [#422](https://github.com/hl7ch/ch-core/issues/422)
   * https://github.com/hl7ch/ch-core/issues/398

* CH Term
   * check https://github.com/hl7ch/ch-term/issues

* CH Consent R5 backport - waiting for extension package

* Meetings/Events 
   * Next telco: 11.3.2026
   * [Save the date: HL7-IHE-Day](https://www.hl7.ch/de/aktuell/veranstaltungen/save-the-date-hl7-ihe-tag-2026/): 30.04.2026, Olten

* AOB
   * 

* Participants: Daniel Ratschiller, Dmytro Rud, Fabian Schwarzer, Gabriel Hess, Marco Wedekind, Oliver Egger, Patrick Jolo, Robert Hauck, Roeland Luykx, Stephanie Widauer, Quentin Ligier

### Wed, 28.01.2026, 2:00 PM - 3:00 PM

**Agenda:**

Please put an issue on the agenda for our calls (send an e-mail before) if you want to.

* CH Core
   * CH Core Address [#422](https://github.com/hl7ch/ch-core/issues/422)
   * Reopened BFS ValueSet Binding topics: https://github.com/hl7ch/ch-core/issues/398

* CH Term
   * check https://github.com/hl7ch/ch-term/issues

* CH Consent R5 backport - waiting for extension package

* Meetings/Events 
   * Next telco: 25.2.2026
   * [Save the date: HL7-IHE-Day](https://www.hl7.ch/de/aktuell/veranstaltungen/save-the-date-hl7-ihe-tag-2026/): 30.04.2026, Olten


* Participants: Quentin Ligier, Alexander Röck, Andreas Unseld, Daniel Vazquez Rivera, Daniel Ratschiller, David M. Richter, Dmytro Rud, Fabian Schwarzer, Oliver Egger, Patrick Jolo, Rukshan Ranatunge, Walter Wellauer, Yolanda Sabuco


### Wed, 14.01.2026, 2:00 PM - 3:00 PM

**Agenda:**

Please put an issue on the agenda for our calls (send an e-mail before) if you want to.

* Introduction, Planning 2026
  * Potential planing for ballot 2026 (publication by end of May): 
      - CH Core
      - CH EMED, CH VACD and CH EPREG as potential candidates, 2 potential new Emergency Passport and Children Heatlh booklet (from eHS)
      - CH EMS from IVR to be clarified
      - Digisanté CH EPL to be clarified

* CH Core
   * CH Core Address [#422](https://github.com/hl7ch/ch-core/issues/422)

* CH Term
   * check https://github.com/hl7ch/ch-term/issues

* CH Consent R5 backport - waiting for extension package

* Meetings/Events 
   * Next telco: 28.1.2026
   * [Save the date: HL7-IHE-Day](https://www.hl7.ch/de/aktuell/veranstaltungen/save-the-date-hl7-ihe-tag-2026/): 30.04.2026, Olten

* Participants
   * Daniel Vazquez Rivera, Gabriel Hess, Marcel Hanselmann, Michael Rebsamen, Patrick Jolo, Yolanda Sabuco, Oliver Egger, Quentin Ligier

