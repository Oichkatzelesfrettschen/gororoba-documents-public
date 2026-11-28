Source: https://arxiv.org/abs/2610.18914v1
PDF sha256: b9f5231c18a786b07819150152072c75ddb50caf68453c57538c92b9fe34567f
License: CC-BY-4.0

# Transcription of lu_2026_polynomial_separation_shared_tensor_leg_matrix_multiplication.pdf

Transcription of `lu_2026_polynomial_separation_shared_tensor_leg_matrix_multiplication.pdf` in this directory, 5 pages; each `## PDF page` heading marks a page of the PDF.

Method: no page was sent to OCR; pages 1-5 from the PDF's own text layer (pdftotext version 26.01.0 with the TeX glyph-name table sha256 964f0780f6b9, one page at a time). No page was compared against its rendered image; OCR errors remain where a scan is unclear, so the PDF is the authority for every quotation.

## PDF page 1

Polynomial Separation of a Shared Tensor Leg
and Matrix Multiplication in Arbitrary Characteristic
Houxi Lü

arXiv:2610.18914v1 [cs.CC] 12 Oct 2026

October 9, 2026

Abstract
We improve the shared-leg separation construction in Proposition 3.1 of OpenAI, An Upper
Bound of 9/4 for the Matrix Multiplication Exponent (October 2, 2026). If M tensor blocks have
a common first space and independent matched sectors on their other two spaces, then M + n − 1
copies of their matched sum degenerate to the full direct sum of the blocks, each tensored with
an n-dimensional dot product. For n = M , this reduces the number of source copies from 5M to
2M − 1. The construction uses polynomial interpolation and truncated local substitution, with
no roots of unity or factorial denominators. It works over every field containing enough distinct
elements. We verify that the remaining spectral and discrete-growth arguments of the cited
preprint are independent of characteristic. Over an algebraic closure, the replacement therefore
gives ω ≤ 9/4 in every characteristic.

1

The replacement and its setting

The separation problem is to make each block read its own copy of a shared input. In Proposition
3.1 of OpenAI [1], this is done by Fourier projection followed by a weight degeneration. We use
evaluation of polynomials instead. Evaluation at M distinct points gives M independent input
coordinates; a local substitution allows us to approach this evaluation map through restrictions of
ordinary polynomial multiplication.
∑
We follow the notation of the cited paper: A = h Ah denotes a matched sum, A ≥ B means
that B is a restriction of A, ⊗ denotes tensor product, and A⊕r denotes a full direct sum of r
∼ A⊕r . All spaces are
copies. An integer r also denotes the direct sum of r scalar tensors, so A ⊗ r =
finite-dimensional over a algebraically closed field F . Tensors are viewed as trilinear forms, and a
restriction pulls a form back along a linear map on each of its three spaces.
We use ⇝ for an algebraic degeneration: the three pullback maps may have entries in F [ε, ε−1 ],
provided that the resulting form is polynomial in ε; its value at ε = 0 is the target tensor. This
extends the fixed-substitution, monomial-weight convention of Section 2.2 of the cited paper. Its
interpolation argument still applies. Indeed, if the resulting polynomial family has degree L and
constant term B, interpolation of its jth tensor power at jL + 1 distinct nonzero points gives
(jL + 1)λ(A)j ≥ λ(B)j .
Over an infinite field, taking jth roots proves degeneration monotonicity for every tensor character
λ.

1

## PDF page 2

2

Separation by polynomial multiplication

Proposition 2.1 (Shared-leg separation). Let M, n ≥ 1, and suppose that F contains at least
M + n − 1 distinct elements. Let
Ah : X × Yh × Zh −→ F

(1 ≤ h ≤ M )

be trilinear forms, and define their matched sum by
M
∑

A(x, y, z) =

y∈

Ah (x, yh , zh ),

h=1

⨁

z∈

Yh ,

h

⨁

Zh .

h

Then
A⊕(M +n−1) ⇝

M
⨁
(

)

Ah ⊗ BX (n) .

(2.1)

h=1

Here BX (n) is the dot-product tensor
BX (n) : F × J × J ∨ −→ F,

(c, j, φ) ↦−→ cφ(j),

for any n-dimensional space J. The direct sum on the right of (2.1) has independent spaces on all
three legs.
Proof. We want the hth block to read only the hth copy of X. Polynomial interpolation provides
exactly such coordinates. Choose distinct a1 , . . . , aM ∈ F and put
J = F [u]/(un ),

P = F [t]<M ,

where F [t]<d denotes the polynomials of degree less than d. The map
e : P −→ F M ,

(

p ↦−→ p(a1 ), . . . , p(aM )

)

(2.2)

is an isomorphism: a polynomial of degree less than M cannot vanish at all M points unless it is
zero, and the dimensions agree. Thus X ⊗ P can supply the desired independent copies of X.
For each h, substitute t = ah + εu and define
σh (p, j) = p(ah + εu)j

in J[ε].

The substitution is defined on all of F [t]; in particular, σh is bilinear on P × J. It has two useful
properties. At ε = 0 it becomes σh (p, j) = p(ah )j, which reads exactly the evaluation coordinate in
(2.2). For ε ̸= 0, substitution identifies F [t]<n with J:
(t − ah )s ↦−→ εs us

(0 ≤ s < n).

Both sides are bases, and all the displayed factors are invertible.
We now assemble these actions into one polynomial family on
X̃ = X ⊗ P,

Ỹ =

⨁

(Yh ⊗ J),

h

Z̃ =

(Zh ⊗ J ∨ ).

⨁
h

Define Φ(ε) on matching components by
(

)

Φ(ε)(x ⊗ p, yh ⊗ j, zh ⊗ φ) = Ah (x, yh , zh )φ σh (p, j) ,
2

(2.3)

## PDF page 3

and set it to zero on components with different Y - and Z-labels. Extend by trilinearity. Each
coefficient is polynomial in ε. We will obtain this family by restricting M + n − 1 copies of A.
Put ℓ = M + n − 1, Q = F [t]<n and W = F [t]<ℓ . Let
µ : P ⊗ Q −→ W,

µ(p, q) = pq

be ordinary multiplication, and let
(p ∈ P, q ∈ Q, ψ ∈ W ∨ )

Cµ (p, q, ψ) = ψ(pq)
be its trilinear form. For each h, define
gh : Q −→ J[ε],

q ↦−→ q(ah + εu),

ιh : W −→ J[ε],

f ↦−→ f (ah + εu).

Here and below maps with polynomial coefficients are extended linearly over the parameter ring
when composed. Substitution preserves products, so
σh ◦ (idP ⊗gh ) = ιh ◦ µ.

(2.4)

This is the relation that connects our family to ordinary multiplication.
Work temporarily over F [ε, ε−1 ], so that gh is invertible. Pull back A ⊗ Cµ along the three maps
α = idX⊗P ,
β=

⨁

γ=

⨁

(idYh ⊗gh−1 ),

h

(idZh ⊗ι∨
h ).

h

The maps on the last two legs take Ỹ to h (Yh ⊗ Q) and Z̃ to
hth component, the auxiliary pairing becomes
⨁

h (Zh ⊗ W

⨁

∨ ), respectively. On the

−1
(ι∨
h φ) µ(p, gh j) = φ σh (p, j)

(

)

(

)

by (2.4). Hence the pullback is precisely Φ(ε), including its zero terms on unmatched components.
It remains to pay for Cµ . Choose ℓ distinct points b1 , . . . , bℓ ∈ F . Evaluation at these points
identifies W with F ℓ . Multiplication in W can therefore be computed by evaluating the two inputs,
multiplying their values at the ℓ points, and interpolating the output. Thus
ℓ ≥ Cµ ,

∼ A ⊗ ℓ ≥ A ⊗ Cµ .
A⊕ℓ =

Composing this fixed restriction with α, β, γ gives Laurent-polynomial pullback maps from A⊕ℓ
whose result is the polynomial family Φ(ε).
Finally, at ε = 0, equation (2.3) reads
Φ(0)(x ⊗ p, yh ⊗ j, zh ⊗ φ) = p(ah )Ah (x, yh , zh )φ(j).
Under idX ⊗e : X ⊗ P ∼
= h X, the hth block reads only the hth copy of X. Its other two spaces
are already separate. Consequently
⨁

Φ(0) ∼
=

⨁(

)

Ah ⊗ BX (n) ,

h

which proves the degeneration.
The construction uses no roots of unity and no division by factorials. The inverse of gh is
simply j(u) ↦→ j((t − ah )/ε), using the representative of degree less than n in J. In particular,
its Laurent-polynomial form is valid in every characteristic. The family Φ has degree at most
min(M − 1, n − 1) in ε, since powers un and higher vanish in J.
3

## PDF page 4

3

The spectral comparison

Let F now be infinite, and let λ be a tensor character in the sense of Section 2 of the cited paper:
it is normalized, restriction-monotone, additive on full direct sums, and multiplicative on tensor
products. Write λ(BX (n)) = npX , with pX ∈ [0, 1], as in its Section 2.1. Proposition 2.1 and
interpolation monotonicity give
(M + n − 1)λ(A) ≥ npX

∑

λ(Ah ).

(3.1)

λ(Ah ).

(3.2)

h

Taking n = M yields
(2M − 1)λ(A) ≥ M pX

∑
h

This replaces the factor 5M in Proposition 3.1 of the cited paper.
The proof of its Corollary 3.2 now goes through with this new factor. To see precisely what
∑
changes, let T = i Ti be a matched sum and let q be a rational probability vector. In T ⊗N retain
only sector words containing N qi copies of label i. There are
N!
i (N qi )!

MN = ∏
blocks, each of character value

N qi . Equation (3.2) gives
i λ(Ti )

∏

(

λ(T ) ≥

MN
2MN − 1

)1/N

p /N ∏

MNX

λ(Ti )qi .

i

The first factor tends to 1, while log MN /N tends to the entropy H(q) = −
in q, we recover exactly the original shared-leg inequality
λ(T ) ≥ epX H(q)

∏

∑

i qi log qi . By continuity

λ(Ti )qi .

(3.3)

i

The factorials here count words as integers; they are not inverted in F . The improved finite copy
count therefore preserves the entropy exponent. By itself it does not give a strict improvement
below 9/4.

4

The consequence in positive characteristic

The new separation argument works over every infinite field. To apply the remainder of the cited
paper in positive characteristic, we need to check its other field-dependent steps. We record these
checks rather than repeat its proofs.
First, the rank bound for polynomial multiplication follows from interpolation at distinct points,
which is valid over any infinite field. Second, the determinant filtration in its Lemma 4.1 uses
0 −→ (uw − vs)Ve−1 −→ Ve ⊗ span(s, w) −→ Ve+1 −→ 0.
Here Ve is the space of homogeneous degree-e forms in u, v, and the last map substitutes (s, w) =
(u, v). It is surjective on monomials. Multiplication by uw − vs is injective, and its image has the
dimension of the kernel. These facts hold in every characteristic, including 2. Multiplication by
a first input preserves this kernel, so the block degeneration in that lemma also holds without a
characteristic assumption.
4

## PDF page 5

Third, the three-sector construction in its Lemma 4.2 only uses coordinate restrictions, basis
permutations, and integer weights of a degeneration parameter. It does not divide by 3: the uniform
probability vector and its entropy are real numbers used to compare character values. Finally, the
detecting-character proof in its Appendix A uses the ordered tensor semiring, flattening ranks,
finite-dimensional real separation, compactness, and a fixed-point theorem. Every nonzero tensor
still restricts to a scalar tensor over an arbitrary field, and all semiring and rank comparisons used
there remain valid. The separation and fixed-point arguments concern real-valued states, not the
characteristic of the tensor field.
These observations justify using Sections 4 and 5 and Appendix A of the cited paper over an
algebraically closed field F of any characteristic, with Proposition 2.1 in place of its Proposition 3.1.
For clarity, the resulting chain of inequalities is as follows. Put
t = (pX + pY + pZ )/3 > 0,

C(a, b) =

a−1
∑ b−1
∑

xi yj zi+j ,

i=0 j=0

and use the original symmetrized profile
1/(6t)



P (a, b) = 

∏

λπ (C(a, b))

.

π∈S3

Its concavity and shifted tripling follow from the two constructions just checked and (3.3). The real
argument of Lemma 5.1 then gives
a4/3 ≤ P (a, a) ≤ (2a − 1)1/t .
Consequently t ≤ 3/4, and every character satisfies λ(Td ) ≤ d9/4 for the matrix multiplication tensor
∑
Td = di,j,k=1 xij yjk zki .
Write ν = inf d≥2 logd R(Td ), again as in the cited paper. Its detecting-character lemma, applied
with k = ⌈dν ⌉ − 1, yields
dν ≤ d9/4 + 1.
Letting d → ∞ gives ν ≤ 9/4. The recursive bilinear-algorithm argument in its proof of Theorem
1.1 therefore gives ωF ≤ 9/4.
Corollary 4.1. For every algebraically closed field K, the matrix multiplication exponent satisfies
ωK ≤ 9/4. In particular, the bound holds in all but finitely many characteristics; in fact no
characteristic needs to be excluded.

Acknowledgements
I would like to thank GPT 6.1 Sol (OpenAI) and Deepseek V4.1 Flash (Deepseek) for completing a
gap in an earlier proof, checking the validity of my proof and generating the format of this paper.

References
[1] OpenAI, An Upper Bound of 9/4 for the Matrix Multiplication Exponent, OpenAI Math Release
preprint, 2026. OAI:Matrix-Multiplication-Nine-Fourths-October-2-2026.

5
