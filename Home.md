This project seeks to catalogue and document the research made about the math tool Sage Math for Jupyter, when used to simulate General Relativity metrics, when applied to black holes, and the efficiency of the used algorithms to process them, by comparing the time the computer used to process each metric.

***

## Computational Analysis Methodology:

In this research we will be using the O(f(x)) notation to describe the number of steps each search algorithm uses to complete a task, where f(x) will be completely speculative, based on parameter experimentation done in Jupyter and Sage Manifolds, and the return time.

### Sage Manifold Tensor Search

Through Experiments we can assume the calculation of each tensor searches said tensor's required elements through basic linear search, where the calculation of the resulting element is given in the instantiation of a Term Object

### Sage Manifold Plotting

Through Experiments we can assume the plotting is made on a predefined space, where it linearly calculates the vector value of each point, and the where the next point will be, where both are done by their own respective objects

***

## Basic Relativistic Terminology:


### Frame of Reference

A frame of reference is how an observer(element in the test environment), denotes the position and time of the elements present in the test environment, relative to them, and their observations.

### Coordinate System

Any set of variables that can be use to map a point to an environment. The most basic coordinate system is the Euclidean <x, y, z>, though for irregular surfaces other coordinate systems can be used such as <r, Θ, ɸ> to map a point in a sphere. Each Frame of Reference has its own coordinate system.

### Basis Vector

An observer describes each element's change in position in units of the basis vector associated to its coordinate. 

Example: If we use a football field as a basic measuring unit of length, or basis, we can say Manhattan is about 196.5 Football fields across

in the same vein, we can use base velocity vectors to describe other elements' velocities

### Metric

A square matrix with MxM dimensions, being M = {1,...n}, where q(i, j) will tell how the basis vector x(i, j) will change immediately.

Example: If we keep using football fields as a basic measuring unit, but with each measurement, it's length changes by 1ft, it's g(x, x) will basically have to say that every time we measure we have to do x - 1ft.

The most basic metric is a Minkowski Space Metric, which describes the shift for a flat space time, where the transformation between basis vector will be given by the Lorentz Transformation

<img width="1024" alt="Sem título 188" src="https://user-images.githubusercontent.com/9025599/171075079-4f8a7684-bd61-45fc-a5d1-14544d38b5cf.png">

### Christoffel Symbols

A X by X by X matrix composed of four 4 X 4 matrixes derived from the metric tensor. This Tensor stores how the metric changes across the surface, by analyzing how the basis vectors changes across a pathway geodesic.

Example: Suppose we still are measuring the length of Manhattan with the shrinking football fields. The Christoffel symbols will tell us the total change the ruler we are using(the football field) will suffer, when we finish measuring up Manhattan, where 𝛤(x, x, x) will tell how many feet total we lost measuring Manhattan, or how (x, x) will change across x