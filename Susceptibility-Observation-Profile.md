####This Observation profile defines the Susceptiblity Measurement reported as a minimal inhibitory concentration (MIC)**

Susceptibility results are commonly reported as the minimal inhibitory concentration (MIC), which is the lowest concentration of drug that inhibits the growth of the organism. Reports typically contain a quantitative result in µg/mL and a qualitative interpretation. The interpretation usually categorizes each result as susceptible (S), intermediate (I), resistant (R), sensitive-dose dependent (SD), or no interpretation (NI).(http://emedicine.medscape.com/article/2103786-overview) Other method of reporting antibacterial susceptibility may be used as well and may require additional profiles or modifications to this one.


**Based on [DAF-Core/US-Core](http://hl7.org/FHIR/us/daf/2016Sep/daf-core-resultobs.html)  plus additional  [USlab (LRI)](http://hl7.org/fhir/uslab/uslab-obscode.html) and *US-Core Micro Report constraints* (in italics):**

Each Observations must include:

1.  a status
1.  a category code of ‘laboratory’
   -   *micro category code as translation*
1.  a LOINC code for the MIC measurement.
1.  a patient
1.  *performing organization*
1.  a numeric result value or a reason if there are no values
 

   
**Each micro atomic observation [must support](http://hl7.org/FHIR/us/daf/2016Sep/daf-core.html):**

(stuff from LRI OBX and OBR)

1.  an identifier (Filler/Placer) - Discuss whether this is a must support - not an LRI requirement
1.  a time indicating when the specimen was collected
1.  a time indicating when the measurement was reported
1.  the specimen
1.  a specimen rejection reason This is really a data absent reason and should go there instead of an extension on Obs - consider a DAR profile
1.  a reference range
1.  a coded interpretation of the result

**Terminology considerations** ( note need help from community to work these out)

1. The set of LOINC codes for MIC measurements


- View [US-Core MIC Value Set](https://github.com/Healthedata1/OO-on-FHIR-Micro-Profile/blob/master/resources/valuesets/valueset-mic.xml)


2. For the concepts representing the possible interpretations use a subset of the [Observation Interpretation Codes](http://hl7-fhir.github.io/valueset-observation-interpretation.html):
- susceptible (S)
- intermediate (I)
- resistant (R)
- sensitive-dose dependent (SDD)
- no interpretation (NI)  (nullflavor) 

- View [US-Core MIC Interpreation Value Set](https://github.com/Healthedata1/OO-on-FHIR-Micro-Profile/blob/master/resources/valuesets/valueset-mic-interpretation.xml)


#### View [US-Core Organism StructureDefinition](../blob/master/resources/sds/organism-observation.xml)
