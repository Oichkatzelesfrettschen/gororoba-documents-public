Source: https://doi.org/10.17485/ijst/2016/v9is1/86189
PDF sha256: 253e139f0b3084edafcfe216430b2a7ac47d9c1efce1696c5ac37b7dd455715e
License: CC-BY-4.0
Language: eng
Fidelity: machine (failed: text-layer)

# Transcription of sundaram_2016_ann_dynamic_modelling_heat_exchanger.pdf

Transcription of `sundaram_2016_ann_dynamic_modelling_heat_exchanger.pdf` in this directory, 7 pages; each `## PDF page` heading marks a page of the PDF.

Method: Marker 1.10.2 (surya-ocr 0.17.1 on CUDA) over the whole PDF; formulas are LaTeX between `$` signs. Display equations are machine output, so the PDF is the authority for every quotation. The earlier transcription is in this file's history.

## PDF page 1

*ISSN (Print) : 0974-6846 ISSN (Online) : 0974-5645*

# **Artificial Neural Network Approach for Dynamic Modelling of Heat Exchanger for Data Prediction**

**N. Mohana Sundaram1 \*, S. N. Sivanandam2 and V. Renupriya1**

Faculty of Computer Science and Engineering, Karpagam Institute of Technology, Karpagam University, Coimbatore – 641021, Tamil Nadu, India; itismemohan@gmail.com, renupriyav@gmail.com Karpagam College of Engineering, Othakkal Mandapam – 641032, Tamil Nadu, India; sns12.kit@gmail.com

#### **Abstract**

**Objective:** Artificial Neural Networks became a powerful tool for dynamic modelling of non linear physical systems and for prediction of specific parameters of complex systems. This work aims to model a heat exchanger using different neural networks and to investigate their performance in predicting its outlet temperature. **Methods:** In this work four different neural networks namely Elman Recurrent Neural Networks (ERNN), Time Delay Neural Networks (TDNN), Cascade Feed Forward Neural Networks (CFFNN) and Feed Forward Neural Networks (FFNN) are modelled for the prediction of the outlet liquid temperature of a saturated steam heat exchanger from its liquid flow rate. A benchmark dataset consisting of 4000 tuples is used to train, validate and test the performance of each neural network model. **Findings:** All the four ANN models are trained, validated and tested which predicted the outlet temperature of the Heat exchanger with acceptable accuracy and the Elman Recurrent Neural Network is found to have the best accuracy by having the lowest Mean Square Error (MSE) and best Regression due to its feedback connections. **Applications:** The Artificial Neural Network Models simulated, especially the Elman Neural Networks are good at prediction of operational parameters of a physical system and hence can be used in prediction and forecasting of operational parameters of engineering, medical, financial and environmental systems.

Keywords: Artificial Neural Networks, Elman Recurrent Neural Network, Heat Exchanger, Prediction

## **1. Introduction**

Dynamic neural networks are good at modelling of non linear systems. Sen M et al[1](#page-5-0) applied neural networks to predict the dynamic behaviour and steady state of the heat exchangers. They established that using dynamic neural networks for modelling thermal process offer a reliable and fast way of prediction of their performance and the models can be updated continuousl[y1](#page-5-0) . Neural Networks were used for the prediction of heat transfer rates of shell and tube heat exchangers by Wang et al.[2](#page-5-0) . Patra et al. used the artificial neural networks for modeling the Intermediate Heat Exchanger (IHX) subsystem in nuclear reactor[3](#page-5-0) . Wind resource assessment and forecasting systems for forecasting wind speed and direction were proposed by Rotich et al.[4](#page-5-0) in which Feed Forward, Cascade Feed Forward and Elman Networks were used for modelling. Russo, et al. designed and implemented a neural network approach for prediction of temperatures of groundwater heat pump systems[5](#page-5-0) . The hybrid artificial neural network algorithms and k-nearest neighbor algorithms are used in blogger classification process[6](#page-5-0) . A control strategy which employs neural network predictive and fuzzy controller with an auxiliary manipulated variable was developed by Vasickaninova and Bakosov[a7](#page-5-0) for tubular heat exchanger used for pre-heating of petroleum by hot water. An online performance monitoring system for shell and tube heat exchanger was developed using Artificial Neural Networks (ANNs) by Ahilan et a[l8](#page-5-0) . Further neural networks have been used in thermal systems for performance prediction and dynamic control and heat transfer analysi[s4,9](#page-5-0) A comparative study of Feed Forward, Cascaded Forward, Elman networks and Self Organizing Map neural networks for intrusion detection

*<sup>\*</sup>Author for correspondence*

## PDF page 2

system was conducted by Nazi[r10](#page-5-0) . Mummadisetty et al[.11](#page-5-0) applied neural networks for the prediction of solar radiation. They used various neural networks namely MLP neural networks, Cascade Feed forward Neural Networks (CFNN) and Elman Recurrent Neural Networks (ERNN)[11](#page-5-0) . A hybrid method using decision tree and feed forward network is used in medical application for coronary heart disease risk prediction by Akila and Chandramathi[12](#page-6-0) . A hybrid fuzzy Jordan network is simulated and used for efficient and robust intrusion detection system by Dhivya and Sivananda[m13](#page-6-0) . An ANN approach is implemented for Enhancing the Performance of MANETS by Sumathi and Sundara[m14](#page-6-0) .

Motivated by the literature four types of Neural networks namely Elman Recurrent Neural Network (ERNN), Feed Forward Neural Network (FFNN), Time Delay Neural Network (TDNN) and Cascade Feed Forward Neural Network (CFFNN) are employed to model the heat exchanger to predict the outlet liquid temperature of a saturated steam heat exchanger from its liquid flow rate. The networks are trained, tested and their performance were analyzed and compared.

# **2. System Modelling for the Predictor**

The heat exchanger process is considered to be a significant benchmark example for nonlinear control design purpose. The data set is a bench mark data set contributed by Bittanti, MILANO (Italy[\)15](#page-6-0) which is obtained from Database for the Identification of Systems (DaISy), Department of Electrical Engineering, ESAT/SISTA, Leuven and Belgiu[m16](#page-6-0) . In this liquid-saturated steam heat exchanger process, pressurized saturated steam flowing through a copper tube heats the water. The outlet liquid temperature (th) is the output. The liquid flow rate (q) is the input. The inlet liquid temperature and the steam temperature are held at constant value[s15](#page-6-0) .

The Data set consists of

- a. Exchanger Inputs An array of 4000 scalar values representing 4000 time steps of liquid flow rates (q)
- b. Exchanger Targets An array 0f 4000 scalar values representing 4000 time steps of outlet liquid temperatures (th)

The sample time for this data was one second (1 sec). Out of the 4000 tuples 60% of the data are used for Training, 20% are used for validation and the remaining 20% are used for testing. The simulations are carried out with four different network models namely ERNN (Elman Recurrent Neural Network), FFNN (Feed Forward Neural Network), TDNN (Time delay Neural Network) and CFFNN (Cascade Feed Forward Neural Network) using the same data set and the same performance evaluation criteria.

The Mean Square Error (MSE) and the Regression are used as the evaluation criteria. Mean Square Error (MSE) is given by:

$$MSE = \frac{\sum (Actual\ Value - Predicted\ Value)^2}{n} = \frac{\sum (Error)^2}{n}$$

#### **2.1 Artificial Neural Networks**

Due to the non-algorithmic nature and the adaptive learning capability the artificial neural networks are considered as good computational models. The information is iteratively processed by training the networks using the input and output relationship of the past data.

#### *2.1.1 Feed Forward Neural Networks (FFNN)*

Feed Forward Neural Networks also called as Multi-Layer Perception Neural Network have an input layer, hidden layer (one or more) and an output layer consisting of nonlinearly-activating neurons. Each layer is connected to the next layer in a feed forward way. Figure. 1 shows a Feed Forward Neural Network.

In our work the sigmoid function is used as the activation function for the input-hidden layer and a linear function is used for hidden-output layer. A standard back propagation algorithm is used in FFNN for supervised learning

**Figure 1.** Feed forward neural network.

## PDF page 3

#### *2.1.2 Cascade Feed Forward Neural Networks (CFFNN)*

Cascade-forward networks include a connection from the input and every previous layer to following layers[17,18](#page-6-0) making them capable of learning high complexity associations[11](#page-6-0) . In CFFNN every input layer is connected to every other hidden layer in the cascade form. The CFFNN model is illustrated in Figure 2.

## *2.1.3 Elman Recurrent Neural Networks (ERNN)*

ELMAN neural network has an input layer, one or more hidden layer and a recurrent layer. The recurrent layer presents one step delay to the hidden layer. The recurrent link layer stores the detailed information of the hidden layer and this is found to retain the memory[18](#page-6-0) . The ERNN is illustrated in Figure 3.

**Figure 2.** Cascade feed forward neural network.

**Figure 3.** Elman Recurrent Neural Network with context laye[r11](#page-5-0) .

The ELMAN neural network is trained based on current input along with the past state outpu[t18](#page-6-0) . Elman neural networks are best suited for prediction related problems because of the recurrent connections.

#### *2.1.4 Time Delay Neural Networks (TDNN)*

Time Delay Neural Network (TDNN) is a network architecture with a tap delay line associated with its input. Time delay network enables the network to have an effective dynamic response to time series data[21](#page-6-0) .

#### **2.2 The Architecture**

As the data has one input parameter (liquid flow rate) the input layer has one neuron. Number of Hidden layer neurons play a vital role in the performance. If more number of neurons is present, then the error calculations may consume more time and the convergence may be slower. If less number of neurons is present, then the accuracy is lost. There is no Hard and fast rule or formula to fix the count of Hidden layer Neuron[s20](#page-6-0) .

In this work Number of Hidden Neurons are set as 3, 5, 10 and 12 and the performance is analyzed. The best results are obtained at 10 hidden layer neurons. There are different training algorithms like "Levenberg-Marquardt" (trainlm). Bayesian regression" (trainbr). Gradient descendent" (traindx). one step secant back propagation" (trainoss) etc., The Bayesian Regression (trainbr) is found to be an effective after several trail runs with different algorithms. Table 1 illustrates the architecture using which all the four neural networks are modelled.

## **2.3 Algorithm**

The following steps are performed to carry out the prediction process. This procedure is repeated for all the four networks.

**Table 1.** The Architecture for modelling

| Input Neurons        | 1                                                                             |  |
|----------------------|-------------------------------------------------------------------------------|--|
| Output Neurons       | 1                                                                             |  |
| No of Hidden Layers  | 1                                                                             |  |
| Hidden layer Neurons | 10                                                                            |  |
| Training Algorithm   | TrainBr - Bayesian Regularization Back<br>Propagation                         |  |
| Activation Function  | Tan Sigmoid for input-hidden layer<br>Linear function for hidden-output layer |  |
| Performance          | MSE                                                                           |  |

## PDF page 4

- 1. Initialize weights for input to hidden nodes and for hidden to output nodes.
- 2. Present training samples (x, t) to the neural network.
- 3. For each hidden unit calculate the output and present it to the output unit.
- 4. For each output unit calculate the output value. Compare with the target value and compute the error.
- 5. If the error doesn't meet the stopping criteria (specified error limit), update the weights and go to step 2.
- 6. If the error meets the stopping criteria (error limit specified) the training is completed.
- 7. Present the test data to the trained network and measure the performance metrics.

Using this procedure each neural network is trained, validated and the outputs are arrived. Figure 4 shows the flow diagram of the back propagation algorithm.

## **3. Simulation Results**

All the four Neural Networks considered for this work are modelled, trained, validated and tested for the prediction of the outlet liquid temperature of a liquid-saturated steam heat exchanger taking its liquid flow rate as input. The comparisons of the performance of the different Neural Networks are shown in Table 2.

The error plots are shown for all the networks from Figures 5a to 5d.

**Figure 4.** Flow diagram showing the algorithm.

**Table 2.** Performance evaluation of different neural networks

| Neural Network | MSE     | Regression R | Epochs |
|----------------|---------|--------------|--------|
| TDNN           | 1. 2289 | 0.75112      | 896    |
| ELMAN          | 0.0059  | 0.99989      | 848    |
| CFFNN          | 1.8948  | 0.56768      | 816    |
| FFNN           | 1.8911  | 0.56811      | 910    |

**Figure 5. (a)** Error plot of TDNN, **(b)** Error plot of ERNN, **(c)** Error plot of CFFNN, **(d)** Error plot of FFNN.

## PDF page 5

The output temperature plots are shown for all the networks from Figures 6a to 6d.

The regression plots for all the networks are shown from Figures 7a to 7d.

# **4. Performance Analysis and Discussion**

The Error Plots, Output temperature Plots and regression Plots for all the Networks are analyzed. Studying the

**Figure 6. (a)** Output plot of TDNN, **(b)** Output plot of ERNN, **(c)** Output plot of CFFNN, **(d)** Output plot of FFNN.

Output Temperature plots, it is clear that all the Networks have been trained and can predict the outlet temperature. But their performance varies. From Table 2 it is clear that the Elman Recurrent Neural Network has the lowest value of MSE = 0.0059 which confirms the best accuracy of prediction process.

## PDF page 6

**Figure 7. (a)** Regression plot of TDNN, **(b)** Regression plot of ERNN, **(c)** Regression plot of CFNN, **(d)** Regression plot of FFNN.

Based on the error plots it is evident that ERNN has the lowest error range between -0.15 and 0.2, whereas the other neural networks have the error range between -5 and +4. The regression coefficient of ERNN is R= 0.99899 which indicates that the output variable and the input variable are better related and the output follows the input linearly. The value of R for other Networks varies between 0.56119 and 0.75112 shows poor regression. The learning time is almost equal for all the networks as the number of Epochs lies between 816 and 910 not showing any significant difference. Hence it is evident that the ELMAN network acting as a recurrent network with the tuned weights yields faster convergence with minimal MSE and less iterative process. As the recurrent layer is found to copy one step delay of the hidden layer and as recurrent link layer stores the detailed information of the hidden layer naturally shows that the ERNN suits best for the time-series prediction process.

# **5. Conclusion**

In this paper the performance of different neural networks namely FFNN, CFFNN, ERNN and TDNN for the prediction of outlet temperature of a liquid-saturated steam heat exchanger are presented. The results prove that the Elman recurrent neural network achieves a better performance by reducing the mean square error and thereby increasing the prediction accuracy. The ERNN model will provide better predictions because it uses the additional information contained in the previous values using the feedback context layer.

## **6. References**

- 1. Diaz G, Sen M, Yang KT, McClain RL. Dynamic prediction and control of heat exchangers using artificial neural networks. International Journal of Heat and Mass Transfer. 2001 May; 44(9):1671–9.
- 2. Wang Q, Xie G, Zeng M, Luo L. Prediction of heat transfer rates for shell and tube heat exchangers by artificial neural networks approach. Journal of Thermal Science. 2006 Sep; 15(3):257–62.
- 3. Patra SR, Jehadeesan R, Rajeswari S, Satyamurthy SAV. Artificial neural network model for intermediate heat exchanger of nuclear reactor. International Journal of Computer Applications. 2010; 1(26):0975–8887.
- 4. Rotich NK, Backman J, Linnanen L, Daniil P. Wind resource assessment and forecast planning with neural networks. journal of sustainable development of energy. Water and Environment Systems. 2014; 2(2):174–90.
- 5. Russo SL, Taddia G, Gnavi L, Verda V. Neural network approach to prediction of temperatures around groundwater heat pump systems. Hydrogeology Journal. 2014 Feb; 22(1):205–16.
- 6. Gharehchopogh FS, Khaze SR, Maleki I. A new approach in bloggers classification with hybrid of k-nearest neighbor and artificial neural network algorithms. Indian Journal of Science and Technology. 2015 Feb; 8(3):237–46. DOI: 10.17485/ijst/2015/v8i3/59570.
- 7. Vasickaninova A, Bakosova M. Control of a heat exchanger using neural network predictive controller combined with auxiliary fuzzy controller. Applied Thermal Engineering. 2015 Oct 5; 89:1046–53.
- 8. Ahilan C, Kumanan S, Sivakumaran N. Online performance assessment of heat exchanger using artificial neural networks. International Journal of Energy and Environment. 2011; 2(5):829–44.
- 9. Xie GN, Wang QW, Zeng M, Luo LQ. Heat transfer analysis for shell-and-tube heat exchangers with experimental data by artificial neural networks approach. Applied Thermal Engineering. 2007 Apr; 27(5–6):1096–104.
- 10. Nazir A. A comparative study of different artificial neural networks based intrusion detection systems. International Journal of Scientific and Research Publications. 2013 Jul; 3(7):2250–3153
- 11. Mummadisetty BC, Puri A, Sharifahmadian E, Latifi S. A hybrid method for compression of solar radiation data using

## PDF page 7

- neural networks. International Journal of Communications, Network and System Sciences. 2015; 8:217–28.
- 12. Akila S, Chandramathi S. A hybrid method for coronary heart disease risk prediction using decision tree and multilayer perceptron. Indian Journal of Science and Technology, 2015 Dec; 8(34):0974–5645. DOI: 10.17485/ijst/2015/ v8i34/85947.
- 13. Dhivya A, Sivanandan SN. Hybrid fuzzy Jordan network for robust and efficient intrusion detection system. Indian Journal of Science and Technology. 2015 Dec; 8(34):1–10. DOI: 10.17485/ijst/2015/v8i34/76697.
- 14. Sumathi A, Sundaram BV. An ANN approach in ensuring cia triangle using an energy based secured protocol E-AODV for enhancing the performance in MANETS. Indian Journal of Science and Technology. 2015 Dec; 8(34):1–10. DOI: 10.17485/ijst/2015/v8i34/IPL0821.
- 15. Bittanti S, Piroddi L. Nonlinear identification and control of a heat exchanger: A neural network approach. Journal of the Franklin Institute. 1997 Jan; 334(1):135–53.
- 16. Moor DBLR. DaISy: Database for the Identification of Systems, Department of Electrical Engineering, ESAT/ STADIUS, KU Leuven, Belgium, [Used dataset: Liquidsaturated steam heat exchanger data set , Process Industry

- Systems section ,code *number .* [97-002] [Internet]. [cited 2016 Jan 09]. Available from: URL: http://homes.esat.kuleuven.be/~smc/daisy*/.*
- 17. Badde DS, Gupta AK, Patki VK. Cascade and feed forward back propagation artificial neural network models for prediction of compressive strength of ready mix concrete. IOSR Journal of Mechanical and Civil Engineering; 2013. p. 01–06.
- 18. Neural Network Tool Box [Internet]. [cited 2015 Dec 01]. Available from: http://in.mathworks.com/.
- 19. Sundaram NM, Sivanandam SN. Intelligent classifier model employing hybrid ELMAN neural network architecture and biogeography based optimization for data classification. International Journal of Applied Engineering Research. 2015 Nov; 10(15):35027–38.
- 20. Sundaram NM. Optimization of training phase of Elman neural networks by suitable adjustments on the network parameters. Proceedings of the International Conference on Systems, Science, Control, Communication, Engineering and Technology, ICSSCCET; 2015.
- 21. Time delay neural network [Internet]. [cited 2015 Dec 01]. Available from: https://en.wikipedia.org/wiki/Time\_delay\_ neural\_network.
