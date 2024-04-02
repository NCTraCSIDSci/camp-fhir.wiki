## What is Fieldset Mapping?

FieldSet mapping is the translation of a given common data model field,i.e. birth date in OMOP Common Data Model is BIRTH_DATETIME and the equivalent field (or node) in HL7 FHIR is birthDate. In FieldSet mapping, CAMPFHIR has to know that BIRTH_DATETIME = birthDate, and while it may appear obvious to a human, those 2 fields are syntactically different. Additionally, we handle formatting and conditional logic in the FieldSet mapping stage.

CAMPFHIR handles FieldSet mapping using a relational database management system (RDBMS) by offering database VIEWS that users run inside their RDBMS, likely the same database that hosts a user’s common data model. We call these VIEWS of each HL7 FHIR resource ‘relational FHIR.’ A relational FHIR table is very wide (many columns) as it serves as a placeholder for each possible node in a FHIR resource. It is recommended to assay what data is available to map from, rather than examining each FHIR node.

In this guide we are going to do FieldSet mapping for the FHIR resource ‘[Patient](https://hl7.org/fhir/R4B/patient.html)’. The outcome of FieldSet mapping is a new database object, whether VIEW or a TABLE is up to the user, but most of this work will be done using SQL code. In our example, we can assess the PERSON table and pick out the column in which we have information to perform FieldSet mapping. 

## Mapping Example

To start we are going to assess the OMOP.Person and determine if a source column can be mapped to a FHIR node. We can quickly see that many columns are skipped for either not having data, or not applicable to a FHIR node.

|     SOURCE COLUMN                  |     Sample Data                |     Action    |     FHIR Node                       |     CAMPFHIR Column Name     |
|------------------------------------|--------------------------------|---------------|-------------------------------------|------------------------------|
|     PERSON_ID                      |     1                          |     Map       |     Patient.ID                      |     id                       |
|     GENDER_CONCEPT_ID              |     8507                       |     Map       |     Patient.Gender                  |     Pnt_Gender               |
|     YEAR_OF_BIRTH                  |     1981                       |     Skip      |                                     |                              |
|     MONTH_OF_BIRTH                 |     1                          |     Skip      |                                     |                              |
|     DAY_OF_BIRTH                   |     7                          |     Skip      |                                     |                              |
|     BIRTH_DATETIME                 |     1981-01-07 00:00:00.000    |     Map       |     Patient.BirthDate               |     Pnt_BirthDt              |
|     DEATH_DATE*                    |     2003-05-26                 |     Map       |     Patient.DeceasedDateTimeType    |     Pnt_DeceasedDtTimeTyp    |
|     RACE_CONCEPT_ID                |     8527                       |     Map       |     Patient.Race.X                  |     Pnt_Race                 |
|     ETHNICITY_CONCEPT_ID           |     38003563                   |     Map       |     Patient.Ethnicity.X             |     Pnt_Eth                  |
|     LOCATION_ID                    |     [NULL]                     |     Skip      |                                     |                              |
|     PROVIDER_ID                    |     [NULL]                     |     Skip      |                                     |                              |
|     CARE_SITE_ID                   |     [NULL]                     |     Skip      |                                     |                              |
|     PERSON_SOURCE_VALUE            |     [NULL]                     |     Skip      |                                     |                              |
|     GENDER_SOURCE_VALUE            |     M                          |     Skip      |                                     |                              |
|     GENDER_SOURCE_CONCEPT_ID       |     8507                       |     Skip      |                                     |                              |
|     RACE_SOURCE_VALUE              |     [NULL]                     |     Skip      |                                     |                              |
|     RACE_SOURCE_CONCEPT_ID         |     [NULL]                     |     Skip      |                                     |                              |
|     ETHNICITY_SOURCE_VALUE         |     [NULL]                     |     Skip      |                                     |                              |
|     ETHNICITY_SOURCE_CONCEPT_ID    |     [NULL]                     |     Skip      |                                     |                              |

## OMOP Person Table SQL Table

Using the mappings that we did above, we then convert that logic into SQL code that we can run in our database. An example of this is shown below for the OMOP Person Table. The data is initially landed into a relational FHIR format. The SQL code for setting up this relational format is [here](https://github.com/NCTraCSIDSci/camp-fhir/tree/master/CAMP-FHIR/src/main/resources/SQL/ResourceSQL)

```sql
CREATE OR REPLACE VIEW OMOP.PERSON 
AS
SELECT
    ROW_NUMBER() OVER (ORDER BY "ID") AS "PERSON_ID",
    CAST("CMV1"."LOCAL_IN_CODE" AS INTEGER) AS "GENDER_CONCEPT_ID",
    EXTRACT(YEAR FROM FORMATDATETIME(PARSEDATETIME(REPLACE("CVP"."PNT_BIRTHDT", '"', ''), 'EEE, d MMM yyyy HH:mm:ss z', 'en', 'GMT'), 'yyyy-MM-dd HH:mm:ss', 'en', 'GMT')) AS "YEAR_OF_BIRTH",
    EXTRACT(MONTH FROM FORMATDATETIME(PARSEDATETIME(REPLACE("CVP"."PNT_BIRTHDT", '"', ''), 'EEE, d MMM yyyy HH:mm:ss z', 'en', 'GMT'), 'yyyy-MM-dd HH:mm:ss', 'en', 'GMT')) AS "MONTH_OF_BIRTH",
    EXTRACT(DAY FROM FORMATDATETIME(PARSEDATETIME(REPLACE("CVP"."PNT_BIRTHDT", '"', ''), 'EEE, d MMM yyyy HH:mm:ss z', 'en', 'GMT'), 'yyyy-MM-dd HH:mm:ss', 'en', 'GMT')) AS "DAY_OF_BIRTH",
    CAST(FORMATDATETIME(PARSEDATETIME(REPLACE("CVP"."PNT_BIRTHDT", '"', ''), 'EEE, d MMM yyyy HH:mm:ss z', 'en', 'GMT'), 'yyyy-MM-dd', 'en', 'GMT') AS TIMESTAMP) AS "BIRTH_DATETIME",
    CAST("CMV2"."LOCAL_IN_CODE" AS INTEGER) AS "RACE_CONCEPT_ID",
    CAST("CMV3"."LOCAL_IN_CODE" AS INTEGER) AS "ETHNICITY_CONCEPT_ID",
    NULL AS "LOCATION_ID",
    NULL AS "PROVIDER_ID",
    NULL AS "CARE_SITE_ID",
    "CVP"."ID" AS "PERSON_SOURCE_VALUE",
    "CVP"."PNT_GENDER" AS "GENDER_SOURCE_VALUE",
    NULL AS "GENDER_SOURCE_CONCEPT_ID",
    "CVP"."PNT_RACE_DISPLAY" AS "RACE_SOURCE_VALUE",
    "CVP"."PNT_RACE" AS "RACE_SOURCE_CONCEPT_ID",
    "CVP"."PNT_ETH_DISPLAY" AS "ETHNICITY_SOURCE_VALUE",
    "CVP"."PNT_ETH" AS "ETHNICITY_SOURCE_CONCEPT_ID"
FROM "CAMPFHIR"."PATIENT" "CVP"
LEFT OUTER JOIN "CAMPFHIR"."CAMPFHIR_MAPPING_VALUESET" "CMV1"
    ON ("CMV1"."LOCAL_COLUMN" = 'gender_concept_id')
    AND ("CVP"."PNT_GENDER" = "CMV1"."FHIR_OUT_CODE")
LEFT OUTER JOIN "CAMPFHIR"."CAMPFHIR_MAPPING_VALUESET" "CMV2"
    ON ("CMV2"."LOCAL_COLUMN" = 'race_concept_id')
    AND ("CVP"."PNT_RACE" = "CMV2"."FHIR_OUT_CODE")
LEFT OUTER JOIN "CAMPFHIR"."CAMPFHIR_MAPPING_VALUESET" "CMV3"
    ON ("CMV3"."LOCAL_COLUMN" = 'ethnicity_concept_id')
    AND ("CVP"."PNT_ETH" = "CMV3"."FHIR_OUT_CODE");
```

