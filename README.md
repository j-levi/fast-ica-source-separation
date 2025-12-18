# FastICA — Source Separation (Mathematical Notes)

## Overview
This project implements Independent Component Analysis (ICA) using the FastICA algorithm to recover independent sources from observed mixtures. The notebooks explore centering, whitening, fixed-point iteration, and empirical performance on synthetic mixtures.

## ICA Model and Assumptions
- Mixing model: \(x = A s\), where \(x \in R^m\) are observed mixtures, \(s \in R^m\) are independent source signals, and A is an unknown invertible mixing matrix.
- Assumptions: sources are statistically independent and non-Gaussian (at most one Gaussian source). The goal is to find an unmixing matrix W such that \(u = W x\) approximates s up to permutation and scaling.

## Preprocessing: Centering and Whitening
1. Center: \(\tilde x = x - E[x]\).
2. Whiten (sphering): compute covariance \(C_{\tilde x} = E[\tilde x \tilde x^T]\), perform eigen-decomposition \(C = E D E^T\), and whiten via
$$
z = D^{-1/2} E^T \tilde x,
$$
so that \(E[zz^T] = I\). After whitening, the mixing reduces to an orthogonal matrix: \(z = V s\) with V orthogonal.

## FastICA Fixed-Point Algorithm (Symmetric)
FastICA finds rows w_i of W by maximizing non-Gaussianity (e.g., negentropy or kurtosis). A common fixed-point update for a single component is:
$$
w^{(new)} \leftarrow E[z g(w^T z)] - E[g'(w^T z)] w,
$$
where g is a suitable nonlinearity (e.g., \(g(u)=\tanh(u)\), \(g(u)=u^3\) for kurtosis) and g' is its derivative. Then normalize:
$$
w^{(new)} \leftarrow \frac{w^{(new)}}{\|w^{(new)}\|}.
$$
For multiple components, use symmetric orthogonalization (decorrelation) after each update:
$$
W \leftarrow (W W^T)^{-1/2} W.
$$
Convergence is assessed by the change in vectors (e.g., absolute dot product near 1).

## Non-Gaussianity Measures
- Kurtosis: \(\mathrm{kurt}(y) = E[y^4] - 3(E[y^2])^2\).
- Negentropy: \(J(y) = H(y_{gauss}) - H(y)\) where H is entropy; approximations via expectations of nonlinear functions are used in practice.

## Implementation Details
- Robust estimation of expectations uses sample means.
- Choice of g affects robustness and convergence speed; typical choices: \(g(u)=\tanh(u)\), \(g(u)=u^3\), \(g(u)=u\exp(-u^2/2)\).
- Whitening reduces ill-conditioning and reduces the search to orthogonal matrices.

## References
- Hyvarinen & Oja, "A Fast Fixed-Point Algorithm for Independent Component Analysis", Neural Computation, 1997.

## Files
See notebook Fast-ICA.ipynb for experiments and demos.
