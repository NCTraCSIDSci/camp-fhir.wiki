## What is Value-set Mapping?

ValueSet mapping is the translation of a given common data model value,i.e. an Ambulatory Visit encounter type (field ENC_TYPE) in OMOP CDM is concept_code ‘OP’ (concept_id = 9202), and the equivalent value (or code) in HL7 FHIR is 'AMB'. In ValueSet mapping, CAMPFHIR must know that OP=AMB. These mappings may be less obvious and require subject matter experts or other domain knowledge to recognize that these two values are semantically the same or similar.

CAMPFHIR handles ValueSet mapping using YOUR relational database management system (RDBMS) by offering database TABLES that users run inside their RDBMS, likely the same database that hosts a user’s common data model. Below we will walk through a mapping example using the demo data that we provide as part of our releases.

## CAMPFHIR Mapping Table
In the CAMPFHIR Workspace, the schema ‘CAMPFHIR’ contains a table named ‘CAMPFHIR_MAPPING_VALUESET’ this is the table that FieldSet Mapping Views should be joined to for value code mappings. An example on how to create this table is available for PCORnet [here.](https://raw.githubusercontent.com/NCTraCSIDSci/camp-fhir/master/scripts/Postgres/CAMPFHIR_Mapping_ValueSet_Pcornet_Postgres.sql) While some values may appear to semantically match (PERSON.GENDER for example), using the CAMPFHIR.CAMPFHIR_MAPPING_VALUESET table allows that code to expand with additional metadata needed by FHIR.  Let us look at an example of gender mapping from OMOP.PERSON:

|     GENDER_CONCEPT_ID    |     GENDER_SOURCE_CONCEPT_ID    |     GENDER_SOURCE_VALUE    |
|--------------------------|---------------------------------|----------------------------|
|     8507                 |     8507                        |     M                      |
|     8532                 |     8532                        |     F                      |

We can see from this data, that we have two rows that represent gender, with three columns of options to map. We only need 1 source column for mapping. While it may be tempting (and perhaps acceptable) to choose GENDER_SOURCE_VALUE to map, the _SOURCE_ columns are more for data lineage than representing the intended value, which is GENDER_CONCEPT_ID. Note that this a feature benefit of the OMOP data model and user’s would choose the best source value from their data. An example of how the mapping for OMOP is provided below:

|     local_source       |     local_table    |     local_column    |     local_in_code    |     local_in_char    |     fhir_out_code    |     fhir_out_char    |     fhir_system                                    |     fhir_urn_oid_system    |     fhir_out_column    |     comments    |
|------------------------|--------------------|---------------------|----------------------|----------------------|----------------------|----------------------|----------------------------------------------------|----------------------------|------------------------|-----------------|
| OMOP                   | PERSON             | GENDER_CONCEPT_ID   | 8507                 | M                    |  male                | Male                 | http://hl7.org/fhir/ValueSet/administrative-gender | NULL                       | PAT_GENDER             |         NULL    |
| OMOP                   | PERSON             | GENDER_CONCEPT_ID   | 8532                 | F                    |         female       |         Female       | http://hl7.org/fhir/ValueSet/administrative-gender | NULL                       | PAT_GENDER             |         NULL    |

## Example SQL Mapping Code

### SQL INSERT STATEMENTS FOR OMOP GENDER_CONCEPT_ID MAPPING:
```sql
INSERT INTO CAMPFHIR.campfhir_mapping_valueset(local_source, local_table, local_column, local_in_code, local_in_char, fhir_out_code, fhir_out_char, fhir_system, fhir_urn_oid_system, fhir_out_column, comments)
  VALUES('OMOP', 'PERSON', 'GENDER_CONCEPT_ID', '8507', 'M', 'male', 'Male', 'http://hl7.org/fhir/ValueSet/administrative-gender', NULL, 'PAT_GENDER', 'OMOP_Connectathon')
;
```
```sql
INSERT INTO CAMPFHIR.campfhir_mapping_valueset(local_source, local_table, local_column, local_in_code, local_in_char, fhir_out_code, fhir_out_char, fhir_system, fhir_urn_oid_system, fhir_out_column, comments)
  VALUES('OMOP', 'PERSON', 'GENDER_CONCEPT_ID', '8532', 'F', 'female', 'Female', 'http://hl7.org/fhir/ValueSet/administrative-gender', NULL, 'PAT_GENDER', 'OMOP_Connectathon')
;
```

This is the basic process of mapping. In general, if a FHIR output requires a datatype that is an expanded set of information such as a [CodeableConcept](https://build.fhir.org/datatypes.html#CodeableConcept) or [ValueSet](https://build.fhir.org/valueset.html#valueset) (I’ve linked both these terms to HL7 FHIR documentation for more information) then adding the source values into the campfhir_mapping_valueset is likely necessary