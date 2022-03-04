# Introduction

PSI allows participant MPHD sub-grantees to electronically submit their data using a standard DHIS2 CSV data value format. Metadata UIDs used in your CSV should ideally refer to PSI's DHIS2 Data Elements and Cat Combo Options UIDs, or alternatively a UIDs mapping should be provided. See [DHIS2 CSV data value documentation](https://docs.dhis2.org/en/develop/using-the-api/dhis-core-version-236/data.html#webapi_data_values_csv) to learn about the DHIS2's CSV file conventions.

## Org Unit submission

If the facilities and districts that you will be reporting on do not already exists in PSI's main DHIS2 server, you will need to send your organisation unit tree, so PSI can set up the Organization Units in preparation for your data submission. We recommend that you use [this xlsx template.](https://github.com/psi-org/mphd/blob/main/Facility%20Template.xlsx) Please see [Organisation Unit Groups](https://github.com/psi-org/mphd/wiki/Organisation-Unit-Groups) to learn more about the different classification required for facilities and districts. 

## Data elements and category combination options UIDs

### using PSI's MPHD metadata definitions

Your data CSV data value file must use data elements and cat combo options UIDs as per PSI's MPHD data model. You can see PSI's UIDs on [this template.](https://github.com/psi-org/mphd/blob/main/MPHD%20DEs%20and%20CatOptionCombo%20Mapping.xlsx)

### using your own metadata definitions

Please send us your data element & category combo options mapping to PSI's MPHD UIDs using [this template.](https://github.com/psi-org/mphd/blob/main/MPHD%20DEs%20and%20CatOptionCombo%20Mapping.xlsx)

### Generating CSV data values files

DHIS has a data export app which allows to generate the files with the correct format. Read about [DHIS export/ import app.](https://docs.dhis2.org/en/use/user-guides/dhis-core-version-master/maintaining-the-system/importexport-app.html)

