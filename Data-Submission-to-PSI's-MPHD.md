# Introduction

PSI allows participant MPHD sub-grantees to electronically submit their data using a standard DHIS2 CSV data files. Metadata UIDs used in your CSV should ideally refer to PSI's DHIS2 Data Elements and Cat Combos UIDs, or alternatively as mapping should be provided. See [DHIS2 CSV documentation](https://docs.dhis2.org/en/develop/using-the-api/dhis-core-version-236/data.html#webapi_data_values_csv) to learn about the DHIS2's CSV file conventions.

## Org Unit submission

If the facilities and district that you will be using for reporting do not already exists in PSI's main DHIS2 server, you will need to send your organisation unit tree, so PSI can set up the Organization Units in preparation for your data submission. We recommend that you use [this xlsx template.](https://github.com/psi-org/mphd/blob/main/Facility%20Template.xlsx) Please see [Organisation Unit Groups](https://github.com/psi-org/mphd/wiki/Organisation-Unit-Groups) to learn more about the different classification required for facilities and districts. 

### Data CSV using PSI's MPHD metadata definitions for data elements and category combinations

Your data CSV file must use data elemetns and cat combos UIDs as per PSI's MPHD data model. You can see PSI's UIDs on [this template.](https://github.com/psi-org/mphd/blob/main/MPHD%20DEs%20and%20CatCombo%20Mapping.xlsx)

### Using your own metadata definitions for data elements and category combinations

Please send us your data element & category combo mapping using [this template.](https://github.com/psi-org/mphd/blob/main/MPHD%20DEs%20and%20CatCombo%20Mapping.xlsx)

