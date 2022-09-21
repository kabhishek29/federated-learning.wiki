Welcome to the feature-federated-learning wiki!

Federated Learning technique allows you to split your complex model training into small sub-models and these sub-models training to run on low power compute devices. Once training completes on low power compute devices , later aggregate sub-models into one unit (ML model), evaluate and then deploy on the target platform. Aggregation is performed by Aggregator and there are various components involved in this design. 


![image](https://user-images.githubusercontent.com/3078754/191565249-14b7eef3-76db-4531-8bd6-47227a0e46d7.png)



Please note that all Sub-models will consume their own local dataset which will be sitting on the low power devices.


