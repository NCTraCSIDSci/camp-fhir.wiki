## What is included in the Graphical User Interface

If you have experience with JSON and would prefer to edit and run CAMP FHIR from a terminal that documentation is available under [CAMPFHIR Command Line](https://github.com/NCTraCSIDSci/camp-fhir/wiki/CAMPFHIR-Command-Line). 

CAMP FHIR Graphical User Interface (GUI) is essentially an [Eclipse](https://www.eclipse.org/home/whatis/) workspace, with two modules included in the workspace 1) CAMP FHIR, that transforms relational structures into FHIR format and 2) [DBeaver](https://dbeaver.io/about/), a universal database tool used for manipulating the source data and creating the relational structures for CAMP FHIR to transform. 

## Application Sub-components

There are 3 main sections in the application:
1. User Workspace – This space will change depending on the context of the user’s activity. It could be a SQL coding windows, a table explorer, or editable grid for manipulating data.
2. Database Navigator Pane – This area allows users to explore database objects and take action on those object with contextual menus (right click objects for actions). There are 3 database schemas that come with this release of CAMP FHIR. PUBLIC is a open space for users to edit objects as needed, OMOP which is the OMOP database, and CAMPFHIR which holds objects used by CAMP FHIR transformation tools. The default user: ‘demo; (password: ‘demo’) has full permissions to all schemas and objects.
3. CAMP FHIR Configuration - The area provides an interface to configure CAMP FHIR. It allows you to setup a database connection, csv connection, or FHIR files for ingestion into CAMP FHIR and to provide a location for CAMPFHIR to write output.

![image](https://github.com/NCTraCSIDSci/camp-fhir/assets/10365411/64d3a434-a0c6-4c3d-a7f6-cb2706217dc2)

## Running CAMP FHIR from GUI

The CAMPFHIR panel in our GUI allows you to edit the configuration of CAMP FHIR (pictured below). Here you will specify your database connections, output/input folders, file type and resources that you want to process. This includes specifying if whether you want to convert from FHIR to a relational schema or from a relational schema to FHIR. When you are ready clicking `Run CAMPFHIR` will run CAMPFHIR against the configurations that you have set.

![image](https://github.com/NCTraCSIDSci/camp-fhir/assets/10365411/deb0db94-5809-40a2-8c3c-55ed05c4327b)

