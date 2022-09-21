Welcome to the feature-federated-learning wiki!

Federated Learning technique allows you to split your complex model training into small sub-models and these sub-models training to run on low power compute devices. Once training completes on low power compute devices , later aggregate sub-models into one unit (ML model), evaluate and then deploy on the target platform. Aggregation is performed by Aggregator and there are various components involved in this design. 


![image](https://user-images.githubusercontent.com/3078754/191566578-da86443b-1568-46f4-aec4-7b1d0487eab9.png)




Please note that all Sub-models will consume their own local dataset which will be sitting on the low power devices.


