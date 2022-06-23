This project seeks to catalogue and document the research made about the math tool Sage Math for Jupyter, when used to simulate General Relativity metrics, when applied to black holes, and the efficiency of the used algorithms to process them, by comparing the time the computer used to process each metric.

***

## Basic Terminology:


### Frame of Reference

A frame of reference is how an observer(element in the test environment), denotes the position and time of the elements present in the test environment, relative to them, and their observations.

### Coordinate System

Any set of variables that can be use to map a point to an environment. The most basic coordinate system is the Euclidean <x, y, z>, though for irregular surfaces other coordinate systems can be used such as <r, Θ, ɸ> to map a point in a sphere. Each Frame of Reference has its own coordinate system.

### Metric

A square matrix with MxM dimensions, being M = {1,...n}, where q(i, j) will tell the basis vector x(i, j) will change immediately. The most basic metric is a Minkowski Space Metric, which describes the shift for a flat space time, where the transformation between basis vector will be given by the Lorentz Transformation
<img width="1024" alt="Sem título 188" src="https://user-images.githubusercontent.com/9025599/171075079-4f8a7684-bd61-45fc-a5d1-14544d38b5cf.png">

