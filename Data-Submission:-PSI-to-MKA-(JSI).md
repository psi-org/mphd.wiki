# Introduction 

Internal documentation to PSI.
PSI uses multiple data elements that do not have a corresponding metadata equivalent on the MKA data model, thus they cannot be included in the CSV files that are sent to JSI for the MKA server. This article documents the changes that must be performed before sending CSV data files to JSI. 

# Overview

## Steps for PSI

1. Data reported under FP.3 (Emergency contraception) or FP.4 (Injectable) must be sum into the "other" category, as these two contraceptive disaggregation do not exist on MKA's metadata definitions.

2. PSI-only data elements should be removed:

|Data Element|Data Set|UID|
|--------|--------|--------|
|MPHD - PSI PWI 2.2D_PSI_Number of USG-assisted organizations receiving organizational capacity development support|MPHD Country Quarterly|aE7gShU5C8X|
|MPHD - PSI PWI 2.2_PSI_Number of MPHD-supported organizations with improved performance|MPHD Country Quarterly|iklcVwdl7ld|
|MPHD - PSI PWI 1.1 / X.Cut.6_PSI_Momentum Supervision support received during the period (y/n)|MPHD Facility Six Monthly|SINMQ7EXz0x|
|MPHD - PSI PWI 2.5_PSI_MPHD-supported facilities/outlets  initiated or improved reporting into national HMIS (y/n)|MPHD Facility Six Monthly|iZfas7VFeNB|
|MPHD - PSI PWI 2.6_PSI_Number of providers trained in high-quality service provision|MPHD Facility Six Monthly|dbkK38teXGw|


3. Replace the Default Category Option combination "default" UID from "XfXL6fEveof" to "HllvX50cXC0". 

|-------|