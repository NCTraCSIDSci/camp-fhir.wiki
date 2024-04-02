## What is the Command Line Version?

The command line version of CAMP FHIR contains the following assets:

![image](https://github.com/NCTraCSIDSci/camp-fhir/assets/10365411/ef9ba767-2838-47dc-9965-37e9a87959cd)

The majority of the files found in this release are to aid in the creation of a database schema that can be used to run CAMP FHIR (Patient.sql, Encounter.sql, etc.). Testing FHIR data (TESTING_DATA) and a test database (OMOP_H2.db.mv.db) is also provided to demonstrate how to use CAMP FHIR. The important files for running CAMP FHIR from a terminal are CAMPFHIR.jar and config.json

1. CAMPFHIR.jar: This is a fat jar file which contains all of the dependencies and code needed to run CAMP FHIR from any machine or OS. 
2. config.json: This is the configuration file that the user will edit to provide the configurations that CAMP FHIR needs to run. These include the input or output configurations for the database you are using and the folder where FHIR data should be read from or written to. 
