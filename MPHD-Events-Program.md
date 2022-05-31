# MPHD Events indicators

As part of the MPHD implementation within PSI and to ensure that unique events are captured properly, two events program were designed. These are required in order to do data entry for the following MPHD indicators. Please notice that these list only includes indicators that are important to PSI, however, this shows how versatile DHIS2 is when it comes to data entry.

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

You can find this metadata package in the following link.