Source: https://arxiv.org/abs/2610.23467v1
PDF sha256: 1b7c7a5563ca6d7d31bd254103ac790eda0d23c41740d89bf9c8d265dd280dc3
License: CC-BY-4.0
Language: eng
Fidelity: machine-gated

# Transcription of cobeli_2026_eight_ninths_zeros_zeta_simple_or_critical_line.pdf

Transcription of `cobeli_2026_eight_ninths_zeros_zeta_simple_or_critical_line.pdf` in this directory, 15 pages; each `## PDF page` heading marks a page of the PDF.

Method: no page was sent to OCR; pages 1-15 from the PDF's own text layer (pdftotext version 26.01.0 with the TeX glyph-name table sha256 964f0780f6b9, one page at a time). No page was compared against its rendered image; OCR errors remain where a scan is unclear, so the PDF is the authority for every quotation.

## PDF page 1

MORE THAN 8/9 ZEROS OF THE RIEMANN ZETA FUNCTION
ARE SIMPLE OR ON THE CRITICAL LINE

arXiv:2610.23467v1 [math.NT] 16 Oct 2026

CRISTIAN COBELI AND ALEXANDRU ZAHARESCU
Abstract. We prove unconditionally that the lower limiting proportion of nontrivial
zeros of the Riemann zeta function, which are simple or lie on the critical line, is greater
than 8/9, with zeros counted with multiplicity.

1. Introduction
Riemann’s 1859 statement [21] on the non-trivial zeros of the zeta function, according
to which it is “sehr wahrscheinlich” that all lie on the critical line, became known as the
Riemann hypothesis. Let N (T ) denote the number of nontrivial zeros ρ = β + iγ of ζ(s)
with 0 < γ ≤ T , counted with multiplicity. Write mρ for the multiplicity at a distinct zero
location ρ. Let N0 (T ) count the zeros on the critical line with multiplicity, Ns (T ) count
simple zeros, and N0s (T ) count simple zeros on the critical line. Thus
Ns∪0 (T ) = Ns (T ) + N0 (T ) − N0s (T )
counts zeros that are simple, or on the critical line, or both. A multiple critical zero
contributes its full multiplicity to this union. Its complement is
∑
B(T ) =
mρ and Ns∪0 (T ) = N (T ) − B(T ).
(1.1)
ρ distinct, 0<γ≤T
β̸=1/2, mρ ≥2

Hardy [13] proved in 1914 that infinitely many zeros of the zeta function lie on the
critical line. Then Hardy and Littlewood [14] strengthened this to N0 (T ) ≫ T . Selberg [23]
introduced mollification into the problem and proved that a positive proportion of the zeros
are on the critical line. Levinson [16] obtained a proportion greater than 1/3, and Conrey [7]
raised it above 2/5. Further developments of twisted moments and mollifiers include the
works of Bui, Conrey and Young [6], Feng [9], Robles, Roy and the second author [22],
Pratt and Robles [19]. Wu [24] and independently Pratt, Robles, Zeindler, and the second
author [20] subsequently proved that more than 5/12 of the zeros are on the critical line.
Montgomery [17], assuming the Riemann hypothesis, as an application of his pair correlation theorem, established a proportion of at least 2/3 of simple zeros. Then, Montgomery
and Taylor chose a test function (see Montgomery’s remarks toward the end of [18]) that
improved the proportion to
1
1
1
(1.2)
2 − CMT = 0.6725007 . . . , where CMT = + √ cot √ .
2
2
2
Aryan [3] obtained an unconditional Fejér-kernel formula, and Baluyot, Goldston, Suriajaya
and Turnage-Butterbaugh [4] established an unconditional form of Montgomery’s result.
Their subsequent work [5] connected the method with horizontal multiplicity and obtained
conclusions for zeros on the critical line under hypotheses on a narrow vertical box centered
2020 Mathematics Subject Classification. 11M06, 11M26.
Key words and phrases: Riemann zeta function, critical line, simple zeros, pair correlation.
1

## PDF page 2

2

CRISTIAN COBELI AND ALEXANDRU ZAHARESCU

on the critical line. In particular, their Remark 2 records an 8/9 union proportion under such
a hypothesis. Goldston and Suriajaya [11, 12] further explained this mechanism. Goldston,
Lee, Schettler, and Suriajaya [10] showed that the full pair correlation conjecture, without
separately assuming the Riemann hypothesis, implies that asymptotically almost all zeros
are simple and lie on the critical line.
A proof discovered and written by Claude [2], and verified by Alpöge and Furman [1],
showed that the proportion of zeros that are simple and lie on the critical line is larger than
or equal to the quantity in (1.2) unconditionally. Lamzouri [15] gave a simpler proof for the
same result using a finite Hilbert space inequality and the unconditional pair correlation
formula. He also proved the union lower bound
lim inf
T →∞

Ns∪0 (T )
CMT − 1
√ = 0.88762 . . . .
≥1−
N (T )
3/2 + 2

(1.3)

We establish the following unconditional strengthening.
Theorem 1. The nontrivial zeros of the Riemann zeta function satisfy
Ns∪0 (T )
8
> .
T →∞
N (T )
9

lim inf

Consequently, Ns∪0 (T ) > (8/9)N (T ) for every sufficiently large T .
The proof of Theorem 1 produces the constant in (6.2), which is approximately 0.88893.
2. Lamzouri’s proof in brief
∫
For a real, even, compactly supported function η, normalized by η 2 = 1, put
∫
F = η2,
K(z) = F̂ (z) =
F (u)e−2πiuz du.

(2.1)

R

Let Z be a finite multiset invariant under conjugation, with mz = mz̄ . Unless otherwise
indicated, sums indexed by z ∈ Z below are over distinct locations, and the multiplicities
are written explicitly. Define
∑
∑
N=
mz and EK (Z) =
mz mw K(z − w)2 .
(2.2)
z

z,w

With fz (u) = η(u)e−2πiuz , conjugation symmetry gives
∥∑
∥2
∥
∥
EK (Z) = ∥
mz fz ⊗ fz ∥ 2
z

L (R2 )

.

(2.3)

Lamzouri groups the vectors belonging to real multiple locations and nonreal conjugate
pairs, extends the resulting nested subspaces by the simple real vectors, and applies Bessel’s
inequality in an adapted orthonormal basis. The square inequalities used on the successive
subspaces give
3N − EK (Z)
n ≥ 2N − EK (Z) and Nd (Z) ≥
,
(2.4)
2
where n is the number of simple real elements and Nd (Z) the number of distinct elements
(see [15, Proposition 2.1]). The same Hilbert space framework was then used to prove (1.3).
For zeta zeros, take
{
}
i(ρ − 1/2) log T
ZT =
:0<γ≤T ,
(2.5)
2π

## PDF page 3

MORE THAN 8/9 ZEROS ARE SIMPLE OR ON THE CRITICAL LINE

3

with multiplicity. Reflection in the critical line becomes conjugation, and critical zeros
become real elements. For each fixed smooth η supported in (−1/2, 1/2), the unconditional
pair correlation formula gives
∫
∫∫
EK (ZT )
2
= C(f ) + oη (1) and C(f ) = f (u) du +
|u − v|f (u)f (v) du dv. (2.6)
N (T )
There is a rational weight in the original formula. Lamzouri removes it by applying that formula separately to the two fixed functions f ∗f and (f ∗f )′′ , as recalled in Section 6. Smooth
approximation of the Montgomery–Taylor density makes C(f ) tend to CMT . Substitution
in (2.4) proves the simple-critical and distinct-zero bounds.
3. The refinement leading past eight ninths
We use only the pair correlation formula and the standard zero-counting asymptotic as
external analytic inputs. There are three ingredients that allow us to pass over the 8/9
barrier.
(A) First, we retain a spectral remainder of the simple-real Gram matrix H = (K(xi − xj )):
Rτ (H) = tr ψτ (H)

and

ψτ (t) = (t − 1)2 − (max(0, (t − τ )))2 for τ ≥ 2.

The inequality proved in Section 4 below is
τ2
τ2
B + Rτ (H) and Aτ = 2τ − ,
(3.1)
4
2
where B is the mass of multiple
√ nonreal elements. Dropping the nonnegative remainder Rτ (H) and taking τ = 2 + 2 gives the union coefficient in (1.3).
EK (Z) ≥ Aτ N + (1 − Aτ )n +

(B) Second, an explicit inequality for seven ordered real points bounds a weighted sum of
their squared correlations plus a small multiple of their total span (see Lemma 5.2 below).
Then in Section 5.2, summing this inequality inside consecutive blocks of 120 points, and
averaging the 120 disjoint-block partitions, gives
209
57
Rτ (H) ≥ αn − dL − 119α, where α =
, d=
,
(3.2)
5000
2000
when the points lie in an interval of length L and τ has the value below. Only scalar
convexity and the spectral theorem are needed for this passage from local correlations to
the full matrix.
(C) Third, we choose
√

√

4791
.
(3.3)
50
Then Aτ = 1 + α, so the coefficient of n cancels in (3.1). The resulting inequality bounds B
directly. A three-term cosine perturbation of the Montgomery–Taylor density makes the
geometric gain exceed its small increase in scalar moment. We will improve the combined
moment-and-remainder bound, not the scalar moment alone.
τ =2+

2 − 2α = 2 +

4. A finite spectral inequality
We work with (2.2). Let r be the number of multiple real locations, k the number of
nonreal conjugate pairs, and b = r + k. Since a multiple nonreal pair uses at least four units
of mass, whereas every other block outside the n simple real locations uses at least two,
N −n B
b≤
− .
(4.1)
2
4

## PDF page 4

4

CRISTIAN COBELI AND ALEXANDRU ZAHARESCU

Indeed, if qB denotes the number of multiple nonreal pairs, then b ≤ (N − n − B)/2 + qB
and qB ≤ B/4.
Here is the exact operator underlying (2.3). Put
gz =

fz + fz̄
,
2

hz =

fz − fz̄
.
2i

The vectors fx for real x, and gz , hz , lie in the real Hilbert subspace of complex L2 (R)
consisting of functions v with v(u) = v(−u). Their usual complex inner products are real.
Direct integration gives
∥fx ∥2 = 1,

∥gz ∥2 − ∥hz ∥2 = 1,

⟨fx , fy ⟩ = K(x − y).

On their finite real span define the self-adjoint operator
∑
∑
mz (gz ⊗ gz − hz ⊗ hz ).
A=
mx fx ⊗ fx + 2
x∈Z∩R

{z,z̄}

Here v ⊗ v denotes the real rank-one operator w ↦→ ⟨w, v⟩v. The trace of A is N and its
tensor is the one in (2.3). Then the expansion gives
∑
∥A∥2HS =
mz mw K(z − w̄)2 = EK (Z),
z,w

where the last equality reindexes by conjugation.
Let P be the contribution of the simple real locations and Q = A − P . Then P ⪰ 0,
tr P = n, tr Q = N − n, and n+ (Q) ≤ b, where n+ counts positive eigenvalues. The last
assertion follows because each remaining real block has positive index one and each nonreal
pair has positive index at most one: their sum is the pullback of their direct sum. The
nonzero eigenvalues of P agree with those of the Gram matrix H.
Lemma 4.1. For self-adjoint P ⪰ 0 and Q with n+ (Q) ≤ b, and for every τ ≥ 2,
∥P + Q∥2HS ≥ 2τ tr Q − τ 2 b + tr ϕτ (P ),
where ϕτ (t) = t2 − (max(0, (t − τ )))2 .
Proof. Let us write Q = Q+ − Q− with Q± ⪰ 0 and Q+ Q− = 0. Since tr(P Q+ ) ≥ 0,
∥P + Q∥2HS ≥ ∥P − Q− ∥2HS + ∥Q+ ∥2HS .
Applying q 2 ≥ 2τ q − τ 2 to the at most b positive eigenvalues reduces the claim to
∥P − Q− ∥2HS + 2τ tr Q− ≥ tr ϕτ (P ).
Then we diagonalize P , discard the squared off-diagonal entries of Q− , and use
(p − x)2 + 2τ x ≥ p2 − (max(0, (p − τ )))2 for p, x ≥ 0.
□
Since ϕτ (0) = 0, tr H = n, and P, H have the same nonzero eigenvalues,
tr ϕτ (P ) = n + Rτ (H).
Apply Lemma 4.1 and then (4.1). This proves (3.1), as aimed in part (A). The function ψτ
is nonnegative and convex: its derivative increases from −2 to 2(τ − 1) and is then constant.
These elementary properties will suffice to bound the remainder.

## PDF page 5

MORE THAN 8/9 ZEROS ARE SIMPLE OR ON THE CRITICAL LINE
1.2

f ∗ (u)

1.0

1.0

0.8

0.8

0.6

0.6

0.4

0.4

0.2

0.2

0.0

0.0

1.0

0.5

0.0

0.5

0.2

1.0

Figure 1. The density kernel f∗ (u).

5
K ∗ (x)

5

0

5

Figure 2. The Fourier transform K∗ (x) = fˆ∗ (u).

5. An explicit kernel and its geometric remainder
5.1. Kernel selection and numerical implications. We let f∗ (u) be defined on the
interval I = [−1/2, 1/2] by
√
cos( 2u)
2
1
1
√ +
cos(2πu) +
cos(4πu) −
cos(6πu),
(5.1)
f∗ (u) = √
25
25
200
2 sin(1/ 2)
and f∗ (u) = 0 if u ̸∈ I. The kernel f∗ (u) =√ h0 (u)√+ h1 (u) √
+ h2 (u) + h3 (u) is structured as a primary base kernel h0 (u) = cos( 2u)/( 2 sin(1/ 2)), which provides the
core frequency confinement on I, combined with a trigonometric polynomial with three
terms hk (u) = ak cos(2πku). The coefficients a1 = 2/25, a2 = 1/25, and a3 = −1/200
are weights chosen to tune the shape of the Fourier transform K∗ (x) = fˆ∗ (u). As shown
in the graphical√representation
of f∗ (u) in Figure 1, the minimal value of f∗ (u) on I is
√
f∗ (±1/2) = (1/ 2) cot(1/ 2) − 7/200,∫which ∫is larger than 0.79.
The kernel satisfies the requirement f∗ = I f0 = 1. This means that the normalization
condition is automatically satisfied independently of the choice of the coefficients a1 , a2 , a3 .
These coefficients are chosen to ensure local-correlation estimates and the admissible approximations introduced in Section 6.
Since f∗ (u) is an even function, its Fourier transform K∗ (x) = fˆ(x) is real for x real.
Thus, while integrating, the sine terms vanish, leaving us with the following expression:
∫ 1/2
K∗ (x) =
f (u) cos(2πux) du
−1/2

1
√
=√
2 sin(1/ 2)

(

)
√
√
3
sin(( 2 − 2πx)/2)
sin(( 2 + 2πx)/2)
x sin(πx) ∑ (−1)k ak
√
√
+
+
.
π
x2 − k 2
2 − 2πx
2 + 2πx
k=1

For 0 ≤ x ≤ 1, differentiation under the integral gives
∫ 1/2
K∗′ (x) = −4π
uf∗ (u) sin(2πux) du ≤ 0,
0

so that K∗ (x) is decreasing on [0, 1] (see the graphic representation in Figure 2). The exact
value of K∗ (1/2) is
K∗ (1/2) =

167
2π(CMT − 1/2)
+
≈ 0.67587.
2
π −2
3500π

(5.2)

## PDF page 6

6

CRISTIAN COBELI AND ALEXANDRU ZAHARESCU

Lemma 5.1. With the kernel density f∗ defined by (5.1), the value of the moment from (2.6) is
∫
∫∫
C := C(f∗ ) = f∗ (u)2 du +
|u − v|f∗ (u)f∗ (v) du dv
(5.3)
321
2449
= CMT +
−
.
80000 1440000π 2
Proof. We write C as
∫ 1/2
C=
f∗ (u)2 du + ⟨f∗ , Ψf∗ ⟩,
−1/2

where Ψ is the integral operator that acts on functions supported on I by
∫ 1/2
(Ψf )(u) =
|u − v|f (v) dv.
−1/2

For ω ̸= 0, the action of Ψ on any harmonic cos(ωu) is given by
(ω )
)
2 (
sin(ω/2)
− cos(ωu) .
(5.4)
+ 2 cos
Ψ(cos(2πk·))(u)
ω
ω
2
This can be verified by differentiating it twice and matching the value and derivative
at u = 1/2. For u ∈ [−1/2, 1/2], we write f∗ (u) = h0 (u) + h(u), where h(u) = h1 (u) +
h2 (u) + h3 (u),
√
cos( 2u)
√ ,
h0 (u) = √
hk (u) = ak cos(2πku) for k = 1, 2, 3,
2 sin(1/ 2)
∫
∫
and a1 = 2/25, a2 = 1/25, a3 = −1/200. Then I h0 = 1 and I h = 0. Since (Ψh0 )′′ = 2h0
and h′′0 = −2h0 , the function (I + Ψ)h0 is affine and even, hence constant. Moreover
∫
∫
1
1
h0 − vh0 (v) dv = ,
(Ψh0 )(1/2) =
2 I
2
I
so that

1
= CMT .
2
The operator is self-adjoint because its kernel |u − v| is symmetric. Thus
∫
⟨h0 , (I + Ψ)h0 ⟩ = CMT , and ⟨h, (I + Ψ)h0 ⟩ = CMT h = 0.
(I + Ψ)h0 = h0 (1/2) +

I

For k ≥ 1, formula (5.4) specializes to
(−1)k − cos(2πku)
.
2π 2 k 2
Different integer-frequency cosines are orthogonal, have mean zero, and have squared integral 1/2. Therefore all their cross terms also vanish, giving
Ψ(cos(2πk·))(u) =

C(f∗ ) = ⟨f∗ , (I + Ψ)f∗ ⟩
(
)
3
1∑ 2
1
= CMT +
ak 1 − 2 2
2
2π k
k=1

1
1
2π 2 − 1
8π 2 − 1
18π 2 − 1
1
+
+
,
= + √ cot √ +
2
625π 2
10000π 2 1440000π 2
2
2
which reduces to (5.3).

□

## PDF page 7

MORE THAN 8/9 ZEROS ARE SIMPLE OR ON THE CRITICAL LINE

7

Table 1. The table of weights wi,j , 0 ≤ i ≤ 5, 1 ≤ j ≤ 6.

i

wi,1

wi,2

wi,3

wi,4

wi,5

wi,6

0 0.306 0.645 1.000 1.000 1.000 2.000
1
0.347 0.047 0.000 0.000 1.000
2
0.347 0.616 0.000 1.000
3
0.347 0.047 1.000
4
0.347 0.645
5
0.306
Remark 5.1. A comparison of the approximate numerical values of the two constants gives
CMT = 1.3274992 . . .

and

C = 1.3313394 . . .

Next, to carry out part (B) of our plan, we need an inequality that estimates the lower
bound of a weighted sum S(g) defined in (5.6) on the gaps between points in a sixdimensional space. In the first part of the sum, q(x) := (K∗ (x))2 acts like a measuring
tool for the size of each gap, while the second part ponders S(g) with a fraction of the
largest gap. The inequality we obtain is very tight, with a difference of less than three
thousandths from a numerical estimate of the absolute minimum of the sum.
In the following lemma, we will see that the analysis in a 6-dimensional continuum space
can be reduced to a number of discrete evaluations at the corners of certain boxes. This can
be done in two ways: one is to proceed with a direct analytical proof, and the other is to
leave the laborious calculations to a computer for verification. The first option, however, is
technical and tedious, involving numerous approximations using Taylor polynomials. The
second requires some time and computing power because, for instance, to carry on the
smaller values of K∗ (x)2 , a mesh division of a 6-dimensional box of size 50 would require
the evaluation of the sum in 15 625 million points. We will take a middle approach, reducing
the set to be analyzed as much as possible, showing the necessary evaluations for the higherorder derivatives of q(x), and leaving the verification of the remaining cases to a lightweight
verification that we completed in SageMath.
Next, to define S(g), we introduce the nonnegative weights wij , 0 ≤ i < j ≤ 6 with the
precise values listed in Table 1. The weights are chosen such that every diagonal sums to 2,
that is,
6−j
∑
wi,i+j = 2 (1 ≤ j ≤ 6)
(5.5)
i=0

and the total weight is 12.
Lemma 5.2. For every g = (g1 , . . . , g6 ) ∈ R6 , where g1 , . . . , g6 ≥ 0, set y0 = 0, and
yk = g1 + · · · + gk for k = 1, 2, . . . , 6. Then
6

S(g) :=

∑
0≤i<j≤6

11
1 ∑
gi ≥
.
wij K∗ (yj − yi ) +
200
250
2

(5.6)

i=1

Proof. The integral representation of K∗ (x) implies that K∗′ (x) ≤ 0 on [0, 1] (confirmed by
the graphical representation in Figure 2), and from (5.2) we find that K∗ (1/2) > 2/3. If some
gi ≤ 1/2, together with one adjacent pair term, contributes to the first sum of S(g) at least

## PDF page 8

8

CRISTIAN COBELI AND ALEXANDRU ZAHARESCU

(3/10)(2/3)2 = 2/15 > 11/250,
because all the weights on the longest diagonal in Table 1
∑
are larger than 3/10. If i gi ≥ 8.8, the second term of S(g) is at least 8.8/200 = 11/250.
It remains to check inequality (5.6) for all tuples g in Ω, where
{
}
∑
Ω = g ∈ [1/2, 13/2]6 :
gi ≤ 8.8 .
i

Further pruning can be done. Let S0 = 11/250 = 0.044, and m = min wi,i+1 = 0.306. If
0≤i≤5

S(g) < S0 , then each adjacent-pair term must satisfy
wi,i+1 K∗ (gi+1 )2 < S0 .
(Note that there are six adjacent pairs (0, 1), . . . , (5, 6), so an argument involving wi−1,i
applies to every gap, including g6 .) Consequently,
√
√
S0

|K∗ (gi+1 )| <

wi,i+1

≤

0.044
< 0.3792.
0.306

However on [1/2, 1), K∗ is positive and decreasing, and a plain calculation shows
K∗ (0.743) > 0.38029 > 0.3792.
Now, if any gk ≤ 0.743, it follows that
S(g) ≥ 0.306K∗ (gk )2 > 0.306 · 0.382 > 11/250.
∑
If
gk ≥ 44/5, the linear term in S(g) alone proves the conclusion. Otherwise, every gap
is greater than 0.743, and each is less than 44/5 − 5 · 0.743 = 5.085. Thus, every possible
counterexample belongs to a smaller region Ω′ ⊂ Ω, where
6
{
}
∑
Ω′ = g ∈ (0.743, 5.085)6 :
gi ≤ 8.8 ,
i=1

and this is the
√ remaining region on which (5.6) still needs to be verified.
Let b = 1/ 2, s(z) = sin(z)/z for z ̸= 0, and s(0) = 1. The following is a useful algebraic
equivalent expression for K∗ (x):
3

K∗ (x) =

b
1∑
(s(πx − b) + s(πx + b)) +
ak (s(π(x − k)) + s(π(x + k)) .
2 sin b
2
k=1

This formula is valid for every x ∈ R because the definition s(0) = 1 handles all the apparent
singularities.
∫
We denote q(x) = K∗ (x)2 . Since, as we observed before, f∗ (u) > 0.79 and f∗ = 1, it
follows that K∗2 (x) has the representation
∫ 1
q(x) =
h(t)e2πixt dt,
−1

where h = f∗ ∗ f∗ , is a nonnegative probability density supported on [−1, 1]. Note that the
sign in the exponential is irrelevant because both h and q are even functions, just as K∗
and f∗ were. Differentiation under the integral gives
∫ 1
q (r) (x) =
(2πit)r h(t)e2πixt dt for r ∈ Z≥0 .
−1

Hence, for every real x,
|q (r) (x)| ≤ (2π)r .

## PDF page 9

MORE THAN 8/9 ZEROS ARE SIMPLE OR ON THE CRITICAL LINE

9

In particular, we obtain the following useful bounds: |q(x)| ≤ 1, |q ′ (x)| ≤ 2π < 6.284,
|q ′′ (x)| ≤ 4π 2 < 40, |q ′′′ (x)| ≤ 8π 3 < 249, |q (4) (x)| ≤ 16π 4 < 1600 for all x ∈ R.
It suffices to verify the inequality S(g) ≥ 11/250
on a series of boxes
that intersect and
{ ∑
}
cover the closed ∏
enclosure D = [0.743, 5.085]6 ∩ g : 6i=1 gi ≤ 44/5 ⫆ Ω′ .
For each box [ℓk , uk ], intersect with the sum constraint by replacing
(
)
44 ∑
uk ← min uk ,
−
ℓr .
5

r̸=k

All these endpoint contractions are repeated until no further endpoint changes. We exclude
boxes only when the intersection is empty. For a pair interval one may further replace its
∑
∑
upper endpoint by min( jk=i+1 uk , 44/5 − k /∈(i,j] ℓk ). A box is discarded if any interval
becomes empty. For each pair i < j, the gap yj − yi belongs to
[ j
]
j
∑
∑
Jij =
ℓk ,
uk .
k=i+1

k=i+1

Intersect this interval with the restrictions implied by the sum constraint. In particular,
any box for which
j
∑

∑

ℓk +

ℓk >

k/
∈{i+1,...,j}

k=i+1

44
5

is empty.
In a continuous run, with the goal of ending up with no unchecked boxes on the list
containing those where the inequality is not yet verified, we use two tests called test L1(B)
and test L2(B). In test L1(B), for a nonempty box B, one needs to find a lower bound for
6

L1 (B) :=

∑

wij inf q(x) +
x∈Jij

i<j

1 ∑
ℓi .
200
i=1

This requires bounds for q and q ′ on each Jij . These can be obtained by proving monotonicity on iterated subintervals and evaluating the appropriate endpoints with outward
rounding;. If the resulting lower bound for L1 (B) is at least 11/250, then the inequality is
proved on the box B. If not, we move to the second test or split B in two subboxes that
need to be analyzed separately.
To describe test L2(B), let a box B have center c = (c1 , . . . , c6 ) and radii r = (r1 , . . . , r6 ).
Define
sij =

j
∑
k=i+1

ck ,

rij =

j
∑

rk ,

Dk =

∑
1
+
wij q ′ (sij ).
200

(5.7)

i<k≤j

k=i+1

Taylor’s theorem and |q ′′ | < 40 imply, for every point g in this box,
S(g) ≥ S(c) −

6
∑
k=1

|Dk |rk − 20

∑

2
wij rij
.

(5.8)

i<j

Then test L2(B) evaluates S(c) with a lower interval endpoint and |Dk | with an upper
endpoint, giving the right-side of (5.8) as a lower bound.
When neither test L1(B) nor L2(B) proves S ≥ 11/250, bisect an interval and retain
both children.

## PDF page 10

10

CRISTIAN COBELI AND ALEXANDRU ZAHARESCU

A finite binary subdivision tree, with every nonempty box that has passed test L1(B)
or L2(B) provides a completion of the proof of the inequality (5.6) on Ω′ , and thus concludes
the proof of Lemma (5.2).
□
A step by step description of the algorithm of the verification of (5.6) on Ω′ in given in
Appendix A.
5.2. Averaging principal blocks. We now deduce (3.2), retaining a little flexibility for
smooth approximation. Suppose a real positive-definite kernel K, K(0) = 1, satisfies (5.6)
with 11/250 replaced by ϵ > 0, and put p = 1/200. Let H = (K(xi − xj )) for increasing
real points in an interval of length L.
For any positive semidefinite matrix G with ones on the diagonal,
∑
Rτ (G) ≥ min{D(G), (τ − 1)2 }, where D(G) = tr(G − I)2 = 2
|Gij |2 .
(5.9)
i<j

Indeed, if no eigenvalue exceeds τ , the remainder equals D(G). Otherwise, one eigenvalue
contributes at least ψτ (τ ) = (τ − 1)2 , and all other contributions are nonnegative. Also, for
disjoint principal blocks G1 , . . . , Gl of G, we have
Rτ (G) ≥

l
∑

Rτ (Gj ).

(5.10)

j=1

To see this, we diagonalize each block in its coordinate subspace and complete it to an
orthonormal basis. Its diagonal entries are averages of the eigenvalues of G. Scalar Jensen’s
inequality for the convex function ψτ then gives (5.10); unused coordinates contribute nonnegative terms.
Lemma 5.3. If 114ϵ ≤ (τ − 1)2 , then
Rτ (H) ≥

57
114ϵ
(n − 119) −
L.
120
2000

(5.11)

Proof. Inside a consecutive 120-point block J, we sum the local inequality over its 114
consecutive 7-point span. By (5.5), any pair receives a total coefficient of at most two.
Therefore
∑
D(HJ ) + PJ ≥ 114ϵ, with PJ = p
span(W ) ≥ 0.
7-point span W ⊂J
W consecutive

The inequality (5.9) and the assumed cap imply Rτ (HJ ) + PJ ≥ 114ϵ.
For n ≥ 120, we sum over all n − 119 consecutive blocks J. Splitting their starting indices
into the 120 residue classes modulo 120 gives disjoint blocks in each class. Hence (5.10)
implies
∑
120Rτ (H) ≥ 114ϵ(n − 119) −
PJ .
J

Each 7-point span belongs to at most 114 such blocks.
∑ Summing all 7-point spans counts
each elementary gap at most six times. Therefore,
J PJ ≤ 114 · 6pL. Then, dividing
by 120, we obtain (5.11). For n < 120, its right-side is nonpositive, so nonnegativity of the
remainder suffices.
□

## PDF page 11

MORE THAN 8/9 ZEROS ARE SIMPLE OR ON THE CRITICAL LINE

11

For ϵ = 11/250, the coefficient of n − 119 is α = 209/5000. With the selection specified
in part
hypertargetPartA, the parameter τ from (3.3) satisfies τ > 13/4, so that
627
81
<
< (τ − 1)2 .
125
16
This proves (3.2), our target in part (B). Combining it with (3.1) gives
114ϵ =

EK (Z) + dL + 119α ≥ (1 + α)N +

τ2
B.
4

(5.12)

(5.13)

6. The analytic input and completion of the proof
Next, we use the following precise fixed-test form of the unconditional Montgomery theorem [4, Lemma 5], which is also stated in [15, Lemma 3.1]. If q is real, even, integrable,
supported in [−1, 1], and Lipschitz at zero, then
(
)
∑
i(ρ − ρ′ ) log T
4
q̂
2π
4 − (ρ − ρ′ )2
0<γ,γ ′ ≤T
(
)
∫ 1
T log T
−1/2
q(0) +
|v|q(v) dv + Oq ((log T )
) . (6.1)
=
2π
−1
Both zero sums include multiplicity. The correction to the pointwise theorem in [5, Section 3]
explicitly leaves this integrated assertion unchanged.
∫
For a fixed smooth even function η ∈ Cc∞ ((−1/2, 1/2)) with η 2 = 1, put f = η 2 , K = fˆ,
and Q = f ∗ f . Then Q̂ = K 2 and Q̂′′ (z) = −4π 2 z 2 K(z)2 . At z = i(ρ − ρ′ ) log T /(2π),
(
)
′′ (z)
Q̂
4
K(z)2 = Q̂(z) −
.
2
4(log T )
4 − (ρ − ρ′ )2
We apply formula (6.1) separately to the two fixed smooth functions Q and Q′′ . The second
contributes Oη (N (T )/(log T )2 ), while the leading constant of the first is
∫ 1
Q(0) +
|v|Q(v) dv = C(f ).
−1

Evenness of f changes |u+v| to |u−v| in the convolution integral. This proves (2.6) without
any uniformity assumption for a changing test function.
Now we choose even smooth cutoffs 0 ≤ χδ ≤ 1, supported inside I, and tending to one
in its interior. We let
√
χδ f∗
fδ = ηδ2 ,
Kδ = fˆδ .
ηδ = ∫ 2 1/2 ,
( χδ f∗ )
The positivity of f∗ makes these admissible, and imply
fδ → f∗ in L1 ∩ L2 ,

C(fδ ) → C, and sup |Kδ (x) − K∗ (x)| ≤ ∥fδ − f∗ ∥1 → 0.
x∈R

Both kernels have an absolute value of at most one on R. Because the weights total twelve,
the local inequality persists for Kδ with the smaller floor
ϵδ =

11
− 24∥fδ − f∗ ∥1 > 0
250

## PDF page 12

12

CRISTIAN COBELI AND ALEXANDRU ZAHARESCU

for small fixed δ, and with the same gap penalty. As stated in part (C), we take
√
114ϵδ
αδ =
and τδ = 2 + 2 − 2αδ .
120
The cap condition remains valid, that is, its left-side decreases and its right-side increases
relative to (5.12).
We apply the finite proof of (5.13), with these parameters, to ZT from (2.5). The
functional equation sends ρ to 1 − ρ̄, which becomes conjugation under this normalization.
Its simple real locations are in [−LT , 0), where
T log T
and LT /N (T ) → 1
2π
by the Riemann–von Mangoldt formula [5, Section 2.2]. The finite B is exactly (1.1).
Dividing (5.13) by N (T ), first letting T → ∞ for each fixed δ, and then letting δ → 0, gives
LT =

4(C − 10133/10000)
4(C − 1 − α + d)
Ns∪0 (T )
√
=1−
≥1−
.
2
T →∞
N (T )
τ
(2 + 4791/50)2

lim inf

(6.2)

Since we know from (5.3) that C ≈ 1.33133, we find that the constant on the right-side
of (6.2) is approximately 0.88893 > 8/9, which concludes the proof of Theorem 1.
Acknowledgements. All calculations and figures were made in SageMath [8].
References
[1] Levent Alpöge and Ralph Furman. More than two thirds of the zeta zeros are simple and on the critical
line. Preprint, arXiv:2608.13637 [math.NT] (2026), 2026. URL: https://arxiv.org/abs/2608.13637.
(page 2).
[2] Anthropic. Learning more about Claude’s mathematical capabilities – blog post, paper, and companion
documents, 2026, August 10. URL: https://www.anthropic.com/research/riemann-zeta. (page 2).
[3] Farzad Aryan. On an extension of the Landau-Gonek formula. J. Number Theory, 233:389–404, 2022.
doi:10.1016/j.jnt.2021.06.015. (page 1).
[4] Siegfred Alan C. Baluyot, Daniel Alan Goldston, Ade Irma Suriajaya, and Caroline L. TurnageButterbaugh. An unconditional Montgomery theorem for pair correlation of zeros of the Riemann
zeta-function. Acta Arith., 214:357–376, 2024. doi:10.4064/aa230612-20-3. (pages 1, 11).
[5] Siegfred Alan C. Baluyot, Daniel Alan Goldston, Ade Irma Suriajaya, and Caroline L. TurnageButterbaugh. Pair Correlation of Zeros of the Riemann Zeta Function I: Proportions of Simple Zeros
and Critical Zeros. Preprint, arXiv:2501.14545 [math.NT] (2026), 2026. URL: https://arxiv.org/abs/
2501.14545. (pages 1, 11, 12).
[6] H. M. Bui, Brian Conrey, and Matthew P. Young. More than 41% of the zeros of the zeta function are
on the critical line. Acta Arith., 150(1):35–64, 2011. doi:10.4064/aa150-1-3. (page 1).
[7] J. B. Conrey. More than two fifths of the zeros of the Riemann zeta function are on the critical line.
J. Reine Angew. Math., 399:1–26, 1989. URL: https://eudml.org/doc/153151, doi:10.1515/crll.
1989.399.1. (page 1).
[8] The Sage Developers. SageMath, the Sage Mathematics Software System (Version 10.7), 2025. URL:
http://www.sagemath.org. (page 12).
[9] Shaoji Feng. Zeros of the Riemann zeta function on the critical line. J. Number Theory, 132(4):511–542,
2012. doi:10.1016/j.jnt.2011.10.002. (page 1).
[10] Daniel A. Goldston, Junghun Lee, Jordan Schettler, and Ade Irma Suriajaya. Pair correlation conjecture
for the zeros of the Riemann zeta-function. I: Simple and critical zeros. Mathematika, 72(4):12, 2026.
Id/No e70127. doi:10.1112/mtk.70127. (page 2).
[11] Daniel A. Goldston and Ade Irma Suriajaya. Zeta Zeros in a Narrow Vertical Box. Preprint,
arXiv:2603.28104 [math.NT] (2026), 2026. URL: https://arxiv.org/abs/2603.28104. (page 2).
[12] Daniel A. Goldston and Ade Irma Suriajaya. Zeta Zeros on the Critical Line. Preprint, arXiv:2511.20059
[math.NT] (2026), 2026. URL: https://arxiv.org/abs/2511.20059. (page 2).
[13] G. H. Hardy. Sur les zéros de la fonction zeta(s) de Riemann. C. R. Acad. Sci., Paris, 158:1012–1014,
1914. (page 1).

## PDF page 13

MORE THAN 8/9 ZEROS ARE SIMPLE OR ON THE CRITICAL LINE

13

[14] G. H. Hardy and J. E. Littlewood. The zeros of Riemann’s zeta-function on the critical line. Math. Z.,
10:283–317, 1921. URL: https://eudml.org/doc/167645, doi:10.1007/BF01211614. (page 1).
[15] Youness Lamzouri. A new proof that more than 2/3 of the zeros of the Riemann zeta function are simple
and on the critical line. Preprint, arXiv:2609.02882 [math.NT] (2026), 2026. URL: https://arxiv.org/
abs/2609.02882. (pages 2, 11).
[16] Norman Levinson. More than one third of zeros of Riemann’s zeta-function are on σ = 1/2. Adv. Math.,
13:383–436, 1974. doi:10.1016/0001-8708(74)90074-7. (page 1).
[17] H. L. Montgomery. The pair correlation of zeros of the zeta function. Analytic Number Theory, Proc.
Sympos. Pure Math. 24, St. Louis Univ. Missouri 1972, 181–193 (1973), 1973. (page 1).
[18] Hugh L. Montgomery. Distribution of the zeros of the Riemann zeta-function. Proc. int. Congr. Math.,
Vancouver 1974, Vol. 1, 379–381 (1975), 1975. (page 1).
[19] Kyle Pratt and Nicolas Robles. Perturbed moments and a longer mollifier for critical zeros of ζ. Res.
Number Theory, 4(1):26, 2018. Id/No 9. doi:10.1007/s40993-018-0103-4. (page 1).
[20] Kyle Pratt, Nicolas Robles, Alexandru Zaharescu, and Dirk Zeindler. More than five-twelfths of the zeros
of ζ are on the critical line. Res. Math. Sci., 7(1):74, 2020. Id/No 2. doi:10.1007/s40687-019-0199-8.
(page 1).
[21] Bernhard Riemann. Ueber die anzahl der primzahlen unter einer gegebenen grösse. Monatsberichte der
Berliner Akademie, pages 671–680, November, 1859. URL: https://www.emis.de/classics/Riemann/
Zeta.pdf. (page 1).
[22] Nicolas Robles, Arindam Roy, and Alexandru Zaharescu. Twisted second moments of the Riemann zetafunction and applications. J. Math. Anal. Appl., 434(1):271–314, 2016. doi:10.1016/j.jmaa.2015.08.
064. (page 1).
[23] Atle Selberg. On the zeros of Riemann’s zeta-function. Skr. Norske Vid.-Akad., Oslo 10, 1–59 (1943),
1943. (page 1).
[24] Xiaosheng Wu. The twisted mean square and critical zeros of Dirichlet L-functions. Math. Z., 293(12):825–865, 2019. doi:10.1007/s00209-018-2209-8. (page 1).

Appendix A. Algorithm that verifies the seven-point inequality on Ω′
The goal is to prove S(g) ≥ S0 for g ∈ Ω′ , where S0 = 11/250 = 0.044,
6

S(g) =

∑
0≤i<j≤6

1 ∑
wij q(yj − yi ) +
gi ,
200
i=1

q(x) = K(x)2 , and y0 = 0, yj = g1 + · · · + gj .
Step 1. Start with the closed box B0 = [743/1000, 5085/1000]6 and set the constraint
∑
to check 6i=1 gi ≤ 44
5 .
∏
∑6
44
Step 2. For a box B = 6i=1 [ℓi , ui ], discard it (if
i=1 ℓi > 5 . )Otherwise, tighten
∑
each upper endpoint by replacing it with uk ← min uk , 44
r̸=k ℓr . This replacing is
5 −
repeated in a loop until no further endpoint changes.
[∑
]
∑j
j
Step 3. For every i < j, calculate the interval Jij =
ℓ
,
u
that
k
k
k=i+1
k=i+1
contains all values of yj − yi on B. Use interval arithmetic to bound q on Iij , with the aim
to estimate
6

L1 (B) :=

∑
i<j

wij inf q(x) +
x∈Jij

1 ∑
ℓi .
200
i=1

## PDF page 14

14

CRISTIAN COBELI AND ALEXANDRU ZAHARESCU

If L1 (B) ≥ S0 , the goal inequality is proved on B. (Actually, we can replace the infimum
in L1 (B) with some lower bound m(Iij ) ≤ q(x) for x ∈ Iij , which can be obtained using
monotonicity where it is established, and otherwise use evaluations on iterated subdivisions
of Iij . If the resulting lower bound is too weak to prove L1 (B) ≥ 11/250, proceed to the
next step with the Taylor lower-bound test or subdivide the six-dimensional box further.)
Step 4. If the first lower bound is insufficient, that is, L1 (B) < S0 , use a Taylor
expansion of q at the center of B, with rigorous bounds for q ′ and q ′′ . Calculate
L2 (B) := S(c) −

6
∑
k=1

|Dk |rk − 20

∑

2
wij rij
,

i<j

where c = (c1 , . . . , c6 ), r = (r1 , . . . , r6 ), and sij , rij , and Dk are defined by (5.7). Then, if
L2 (B) ≥ S0 , the inequality is proved on B.
If neither lower bound is ≥ S0 , divide the longest side of B at its midpoint and add both
resulting boxes to the list of boxes to be examined.
Step 5. Repeat Steps 2--5 until the list is empty or a predefined resource limit is
reached.
There is no preset number of bisections of boxes. A finite successful run completes the
proof of inequality (5.6) when the list of boxes that remain to be checked becomes empty.
However, a lightweight implementation of the algorithm in SageMath proved successful. We
remark that in order to ensure that the final result is correct, the variables in question
are evaluated, by case, within safeguard lower or upper enclosures and appropriate rounding. The running time of the program is under a minute, after which it finishes with zero
unchecked boxes and the following output:
# N_processed 252,035
# N_discarded 0
# N_split
126,017
# N_direct in test L1(B) 44,195
# N_Taylor in test L2(B) 81,823
The smallest lower bound for S in test L1(B):
9907927838470733/225179981368524800
The smallest lower bound for S in test L2(B):
12384901590203241383/281474976710656000000
Note that The reported counters satisfy 44195 + 81823 = 126018 accepted boxes, and
twice the number of split boxes plus the initial box totals the number of processed boxes,
that is, the analyzis verified the nodes of a completed binary subdivision tree with no boxes
discarded).
The approximations of the least lower bounds obtained with the acceptance tests L1(B)
and L2(B) were both above the target 0.044, respectively:
9907927838470733/225179981368524800 ≈ 0.044000038450379066
12384901590203241383/281474976710656000000 ≈ 0.044000009290113131.

## PDF page 15

MORE THAN 8/9 ZEROS ARE SIMPLE OR ON THE CRITICAL LINE

15

(Cristian Cobeli) “Simion Stoilow” Institute of Mathematics of the Romanian Academy, 21
Calea Grivit, ei Street, P. O. Box 1-764, Bucharest 014700, Romania
Email address: cristian.cobeli@imar.ro
(Alexandru Zaharescu) Department of Mathematics, University of Illinois at Urbana-Champaign,
Urbana, IL 61801, USA, and “Simion Stoilow” Institute of Mathematics of the Romanian Academy, 21 Calea Grivit, ei Street, P. O. Box 1-764, Bucharest 014700, Romania
Email address: zaharesc@illinois.edu
