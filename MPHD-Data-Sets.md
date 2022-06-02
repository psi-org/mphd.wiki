# Introduction

Using the metadata published by (Data Elements and corresponding Category Combinations) PSI created data sets at country, district and facility level, based on the standardised reporting level and the internal reporting frequency. For presentation purposes, PSI decided to customise the layouts, as well as to include a custom functionality to hide sections not applicable to each specific country. The custom datasets just use standard HTML, CSS and Javascript. 

## Data Set structure

The MPHD implementation at PSI uses 6 data sets, divided in tabs which are related to the health areas that the data elements belong to. Additionally, each tab has 'areas' that are used to group data elements that are part of the same indicators. An example can be seen on the screenshot below.

![Data Sets](https://user-images.githubusercontent.com/89592984/171062551-52f3f0d5-537a-415f-8d01-c78b094fb028.jpg)
_The space surrounded by the black square is DHIS section, rendered as tabs. The space surrounded by the grey square is the 'form area'_

## List of MPHD datasets

|Data Set|Tabs|Sections|
|-------|-------|-------|
|MPHD Facility Monthly (Custom)|**Child Health**<br>**Family Planning**<br>**Immunization**<br>**Maternal Health**|Child Health (Diarrhea, Pneumonia, Malaria); Nutrition (Malnutrition; Food assist; Nutrition)<br>Family Planning visits; delivers; post-abortion<br>DPT;Measles vaccine<br>Newborns; Stillbirths; ANC; Pregnancy support; Maternal deaths|
|MPHD Facility Six-Monthly (Custom)|**Facilities**<br>**X.Cut**|Children in MOMENTUM supported areas<br>QI Implementation; Live births|
|MPHD District Quarterly (Custom)|**Family Planning RH**<br>**X.Cut**|MOMENTUM supported facilities<br>MOMENTUM supported districts with COVID cases; Stockouts|
|MPHD District Six-Monthly (Custom)|**Supported**<br>**X.Cut**|Facilities conducting audits; WASH; GEN; MNH<br>Total population; Health facilities and Community Health Worker|
|MPHD Country Quarterly (Custom)|**Project Wide Indicators**<br>**X.Cut**<br>**Capacity**<br>**Adaptive Learning**|Organization Type; Improved performance; Gender Programming<br>Districts receiving support; Stresses/Shocks<br>Organizational performance; Technical Capacity<br>MOMENTUM Approaches;  Entities receiving MOMENTUM support|
|MPHD Country Six Monthly (Custom)|**Global leadership**|Country representatives; Technical guidance|

# Features

To improve the overall usability of these data sets only relevant tabs and areas are shown to each country user. 

## Hide/Show

As not all data elements that are part of these data sets are required to be submitted by every country, custom code to only show the relevant indicators was developed. This hide and show feature utilizes a script included in the custom HTML form, plus a set of 'fake' category options and categories to store information about in what countries a given tab/ indicator (area) should be shown.

### Hide / show - How it works

Custom tags are included on the custom form to define the different 'indicator areas'. This 'indicator areas' are also defined as 'fake categories' and we use DHIS2's OU assignment to activate those area on a per country basis. The custom script in each form reads this 'fake category' and based on the stored information areas are shown/ hidden. Further details is available on this [Hide & Show](https://github.com/psi-org/mphd/wiki/Hide-Show-Feature-(Data-Sets)) article. 

## Translations

DHIS2 allows user to set up translations for data element and category options, however, when a data set is custom, it is not possible to display such translations automatically. Furthermore, the data model provided will result in a repetitive use of long Data Element names. To workaround this, we link an option sets (and their options) to each of the data sets to store and manage translations. A custom script reads from it and display the content accordingly.

### Translations - How it works

By inserting 'term' labels in the custom dataset which are related to the option codes, we use a custom script to source the translation that we keep for each option. In the following set of images, you can see like a given option has been translated in DHIS2, and then that value is used when rendering the custom form in French.

![imagen1](https://user-images.githubusercontent.com/89592984/171081130-31797575-4744-435a-a28b-0af021e2c9f8.png)

Image above shows the option utilized for "MPHD - FP.RH.7 Number of facilities where MOMENTUM supported introduction/re-introduction of new FP methods" which reflects in the option set "MPHD - District Quarterly (Terms)"

![imagen2](https://user-images.githubusercontent.com/89592984/171081765-3c8680d5-d720-412f-a18f-648b4be98b06.png)

This term translation to French is done via the option set build-in ability to assign translations.

![imagen3](https://user-images.githubusercontent.com/89592984/171082628-8ad9163b-4421-4f74-96c1-119d70f451d7.png)

Which is then used for the final rendering when the system/database language is set to French

![imagen4](https://user-images.githubusercontent.com/89592984/171083070-d45eb144-1ee4-48db-b7d7-8abb35803378.png)

## Download

Please find below all the links that you will need to include custom data sets, hide/show and translation features to your configuration.

|Element Type|Name (Click name to download file)|
|----------|----------|
|Data Set|**[MPHD Facility Monthly](https://github.com/psi-org/mphd/blob/main/Data%20Sets%20HTML/MPHD%20Facility%20Monthly.html)**<br>**[MPHD Facility Six-Monthly](https://github.com/psi-org/mphd/blob/main/Data%20Sets%20HTML/MPHD%20Facility%20Six%20Monthly.html)**<br>**[MPHD District Quarterly](https://github.com/psi-org/mphd/blob/main/Data%20Sets%20HTML/MPHD%20District%20Quarterly.html)**<br>**[MPHD District Six-Monthly](https://github.com/psi-org/mphd/blob/main/Data%20Sets%20HTML/MPHD%20District%20Six%20Monthly.html)**<br>**[MPHD Country Quarterly](https://github.com/psi-org/mphd/blob/main/Data%20Sets%20HTML/MPHD%20Country%20Quarterly.html)**<br>**[MPHD Country/Global Quarterly](https://github.com/psi-org/mphd/blob/main/Data%20Sets%20HTML/MPHD%20Country%20Six%20Monthly.html)**|
|Metadata|**[Category Options and Category](https://github.com/psi-org/mphd/blob/main/Metadata/Category%20Options%20and%20Category.json)**<br>**[Option Sets](https://github.com/psi-org/mphd/blob/main/Metadata/Option%20and%20Option%20Sets.json)**|
|Program|**[Assign Helper](https://github.com/psi-mis/Assign-Helper)**|