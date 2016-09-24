#### This Profile on Observation defines any other observations not otherwise listed for a culture.

labs can report a variety of other observations for a micro report. Many of these fall into the generic other category.

**Based on [DAF-Core/US-Core](http://hl7.org/FHIR/us/daf/2016Sep/daf-core-resultobs.html)  plus additional  [USlab (LRI)](http://hl7.org/fhir/uslab/uslab-obscode.html) and *US-Core Micro Report constraints* (in italics):**


Each Other Observation must include:

1.  a status
1.  a category code of ‘laboratory’
   -   *micro category code as translation*
1.  a LOINC code, if available, which tells you what is being measured   
1.  *performing organization*
1.  a patient
1.  a result value and, if the result value is a numeric quantity, a standard UCUM unit

**Each AOE must include: [must support](http://hl7.org/FHIR/us/daf/2016Sep/daf-core.html):**

(stuff from LRI OBX and OBR)

1.  an identifier (Filler/Placer) - *Discuss whether this is a must support - not an LRI requirement*
1.  a time indicating when the specimen was collected 
1.  a time indicating when the measurement was reported1.
1.  the specimen
1.  a specimen rejection reason  *This is really a data absent reason and should go there instead of an extension on Obs - consider a DAR profile*


**Terminology considerations** ( note need help from community to work these out)

none

#### View [US-Core Micro Other StructureDefinition](../blob/master/resources/sds/other-observation.xml)
