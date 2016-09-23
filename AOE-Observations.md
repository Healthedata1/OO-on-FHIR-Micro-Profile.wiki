#### This Profile on Observation defines the "Ask at Order (AOE)" observations for a culture.

AOEs can result in a variety of observations including coded, numeric and date responses. The Terminology refers to an initial valueset drafted by the [EDOS}(http://www.hl7.org/documentcenter/public/standards/dstu/V2_IG_LTCF_R2_DSTU_R2_2015SEP.pdf) workgroup. The pattern is assumed to be  one to many simple observations for each AOE.  The category 'AOE' is required for these observations in addtition to the micro and lab categories. 

**Based on [DAF-Core/US-Core](http://hl7.org/FHIR/us/daf/2016Sep/daf-core-resultobs.html)  plus additional  [USlab (LRI)](http://hl7.org/fhir/uslab/uslab-obscode.html) and *US-Core Micro Report constraints* (in italics):**


Each AOE Observation must include:

1.  a status
1.  a category code of ‘laboratory’
   -   *micro category code as translation*
1. *a category code of 'AOE'* (  this is currently implemented as a translation - THIS IS WRONG BUT Currently US_core observation is limited to 1..1 - need to update the US-Core before can repeat - made a ballot comment to change this)
1.  a LOINC code, if available, which tells you what is being measured   
1.  *performing organization*
1.  a patient
1.  a result value and, if the result value is a numeric quantity, a standard UCUM unit

**Each AOE must include: [must support](http://hl7.org/FHIR/us/daf/2016Sep/daf-core.html):**

(stuff from LRI OBX and OBR)

1.  an identifier (Filler/Placer) - *Discuss whether this is a must support - not an LRI requirement*
1.  a time indicating when the specimen was collected - *discuss if needed for AOEs*
1.  a time indicating when the measurement was reported - *discuss if needed for AOEs*


**Terminology considerations** ( note need help from community to work these out)

For `Observation.code`  - [extensible binding](http://hl7-fhir.github.io/terminologies.html#extensible) to [list of AOEs from  EDOS](http://www.hl7.org/documentcenter/public/standards/dstu/V2_IG_LTCF_R2_DSTU_R2_2015SEP.pdf)

- View [US-Core Gram Stain Codes Value Set](https://github.com/Healthedata1/OO-on-FHIR-Micro-Profile/blob/master/resources/valuesets/valueset-gramstain-codes.xml)

*NOTE: Specific AOEs may have specific answer lists as well.*

#### View [US-Core AOE StructureDefinition](../blob/master/resources/sds/gramstain-component.xml)
