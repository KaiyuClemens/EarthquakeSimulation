# Earthquake Simulator

### Project Description

The goal of this project is to understand the nature of earthquakes through simulating them in Python.

Starting simple, I wanted to create a model of how an earthquake propagates through an ideal plane. To do this, I first wanted to understand how the ground moves during an earthquake. 
To do that, I studied how a spring oscillates. This can be considered a 0-dimensional model. The next step was to expand this into a 1-dimensional model. 
For the 1-dimensional model, I had to consider how neighboring nodes affect each other. Once the 1-dimensional model was working as intended, I expanded the model again to two dimensions.
The resulting product is shown below:

![Earthquake Propagation Graph](EarthquakePropagation.png)

A paramount part of the study of earthquakes is data analysis using seismometers. To simulate this, I took the data over time at a certain point to see the traces an earthquake leaves behind on a seismograph.
One such simulation is shown below:

![Seismometer Trace Graph](Seismometers.png)

### Next Steps

In the real world, we need to learn things about earthquakes from just the data from seismometers. To simulate that, I want to be able to predict characteristics of the earthquake from data from just the seismometers.
Additionally, I would like to simulate the propagation of different types of earthquakes on a plane that is not ideal. Lastly, I would like to expand the model once more to three dimensions. 
