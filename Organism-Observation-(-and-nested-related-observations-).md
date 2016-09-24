#### This Profile on Observation defines the Observation of Organism(s) isolated for a culture.

The point of a culture is isolate and identify the bug(s) in a specimen.  This profile represents the finding (isolation of) a organism as well as the links to related observatins on the isolated organism such as colony count, growth characteristics and susceptibility results.

**Based on [DAF-Core/US-Core](http://hl7.org/FHIR/us/daf/2016Sep/daf-core-resultobs.html)  plus additional  [USlab (LRI)](http://hl7.org/fhir/uslab/uslab-obscode.html) and *US-Core Micro Report constraints* (in italics):**


Each Other Observation must include:

1.  a status
1.  a category code of ‘laboratory’
   -   *micro category code as translation*
1.  a LOINC code, if available, which tells you what is being measured   
1.  *performing organization*
1.  a patient
1.  a result value and, if the result value is a numeric quantity, a standard UCUM unit

**Each Observation must include: [must support](http://hl7.org/FHIR/us/daf/2016Sep/daf-core.html):**

(stuff from LRI OBX and OBR)

1.  an identifier (Filler/Placer) - *Discuss whether this is a must support - not an LRI requirement*
1.  a time indicating when the specimen was collected 
1.  a time indicating when the measurement was reported
1.  the specimen
1.  a specimen rejection reason  *This is really a data absent reason and should go there instead of an extension on Obs - consider a DAR profile*

**Terminology considerations** ( note need help from community to work these out)

This uses the same set of codes that are found in the [microreport profile](2.-Micro-Report)



#### View [US-Core Organism StructureDefinition](../blob/master/resources/sds/gramstain-component.xml)
