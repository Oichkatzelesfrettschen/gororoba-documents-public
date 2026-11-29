Source: https://arxiv.org/abs/2610.23467v1
PDF sha256: 1b7c7a5563ca6d7d31bd254103ac790eda0d23c41740d89bf9c8d265dd280dc3
License: CC-BY-4.0
Language: eng
Fidelity: machine (failed: text-layer)

# Transcription of cobeli_2026_eight_ninths_zeros_zeta_simple_or_critical_line.pdf

Transcription of `cobeli_2026_eight_ninths_zeros_zeta_simple_or_critical_line.pdf` in this directory, 15 pages; each `## PDF page` heading marks a page of the PDF.

Method: Marker 1.10.2 (surya-ocr 0.17.1 on CUDA) over the whole PDF; formulas are LaTeX between `$` signs. Display equations are machine output, so the PDF is the authority for every quotation. The earlier transcription is in this file's history.

## PDF page 1

# MORE THAN 8/9 ZEROS OF THE RIEMANN ZETA FUNCTION ARE SIMPLE OR ON THE CRITICAL LINE

#### CRISTIAN COBELI AND ALEXANDRU ZAHARESCU

ABSTRACT. We prove unconditionally that the lower limiting proportion of nontrivial zeros of the Riemann zeta function, which are simple or lie on the critical line, is greater than 8/9, with zeros counted with multiplicity.

### 1. Introduction

Riemann's 1859 statement [21] on the non-trivial zeros of the zeta function, according to which it is "sehr wahrscheinlich" that all lie on the critical line, became known as the Riemann hypothesis. Let N(T) denote the number of nontrivial zeros  $\rho = \beta + i\gamma$  of  $\zeta(s)$  with  $0 < \gamma \le T$ , counted with multiplicity. Write  $m_{\rho}$  for the multiplicity at a distinct zero location  $\rho$ . Let  $N_0(T)$  count the zeros on the critical line with multiplicity,  $N_s(T)$  count simple zeros, and  $N_0^s(T)$  count simple zeros on the critical line. Thus

$$N_{s \cup 0}(T) = N_s(T) + N_0(T) - N_0^s(T)$$

counts zeros that are simple, or on the critical line, or both. A multiple critical zero contributes its full multiplicity to this union. Its complement is


$$B(T) = \sum_{\substack{\rho \text{ distinct, } 0 < \gamma \le T \\ \beta \ne 1/2, \ m_{\rho} \ge 2}} m_{\rho} \quad \text{and} \quad N_{s \cup 0}(T) = N(T) - B(T).$$
 (1.1)

Hardy [13] proved in 1914 that infinitely many zeros of the zeta function lie on the critical line. Then Hardy and Littlewood [14] strengthened this to  $N_0(T) \gg T$ . Selberg [23] introduced mollification into the problem and proved that a positive proportion of the zeros are on the critical line. Levinson [16] obtained a proportion greater than 1/3, and Conrey [7] raised it above 2/5. Further developments of twisted moments and mollifiers include the works of Bui, Conrey and Young [6], Feng [9], Robles, Roy and the second author [22], Pratt and Robles [19]. Wu [24] and independently Pratt, Robles, Zeindler, and the second author [20] subsequently proved that more than 5/12 of the zeros are on the critical line.

Montgomery [17], assuming the Riemann hypothesis, as an application of his pair correlation theorem, established a proportion of at least 2/3 of simple zeros. Then, Montgomery and Taylor chose a test function (see Montgomery's remarks toward the end of [18]) that improved the proportion to


$$2 - C_{\text{MT}} = 0.6725007..., \text{ where } C_{\text{MT}} = \frac{1}{2} + \frac{1}{\sqrt{2}}\cot\frac{1}{\sqrt{2}}.$$
 (1.2)

Aryan [3] obtained an unconditional Fejér-kernel formula, and Baluyot, Goldston, Suriajaya and Turnage-Butterbaugh [4] established an unconditional form of Montgomery's result. Their subsequent work [5] connected the method with horizontal multiplicity and obtained conclusions for zeros on the critical line under hypotheses on a narrow vertical box centered

<sup>2020</sup> Mathematics Subject Classification. 11M06, 11M26.

Key words and phrases: Riemann zeta function, critical line, simple zeros, pair correlation.

## PDF page 2

on the critical line. In particular, their Remark 2 records an 8/9 union proportion under such a hypothesis. Goldston and Suriajaya [11,12] further explained this mechanism. Goldston, Lee, Schettler, and Suriajaya [10] showed that the full pair correlation conjecture, without separately assuming the Riemann hypothesis, implies that asymptotically almost all zeros are simple and lie on the critical line.

A proof discovered and written by Claude [2], and verified by Alpöge and Furman [1], showed that the proportion of zeros that are simple and lie on the critical line is larger than or equal to the quantity in (1.2) unconditionally. Lamzouri [15] gave a simpler proof for the same result using a finite Hilbert space inequality and the unconditional pair correlation formula. He also proved the union lower bound


$$\liminf_{T \to \infty} \frac{N_{s \cup 0}(T)}{N(T)} \ge 1 - \frac{C_{\text{MT}} - 1}{3/2 + \sqrt{2}} = 0.88762 \dots$$
(1.3)

We establish the following unconditional strengthening.

**Theorem 1.** The nontrivial zeros of the Riemann zeta function satisfy

$$\liminf_{T \to \infty} \frac{N_{s \cup 0}(T)}{N(T)} > \frac{8}{9}.$$

Consequently,  $N_{s \cup 0}(T) > (8/9)N(T)$  for every sufficiently large T.

The proof of Theorem 1 produces the constant in (6.2), which is approximately 0.88893.

#### 2. Lamzouri's proof in brief

For a real, even, compactly supported function  $\eta$ , normalized by  $\int \eta^2 = 1$ , put

$$F = \eta^2, \qquad K(z) = \hat{F}(z) = \int_{\mathbb{R}} F(u)e^{-2\pi i u z} du.$$
 (2.1)

Let Z be a finite multiset invariant under conjugation, with  $m_z = m_{\bar{z}}$ . Unless otherwise indicated, sums indexed by  $z \in Z$  below are over distinct locations, and the multiplicities are written explicitly. Define


$$N = \sum_{z} m_z$$
 and  $E_K(Z) = \sum_{z,w} m_z m_w K(z - w)^2$ . (2.2)

With  $f_z(u) = \eta(u)e^{-2\pi i uz}$ , conjugation symmetry gives


$$E_K(Z) = \left\| \sum_z m_z f_z \otimes f_z \right\|_{L^2(\mathbb{R}^2)}^2. \tag{2.3}$$

Lamzouri groups the vectors belonging to real multiple locations and nonreal conjugate pairs, extends the resulting nested subspaces by the simple real vectors, and applies Bessel's inequality in an adapted orthonormal basis. The square inequalities used on the successive subspaces give


$$n \ge 2N - E_K(Z)$$
 and  $N_d(Z) \ge \frac{3N - E_K(Z)}{2}$ , (2.4)

where n is the number of simple real elements and  $N_d(Z)$  the number of distinct elements (see [15, Proposition 2.1]). The same Hilbert space framework was then used to prove (1.3). For zeta zeros, take


$$Z_T = \left\{ \frac{i(\rho - 1/2)\log T}{2\pi} : 0 < \gamma \le T \right\},\tag{2.5}$$

## PDF page 3

with multiplicity. Reflection in the critical line becomes conjugation, and critical zeros become real elements. For each fixed smooth η supported in (−1/2, 1/2), the unconditional pair correlation formula gives


$$\frac{E_K(Z_T)}{N(T)} = \mathcal{C}(f) + o_\eta(1) \quad \text{and} \quad \mathcal{C}(f) = \int f(u)^2 du + \iint |u - v| f(u) f(v) du dv. \quad (2.6)$$

There is a rational weight in the original formula. Lamzouri removes it by applying that formula separately to the two fixed functions f ∗f and (f ∗f) ′′, as recalled in Section [6.](#page-10-0) Smooth approximation of the Montgomery–Taylor density makes C(f) tend to CMT. Substitution in [\(2.4\)](#page-1-2) proves the simple-critical and distinct-zero bounds.

# 3. The refinement leading past eight ninths

We use only the pair correlation formula and the standard zero-counting asymptotic as external analytic inputs. There are three ingredients that allow us to pass over the 8/9 barrier.

(A) First, we retain a spectral remainder of the simple-real Gram matrix H = (K(xi−x<sup>j</sup> )):

$$\mathcal{R}_{\tau}(H) = \operatorname{tr} \psi_{\tau}(H) \quad \text{and} \quad \psi_{\tau}(t) = (t-1)^2 - (\max(0, (t-\tau)))^2 \quad \text{for} \quad \tau \ge 2.$$

The inequality proved in Section [4](#page-2-0) below is


$$E_K(Z) \ge A_\tau N + (1 - A_\tau)n + \frac{\tau^2}{4}B + \mathcal{R}_\tau(H)$$
 and  $A_\tau = 2\tau - \frac{\tau^2}{2}$ , (3.1)

where B is the mass of multiple nonreal elements. Dropping the nonnegative remainder <sup>R</sup><sup>τ</sup> (H) and taking <sup>τ</sup> = 2 + <sup>√</sup> 2 gives the union coefficient in [\(1.3\)](#page-1-1).

(B) Second, an explicit inequality for seven ordered real points bounds a weighted sum of their squared correlations plus a small multiple of their total span (see Lemma [5.2](#page-6-0) below). Then in Section [5.2,](#page-9-0) summing this inequality inside consecutive blocks of 120 points, and averaging the 120 disjoint-block partitions, gives


$$\mathcal{R}_{\tau}(H) \ge \alpha n - dL - 119\alpha$$
, where  $\alpha = \frac{209}{5000}$ ,  $d = \frac{57}{2000}$ , (3.2)

when the points lie in an interval of length L and τ has the value below. Only scalar convexity and the spectral theorem are needed for this passage from local correlations to the full matrix.

(C) Third, we choose


$$\tau = 2 + \sqrt{2 - 2\alpha} = 2 + \frac{\sqrt{4791}}{50}. (3.3)$$

Then A<sup>τ</sup> = 1 +α, so the coefficient of n cancels in [\(3.1\)](#page-2-1). The resulting inequality bounds B directly. A three-term cosine perturbation of the Montgomery–Taylor density makes the geometric gain exceed its small increase in scalar moment. We will improve the combined moment-and-remainder bound, not the scalar moment alone.

# 4. A finite spectral inequality

We work with [\(2.2\)](#page-1-3). Let r be the number of multiple real locations, k the number of nonreal conjugate pairs, and b = r+k. Since a multiple nonreal pair uses at least four units of mass, whereas every other block outside the n simple real locations uses at least two,


$$b \le \frac{N-n}{2} - \frac{B}{4}.\tag{4.1}$$

## PDF page 4

Indeed, if q<sup>B</sup> denotes the number of multiple nonreal pairs, then b ≤ (N − n − B)/2 + q<sup>B</sup> and q<sup>B</sup> ≤ B/4.

Here is the exact operator underlying [\(2.3\)](#page-1-4). Put

$$g_z = \frac{f_z + f_{\bar{z}}}{2}, \qquad h_z = \frac{f_z - f_{\bar{z}}}{2i}.$$

The vectors f<sup>x</sup> for real x, and gz, hz, lie in the real Hilbert subspace of complex L 2 (R) consisting of functions v with v(u) = v(−u). Their usual complex inner products are real. Direct integration gives

$$||f_x||^2 = 1,$$
  $||g_z||^2 - ||h_z||^2 = 1,$   $\langle f_x, f_y \rangle = K(x - y).$ 

On their finite real span define the self-adjoint operator

$$A = \sum_{x \in Z \cap \mathbb{R}} m_x f_x \otimes f_x + 2 \sum_{\{z,\bar{z}\}} m_z (g_z \otimes g_z - h_z \otimes h_z).$$

Here v ⊗ v denotes the real rank-one operator w 7→ ⟨w, v⟩v. The trace of A is N and its tensor is the one in [\(2.3\)](#page-1-4). Then the expansion gives

$$||A||_{HS}^2 = \sum_{z,w} m_z m_w K(z - \bar{w})^2 = E_K(Z),$$

where the last equality reindexes by conjugation.

Let P be the contribution of the simple real locations and Q = A − P. Then P ⪰ 0, tr P = n, tr Q = N − n, and n+(Q) ≤ b, where n<sup>+</sup> counts positive eigenvalues. The last assertion follows because each remaining real block has positive index one and each nonreal pair has positive index at most one: their sum is the pullback of their direct sum. The nonzero eigenvalues of P agree with those of the Gram matrix H.

Lemma 4.1. For self-adjoint P ⪰ 0 and Q with n+(Q) ≤ b, and for every τ ≥ 2,

$$||P + Q||_{\mathrm{HS}}^2 \ge 2\tau \operatorname{tr} Q - \tau^2 b + \operatorname{tr} \phi_{\tau}(P),$$

where ϕ<sup>τ</sup> (t) = t <sup>2</sup> − (max(0,(t − τ )))<sup>2</sup> .

Proof. Let us write Q = Q<sup>+</sup> − Q<sup>−</sup> with Q<sup>±</sup> ⪰ 0 and Q+Q<sup>−</sup> = 0. Since tr(P Q+) ≥ 0,

$$||P + Q||_{HS}^2 \ge ||P - Q_-||_{HS}^2 + ||Q_+||_{HS}^2.$$

Applying q <sup>2</sup> ≥ 2τ q − τ 2 to the at most b positive eigenvalues reduces the claim to

$$||P - Q_-||_{HS}^2 + 2\tau \operatorname{tr} Q_- \ge \operatorname{tr} \phi_\tau(P).$$

Then we diagonalize P, discard the squared off-diagonal entries of Q−, and use

$$(p-x)^2 + 2\tau x \ge p^2 - (\max(0, (p-\tau)))^2$$
 for  $p, x \ge 0$ .

Since ϕ<sup>τ</sup> (0) = 0, tr H = n, and P, H have the same nonzero eigenvalues,

$$\operatorname{tr} \phi_{\tau}(P) = n + \mathcal{R}_{\tau}(H).$$

Apply Lemma [4.1](#page-3-0) and then [\(4.1\)](#page-2-2). This proves [\(3.1\)](#page-2-1), as aimed in part ([A](#page-2-3)). The function ψ<sup>τ</sup> is nonnegative and convex: its derivative increases from −2 to 2(τ −1) and is then constant. These elementary properties will suffice to bound the remainder.

□

## PDF page 5

FIGURE 1. The density kernel  $f_*(u)$ .

FIGURE 2. The Fourier transform  $K_*(x) = \hat{f}_*(u)$ .

#### 5. An explicit kernel and its geometric remainder

5.1. Kernel selection and numerical implications. We let  $f_*(u)$  be defined on the interval I = [-1/2, 1/2] by


$$f_*(u) = \frac{\cos(\sqrt{2}u)}{\sqrt{2}\sin(1/\sqrt{2})} + \frac{2}{25}\cos(2\pi u) + \frac{1}{25}\cos(4\pi u) - \frac{1}{200}\cos(6\pi u),\tag{5.1}$$

and  $f_*(u) = 0$  if  $u \notin I$ . The kernel  $f_*(u) = h_0(u) + h_1(u) + h_2(u) + h_3(u)$  is structured as a primary base kernel  $h_0(u) = \cos(\sqrt{2}u)/(\sqrt{2}\sin(1/\sqrt{2}))$ , which provides the core frequency confinement on I, combined with a trigonometric polynomial with three terms  $h_k(u) = a_k \cos(2\pi ku)$ . The coefficients  $a_1 = 2/25$ ,  $a_2 = 1/25$ , and  $a_3 = -1/200$  are weights chosen to tune the shape of the Fourier transform  $K_*(x) = \hat{f}_*(u)$ . As shown in the graphical representation of  $f_*(u)$  in Figure 1, the minimal value of  $f_*(u)$  on I is  $f_*(\pm 1/2) = (1/\sqrt{2}) \cot(1/\sqrt{2}) - 7/200$ , which is larger than 0.79.

The kernel satisfies the requirement  $\int f_* = \int_I f_0 = 1$ . This means that the normalization condition is automatically satisfied independently of the choice of the coefficients  $a_1, a_2, a_3$ . These coefficients are chosen to ensure local-correlation estimates and the admissible approximations introduced in Section 6.

Since  $f_*(u)$  is an even function, its Fourier transform  $K_*(x) = \widehat{f}(x)$  is real for x real. Thus, while integrating, the sine terms vanish, leaving us with the following expression:

$$K_*(x) = \int_{-1/2}^{1/2} f(u) \cos(2\pi u x) du$$

$$= \frac{1}{\sqrt{2} \sin(1/\sqrt{2})} \left( \frac{\sin((\sqrt{2} - 2\pi x)/2)}{\sqrt{2} - 2\pi x} + \frac{\sin((\sqrt{2} + 2\pi x)/2)}{\sqrt{2} + 2\pi x} \right) + \frac{x \sin(\pi x)}{\pi} \sum_{k=1}^{3} \frac{(-1)^k a_k}{x^2 - k^2}.$$

For  $0 \le x \le 1$ , differentiation under the integral gives


$$K'_*(x) = -4\pi \int_0^{1/2} u f_*(u) \sin(2\pi u x) \, \mathrm{d}u \le 0,$$

so that  $K_*(x)$  is decreasing on [0,1] (see the graphic representation in Figure 2). The exact value of  $K_*(1/2)$  is

$$K_*(1/2) = \frac{2\pi(C_{\rm MT} - 1/2)}{\pi^2 - 2} + \frac{167}{3500\pi} \approx 0.67587.$$
 (5.2)

## PDF page 6

**Lemma 5.1.** With the kernel density  $f_*$  defined by (5.1), the value of the moment from (2.6) is

$$C := \mathcal{C}(f_*) = \int f_*(u)^2 du + \iint |u - v| f_*(u) f_*(v) du dv$$
  
=  $C_{\text{MT}} + \frac{321}{80000} - \frac{2449}{1440000\pi^2}.$  (5.3)

*Proof.* We write C as

$$C = \int_{-1/2}^{1/2} f_*(u)^2 du + \langle f_*, \Psi f_* \rangle,$$

where  $\Psi$  is the integral operator that acts on functions supported on I by


$$(\Psi f)(u) = \int_{-1/2}^{1/2} |u - v| f(v) \, dv.$$

For  $\omega \neq 0$ , the action of  $\Psi$  on any harmonic  $\cos(\omega u)$  is given by

$$\Psi(\cos(2\pi k\cdot))(u)\frac{\sin(\omega/2)}{\omega} + \frac{2}{\omega^2}\left(\cos\left(\frac{\omega}{2}\right) - \cos(\omega u)\right). \tag{5.4}$$

This can be verified by differentiating it twice and matching the value and derivative at u = 1/2. For  $u \in [-1/2, 1/2]$ , we write  $f_*(u) = h_0(u) + h(u)$ , where  $h(u) = h_1(u) + h_2(u) + h_3(u)$ ,

$$h_0(u) = \frac{\cos(\sqrt{2}u)}{\sqrt{2}\sin(1/\sqrt{2})}, \quad h_k(u) = a_k\cos(2\pi ku) \text{ for } k = 1, 2, 3,$$

and  $a_1=2/25,\ a_2=1/25,\ a_3=-1/200.$  Then  $\int_I h_0=1$  and  $\int_I h=0.$  Since  $(\Psi h_0)''=2h_0$  and  $h_0''=-2h_0$ , the function  $(I+\Psi)h_0$  is affine and even, hence constant. Moreover

$$(\Psi h_0)(1/2) = \frac{1}{2} \int_I h_0 - \int_I v h_0(v) \, dv = \frac{1}{2},$$

so that

$$(I + \Psi)h_0 = h_0(1/2) + \frac{1}{2} = C_{\text{MT}}.$$

The operator is self-adjoint because its kernel |u-v| is symmetric. Thus

$$\langle h_0, (I+\Psi)h_0 \rangle = C_{\text{MT}}, \text{ and } \langle h, (I+\Psi)h_0 \rangle = C_{\text{MT}} \int_I h = 0.$$

For  $k \geq 1$ , formula (5.4) specializes to

$$\Psi(\cos(2\pi k \cdot))(u) = \frac{(-1)^k - \cos(2\pi k u)}{2\pi^2 k^2}$$

Different integer-frequency cosines are orthogonal, have mean zero, and have squared integral 1/2. Therefore all their cross terms also vanish, giving

$$\begin{split} C(f_*) &= \langle f_*, (I+\Psi)f_* \rangle \\ &= C_{\text{MT}} + \frac{1}{2} \sum_{k=1}^3 a_k^2 \left( 1 - \frac{1}{2\pi^2 k^2} \right) \\ &= \frac{1}{2} + \frac{1}{\sqrt{2}} \cot \frac{1}{\sqrt{2}} + \frac{2\pi^2 - 1}{625\pi^2} + \frac{8\pi^2 - 1}{10000\pi^2} + \frac{18\pi^2 - 1}{1440000\pi^2}, \end{split}$$

which reduces to (5.3).

## PDF page 7

| i | wi,1  | wi,2  | wi,3  | wi,4  | wi,5  | wi,6  |
|---|-------|-------|-------|-------|-------|-------|
| 0 | 0.306 | 0.645 | 1.000 | 1.000 | 1.000 | 2.000 |
| 1 |       | 0.347 | 0.047 | 0.000 | 0.000 | 1.000 |
| 2 |       |       | 0.347 | 0.616 | 0.000 | 1.000 |
| 3 |       |       |       | 0.347 | 0.047 | 1.000 |
| 4 |       |       |       |       | 0.347 | 0.645 |
| 5 |       |       |       |       |       | 0.306 |

Table 1. The table of weights wi,j , 0 ≤ i ≤ 5, 1 ≤ j ≤ 6.

Remark 5.1. A comparison of the approximate numerical values of the two constants gives

$$C_{\rm MT} = 1.3274992...$$
 and  $C = 1.3313394...$ 

Next, to carry out part ([B](#page-2-5)) of our plan, we need an inequality that estimates the lower bound of a weighted sum S(g) defined in [\(5.6\)](#page-6-1) on the gaps between points in a sixdimensional space. In the first part of the sum, q(x) := (K∗(x))<sup>2</sup> acts like a measuring tool for the size of each gap, while the second part ponders S(g) with a fraction of the largest gap. The inequality we obtain is very tight, with a difference of less than three thousandths from a numerical estimate of the absolute minimum of the sum.

In the following lemma, we will see that the analysis in a 6-dimensional continuum space can be reduced to a number of discrete evaluations at the corners of certain boxes. This can be done in two ways: one is to proceed with a direct analytical proof, and the other is to leave the laborious calculations to a computer for verification. The first option, however, is technical and tedious, involving numerous approximations using Taylor polynomials. The second requires some time and computing power because, for instance, to carry on the smaller values of K∗(x) 2 , a mesh division of a 6-dimensional box of size 50 would require the evaluation of the sum in 15 625 million points. We will take a middle approach, reducing the set to be analyzed as much as possible, showing the necessary evaluations for the higherorder derivatives of q(x), and leaving the verification of the remaining cases to a lightweight verification that we completed in SageMath.

Next, to define S(g), we introduce the nonnegative weights wij , 0 ≤ i < j ≤ 6 with the precise values listed in Table [1.](#page-6-2) The weights are chosen such that every diagonal sums to 2, that is,


$$\sum_{i=0}^{6-j} w_{i,i+j} = 2 \quad (1 \le j \le 6)$$
 (5.5)

and the total weight is 12.

Lemma 5.2. For every g = (g1, . . . , g6) ∈ R 6 , where g1, . . . , g<sup>6</sup> ≥ 0, set y<sup>0</sup> = 0, and y<sup>k</sup> = g<sup>1</sup> + · · · + g<sup>k</sup> for k = 1, 2, . . . , 6. Then


$$S(\mathbf{g}) := \sum_{0 \le i < j \le 6} w_{ij} K_* (y_j - y_i)^2 + \frac{1}{200} \sum_{i=1}^6 g_i \ge \frac{11}{250}.$$
 (5.6)

Proof. The integral representation of K∗(x) implies that K′ ∗ (x) ≤ 0 on [0, 1] (confirmed by the graphical representation in Figure [2\)](#page-4-0), and from [\(5.2\)](#page-4-2) we find that K∗(1/2) > 2/3. If some g<sup>i</sup> ≤ 1/2, together with one adjacent pair term, contributes to the first sum of S(g) at least

## PDF page 8

$(3/10)(2/3)^2 = 2/15 > 11/250$ , because all the weights on the longest diagonal in Table 1 are larger than 3/10. If  $\sum_i g_i \ge 8.8$ , the second term of  $S(\boldsymbol{g})$  is at least 8.8/200 = 11/250.

It remains to check inequality (5.6) for all tuples g in  $\Omega$ , where

$$\Omega = \left\{ \boldsymbol{g} \in [1/2, 13/2]^6 : \sum_{i} g_i \le 8.8 \right\}.$$

Further pruning can be done. Let  $S_0 = 11/250 = 0.044$ , and  $m = \min_{0 \le i \le 5} w_{i,i+1} = 0.306$ . If  $S(q) < S_0$ , then each adjacent-pair term must satisfy

$$w_{i,i+1}K_*(g_{i+1})^2 < S_0.$$

(Note that there are six adjacent pairs  $(0,1),\ldots,(5,6)$ , so an argument involving  $w_{i-1,i}$  applies to every gap, including  $g_6$ .) Consequently,

$$|K_*(g_{i+1})| < \sqrt{\frac{S_0}{w_{i,i+1}}} \le \sqrt{\frac{0.044}{0.306}} < 0.3792.$$

However on [1/2, 1),  $K_*$  is positive and decreasing, and a plain calculation shows

$$K_*(0.743) > 0.38029 > 0.3792.$$

Now, if any  $g_k \leq 0.743$ , it follows that

$$S(\mathbf{q}) > 0.306K_*(q_k)^2 > 0.306 \cdot 0.38^2 > 11/250.$$

If  $\sum g_k \ge 44/5$ , the linear term in  $S(\boldsymbol{g})$  alone proves the conclusion. Otherwise, every gap is greater than 0.743, and each is less than  $44/5 - 5 \cdot 0.743 = 5.085$ . Thus, every possible counterexample belongs to a smaller region  $\Omega' \subset \Omega$ , where

$$\Omega' = \left\{ \mathbf{g} \in (0.743, 5.085)^6 : \sum_{i=1}^6 g_i \le 8.8 \right\},\,$$

and this is the remaining region on which (5.6) still needs to be verified.

Let  $b = 1/\sqrt{2}$ ,  $s(z) = \sin(z)/z$  for  $z \neq 0$ , and s(0) = 1. The following is a useful algebraic equivalent expression for  $K_*(x)$ :

$$K_*(x) = \frac{b}{2\sin b} \left( s(\pi x - b) + s(\pi x + b) \right) + \frac{1}{2} \sum_{k=1}^{3} a_k \left( s(\pi(x - k)) + s(\pi(x + k)) \right).$$

This formula is valid for every  $x \in \mathbb{R}$  because the definition s(0) = 1 handles all the apparent singularities.

We denote  $q(x) = K_*(x)^2$ . Since, as we observed before,  $f_*(u) > 0.79$  and  $\int f_* = 1$ , it follows that  $K_*^2(x)$  has the representation

$$q(x) = \int_{-1}^{1} h(t)e^{2\pi ixt} dt,$$

where  $h = f_* * f_*$ , is a nonnegative probability density supported on [-1, 1]. Note that the sign in the exponential is irrelevant because both h and q are even functions, just as  $K_*$  and  $f_*$  were. Differentiation under the integral gives

$$q^{(r)}(x) = \int_{-1}^{1} (2\pi i t)^r h(t) e^{2\pi i x t} dt \quad \text{for } r \in \mathbb{Z}_{\geq 0}.$$

Hence, for every real x,

$$|q^{(r)}(x)| \le (2\pi)^r$$
.

## PDF page 9

In particular, we obtain the following useful bounds:  $|q(x)| \le 1$ ,  $|q'(x)| \le 2\pi < 6.284$ ,

In particular, we obtain the following abelian scalars |q(x)| = 1,  $|q'(x)| \le 2\pi$  < 3.26,  $|q''(x)| \le 4\pi^2 < 40$ ,  $|q'''(x)| \le 8\pi^3 < 249$ ,  $|q^{(4)}(x)| \le 16\pi^4 < 1600$  for all  $x \in \mathbb{R}$ . It suffices to verify the inequality  $S(g) \ge 11/250$  on a series of boxes that intersect and cover the closed enclosure  $\mathcal{D} = [0.743, 5.085]^6 \cap \{g : \sum_{i=1}^6 g_i \le 44/5\} \supseteq \Omega'$ . For each box  $\prod[\ell_k, u_k]$ , intersect with the sum constraint by replacing

$$u_k \leftarrow \min\left(u_k, \frac{44}{5} - \sum_{r \neq k} \ell_r\right).$$

All these endpoint contractions are repeated until no further endpoint changes. We exclude boxes only when the intersection is empty. For a pair interval one may further replace its upper endpoint by  $\min(\sum_{k=i+1}^{j} u_k, 44/5 - \sum_{k \notin (i,j]} \ell_k)$ . A box is discarded if any interval becomes empty. For each pair i < j, the gap  $y_j - y_i$  belongs to

$$J_{ij} = \left[\sum_{k=i+1}^{j} \ell_k, \sum_{k=i+1}^{j} u_k\right].$$

Intersect this interval with the restrictions implied by the sum constraint. In particular, any box for which

$$\sum_{k=i+1}^{j} \ell_k + \sum_{k \notin \{i+1,\dots,j\}} \ell_k > \frac{44}{5}$$

is empty.

In a continuous run, with the goal of ending up with no unchecked boxes on the list containing those where the inequality is not yet verified, we use two tests called test L1(B) and test L2(B). In test L1(B), for a nonempty box B, one needs to find a lower bound for

$$L_1(B) := \sum_{i \le j} w_{ij} \inf_{x \in J_{ij}} q(x) + \frac{1}{200} \sum_{i=1}^{6} \ell_i.$$

This requires bounds for q and q' on each  $J_{ij}$ . These can be obtained by proving monotonicity on iterated subintervals and evaluating the appropriate endpoints with outward rounding;. If the resulting lower bound for  $L_1(B)$  is at least 11/250, then the inequality is proved on the box B. If not, we move to the second test or split B in two subboxes that need to be analyzed separately.

To describe test L2(B), let a box B have center  $c = (c_1, \ldots, c_6)$  and radii  $r = (r_1, \ldots, r_6)$ . Define

$$s_{ij} = \sum_{k=i+1}^{j} c_k, \qquad r_{ij} = \sum_{k=i+1}^{j} r_k, \qquad D_k = \frac{1}{200} + \sum_{i < k \le j} w_{ij} q'(s_{ij}).$$
 (5.7)

Taylor's theorem and |q''| < 40 imply, for every point g in this box,


$$S(\mathbf{g}) \ge S(\mathbf{c}) - \sum_{k=1}^{6} |D_k| r_k - 20 \sum_{i < j} w_{ij} r_{ij}^2.$$
 (5.8)

Then test L2(B) evaluates S(c) with a lower interval endpoint and  $|D_k|$  with an upper endpoint, giving the right-side of (5.8) as a lower bound.

When neither test L1(B) nor L2(B) proves  $S \geq 11/250$ , bisect an interval and retain both children.

## PDF page 10

A finite binary subdivision tree, with every nonempty box that has passed test L1(B) or L2(B) provides a completion of the proof of the inequality (5.6) on  $\Omega'$ , and thus concludes the proof of Lemma (5.2).

A step by step description of the algorithm of the verification of (5.6) on  $\Omega'$  in given in Appendix A.

5.2. Averaging principal blocks. We now deduce (3.2), retaining a little flexibility for smooth approximation. Suppose a real positive-definite kernel K, K(0) = 1, satisfies (5.6) with 11/250 replaced by  $\epsilon > 0$ , and put p = 1/200. Let  $H = (K(x_i - x_j))$  for increasing real points in an interval of length L.

For any positive semidefinite matrix G with ones on the diagonal,


$$\mathcal{R}_{\tau}(G) \ge \min\{D(G), (\tau - 1)^2\}, \text{ where } D(G) = \operatorname{tr}(G - I)^2 = 2\sum_{i < j} |G_{ij}|^2.$$
 (5.9)

Indeed, if no eigenvalue exceeds  $\tau$ , the remainder equals D(G). Otherwise, one eigenvalue contributes at least  $\psi_{\tau}(\tau) = (\tau - 1)^2$ , and all other contributions are nonnegative. Also, for disjoint principal blocks  $G_1, \ldots, G_l$  of G, we have


$$\mathcal{R}_{\tau}(G) \ge \sum_{j=1}^{l} \mathcal{R}_{\tau}(G_j). \tag{5.10}$$

To see this, we diagonalize each block in its coordinate subspace and complete it to an orthonormal basis. Its diagonal entries are averages of the eigenvalues of G. Scalar Jensen's inequality for the convex function  $\psi_{\tau}$  then gives (5.10); unused coordinates contribute nonnegative terms.

**Lemma 5.3.** If  $114\epsilon \le (\tau - 1)^2$ , then


$$\mathcal{R}_{\tau}(H) \ge \frac{114\epsilon}{120}(n-119) - \frac{57}{2000}L.$$
 (5.11)

*Proof.* Inside a consecutive 120-point block J, we sum the local inequality over its 114 consecutive 7-point span. By (5.5), any pair receives a total coefficient of at most two. Therefore

$$D(H_J) + P_J \ge 114\epsilon$$
, with  $P_J = p \sum_{\substack{\text{7-point span } W \subset J \\ W \text{ consecutive}}} \operatorname{span}(W) \ge 0$ .

The inequality (5.9) and the assumed cap imply  $\mathcal{R}_{\tau}(H_J) + P_J \geq 114\epsilon$ .

For  $n \ge 120$ , we sum over all n-119 consecutive blocks J. Splitting their starting indices into the 120 residue classes modulo 120 gives disjoint blocks in each class. Hence (5.10) implies

$$120\mathcal{R}_{\tau}(H) \ge 114\epsilon(n-119) - \sum_{J} P_{J}.$$

Each 7-point span belongs to at most 114 such blocks. Summing all 7-point spans counts each elementary gap at most six times. Therefore,  $\sum_{J} P_{J} \leq 114 \cdot 6pL$ . Then, dividing by 120, we obtain (5.11). For n < 120, its right-side is nonpositive, so nonnegativity of the remainder suffices.

## PDF page 11

For ϵ = 11/250, the coefficient of n − 119 is α = 209/5000. With the selection specified in part

hypertargetPartA, the parameter τ from [\(3.3\)](#page-2-7) satisfies τ > 13/4, so that


$$114\epsilon = \frac{627}{125} < \frac{81}{16} < (\tau - 1)^2. \tag{5.12}$$

This proves [\(3.2\)](#page-2-6), our target in part ([B](#page-0-1)). Combining it with [\(3.1\)](#page-2-1) gives


$$E_K(Z) + dL + 119\alpha \ge (1+\alpha)N + \frac{\tau^2}{4}B.$$
 (5.13)

# 6. The analytic input and completion of the proof

Next, we use the following precise fixed-test form of the unconditional Montgomery theorem [\[4,](#page-11-5) Lemma 5], which is also stated in [\[15,](#page-12-10) Lemma 3.1]. If q is real, even, integrable, supported in [−1, 1], and Lipschitz at zero, then

$$\sum_{0 < \gamma, \gamma' \le T} \widehat{q} \left( \frac{i(\rho - \rho') \log T}{2\pi} \right) \frac{4}{4 - (\rho - \rho')^2} \\
= \frac{T \log T}{2\pi} \left( q(0) + \int_{-1}^1 |v| q(v) \, dv + O_q((\log T)^{-1/2}) \right). \quad (6.1)$$

Both zero sums include multiplicity. The correction to the pointwise theorem in [\[5,](#page-11-6) Section 3] explicitly leaves this integrated assertion unchanged.

For a fixed smooth even function η ∈ C<sup>∞</sup> c ((−1/2, 1/2)) with R η <sup>2</sup> = 1, put f = η 2 , <sup>K</sup> <sup>=</sup> <sup>f</sup>b, and <sup>Q</sup> <sup>=</sup> <sup>f</sup> <sup>∗</sup> <sup>f</sup>. Then <sup>Q</sup><sup>b</sup> <sup>=</sup> <sup>K</sup><sup>2</sup> and <sup>Q</sup>c′′(z) = <sup>−</sup>4<sup>π</sup> 2 z <sup>2</sup>K(z) 2 . At z = i(ρ − ρ ′ ) log T /(2π),

$$K(z)^{2} = \left(\widehat{Q}(z) - \frac{\widehat{Q}''(z)}{4(\log T)^{2}}\right) \frac{4}{4 - (\rho - \rho')^{2}}.$$

We apply formula [\(6.1\)](#page-10-1) separately to the two fixed smooth functions Q and Q′′. The second contributes Oη(N(T)/(log T) 2 ), while the leading constant of the first is


$$Q(0) + \int_{-1}^{1} |v|Q(v) dv = \mathcal{C}(f).$$

Evenness of f changes |u+v| to |u−v| in the convolution integral. This proves [\(2.6\)](#page-2-4) without any uniformity assumption for a changing test function.

Now we choose even smooth cutoffs 0 ≤ χ<sup>δ</sup> ≤ 1, supported inside I, and tending to one in its interior. We let

$$\eta_{\delta} = \frac{\chi_{\delta} \sqrt{f_*}}{(\int \chi_{\delta}^2 f_*)^{1/2}}, \qquad f_{\delta} = \eta_{\delta}^2, \qquad K_{\delta} = \widehat{f_{\delta}}.$$

The positivity of f<sup>∗</sup> makes these admissible, and imply

$$f_{\delta} \to f_* \text{ in } L^1 \cap L^2, \quad \mathcal{C}(f_{\delta}) \to C, \quad \text{and} \quad \sup_{x \in \mathbb{R}} |K_{\delta}(x) - K_*(x)| \le ||f_{\delta} - f_*||_1 \to 0.$$

Both kernels have an absolute value of at most one on R. Because the weights total twelve, the local inequality persists for K<sup>δ</sup> with the smaller floor

$$\epsilon_{\delta} = \frac{11}{250} - 24 \|f_{\delta} - f_*\|_1 > 0$$

## PDF page 12

for small fixed δ, and with the same gap penalty. As stated in part ([C](#page-0-1)), we take

$$\alpha_{\delta} = \frac{114\epsilon_{\delta}}{120}$$
 and  $\tau_{\delta} = 2 + \sqrt{2 - 2\alpha_{\delta}}$ .

The cap condition remains valid, that is, its left-side decreases and its right-side increases relative to [\(5.12\)](#page-10-2).

We apply the finite proof of [\(5.13\)](#page-10-3), with these parameters, to Z<sup>T</sup> from [\(2.5\)](#page-1-5). The functional equation sends ρ to 1 − ρ¯, which becomes conjugation under this normalization. Its simple real locations are in [−L<sup>T</sup> , 0), where

$$L_T = \frac{T \log T}{2\pi}$$
 and  $L_T/N(T) \to 1$ 

by the Riemann–von Mangoldt formula [\[5,](#page-11-6) Section 2.2]. The finite B is exactly [\(1.1\)](#page-0-2). Dividing [\(5.13\)](#page-10-3) by N(T), first letting T → ∞ for each fixed δ, and then letting δ → 0, gives


$$\liminf_{T \to \infty} \frac{N_{s \cup 0}(T)}{N(T)} \ge 1 - \frac{4(C - 1 - \alpha + d)}{\tau^2} = 1 - \frac{4(C - 10133/10000)}{(2 + \sqrt{4791/50})^2}.$$
(6.2)

Since we know from [\(5.3\)](#page-5-1) that C ≈ 1.33133, we find that the constant on the right-side of [\(6.2\)](#page-11-12) is approximately 0.88893 > 8/9, which concludes the proof of Theorem [1.](#page-1-0)

Acknowledgements. All calculations and figures were made in SageMath [\[8\]](#page-11-13).

## References

- [1] Levent Alp¨oge and Ralph Furman. More than two thirds of the zeta zeros are simple and on the critical line. Preprint, arXiv:2608.13637 [math.NT] (2026), 2026. URL: <https://arxiv.org/abs/2608.13637>. (page [2\)](#page-1-6).
- [2] Anthropic. Learning more about Claude's mathematical capabilities – blog post, paper, and companion documents, 2026, August 10. URL: <https://www.anthropic.com/research/riemann-zeta>. (page [2\)](#page-1-6).
- [3] Farzad Aryan. On an extension of the Landau-Gonek formula. J. Number Theory, 233:389–404, 2022. [doi:10.1016/j.jnt.2021.06.015](https://doi.org/10.1016/j.jnt.2021.06.015). (page [1\)](#page-0-3).
- [4] Siegfred Alan C. Baluyot, Daniel Alan Goldston, Ade Irma Suriajaya, and Caroline L. Turnage-Butterbaugh. An unconditional Montgomery theorem for pair correlation of zeros of the Riemann zeta-function. Acta Arith., 214:357–376, 2024. [doi:10.4064/aa230612-20-3](https://doi.org/10.4064/aa230612-20-3). (pages [1,](#page-0-3) [11\)](#page-10-4).
- [5] Siegfred Alan C. Baluyot, Daniel Alan Goldston, Ade Irma Suriajaya, and Caroline L. Turnage-Butterbaugh. Pair Correlation of Zeros of the Riemann Zeta Function I: Proportions of Simple Zeros and Critical Zeros. Preprint, arXiv:2501.14545 [math.NT] (2026), 2026. URL: [https://arxiv.org/abs/](https://arxiv.org/abs/2501.14545) [2501.14545](https://arxiv.org/abs/2501.14545). (pages [1,](#page-0-3) [11,](#page-10-4) [12\)](#page-11-14).
- [6] H. M. Bui, Brian Conrey, and Matthew P. Young. More than 41% of the zeros of the zeta function are on the critical line. Acta Arith., 150(1):35–64, 2011. [doi:10.4064/aa150-1-3](https://doi.org/10.4064/aa150-1-3). (page [1\)](#page-0-3).
- [7] J. B. Conrey. More than two fifths of the zeros of the Riemann zeta function are on the critical line. J. Reine Angew. Math., 399:1–26, 1989. URL: <https://eudml.org/doc/153151>, [doi:10.1515/crll.](https://doi.org/10.1515/crll.1989.399.1) [1989.399.1](https://doi.org/10.1515/crll.1989.399.1). (page [1\)](#page-0-3).
- [8] The Sage Developers. SageMath, the Sage Mathematics Software System (Version 10.7), 2025. URL: <http://www.sagemath.org>. (page [12\)](#page-11-14).
- [9] Shaoji Feng. Zeros of the Riemann zeta function on the critical line. J. Number Theory, 132(4):511–542, 2012. [doi:10.1016/j.jnt.2011.10.002](https://doi.org/10.1016/j.jnt.2011.10.002). (page [1\)](#page-0-3).
- [10] Daniel A. Goldston, Junghun Lee, Jordan Schettler, and Ade Irma Suriajaya. Pair correlation conjecture for the zeros of the Riemann zeta-function. I: Simple and critical zeros. Mathematika, 72(4):12, 2026. Id/No e70127. [doi:10.1112/mtk.70127](https://doi.org/10.1112/mtk.70127). (page [2\)](#page-1-6).
- [11] Daniel A. Goldston and Ade Irma Suriajaya. Zeta Zeros in a Narrow Vertical Box. Preprint, arXiv:2603.28104 [math.NT] (2026), 2026. URL: <https://arxiv.org/abs/2603.28104>. (page [2\)](#page-1-6).
- [12] Daniel A. Goldston and Ade Irma Suriajaya. Zeta Zeros on the Critical Line. Preprint, arXiv:2511.20059 [math.NT] (2026), 2026. URL: <https://arxiv.org/abs/2511.20059>. (page [2\)](#page-1-6).
- [13] G. H. Hardy. Sur les z´eros de la fonction zeta(s) de Riemann. C. R. Acad. Sci., Paris, 158:1012–1014, 1914. (page [1\)](#page-0-3).

## PDF page 13

- [14] G. H. Hardy and J. E. Littlewood. The zeros of Riemann's zeta-function on the critical line. *Math. Z.*, 10:283–317, 1921. URL: https://eudml.org/doc/167645, doi:10.1007/BF01211614. (page 1).
- [15] Youness Lamzouri. A new proof that more than 2/3 of the zeros of the Riemann zeta function are simple and on the critical line. Preprint, arXiv:2609.02882 [math.NT] (2026), 2026. URL: https://arxiv.org/abs/2609.02882. (pages 2, 11).
- [16] Norman Levinson. More than one third of zeros of Riemann's zeta-function are on  $\sigma = 1/2$ . Adv. Math., 13:383–436, 1974. doi:10.1016/0001-8708(74)90074-7. (page 1).
- [17] H. L. Montgomery. The pair correlation of zeros of the zeta function. Analytic Number Theory, Proc. Sympos. Pure Math. 24, St. Louis Univ. Missouri 1972, 181–193 (1973), 1973. (page 1).
- [18] Hugh L. Montgomery. Distribution of the zeros of the Riemann zeta-function. Proc. int. Congr. Math., Vancouver 1974, Vol. 1, 379–381 (1975), 1975. (page 1).
- [19] Kyle Pratt and Nicolas Robles. Perturbed moments and a longer mollifier for critical zeros of  $\zeta$ . Res. Number Theory, 4(1):26, 2018. Id/No 9. doi:10.1007/s40993-018-0103-4. (page 1).
- [20] Kyle Pratt, Nicolas Robles, Alexandru Zaharescu, and Dirk Zeindler. More than five-twelfths of the zeros of  $\zeta$  are on the critical line. Res. Math. Sci., 7(1):74, 2020. Id/No 2. doi:10.1007/s40687-019-0199-8. (page 1).
- [21] Bernhard Riemann. Ueber die anzahl der primzahlen unter einer gegebenen grösse. *Monatsberichte der Berliner Akademie*, pages 671–680, November, 1859. URL: https://www.emis.de/classics/Riemann/Zeta.pdf. (page 1).
- [22] Nicolas Robles, Arindam Roy, and Alexandru Zaharescu. Twisted second moments of the Riemann zeta-function and applications. J. Math. Anal. Appl., 434(1):271–314, 2016. doi:10.1016/j.jmaa.2015.08.064. (page 1).
- [23] Atle Selberg. On the zeros of Riemann's zeta-function. Skr. Norske Vid.-Akad., Oslo 10, 1–59 (1943), 1943. (page 1).
- [24] Xiaosheng Wu. The twisted mean square and critical zeros of Dirichlet L-functions. Math. Z., 293(1-2):825-865, 2019. doi:10.1007/s00209-018-2209-8. (page 1).

Appendix A. Algorithm that verifies the seven-point inequality on  $\Omega'$ 

The goal is to prove  $S(\mathbf{g}) \geq S_0$  for  $\mathbf{g} \in \Omega'$ , where  $S_0 = 11/250 = 0.044$ ,

$$S(\mathbf{g}) = \sum_{0 \le i < j \le 6} w_{ij} q(y_j - y_i) + \frac{1}{200} \sum_{i=1}^{6} g_i,$$

$$q(x) = K(x)^2$$
, and  $y_0 = 0$ ,  $y_j = g_1 + \dots + g_j$ .

- Step 1. Start with the closed box  $B_0 = [743/1000, 5085/1000]^6$  and set the constraint to check  $\sum_{i=1}^6 g_i \leq \frac{44}{5}$ .
- Step 2. For a box  $B = \prod_{i=1}^{6} [\ell_i, u_i]$ , discard it if  $\sum_{i=1}^{6} \ell_i > \frac{44}{5}$ . Otherwise, tighten each upper endpoint by replacing it with  $u_k \leftarrow \min\left(u_k, \frac{44}{5} \sum_{r \neq k} \ell_r\right)$ . This replacing is repeated in a loop until no further endpoint changes.
- Step 3. For every i < j, calculate the interval  $J_{ij} = \left[\sum_{k=i+1}^{j} \ell_k, \sum_{k=i+1}^{j} u_k\right]$  that contains all values of  $y_j y_i$  on B. Use interval arithmetic to bound q on  $I_{ij}$ , with the aim to estimate

$$L_1(B) := \sum_{i < j} w_{ij} \inf_{x \in J_{ij}} q(x) + \frac{1}{200} \sum_{i=1}^{6} \ell_i.$$

## PDF page 14

If  $L_1(B) \geq S_0$ , the goal inequality is proved on B. (Actually, we can replace the infimum in  $L_1(B)$  with some lower bound  $m(I_{ij}) \leq q(x)$  for  $x \in I_{ij}$ , which can be obtained using monotonicity where it is established, and otherwise use evaluations on iterated subdivisions of  $I_{ij}$ . If the resulting lower bound is too weak to prove  $L_1(B) \geq 11/250$ , proceed to the next step with the Taylor lower-bound test or subdivide the six-dimensional box further.)

Step 4. If the first lower bound is insufficient, that is,  $L_1(B) < S_0$ , use a Taylor expansion of q at the center of B, with rigorous bounds for q' and q''. Calculate

$$L_2(B) := S(\mathbf{c}) - \sum_{k=1}^{6} |D_k| r_k - 20 \sum_{i < j} w_{ij} r_{ij}^2,$$

where  $\mathbf{c} = (c_1, \dots, c_6)$ ,  $\mathbf{r} = (r_1, \dots, r_6)$ , and  $s_{ij}$ ,  $r_{ij}$ , and  $D_k$  are defined by (5.7). Then, if  $L_2(B) \geq S_0$ , the inequality is proved on B.

If neither lower bound is  $\geq S_0$ , divide the longest side of B at its midpoint and add both resulting boxes to the list of boxes to be examined.

Step 5. Repeat Steps 2--5 until the list is empty or a predefined resource limit is reached.

There is no preset number of bisections of boxes. A finite successful run completes the proof of inequality (5.6) when the list of boxes that remain to be checked becomes empty. However, a lightweight implementation of the algorithm in SageMath proved successful. We remark that in order to ensure that the final result is correct, the variables in question are evaluated, by case, within safeguard lower or upper enclosures and appropriate rounding. The running time of the program is under a minute, after which it finishes with zero unchecked boxes and the following output:

```
# N_processed 252,035
```

# N\_discarded 0

# N\_split 126,017

# N\_direct in test L1(B) 44,195

# N\_Taylor in test L2(B) 81,823

The smallest lower bound for S in test L1(B): 9907927838470733/225179981368524800The smallest lower bound for S in test L2(B):

12384901590203241383/281474976710656000000

Note that The reported counters satisfy 44195 + 81823 = 126018 accepted boxes, and twice the number of split boxes plus the initial box totals the number of processed boxes, that is, the analyzis verified the nodes of a completed binary subdivision tree with no boxes discarded).

The approximations of the least lower bounds obtained with the acceptance tests L1(B) and L2(B) were both above the target 0.044, respectively:

 $9907927838470733/225179981368524800 \approx 0.044000038450379066$   $12384901590203241383/281474976710656000000 \approx 0.044000009290113131.$

## PDF page 15

(Cristian Cobeli) "Simion Stoilow" Institute of Mathematics of the Romanian Academy, 21 Calea Grivit, ei Street, P. O. Box 1-764, Bucharest 014700, Romania

Email address: cristian.cobeli@imar.ro

(Alexandru Zaharescu) Department of Mathematics, University of Illinois at Urbana-Champaign, Urbana, IL 61801, USA, and "Simion Stoilow" Institute of Mathematics of the Romanian Academy, 21 Calea Grivit, ei Street, P. O. Box 1-764, Bucharest 014700, Romania

Email address: zaharesc@illinois.edu
