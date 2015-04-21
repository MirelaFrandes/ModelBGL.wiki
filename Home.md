### Modeling Continuous Blood Glucose Measurements

#### Background: 
Maintaining blood glucose (BG) of type 1 diabetes patients at normal values is a challenging task due to e.g., variable insulin reactions, diets, lifestyles, emotional conditions, etc. Moreover, hyperglycemic and hypoglycemic events can generate various short-term or long-term complications (e.g., diabetic ketoacidosis, retinopathy, neuropathy, etc.). Therefore, predictions of further BG values are of great importance for self-diabetes management. 

#### Materials and Methods: 
##### Dataset

Fifteen type 1 diabetes patients, following insulin therapy, were monitored for from 4 to 7 days (average, 5.73±1.03) in free-living conditions. The dataset consisted of eight woman and seven men whose ages ranges from 28 to 64 years (average, 41.2 ±13.36 years) with a body mass index from to    (average, ) and hemoglobin A1c level from to (average, ). Patients wore the Guardian CGM system (Medtronic iPro2), which reports an average s.c. glucose value every 5 minutes. There was also recorded the time when an external event occurred, e.g. medication, meal, exercise, other event. The time interval was divided into five periods, i.e. breakfast from 6 am to 10 am, lunch from 12.30 pm to 4 pm, dinner from 6 pm to 9.30 pm, evening from 9.30 pm to 0 am, and sleeping from 0 am to 6 am. The glucose target range was set between 70 mg/dL and140 mg/dL. For each patient, the risk assessment was evaluated: the low blood glucose index (LBGI), the high blood glucose indexes (HBGI), as well as the blood glucose risk index (BGRI = LBGI + HBGI) were computed. The LBGI and the HBGI have been linked to the frequency and extent of hypoglycemic and hyperglycemic episodes, respectively. The BGRI is a measure of overall glucose variability when focusing to the relationship between glucose variability and risks for hypo- and hyper-glycaemia. We have observed that both patients at low and high risk of hypoglycemia are being part of the dataset: LBGI ranges from to (average,  ), HBGI ranges from to (average,  ), BGRI ranges from to (average,  ).
Glucose values prediction
     BG values are considered as components of time-series. For each patient, a different time-series is generated including measurements acquired during 4 to 7 days (average, 5.73±1.03) in free-living conditions. The prediction problem is simply the determination of further time-series values at every 5 minutes, which is the sampling period of the CGM system used in the study. The prediction horizons are firstly fixed at 30 min and 60 min, and subsequently extended to 2 hours. In addition, diurnal and nocturnal events were equally treated.

##### Determination of the input

The glucose model is fed with three different input cases. In the first case, denoted herein as〖 Case 1〗_GL, the input consists of the time-series glucose values (gl) within a certain number of days, which varies for each patient according to the total monitoring period, and the hour of day (h) identifying the 24-h intervals within a day. Shortly, the first case includes only the essential data need for prediction. In the second case, denoted as〖 Case 2〗_GL, the input consists of gl values, the hour of day, and several exogenous variables, which indicate when an event (e.g. medication, meal, exercise, or other event) has occurred. Basically, the additional information is integrated into the model as Boolean vectors, which have the same length as the time-series of gl values. In the third case, denoted as〖 Case 3〗_GL, the input includes gl values, the hour of day, and the exogenous variables considered in〖 Case 2〗_GL. Moreover, additional information is integrated for accounting if a hypoglycemic event has occurred into the last three hours. – This should be modeled as… (More information?! Probably yes, which one? Should include all information combined into variables)

In summary, the three input cases describe the main data categories, i.e., the first case uses only the glucose signal itself, the second case includes, in addition, the time when an external event occurred, while the third case considers all the information available from the CGM.

##### Choice of lags-size

We consider time-varying lagged variables: prediction at the first 30 min horizon uses a large range of time lags, chosen based on the ACT function (e.g., 24 for a patient). The next 30 min prediction considers a lower range of time lags (e.g., 12), which will decrease as the next 30 min predictions will be computed (e.g., 6 lags, and 3 lags).

##### Evaluation criteria


