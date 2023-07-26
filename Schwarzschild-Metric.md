# Index
* Summary
* Metrics
* Code
* References

***

# Summary
The Schwarzchild Metric is a 3+1 dimensional metric tensor describing a body with no angular momentum, nor Electro-Magnetic field around it. The body is assumed to be perfectly spherical [1], and therefore symmetrical.

The most commonly used coordinate system to describe such metric is a spherical coordinate system called Schwarzschild-Droste coordinate system, which would describe the orbit of a free falling, test object, towards the test body, by measuring the horizontal, and vertical angles, as well as the distance expressed in terms of radius, from the body's center.

<img src="https://user-images.githubusercontent.com/9025599/175790372-f2a42034-2eee-401c-bb37-6fc5cc870057.jpg" width=75% height=75%>


***


# Metrics

<img src="https://user-images.githubusercontent.com/9025599/175789584-c9d77370-7510-4e8e-8a09-4dfc39c9beb2.png" width=75% height=75%>


This metric tensor, g, is a 4x4 metric expanded from the Lorentz-Minkowski metric, giving global frame of reference(Frame of Reference of an object with v = c, or rest), in order to generalize the measurements; where the test object's current velocity, in its local frame of reference, is a function of the body's gravitational pull, given by the Newtonian Field Equation.

## Schwarzschild Transform

As with the Lorentz Transform, the Schwarzchild Transform has the purpose to shift from one Reference Frame's coordinate system to another, by providing a matrix that'll shift each element of said coordinate to no another. In this case, the Schwarzschild Transform is composed of both it's own gamma function, that makes sure the Null Geodesic Reference shifts to one that's not in rest, by finding the shift in local velocity, and another function that hits from <T, x, y, z> to <t, 𝑟, 𝜃, 𝜙>, using trigonometric functions. Below, the we can see that its gamma function is an adaption of Lorentz's, but only for the local frame, since it's velocity is local.

<img src="https://user-images.githubusercontent.com/9025599/175790380-d389478e-f717-4505-a3b8-d7721c784335.jpg" width=100% height=100% >

***

# Code

## Summary

The following code show's the test object's free falling orbit around a Schwarzschild body, by using the examples from [2], [3] and [4].

Through the code, two references frames will be created, one at rest(the global frame), and one free falling, where the metric tensor will serve as the tangential vector field making the transition between them.

## Code

### Set Up

To set up the code, used Latex to display equations and graphs, and python's time library to measure performance

<img src="https://user-images.githubusercontent.com/9025599/178343732-eb41e3f9-8887-4886-822c-7358e9ee42e9.png" width=100% height=100%>


### Creating the Space the basic coordinate system

Here a Manifold(The space around our massive body) was created. The Riemann Tensors will measure how it behaves when a body is projected there.

The coordinate system used to describe bodies in said Manifold was also declared, using the Schwarzschild-Droste spherical coordinate system, setting it as the main coordinate system.

![Captura de Tela 2022-07-11 às 16 33 17](https://user-images.githubusercontent.com/9025599/178344344-9b4a170d-f7fb-4994-9939-77a9ea5336a4.png)

### Declaring the Transform Metric

Here, by using the Schwarzschild Radius, previously derived, and the Transform, we create a defined object from the Metric class, containing the Basis Transform for each axis from an In Rest Reference Frame to a Schwarzchild-Droste Frame. 

This metric object is not a generic python matrix object, since it can only contain another SageMath type: expressions. Those expressions are defined by the programmer, and can be operated upon, such as we see in the calculation of its Christoffel Symbols, where the operations routine to Calculate such Metric is also stored in the Metric class, being a set of interpolating matricial expressions taking the elements of g as argument. This is a linear process, but only calculated once, then stored into memory, as asserted by an experiment in timing between each command line, where the Christoffel symbol calculation would be a product of (N*N)^2 or in this case (4x4)^2, combining g with itself, or O((N^2)^2) = O(N^4) search complexity, with N being the number of dimensions being treated, with each coordinate axis having its own NxN matrix storing how it shifts across each axis, being calculated by using the Lagrangian path of least energy, using a complexity of O(Nˆ2) for the inverse matrix, having a total complexity of O(N^4) + O(N^2) = O(N^4).

In this case, the perpendicular axis allow us to have a diagonal metric, so most of the Christoffel symbol will be populated by 0s. 

![Captura de Tela 2022-07-12 às 15 56 06](https://user-images.githubusercontent.com/9025599/178572651-30465fd6-dac7-45f5-b03a-430ca3b6187e.png)

### Riemann Tensor

To calculate the area's distortion we calculate the variation of the Christoffel symbols across each of the coordinate axis, as stated before. This is a 4 dimensional matrix of 4x4x4x4 order, or a ((N*N)^2)^2 order of search complexity, since we combine the Christoffel symbols with itself to see the shift in the world line to produces. The final search complexity would be O((N^4)^2) = O(N^8) with the calculation complexity being the same as Christoffel's, so the total complexity will result in O(N^8)


![Captura de Tela 2022-08-01 às 16 10 03](https://user-images.githubusercontent.com/9025599/182227447-c64755bd-bc9a-4f0d-b4fc-ebceff22b2ea.png)

***

# References
* [0]: "Gravity"- Hartle, James; Chapter 12.1
* [[1]: Schwartzchild Metric](https://jila.colorado.edu/~ajsh/bh/schwp.html)
* [[2]: SageManifolds Notebook Example 1](https://nbviewer.org/github/sagemanifolds/SageManifolds/blob/master/Notebooks/SM_basic_Schwarzschild.ipynb)
* [[3]: SageManifolds Notebook Example 2](https://nbviewer.jupyter.org/github/sagemanifolds/SageManifolds/blob/master/Notebooks/SM_Schwarzschild.ipynb)
* [[4]: SageManifolds Notebook Example 3](https://nbviewer.jupyter.org/github/egourgoulhon/SageMathTour/blob/master/Notebooks/demo_pseudo_Riemannian_Schwarzschild.ipynb)