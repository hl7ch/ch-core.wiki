## 1. Swiss IG's
### IG Template
Use the HL7 Switzerland IG template for IG Publisher as outlined [here](https://github.com/hl7ch/ig-template).   

### Publication on fhir.ch
If you publish an IG that has been **balloted by HL7 Switzerland**, please note the following requirements:
* Add a 'STU Note' box on the index.html page (see example [here](http://build.fhir.org/ig/hl7ch/ch-emed/branches/master/index.html)).
* Provide a 'Change Log' with all the significant changes, open and closed issues from the ballot, linked in the STU Note box (see example [here](http://build.fhir.org/ig/hl7ch/ch-emed/branches/master/changelog.html)).
* Add the 'HL7 Switzerland' and 'FHIR' logo to the IG, see [note](https://github.com/hl7ch/ig-template/blob/master/README.md#note-on-hl7fhir-logos).
* The IG repository is hosted under https://github.com/hl7ch.
* On http://fhir.ch the IG is linked in the section 'Swiss Implementation Guides _by [HL7 Switzerland](https://www.hl7.ch/)_'.

## 2. Use of 'Must Support'

Current proposal to describe the usage of 'Must Support' in Swiss dependent IG's if a more specific 'Must Support' usages is not defined:
- If a Minimal Data Set is provided by IPAG or IPS, those elements should be also defined as 'Must Support' in Swiss IG's.
- The behaviour should be considered from IHE with the use of R2 as defined in [Appendix Z](https://profiles.ihe.net/ITI/TF/Volume2/ch-Z.html#z.10-profiling-conventions-for-constraints-on-fhir):
R2 Required if known. If the sending application has data for the element, it is required to populate the element with a non-empty value. If the value is not known, the element may be omitted. A receiving application may ignore the information conveyed by the element. A receiving application shall not raise an error solely due to the presence or absence of the element. 

[Issue #99](https://github.com/hl7ch/ch-core/issues/99)

## 3. Reference to CH Core and/or CH EPR Core profiles?

All references which are not defined as a datatype the relationship to CH Core has to be profiled or it has to be made explicit if there is a reason. [Reference](https://github.com/hl7ch/ch-core/pull/108#issuecomment-814906508)

CH EPR Core profiles are additional constraints on the [CH Core profiles](http://fhir.ch/ig/ch-core/profiles.html) if the resources are used within the document exchange formats in the context of the Swiss Electronic Patient Record (EPR). In EPR exchange documents (bundles) the **Composition** resource should refer to EPR core profiles for e.g. [EPR PractitionerRole](http://fhir.ch/ig/ch-core/StructureDefinition-ch-core-practitionerrole-epr.html), [EPR Practitioner](http://fhir.ch/ig/ch-core/StructureDefinition-ch-core-practitioner-epr.html), [EPR Patient](http://fhir.ch/ig/ch-core/StructureDefinition-ch-core-practitionerrole-epr.html), [EPR Organization](http://fhir.ch/ig/ch-core/StructureDefinition-ch-core-organization-epr.html) etc. In all other profiled resources, even if the profile is used within the EPR exchange formats, references to CH core profiles should be used as a target profile (not using the EPR constraints), in that way the profiles can be reused within CH Core or dependent implementation guides (e.g. a [MedicationStatement in the Medication Card](http://fhir.ch/ig/ch-emed/StructureDefinition-ch-emed-medicationstatement-card-definitions.html#MedicationStatement.subject) has in the subject a targetProfile with CH Core Patient). 

(Reference [Wed, 21.04.2021 Telco HL7.ch](https://github.com/hl7ch/ch-core/wiki#wed-21042021-telco-hl7ch-fhir-work-group-200-pm---300-pm))