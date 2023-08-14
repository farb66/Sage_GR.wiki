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

A square matrix with MxM dimensions, being M = {1,...n}, where g[i, j] will inform the direction and magnitude of the v[i, j] vector at point x[i, j].

Example: If we keep using football fields as a base measuring unit, but with each measurement, its length is reduced by 1ft; so for a point at the end of each field, the vector magnitude will be v[i, j] - 1ft. 

Mapping the length of the field to the [x, x] axis, the g[x, x] scalar tells how the vector v[x, x] will change at the end of each field. For a player at the end of a given shrunken field, he'll have to run the length of the current field X times the new basis vector v'[x, x] = v[x, x]*g[x, x] to get to the end of the next field.

The most basic metric is a Minkowski Space Metric in euclidian coordinates [t, x, y, z], which describes the shift for a flat space time, where the transformation between different frames of reference is given by the Lorentz transformation.

<img src="https://user-images.githubusercontent.com/9025599/171075079-4f8a7684-bd61-45fc-a5d1-14544d38b5cf.png" width=75% height=75%>

### Vector Field

We can map on a surface a set of vectors, indicating how our basis will change if we move across it. 

Example: if we laid those shrinking football fields across the length of manhattan, each with a player at the end of it, their movement vectors will form a field of vectors. Every new player that stands at the end of a field, will have the same basis vector as the original player of that field.

### Vectors Changing in More Than One Direction

Depending on the shape of the manifold we are working with, the direction of an axis might changing, depending on what point the body we are measuring is. For that, the g[i, i] scalar is not enough to measure the change in basis. For that we use g[x, y], g[x, z] and other interpolations.

Example: We can't lay football field across manhattan lengthwise, once manhattan is not a perfect rectangle. For a better approximation we'd have to contour the edges of the island with the fields. This way the end of one field won't be parallel to the end of its sucessor, the player's v'[x, x] vector, then, will have to change accordingly, i.e.: it won't be an arrow parallel to the field length, but pointing diagonally. For that it'll have to interpolate with the g[x, y] and g[y, x] scalars.

![istockphoto-967993374-612x612](https://github.com/farb66/Sage_GR/assets/9025599/313cb74a-ebea-4c3c-8ac2-dd7a647a10c8)

### Parallel Transport

When you want to know the basis vector values for a position in the manifold that's not immediately adjacent to the current point position, you need to apply an operation called Parallel Transport, where a basis vector set parallel to the current one will e found anywhere along the current vector path, in the manifold.

Example: In our football field covered Manhattan, a player wants to run from the souther most point to the northern most along the Hudson shore. In order to know what direction he'll be facing at the end of his run, he traced a path along the fields nearest to the shore, and applied the parallel transport operation on that line, inputing his current direction and the velocity he pretends to run in. 

<img src="https://github.com/farb66/Sage_GR/assets/9025599/f3fd9162-c0cb-4240-85d3-a8c7ec3e6610" width=50% height=50%>

Since that the player, who can only runs straight lines along the field, is magically transported to the next closest field in his intended path, the line he ran will be, for him, both a straight line, and the shortest possible path, and the vector set found at the end, parallel to the his current one.

-->**Christoffel Symbols**

The operation that'd execute a basis set's parallel transport is called Christoffel Tensor, Or Christoffel Symbols(𝛤). It is a Tensor of X by X by X dimension. Given that the line is a product of the starting vector basis, as well as the manifold g metric tensor; we can measure any basis before and after the current by interpolating each g[i, j] with the v[k, l] vector we have, to measure all the possible changes along all possible axis, giving us X matrices.

[This might be useful to better understand such concept](https://youtu.be/3NnZzRb7L58)

Example: In the line projected to become the player's path through manhattan S, the Christoffel Tensor will be able to tell which direction the player is facing, as well as his speed (basis vector), independent on what field in that path he is standing right now. This is done by taking having the partial derivative of each component of the line, as detailed in the image below. 

<img src="https://github.com/farb66/Sage_GR/assets/9025599/6ca8f782-bb45-43cc-9d08-57db543123f0" width=75% height=75%>


### Riemann Tensors

While Christoffel Symbol can only tell you the basis vector along a projected 1D line, a manifold consists of a N-Dimensional vector space, and therefore, another tool is needed, if you need to describe the vector changes along the entire manifold; for that, a tool interpolating each line function at each axis, represented by it's respected Christoffel symbol, with each possible direction a line can be projected. That's the purpose of the Riemann Tensor: a 4D Tensor, that stores the basis vector change, independent of what line is being projected.

Example: Suppose that instead of only the shoreline, a player is given freedom to run across any field in the whole of Manhattan. Now there're far more than one line being projected from the player direction, but as many lines as combinations of fields. To know which direction he'd be facing at any of those lines, he'd have to use the Riemann tensor.

--> **Kretschmann scalar**

A Kretschmann scalar is an invariable function, meaning that, throughout a manifold, the expression is the same, independent of frame of reference, or worldline.

Given that the frame of reference F for any placement in a manifold is given by the current metric tensor g at [i, j], the tensor at [k, l], and the Riemman Transformation tensor R at [i, j, k, l], or g[i, j]*g[k, l]*R, the Kretschmann is K = F^2, where R down is just R [i, j, k, l], and R up is R [i, j, k, l] * (g[i, j]*g[k, l]*)^2.

If plugged into the corresponding axis, as the axis gets closer to the singularity, the expression should extrapolate to infinity, detecting that, there is in fact a singularity, instead of a quirk from the coordinate system, akin to spherical systems for flat spaces.