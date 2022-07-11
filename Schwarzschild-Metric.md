# Index
* Summary
* Metrics
* Code
* References

***

# Summary
The Schwarzchild Metric is a 4 dimensional metric tensor describing a singularity with no angular momentum, nor Electro-Magnetic field around it. The body is assumed to be perfectly spherical [1], and thus symmetrical.

The most commonly used coordinate system to describe such metric is a Spherical coordinate system, or Schwarzschild-Droste coordinate system, which would describe the orbit of an object free falling towards the massive body. 

![IMG_6974](https://user-images.githubusercontent.com/9025599/175790372-f2a42034-2eee-401c-bb37-6fc5cc870057.jpg)


***


# Metrics

![Captura de Tela 2022-06-25 às 17 24 21](https://user-images.githubusercontent.com/9025599/175789584-c9d77370-7510-4e8e-8a09-4dfc39c9beb2.png)

This Metric is a 4x4 metric expanded from the Lorentz-Minkowski metric, where the local velocity of an object is a function of the massive body's gravitational pull, and both Newton's Gravitational constant G, and Light's Speed C are implicit.

## Schwarzschild Transform

As with the Lorentz Transform, the Schwarzchild Transform has the purpose to shift from one Reference Frame's coordinate system to another, by providing a matrix that'll shift each element of said coordinate to no another. In this case, the Schwarzschild Transform is composed of both it's own gamma function, that makes sure the Null Geodesic Reference shifts to one that's not in rest, by finding the shift in local velocity, and another function that hits from <T, x, y, z> to <t, 𝑟, 𝜃, 𝜙>, using trigonometric functions. Below, the we can see that its gamma function is an adaption of Lorentz's, but only for the local frame, since it's velocity is local.

![IMG_6973](https://user-images.githubusercontent.com/9025599/175790380-d389478e-f717-4505-a3b8-d7721c784335.jpg)

***

# Code

## Summary

The main purpose of this code is to show an object's orbit around a massive Schwarzschild body, by using the examples from [2], [3] and [4].

Through the code, two references frames will be created, one at rest, and one not, and the tangential vector space, that'll transfer one to the other.

## Code

### Set Up

To set up the code, we used Latex to display equations and graphs, and python's time library to measure performance

![Captura de Tela 2022-07-11 às 16 32 07](https://user-images.githubusercontent.com/9025599/178343732-eb41e3f9-8887-4886-822c-7358e9ee42e9.png)

### Creatina the Space the basic coordinate system

Here a Manifold(The space around our massive body) was created. The Riemann Tensors will measure how it behaves when a body is projected there.

The coordinate system used to describe bodies in said Manifold was also declared, using the Schwarzschild-Droste spherical coordinate system, setting it as the main coordinate system.

![Captura de Tela 2022-07-11 às 16 33 17](https://user-images.githubusercontent.com/9025599/178344344-9b4a170d-f7fb-4994-9939-77a9ea5336a4.png)

***

# References
* [0]: "Gravity"- Hartle, James; Chapter 12.1
* [[1]: Schwartzchild Metric](https://jila.colorado.edu/~ajsh/bh/schwp.html)
* [[2]: SageManifolds Notebook Example 1]
(https://nbviewer.org/github/sagemanifolds/SageManifolds/blob/master/Notebooks/SM_basic_Schwarzschild.ipynb)
* [[3]: SageManifolds Notebook Example 2](https://nbviewer.jupyter.org/github/sagemanifolds/SageManifolds/blob/master/Notebooks/SM_Schwarzschild.ipynb)
* [[4]: SageManifolds Notebook Example 3]](https://nbviewer.jupyter.org/github/egourgoulhon/SageMathTour/blob/master/Notebooks/demo_pseudo_Riemannian_Schwarzschild.ipynb)