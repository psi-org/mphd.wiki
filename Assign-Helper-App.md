# Content

* [Introduction](#introduction)
* [Overview](#overview)
* [How to access](#how-to-access)
* [How to use](#how-to-use)
    * [Organisation Unit Filter](#organisation-unit-filter)
         * [Search OU (Organisation Unit)](#search-ou-organisation-unit)
         * [Add/Edit OU (Organisation Unit)](#addedit-ou-organisation-unit)
    * [Data Set View](#data-set-view)
    * [Organisation Unit View](#organisation-unit-view)

# Introduction

When working with Data Sets within DHIS2 it is pretty common to find yourself in a situation in which, you either have an enormous amount of Data Sets or Organisation Units that must be linked to a particular Group or Group Set. Either way, in the long run, a lot of time is invest assigning Data Sets to a set of Organisation Units. To reduce such workload the Assign Helper App was created. 

The Assign Helper allows users to assign multiple organisation units to multiple organisation group sets and data sets in only a matter of clicks, allowing users to reduce overall handle time when dealing with this repetitive task. 

# Overview

The Assign Helper app has a simple and interactive design that allows anyone from basic to advance DHIS2 knowledge to use it. The following screenshot shows the main page of such app when used:

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-org/mphd/blob/main/Assign%20Helper%20Images/Main%20page.png"/>
</span>

[Back to the top](#content)

# How to access

To access this app, you can simply look into your available App and search for it, as shown in the following screenshot:

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-org/mphd/blob/main/Assign%20Helper%20Images/App%20Search.png"/>
</span>

As soon as you click on it, you will be redirected to the page show in the first section of this user guide. 

[Back to the top](#content)

# How to use

## Organisation Unit Filter

The first feature that you, as an user has access to, is the Organisation Unit Filter, which allows to search for the highest Organisation Unit available within your server (Country Level available within your server). 

|Before moving forward with this application usage, please consider that this is currently hard coded for MPHD Facility Data sets and a certain number of Organisation Group Sets, eventually, this app will be released to allow different (even when not hard coded) Data Sets and Organisation Units Group Sets|
|-------|

To check this function, please click on the drop pointing arrow to show all available organisation units within your server at a country level. 

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-org/mphd/blob/main/Assign%20Helper%20Images/Organization%20Unit%20Filter%20X1.png"/>
</span>

For the sake of this demonstration and the ones to come, we will be utilizing **AH_Test_Country** as the organisation unit (country level), and the Facility organisation units available within. As a friendly reminder, while the current data sets are intended for facilities (lowest level available within the selected country), it is still possible to link District and Region organisation units to the facility data sets. 

As soon as you have selected your preferred high level Organisation Unit, you are now able to look for the Organisation Units you are intending to work and to add them to the their respective Data Set or Organisation Group. There are currently two ways of doing so, either by the **Search OU** function or the **Add/Edit OU** function. 

[Back to the top](#content)

### Search OU (Organisation Unit)

This feature allows you search and add an organisation units based on a written search. To do so, follow the next steps:

1. Click on "Search OU".

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-org/mphd/blob/main/Assign%20Helper%20Images/Search%20OU%20T1.png"/>
</span>

2. Write the organisation unit (or part of) you are looking to add. In this particular case, we will write **AH_Test_Facility 1**, **AH_Test_Facility 2** and **AH_Test_Facility 3**.

3. As soon as the list shows results, please click on the objective organisation unit to add it to the list. 

4. Once an Organisation unit is added to the list, please click on the checkbox to ensure that the Organisation Unit is added to the main page of the Assign Helper App. The green square shows the search box (With text and the list of results) and the red square shows an Organsation Unit selected (Checkbox checked). 

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-org/mphd/blob/main/Assign%20Helper%20Images/Search%20OU%20T2.png"/>
</span>


4. If everything was done correctly, as soon as you leave the Organisation Unit panel you will see:

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-org/mphd/blob/main/Assign%20Helper%20Images/Search%20OU%20T3.png"/>
</span>

If you see all the Organisation Units marked on red (As if this is an error), rest assure, this is working as intended since we have not assigned any of the Organisation Unit to any Data Set yet. 

[Back to the top](#content)

### Add/Edit OU (Organisation Unit)

The second function that allows to add or remove an organisation unit from the list is the Add/Edit OU function. It is worth to mention that both functions are capable of performing the same actions, the Add/Edit OU does not allow to search Organisation Units with a written search, but rather, shows all available Organisation Units in a cascade form as shown in the following screenshot:

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-org/mphd/blob/main/Assign%20Helper%20Images/Add-Edit%20T1.png"/>
</span>

As you can see, the previously selected Organisation Units are already checked. To add an Organisation Unit, simply click on the checkbox next to the target Organisation Unit. To remove an Organisation Unit, simply unchecked an existing checkbox to do the job. 

[Back to the top](#content)

## Data Set View

The Data Set View allows to add or remove an Organisation Unit from a Data Set in a matter of a few clicks. To do so, you can simply click on the checkboxes to add an Organisation Unit to the Data Set that appear in that row, for example, to assign:

1. **AH_Test_Facility 1** to MPHD Facility Monthly (custom).
2. **AH_Test_Facility 2** to MPHD Facility six-Monthly (custom).
3. **AH_Test_Facility 3** to both Data Sets. 

I can simply, leave the checkboxes like this:

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-org/mphd/blob/main/Assign%20Helper%20Images/Data%20Set%20View.png"/>
</span>

This arrangement will automatically set each Organisation Unit to the Data Set described previously. If you wish to remove such link, you can simply uncheck any of them to do so, or simply click on the trashcan icon in the right side of the screen. As a friendly reminder, using the trash can elimites all existing links, as for example, If we were to click on the trash can icon for **AH_Test_Facility 3** we will terminate the link between this Organisation Unit to both Data Sets. 

[Back to the top](#content)

## Organisation Unit View

This is the last section of the Assign Helper App where you can assign your objective Organisation Unit to an Organisation Group Set, to go to this section simply click on "Organisation Unit View" to look at all available Organisation Group Sets. As with the Data Sets, this is also predefined and cannot be change yet. 

To assign an Organisation Unit you can simply click on the boxes and look for the available Groups, as soon as you have selected one of them, the assigning occurs automatically as shown in the following screenshot:

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-org/mphd/blob/main/Assign%20Helper%20Images/Organisation%20Unit%20View.png"/>
</span>

If for any particular reason, you have mistakenly added an Organisation Unit to the wrong Group, you can simply click on objective box and change it as it appears in the following screenshot: 

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-org/mphd/blob/main/Assign%20Helper%20Images/Organisation%20Unit%20View%20X1.png"/>
</span>

To remove an Organisation Unit from an Unit Group, you can simply select **[None]**. To remove the Organisation Unit from all Organisation Groups, you can click on the trash can icon, however, keep in mind that doing so will also remove all existing Data Set linked to the removed Organisation Unit. 

[Back to the top](#content)