# Introduction

Part of the metadata package of JSI included pre-established data sets, however, to avoid the navigation over multiple data elements that were not relevant to each country, a set of personalized data sets were designed, with a combination of HTML and CSS programming language. 

## Data Set structure

Currently, the MPHD project within PSI counts with 6 data sets, divided in tabs which are related to the health areas that the data elements belong to. On top of that, each tab has its own section where data elements that are part of the same set of indicators are located as show in the following screenshot.

![Data Sets](https://user-images.githubusercontent.com/89592984/171062551-52f3f0d5-537a-415f-8d01-c78b094fb028.jpg)

The space surrounded by a black square are the tabs, while the space surrounded by the grey square is the section. To summary:

|Data Set|Tabs|Sections|
|-------|-------|-------|
|MPHD Facility Monthly (Custom)|**Child Health**<br>**Family Planning**<br>**Immunization**<br>**Maternal Health**|Child Health (Diarrhea, Pneumonia, Malaria); Nutrition (Malnutrition; Food assist; Nutrition)<br>Family Planning visits; delivers; post-abortion<br>DPT;Measles vaccine<br>Newborns; Stillbirths; ANC; Pregnancy support; Maternal deaths|
|MPHD Facility Six-Monthly (Custom)|**Facilities**<br>**X.Cut**|Children in MOMENTUM supported areas<br>QI Implementation; Live births|
|MPHD District Quarterly (Custom)|**Family Planning RH**<br>**X.Cut**|MOMENTUM supported facilities<br>MOMENTUM supported districts with COVID cases; Stockouts|
|MPHD District Six-Monthly (Custom)|**Supported**<br>**X.Cut**|Facilities conducting audits; WASH; GEN; MNH<br>Total population; Health facilities and Community Health Worker|
|MPHD Country Quarterly (Custom)|**Project Wide Indicators**<br>**X.Cut**<br>**Capacity**<br>**Adaptive Learning**|Organization Type; Improved performance; Gender Programming<br>Districts receiving support; Stresses/Shocks<br>Organizational performance; Technical Capacity<br>MOMENTUM Approaches;  Entities receiving MOMENTUM support|
|MPHD Country Six Monthly (Custom)|**Global leadership**|Country representatives; Technical guidance|

# Features

Special features were designed to improve the overall usability of these data sets. 

## Hide/Show

We understand that not all data elements that are part of these data sets are required to be submitted by every country, thus, to only show what matters to each country a hide and show feature was designed. This hide and show feature utilizes a script included in the custom HTML form, plus a set of fake category options and categories to trigger the hide and show effect. 

### How it works

With a combination of categories options, categories and script (which we included at the end of this article), it is possible to hide tabs or sections from a data sets. Please notice that we recommended download the metadata package included at the very end of this article and importing them to your DHIS2 instance. To learn about how to use the application in a real enviornment, please review this [Hide & Show](https://github.com/psi-org/mphd/wiki/Hide-Show-Feature-(Data-Sets)) article. 

## Translations

We understand that English is not the main language of some MPHD supported countries, however, we also understand DHIS2 limitations when it comes to multilingual. DHIS2 allows user to set up translations for certain items within a data element and data set, however, when it comes to custom data sets, it is not possible to translate most of the items inherently. To workaround this, we link a set of options sets (and their options) to each of the data sets. 

### How it works

By linking each term utilized in the HTML code used to create the custom forms, to an option from an option code, it is possible to use the inherent DHIS2 translation tools to translate each term. In the following image, there is a comparison between the HTML code and an option set, to give this a much richer context.

![imagen1](https://user-images.githubusercontent.com/89592984/171081130-31797575-4744-435a-a28b-0af021e2c9f8.png)

Image above, shows the term utilized for "MPHD - FP.RH.7 Number of facilities where MOMENTUM supported introduction/re-introduction of new FP methods" which reflects in the option set "MPHD - District Quarterly (Terms)" as follows:

![imagen2](https://user-images.githubusercontent.com/89592984/171081765-3c8680d5-d720-412f-a18f-648b4be98b06.png)

This term translation to French (which is the second language we have supported throughout this project) is done via the option set inheret ability to assign translation.

![imagen3](https://user-images.githubusercontent.com/89592984/171082628-8ad9163b-4421-4f74-96c1-119d70f451d7.png)

Which provides a final result, when changing the system/database language to French, of:

![imagen4](https://user-images.githubusercontent.com/89592984/171083070-d45eb144-1ee4-48db-b7d7-8abb35803378.png)

## Download

Please find below all the links that you will need to include custom data sets, hide/show and translation features to your configuration.

|Element Type|Name (Click name to download file)|
|----------|----------|
|Data Set|**[MPHD Facility Monthly](https://github.com/psi-org/mphd/blob/main/Data%20Sets%20HTML/MPHD%20Facility%20Monthly.html)**<br>**[MPHD Facility Six-Monthly](https://github.com/psi-org/mphd/blob/main/Data%20Sets%20HTML/MPHD%20Facility%20Six%20Monthly.html)**<br>**[MPHD District Quarterly](https://github.com/psi-org/mphd/blob/main/Data%20Sets%20HTML/MPHD%20District%20Quarterly.html)**<br>**[MPHD District Six-Monthly](https://github.com/psi-org/mphd/blob/main/Data%20Sets%20HTML/MPHD%20District%20Six%20Monthly.html)**<br>**[MPHD Country Quarterly](https://github.com/psi-org/mphd/blob/main/Data%20Sets%20HTML/MPHD%20Country%20Quarterly.html)**<br>**[MPHD Country/Global Quarterly](https://github.com/psi-org/mphd/blob/main/Data%20Sets%20HTML/MPHD%20Country%20Six%20Monthly.html)**|
|Metadata|Category Options<br>Category<br>Option Sets|