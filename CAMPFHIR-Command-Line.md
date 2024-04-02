## What is the Command Line Version?

The command line version of CAMP FHIR contains the following assets:

![image](https://github.com/NCTraCSIDSci/camp-fhir/assets/10365411/ef9ba767-2838-47dc-9965-37e9a87959cd)

The majority of the files found in this release are to aid in the creation of a database schema that can be used to run CAMP FHIR (Patient.sql, Encounter.sql, etc.). Testing FHIR data (TESTING_DATA) and a test database (OMOP_H2.db.mv.db) is also provided to demonstrate how to use CAMP FHIR. The important files for running CAMP FHIR from a terminal are CAMPFHIR.jar and config.json

1. CAMPFHIR.jar: This is a fat jar file which contains all of the dependencies and code needed to run CAMP FHIR from any machine or OS. 
2. config.json: This is the configuration file that the user will edit to provide the configurations that CAMP FHIR needs to run. These include the input or output configurations for the database you are using and the folder where FHIR data should be read from or written to. The details of the configurations needed are outlined below. 

## CAMP FHIR Configuration File

If you are planning on using relational data for your input you will need to enter the input database details (denoted by an initial i) and output folder location and file type (denoted by an initial o). If you instead are planning on consuming FHIR you should enter the details for the input folder and file type (denoted by an initial i) and the output database connection details (denoted by an inital o). Please note that database must be setup and your data mapped to the relational form of FHIR detailed here before you can proceed. The details of how to perform that mapping process is laid out in our wiki here: [fieldset mapping](https://github.com/NCTraCSIDSci/camp-fhir/wiki/Fieldset-Mapping) and 

```json
{
	"iSqldialects":"The SQL Dialect of the database that you are using to input data into CAMPFHIR",
	"iSqlDriverClass":"The SQL Driver Class of the database that you are using to input data into CAMPFHIR",
	"iDburl":"The JDBC URL of the database that you are using to input data into CAMPFHIR",
	"iDbusername":"The username for the database that you are using to input data into CAMPFHIR",
	"iDbpassword":"The password of the database that you are using to input data into CAMPFHIR",
	"schema": "The schema where the data is stored in you database.",
	"iInputfolder":"",
	"iFileType":"",
	"oSqldialects":"",
	"oSqlDriverClass" : "",
	"oDburl":"",
	"oDbusername":"",
	"oDbpassword":"",
	"oFileType":"json",
	"oOutputfolder":"./FHIR_OUTPUT",
	"resource":"Patient",
	"oPartition":"1000"	
}
```




