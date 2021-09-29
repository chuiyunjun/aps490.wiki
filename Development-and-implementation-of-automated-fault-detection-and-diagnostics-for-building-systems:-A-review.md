** Summarized and formatted by: Chi Zhang

### ***Topic***: automated fault detection and diagnostic (AFDD)

#### 1. Introduction

Some classification of AFDD methods 
- 1. quantitative model-based
- 2. qualitative model-based 
- 3. process history-based methods

**drawback of the classification** : not separate the tasks inside an AFDD workflow or review the methods
applied for each task.

#### 2. What authors do: 
- 1. provide a modern take on the building AFDD problem  by separating the tasks of an AFDD process, comparing different methods among these tasks and discuss ways to improve them.
- 2. fundamentals of the problem based on theoretical AFDD research and data science are formulated. The authors
also present the underlying infrastructure requirements for a functioning building AFDD system and their implications on AFDD methodologies.
- 3. summarize future challenges of building AFDD research and suggests some solutions by examining other related
disciplines, such as machine learning and reliability engineering.


#### 3. Feature generation:
Feature generation helps the AFDD system to obtain more information through different process models.

3 types of process models:
- 1. black models: 
    * Description:
    Black-box models are more effective in HVAC and its components since those systems are usually
equipped with enough sensors to compare with the observer.
    * Implementation:
    e.g. curve fit, artificial neural network (ANN), principal component analysis (PCA), support vector machine (SVM)
- 2. white models:
    * Description: 
    White-box models are quantitative analytical models based on first principles. Those models are usually developed for simulation with precise representation of its underlying physical process. They are able to simulate fault states and are good at representing transient states. However, they are often too complex to implement and compute, require a lot of data input which may not always be available, and are very hard to calibrate/recalibrate due to a high degree of freedom.
    * Implementation:
    Most of the white-box model implementations produces estimated input and output states (\hat X and \hat Y) of a building system.
- 3. grey models:
    * Description:
    Grey-box models are analytical models loosely based on first principles, in which the model parameters can still be traced to the process's physical response. Compared to white-box models they are faster to compute and easier to calibrate and construct; while compared to black-box models they are more robust and can be used for parameter estimation.
    * Examples and application: 
    Examples of the usage of grey-box models in building AFDD for feature extraction includes **air conditioner models** , air handling units, chillers, VAV terminals and general HVAC applications.
    * Implementation:
    Formulating grey-box models requires expert knowledge and extensive measured data are required to train their model parameters, and may be less accurate than the blackbox model and white-box model counterparts.


Trend in *feature generation*: 
The number of articles using black-box models to detect faults has significantly increased since 2010, while the popularity of other methods remains relatively consistent. This can be explained by the increasingly powerful statistical models and machine learning algorithms, which became generalized enough to be applied to building systems. Among these black-box models, the most popular ones are PCA (17 papers), variations of autoregressive models (AR) (5
papers) and variations of ANN (4 papers).



#### 4. Fault detection and symptom generation

The task of fault detection is to detect faults within building systems
without necessarily identifying and isolating them.

- 1. **Conventionally fault detection -- discriminant analysis**
    * limit checking: using predefined threshold
    * trend checking: similar to limit checking, but uses first order derivatives to detect
anomalies.
    * moving average and exponential weighted moving average (EWMA): Some researchers have also adopted dynamic generation of limit checking thresholds.
    * using statistical models to update fault detection thresholds
- 2. **Authors' insight**:
      Discriminant analysis falls short for more complicated fault detection tasks, especially when a direct indicator of abnormal operation is not available for detecting less obvious faults, such as minor defects in AC motors. While it is possible to generate residual feature to describe this deviation through complex process models.Many other scholars decided to improve the decision models directly, such as fuzzy logic, pattern recognition or clustering-based methods, or simply use black-box models such as ANN for detecting abnormal states
 
#### 5. Fault diagnostics

The task of fault diagnostics is to determine the states
of all potential faults based on measurements, features symptoms and
other available information

- 1. Inference method 
    *Note:  when the causalities between faults and symptoms can be expressed
explicitly
- 2. Classification methods
    *Note:  when the causalities between faults and symptoms can ***NOT*** be expressed
explicitly
    * Common classification methods used in FDD systems include decision tree, geometrical classifier and artificial neural network classifier
    * Apply neural networks to train models 

#### Reference: