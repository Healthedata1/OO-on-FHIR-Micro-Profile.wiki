Welcome to the OO-on-FHIR-Micro-Profile wiki!

##Assumptions

1. Profile on [USLab] which is a profile on [US-core Observation] and [US-Core DiagnosticReport]
1. Use [LRI] to inform
1. Use existing [FHIR example] to inform
   -  ![FHIR micro example diagram]
1. Other input...




##Simple summary of mandatory and must support elements

###[DiagnosticReport]

each micro report must include a  ( from [US-Core DiagnosticReport])

* a status
* a category code of ‘LAB’
* a code (preferably a LOINC code) which tells you what is being measured
* a patient
* a time indicating when the measurement was taken
* a time indicating when the measurement was reported
* who issues the report
* at least one result (an Observation reference)

each micro report [must support]:

###[Observation]



##Simple summary of search requirements



[USLab]: http://hl7.org/fhir/uslab/uslab.html
[Observation]: http://hl7-fhir.github.io/observation.html
[US-core Observation]: http://hl7.org/FHIR/us/daf/2016Sep/daf-core-diagnosticreport.html
[DiagnosticReport]: http://hl7-fhir.github.io/diagnosticreport.html
[US-Core DiagnosticReport]: http://hl7.org/FHIR/us/daf/2016Sep/daf-core-resultobs.html
[LRI]: http://www.hl7.org/implement/standards/product_brief.cfm?product_id=279
[FHIR micro example diagram]: http://healthedatainc.com/go-ftp/culture%20with%20susc%20fhir%20diagram.png
[FHIR example]:  http://hl7-fhir.github.io/diagnosticreport-micro1.html
[must support]:http://hl7.org/FHIR/us/daf/2016Sep/daf-core.html#definitions-interpretations-and-requirements-common-to-all-daf-actors
