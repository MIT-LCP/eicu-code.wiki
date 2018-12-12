# Level 1: nursingchartcelltypecat

<!-- nursecharting_tbl %>% group_by(nursingchartcelltypecat) %>% summarise(n=n()) %>% arrange(nursingchartcelltypecat) %>% knitr::kable() -->


|nursingchartcelltypecat         |         n|
|:-------------------------------|---------:|
|ECG                             |     58038|
|Invasive                        |   1237130|
|Other Vital Signs and Infusions |  11593351|
|Scores                          |  18934630|
|SVO2                            |     77851|
|Ventricular Assist Device       |         5|
|Vital Signs                     | 118463021|
|Vital Signs and Infusions       |   1240206|


# Level 2: nursingchartcelltypevallabel


<!-- nursecharting_tbl %>% group_by(nursingchartcelltypecat,nursingchartcelltypevallabel) %>% summarise(n=n()) %>% arrange(nursingchartcelltypecat,nursingchartcelltypevallabel) %>% knitr::kable()  -->

|nursingchartcelltypecat         |nursingchartcelltypevallabel                   |        n|
|:-------------------------------|:----------------------------------------------|--------:|
|ECG                             |ECG (secs)                                     |    58038|
|Invasive                        |CI                                             |   188225|
|Invasive                        |CO                                             |    96173|
|Invasive                        |PA                                             |   753110|
|Invasive                        |PAOP                                           |     3850|
|Invasive                        |PVR                                            |    12578|
|Invasive                        |PVRI                                           |     5132|
|Invasive                        |SV                                             |    45931|
|Invasive                        |SVO2                                           |     5397|
|Invasive                        |SVR                                            |   100817|
|Invasive                        |SVRI                                           |    25917|
|Other Vital Signs and Infusions |Arterial Line MAP (mmHg)                       |   535908|
|Other Vital Signs and Infusions |Best Eye Response                              |   366553|
|Other Vital Signs and Infusions |Best Motor Response                            |   420119|
|Other Vital Signs and Infusions |Best Verbal Response                           |   419834|
|Other Vital Signs and Infusions |CVP (mmHg)                                     |   174884|
|Other Vital Signs and Infusions |CV/ PV Assessment                              |   352876|
|Other Vital Signs and Infusions |Eye, Ear, Nose, Throat Assessment              |   328142|
|Other Vital Signs and Infusions |Eye Opening                                    |   250077|
|Other Vital Signs and Infusions |Gastrointestinal Assessment                    |   345507|
|Other Vital Signs and Infusions |Genitourinary Assessment                       |   340611|
|Other Vital Signs and Infusions |Integumentary Assessment                       |   339098|
|Other Vital Signs and Infusions |Level of Assistance                            |   515931|
|Other Vital Signs and Infusions |MAP (mmHg)                                     |   626628|
|Other Vital Signs and Infusions |Mental Status Assessment                       |   400602|
|Other Vital Signs and Infusions |Motor Response                                 |   213325|
|Other Vital Signs and Infusions |Musculoskeletal Assessment                     |   331388|
|Other Vital Signs and Infusions |Neurological Assessment                        |   360261|
|Other Vital Signs and Infusions |Pain Assessment                                |   729283|
|Other Vital Signs and Infusions |Pain Present                                   |   209983|
|Other Vital Signs and Infusions |Patient s Comfort/Function (Pain) GOAL At Rest |   390275|
|Other Vital Signs and Infusions |P.O.                                           |   439850|
|Other Vital Signs and Infusions |Pulse                                          |   993709|
|Other Vital Signs and Infusions |Pulse Ox  Mode                                 |   552963|
|Other Vital Signs and Infusions |RASS                                           |   344272|
|Other Vital Signs and Infusions |Respiratory Assessment                         |   371806|
|Other Vital Signs and Infusions |Score (Glasgow Coma Scale)                     |   250560|
|Other Vital Signs and Infusions |SEDATION SCORE                                 |   264608|
|Other Vital Signs and Infusions |SpO2                                           |   258549|
|Other Vital Signs and Infusions |Symptoms of Delirium Present                   |   252456|
|Other Vital Signs and Infusions |Verbal Response                                |   213293|
|Scores                          |Delirium Scale/Score                           |   575641|
|Scores                          |Fall Risk                                      |    84432|
|Scores                          |Glasgow coma score                             | 11497735|
|Scores                          |Pain Score/Goal                                |  3295233|
|Scores                          |Sedation Scale/Score/Goal                      |  3481589|
|SVO2                            |SVO2                                           |    77851|
|Ventricular Assist Device       |ECMO                                           |        1|
|Ventricular Assist Device       |Impella                                        |        1|
|Ventricular Assist Device       |LVAD                                           |        3|
|Vital Signs                     |CI                                             |     8168|
|Vital Signs                     |CO                                             |     8995|
|Vital Signs                     |CPP                                            |    87888|
|Vital Signs                     |CVP                                            |  1093874|
|Vital Signs                     |End Tidal CO2                                  |   189263|
|Vital Signs                     |Heart Rate                                     | 17565063|
|Vital Signs                     |IAP                                            |      569|
|Vital Signs                     |ICP                                            |   169847|
|Vital Signs                     |Invasive BP                                    |  9481730|
|Vital Signs                     |Non-Invasive BP                                | 39044680|
|Vital Signs                     |O2 Admin Device                                |  1296498|
|Vital Signs                     |O2 L/%                                         |  1984890|
|Vital Signs                     |O2 Saturation                                  | 14661045|
|Vital Signs                     |PA                                             |   102111|
|Vital Signs                     |PAOP                                           |      601|
|Vital Signs                     |PVR                                            |      481|
|Vital Signs                     |PVRI                                           |      466|
|Vital Signs                     |Respiratory Rate                               | 16180404|
|Vital Signs                     |SV                                             |    15427|
|Vital Signs                     |SVO2                                           |     7604|
|Vital Signs                     |SVR                                            |     7668|
|Vital Signs                     |SVRI                                           |     7406|
|Vital Signs                     |Temperature                                    | 16548343|
|Vital Signs and Infusions       |Bedside Glucose                                |  1212065|
|Vital Signs and Infusions       |Electrolyte Replacement                        |    28141|


# Level 3: nursingchartcelltypevalname

<!-- nursecharting_tbl %>% group_by(nursingchartcelltypecat,nursingchartcelltypevallabel,nursingchartcelltypevalname) %>% summarise(n=n()) %>% arrange(nursingchartcelltypecat,nursingchartcelltypevallabel,nursingchartcelltypevalname) %>% knitr::kable() --> 


|nursingchartcelltypecat         |nursingchartcelltypevallabel                   |nursingchartcelltypevalname |        n|
|:-------------------------------|:----------------------------------------------|:---------------------------|--------:|
|ECG                             |ECG (secs)                                     |PR                          |    16809|
|ECG                             |ECG (secs)                                     |QRS                         |    18730|
|ECG                             |ECG (secs)                                     |QT                          |    15850|
|ECG                             |ECG (secs)                                     |QTc                         |     6649|
|Invasive                        |CI                                             |CI                          |   188225|
|Invasive                        |CO                                             |CO                          |    96173|
|Invasive                        |PA                                             |PA Diastolic                |   256882|
|Invasive                        |PA                                             |PA Mean                     |   239627|
|Invasive                        |PA                                             |PA Systolic                 |   256601|
|Invasive                        |PAOP                                           |PAOP                        |     3850|
|Invasive                        |PVR                                            |PVR                         |    12578|
|Invasive                        |PVRI                                           |PVRI                        |     5132|
|Invasive                        |SV                                             |SV                          |    45931|
|Invasive                        |SVO2                                           |SVO2                        |     5397|
|Invasive                        |SVR                                            |SVR                         |   100817|
|Invasive                        |SVRI                                           |SVRI                        |    25917|
|Other Vital Signs and Infusions |Arterial Line MAP (mmHg)                       |Value                       |   535908|
|Other Vital Signs and Infusions |Best Eye Response                              |Value                       |   366553|
|Other Vital Signs and Infusions |Best Motor Response                            |Value                       |   420119|
|Other Vital Signs and Infusions |Best Verbal Response                           |Value                       |   419834|
|Other Vital Signs and Infusions |CVP (mmHg)                                     |Value                       |   174884|
|Other Vital Signs and Infusions |CV/ PV Assessment                              |Value                       |   352876|
|Other Vital Signs and Infusions |Eye, Ear, Nose, Throat Assessment              |Value                       |   328142|
|Other Vital Signs and Infusions |Eye Opening                                    |Value                       |   250077|
|Other Vital Signs and Infusions |Gastrointestinal Assessment                    |Value                       |   345507|
|Other Vital Signs and Infusions |Genitourinary Assessment                       |Value                       |   340611|
|Other Vital Signs and Infusions |Integumentary Assessment                       |Value                       |   339098|
|Other Vital Signs and Infusions |Level of Assistance                            |Value                       |   515931|
|Other Vital Signs and Infusions |MAP (mmHg)                                     |Value                       |   626628|
|Other Vital Signs and Infusions |Mental Status Assessment                       |Value                       |   400602|
|Other Vital Signs and Infusions |Motor Response                                 |Value                       |   213325|
|Other Vital Signs and Infusions |Musculoskeletal Assessment                     |Value                       |   331388|
|Other Vital Signs and Infusions |Neurological Assessment                        |Value                       |   360261|
|Other Vital Signs and Infusions |Pain Assessment                                |Value                       |   729283|
|Other Vital Signs and Infusions |Pain Present                                   |Value                       |   209983|
|Other Vital Signs and Infusions |Patient s Comfort/Function (Pain) GOAL At Rest |Value                       |   390275|
|Other Vital Signs and Infusions |P.O.                                           |Value                       |   439850|
|Other Vital Signs and Infusions |Pulse                                          |Value                       |   993709|
|Other Vital Signs and Infusions |Pulse Ox  Mode                                 |Value                       |   552963|
|Other Vital Signs and Infusions |RASS                                           |Value                       |   344272|
|Other Vital Signs and Infusions |Respiratory Assessment                         |Value                       |   371806|
|Other Vital Signs and Infusions |Score (Glasgow Coma Scale)                     |Value                       |   250560|
|Other Vital Signs and Infusions |SEDATION SCORE                                 |Value                       |   264608|
|Other Vital Signs and Infusions |SpO2                                           |Value                       |   258549|
|Other Vital Signs and Infusions |Symptoms of Delirium Present                   |Value                       |   252456|
|Other Vital Signs and Infusions |Verbal Response                                |Value                       |   213293|
|Scores                          |Delirium Scale/Score                           |Delirium Scale              |   287742|
|Scores                          |Delirium Scale/Score                           |Delirium Score              |   287899|
|Scores                          |Fall Risk                                      |Fall Risk                   |    84432|
|Scores                          |Glasgow coma score                             |Eyes                        |  2753109|
|Scores                          |Glasgow coma score                             |GCS Total                   |  3248821|
|Scores                          |Glasgow coma score                             |Motor                       |  2750386|
|Scores                          |Glasgow coma score                             |Verbal                      |  2745419|
|Scores                          |Pain Score/Goal                                |Pain Goal                   |   884726|
|Scores                          |Pain Score/Goal                                |Pain Score                  |  2410507|
|Scores                          |Sedation Scale/Score/Goal                      |Sedation Goal               |   559684|
|Scores                          |Sedation Scale/Score/Goal                      |Sedation Scale              |  1471276|
|Scores                          |Sedation Scale/Score/Goal                      |Sedation Score              |  1450629|
|SVO2                            |SVO2                                           |SVO2                        |    77851|
|Ventricular Assist Device       |ECMO                                           |Flow Rate                   |        1|
|Ventricular Assist Device       |Impella                                        |Flow Rate                   |        1|
|Ventricular Assist Device       |LVAD                                           |Flow Rate                   |        1|
|Ventricular Assist Device       |LVAD                                           |Mode                        |        2|
|Vital Signs                     |CI                                             |CI                          |     8168|
|Vital Signs                     |CO                                             |CO                          |     8995|
|Vital Signs                     |CPP                                            |CPP                         |    87888|
|Vital Signs                     |CVP                                            |CVP                         |  1093874|
|Vital Signs                     |End Tidal CO2                                  |End Tidal CO2               |   189263|
|Vital Signs                     |Heart Rate                                     |Heart Rate                  | 17565063|
|Vital Signs                     |IAP                                            |IAP                         |      569|
|Vital Signs                     |ICP                                            |ICP                         |   169847|
|Vital Signs                     |Invasive BP                                    |Invasive BP Diastolic       |  3331630|
|Vital Signs                     |Invasive BP                                    |Invasive BP Mean            |  2819084|
|Vital Signs                     |Invasive BP                                    |Invasive BP Systolic        |  3331016|
|Vital Signs                     |Non-Invasive BP                                |Non-Invasive BP Diastolic   | 13759225|
|Vital Signs                     |Non-Invasive BP                                |Non-Invasive BP Mean        | 11526381|
|Vital Signs                     |Non-Invasive BP                                |Non-Invasive BP Systolic    | 13759074|
|Vital Signs                     |O2 Admin Device                                |O2 Admin Device             |  1296498|
|Vital Signs                     |O2 L/%                                         |O2 L/%                      |  1984890|
|Vital Signs                     |O2 Saturation                                  |O2 Saturation               | 14661045|
|Vital Signs                     |PA                                             |PA Diastolic                |    33978|
|Vital Signs                     |PA                                             |PA Mean                     |    34197|
|Vital Signs                     |PA                                             |PA Systolic                 |    33936|
|Vital Signs                     |PAOP                                           |PAOP                        |      601|
|Vital Signs                     |PVR                                            |PVR                         |      481|
|Vital Signs                     |PVRI                                           |PVRI                        |      466|
|Vital Signs                     |Respiratory Rate                               |Respiratory Rate            | 16180404|
|Vital Signs                     |SV                                             |SV                          |    15427|
|Vital Signs                     |SVO2                                           |SVO2                        |     7604|
|Vital Signs                     |SVR                                            |SVR                         |     7668|
|Vital Signs                     |SVRI                                           |SVRI                        |     7406|
|Vital Signs                     |Temperature                                    |Temperature (C)             |  6267541|
|Vital Signs                     |Temperature                                    |Temperature (F)             |  6267330|
|Vital Signs                     |Temperature                                    |Temperature Location        |  4013472|
|Vital Signs and Infusions       |Bedside Glucose                                |Bedside Glucose             |  1212065|
|Vital Signs and Infusions       |Electrolyte Replacement                        |Electrolyte Replacement     |    28141|


# Level 4: nursingchartvalue

*Note: Removed Rare (n<100) and Numeric Values*

