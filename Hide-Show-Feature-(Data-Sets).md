# Introduction

When it comes to entering data it is often unnecessary to have multiple users have access to the same fields, as some of them may not even apply. To solve this matter, the Hide/Show feature was designed. This feature allows you, via category options, to show or hide fields within a data set depending on a pre-selected Organisation Unit. 

|This feature is currently under development and not all Data Sets are working as of now, as soon as updates are available, this Wiki will be updated as well|
|---------|

## How to use it

Please login using your credentials to your DHIS2 production server. 

1. To get started, please go to **Maintenance App** - **Category** - **Category Option**. 

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-org/mphd/blob/main/Hide%20Show%20Feature/Category.png"/>
</span>

2. Using any of the following, write down the text related to your objective data set to filter the category options available.

|Text|Related to Data Set|
|---------|---------|
|**MPHD_DS_FM**|MPDH Facility Monthly Data Set|

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-org/mphd/blob/main/Hide%20Show%20Feature/CategoryOption.png"/>
</span>

Before moving forward, it is important to mention that the category option written as "00" controls the existence of the tab within the Data Set while all other options including a "10", "20", "30", and so on, controls whether such particular field appears within the same tab. Also notice that fields are organized below their respective tab. 

3. Select the field that you would like to hide or show from the objective Data Set. 

4. Select the Organisation Unit you would like this particular tab or field to appear. 

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-org/mphd/blob/main/Hide%20Show%20Feature/OUSelection.png"/>
</span>

It is worth to mention that selecting a particular Organisation Unit from the tree allows to hide/show the selected field or tab to all units in the sub-hierarchy, meaning that you do not need to select Organisation Unit at a facility level but rather at a country level if preferred.

5. Please repeat these steps based on your preferred configuration. If all steps were followed properly, Data Sets should only show the selected fields and tabs based on your preferences. 

For the sake of the example, we left some screenshots here in which T_El Salvador - **SV_TEST_IPC** has the Facility Monthly Data Set with a very limited amount of tabs and fields as oppose to the full form.

**Custom Form using Hide/Show**

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-org/mphd/blob/main/Hide%20Show%20Feature/Example1.png"/>
</span>

**Custom Form without using Hide/Show**

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-org/mphd/blob/main/Hide%20Show%20Feature/Example2.png"/>
</span>

## Insights

Currently, this feature has not been totally implemented into the production server. While the Data Set with this custom feature has not been added yet, it is still possible to assign an Category Option to a particular Organisation Unit at any level. 