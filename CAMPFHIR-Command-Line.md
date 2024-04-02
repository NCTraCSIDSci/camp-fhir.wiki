## What is the Command Line Version?

If you prefer to have a Graphical User Interface walk you through the process of configuring and running CAMPFHIR that documentation is available [here](https://github.com/NCTraCSIDSci/camp-fhir/wiki/CAMPFHIR-GUI).

The command line version of CAMP FHIR contains the following assets:

![image](https://github.com/NCTraCSIDSci/camp-fhir/assets/10365411/ef9ba767-2838-47dc-9965-37e9a87959cd)

The majority of the files found in this release are to aid in the creation of a database schema that can be used to run CAMP FHIR (Patient.sql, Encounter.sql, etc.). Testing FHIR data (TESTING_DATA) and a test database (OMOP_H2.db.mv.db) is also provided to demonstrate how to use CAMP FHIR. The important files for running CAMP FHIR from a terminal are CAMPFHIR.jar and config.json

1. CAMPFHIR.jar: This is a fat jar file which contains all of the dependencies and code needed to run CAMP FHIR from any machine or OS. 
2. config.json: This is the configuration file that the user will edit to provide the configurations that CAMP FHIR needs to run. These include the input or output configurations for the database you are using and the folder where FHIR data should be read from or written to. The details of the configurations needed are outlined below. 

## CAMP FHIR Configuration File

If you are planning on using relational data for your input you will need to enter the input database details (denoted by an initial i) and output folder location and file type (denoted by an initial o). If you instead are planning on consuming FHIR you should enter the details for the input folder and file type (denoted by an initial i) and the output database connection details (denoted by an inital o). Please note that database must be setup and your data mapped to the relational form of FHIR detailed here before you can proceed. The details of how to perform that mapping process is laid out in our wiki here: [fieldset mapping](https://github.com/NCTraCSIDSci/camp-fhir/wiki/Fieldset-Mapping) and [valueset mapping](https://github.com/NCTraCSIDSci/camp-fhir/wiki/Valueset-Mapping)

```json
{
	"iSqldialects":"The SQL Dialect of the database that you are using to input data into CAMPFHIR. Use this if changing data from relational format to FHIR",
	"iSqlDriverClass":"The SQL Driver Class of the database that you are using to input data into CAMPFHIR. Use this if changing data from relational format to FHIR",
	"iDburl":"The JDBC URL of the database that you are using to input data into CAMPFHIR. Use this if changing data from relational format to FHIR",
	"iDbusername":"The username for the database that you are using to input data into CAMPFHIR. Use this if changing data from relational format to FHIR",
	"iDbpassword":"The password of the database that you are using to input data into CAMPFHIR. Use this if changing data from relational format to FHIR",
	"schema": "The schema where the data is stored in you database. Use this if changing data from relational format to FHIR",
	"iInputfolder":"The folder where the FHIR data you want to convert into a relational format is stored. Use this if changing from FHIR to relational format.",
	"iFileType":"The file type where the FHIR data you want to convert into a relational format is stored. Use this if changing from FHIR to relational format.",
	"oSqldialects":"The SQL Dialect of the database that you are using to output data from CAMPFHIR. Use this if changing data from FHIR into a relational format.",
	"oSqlDriverClass" : "The SQL Driver Class of the database that you are using to output data from CAMPFHIR. Use this if changing data from FHIR into a relational format.",
	"oDburl":"The JDBC URL of the database that you are using to output data from CAMPFHIR. Use this if changing data from FHIR into a relational format.",
	"oDbusername":"The username of the database that you are using to output data from CAMPFHIR. Use this if changing data from FHIR into a relational format.",
	"oDbpassword":"The password of the database that you are using to output data from CAMPFHIR. Use this if changing data from FHIR into a relational format.",
        "oOutputfolder":"The folder where you would like CAMP FHIR to output FHIR data. Use this if changing from relational format to FHIR",
	"oFileType":"The file type of the FHIR data you would like CAMP FHIR to output. Use this if changing from relational format to FHIR",
	"resource":"The FHIR resource that you are looking to convert (i.e. Patient)",
	"oPartition":"The partition that you want CAMP FHIR to use. This allows you to break output into smaller chunks if the file size gets too large"	
}
```

## Running CAMPFHIR

To run CAMP FHIR after setting up database schema and configuration file, open a terminal and run `java -jar CAMPFHIR.jar`. This will run CAMP FHIR using the configuration file you provided and output data into either the database you specified or the folder you entered.

## CAMPFHIR Docker File

A Dockerfile is provided in the release. This is intended to show how one can CAMP FHIR to run within a Docker container rather than to provide a definitive configuration for using CAMP FHIR within Docker. You may need to edit the Dockerfile to suit the specific needs of your project.
```docker
FROM eclipse-temurin
COPY CAMPFHIR.jar CAMPFHIR.jar
COPY config.json config.json
RUN mkdir -p FHIR_OUTPUT
RUN mkdir -p TESTING_DATA
COPY FHIR_OUTPUT FHIR_OUTPUT
COPY TESTING_DATA TESTING_DATA
CMD ["java","-jar","CAMPFHIR.jar", "config.json"]
```

