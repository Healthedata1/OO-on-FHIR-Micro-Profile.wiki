**This Observation profile defines the Susceptiblity Measurement for a MIC**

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
