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

*Note: Removed Rare (n<100) and Numeric Values from the `nursingchartvalue` field*

<!-- nursecharting_tbl_sub <- tbl(pg_src, sql("SELECT * FROM nursecharting WHERE nursingchartvalue ~* '[a-z]'"))
nursecharting_tbl_sub %>% group_by(nursingchartcelltypecat,nursingchartcelltypevallabel,nursingchartcelltypevalname,nursingchartvalue) %>% summarise(n=n()) %>% arrange(nursingchartcelltypecat,nursingchartcelltypevallabel,nursingchartcelltypevalname,nursingchartvalue) %>% filter(n>=100) %>% knitr::kable() -->


|nursingchartcelltypecat         |nursingchartcelltypevallabel      |nursingchartcelltypevalname |nursingchartvalue                               |       n|
|:-------------------------------|:---------------------------------|:---------------------------|:-----------------------------------------------|-------:|
|Other Vital Signs and Infusions |Best Eye Response                 |Value                       |1-->(E1) none                                   |   21791|
|Other Vital Signs and Infusions |Best Eye Response                 |Value                       |2-->(E2) to pain                                |   12500|
|Other Vital Signs and Infusions |Best Eye Response                 |Value                       |3-->(E3) to speech                              |   32961|
|Other Vital Signs and Infusions |Best Eye Response                 |Value                       |4-->(E4) spontaneous                            |  183867|
|Other Vital Signs and Infusions |Best Motor Response               |Value                       |1-->(M1) none                                   |   13289|
|Other Vital Signs and Infusions |Best Motor Response               |Value                       |2-->(M2) extension to pain                      |    2374|
|Other Vital Signs and Infusions |Best Motor Response               |Value                       |3-->(M3) flexion to pain                        |    2354|
|Other Vital Signs and Infusions |Best Motor Response               |Value                       |4-->(M4) withdraws from pain                    |   18529|
|Other Vital Signs and Infusions |Best Motor Response               |Value                       |5-->(M5) localizes pain                         |   24659|
|Other Vital Signs and Infusions |Best Motor Response               |Value                       |6-->(M6) obeys commands                         |  189797|
|Other Vital Signs and Infusions |Best Motor Response               |Value                       |Flaccid                                         |     958|
|Other Vital Signs and Infusions |Best Motor Response               |Value                       |Localizes to noxious stimuli                    |    1537|
|Other Vital Signs and Infusions |Best Motor Response               |Value                       |Obeys simple commands                           |   13491|
|Other Vital Signs and Infusions |Best Motor Response               |Value                       |Withdraws                                       |    1098|
|Other Vital Signs and Infusions |Best Verbal Response              |Value                       |1-->(V1) none                                   |   70253|
|Other Vital Signs and Infusions |Best Verbal Response              |Value                       |2-->(V2) incomprehensible speech                |    6331|
|Other Vital Signs and Infusions |Best Verbal Response              |Value                       |3-->(V3) inappropriate words                    |    2385|
|Other Vital Signs and Infusions |Best Verbal Response              |Value                       |4-->(V4) confused                               |   42470|
|Other Vital Signs and Infusions |Best Verbal Response              |Value                       |5-->(V5) oriented                               |  129251|
|Other Vital Signs and Infusions |Best Verbal Response              |Value                       |Clearly oriented/can indicate needs             |     342|
|Other Vital Signs and Infusions |Best Verbal Response              |Value                       |Clearly unresponsive                            |     334|
|Other Vital Signs and Infusions |Best Verbal Response              |Value                       |Confused                                        |    1644|
|Other Vital Signs and Infusions |Best Verbal Response              |Value                       |Inappropriate words                             |     112|
|Other Vital Signs and Infusions |Best Verbal Response              |Value                       |Incomprehensible sounds                         |     346|
|Other Vital Signs and Infusions |Best Verbal Response              |Value                       |None                                            |     806|
|Other Vital Signs and Infusions |Best Verbal Response              |Value                       |Orientation/ability to communicate questionable |     575|
|Other Vital Signs and Infusions |Best Verbal Response              |Value                       |Oriented                                        |    9603|
|Other Vital Signs and Infusions |Best Verbal Response              |Value                       |Trached or intubated                            |    3443|
|Other Vital Signs and Infusions |CV/ PV Assessment                 |Value                       |Selected Assessment                             |    5202|
|Other Vital Signs and Infusions |CV/ PV Assessment                 |Value                       |WDL                                             |   49587|
|Other Vital Signs and Infusions |CV/ PV Assessment                 |Value                       |X                                               |  297175|
|Other Vital Signs and Infusions |CV/ PV Assessment                 |Value                       |.X                                              |     912|
|Other Vital Signs and Infusions |Eye, Ear, Nose, Throat Assessment |Value                       |WDL                                             |  129798|
|Other Vital Signs and Infusions |Eye, Ear, Nose, Throat Assessment |Value                       |X                                               |  198344|
|Other Vital Signs and Infusions |Gastrointestinal Assessment       |Value                       |Selected Assessment                             |    3223|
|Other Vital Signs and Infusions |Gastrointestinal Assessment       |Value                       |WDL                                             |   74156|
|Other Vital Signs and Infusions |Gastrointestinal Assessment       |Value                       |X                                               |  267545|
|Other Vital Signs and Infusions |Gastrointestinal Assessment       |Value                       |.X                                              |     583|
|Other Vital Signs and Infusions |Genitourinary Assessment          |Value                       |Selected Assessment                             |    1629|
|Other Vital Signs and Infusions |Genitourinary Assessment          |Value                       |WDL                                             |   94636|
|Other Vital Signs and Infusions |Genitourinary Assessment          |Value                       |X                                               |  244142|
|Other Vital Signs and Infusions |Genitourinary Assessment          |Value                       |.X                                              |     204|
|Other Vital Signs and Infusions |Integumentary Assessment          |Value                       |WDL                                             |   37954|
|Other Vital Signs and Infusions |Integumentary Assessment          |Value                       |X                                               |  301144|
|Other Vital Signs and Infusions |Level of Assistance               |Value                       |Independent                                     |   59874|
|Other Vital Signs and Infusions |Level of Assistance               |Value                       |Maximal assist                                  |   60532|
|Other Vital Signs and Infusions |Level of Assistance               |Value                       |Minimal assist                                  |  116230|
|Other Vital Signs and Infusions |Level of Assistance               |Value                       |Moderate assist                                 |  120992|
|Other Vital Signs and Infusions |Level of Assistance               |Value                       |Supervision                                     |   85753|
|Other Vital Signs and Infusions |Level of Assistance               |Value                       |Total assist                                    |   72550|
|Other Vital Signs and Infusions |Mental Status Assessment          |Value                       |WDL                                             |  141764|
|Other Vital Signs and Infusions |Mental Status Assessment          |Value                       |X                                               |  258275|
|Other Vital Signs and Infusions |Mental Status Assessment          |Value                       |.X                                              |     563|
|Other Vital Signs and Infusions |Musculoskeletal Assessment        |Value                       |WDL                                             |   45673|
|Other Vital Signs and Infusions |Musculoskeletal Assessment        |Value                       |X                                               |  285715|
|Other Vital Signs and Infusions |Neurological Assessment           |Value                       |Selected Assessment                             |    4483|
|Other Vital Signs and Infusions |Neurological Assessment           |Value                       |WDL                                             |  106129|
|Other Vital Signs and Infusions |Neurological Assessment           |Value                       |X                                               |  249646|
|Other Vital Signs and Infusions |Pain Assessment                   |Value                       |Adult Nonverbal                                 |    3726|
|Other Vital Signs and Infusions |Pain Assessment                   |Value                       |CPOT - Adult Critical Care                      |   71161|
|Other Vital Signs and Infusions |Pain Assessment                   |Value                       |Faces                                           |    1782|
|Other Vital Signs and Infusions |Pain Assessment                   |Value                       |FLACC                                           |     550|
|Other Vital Signs and Infusions |Pain Assessment                   |Value                       |Selected Assessment                             |    6561|
|Other Vital Signs and Infusions |Pain Assessment                   |Value                       |WDL                                             |  293003|
|Other Vital Signs and Infusions |Pain Assessment                   |Value                       |X                                               |  221751|
|Other Vital Signs and Infusions |Pain Assessment                   |Value                       |X.                                              |    4512|
|Other Vital Signs and Infusions |Pain Present                      |Value                       |Asleep                                          |    5190|
|Other Vital Signs and Infusions |Pain Present                      |Value                       |No                                              |  120843|
|Other Vital Signs and Infusions |Pain Present                      |Value                       |Nonverbal                                       |    7734|
|Other Vital Signs and Infusions |Pain Present                      |Value                       |Yes                                             |   76205|
|Other Vital Signs and Infusions |Pulse Ox  Mode                    |Value                       |Continuous                                      |  348863|
|Other Vital Signs and Infusions |Pulse Ox  Mode                    |Value                       |Intermittent                                    |  204100|
|Other Vital Signs and Infusions |Respiratory Assessment            |Value                       |Selected Assessment                             |    4756|
|Other Vital Signs and Infusions |Respiratory Assessment            |Value                       |WDL                                             |   51966|
|Other Vital Signs and Infusions |Respiratory Assessment            |Value                       |X                                               |  314264|
|Other Vital Signs and Infusions |Respiratory Assessment            |Value                       |.X                                              |     820|
|Other Vital Signs and Infusions |Symptoms of Delirium Present      |Value                       |No                                              |  243690|
|Other Vital Signs and Infusions |Symptoms of Delirium Present      |Value                       |Yes                                             |    8766|
|Scores                          |Delirium Scale/Score              |Delirium Scale              |CAM-ICU                                         |  270490|
|Scores                          |Delirium Scale/Score              |Delirium Scale              |ICDSC                                           |   17252|
|Scores                          |Delirium Scale/Score              |Delirium Score              |N/A                                             |   30806|
|Scores                          |Delirium Scale/Score              |Delirium Score              |No                                              |  202118|
|Scores                          |Delirium Scale/Score              |Delirium Score              |NO                                              |    3605|
|Scores                          |Delirium Scale/Score              |Delirium Score              |Yes                                             |   33883|
|Scores                          |Delirium Scale/Score              |Delirium Score              |YES                                             |     236|
|Scores                          |Fall Risk                         |Fall Risk                   |High                                            |   42135|
|Scores                          |Fall Risk                         |Fall Risk                   |Low                                             |   14144|
|Scores                          |Fall Risk                         |Fall Risk                   |Medium                                          |   28153|
|Scores                          |Glasgow coma score                |GCS Total                   |Unable to score due to medication               |   78564|
|Scores                          |Sedation Scale/Score/Goal         |Sedation Scale              |MAAS                                            |   14682|
|Scores                          |Sedation Scale/Score/Goal         |Sedation Scale              |Ramsay                                          |    6462|
|Scores                          |Sedation Scale/Score/Goal         |Sedation Scale              |RASS                                            | 1398122|
|Scores                          |Sedation Scale/Score/Goal         |Sedation Scale              |SAS                                             |   52010|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |2L                                              |     433|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |2LNC                                            |     127|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |2L NC                                           |     149|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |3L                                              |     197|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |4L                                              |     102|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |AC 18/320/35/+5                                 |     102|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |ac/vc 18/400/+5                                 |     120|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |bipap                                           |     815|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |Bipap                                           |     230|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |BiPap                                           |     177|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |BiPAP                                           |    4416|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |BIPAP                                           |     814|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |BiPAP 10/5                                      |     106|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |BiPAP 12/5                                      |     191|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |BiPAP 15/8                                      |     177|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |BiPAP/CPAP                                      |   46408|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |blender                                         |     131|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |cam                                             |     229|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |CAM                                             |     292|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |cool aerosol mask                               |    9412|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |cool aerosol trach mask                         |     101|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |cpap                                            |     487|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |CPAP                                            |    3669|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |face mask                                       |     253|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |face tent                                       |    1677|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |HF                                              |     278|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |hfnc                                            |     439|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |HFNC                                            |    4323|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |HHF                                             |     145|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |hhfnc                                           |     200|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |HHFNC                                           |     847|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |hi-flo                                          |     194|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |HiFlo                                           |     142|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |hiflow                                          |     277|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |hi flow                                         |     289|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |hi-flow                                         |     427|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |Hiflow                                          |     289|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |Hi-flow                                         |     103|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |HiFlow                                          |     535|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |Hi Flow                                         |     512|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |Hi-Flow                                         |     115|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |HI Flow                                         |     139|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |HI FLOW                                         |     100|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |hi flow nasal cannula                           |     213|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |highflow                                        |     164|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |high flow                                       |    2512|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |high flow                                       |     144|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |high-flow                                       |     166|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |Highflow                                        |     163|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |High flow                                       |     212|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |High Flow                                       |     555|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |HIGH FLOW                                       |     188|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |high flow NC                                    |     215|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |High flow NC                                    |     135|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |mask                                            |     240|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |misty ox                                        |     590|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |Misty Ox                                        |     233|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |MV                                              |     154|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |nasal cannula                                   |  406314|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |nasal cannula                                   |     138|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |Nasal cannula                                   |     159|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |nasal cannula (L/Min)                           |     185|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |nasal canula                                    |     859|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |nc                                              |   10791|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |nc                                              |     106|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |NC                                              |   17128|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |N/C                                             |     311|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |NC                                              |     255|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |nch                                             |     352|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |NCH                                             |    1054|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |nchh                                            |     172|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |NCHH                                            |     683|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |NIMV                                            |     106|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |niv                                             |     487|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |NIV                                             |    1380|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |non-rebreather                                  |   10510|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |NRB                                             |     227|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |NRM                                             |     101|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |optiflo                                         |     103|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |optiflow                                        |     143|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |other                                           |    6553|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |other-oximizer                                  |     121|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |other/oximizer                                  |     103|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |other/oxymizer                                  |     117|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |oximask                                         |     335|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |oximizer                                        |    2807|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |Oximizer                                        |     721|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |OXIMIZER                                        |     114|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |oximyzer                                        |     187|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |oxymask                                         |    2291|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |oxy mask                                        |     233|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |Oxymask                                         |     422|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |OxyMask                                         |     131|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |oxymiser                                        |     171|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |Oxymiser                                        |     100|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |oxymizer                                        |    4191|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |Oxymizer                                        |    1581|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |ra                                              |   15802|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |r/a                                             |    1416|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |Ra                                              |     118|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |RA                                              |  108604|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |R/A                                             |    2158|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |RA                                              |     330|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |R/Air                                           |     182|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |rm air                                          |     120|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |rm air                                          |     111|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |RM AIR                                          |     109|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |roomair                                         |     477|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |room air                                        |   21929|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |room air                                        |    1690|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |Room air                                        |    1680|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |Room Air                                        |    7788|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |Room Air                                        |     256|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |ROOM AIR                                        |    3186|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |ROOM AIR                                        |     322|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |simple mask                                     |     372|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |tc                                              |     382|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |TC                                              |     944|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |TM                                              |     368|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |tp                                              |     104|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |TP                                              |     224|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |t-piece                                         |     225|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |T-piece                                         |     158|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |T-Piece                                         |     113|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |trach collar                                    |   34741|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |Trach Collar                                    |     141|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |trache collar                                   |     174|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |trach mask                                      |     275|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |trach tent                                      |     307|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |trach to vent                                   |     156|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |trach/vent                                      |     101|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |vapotherm                                       |     129|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |Vapotherm                                       |     264|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |vent                                            |   13114|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |Vent                                            |    1143|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |VENT                                            |    6686|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |vent:AC22,300,+5                                |     205|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |vented                                          |    1669|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |ventilator                                      |  460647|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |Ventilator                                      |     267|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |ventilator-ac                                   |     111|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |ventilator/ac-20                                |     145|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |ventilator/ac-30                                |     102|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |ventilator/cpap                                 |     169|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |ventilator/CPAP                                 |     291|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |ventilator/trach                                |     139|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |venti mask                                      |     138|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |VENT SIMV                                       |     119|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |venturi mask                                    |   20899|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |vm                                              |     209|
|Vital Signs                     |O2 Admin Device                   |O2 Admin Device             |VM                                              |     798|
|Vital Signs                     |Temperature                       |Temperature Location        |ax                                              |    3157|
|Vital Signs                     |Temperature                       |Temperature Location        |Ax                                              |    1205|
|Vital Signs                     |Temperature                       |Temperature Location        |AX                                              |     464|
|Vital Signs                     |Temperature                       |Temperature Location        |axilla                                          |     112|
|Vital Signs                     |Temperature                       |Temperature Location        |Axilla                                          |   25487|
|Vital Signs                     |Temperature                       |Temperature Location        |axillary                                        |  105704|
|Vital Signs                     |Temperature                       |Temperature Location        |Axillary                                        |  440965|
|Vital Signs                     |Temperature                       |Temperature Location        |AXILLARY                                        |   55506|
|Vital Signs                     |Temperature                       |Temperature Location        |Axllry                                          |    1391|
|Vital Signs                     |Temperature                       |Temperature Location        |bladder                                         |    9353|
|Vital Signs                     |Temperature                       |Temperature Location        |Bladder                                         |  111448|
|Vital Signs                     |Temperature                       |Temperature Location        |BLADDER                                         |   28069|
|Vital Signs                     |Temperature                       |Temperature Location        |Bladr                                           |    1298|
|Vital Signs                     |Temperature                       |Temperature Location        |Bldr                                            |     233|
|Vital Signs                     |Temperature                       |Temperature Location        |Blood                                           |    5497|
|Vital Signs                     |Temperature                       |Temperature Location        |core                                            |   76627|
|Vital Signs                     |Temperature                       |Temperature Location        |Core                                            |  273497|
|Vital Signs                     |Temperature                       |Temperature Location        |CORE                                            |    1438|
|Vital Signs                     |Temperature                       |Temperature Location        |Core Temperature                                |     887|
|Vital Signs                     |Temperature                       |Temperature Location        |Core urinary catheter                           |   15191|
|Vital Signs                     |Temperature                       |Temperature Location        |Eso                                             |    1776|
|Vital Signs                     |Temperature                       |Temperature Location        |esoph                                           |     181|
|Vital Signs                     |Temperature                       |Temperature Location        |esophageal                                      |     372|
|Vital Signs                     |Temperature                       |Temperature Location        |Esophageal                                      |    9899|
|Vital Signs                     |Temperature                       |Temperature Location        |ESOPHAGEAL                                      |     653|
|Vital Signs                     |Temperature                       |Temperature Location        |Esophageal probe                                |     633|
|Vital Signs                     |Temperature                       |Temperature Location        |Esophageal Probe                                |    3361|
|Vital Signs                     |Temperature                       |Temperature Location        |F.                                              |    1103|
|Vital Signs                     |Temperature                       |Temperature Location        |foley                                           |    1716|
|Vital Signs                     |Temperature                       |Temperature Location        |Foley                                           |    1063|
|Vital Signs                     |Temperature                       |Temperature Location        |Foley                                           |     344|
|Vital Signs                     |Temperature                       |Temperature Location        |FOLEY                                           |     493|
|Vital Signs                     |Temperature                       |Temperature Location        |Forehead                                        |    1814|
|Vital Signs                     |Temperature                       |Temperature Location        |Gastric Tube, Oral                              |     234|
|Vital Signs                     |Temperature                       |Temperature Location        |groin                                           |    1708|
|Vital Signs                     |Temperature                       |Temperature Location        |Groin                                           |    3378|
|Vital Signs                     |Temperature                       |Temperature Location        |Intravascular (swan)                            |    7850|
|Vital Signs                     |Temperature                       |Temperature Location        |o                                               |     106|
|Vital Signs                     |Temperature                       |Temperature Location        |O                                               |     262|
|Vital Signs                     |Temperature                       |Temperature Location        |or                                              |     151|
|Vital Signs                     |Temperature                       |Temperature Location        |OR                                              |     160|
|Vital Signs                     |Temperature                       |Temperature Location        |oral                                            |  218154|
|Vital Signs                     |Temperature                       |Temperature Location        |oral                                            |     277|
|Vital Signs                     |Temperature                       |Temperature Location        |Oral                                            | 1484935|
|Vital Signs                     |Temperature                       |Temperature Location        |ORAL                                            |  245320|
|Vital Signs                     |Temperature                       |Temperature Location        |Other                                           |    2096|
|Vital Signs                     |Temperature                       |Temperature Location        |OTHER (COMMENT)                                 |     129|
|Vital Signs                     |Temperature                       |Temperature Location        |Other (See Comment)                             |     190|
|Vital Signs                     |Temperature                       |Temperature Location        |PA CATHETER                                     |   14359|
|Vital Signs                     |Temperature                       |Temperature Location        |po                                              |    2957|
|Vital Signs                     |Temperature                       |Temperature Location        |PO                                              |     991|
|Vital Signs                     |Temperature                       |Temperature Location        |R                                               |    1324|
|Vital Signs                     |Temperature                       |Temperature Location        |R.                                              |     422|
|Vital Signs                     |Temperature                       |Temperature Location        |rec                                             |    2773|
|Vital Signs                     |Temperature                       |Temperature Location        |.rec                                            |     749|
|Vital Signs                     |Temperature                       |Temperature Location        |REC                                             |    1206|
|Vital Signs                     |Temperature                       |Temperature Location        |rectal                                          |   57334|
|Vital Signs                     |Temperature                       |Temperature Location        |Rectal                                          |   49150|
|Vital Signs                     |Temperature                       |Temperature Location        |RECTAL                                          |    3329|
|Vital Signs                     |Temperature                       |Temperature Location        |skin                                            |     394|
|Vital Signs                     |Temperature                       |Temperature Location        |Skin                                            |    1071|
|Vital Signs                     |Temperature                       |Temperature Location        |Skin Sensor                                     |    4751|
|Vital Signs                     |Temperature                       |Temperature Location        |T.                                              |     265|
|Vital Signs                     |Temperature                       |Temperature Location        |ta                                              |     413|
|Vital Signs                     |Temperature                       |Temperature Location        |.ta                                             |   10046|
|Vital Signs                     |Temperature                       |Temperature Location        |.Ta                                             |     280|
|Vital Signs                     |Temperature                       |Temperature Location        |TA                                              |    4431|
|Vital Signs                     |Temperature                       |Temperature Location        |.TA                                             |    3658|
|Vital Signs                     |Temperature                       |Temperature Location        |temp                                            |     550|
|Vital Signs                     |Temperature                       |Temperature Location        |temp art                                        |     321|
|Vital Signs                     |Temperature                       |Temperature Location        |Temp Artery                                     |   34438|
|Vital Signs                     |Temperature                       |Temperature Location        |Temperature Sensing Urinary Catheter            |    6896|
|Vital Signs                     |Temperature                       |Temperature Location        |Tempor                                          |     604|
|Vital Signs                     |Temperature                       |Temperature Location        |temporal                                        |   11083|
|Vital Signs                     |Temperature                       |Temperature Location        |Temporal                                        |  275406|
|Vital Signs                     |Temperature                       |Temperature Location        |TEMPORAL                                        |    1662|
|Vital Signs                     |Temperature                       |Temperature Location        |Temporal Artery                                 |    6029|
|Vital Signs                     |Temperature                       |Temperature Location        |TEMPORAL ARTERY                                 |   28882|
|Vital Signs                     |Temperature                       |Temperature Location        |Temporal artery scan                            |     419|
|Vital Signs                     |Temperature                       |Temperature Location        |Temporal Artery Scan                            |    7106|
|Vital Signs                     |Temperature                       |Temperature Location        |Temporal scan                                   |   25920|
|Vital Signs                     |Temperature                       |Temperature Location        |TEMPOROL                                        |     141|
|Vital Signs                     |Temperature                       |Temperature Location        |Temprl                                          |    1151|
|Vital Signs                     |Temperature                       |Temperature Location        |tym                                             |     312|
|Vital Signs                     |Temperature                       |Temperature Location        |tympanic                                        |   57111|
|Vital Signs                     |Temperature                       |Temperature Location        |Tympanic                                        |  106937|
|Vital Signs                     |Temperature                       |Temperature Location        |TYMPANIC                                        |   14342|
|Vital Signs                     |Temperature                       |Temperature Location        |undocumented                                    |   38550|
|Vital Signs and Infusions       |Electrolyte Replacement           |Electrolyte Replacement     |Calcium                                         |    2009|
|Vital Signs and Infusions       |Electrolyte Replacement           |Electrolyte Replacement     |Magnesium                                       |    8895|
|Vital Signs and Infusions       |Electrolyte Replacement           |Electrolyte Replacement     |Phosphate                                       |    3231|
|Vital Signs and Infusions       |Electrolyte Replacement           |Electrolyte Replacement     |Potassium                                       |   14006|
