This page gives a short explanation of the mathematical details behind Operator Inference.
For a full treatment, see [\[1\]](./References).
Note that some notation has been altered for coding convenience and clarity.

**Contents**
- [**Problem Statement**](#problem-statement)
- [**Projection-based Model Reduction**](#projection-based-model-reduction)
- [**Operator Inference via Least Squares**](#operator-inference-via-least-squares)
- [**Extensions and Variations**](#extensions-and-variations)


## Problem Statement

Consider the (possibly nonlinear) system of _n_ ordinary differential equations with state variable **x**, input (control) variable **u**, and independent variable _t_:

<p align="center"><img src="./img/details/eq01.svg"></p>

where

<p align="center"><img src="./img/details/eq02.svg"></p>

This system is called the _full-order model_ (FOM).
If _n_ is large, as it often is in high-consequence engineering applications, it is computationally expensive to numerically solve the FOM.
This package provides tools for constructing a _reduced-order model_ (ROM) that is up to quadratic in the state **x** with optional linear control inputs **u**.
The procedure is data-driven, non-intrusive, and relatively inexpensive.
In the most general case, the code can construct and solve a reduced-order system with the polynomial form

<p align="center"><img src="./img/details/eq03.svg"></p>

where now

<p align="center"><img src="./img/details/eq04.svg"></p>

This reduced low-dimensional system approximates the original high-dimensional system, but it is much easier (faster) to solve because of its low dimension _r_ << _n_.


## Projection-based Model Reduction

Model reduction via projection occurs in three steps:
1. **Data Collection**: Gather snapshot data, i.e., solutions to the full-order model (the FOM) at various times / parameters.
2. **Compression**: Compute a low-rank basis (which defines a low-dimensional linear subspace) that captures most of the behavior of the snapshots.
3. **Projection**: Use the low-rank basis to construct a low-dimensional ODE (the ROM) that approximates the FOM.

This package focuses mostly on step 3 and provides a few light tools for step 2.

Let **X** be the _n_ x _k_ matrix whose _k_ columns are each solutions to the FOM of length _n_ (step 1), and let **V**<sub>_r_</sub> be an orthonormal _n_ x _r_ matrix representation for an _r_-dimensional subspace (step 2).
A common choice for **V**<sub>_r_</sub> is the POD basis of rank _r_, the matrix whose columns are the first _r_ singular vectors of **X**.
We call **X** the _snapshot matrix_ and **V**<sub>_r_</sub> the _basis matrix_.

The classical _intrusive_ approach to the projection step is to make the Ansatz

<p align="center"><img src="./img/details/eq05.svg"></p>

Inserting this into the FOM and multiplying both sides by the transpose of **V**<sub>_r_</sub> (Galerkin projection) yields

<p align="center"><img src="./img/details/eq06.svg"></p>

This new system is _r_-dimensional in the sense that

<p align="center"><img src="./img/details/eq07.svg"></p>

If the FOM operator **f** is known and has a nice structure, this reduced system can be solved cheaply by precomputing any involved matrices and then applying a time-stepping scheme.
For example, if **f** is linear in **x** and there is no input **u**, then

<p align="center"><img src="./img/details/eq08.svg"></p>

However, this approach breaks down if the FOM operator **f** is unknown, uncertain, or highly nonlinear.

## Operator Inference via Least Squares

Instead of directly computing the reduced operators, the Operator Inference framework takes a data-driven approach: assuming a specific structure of the ROM (linear, quadratic, etc.), solve for the involved operators that best fit the data.
For example, suppose that we seek a ROM of the form

<p align="center"><img src="./img/details/eq09.svg"></p>

We start with _k_ snapshots **x**<sub>_j_</sub> and inputs **u**<sub>_j_</sub>.
That is, **x**<sub>_j_</sub> is an approximate solution to the FOM at time _t_<sub>j</sub> with input **u**<sub>_j_</sub> = **u**(_t_<sub>_j_</sub>).
We compute the basis matrix **V**<sub>_r_</sub>  from the snapshots (e.g., by taking the SVD of the matrix whose columns are the **x**<sub>_j_</sub>) and project the snapshots onto the _r_-dimensional subspace defined by the basis via

<p align="center"><img src="./img/details/eq10.svg"></p>

We also require time derivative information for the snapshots.
These may be provided by the FOM solver or estimated, for example with finite differences of the projected snapshots.
With projected snapshots, inputs, and time derivative information in hand, we then solve the least-squares problem

<p align="center"><img src="./img/details/eq11.svg"></p>

Note that this minimum-residual problem is not (yet) in a typical linear least-squares form, as the unknown quantities are the _matrices_, not the vectors.
Recalling that the vector _2_-norm is related to the matrix Frobenius norm, i.e.,

<p align="center"><img src="./img/details/eq12.svg"></p>

we can rewrite the residual objective function in the more typical matrix form:

<p align="center"><img src="./img/details/eq13.svg"></p>

where

<p align="center"><img src="./img/details/eq14.svg"></p>

and where **1**<sub>_k_</sub> is a _k_-vector of 1's and _d(r,m) = 1 + r + r<sup>2</sup> + m_.
For our purposes, the ⊗ operator between matrices denotes a column-wise Kronecker product, sometimes called the [Khatri-Rao product](https://en.wikipedia.org/wiki/Kronecker_product#Khatri%E2%80%93Rao_product).

It can be shown [\[1\]](./References) that, under some idealized assumptions, the operators inferred by solving this data-driven minimization problem converge to the operators computed by explicit projection.
The key idea, however, is that the inferred operators can be cheaply computed without knowing the full-order model.
This is very convenient in "glass box" situations where the FOM is given by a legacy code for complex simulations but the target dynamics are known.

### Regularization

The minimization problem given above decouples into _r_ independent ordinary least-squares problems, one for each of the columns of **O**<sup>T</sup>.
Though each of the independent sub-problems are typically well-posed, they are also susceptible to noise from model misspecification, the truncation of the basis, numerical estimation of time derivatives, etc., and can therefore suffer from overfitting.
To combat this, the problems can be regularized with a Tikhonov penalization.
In this case, the complete minimization problem is given by

<p align="center"><img src="./img/details/eq15.svg"></p>

where **o**<sub>_i_</sub> is the _i_th row of **O** and **r**<sub>_i_</sub> is the _i_th row of **R**.
Selecting an appropriate regularizer **𝚪** is somewhat problem dependent; see [\[10\]](./References) for a principled approach.

### Implementation Note: The Kronecker Product

The [Kronecker product](https://en.wikipedia.org/wiki/Kronecker_product) ⊗ introduces some redundancies.
For example, **x** ⊗ **x** contains both _x_<sub>1</sub>_x_<sub>2</sub> and _x_<sub>2</sub>_x_<sub>1</sub>.
To avoid these redundancies, we introduce a "compact" Kronecker product which only computes the unique terms of the usual Kronecker product:

<p align="center"><img src="./img/details/eq16.svg"></p>

The dimension _r(r+1)/2_ arises because we choose _2_ of _r_ entries without replacement, i.e., this is a multiset coefficient:

<p align="center"><img src="./img/details/eq17.svg"></p>

When the compact Kronecker product is used, we call the resulting inferred quadratic operator **H**<sub>c</sub> instead of **H**.
We similarly define a cubic compact product recursively with the quadratic compact product and call the resulting cubic inferred operator **G**<sub>c</sub> instead of **G**.

## Extensions and Variations

### The Discrete Setting

The framework described above can also be used to construct reduced-order models for approximating _discrete_ dynamical systems, as may arise from discretizing PDEs in both space and time.
For instance, we can learn a discrete ROM of the form

<p align="center"><img src="./img/details/eq18.svg"></p>

The procedure is the same as described in the previous section with the exception that the snapshot matrix **X** has columns **x**<sub>_j_</sub> for _j = 0,1,...,k-1_, while the right-hand side matrix **R** has columns **x**<sub>_j_</sub> for _j = 1,2,...,k_.
Thus, the (not yet regularized) least-squares problem to be solved has the form

<p align="center"><img src="./img/details/eq19.svg"></p>

<!-- TODO: ### The Steady Setting -->

<!-- TODO: ### Lifting and Variable Transformations -->

<!-- TODO: ### Re-projection and Recovering Intrusive Models -->

<!-- TODO: ### Incorporating Nonlinear Terms with DEIM -->

<!-- TODO: ### Learning Parametric Models  -->
