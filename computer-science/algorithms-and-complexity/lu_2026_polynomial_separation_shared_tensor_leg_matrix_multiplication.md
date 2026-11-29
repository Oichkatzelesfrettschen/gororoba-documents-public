Source: https://arxiv.org/abs/2610.18914v1
PDF sha256: b9f5231c18a786b07819150152072c75ddb50caf68453c57538c92b9fe34567f
License: CC-BY-4.0
Language: eng
Fidelity: machine (failed: text-layer)

# Transcription of lu_2026_polynomial_separation_shared_tensor_leg_matrix_multiplication.pdf

Transcription of `lu_2026_polynomial_separation_shared_tensor_leg_matrix_multiplication.pdf` in this directory, 5 pages; each `## PDF page` heading marks a page of the PDF.

Method: Marker 1.10.2 (surya-ocr 0.17.1 on CUDA) over the whole PDF; formulas are LaTeX between `$` signs. Display equations are machine output, so the PDF is the authority for every quotation. The earlier transcription is in this file's history.

## PDF page 1

# Polynomial Separation of a Shared Tensor Leg and Matrix Multiplication in Arbitrary Characteristic

#### Houxi Lü

October 9, 2026

#### Abstract

We improve the shared-leg separation construction in Proposition 3.1 of OpenAI, An Upper Bound of 9/4 for the Matrix Multiplication Exponent (October 2, 2026). If M tensor blocks have a common first space and independent matched sectors on their other two spaces, then M+n-1 copies of their matched sum degenerate to the full direct sum of the blocks, each tensored with an n-dimensional dot product. For n=M, this reduces the number of source copies from 5M to 2M-1. The construction uses polynomial interpolation and truncated local substitution, with no roots of unity or factorial denominators. It works over every field containing enough distinct elements. We verify that the remaining spectral and discrete-growth arguments of the cited preprint are independent of characteristic. Over an algebraic closure, the replacement therefore gives  $\omega \leq 9/4$  in every characteristic.

#### 1 The replacement and its setting

The separation problem is to make each block read its own copy of a shared input. In Proposition 3.1 of OpenAI [1], this is done by Fourier projection followed by a weight degeneration. We use evaluation of polynomials instead. Evaluation at M distinct points gives M independent input coordinates; a local substitution allows us to approach this evaluation map through restrictions of ordinary polynomial multiplication.

We follow the notation of the cited paper:  $A = \sum_h A_h$  denotes a matched sum,  $A \geq B$  means that B is a restriction of A,  $\otimes$  denotes tensor product, and  $A^{\oplus r}$  denotes a full direct sum of r copies. An integer r also denotes the direct sum of r scalar tensors, so  $A \otimes r \cong A^{\oplus r}$ . All spaces are finite-dimensional over a algebraically closed field F. Tensors are viewed as trilinear forms, and a restriction pulls a form back along a linear map on each of its three spaces.

We use  $\rightsquigarrow$  for an algebraic degeneration: the three pullback maps may have entries in  $F[\varepsilon, \varepsilon^{-1}]$ , provided that the resulting form is polynomial in  $\varepsilon$ ; its value at  $\varepsilon = 0$  is the target tensor. This extends the fixed-substitution, monomial-weight convention of Section 2.2 of the cited paper. Its interpolation argument still applies. Indeed, if the resulting polynomial family has degree L and constant term B, interpolation of its jth tensor power at jL + 1 distinct nonzero points gives

$$(jL+1)\lambda(A)^j \ge \lambda(B)^j$$
.

Over an infinite field, taking jth roots proves degeneration monotonicity for every tensor character  $\lambda$ .

## PDF page 2

### **2 Separation by polynomial multiplication**

**Proposition 2.1** (Shared-leg separation)**.** *Let M, n* ≥ 1*, and suppose that F contains at least M* + *n* − 1 *distinct elements. Let*

$$A_h: X \times Y_h \times Z_h \longrightarrow F \qquad (1 \le h \le M)$$

*be trilinear forms, and define their matched sum by*

$$A(x, y, z) = \sum_{h=1}^{M} A_h(x, y_h, z_h), \quad y \in \bigoplus_h Y_h, \quad z \in \bigoplus_h Z_h.$$

*Then*


$$A^{\oplus (M+n-1)} \leadsto \bigoplus_{h=1}^{M} (A_h \otimes B_X(n)).$$
 (2.1)

*Here BX*(*n*) *is the dot-product tensor*

$$B_X(n): F \times J \times J^{\vee} \longrightarrow F, \qquad (c, j, \varphi) \longmapsto c\varphi(j),$$

*for any n-dimensional space J. The direct sum on the right of* [\(2.1\)](#page-1-0) *has independent spaces on all three legs.*

*Proof.* We want the *h*th block to read only the *h*th copy of *X*. Polynomial interpolation provides exactly such coordinates. Choose distinct *a*1*, . . . , a<sup>M</sup>* ∈ *F* and put

$$P = F[t]_{< M}, \qquad J = F[u]/(u^n),$$

where *F*[*t*]*<d* denotes the polynomials of degree less than *d*. The map


$$e: P \longrightarrow F^M, \qquad p \longmapsto (p(a_1), \dots, p(a_M))$$
 (2.2)

is an isomorphism: a polynomial of degree less than *M* cannot vanish at all *M* points unless it is zero, and the dimensions agree. Thus *X* ⊗ *P* can supply the desired independent copies of *X*.

For each *h*, substitute *t* = *a<sup>h</sup>* + *εu* and define

$$\sigma_h(p,j) = p(a_h + \varepsilon u)j$$
 in  $J[\varepsilon]$ .

The substitution is defined on all of *F*[*t*]; in particular, *σ<sup>h</sup>* is bilinear on *P* × *J*. It has two useful properties. At *ε* = 0 it becomes *σh*(*p, j*) = *p*(*ah*)*j*, which reads exactly the evaluation coordinate in [\(2.2\)](#page-1-1). For *ε* ̸= 0, substitution identifies *F*[*t*]*<n* with *J*:

$$(t - a_h)^s \longmapsto \varepsilon^s u^s \qquad (0 \le s < n).$$

Both sides are bases, and all the displayed factors are invertible.

We now assemble these actions into one polynomial family on

$$\widetilde{X} = X \otimes P, \qquad \widetilde{Y} = \bigoplus_h (Y_h \otimes J), \qquad \widetilde{Z} = \bigoplus_h (Z_h \otimes J^{\vee}).$$

Define Φ(*ε*) on matching components by


$$\Phi(\varepsilon)(x \otimes p, y_h \otimes j, z_h \otimes \varphi) = A_h(x, y_h, z_h)\varphi(\sigma_h(p, j)), \tag{2.3}$$

## PDF page 3

and set it to zero on components with different Y- and Z-labels. Extend by trilinearity. Each coefficient is polynomial in  $\varepsilon$ . We will obtain this family by restricting M + n - 1 copies of A.

Put 
$$\ell = M + n - 1$$
,  $Q = F[t]_{\leq n}$  and  $W = F[t]_{\leq \ell}$ . Let

$$\mu: P \otimes Q \longrightarrow W, \qquad \mu(p,q) = pq$$

be ordinary multiplication, and let

$$C_{\mu}(p,q,\psi) = \psi(pq)$$
  $(p \in P, q \in Q, \psi \in W^{\vee})$ 

be its trilinear form. For each h, define

$$g_h: Q \longrightarrow J[\varepsilon], \quad q \longmapsto q(a_h + \varepsilon u), \qquad \iota_h: W \longrightarrow J[\varepsilon], \quad f \longmapsto f(a_h + \varepsilon u).$$

Here and below maps with polynomial coefficients are extended linearly over the parameter ring when composed. Substitution preserves products, so


$$\sigma_h \circ (\mathrm{id}_P \otimes g_h) = \iota_h \circ \mu. \tag{2.4}$$

This is the relation that connects our family to ordinary multiplication.

Work temporarily over  $F[\varepsilon, \varepsilon^{-1}]$ , so that  $g_h$  is invertible. Pull back  $A \otimes C_{\mu}$  along the three maps

$$\alpha = \mathrm{id}_{X \otimes P},$$

$$\beta = \bigoplus_{h} (\mathrm{id}_{Y_h} \otimes g_h^{-1}),$$

$$\gamma = \bigoplus_{h} (\mathrm{id}_{Z_h} \otimes \iota_h^{\vee}).$$

The maps on the last two legs take  $\widetilde{Y}$  to  $\bigoplus_h (Y_h \otimes Q)$  and  $\widetilde{Z}$  to  $\bigoplus_h (Z_h \otimes W^{\vee})$ , respectively. On the hth component, the auxiliary pairing becomes

$$(\iota_h^{\vee}\varphi)\big(\mu(p,g_h^{-1}j)\big) = \varphi\big(\sigma_h(p,j)\big)$$

by (2.4). Hence the pullback is precisely  $\Phi(\varepsilon)$ , including its zero terms on unmatched components. It remains to pay for  $C_{\mu}$ . Choose  $\ell$  distinct points  $b_1, \ldots, b_{\ell} \in F$ . Evaluation at these points identifies W with  $F^{\ell}$ . Multiplication in W can therefore be computed by evaluating the two inputs, multiplying their values at the  $\ell$  points, and interpolating the output. Thus

$$\ell \ge C_{\mu}, \qquad A^{\oplus \ell} \cong A \otimes \ell \ge A \otimes C_{\mu}.$$

Composing this fixed restriction with  $\alpha, \beta, \gamma$  gives Laurent-polynomial pullback maps from  $A^{\oplus \ell}$  whose result is the polynomial family  $\Phi(\varepsilon)$ .

Finally, at  $\varepsilon = 0$ , equation (2.3) reads

$$\Phi(0)(x \otimes p, y_h \otimes j, z_h \otimes \varphi) = p(a_h)A_h(x, y_h, z_h)\varphi(j).$$

Under  $id_X \otimes e : X \otimes P \cong \bigoplus_h X$ , the hth block reads only the hth copy of X. Its other two spaces are already separate. Consequently

$$\Phi(0) \cong \bigoplus_h (A_h \otimes B_X(n)),$$

which proves the degeneration.

The construction uses no roots of unity and no division by factorials. The inverse of  $g_h$  is simply  $j(u) \mapsto j((t-a_h)/\varepsilon)$ , using the representative of degree less than n in J. In particular, its Laurent-polynomial form is valid in every characteristic. The family  $\Phi$  has degree at most  $\min(M-1, n-1)$  in  $\varepsilon$ , since powers  $u^n$  and higher vanish in J.

## PDF page 4

### **3 The spectral comparison**

Let *F* now be infinite, and let *λ* be a tensor character in the sense of Section 2 of the cited paper: it is normalized, restriction-monotone, additive on full direct sums, and multiplicative on tensor products. Write *λ*(*BX*(*n*)) = *n <sup>p</sup><sup>X</sup>* , with *p<sup>X</sup>* ∈ [0*,* 1], as in its Section 2.1. Proposition [2.1](#page-1-3) and interpolation monotonicity give

$$(M+n-1)\lambda(A) \ge n^{p_X} \sum_h \lambda(A_h). \tag{3.1}$$

Taking *n* = *M* yields


$$(2M-1)\lambda(A) \ge M^{p_X} \sum_h \lambda(A_h). \tag{3.2}$$

This replaces the factor 5*M* in Proposition 3.1 of the cited paper.

The proof of its Corollary 3.2 now goes through with this new factor. To see precisely what changes, let *T* = P *<sup>i</sup> T<sup>i</sup>* be a matched sum and let *q* be a rational probability vector. In *T* <sup>⊗</sup>*<sup>N</sup>* retain only sector words containing *Nq<sup>i</sup>* copies of label *i*. There are

$$M_N = \frac{N!}{\prod_i (Nq_i)!}$$

blocks, each of character value Q *<sup>i</sup> λ*(*Ti*) *Nq<sup>i</sup>* . Equation [\(3.2\)](#page-3-0) gives

$$\lambda(T) \ge \left(\frac{M_N}{2M_N - 1}\right)^{1/N} M_N^{p_X/N} \prod_i \lambda(T_i)^{q_i}.$$

The first factor tends to 1, while log *M<sup>N</sup> /N* tends to the entropy *H*(*q*) = − P *i qi* log *q<sup>i</sup>* . By continuity in *q*, we recover exactly the original shared-leg inequality


$$\lambda(T) \ge e^{p_X H(q)} \prod_i \lambda(T_i)^{q_i}. \tag{3.3}$$

The factorials here count words as integers; they are not inverted in *F*. The improved finite copy count therefore preserves the entropy exponent. By itself it does not give a strict improvement below 9*/*4.

# **4 The consequence in positive characteristic**

The new separation argument works over every infinite field. To apply the remainder of the cited paper in positive characteristic, we need to check its other field-dependent steps. We record these checks rather than repeat its proofs.

First, the rank bound for polynomial multiplication follows from interpolation at distinct points, which is valid over any infinite field. Second, the determinant filtration in its Lemma 4.1 uses

$$0 \longrightarrow (uw - vs)V_{e-1} \longrightarrow V_e \otimes \operatorname{span}(s, w) \longrightarrow V_{e+1} \longrightarrow 0.$$

Here *V<sup>e</sup>* is the space of homogeneous degree-*e* forms in *u, v*, and the last map substitutes (*s, w*) = (*u, v*). It is surjective on monomials. Multiplication by *uw* − *vs* is injective, and its image has the dimension of the kernel. These facts hold in every characteristic, including 2. Multiplication by a first input preserves this kernel, so the block degeneration in that lemma also holds without a characteristic assumption.

## PDF page 5

Third, the three-sector construction in its Lemma 4.2 only uses coordinate restrictions, basis permutations, and integer weights of a degeneration parameter. It does not divide by 3: the uniform probability vector and its entropy are real numbers used to compare character values. Finally, the detecting-character proof in its Appendix A uses the ordered tensor semiring, flattening ranks, finite-dimensional real separation, compactness, and a fixed-point theorem. Every nonzero tensor still restricts to a scalar tensor over an arbitrary field, and all semiring and rank comparisons used there remain valid. The separation and fixed-point arguments concern real-valued states, not the characteristic of the tensor field.

These observations justify using Sections 4 and 5 and Appendix A of the cited paper over an algebraically closed field F of any characteristic, with Proposition 2.1 in place of its Proposition 3.1. For clarity, the resulting chain of inequalities is as follows. Put

$$t = (p_X + p_Y + p_Z)/3 > 0,$$
  $C(a,b) = \sum_{i=0}^{a-1} \sum_{j=0}^{b-1} x_i y_j z_{i+j},$ 

and use the original symmetrized profile

$$P(a,b) = \left(\prod_{\pi \in S_3} \lambda_{\pi}(C(a,b))\right)^{1/(6t)}.$$

Its concavity and shifted tripling follow from the two constructions just checked and (3.3). The real argument of Lemma 5.1 then gives

$$a^{4/3} \le P(a,a) \le (2a-1)^{1/t}$$
.

Consequently  $t \leq 3/4$ , and every character satisfies  $\lambda(T_d) \leq d^{9/4}$  for the matrix multiplication tensor

Consequency,  $\nu \equiv 5/3$ , and  $\nu \equiv 5/3$ , are  $T_d = \sum_{i,j,k=1}^d x_{ij} y_{jk} z_{ki}$ .

Write  $\nu = \inf_{d \geq 2} \log_d \mathbf{R}(T_d)$ , again as in the cited paper. Its detecting-character lemma, applied with  $k = \lceil d^{\nu} \rceil - 1$ , yields

$$d^{\nu} < d^{9/4} + 1.$$

Letting  $d \to \infty$  gives  $\nu \le 9/4$ . The recursive bilinear-algorithm argument in its proof of Theorem 1.1 therefore gives  $\omega_F \leq 9/4$ .

Corollary 4.1. For every algebraically closed field K, the matrix multiplication exponent satisfies  $\omega_K \leq 9/4$ . In particular, the bound holds in all but finitely many characteristics; in fact no characteristic needs to be excluded.

# Acknowledgements

I would like to thank GPT 6.1 Sol (OpenAI) and Deepseek V4.1 Flash (Deepseek) for completing a gap in an earlier proof, checking the validity of my proof and generating the format of this paper.

#### References

[1] OpenAI, An Upper Bound of 9/4 for the Matrix Multiplication Exponent, OpenAI Math Release preprint, 2026. OAI:Matrix-Multiplication-Nine-Fourths-October-2-2026.
