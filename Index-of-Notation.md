We generally denote scalars in lower case, vectors in bold lower case, matrices in upper case, and indicate low-dimensional quantities with a hat.
In the code, a low-dimensional quantity ends with an underscore, so that the model classes follow some principles from the [scikit-learn](https://scikit-learn.org/stable/index.html) [API](https://scikit-learn.org/stable/developers/contributing.html#apis-of-scikit-learn-objects).

## Dimensions

| Symbol | Code | Description |
| :----: | :--- | :---------- |
| <img src="./img/notation/eq01.svg"> | `n`  | Dimension of the full-order system (large) |
| <img src="./img/notation/eq02.svg"> | `r`  | Dimension of the reduced-order system (small) |
| <img src="./img/notation/eq03.svg"> | `m`  | Dimension of the input **u** |
| <img src="./img/notation/eq05.svg"> | `k`  | Number of state snapshots, i.e., the number of training points |
| <img src="./img/notation/eq06.svg"> | `s`  | Number of parameter samples for parametric training |
| <img src="./img/notation/eq07.svg"> | `p` | Dimension of the parameter space |
| <img src="./img/notation/eq08.svg"> | `d` | Number of columns of the data matrix _D_ |

<!-- | <img src="./img/notation/eq04.svg"> | `l` | Dimension of the output **y** | -->

<!-- ### Scalars

| Symbol | Code | Description |
| :----: | :--- | :---------- |
| <img src="./img/notation/eq09.svg"> | `nt`  | Number of time steps in a simulation |
| | `µ` | Scalar parameter (_p_ = 1). | -->


## Vectors

| Symbol | Code | Size | Description |
| :----: | :--- | :--: | :---------- |
| <img src="./img/notation/eq10.svg"> | `x` | <img src="./img/notation/eq01.svg"> | Full-order state vector |
| <img src="./img/notation/eq11.svg"> | `x_` | <img src="./img/notation/eq02.svg"> | Reduced-order state vector |
| <img src="./img/notation/eq12.svg"> | `xdot_` | <img src="./img/notation/eq02.svg"> | Reduced-order state time derivative vector |
| <img src="./img/notation/eq13.svg"> | `x_ROM` | <img src="./img/notation/eq01.svg"> | Approximation to **x** produced by ROM |
| <img src="./img/notation/eq14.svg"> | `c_` | <img src="./img/notation/eq02.svg"> | Learned constant term  |
| <img src="./img/notation/eq15.svg"> | `u` | <img src="./img/notation/eq03.svg"> | Input vector  |
| <img src="./img/notation/eq17.svg"> | `f(t,x,u(t))` or `f(x,u)` | <img src="./img/notation/eq01.svg">  | Full-order system operator |
| <img src="./img/notation/eq18.svg"> | `f_(t,x_,u(t))` or `f(x_,u)` | <img src="./img/notation/eq02.svg">  | Reduced-order system operator |
| <img src="./img/notation/eq19.svg"> | `np.kron(x,x)` | <img src="./img/notation/eq20.svg"> | Quadratic Kronecker product of full state |
| <img src="./img/notation/eq21.svg"> | `np.kron(x_,x_)` | <img src="./img/notation/eq22.svg">  | Quadratic Kronecker product of reduced state |
| <img src="./img/notation/eq23.svg"> | `utils.kron2c(x_)` | <img src="./img/notation/eq24.svg">  | Compact quadratic Kronecker product of reduced state |
| <img src="./img/notation/eq25.svg"> | `np.kron(x,np.kron(x,x))` | <img src="./img/notation/eq26.svg"> | Cubic Kronecker product of full state |
| <img src="./img/notation/eq27.svg"> | `np.kron(x_,np.kron(x_,x_))` | <img src="./img/notation/eq28.svg">  | Cubic Kronecker product of reduced state |
| <img src="./img/notation/eq29.svg"> | `utils.kron3c(x_)` | <img src="./img/notation/eq30.svg">  | Compact cubic Kronecker product of reduced state |
| <img src="./img/notation/eq31.svg"> | `vj` | <img src="./img/notation/eq01.svg"> | _j_<sup>th</sup> subspace basis vector, i.e., column _j_ of **V**<sub>_r_</sub> |

<!-- | **y**  | `y`             | Output vector | -->
<!-- | **y_ROM**, **y~** | `y_ROM`      | Approximation to **y** produced by ROM | -->

## Matrices

| Symbol | Code | Shape | Description |
| :----: | :--- | :---: | :---------- |
| <img src="./img/notation/eq32.svg"> | `Vr` | <img src="./img/notation/eq33.svg"> | low-rank basis of rank _r_ (usually the POD basis) |
| <img src="./img/notation/eq34.svg"> | `X` | <img src="./img/notation/eq35.svg"> | Snapshot matrix |
| <img src="./img/notation/eq36.svg"> | `Xdot` | <img src="./img/notation/eq35.svg"> | Snapshot time derivative matrix |
| <img src="./img/notation/eq37.svg"> | `U` | <img src="./img/notation/eq38.svg"> | Input matrix (inputs corresonding to the snapshots) |
| <img src="./img/notation/eq41.svg"> | `X_` | <img src="./img/notation/eq42.svg"> | Projected snapshot matrix |
| <img src="./img/notation/eq43.svg"> | `Xdot_` | <img src="./img/notation/eq42.svg"> | Projected snapshot time derivative matrix |
| <img src="./img/notation/eq44.svg"> | `D` | <img src="./img/notation/eq45.svg"> | Data matrix |
| <img src="./img/notation/eq46.svg"> | `O` | <img src="./img/notation/eq47.svg"> | Operator matrix |
| <img src="./img/notation/eq48.svg"> | `R` | <img src="./img/notation/eq49.svg"> | Right-hand side matrix |
| <img src="./img/notation/eq50.svg"> | `P` | <img src="./img/notation/eq51.svg"> | Tikhonov regularization matrix |
| <img src="./img/notation/eq52.svg"> | `A` | <img src="./img/notation/eq53.svg"> | Full-order linear state matrix |
| <img src="./img/notation/eq54.svg"> | `A_` | <img src="./img/notation/eq55.svg"> | Reduced-order linear state matrix |
| <img src="./img/notation/eq56.svg"> | `H` | <img src="./img/notation/eq57.svg"> | Full-order matricized quadratic state tensor |
| <img src="./img/notation/eq58.svg"> | `H_` | <img src="./img/notation/eq59.svg"> | Reduced-order matricized quadratic state tensor |
| <img src="./img/notation/eq60.svg"> | `Hc_` | <img src="./img/notation/eq61.svg"> | Compact reduced-order matricized quadratic state tensor |
| <img src="./img/notation/eq62.svg"> | `G` | <img src="./img/notation/eq63.svg"> | Full-order matricized quadratic state tensor |
| <img src="./img/notation/eq64.svg"> | `G_` | <img src="./img/notation/eq65.svg"> | Reduced-order matricized quadratic state tensor |
| <img src="./img/notation/eq66.svg"> | `Gc_` | <img src="./img/notation/eq67.svg"> | Compact reduced-order matricized quadratic state tensor |
| <img src="./img/notation/eq68.svg"> | `B` | <img src="./img/notation/eq69.svg"> | Full-order input matrix |
| <img src="./img/notation/eq70.svg"> | `B_` | <img src="./img/notation/eq71.svg"> | Reduced-order input matrix |

<!-- | <img src="./img/notation/eq72.svg"> | `C` | <img src="./img/notation/eq73.svg"> | Full-order output matrix | -->
<!-- | <img src="./img/notation/eq74.svg"> | `C_` | <img src="./img/notation/eq75.svg"> | Reduced-order output matrix | -->
<!-- | <img src="\hat{N}_i"> | `Ni_` | <img src="./img/notation/eq55.svg"> | Bilinear state-input matrix for _i_th input | -->
