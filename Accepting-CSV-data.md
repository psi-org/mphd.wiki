# Introduction 

The PSI team has multiple data elements that only apply internally and thus, they cannot be included in the CSV files. External Countries, are also able to create their own Data Elements and indicators, however, before sending any files to the MKA team, several changes must be performed first. 

# Overview

## Steps for PSI

1. If any of your Health Facilities are reporting data into the FP.3 (Emergency contraception) or FP.4 (Injectable), please sum these up into the "other" category.

2. Remove all data elements related to PSI, including:

|Data Element|Data Set|UID|
|--------|--------|--------|
|MPHD - PSI PWI 2.2D_PSI_Number of USG-assisted organizations receiving organizational capacity development support|MPHD Country Quarterly|aE7gShU5C8X|
|MPHD - PSI PWI 2.2_PSI_Number of MPHD-supported organizations with improved performance|MPHD Country Quarterly|iklcVwdl7ld|
|MPHD - PSI PWI 1.1 / X.Cut.6_PSI_Momentum Supervision suppoort received during the period (y/n)|MPHD Facility Six Monthly|SINMQ7EXz0x|
|MPHD - PSI PWI 2.5_PSI_MPHD-supported facilities/outlets  initiated or improved reporting into national HMIS (y/n)|MPHD Facility Six Monthly|iZfas7VFeNB|
|MPHD - PSI PWI 2.6_PSI_Number of providers trained in high-quality service provision|MPHD Facility Six Monthly|dbkK38teXGw|


3. Replace the Default Category Option combination "default" UID from "XfXL6fEveof" to "HllvX50cXC0". 

|All of the PSI steps are performed by the KTT Team|
|-------|

## Steps for External Countries

1. If any of your Health Facilities are reporting data into the FP.3 (Emergency contraception) or FP.4 (Injectable), please sum these up into the "other" category.

2. Replace the Default Category Option Combination "default" to the MKA UID "HllvX50cXC0". As a friendly reminder your current default UID may vary from the one being utilized by PSI (XfXL6fEveof).

## Data Element Mapping (External countries only)

MKA shared a metadata package to ensure that all Data Elements and Category Option Combinations shared the same UIDs, however, if your organization is currently using their own set of UIDs, we require your organization to share the most updated metadata package in order to map your Data Elements with MKA Data Elements.

Accepted formats:
1. JSON.
2. CSV.

In general terms, we also allow a simple Excel file to be share with us, containing the following: 

|Data Element name|Data Element UID|Category Combination|Category Combination UID|Description of the Data Element if name is not shared with MKA metadata package|
|---------|---------|---------|---------|---------|

You can send your metadata package to Rodolfo Melia or Juan Flamenco for further handling. 