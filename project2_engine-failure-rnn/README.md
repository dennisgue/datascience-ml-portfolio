# Engine Failure RNN (Predictive Maintenance)

**Goal:** Forecast turbofan engine failures ahead of time using LSTM on NASA C-MAPSS telemetry.  

**Dataset:** [C-MAPSSData.zip (NASA)](https://data.nasa.gov/docs/legacy/CMAPSSData.zip)

**Approach:** 
- Windowed `tf.data` pipelines  
- Sequence-to-one LSTM model (TensorFlow)  
- Class weighting, early stopping  
- Evaluation with AUC, precision, recall  

**Status:** Project setup phase (dataset and notebook preparation in progress).  

**Next steps:**  
- Download dataset  
- Perform EDA & labeling  
- Train baseline LSTM  
- Add results & visualization
