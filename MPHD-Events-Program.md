# MPHD Event Program

As part of the MPHD implementation within PSI and to ensure that unique events are captured properly, two events program were designed. The MPHD Events program which focuses on PSI unique indicators and MPHD KM Events which is also for a very unique indicator (KM.1). As oppose as the custom data set that were design with HTML, CSS and JavaScript, these MPHD Event Programs were designed only with the assistance of DHIS2, no programming skills were required to create them.

At the time of data entry, users are required to answer a set of pre-established options and provide a description. As oppose as a data set, events programs allow to hide or show a certain amount of questions based on the user role, organisation unit and other criteria, inherently, without needing to use any programming language.

Here is an example on how an Events program looks within DHIS2:

![image](https://user-images.githubusercontent.com/89592984/171562159-30b0ffac-2875-4865-9e60-353c1b0e8070.png)

# MPHD Event indicators

Please notice that these list only includes indicators that are important to PSI, however, this shows how versatile DHIS2 is when it comes to data entry.

|Program indicator name|Aggregation Type|Expression|Filter|
|---------|---------|---------|---------|
|MPHD PWI 1.5 # actitvites w/ gndr cmpnt [gen.1] |COUNT|`V{event_count}`|`#{TRpnm9WHL7h.SKEUDJUzxHq} == 'PWI 1.5'`|
|MPHD PWI 1.6 # intvns co-designed w/ users [PSI] |COUNT|`V{event_count}`|`#{TRpnm9WHL7h.SKEUDJUzxHq} == 'PWI 1.5' \|\| #{TRpnm9WHL7h.SKEUDJUzxHq} == 'PWI 3.1'`|
|MPHD PWI 2.3 # policies for MOH/priv prvdrs [PSI] |COUNT|`V{event_count}`|`#{TRpnm9WHL7h.SKEUDJUzxHq} == 'PWI 2.3'`|
|MPHD PWI 3.1 - # of innovations supported through MPHD (IN.1) [PSI]|COUNT|`V{event_count}`|`#{TRpnm9WHL7h.SKEUDJUzxHq} == "PWI 3.1"`|
|MPHD PWI 3.2 - # of knowledge-sharing events relevant to MOMENTUM either hosted by MPHD or in which MPHD staff substantially participated (KM.1) [PSI]|COUNT|`V{event_count}`|`#{mbbO1673Qpa.jAo9SfwOldr} == "VR" \|\| #{mbbO1673Qpa.jAo9SfwOldr} == "IP"`|
|MPHD PWI 3.9 - # of activities that include a component in which digital health solutions are developed or strengthened by MPHD (DIG.1) [PSI]|COUNT|`V{event_count}`|`#{TRpnm9WHL7h.SKEUDJUzxHq} == "PWI 3.9"`|
|MPHD PWI 4.1 - # of partnerships supported, facilitated, or catalyzed by MPHD (PSE/MSP.1) [PSI]|COUNT|`V{event_count}`|`#{TRpnm9WHL7h.SKEUDJUzxHq} == "PWI 4.1"`|


## Download 

You can find this metadata package in the following links.

1. [MPHD Events](https://github.com/psi-org/mphd/blob/main/Metadata/MPHD%20Events.json)
2. [MPHD KM Events](https://github.com/psi-org/mphd/blob/main/Metadata/MPHD%20KM%20Events.json)