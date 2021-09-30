** Summarized and formatted by: Shirley Zhang

### Summary
In this paper, three main Fault detection and diagnosis (FDD) methods (knowledge-based, model-based, and Data-Driven (DD) methods) are compared for large-scale HVAC systems, and all limitations and advantages related to each technique are discussed. Then, DD as the most proper FDD method for large scale HVAC systems is recommended.

After a brief comparison between the sub-categories of DD methods (statistical methods and data mining (DM) methods), DM methods were suggested as the preferred DD method for handling large scale HVAC systems. Then in the field of DM based FDD, a comprehensive review of supervised, unsupervised, and hybrid DM methods is provided. Semi-supervised (a subcategory of supervised method) and hybrid DM were recommended as the best DM approaches to handle large scale HVAC systems.

1. supervised learning  
* ability of supervised learning approaches is limited in finding new and simultaneous faults in large-scale HVAC
* synergetic effects of the faults cannot be detected with high accuracy
2. unsupervised learning
* no prior knowledge of known/previously unknown faults are required, can address this issue of synergistic faults
* post-mining steps of applied unsupervised methods are usually very time-consuming
* earlier research demonstrated that unsupervised learning has rarely been applied to the cases involving online knowledge discovery in buildings
3. hybrid-learning
* combines both supervised and unsupervised learning approaches
* choosing an appropriate combination of supervised and unsupervised learning methods can increase the accuracy and decrease the time of FDD

### Discussion points on specific ML models:
Training supervised ANN and deep learning may not be accurate enough to diagnosis the novel faults with a low rate of false alarms in the online FDD process. Defining a suitable threshold that can preserve the FDD process from false and missed alarms for ANN and DNN methods is challenging. Although more sophisticated DNN based methods such as generative adversarial networks can overcome this issue, they are usually time-consuming for large scale HVAC systems.

In contrast, the use of unsupervised methods, such as self-organized ANN, can speed up this process. On the other hand, using a cluster-based ANN can still lead to the problem of inaccuracy in the results and the occurrence of false alarms. In addition, this method is not suitable for application to all sorts of HVAC data for the FDD process. For instance, ANN does not work well when it is applied on valves binary time series data. Considering all the supervised-based FDD studies, the absence of adequate labeled data, simplified modeling, and the complexity of the synergetic effects of faults in the complicated HVAC systems, make diagnosing the source of faults quite difficult.

Supervised methods like classification methods do not need a long post-mining process, in contrast with the unsupervised methods like ARM, which contain massive amounts of data and have numerous redundant results. As a result, implementing both approaches to use a hybrid method shows more promise for FDD processes in HVAC systems.
