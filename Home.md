Welcome to the OO-on-FHIR-Micro-Profile wiki!

This focus of this document is to outline the approach for [Lab reporting of culture and sensitivity results] using [FHIR].  It is specific to US Realm lab reporting.  however the patterns described are universal and can be applied to the core ( international ) FHIR specification.


##Assumptions

1. Profile on [USLab] which is a profile on [US-core Observation] and [US-Core DiagnosticReport]
1. Use [LRI] to inform
1. Use existing [FHIR example] to inform
   -  ![FHIR micro example diagram]
1. Other input...




##Simple summary of mandatory and must support elements

###Overview:

[DiagnosticReport]  is the 'entry point' for reporting and receiving micro and susceptibility results  [Observation] is used to both nest the susceptibility results for micro and report the atomic results.

The DiagnosticReport references Observation panel(s) for each organism isolated.  Each Observation panel references related Observations which
  - identify the organism
  - (optionally) record other measurements such as a gram stain
  - records the antibacterial susceptibility measurements with another (nested) Observation panel which references related Observations that records the susceptibility measurements.


### [See FHIR Logical model with mapping to V2 and LRI]


Other conformance items to consider:

1. Terminology
 - create C&S valueset(s) with extensible binding for coded elements
1. Server and Client requirements:
 - require _includes here
 
### [FHIR Example Using the example in LRI R2 IG]

Profile list:  The following profile on Observation and DiagnosticReport would be used for reporting micro and susceptibility reports.

Profile|Derived from|Core Resource
---|---|---
Micro Report|[US-Core DiagnosticReport],[USLAB DiagnosticReport]|DiagnosticReport
Micro Observation Panel|[US-Core Observation],[USLAB Observation Panel]|Observation
Micro Coded Observations|[US-Core Observation],[USLAB Coded Observation]|Observation
Micro Numeric Observations|[US-Core Observation],[USLAB Numeric Observation]|Observation
Micro ABX Susceptibility Observation Panel|[US-Core Observation],[USLAB Observation Panel]|Observation
Micro ABX Susceptibility Coded Observations|[US-Core Observation],[USLAB Coded Observation]|Observation
Micro ABX Susceptibility Numeric Observations|[US-Core Observation],[USLAB Numeric Observation]|Observation


**Micro Report**

Each Micro Report must include 

1.  a status
1.  a identifier (Filler)
1.  a category code of ‘LAB’
   -  (micro category code as translation?)
1.  a code (preferably a LOINC code) which tells you what is being measured
1.  a patient
1.  a time indicating when the specimen was collected
1.  a time indicating when the measurement was reported
1.  who issued the report
1.  at least one result
  - (a reference to "Micro Observation Panel Profile")
  - (for a final)
1.  The request(order) for the test


Each micro report [must support]:

(stuff from LRI OBR and ORU)

1.  an identifier (Placer)
1.  the specimen
1.  A conclusion code
1.  coded diagnosis
1.  Formatted text report

**Observation Panels**

Each Micro Observation Panel and Micro ABX Susceptibility Observation Panel must include:

1.  a status
1.  an identifier (Filler)
1.  a category code of ‘laboratory’
   -   ?micro category code as translation?
1.  a category code of ‘result' or 'AOE'
1.  a LOINC code, if available, which tells you what is being measured   
1.  performing organization
1.  a patient
1.  related observations or a reason if there are no panel members
   -  reference to appropriate profiles for each type of observation panel



Each micro atomic observation [must support]:

(stuff from LRI OBX and OBR)

1.  an identifier (Placer)
1.  a time indicating when the specimen was collected
1.  a time indicating when the measurement was reported
1.  the specimen
1.  a specimen rejection reason
1.  a reason if there are no panel members


**'Simple' Observations**

Each Micro (ABX Susceptibility) Coded Observations and Micro (ABX Susceptibility) Numeric Observations must include:

1.  a status
1.  an identifier (Filler)
1.  a category code of ‘laboratory’
   -   ?micro category code as translation?
1.  a category code of ‘result' or 'AOE'
1.  a LOINC code, if available, which tells you what is being measured
1.  a patient
1.  performing organization
1.  a coded or numeric result value or a reason if there are no values
 

   
Each micro atomic observation [must support]:

(stuff from LRI OBX and OBR)

1.  an identifier (Placer)
1.  a time indicating when the specimen was collected
1.  a time indicating when the measurement was reported
1.  the specimen
1.  a specimen rejection reason
1.  a reference range 
1.  a coded interpretation of the result



[Lab reporting of culture and sensitivity results]: https://en.wikipedia.org/wiki/Antibiotic_sensitivity
[FHIR]: http://hl7-fhir.github.io
[USLab]: http://hl7-fhir.uslab/uslab.html
[Observation]: http://hl7-fhir.github.io/observation.html
[US-core Observation]: http://hl7.org/FHIR/us/daf/2016Sep/daf-core-diagnosticreport.html
[USLAB Observation Panel]: http://hl7.org/fhir/uslab/uslab-obspanel.html
[USLAB Coded Observation]: http://hl7.org/fhir/uslab/uslab-obscode.html
[USLAB Numeric Observation]: http://hl7.org/fhir/uslab/uslab-obsquantity.html
[DiagnosticReport]: http://hl7-fhir.github.io/diagnosticreport.html
[US-Core DiagnosticReport]: http://hl7.org/FHIR/us/daf/2016Sep/daf-core-resultobs.html
[USLAB DiagnosticReport]: http://hl7.org/fhir/uslab/uslab-dr.html
[LRI]: http://www.hl7.org/implement/standards/product_brief.cfm?product_id=279
[FHIR micro example diagram]: http://healthedatainc.com/go-ftp/culture%20with%20susc%20fhir%20diagram.png
[FHIR example]:  http://hl7-fhir.github.io/diagnosticreport-micro1.html
[must support]:http://hl7.org/FHIR/us/daf/2016Sep/daf-core.html#definitions-interpretations-and-requirements-common-to-all-daf-actors
[FHIR Example Using the example in LRI R2 IG]: (http://healthedatainc.com/go-ftp/publish/diagnosticreport-lri-example.html)
[See FHIR Logical model with mapping to V2 and LRI]: (http://healthedatainc.com/go-ftp/publish/microsusc.html)