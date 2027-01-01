Source: https://raw.githubusercontent.com/openai/math/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/Vacuum-gravitational-collapse-II-Gravitational-radiation-and-the-endpoints-of-null-infinity-December-30-2026/paper.pdf
PDF sha256: ef5e87beeb9f93b3badaea14da81542b559a1f7cd7455b3eb5c62c8be779f27d
License: https://www.apache.org/licenses/LICENSE-2.0 (copy in LICENSES/Apache-2.0.txt)
Language: eng
Fidelity: machine-gated

# Transcription of openai_2026_vacuum_collapse_ii_gravitational_radiation_endpoints_null_infinity.pdf

Transcription of `openai_2026_vacuum_collapse_ii_gravitational_radiation_endpoints_null_infinity.pdf` in this directory, 146 pages; each `## PDF page` heading marks a page of the PDF.

Method: no page was sent to OCR; pages 1-146 from the PDF's own text layer (pdftotext version 26.12.0 with the TeX glyph-name table sha256 964f0780f6b9, one page at a time). No page was compared against its rendered image; OCR errors remain where a scan is unclear, so the PDF is the authority for every quotation.

The text layer flattens fractions, exponents and indices in displayed formulas, so the authors' LaTeX beside the PDF, openai_2026_vacuum_collapse_ii_gravitational_radiation_endpoints_null_infinity.src.tex (main.tex of the same commit), is the authority for every formula.

## PDF page 1

VACUUM GRAVITATIONAL COLLAPSE

II

Gravitational radiation and the
endpoints of null infinity
OpenAI · December 30, 2026
Abstract
We give a physical test for completeness of future null infinity, a central condition in weak
cosmic censorship. In an optical neighborhood of a last cut, the limiting affine lengths of transverse light rays measure the remaining Bondi time up to normalization, even at a continuous
conformal boundary. We prove stability of past causal geodesic completeness and of the exterior
through a prescribed outgoing cut. Near a smooth regular past with a Schwarzschild end, we
construct maximal smooth retarded vacuum spacetimes for an open set of incoming Schwartz
news. They are unique for given news in a fixed Bondi frame. Compact pulses are dense and
give an exactly flat early past.

1

Introduction

A photon can travel for infinite affine time and still reach a generator of null infinity with only a
finite Bondi time left. To measure the time remaining, fire a second photon transversely from a
point on the first ray. Move the emission point out along that ray, transporting the launch velocity
parallel to itself. The affine lifetimes of the new photons approach a multiple of the remaining
Bondi time.
At past null infinity we prescribe the incoming gravitational waves. A pulse of bounded duration
can change the initial metric on a spacelike slice at arbitrarily large distances. Its integrated flux
and change in shear determine the leading angular field there. Controlling this field lets us recover
data in a prescribed neighborhood of the reference slice.
cut
I

H
Σ
F

U

H

+

i0

U − B(p)

I−

η

p

i−

Figure 1: Left, the incoming problem recovers data on Σ. The exterior F ⊂ Σ suffices to follow
the outgoing null face H to a cut. Right, in null coordinates near a terminal cut, rays fired from η
approach the generator through p. Their affine lengths measure the interval shown. The pictures
suppress two angular variables.
Figure 1 shows both constructions. We begin with an exact calculation of the outgoing measurement.

1

## PDF page 2

1 Introduction

1.1

2

The time remaining at null infinity

In Minkowski spacetime retain the region t−|x| < U , where U is a constant. Consider the escaping
light ray
(t, x) = (r + B, rn + q),
|n| = 1, q ⊥ n.
We take B < U , or B = U and q ̸= 0. Its limiting retarded time is B. Fire a second photon with
velocity (1, −n) from each point of the ray. This is a parallel null vector field along the ray. For
large r the second photon leaves the region after an affine time Tr given by
r + B + Tr −

√

(r − Tr )2 + |q|2 = U,

Tr =

|q|2
U −B
+
.
2
4r − 2(U − B)

In the full Minkowski spacetime the same second photon lives forever. In the restricted spacetime
the limit of its lifetime gives half the time remaining at infinity. The factor of two is the derivative
of t − n · x along the second photon. In both spacetimes the first photon has infinite affine lifetime.
Here and throughout, a cut is a cross section of the generators of null infinity. Whether a cut
terminates the spacetime under study is a separate question. An exterior calculation can construct
a cut and a regular neighborhood across it. Identifying it as the last cut of a Cauchy development
requires information about the interior.
Theorem A (The time remaining at null infinity). Consider a null geodesic arriving from the
interior at p on a generator of future null infinity. In a round frame let B be Bondi time at p, and
let U be Bondi time at a terminal cut on that generator. Put U = +∞ if the generator continues
for all future Bondi time. In the optical geometry of Section 2, parallel transport any transverse
future null velocity along the geodesic. With this initial velocity fire a null ray from each successive
point. The remaining physical affine lengths of these rays tend to
U −B
,
b
where b > 0 is the limiting rate of advance in Bondi time specified in Theorem 2.5. The limit is
zero for arrival on the cut itself.
This is Theorem 2.5 with b = c b∗ . It applies to individual rays. One does not need a foliation
of the interior by complete null hypersurfaces. Even the distinction between finite and infinite
remaining time uses no choice of Bondi frame in the experiment. Rescaling the transported velocity
rescales every measured length by the same inverse factor.
A sequence of such measurements can eliminate even the factor b. Fix a direction with finite
last time U , and let F (s) be the first arrival time of light emitted at time s along a freely falling
observer. Give the first photon unit frequency at emission and choose the transverse velocity to
have scalar product −1 with the first photon’s velocity. Write P (s) for the resulting limit of affine
lengths. Under the access and compactness hypotheses of Corollary 2.10,
s2 ds
U − F (s2 )
= exp −
.
U − F (s1 )
s1 P (s)

(

∫

)

Thus the fraction of the original gap that remains can be measured entirely with physical affine
lengths and the emitter’s clock. The formula allows several first images of the same emission.

## PDF page 3

1 Introduction

1.2

3

Stability under perturbations of Cauchy data

We work in 3 + 1 dimensions with signature (− + ++). On an initial hypersurface write h for the
metric and k = 12 Ln h for the second fundamental form with future unit normal n. The vacuum
constraints are
R(h) + (trh k)2 − |k|2h = 0,
divh (k − trh (k)h) = 0.
Data neighborhoods below are relative to the constraint set. The complete initial surface is Σ ≃ R3 .
On an exterior F ≃ [0, ∞) × S2 we also keep an open margin of data across its inner edge.
Fix Cartesian coordinates on the end. Put A = {z ∈ R3 : 1/2 < |z| < 2} and use the norm
∥f ∥2H j = ∥f ∥2H j (K) +
w

∑

R2w ∥f (R ·)∥2H j (A)

R=2ℓ , ℓ≥ℓ0

on Cartesian components, with ordinary coordinates on a compact set K overlapping the first
annulus. The broad asymptotic class at order j has
j−1
j
.
× H3/2
(h − δ, k) ∈ H1/2

(1.1)

Here δ is the Euclidean metric. The stronger condition at rest includes m > 0 as a parameter and
requires
(
)
j
j−1
h − (1 + 2m/|x|)δ, k ∈ H3/2
× H5/2
on the end.
(1.2)
For example, the term a(x/|x|)/|x| in the metric contributes O(R−1 ) to the square of the norm on
the R-annulus in (1.1). If it survives the mass subtraction, its contribution in (1.2) is of order R.
This difference matters even for waves of compact time support.
We compare with two kinds of regular reference region, called legs in Definition 10.1. Both have
an exact stationary Schwarzschild end of positive mass near spatial infinity i0 . The past leg runs
from Σ to the full incoming null boundary and its regular vertex i− . The future leg runs from F
to a portion of the outgoing boundary, with a second null face H = C from the inner sphere to the
cut. Its conformal fields are regular through the cut. In applications the two initial surfaces may
be different. Their evolutions can be studied independently.
Theorem B (Stability of the past and the exterior). Let the reference leg have order 5000 in
Definition 10.1. For smooth vacuum data sufficiently close to the initial data of the leg in (1.1)
with j = 1000, the following hold.
1. For a past leg, the maximal globally hyperbolic development is past timelike and null geodesically
complete.
2. For a future leg with a vacuum margin across H, control the perturbation also on the initial
margin. The outgoing face from the inner sphere reaches a cut of future null infinity. The
physical metric continues through the face. Near the cut the conformal metric is continuous
and nondegenerate and satisfies the optical estimates of Theorem 14.1.
These are Theorem 15.1 and Theorem 14.1. The high integers are sufficient regularity bounds.
The size of the neighborhood can depend on the reference. In Part 2 one can allow the 1/r field
to vary according to the angular model of Definition 14.7. If the remainder has the stronger decay
specified there, the conformal metric is C 1,1/2 through the cut. This improvement requires no
further smallness in the strong norm (Proposition 14.8).

## PDF page 4

1 Introduction

1.3

4

From radiation to Cauchy data

Let v denote advanced Bondi time and N the time derivative of the shear on I − in a specified
round frame. The shear tends to zero at the regular vertex. The retarded condition accounts
for the whole past of the spacetime. Every past-inextendible causal curve ends on I − or at i− .
The marking fixes the generator labels and normalized Bondi time. Isometries must extend to
conformal identifications of the boundary germs preserving that marking. No spacelike initial
surface is part of this marking.
Theorem C (Prescribing the incoming waves). Whenever a marked incoming news field admits
a smooth retarded vacuum solution, it admits a universal one, unique up to marked isometry.
Every smooth retarded solution for the same news embeds in it by a unique isometry preserving the
marking.
For existence, let a smooth regular past leg have news N∗ . Choose any finite-order neighborhood
U of its initial data in (1.1). There is a nonempty open set of smooth Schwartz news, given by
∥N − N∗ ∥k,∗ < ϵ
for some finite k and ϵ > 0 in (16.1), with the following properties.
1. For each such field the universal smooth retarded solution exists, is past timelike and null
geodesically complete, and is the maximal globally hyperbolic development of data in U with
the angular model at all orders.
2. Compactly supported pulses are dense in this open set. Each such pulse gives an exactly
Minkowskian early past. There are infinite-dimensional families of pulses in one bounded
time interval with the same change in shear and the same time-integrated energy flux in every
direction. They can preserve the ADM four-momentum and the leading spacelike asymptotics
of the reference.
Uniqueness is Theorem 19.2. The boundary neighborhoods identified by the news can become
arbitrarily narrow. We construct a common spacelike Cauchy surface entirely within them by
varying the level of the conformal scale along the cone.
Existence is Theorem 16.2. The choice of a nearby slice and its spatial coordinates uses the
reference. The uniqueness statement concerns the spacetime with its past marking. The reference
news need not itself be Schwartz. It vanishes near spatial infinity and decays as O(|v|−4 ) at
the vertex, with the scaled derivative bounds of Section 17.4. The weight in (16.1) is D3.9 on a
time interval of scale D. The strict difference of exponents permits approximation by compactly
supported pulses. The shear and flux profiles in Part 2 agree among the pulses. They can differ
from those of the reference (Lemma 17.4). For a smooth retarded solution, past completeness
follows from the geometry of the past cone itself (Lemma 19.3). The stability result of Theorem B
obtains it even when the perturbed past has no such regular cone. Universality identifies the
largest solution with the retarded property. An extension beyond a Cauchy horizon can lose that
property.
Corollary 1.1 (Both boundaries of one development). Suppose a single reference has a smooth
regular past leg and a regular future leg as in Theorem B on an exterior of the same slice. Use the
same asymptotic chart on their common end and compatible data throughout the interior margin.
Then Theorem C holds with an open set of news for which the recovered spacetimes are past complete
and have the C 1,1/2 exterior up to the cut of the outgoing face. Here the physical margin across
the face is itself part of the full Cauchy development.

## PDF page 5

1 Introduction

5

Proof. Restricting data to the extended exterior is continuous in (1.1). Choose U inside the past
stability neighborhood and the inverse image of the future stability neighborhood. Use the spacelike
slice supplied by Theorem C. The extended exterior cut is Cauchy in the region constructed from it
(Section 14.6.1). Since its data, including the margin, are a restriction of the full data, Theorem 8.3
embeds this region in the full development. The recovered angular asymptotics allow the use of
Proposition 14.8.
Both reference regions can occur in the same nonflat vacuum spacetime. In Section 10.4 we
construct such an example from time-symmetric data of Corvino [16]. The stationary end alone
supplies the future exterior. The past carries nonzero news, since its mean integrated flux equals
the positive mass of the end (Section 17.5).

1.4

Radiation, stability and completeness

The news of Bondi, van der Burg and Metzner [5] and Sachs [49] describes radiation measured
at large distances. Penrose’s conformal construction [43] gives a geometric meaning to the limit
by adjoining a null hypersurface. Radiation on that hypersurface can then be treated as initial
data. Friedrich’s conformal field equations [19, 18] make this possible by evolving the rescaled Weyl
tensor as an independent unknown, with equations regular where the conformal factor vanishes.
Two different endpoint problems arise when one prescribes radiation on all of I − . At past
timelike infinity the data must fit together at the vertex of a light cone. Friedrich [17] determined
the Taylor expansion there, and Chruściel and Paetz [15] proved local existence from radiation data
for the rescaled Weyl tensor satisfying the smoothness conditions at the vertex. Near spatial infinity,
Kadar and Kehrberger [28, Theorem B.1] constructed exterior vacuum solutions in harmonic gauge
from scattering data on part of I − adjoining a compatible solution on an initial slab. Here the full
incoming news must recover a spacelike slice with control out to its spatial end. Bieri [4] studied
the effect at future null infinity of an angular term homogeneous of degree −1 in the initial metric.
In our construction the incoming radiation determines such a term.
Starting instead on the spacelike slice, one asks how much of null infinity survives a perturbation. The stability theorem of Christodoulou and Klainerman [9] established causal geodesic
completeness near Minkowski space. Bieri [3] treated maximal data with the decay powers of (1.1).
Shen [52, 53] has obtained exterior and global stability at still weaker decay. The harmonic formulation of Lindblad and Rodnianski [34] also led to stability results for large dispersive Einstein–scalar
backgrounds by Luk and Oh [35]. In Theorem 15.1 the conformal geometry of the reference gives
the needed late-time decay in reversed time. The perturbation need not admit a regular conformal
vertex.
In the future the reference prescribes a cut up to which we must follow the evolution. For
weakly decaying ends with timelike four-momentum, Chruściel [11, Theorem 3.1] used interior
gluing and Bieri’s theorem to obtain complete outgoing null hypersurfaces near spatial infinity. At
the borderline his theorem assumes time symmetry or faster decay of the components violating
the parity conditions. Li and Zhu [33, 32] obtained existence for a uniform interval of retarded
time from data on a complete outgoing cone and a transverse incoming segment. See also the
conformal characteristic constructions of Hilditch, Valiente Kroon and Zhao [22, 60]. For control
of asymptotics in generalized harmonic gauge, see Hintz and Vasy [24] and Hintz [23]. Our exterior
estimate follows the reference out to the prescribed cut and slightly past it. At the decay of (1.1)
the resulting conformal metric may have unbounded normal derivatives.
Low regularity makes it useful to test completeness within the physical spacetime. In the test of
Shlapentokh-Rothman [54, Definition 1.2], transverse null rays are launched with initial velocities
given by a fixed parallel field. By Theorem 2.5, their limiting affine length measures the remaining

## PDF page 6

1 Introduction

6

Bondi time, with a factor set by their normalization. Christodoulou’s test [8, p. A26] also varies
the domain of dependence. The fixed-field limit leaves this test open.

1.5

Ideas of the proofs

There are two obstacles to applying a finite-time stability theorem. The physical time interval
is unbounded. In conformal coordinates the interval becomes bounded, but even a stationary
spacetime of positive mass is singular at spatial infinity. Worse, a small perturbation in (1.1) can
have little regularity at ordinary null infinity. We describe three ways of keeping the estimates
uniform.
What spatial infinity remembers. In the rest frame let
∫

S∞ (n) =
R

N (v, n) dv,

1
I(n) =
8

∫

|N (v, n)|2 dv.

R

The flux has zero dipole in this frame. Write m for its average and choose a shift α of Bondi time
satisfying
∆(∆ + 2)α = 4(m − I),
B − = S∞ − 2(D2 α)tf .
Here D and ∆ are the round connection and the nonpositive Laplacian, and tf removes the trace.
The constant and dipole freedom in α has no effect on B − . An explicit linear vacuum field with this
incoming angular datum, together with the Schwarzschild mass m, accounts for the entire leading
deviation on the spacelike end. After subtraction the metric error is O(r−2 (1 + log r)). The order
of the two steps matters. Boosting before solving the elliptic equation removes an obstruction in
its kernel. Subtracting the angular field before the energy estimate gains a full power of decay up
to the logarithm.
In the specific slices and charts constructed here, the stronger decay (1.2) holds precisely when
B − = 0. The fields giving this decay form a closed nowhere dense set in the Schwartz neighborhood of Theorem C, despite the infinite-dimensional families of compact pulses in that set
(Corollary 19.5).
The freedom to vary the pulse while keeping both profiles fixed comes from a strict inequality.
Truncate the reference news and lower its amplitude slightly. Shift the target flux toward its
positive spherical mean. After correcting the change in shear there is still a positive flux deficit in
every direction, even where the original flux vanished. Disjoint zero-mean pulses supply exactly
this deficit without changing the shear. The strict margin permits an arbitrary small variation of
the waves on a separate time interval (Lemma 17.4).
For a general smooth retarded solution the news need not be Schwartz. Its early-time expansion
probes the other end of I − . In the vertex gauge, the first j + 1 early-time news coefficients, with
their angular derivatives through order 2j + 4 at a single direction, determine the divided Weyl
tensor and its derivatives through order j at i− (Lemma 19.4). The proof of uniqueness of the
spacetime uses the news on the whole sky.

## PDF page 7

1 Introduction

7

The cost of one transverse derivative. Use an optical defining function y tending to zero
at infinity. On a compact interval of boundary time, a connection coefficient of the conformal
√
metric can be as large as C/ y. Along a nearly tangent light ray this bound alone is useless. The
dangerous part of the geodesic acceleration carries a factor |dy/ds|. Its integral is controlled by the
√
variation of y. In the evolution itself a weighted energy estimate on successive annuli must reach
the limiting weight 1/2 of (1.1). Toward the past we use the exterior estimate to prescribe the slowly
decaying part of a background metric. Its main Ricci error acts in the same null component as the
borderline quadratic term of the Einstein equations. Controlling the complementary components
separately gives the second energy estimate needed for completeness.
Only the rays that stay in the region matter. At high derivative orders it would be expensive
to commute all the derivatives through a wave operator and estimate every resulting coefficient
separately. Instead, for the highest frequencies, we transport the energy along null rays. On a
region with an outflow boundary, the essential norm of the propagator, in suitable norms, is the
supremum of the norms of transport along rays that remain in the region (Corollary 6.2). The
essential norm measures the part that cannot be removed by subtracting a compact operator. This
argument needs a product decomposition that samples the coefficient on the determined side of the
boundary. Its estimates can propagate arbitrarily many derivatives with a fixed finite coefficient
threshold for the paradifferential equation (Theorem 3.1). On long intervals the bound on high
frequencies incurs the cost of comparing norms only at the two endpoints.
Place in the series. The problem of visible collapse in Paper I [41] requires a regular past
and a regular future exterior on different spacelike cuts. The interior evolution decides whether
the outgoing face is a Cauchy horizon and whether its cut terminates the development. Here
we supply the exterior geometry and the map from incoming waves to initial data. Neither the
stability of a singular interior nor the construction of inequivalent futures enters our proofs. The
same separation permits the outgoing face to be followed when a later pulse changes the fate of
the escaping rays.

## PDF page 8

Contents

8

Contents
1 Introduction

1

2 Light and affine length at null infinity

9

3 Wave propagation without lateral boundary data

19

4 Sobolev estimates with one-sided sampling

22

5 Paralinearization on one side of a boundary

26

6 Transport and the norm of the propagator

28

7 Transport and mean stress of gravitational waves

36

8 Changing the Cauchy surface and recovering regularity

39

9 Vacuum data across a prescribed surface

47

10 Regular reference spacetimes and compact perturbations

49

11 Optical coordinates and a regular characteristic system

57

12 The reference geometry from the initial slice to null infinity

60

13 Characteristic evolution up to null infinity

63

14 From spatial infinity to a prescribed outgoing cut

71

15 Stability of completeness to the past

90

16 Prescribing the incoming radiation

108

17 Cone data determined by the incoming news

115

18 Evolution from past null infinity

127

19 Recovery and uniqueness of the retarded development

135

References

144

Reading the proofs. The proof of Theorem A is in Section 2. For Theorem B use Sections 10–12
and 14 for the exterior, then Section 15 for the past. For existence in Theorem C start at Section 16,
with the conformal equations of Section 10.2 and the angular field of Section 14.7. The uniqueness
proof beginning at Theorem 19.2 is independent of the stability estimates.
Independent tools. Sections 3–7 develop wave transport for the collapse problem. Section 8 gives
the Cauchy comparison used throughout. Sections 9 and 13 treat one-sided changes of vacuum
data and local continuation from an expanding cut.

## PDF page 9

2 Light and affine length at null infinity

2

9

Light and affine length at null infinity

An outgoing photon can have infinite physical affine length even when its receiver at null infinity
has only a finite time left. Can one recover that remaining time by an experiment entirely inside
the spacetime? We send a second photon from a point on the first ray, using a direction parallel
transported along that ray. As the point recedes to infinity the second ray follows the receiver’s
generator. We compute its affine length in Theorem 2.5.
The two rays call for quite different estimates. The first reaches the conformal boundary transversely. The second becomes nearly tangent to it. The connection of the conformal metric can be
unbounded even on a short time interval. We first explain why the singular terms are integrable for
the first ray and small for the second. We then use transverse rays to compare different completions
and to relate the first arrival of light to its frequency.

2.1

The local hypotheses

Write ĝ for the physical metric, h = Ω2 ĝ for the conformal metric, and Ω = y/c with c > 0 constant.
Take c = 1 if lengths have been normalized. In this section ∇, Γ refer to h. Use the optical charts
of Theorem 14.1. The local arguments require only the following properties on compact subcharts.
• In y > 0 the metric is at least C 2 . It extends continuously and nondegenerately to y = 0,
with continuous first tangential derivatives. The functions u, y are optical, du ≥ 0, dy ≤ 0 on
future causal vectors, and u − y is temporal up to y = 0. The vector N = ∇y is future null.
The metric on the screen of the boundary is transported by N .
• For any future causal vector P of auxiliary length one put a = −dy(P ). In an optical chart
the estimates are
|Γ(P, P )| ≤ C(1 + ay −1/2 ),
|Γ| + |∂u,θ Γ| ≤ Cy −1/2 ,

√
∇ y = ψ dy ⊗ dy + O( y),
2

|∇2 y(P, P )| ≤ Ca(1 + ay −1/2 ),
|Γ(N, ·)| ≤ C,
|ψ| ≤ Cy

(2.1)
(2.2)

−1/2

.

(2.3)

Here θ denotes angular coordinates and the auxiliary norm can be Euclidean in the chart.
• Pulling h back by a smooth past timelike flow for time d ≥ 0 small changes its value on (P, P )
by at most Cd(1 + ay −1/2 ). For a boundary generator put ay −1/2 = 0.
These are consequences of Theorem 14.1 and Lemma 14.5. In particular (2.1) retains the factor a
even for directions arbitrarily close to N . The screen on a null hypersurface is its tangent bundle
modulo its null direction.
The conformal time B along the boundary satisfies (N/c)B = 1. In a round normalization it is
Bondi time. The local conclusions apply equally on a regular portion of null infinity and in a collar
continued through a cut. A terminal cut below means a cut of y = 0 across which the estimates
and the charts continue, with the following geometry. The physical spacetime M occupies u < u∗
near the cut, which is u = u∗ on y = 0. The local physical boundary H = {u = u∗ , y > 0} is
absent from M , and the continued metric for y > 0 is regular there. A curve approaching H in the
collar has no endpoint in M . This last condition holds when the collar for y > 0 lies in a Hausdorff
extension of M . We call the portion of y = 0 attached before any such cut ordinary infinity and
write I + for it. The existence of a terminal cut is an additional geometric hypothesis whenever it
is used.

## PDF page 10

2 Light and affine length at null infinity

2.2

10

Transverse arrivals

Theorem 2.1 (Arrival at the conformal boundary). In the optical collar above, a future physical
null geodesic arriving from y > 0 at a point of y = 0 has finite conformal affine length on its final
segment. Its conformal affine velocity V has a limit with dy(V ) < 0. With physical affine tangent
Ω2 V and parameter λ,
λ −→ ∞,
λΩ −→ |dΩ(V )end |−1 .
(2.4)
Terminal transverse null data determine a unique ray backwards in the continued collar. Transverse
arrivals form an open set of null initial data on an interior section there. Endpoints and terminal
velocities vary continuously, and the limits in (2.4) are locally uniform when affine origins and
scales vary continuously. No physical timelike geodesic arrives at y = 0 in the chart.
Proof. Use auxiliary arclength s on the final segment of a causal curve. This length is finite since
d(u − y)/ds is bounded below by a positive constant on the compact bundle of unit future causal
directions in a smaller closed chart. Set P = dx/ds, a = −dy/ds. On any subinterval the loss in
(2.1) integrates to
∫
s1

(1 + ay −1/2 ) ds = s1 − s0 + 2

(√

y(s0 ) −

√

)

y(s1 ) .

(2.5)

s0

For an affinely parametrized h-null geodesic write V = lP , l = ds/dτ with conformal affine
parameter τ . In a Euclidean auxiliary norm the geodesic equation reads dV /ds = −lΓ(P, P ).
Thus |d log l/ds| is bounded by the first right side of (2.1). It follows that l has a finite positive
limit, τ has a finite endpoint, and V converges by the same equation. Where V y < 0, differentiation
of V y gives
∣
∣
2
∣d
∣
∣
∣ = |∇ y(P, P )| .
log(−V
y)
∣ ds
∣
a
The second bound in (2.1) is therefore integrable after division by a. Since y decreases to zero it
has a strictly negative derivative somewhere, which then stays strictly negative up to and including
the limit.
The conformal change of connection makes Ω2 V physically affine. If τ∗ is the endpoint, then
Ω = (A + o(1))(τ∗ − τ ) with A = |dΩ(V )end | > 0. Integration of dλ/dτ = Ω−2 proves (2.4).
Where −V y is bounded below use y as parameter, retaining all components of V in the state.
The equations for the other coordinates x⊤ = (u, θ) and for V have right sides V ⊤ /V y and
−Γ(V, V )/V y . On a compact transverse range these and their state derivatives are O(y −1/2 )
by (2.2). The integral equations thus have unique solutions in either direction with continuous
dependence, including data at zero. The norm h(V, V ) is conserved in the interior and continuous
at zero. On a sufficiently short final interval the solutions stay in the transverse range by the
integral bound. Ordinary Cauchy dependence on the preceding segment gives the openness and
continuity assertions. The same bound gives uniform convergence of velocities on a smaller family,
hence the local uniformity in (2.4).
For physical unit timelike velocity T let E = −ĝ(N, T ) = c2 T (1/y) > 0. Since N y = 0, LN ĝ =
−2
2Ω ∇2 y. Along a physical geodesic, T E = −Ω−2 ∇2 y(T, T ). Thus |d log E/ds| ≤ C(1 + ay −1/2 ),
so E stays bounded. Reaching zero would require infinite proper time. In a bounded null frame
with one leg N , the unit normalization gives Ω2 = −h(T, T ) ≤ C|T |(−T y). Since −T y = Ω2 E, the
auxiliary speed |T | is bounded below. This contradicts finite auxiliary length.
Corollary 2.2 (Variation of transverse rays). Suppose the second tangential derivatives of Γ exist
continuously in the interior and are O(y −1/2 ), as in Lemma 14.5. In a compact transverse range
the ray state at fixed y is twice continuously differentiable in the terminal data, jointly up to y = 0.

## PDF page 11

2 Light and affine length at null infinity

11

The positions are continuously differentiable in y. Under the original hypotheses of Theorem 2.1,
for any C 1 family of transverse terminal null data over a spacelike two-dimensional cut, let Jĝ be
the physical area density of the resulting sections at constant positive y, in regular coordinates on
the cut. Then locally
∂y log Jĝ = −2/y + O(y −1/2 ).
If the terminal velocities are normal to the cut, the outgoing physical null expansion is strictly
positive near the boundary.
Proof. Allow arbitrary transverse velocities in an open neighborhood of the given terminal data
and differentiate the integral equations with y as parameter. In the first variational equation
the coefficients are O(y −1/2 ). At the second order the source uses second state derivatives of the
right sides times bounded first variations, hence obeys the same integrable bound. Successive
difference quotients and Gronwall’s inequality justify both differentiations up to zero. The first
variation needs only the original hypotheses. The position equation also has a continuous right side
through zero, as do its first variations. The tangent fields to the sections therefore have bounded
y-derivatives. Metric compatibility and (2.2) bound the coordinate derivatives of h by Cy −1/2 .
The induced two-metric is uniformly positive on small closed subcharts by its spacelike limit, so
its area density Jh has logarithmic derivative O(y −1/2 ). Use Jĝ = (c/y)2 Jh .
In the normal case write X for a section tangent field obtained by differentiating in a cut
coordinate at fixed y. Its commutator with the conformally affine velocity V is a multiple of V ,
since V /(V y) commutes with X. Hence V h(X, V ) = 21 Xh(V, V ) = 0, and terminal normality gives
h(X, V ) = 0 throughout. Changing to sections at fixed physical affine parameter adds multiples of
V to these tangents, leaving their inner products unchanged at each point. The physical expansion
is therefore (dy/dλ)∂y log Jĝ > 0 near zero.

2.3

Deforming a signal to a timelike curve

Lemma 2.3 (Timelike access). Suppose a causal path from an interior event to the conformal
boundary contains a timelike segment in the interior. It may finish by following a boundary generator. There is a timelike path with the same endpoints, interior except at arrival. Timelike access
persists under small changes of the two endpoints along the interior and boundary respectively. A
transverse arriving ray followed by a nontrivial generator segment also gives timelike access to the
final point.
Proof. Work first in the continued spacetime. The ordinary interior push-up lemma gives timelike
access to the start of a final portion of the path. Parametrize that portion by auxiliary arclength s,
with terminal value s∗ . It can include an arc along the boundary, since trajectories cannot return
to y > 0 and a causal boundary tangent follows a generator. Take w = 1 + ay −1/2 on the interior
and w = 1 on the boundary. This weight is integrable by (2.5). Use a smooth future timelike field
T near the compact portion and displace the path by its flow for time −d(s), where
∫ s∗

d(s) = Aϵ

(

∫ r

exp A
s

)

w(v) dv dr,

−d′ = A(ϵ + wd).

s

Then 0 ≤ d(s) ≤ CA ϵ(s∗ − s). The displacement goes inward and fixes the final point. The
transported unit tangent pairs with T uniformly negatively by compactness and continuity. Its
squared norm is at most Cwd by the flow estimate. The tangent to the displaced path has the
additional term −d′ T . Choose A sufficiently large, then ϵ > 0 small. The negative cross term
dominates Cwd with a margin of order ϵ. For large −d′ the negative quadratic term supplies

## PDF page 12

2 Light and affine length at null infinity

12

a margin of order |d′ |2 . Thus after arclength parametrization the tangent is uniformly timelike
almost everywhere.
The earlier timelike connection absorbs the displacement of the initial point. In small charts,
polygonal approximation preserves a strict timelike margin by continuity of the cones and convexity
of a narrower timelike cone. At the last endpoint use a chart with boundary coordinate y, so the
last chord stays inside up to its endpoint. This also proves openness under changes of endpoints.
Finally the transverse incoming tangent and the generator tangent are independent future null
vectors. A chord replacing comparable short segments at the junction is timelike by the same
continuity, and meets the boundary only at its end. This produces the timelike segment required
above.
Remark 2.4 (Access near the last cut). If a terminal cut is present, a path approaching the cut
along H can be used in the continued geometry. In particular, suppose a point of M can reach a
point of H timelike and then follow a generator of H to the cut. The lemma gives timelike access
also to ordinary infinity on the same generator of y = 0, arbitrarily close to the cut. The new path
stays on the physical side if M is a past set in the continued physical geometry. Indeed its final
interior portion is in u < u∗ , and the past-set property applies to the rest.

2.4

A second ray measures the time remaining

The physical test considered by Shlapentokh-Rothman [54, Definition 1.2] uses null vectors parallel
transported along complete outgoing generators. We compute the limit for any one ray reaching
the collar. It depends both on where the ray arrives and on the normalization of the transported
velocity.
Theorem 2.5 (Remaining physical affine length). Let η(λ) be a physical affinely parametrized
future null geodesic in M arriving at p on y = 0. Suppose the generator through p either continues
in ordinary infinity for all later B, or reaches a terminal cut at a finite B = U , possibly with p on
the cut. In the first case put U = +∞. Assume the optical collar hypotheses along every compact
segment in question, with the same y and c.
Transport any future null vector W not collinear with η̇ parallel along η in ĝ. From each η(λ)
launch a null geodesic with initial velocity W (λ). Let T (λ) be its remaining physical affine length
in M in this normalization. Put V = Ω−2 η̇. Then
b∗ = lim

λ→∞

ĝ(η̇, W )
> 0,
Vy

lim T (λ) =

λ→∞

U − B(p)
.
cb∗

(2.6)

In particular the limit vanishes at the terminal cut, is positive and finite before that cut, and is
infinite on a future-complete boundary generator.
Proof. There are two estimates to make. First we show that the launch velocity approaches b∗ N
with transverse error of order y. We then show that over any fixed conformal affine interval the
new ray stays within O(y 2 ) of its initial level of y.
The transported direction. Resolve W along N, V and their common orthogonal screen,
W = bN + Z + dV,

b=

h(V, W )
ĝ(η̇, W )
=
.
h(V, N )
Vy

The numerator is constant and strictly negative. The denominator has a strictly negative limit by
Theorem 2.1. The screen is positive definite with uniform norm equivalence up to arrival. Physical
parallelism gives
(
)
∇V W = y −1 (V y)W + (W y)V − h(V, W )N .

## PDF page 13

2 Light and affine length at null infinity

13

Since ∇V V = 0, projection onto the screen yields
(

)
b
∇V (Z/y) scr = − (∇V N )scr .
y

The term ψ(V y)N in ∇V N drops out on projection. By (2.3) the right side is O(y −1/2 ), integrable
in conformal affine time by transversality. Metric compatibility bounds |Z/y|h . Nullness now gives
2bd V y = −h(Z, Z), so Z = O(y) and d = O(y 2 ).
Evolution of the new ray. Write y0 = y(η(λ)) and b0 = b(η(λ)). Use the conformally affine velocity
P initialized to W (λ), with affine parameter s = 0 at launch. Freeze the coefficient b0 and write
v = P − b0 N . Then |v(0)| = O(y0 ). Since N is a null gradient, ∇N N = 0. Hence
∇P v = −b0 ∇v N,

P y = vy = −h(v, v)/(2b0 ).

In coordinates, the term Γ(N, v) is O(|v|). The singular term of ∇v N is ψ(vy)N , which is quadratic
in v by the second identity. Consequently
∣ ∣
∣ dv ∣
)
(
∣ ∣ ≤ C |v| + y −1/2 |v|2 ,
∣ ds ∣

∣ ∣
∣ dy ∣
∣ ∣ ≤ C|v|2 .
∣ ds ∣

(2.7)

Take a compact interval of the limiting boundary trajectory of velocity b∗ N , continuing a little
beyond the terminal cut in the finite case. Work first in one chart with a margin around this
3/4
3/2
trajectory. As long as |v| ≤ y0 , the second bound gives y = y0 + O(y0 ). The first then gives
|v| = O(y0 ) by Gronwall, improving the assumed bound. Substitution gives y = y0 + O(y02 ). The
curves converge to the limiting trajectory: their velocities are b0 N + O(y0 ), N is continuous up to
zero and locally Lipschitz in the boundary coordinates there. Comparing with the trace of N and
applying Gronwall also keeps the trajectories within the chart margin. Subdivision into finitely
many overlapping charts gives these bounds on the full interval.
Since the physical initial velocity was fixed to be W (λ), the physical affine parameter advances
at rate (y0 /y)2 = 1 + O(y0 ) relative to s. In the finite case the limiting trajectory crosses u = u∗
transversely at s = (U − B(p))/(cb∗ ), since N B = c and N u > 0. The first crossings for the new
rays converge to this time, including when it is zero. They occur at positive y and end the rays in
M . In the infinite case the rays exist inside M on every prescribed fixed interval for all sufficiently
late launches. These conclusions give (2.6).
The hypotheses make no assertion about rays elsewhere in M . If every future-complete null
geodesic arrives in this collar, the test applies to every such geodesic. The normalization of the
new rays is essential. The formula is for a fixed parallel field along a fixed ray and supplies no
uniform bound when the launch surface and its null normals vary.

2.5

Comparison with other conformal boundaries

In the smooth category Chruściel [12, Theorem 3.1] proves local uniqueness at the two transverse
endpoints of a common null geodesic. We carry out the comparison at the regularity of the optical
collar. For the competing metric even the terminal geodesic equation may fail to have unique
solutions. We use uniqueness backwards only in the optical collar.
A competing collar is a Hausdorff C 3 manifold with boundary, with a single injective C 3 identification of its interior with an open subset of M . It has a C 2 defining function Ω′ > 0 in the interior,
and the metric h′ = (Ω′ )2 ĝ extends continuously and nondegenerately. At the boundary assume

## PDF page 14

2 Light and affine length at null infinity

14

that the component traces are C 1 , that ∇h′ Ω′ is future null and transports the screen metric, and
that in the interior of a boundary chart
|Γ′ | = O((Ω′ )−1/2 ).
The identification respects the time orientation.
Lemma 2.6 (Divergence-free normalization). If ĝ is vacuum and h′ is C 1 through a null boundary
with future gradient, the condition □h′ Ω′ = 0 there implies ∇2h′ Ω′ = 0 there. In particular the screen
metric is transported.
Proof. In four spacetime dimensions the conformal Ricci formula gives
2(∇2h′ Ω′ )tf = −Ω′ Ric(h′ )tf ,
where the trace is removed using h′ . The left side is continuous. Average the identity against a
smooth bump of integral one in coordinates, supported in an interior ball of radius ϵ at distance
comparable to ϵ from a given boundary point. Take translates and dilates of one fixed bump.
Terms quadratic in Γ′ contribute O(ϵ). In terms with a derivative of Γ′ subtract its value at
the boundary point before integrating by parts. The remaining undifferentiated difference is o(1).
The differentiated bump has L1 norm O(ϵ−1 ), compensated by Ω′ = O(ϵ), and derivatives of Ω′
and of the trace-free projection are bounded. Thus the limiting trace-free Hessian vanishes. The
assumption removes its trace. The Lie derivative of the metric along the gradient is twice the
Hessian.
Theorem 2.7 (Uniqueness of the attachment). Assume the ordinary optical boundary is Hausdorff
and attached injectively to M , and every future-complete null geodesic of M arrives there or at
a terminal cut as defined above. Every competing boundary identifies with an open subset of the
ordinary one. The identification extends the interior transition locally as a C 1 diffeomorphism
up to the boundary. Generator parameters with tangents ∇h Ω and ∇h′ Ω′ differ by positive affine
changes along each generator.
Proof. An open family at a proposed endpoint. Prescribe a transverse future null velocity at a
primed boundary point. In an adapted chart use z = Ω′ as parameter and retain the primed affine
velocity in the state. The coordinate change is C 2 , so the right sides are O(z −1/2 ) on compact
transverse ranges. In parameter z 1/4 they extend continuously by zero. Peano existence gives a
ray backwards into the interior. Conservation and continuity make it null. For data on a late
interior section close to this ray, the terminal variation of the state from depth z is bounded by
√
C z. Indeed one can stop at the edge of a larger compact transverse range and use this bound to
exclude exit for small z. Thus nearby rays arrive, and ordinary continuous dependence before the
last segment and this uniform bound give continuity at arrival. The affine limit (2.4) with primes
holds locally uniformly by the same integration of (Ω′ )−2 .
This is an open family of physically complete rays. None can end at a terminal cut of the optical
boundary. Otherwise move the endpoint of that ray a little past the cut in the continued collar
and choose a nearby transverse null velocity there. Backward dependence from Theorem 2.1 gives
nearby data at a fixed positive y still on the M side, and hence nearby data on the original interior
section. The perturbed ray leaves M at u = u∗ with positive y and finite physical affine length.
This contradicts openness of the family of complete rays. We therefore have a common ray with
ordinary endpoints in both collars.
Constructing the transition. Take a transverse interior section late on the common ray. Shrink
the family there so the remaining rays stay in both collars up to their endpoints. Indeed in each

## PDF page 15

2 Light and affine length at null infinity

15

collar they continue with unbounded physical affine parameter and they coincide in M by interior
uniqueness. Near the optical endpoint choose four linearly independent continuous fields of future
transverse null vectors close in direction and scale to its terminal velocity. This is possible since
an open set of null directions spans the tangent space. Shoot backwards from each nearby interior
point with each of these four velocities. The data at the section converge as the point approaches a
boundary point and remain in the common family. The interior point thus also lies in the primed
collar.
For each shot use physical affine origin zero at the section and tangent Ω2 V , with V the chosen
conformal velocity. Give V ′ the corresponding scale in the primed collar. By (2.4) the physical
parameters at the interior points tend to infinity. The points in the primed collar must then
approach the primed endpoints of the limiting shots, since the physical parameters before any fixed
terminal segment are locally uniformly bounded. Hausdorffness and the single interior identification
make this limit independent of the chosen field. The two affine limits also give a continuous positive
boundary value of
a = Ω′ /Ω −→ |dΩ(V )end |/|dΩ′ (V ′ )end |.
This defines a continuous transition from an optical half-neighborhood into the competing collar.
It takes the original endpoint to its primed counterpart by the common ray.
The differential of the interior transition on each chosen vector equals a2 V ′ , by physical affine
normalization. It thus has a continuous limit on a basis. In boundary charts integration along
coordinate segments shows that the continuous extension is C 1 with this limiting differential. The
conformal identity and a > 0 give invertibility. The map carries boundary to boundary, so the
inverse function theorem gives a local inverse up to the boundary. All such inverses from the
proposed collar agree on overlaps by interior agreement and continuity. If two proposed points
mapped to the same optical point, the two forward maps would coincide on the interior of a
common half-neighborhood by injectivity of the primed identification. Their boundary limits
therefore coincide as well.
Finally the transition preserves the generator lines and relates the screen metrics by the factor
a2 . Both screen metrics are constant in transported angular labels, so a is constant along each
generator. The boundary differentials of the defining functions are related by dΩ′ = a dΩ under
pullback, by the continuous ratio and the C 1 transition. Hence the primed gradient corresponds
to a−1 ∇h Ω, proving the parameter assertion.

2.6

The first arrival cuts

A boundary estimate alone cannot guarantee that a given emitter illuminates the sky. We spell
out the global access and compactness hypotheses used for that conclusion. Suppose M is globally
hyperbolic and the ordinary boundary is parametrized by (B, θ), B < U (θ), with θ ∈ S2 constant
along generators. Use C 1 boundary coordinates of this kind, with U finite and continuous. Include
in the causal relation to the boundary paths which finish by following a generator. Assume the
collar hypotheses near ordinary infinity and that M ∪ I + is Hausdorff with the ordinary collar
embedded in it.
Let γ(s), s0 ≤ s < s∗ , be a future timelike or null geodesic with increasing proper or affine
parameter and finite endpoint parameter. Assume that it eventually leaves every compact subset
of M . Impose two conditions.
1. Every emission can send a signal to each generator of ordinary infinity. The reachable values
of B from the initial emission are bounded below, uniformly in angle.

## PDF page 16

2 Light and affine length at null infinity

16

2. For endpoints in any compact subset of ordinary infinity, each causal path from γ(s0 ) to those
endpoints passes through a compact set K ⊂ M . From some such passage, inclusive, it stays
in a compact set D of the ordinary collar in M ∪ I + , with temporal function u − y. The sets
K, D may depend on the endpoint set.
Once the final portions are confined to such a set D, one can check the interior compactness at
a spacelike entrance section of the collar. Suppose the relevant part of the section has compact
closure at positive y in the continued geometry and the only possible missing points of M there
are on H. If u = u∗ on H and u < u∗ on the ordinary collar, monotonicity of u keeps crossing
points for a compact set of ordinary endpoints away from H.
Theorem 2.8 (First arrival and the emission clock). Under these hypotheses a first light ray
arrives at every θ from every γ(s). Its arrival time F (s, θ) is continuous, strictly increasing in s,
and converges to U (θ) uniformly in θ. With F (s∗ , θ) = U (θ), the map
(s, θ) ↦−→ (F (s, θ), θ)
is a homeomorphism onto the closed region between the initial and last cuts.
In the open region between the cuts this homeomorphism is locally bi-Lipschitz. Let S(B, θ) be
the inverse emission time. Normalize the physical affine tangent k̂ of a first ray by −ĝ(k̂, γ̇) = 1
at emission, and let k = Ω−2 k̂ near arrival. Write K(p) for the set of these terminal velocities k
of all first rays at p = (B, θ). In the open region, for every C 1 boundary curve p(d) through p at
d = 0 with initial velocity ξ,
S(p(d)) − S(p)
= max [−h(k, ξ)].
d↓0
d
k∈K(p)

lim

(2.8)

There is a unique first ray precisely at the points where S is differentiable, hence almost everywhere.
At those points
dS = −h(k, ·)|T I + ,
∂B S = −h(k, N/c) > 0.
(2.9)
The last expression is the received frequency in the chosen normalization. For a null emitter the
normalization refers to its affine parameter.
Proof. Late emissions leave compact sets of receivers. Fix a compact endpoint set and the two sets
K, D in the second hypothesis. Prepend the emitter segment from γ(s0 ) to each connection. The
part up to its joining point in K lies in the compact set
−
+
JM
(γ(s0 )) ∩ JM
(K).

By escape, the emitter avoids this set from some s1 < s∗ onward. If there were connections from
a sequence sj → s∗ , each prepended path for sj > s1 would have passed its joining point before s1 .
Thus the whole emitter tail would lie in D. Its auxiliary length there is finite by temporality, so
it would have a limit in D, necessarily on the boundary by escape. Theorem 2.1 rules this out for
either kind of emitter with finite endpoint parameter. Hence all these connections have s ≤ s2 < s∗ .
Enlarge K by γ([s0 , s2 ]) and use the emission itself as joining point whenever the original joining
point preceded it. We now have the same compactness property for every emission.
Existence and order. For a convergent sequence of emissions in M and endpoints in ordinary infinity,
the causal relation passes to the limit. Indeed take a subsequence of joining points converging in
K. Use causal closedness in M before the joining point. After it use a limit curve in the compact
collar portion. Parametrization by u − y gives uniform Lipschitz bounds. Continuity and convexity

## PDF page 17

2 Light and affine length at null infinity

17

of the cones make the limit causal. The lower bound from the initial emission holds for all later
emissions by concatenation. Thus on each generator the infimum is attained.
A timelike segment permits an earlier endpoint by Lemma 2.3. A corner or failure to follow
a null geodesic in the interior would give such a segment by the local causal theory in normal
neighborhoods. A nontrivial terminal boundary arc also permits a shortcut by transversality and
the same lemma. The first arrival is therefore by a light ray in M up to the endpoint. Closedness
gives lower semicontinuity in emission time and angle. Timelike access to slightly later boundary
points and its openness give upper semicontinuity.
Prepending an emitter segment to a first ray gives strict increase, since the resulting path
permits a timelike shortcut. For a null emitter this uses the fact that the ray cannot continue
the emitter. Indeed the emitter has finite affine length and escapes compact subsets, whereas
the arriving ray has infinite physical affine length. This also makes the frequency normalization
nonzero. If convergence to the last cut were not uniform, some sequence of late emissions would
have arrivals in a compact subset of ordinary infinity, by the uniform lower bound and continuity
of U . This is excluded by the first step of the proof. The extended map is a continuous bijection
from a compact space to a Hausdorff space.
Compactness of first rays. We claim that K has compact graph over compact subsets of the open
region. Take endpoints pj → p and a first ray for each. The emission times S(pj ) converge to S(p).
Choose the physical initial velocities first to have unit auxiliary length and take a subsequence with
convergent initial data. A short initial arc of the limiting geodesic lies in M , and the corresponding
arcs of the rays converge to it. Let xj → x be the far ends of those short arcs.
The remaining paths give a connection from x to p. Indeed, if xj precedes a joining point, take
a limit through the compact joining set K ∩ D as above. Otherwise the path after xj lies in D,
and we take a limit there. Passing to a subsequence makes one case apply throughout. Append
the resulting connection to the limiting initial arc. It arrives at p from γ(S(p)), so the no-shortcut
argument already proved makes the whole connection a first ray. In particular its initial tangent
has strictly negative pairing with γ̇, even for a null emitter. We may therefore rescale the initial
velocities to the theorem’s normalization with convergence preserved. Interior geodesic dependence
to a section near the limiting endpoint, followed by Theorem 2.1, gives convergence to its terminal
velocity. The nearby rays so obtained are the original ones by interior uniqueness, infinite physical
affine length on arrival and Hausdorffness. This proves the claim. In particular the restricted
terminal covectors are locally bounded and the frequencies −h(k, N/c) are locally bounded away
from zero.
A one-sided first variation. Fix a first ray ending at p = (B, θ) in the open region, a C 1 curve p(d)
in the boundary through p, and ξ = p′ (0). We claim
S(p(d)) − S(p)
≥ −h(k, ξ).
(2.10)
d↓0
d
For this calculation extend the conformal scale positively in an interior neighborhood of the ray,
equal to one near emission and equal to y/c near arrival. Write h = Ω2 ĝ throughout and use
conformal affine parameter τ ∈ [0, ℓ]. Move emission to γ(S(p) + αd) and arrival to p(d). Choose
a C 1 variation field X along the ray with the indicated endpoint derivatives such that h(X, k) is
linear from −α to h(ξ, k). Near arrival require X tangent to the levels of y.
To see that this is possible, for a smooth vector field D tangent to the levels near arrival observe
that
d
h(D, k) = 21 (LD h)(k, k).
dτ
The right side extends continuously by tangential metric regularity, so the pairing is C 1 up to
the endpoint. Some such field has nonzero pairing there by transversality. Start with any C 1
lim inf

## PDF page 18

2 Light and affine length at null infinity

18

interpolation tangent to the levels near arrival. Correct its pairing by adding a C 1 multiple of this
field near the boundary, using a timelike field elsewhere and a partition of unity. The added terms
vanish at the endpoints.
On a fixed last segment vary the curve in coordinates at fixed y, including an o(d) correction
in C 1 for the exact endpoint. Use smooth auxiliary charts or a smooth auxiliary exponential map
in the interior. The derivative in d of half the squared speed is
d
α + h(ξ, k)
h(X, k) =
.
dτ
ℓ
The first-order remainder is uniformly o(d) through arrival, since only tangential derivatives of the
metric enter the variation there. For α < −h(k, ξ) the varied curve is timelike for small d > 0. Its
emission label is at most S(p(d)) by the order of first arrivals. Letting α increase to the indicated
bound proves (2.10).
Frequency and uniqueness. On any compact subregion where the terminal covectors restricted to
the boundary have norm at most L in a chosen Riemannian metric, (2.10) gives a lower right
derivative at least −L along unit-speed smooth arcs. Adding L + ϵ times arclength forces the
maximum on every closed subarc to be at its right end. Use both orientations and let ϵ ↓ 0.
This proves the Lipschitz bound L in the intrinsic path distance, and in particular local Lipschitz
continuity by the compact bounds above.
On a C 1 boundary curve p(d), the locally Lipschitz function S(p(d)) is differentiable almost
everywhere in d. Wherever it is differentiable, testing the two orientations in (2.10) gives derivative
−h(k, p′ (d)) for every k ∈ K(p(d)). The maximum of these expressions is upper semicontinuous in
d by compactness of the graph. Integrating the almost-everywhere derivative gives an upper right
slope at zero at most this maximum at zero. The reverse inequality is (2.10). This proves (2.8).
Along a generator the frequencies have a common positive lower bound on each compact subregion. Integration shows that S increases at least at this rate in B. This proves local Lipschitz
continuity of F jointly in time and angle. Indeed for nearby (si , θi ), i = 1, 2, write Bi = F (si , θi ).
In a small product neighborhood with lower frequency bound m > 0,
m|B1 − B2 | ≤ |S(B1 , θ1 ) − S(B2 , θ1 )| ≤ |s1 − s2 | + C dist(θ1 , θ2 ).
At a differentiability point apply (2.10) to ξ and −ξ to obtain (2.9). Any two normalized first
rays there have the same restricted covector. Their velocities differ by a multiple of N . Nullness
and transversality force that multiple to vanish. Backward uniqueness in Theorem 2.1 and then
interior uniqueness identify the two rays. Conversely, at a point of unique first arrival by a single
ray the right side of (2.8) is linear in ξ. Local Lipschitz continuity makes the directional difference
quotients along coordinate straight lines equicontinuous in unit directions, hence their convergence
is uniform. This gives differentiability in all variables. Rademacher’s theorem gives the almosteverywhere assertion.
Corollary 2.9 (Arrival slopes at a multiple image). Fix a generator and an interior emission
time s. Let F be the set of received frequencies f = −h(k, N/c) of the normalized first rays at
(F (s, θ), θ). Then
F (s + d, θ) − F (s, θ)
1
=
,
d↓0
d
max F

lim

F (s, θ) − F (s − d, θ)
1
=
.
d↓0
d
min F

lim

Proof. Use (2.8) in the two generator directions. The right derivative of S in B is max F and the
left derivative is min F. Both are positive. Invert the two difference quotients.

## PDF page 19

3 Wave propagation without lateral boundary data

2.7

19

Recovering the time to the last cut

The two experiments now fit together. On a fixed generator, two emissions give two gaps from first
arrival to the last cut. Their ratio does not depend on the origin or scale of the boundary clock.
It can be recovered from the affine lengths of the second rays and the emitter’s own parameter.
Corollary 2.10 (Frequency and the remaining time). In the finite-cut case of Theorem 2.5, choose
the parallel field W with −ĝ(η̇, W ) = 1. Let f = −h(V, N/c)|p be the received frequency in the affine
normalization of η. Then
lim T (λ) = f (U − B(p)).
(2.11)
λ→∞

Suppose also that the first-arrival hypotheses of Theorem 2.8 hold, with the last cut terminal.
Fix θ. At each interior emission time s take any first ray to that generator, with unit emission
frequency, and denote the limit in (2.11) by P (s, θ). Write G(s, θ) = U (θ) − F (s, θ). Then for
s0 < s1 < s2 < s∗ ,
)
( ∫ s2
G(s2 , θ)
ds
.
(2.12)
= exp −
G(s1 , θ)
s1 P (s, θ)
The value of P (s, θ) is independent of the ray choice for almost every s on each fixed generator.
Proof. The received frequency is −V y/c at arrival. Thus cb∗ = 1/f by (2.6), giving (2.11). On
the fixed generator, s ↦→ F (s, θ) is locally Lipschitz in the open emission interval. Wherever its
derivative exists, Corollary 2.9 gives ∂s F = 1/f for every first ray. Hence P = f G is unambiguous
there even if several rays arrive together. The positive function G has locally absolutely continuous
logarithm, with ∂s log G = −1/P almost everywhere. Integration gives (2.12).

3

Wave propagation without lateral boundary data

Suppose that a wave can leave a region through its lateral boundary but cannot enter. An energy
estimate gives uniqueness in the region. It can greatly overestimate the norm of propagation there
over a long time. In fact only rays that stay in the closed region throughout contribute to the
essential norm. Taking endpoint norms that make the two wave branches orthogonal on the whole
slice, we obtain in Corollary 6.2 the exact formula
∥U ∥ess = sup ∥Rj (γ)∥.
γ

Here U propagates Cauchy data at Sobolev order j and Rj transports amplitude along a single
ray. The essential norm is the distance in operator norm to the compact operators. The formula
leaves open the possibility that individual low-frequency modes grow even when every surviving
ray is damped.
For estimates uniform under perturbations we shall remove low frequencies by subtracting a
smoothed copy of the initial data. Two features matter. The smoothing must respect the side
of the boundary on which the data are known. And in the paralinearized equation, the number
of coefficient derivatives needed to estimate the high frequencies must remain fixed as j increases.
These requirements explain the choice of the calculus in Sections 4 and 5.

3.1

Conventions and wave states

We use signature (−, +, +, +), curvature sign giving the sphere positive Ricci curvature, and □g =
∇a ∇a . The second fundamental form of a spacelike slice is the tangential restriction of 21 Ln g for

## PDF page 20

3 Wave propagation without lateral boundary data

20

the future unit normal n, unless otherwise specified. A null covector is future directed when its
metric dual is. We use ⊙ for the symmetrized tensor product with averaging. In a conformal
decomposition ĝ = e2ℓ g, we hold ℓ fixed in taking the metric variation.
Let M be a closed spatial manifold with a fixed smooth reference metric. Write Λ = (1 − ∆)1/2
in that metric, and |ξ| for its principal symbol. The state space and the normalization at order j
are
Hj (M ) = H j (M ) ⊕ H j−1 (M ),
Lj = diag(Λj , Λj−1 ).
j
We use the same convention for the inhomogeneous Besov spaces B j = B2,∞
and denote the pair
j
space by B . We complexify both slots, which may be vector valued. On an open slice D ⊂ M ,
Hj (D) denotes restriction with the quotient norm, and H̃j (D) denotes states on M supported in
D with their whole-space norm. For Lipschitz D, the dual of the quotient is the space of supported
pairs of orders −j, 1 − j in that order. This follows from Lemma 4.1 applied to each component.
Consider the system for W = (u, v)

∂t u = v + F0 ,
∂t v = cab ∂a ∂b u + 2da ∂a v + B a ∂a u + B 0 v + Eu + F1 .

(3.1)

Here a, b are spatial indices, c is real symmetric, d is real, and c + d ⊗ d is uniformly positive
definite. The coefficients B a , B 0 , E are matrices. The system is written in local coordinates on M .
We write ∂t W = GW + F . In its paradifferential version we replace each coefficient multiplier f in
the second line by Tf , keeping the first line unchanged. Locally, Tf w pairs spatial frequencies of
w at scale 2n with f smoothed at scale 24n/5 . The precise kernels and their localization are given
in Section 5. Near an outflow face, sampling must be inside the domain at points inside it. Near
an inflow face, this rule applies to the complement. The extension of the coefficients there is part
of the prescribed supported equation. At outflow the equation on the domain is intrinsic once the
sampling operators are fixed.
The two Hamiltonians are
p± (x, ξ) = −d · ξ ±

√

(c + d ⊗ d)(ξ, ξ).

Time dependence is implicit. Rays solve ẋ = ∂ξ p± , ξ˙ = −∂x p± for ξ ̸= 0. Their spatial velocities
span, by taking the convex hull, the solid ellipsoid of future causal velocities with ṫ = 1. We call a
Lipschitz lateral face outflow when every such spacetime velocity points out or is tangent almost
everywhere on the face. Reversing this inequality gives inflow.
Identify functions with half-densities using the reference volume form. The principal eigenspaces
of the generator on Lj W are the graphs (z, −ip± z/|ξ|). Split into these two graphs using the
normalized displacement z as coordinate in each, and remove the off-diagonal term of order zero.
The graph equations determine the branch generators uniquely through this order, by (6.1) and
(6.2). On each branch the generator, in Weyl quantization and through order zero, is
−i Opw (p± ) + Opw (bj,± ).

(3.2)

Define Rj (γ) at the end of a ray segment γ by integrating Ṙ = bj,± (t, x(t), ξ(t))R from R = I at its
start. This construction uses a scalar Hamiltonian on each branch even for a system. It measures
growth of the amplitude after accounting for spatial spreading. In particular
(

Rj+h (γ) =

|ξend |
|ξstart |

)h

Rj (γ).

(3.3)

## PDF page 21

3 Wave propagation without lateral boundary data

3.2

21

The propagation theorem

Theorem 3.1 (One-sided wave propagation). Let t0 ≤ t ≤ t1 be a bounded interval, and D(t) ⊂ M
have uniform spacetime Lipschitz graph charts with a spatial graph direction up to both ends. Use
restriction spaces when the lateral boundary is outflow, supported spaces when it is inflow, or the
whole space if D = M . Assume the coefficients of (3.1) admit extensions to the whole slab with
the same uniform hyperbolicity margins.
There is a finite integer b0 , independent of j, with the following properties. For paradifferential
evolution assume bounded C b0 coefficients and take any real j. For ordinary evolution take j ≥ 1
and bounded coefficients through order max(b0 , ⌈j⌉ + 2). The bounds are on the extensions.
1. There is bounded, strongly continuous forward evolution on the indicated Sobolev spaces, with
Duhamel’s formula for integrable state sources. For fixed endpoint domains the propagators
and their adjoints converge strongly under convergence of the extended coefficients through the
indicated orders and convergence of the endpoints within a common time interval. Keep the
paraproduct prescription fixed in this assertion.
2. Let SN be initial smoothers bounded uniformly at level j, with I −SN tending to zero in operator
norm from j to each slightly lower level. For the propagator U = U (t1 , t0 ),
lim sup ∥U (I − SN )∥j→j ≤ C sup ∥Rj (γ)∥.
N →∞

(3.4)

γ

The supremum is over both signs and all rays in D(t) throughout the interval, and is zero
for an empty family. The constant uses only the endpoint norm equivalences, geometry, sign
transformations and the smoother bounds. It is independent of the interval length.
3. On a compact family of slabs the same bound holds with the supremum of ∥U (I − SN )∥ taken
before the limit on the left and with all limiting configurations included on the right. Here the
smoothers satisfy the stated bounds and convergence uniformly. The intervals have bounded
lengths, the endpoints converge along subsequences, and the Lipschitz graphs may converge
locally uniformly in common charts with uniform margins. Coefficients converge along subsequences through the required orders. One may concatenate a fixed finite number of such
intervals with matching domains, the same type of boundary, continuous state and extensions
of the coefficients regular across the joins. Use uniform bounds on the charts, kernels and
starting scales of the paraproducts. Their prescriptions may change at a join.
4. On a fixed outflow domain and a time circle, for j ≥ 4, if W, (∂t − G)W ∈ L2t Hj (D), then
W has a continuous representative at this level. Restrictions of smooth extendible states are
dense for the indicated graph norm. A scalar twist at the ends of the period is allowed, and
bounded perturbations give an equivalent graph norm.
On moving domains, continuity of a restriction means local representation by a continuous
whole-space state. For supported states it means continuity in the whole-space norm. Sources in
restriction spaces are understood by measurable representatives, with integrable quotient norms.
For compactness in the coefficient orders actually used one can take b0 with one spare derivative.
All the estimates hold simultaneously at any fixed finite list of admissible levels.
After constructing the spatial operators, we split the two branches on the closed slice. Quadratic
forms transport the limiting energy of bounded weakly null sequences there. The direction of
crossing at a face then tells us which part of that energy contributes to the norm on the domain.
This proves Theorem 3.1 and leads to the essential norm formula. The mixed boundary estimate
in Section 6.3 applies to an annulus with inflow and outflow. For periodic evolution, Corollary 6.3
gives a criterion for decay on long intervals in terms of invariant measures. The application to

## PDF page 22

4 Sobolev estimates with one-sided sampling

22

gravitational waves in Section 7 identifies the physical polarizations whose transport can be read
directly from the spacetime geometry. The Cauchy comparison in Section 8 uses just the extension
and interpolation properties of Lemma 4.1 and the lateral energy inequality in Section 6.3 from
this analysis.

4

Sobolev estimates with one-sided sampling

The propagation estimates require two choices to be compatible. Operators on a domain must
use only values available there. At the same time, we want to change the Sobolev order of the
evolution without increasing the differentiability required of the wave coefficients. We use cone
kernels for the first purpose and frequency-dependent smoothing of the coefficients for the second.

4.1

Restriction and support at a moving boundary

Let D be open in a smooth slice M . Write H s (D) for restrictions from H s (M ), with the quotient
norm, and H̃ s (D) for the subspace of H s (M ) supported in D. In particular, the latter convention
s ,
retains distributions on the boundary when the order is sufficiently negative. Write B s = B2,∞
with the same two boundary conventions. We use smooth charts of bounded geometry. Uniform
Lipschitz bounds on the boundary include a uniform chart radius and a common inward cone in
each chart. For varying domains we take these charts locally in the parameter, with a fixed spatial
cone on each parameter neighborhood. Convergence of graphs is understood with a common choice
of interior side and stable membership on compact subsets away from the limiting boundary.
Lemma 4.1 (Simultaneous extension). On such domains restriction has a linear right inverse
ED bounded simultaneously at all real orders in both scales, with uniform bounds at each order.
Supported spaces have simultaneous bounded projections. The dual of H s (D) is H̃ −s (D) under
whole-slice pairing, and interior test functions are dense in the latter. At integer s ≥ 0 the restriction norm is equivalent to the intrinsic Sobolev norm. On either scale and with either convention
there are smoothing operators Sn , n ≥ 0, with
∥Sn w∥s+d ≤ C2nd ∥w∥s ,

∥(1 − Sn )w∥s−d ≤ C2−nd ∥w∥s

(d ≥ 0).

They can be taken compact at each order on bounded domains with compact closure in the ambient
slice. With a fixed cover and locally uniform convergence of the boundary graphs, the products of
extension with restriction, and the supported projections, can be taken to converge strongly on each
ambient H s .
Proof. On a graph patch, translating compactly localized supported data slightly into the domain
and then mollifying gives interior test functions converging in the whole-space H s norm at any real
s. Summing with a partition of unity proves density. The annihilator of the kernel of restriction
consists precisely of distributions in H −s (M ) supported in D. Indeed, one inclusion follows by
testing away from D and the other by the density just proved. The intrinsic norm assertion follows
from the Lipschitz extension theorem for integer Sobolev spaces [56].
For the simultaneous right inverse we give the cone construction of [48] in the form used below.
On a Lipschitz epigraph take a smooth mass-one bump sampling in the interior of an inward
cone at distances between one and two. Combine its mass-preserving dilates by 2k , k ≥ 0, with
coefficients ck given by
∑
∏ 1 − 2−m z
ck z k =
.
1 − 2−m
m≥1
k≥0

## PDF page 23

4 Sobolev estimates with one-sided sampling

23

The product is entire, so |ck |2qk < ∞ for all q. The resulting kernel is Schwartz, has mass one
and has zero moments of all positive orders, by evaluation at 1 and 2m . Denote convolution at
length 2−n by Kn , using the convention that the cone points from the evaluation point to the
sampled point.
We factor a reproducing identity so that the only operation at the boundary will be multiplication of an L2 function by an indicator. Set F (z) = 3z 2 − 2z 3 . Then
∑

I = K0 (3K0 − 2K02 ) +

∑

P (Kn+1 , Kn )(Kn+1 − Kn ),

P (x, y) = 3(x + y) − 2(x2 + xy + y 2 ).

n≥0

Indeed the sum telescopes to lim F (Kn ) = I on tempered distributions. Both factors of every
difference have Schwartz multipliers in the scaled covariable, flat at zero, since P (0, 0) = P (1, 1) = 0.
On the frequency annulus |ξ| ≍ 2l they are bounded by CN 2−N |n−l| for all N (include |ξ| ≲ 1 at
l = 0). Thus the right factors map H s into ℓ2 (2ns L2 ) and the left factors sum from that space
into H s , by convolution of sequences. The notation means that 2ns multiplies the nth entry before
taking the sequence norm. The initial term has the corresponding low-frequency bounds.
Insert 1D between each pair of factors. The norm estimates persist. The resulting operator
depends only on the restriction and reproduces that restriction, since both factors sample inward.
This gives ED . In the same formula the indicators of converging graphs converge almost everywhere
and hence strongly on the weighted sequence space by dominated convergence. Localize the input
and output with buffered cutoffs and extend each graph to a Lipschitz epigraph with the same
cone. One can use the infimum of the cones of common Lipschitz slope based on the closed
graph patch to continue the graph continuously with respect to uniform convergence. Sum the
localized extensions with a partition of unity. On noncompact slices use uniform finite overlap and
square-sum localization of the Sobolev norm.
For D′ = M \ D and restriction rD , the supported projection is I − ED′ rD′ . Restriction and
extension or inclusion and projection now transfer the usual whole-space smoothing estimates
to each scale. For example, use a smooth spectral cutoff equal to one at frequencies ≤ 2n and
zero above 2n+1 . Compactness follows by local compact embedding with spare orders. Real
interpolation of the same projections between two Sobolev levels gives the assertions for B s at
interior orders and interpolation exponent ∞. On a long cylinder one therefore takes the spatial
square sum before taking the supremum over frequency bands.

4.2

Finite regularity in the symbol calculus

m a derivative in
We use the phase (x − y) · ξ, with left or Weyl quantization as specified. In Sρ,δ
x costs ⟨ξ⟩δ , a derivative in ξ gains ⟨ξ⟩ρ , and the symbol itself is bounded by C⟨ξ⟩m . We use the
smooth calculus of [25] with 0 ≤ δ < ρ ≤ 1 and 1 − ρ ≤ δ for changes of coordinates. Operators in
charts are properly supported, using real symmetric kernel cutoffs equal to one near the diagonal
for Hermitian Weyl forms. Uniform estimates use buffered charts of bounded overlap. Norms and
symbol orders of matrices are entrywise, with the matrix sizes fixed.
Here are the two regularizations used before quantization. On a dyadic band |ξ| ≍ λ put
η = ξ/λ. Include a bounded-frequency band with λ = 1. In rescaled variables the following
bounds are imposed on Aλ (x, η) = λ−m a(x, λη), on slightly enlarged bands.

1. For coefficients and their symbols assume bounded mixed derivatives through r in x, to every
order in η. Smooth in x at length λ−4/5 .
2. For transported observables assume joint derivative bounds Ck λuk through order r in (x, η),
for 0 ≤ u ≤ 1/100. Smooth in both variables at length λ−1/10 .

## PDF page 24

4 Sobolev estimates with one-sided sampling

24

Use real Schwartz kernels of mass one with all higher moments zero, and sum with a smooth
dyadic partition in frequency. Before smoothing, use cutoffs equal to one on a neighborhood of
the partition supports. Write a♯ for the result. For symbols depending on time we use these
conventions also on the time derivatives that enter the calculation. Each such derivative is charged
separately against the available coefficient regularity.
The first choice retains a gain of 4r/5 derivatives in the paralinearization remainder. The second
gives a gain of 4/5 per derivative pair in the smooth composition expansion, a pair consisting of
one spatial and one covariable derivative. To use both gains we need to be able to change the
regularization with an error of prescribed negative order.
One example of the next lemma explains the precision needed. In a chart take symbols p, a of
orders one and zero with u = 0, where p is scalar and a is a matrix. For large fixed r,
i[Opw (p♯ ), Opw (a♯ )] = Opw (Hp a)♯ + E,
(

)

E : H s −→ H s+1 .

The undifferentiated terms commute. The terms with one derivative pair give Hp a = ∂ξ p · ∂x a −
∂x p · ∂ξ a. This is the operation that transports quadratic observations of a wave along a ray. The
same finite r gives the error bound for every s.
Lemma 4.2 (Symbol estimates independent of the Sobolev shift). The two regularizations give
m
m
symbols in S1,4/5
and S9/10,1/10
, respectively. For any fixed order drop L > 0 and fixed finite number
of compositions, adjoints and changes of quantization, one can choose r finite so that the following
calculation is valid modulo operators of order M − L, where M is the sum of the input orders.
Compute the ordinary formal terms using derivatives of the original symbols, and regularize the
resulting terms. A term with k derivative pairs has order at most M − k(1 − 2u), where u is the
largest loss of the inputs, or zero for coefficients alone. One may use either regularization for a
term admitting both. Here an operator of order q maps H s to H s−q for every real s. The choice of
r is independent of s and unchanged under conjugation by elliptic S1,0 Sobolev weights of orders j
and −j, for arbitrary j, once the two extra compositions are included. The bounds can depend on
s, j.
For a Hermitian symbol a ≥ 0 of either kind, with these bounds for sufficiently large fixed r,
Weyl quantization satisfies
⟨Opw (a♯ )v, v⟩ ≥ −C∥v∥2H (m−4/5)/2 .
This holds for smooth v and by continuation wherever the form is defined. In this inequality C
is bounded by a constant times the maximum of finitely many of the symbol bounds. The same
linearity holds for the remainder estimates in any factor occurring linearly.
Proof. Let α be the smoothing exponent, 4/5 or 1/10. For the first convention count just x
derivatives in k, after applying arbitrarily many η derivatives, and set u = 0. Taylor expansion
with the vanishing moments gives, on each band,
∣
∣
∣ k ♯
∣
∣D (Aλ − Aλ )∣ ≤ Ck λαk−(α−u)r

(0 ≤ k ≤ r).

Here Dk denotes any of the counted derivatives of total order k and the sharp denotes regularization
on the band. For k > r put r derivatives on the input and the rest on the kernel. This bounds Dk A♯λ
by the same right side. On the smaller band the errors from inserting cutoffs before smoothing
decrease faster than any inverse power of λ. This proves the claimed smooth symbol estimates,
including those of arbitrarily high order. In the first convention one can equally use the continuously
varying scale ⟨ξ⟩−4/5 . Differentiating that kernel in the rescaled covariable gives bounded Schwartz
seminorms after dilation, with all moments including the mass zero for a positive number of
derivatives.

## PDF page 25

4 Sobolev estimates with one-sided sampling

25

For clarity, consider regularizing a product of finitely many factors whose available joint order
is r′ . At derivative orders k ≤ r′ compare both the product of regularizations and the regularized
product to the unregularized product. Leibniz’s rule and the last estimate give a saving (α − u)r′
relative to the smooth bound Ck λαk . At k > r′ the savings for factors receiving ki derivatives are
at least (α − u) min(ki , r′ ), whose sum is at least (α − u)r′ . This proves the same comparison to
all smooth orders. In a formal term with differentiated factors subtract the number of derivatives
already used from r to obtain r′ , and include their derivative growth in the order of the term.
Comparing the derivative of a regularization to the regularized derivative uses the same bounds,
by the product rule on the band cutoffs and the partition identity. Smooth functions of bounded
order-zero factors obey the product comparison by the chain rule. In particular uniform ellipticity
permits symbolic inversion to any fixed depth, with a low-frequency cutoff.
One can carry out all mixed calculations with the joint smoothing. Indeed, on a coefficient
m−r/10
symbol the two regularizations differ by an element of S9/10,4/5 . For at most r joint derivatives
compare both to the original symbol. Above r use the high derivative bounds separately. For the
regularization in x with kx ≤ r base derivatives and arbitrary kη annular derivatives, the symbol
is bounded in these rescaled derivatives, and 4kx /5 + kη /10 ≥ r/10 when kx + kη ≥ r. With
kx > r the smoothing already saves 4r/5. Thus the change of regularization costs an error of order
m − r/10 at every Sobolev level, by the smooth calculus in the common class.
With joint smoothing the smooth composition expansion through K − 1 pairs has remainder of
order M − 4K/5. Choose 4K/5 > L. In each retained term the product comparison transfers the
calculation to the derivatives of the original symbols, with errors below M − L by increasing r. For
these compositions, allow 2(K −1) derivatives per operation. It suffices that the remaining number
r′ satisfy (1/10 − u)r′ > L for the product comparison and r′ /10 > L for the change of smoothing.
Each pair contributes a factor λ−1 and derivative growth at most λ2u . The argument for adjoints
and changes between left and Weyl quantization uses the same expansion. For fixed smooth
coordinate changes, the two-point change of phase followed by amplitude expansion gives the same
finite-jet prescription. One may keep symbolic remainders in the common class or compose them
by their Sobolev mapping bounds. Inserting an order-j weight and its inverse leaves M unchanged.
Even when boundedness at a chosen level requires many smooth symbol seminorms, the derivatives
beyond r come from the regularizing kernels. This is why r does not increase with the shift.
For the last assertion use joint smoothing. Its pointwise error is at most C⟨ξ⟩m−(1/10−u)r . Add a
scalar multiple of this weight to the diagonal to obtain a nonnegative smooth matrix symbol. Sharp
m
Gårding in S9/10,1/10
gives an error of order m − 4/5. To recall the matrix bound, partition the
symbol by nonnegative dyadic cutoffs and quantize each band by positive Gaussian wave packets
of spatial width λ−1/2 and frequency width λ1/2 . The Weyl symbol is the band symbol convolved
with the corresponding phase-space Gaussian. The first moments vanish. Each second-order Taylor
remainder gains λ−4/5 relative to the symbol bounds, also after differentiation. Outside enlarged
m−4/5
bands the Gaussian tails decrease rapidly, so the errors sum in S9/10,1/10 . On a manifold use a
partition by squares and localize on both sides of the form. More generally, for 0 ≤ δ < ρ ≤ 1,
m
spatial and frequency widths λ−(ρ+δ)/2 and λ(ρ+δ)/2 give the matrix sharp Gårding bound in Sρ,δ
with order drop ρ − δ, the gain per derivative pair in composition. The calculation on a single
smooth enlarged band uses finitely many uniform symbol seminorms and gives an L2 form error
Cλm−ρ+δ . Indeed in the coordinates (λc x, λ−c ξ), c = (ρ + δ)/2, every fixed derivative of the
Gaussian convolution error obeys this bound. The dilation acts unitarily on half-densities, so the
Calderón–Vaillancourt estimate applies uniformly.
Returning to the regularized symbol, increasing r absorbs the added diagonal term and any
change of smoothing. Rescaling the input symbol proves the stated linear dependence.

## PDF page 26

5 Paralinearization on one side of a boundary

5

26

Paralinearization on one side of a boundary

A Fourier cutoff in a wave coefficient samples both sides of the boundary. To keep the equation
autonomous on the side from which waves leave, we combine Bony’s paralinearization [6] with the
inward sampling of Lemma 4.1. On each chart let Sn be Kn from that proof truncated smoothly
at a small fixed distance and renormalized to have mass one. Here n can be real and denotes the
logarithmic scale. Choose n0 so large that the normalization is defined for n ≥ 4n0 /5. The removed
tails and the mass correction are rapidly decreasing in 2n , in each fixed Schwartz seminorm of the
kernel. Choose the truncation radius smaller than the distance to the edge of the larger chart.
Then put
∆n0 = Sn0 ,

∆n = Sn − Sn−1

(n > n0 ),

Tf v =

∑

(S4n/5 f )∆n v,

n≥n0

with integer n0 , n in the sum. Multiply the resulting chart expressions on the left by a partition of
unity. Input cutoffs are one on the entire region sampled from each partition support. For bundle
operators use fixed smooth frames in the charts. The coarsest term ensures that Tc = cI for scalar
constants c.
At any point of D the construction depends only on f, v in D. In particular, for fixed f , it
preserves support in the closed complement. Reversing the cone at the boundary preserves support
in D. Where there are two disjoint boundary components the cones may be chosen independently.
The same applies to the single smoothing Sn . In the restriction or support norm it satisfies the
estimates of Lemma 4.1, by the whole-space multiplier estimates and localization with the same
cutoffs. For moving domains the cones may be fixed on spacetime patches and the partition taken
smooth in time. No derivatives of the moving graphs occur.
Lemma 5.1 (One-sided paralinearization). Fix the charts, kernels and n0 above. On the whole
slice Tf is bounded at each Sobolev order for f ∈ L∞ . For f ∈ C r , r ≥ 1 integral, its left symbol
−4r/5
in the defining chart agrees with the base regularization of f in Lemma 4.2 modulo S1,4/5 , before
application of the partition. For 0 ≤ b ≤ r, b − a < 4r/5,
∥(Tf − f )v∥H b ≤ C∥f ∥C r ∥v∥H a .
This bound is uniform in large n0 , and gains a factor 2−ϵn0 for some ϵ > 0 if b < r. The support
and restriction versions use the pertinent cone, with a C r bound for an extension of the coefficient.
In dimension d let j ≥ j0 > r + d/2. For a smooth function F of position and a vector variable,
the map
v ↦−→ F (x, v) − TFv (x,v) v
is smooth on compact patches from H j to H j+4r/5 , and likewise for B in place of H. Its norm
is bounded by C(1 + ∥v∥j ) at bounded level j0 , for values in a compact subset of the domain of F .
The constant also depends on finitely many derivatives of F . Each differentiated estimate uses at
most one high norm per product. With inward sampling the same assertions hold for the restriction
spaces. On an unbounded cylinder use F (x, v) − F (x, 0), with uniform derivative bounds on a fixed
neighborhood of the relevant values, including zero.

5.1

Proof of the paraproduct estimates

In local coordinates the frequency factor of ∆n , n > n0 , decays by CN 2−N |l−n| on band l for every
N , also with any fixed number of rescaled frequency derivatives. For the untruncated kernels this
follows from flatness at zero and rapid decay at infinity. The truncation errors have rapid decay

## PDF page 27

5 Paralinearization on one side of a boundary

27

0
in both 2n and frequency. Thus the left symbol of Tf belongs to S1,4/5
for bounded f . The series
s
converges as an operator on each input in H by uniform boundedness and convergence on smooth
∑
inputs. To compare symbols, use
∆n = I to subtract the base regularization of f times each
frequency factor. On l = n the estimates in Lemma 4.2 give a saving 2−4nr/5 to all orders in the
symbol seminorms. On other bands the changes of scale cost at most a fixed power of 2|l−n| per
seminorm, absorbed by the rapid decay. The coarsest term is smoothing at fixed n0 . Its seminorms
and the constants in the symbol bounds grow at most polynomially in 2n0 .
For comparison with actual multiplication take ∥f ∥C r ≤ 1 and b integral. Distribute b derivatives on (S4n/5 f − f )∆n v, with m landing on the second factor. For n > n0 the L2 bound is

C2n[m−a−(4/5)(r−b+m)] ∥v∥H a ≤ C2n(b−a−4r/5) ∥v∥H a .
Here the coefficient estimate follows from kernel moments, and the other estimate from annular
decay. The bound is summable. At n = n0 replace m − a on the left by max(m − a, 0). The
exponent is still nonpositive, and strictly negative if b < r. The same bounds apply to fewer
derivatives. Interpolation at fixed b − a proves the assertion at fractional orders. The product
with the unsmoothed coefficient is defined by continuity or duality since a > −r. Passing to the
appropriate subspace or quotient proves the boundary estimates.
The nonlinear remainder. Localize and extend v by Lemma 4.1. Extend F smoothly off
the range in question by cutting it off inside its domain. Telescope F (x, Sn v) and subtract the
paraproduct. Apart from the coarsest term we obtain a sum of Gn ∆n v with
∫ 1

Gn =
0

(

)

Fv (x, Sn−1 v + t∆n v) dt − S4n/5 Fv (x, v) .

At bounded level j0 , Sobolev or Besov embedding gives a C r bound. For m ≤ r compare the two
terms with Fv (x, v) in C m , using the chain rule and kernel moments. For m > r use the smoothed
derivative estimates on both terms separately. In either case
∥Dm Gn ∥∞ ≤ Cm 2n(m−4r/5) .
Set q = j + 4r/5 and fix an integer M > q. By the annular bounds there is a sequence en with ℓ2
norm at most C∥v∥H j such that ∥Dm ∆n v∥2 ≤ 2n(m−j) en for 0 ≤ m ≤ M . For example, convolve
the weighted band norms of v with C2−|l−n| . For B j the sequence is bounded by C∥v∥B j instead.
At output band l the weighted L2 bound for Gn ∆n v is at most
{

Cen

2−(n−l)q ,
2−(l−n)(M −q) ,

n ≥ l,
n < l.

In the second case take M product derivatives. Both kernels are summable, which proves the full
gain 4r/5. In the coarsest term both Sn0 v and S4n0 /5 (Fv (x, v)) are smooth, with polynomial costs
in 2n0 for each fixed estimate.
The formal derivative in the direction w is precisely the remainder of the function (v, w) ↦→
Fv (x, v)w. Apply the same proof to this vector of inputs and then to the successive multilinear
variations, normalizing each variation by its low norm when nonzero. Taylor’s formula with these
bounds on each band gives Fréchet smoothness in both scales. For vector inputs containing derivatives of a field, take j to be the lowest regularity of its entries. Differentiation in time uses the
same rule for the differentiated inputs, with the product rule for any time-dependent partition. On
unbounded cylinders subtract F (x, 0) and factor Sn0 v from F (x, Sn0 v) − F (x, 0). With uniform
background bounds this gives square summability in space also at the coarsest level. Taking that
sum on each output band proves the cylinder estimate.
□

## PDF page 28

6 Transport and the norm of the propagator

6

28

Transport and the norm of the propagator

On a closed slice an operator gaining an order sends bounded weakly null sequences to zero in
norm. We shall split the generator into two branches to this precision, then follow the energy in
each to the final slice.

6.1

The two wave branches

Work first on the closed slice. Write the homogeneous system in (3.1) as u′ = v, v ′ = P u + Qv. We
begin with paradifferential coefficients. To split the equation, seek two graphs v = D± u invariant
up to lower-order errors. The defect of invariance is
2
∂t D± + D±
− QD± − P.
(1)

Its term of degree two vanishes for the principal symbols D± = −ip± . Adding a term of degree
1 − k to D± changes the defect at degree 2 − k by that term times
√

(1)

2D± − 2id · ξ = ∓2i (c + d ⊗ d)(ξ, ξ).
For k ≥ 1, divide the negative defect at degree 2−k by this scalar to determine the next term. This
division is uniform on unit annuli. The recursion is unique at each order, so the operator expansions
agree on chart overlaps when expressed in the same coordinates. With smooth coefficients it gives
the expansion to any order. Here we need only the first correction, k = 1.
In particular, write P1 , Q0 for the subprincipal Weyl symbols on half-densities, Q1 = 2id · ξ,
h± = −ip± and {q, h} = Hq h. The first correction and the transport in (3.2) are
P1 + Q0 h± + (2i)−1 {Q1 , h± } − ∂t h±
,
2h± − Q1

(0)

D± =

(6.1)

(0)

bj,± = D± + j(Hp± log |ξ|)I.

(6.2)

The bracket of h± with itself is zero. The last term in (6.2) comes from commuting the displacement
weight Λj through D± . Its integral along a ray gives (3.3).
Quantize the two terms by Lemma 4.2. For the resulting operators the defects have order at
most zero. Define
(
j−1

Z± = Λ

−j

D± Λ

,

j

−j

T± = Λ D± Λ

,

S=

)

I
I
.
Z+ Z−

We use the notation S only for this matrix, distinct from the smoothers SN . A smoothing
modification
makes S invertible on the entire space. In fact i(Z+ − Z− ) has principal symbol
√
2 (c + d ⊗ d)(ξ, ξ)/|ξ| times the identity. The sharp lower bound of Lemma 4.2 gives, for some
ϵ > 0 and η > 0,
Re⟨w, i(Z+ − Z− )w⟩ ≥ 2η∥w∥22 − C∥w∥2H −ϵ .
Add −iC times a sufficiently large low spectral projection of Λ to Z+ , adjusting D+ and T+
accordingly. On the orthogonal complement the negative term costs at most η∥w∥22 . The modified
difference is invertible by coercivity, and solving for the two components using their sum shows
that S is invertible. The same modification works for uniform coefficient bounds at a fixed j.
Elliptic parametrices for S and S ∗ give bounded inversion on shifted levels as well. Indeed an
inverse modulo operators gaining a positive order first bounds the solution by the data and a lower

## PDF page 29

6 Transport and the norm of the propagator

29

norm. Iteration from L2 gives positive shifts, and duality gives negative shifts. The inverse agrees
with its principal parametrix modulo operators gaining one order.
Put Y = (Y+ , Y− ) = S −1 Lj W . Direct substitution gives
∂t Y = diag(T+ , T− )Y + EY + S −1 Lj F.

(6.3)

The error E is minus S −1 applied to a matrix with first row zero and second row consisting of
the two defects conjugated on the left by Λj−1 and on the right by Λ−j . Thus it maps H s to
H s+1 for each fixed s. Each T± has expansion (3.2) modulo order −1. These assertions about
order are operator bounds after regularization of the symbols. In particular the estimate for the
remainder survives conjugation by arbitrarily large opposite Sobolev shifts. This is where the fixed
differentiability threshold in Lemma 4.2 is essential. Taking more terms of the graph expansion
increases the required regularity, whereas increasing j in this fixed expansion only changes the
constants.
Energy and existence. In (6.3) the principal symbol of each branch is purely imaginary and
scalar. Its real Hamiltonian can be quantized self-adjointly. Hence the symmetric part of the
generator is bounded on L2 , and the same holds after any fixed further Sobolev conjugation. This
gives an energy bound in either time direction on a bounded interval.
Here are details allowing the use of this bound for both a propagator and its adjoint. Denote
the generator on the right of (6.3) by A. Take Jν = χ(Λ/ν) for a real smooth compactly supported
cutoff χ equal to one near zero. The equations with A replaced by Jν AJν have bounded generators
and the same uniform energy bound, since Jν is self-adjoint and commutes with the shifts. For data
and integrable sources two levels higher, Duhamel’s formula gives convergence in the continuous
time norm at the original level. Indeed the regularized generators converge to A in operator norm
with loss two, by the order-one bound and ∥1 − Jν ∥H s+1 →H s = O(ν −1 ). Density gives existence
at the original level. To prove uniqueness even for an L2t solution with integrable residual, apply
Jν to the equation. The commutators with A are uniformly bounded at the given level and tend
strongly to zero. For the order-one part this follows by the scalar commutator formula with the
uniform order-zero symbols of Jν and by convergence on smooth inputs. For the bounded terms
it follows directly. Integrating from a Lebesgue slice now identifies the solution almost everywhere
with the continuous evolution from that slice.
The identical estimates hold for the backward equation with generator −A∗ . Differentiating
the pairing, first for regular data and then by density, identifies its propagator with the adjoint.
Differences of generators under coefficient convergence are small with loss one. Duhamel’s formula
and density therefore give strong continuity at fixed level in both equations. Conjugating back
preserves this assertion, since the elliptic changes of variables and their adjoints vary in operator
norm in fixed spaces. This proves the whole-space assertions of Item 1 of Theorem 3.1 for the
paradifferential equation.
Parameter dependence. For a smooth parameter family of such equations, k derivatives in
the coefficients or the endpoint times cost k levels for strong differentiation and k + ϵ for norm
differentiation, for every ϵ > 0. Assume the corresponding parameter and time derivatives in the
coefficient bounds. Indeed differentiating Duhamel’s formula inserts between propagators at most
k generator derivatives, each costing one level. Difference quotients are bounded with loss k and
converge with loss k + 1 by one more use of Duhamel’s formula on the intervening propagators.
Density on inputs and interpolation give the two assertions.

## PDF page 30

6 Transport and the norm of the propagator

30

Ordinary wave equations. We pass to ordinary multipliers by bounded perturbation. The
generator difference in fact maps Hj−1/2 to Hj+1/2 . For two spatial derivatives of u or one of v,
apply Lemma 5.1 with input order j − 5/2 and output order j − 1/2. The gain is two, and the
output order is nonnegative. All lower terms satisfy the same bound. The estimate is continuous
in the coefficient norms. At any intervening level the convergent iterated integral for the perturbation gives bounded evolution and strong continuity, also for adjoints by reversing the factors.
Duhamel’s difference formula for the two evolutions gives the same one-order gain as for the generator difference. This argument explains the need for additional coefficient derivatives at large j
only when ordinary multiplication is used.
Estimates on a cylinder. On a cylinder of bounded geometry with uniform coefficient bounds
and hyperbolicity margins, the same energy estimate is local in uniform charts. With a partition
∑ 2
χk = 1 of bounded overlap and q the principal symbol of S −1 , use
∑(

)

∥ Op(q)Lj (χk W )∥22 + ∥Lj−1 (χk W )∥22 ,

k

taking Euclidean shifts in each chart and using the corresponding |ξ| in q. Ellipticity makes this
equivalent to the squared state norm. In its derivative the order-one contribution vanishes because
q diagonalizes the normalized principal part with imaginary eigenvalues. Commutators with the
cutoffs gain one relative order, and all remaining terms are bounded in the energy estimate by
the uniform symbol bounds and finite overlap. For regularization on both sides of the generator
use self-adjoint scalar cutoffs in the charts between copies of χk . Their commutators with the
shifts and the symbol operators likewise gain one relative order with uniform bounds. Thus the
energy and approximation argument needs no compactness of the cylinder. The essential norm
conclusions below are for compact slices.
Amplitude. Write p = p± and b = bj,± . In a single-phase chart with ϕt + p(t, x, dx ϕ) = 0, the
first two orders of the Weyl formula on eiλϕ a yield the equation
(

)

∂t + V · ∂x + 12 divx V a = b(t, x, dx ϕ)a,

V (t, x) = pξ (t, x, dx ϕ).

The divergence includes pξξ : ϕxx from the variation of the phase gradient and tr pxξ from symmetric
quantization. Thus in coordinate half-densities the amplitude acquires the inverse square root of
the spatial flow Jacobian and the matrix Rj . See also [25, 46]. Under an elliptic change of unknown
−1
with principal symbol q, the transported matrix becomes qend Rj qstart
, by applying the change to
ord
q
the oscillation at each end. The factor λ
cancels. This also explains (3.3) in amplitude variables.
Dividing a ray into short segments permits change of phase charts even at caustics. The following
calculation on cotangent space avoids phase charts altogether.

6.2

Quantitative transport of observables

Let Φt,s be the flow of Hp = pξ ∂x − px ∂ξ from s to t on a branch, and write R(t, s) for its matrix
transport, a function of the initial phase point. To test the solution with a terminal matrix a1 , use
the time-dependent observable
a(t) = R(t1 , t)∗ (a1 ◦ Φt1 ,t )R(t1 , t).

(6.4)

Except for a cutoff at low frequency, where we extend the symbol arbitrarily with the indicated
bounds, it obeys
(∂t + Hp )a + b∗ a + ab = 0.
(6.5)

## PDF page 31

6 Transport and the norm of the propagator

31

It will be useful to separate the growth of derivatives of a from the size of the right side of (6.4) as
a matrix. Any positive gain in the error estimate suffices on a fixed slab. We give explicit margins
for use with frequency cutoffs.
Proposition 6.1 (Quantitative estimate for a quadratic form). For the homogeneous paradifferential equation on M , take an order-zero observable a (homogeneity is optional) solving (6.5) at
|ξ| ≥ 1 on one branch. Write Aa for its regularized Weyl quantization from Lemma 4.2. For a fixed
finite m let Na (t) bound the C m norms of a and ∂t a on unit annuli, after rescaling the covariable
to unit size, and on the low-frequency ball. There is a choice of m independent of j such that
|∂t ⟨Y± , Aa Y± ⟩| ≤ Cj Na (t)∥Y ∥2H −0.02 .
The constant uses the coefficient bounds and fixed geometry and is independent of elapsed time.
For Hermitian a with a ≤ hI at |ξ| ≥ 1, h ≥ 0, one also has
Re⟨w, Aa w⟩ ≤ h∥w∥22 + CNa (t)∥w∥2H −0.02 .
Proof. On smooth data the terms acting within the branch have operator ∂t Aa +T±∗ Aa +Aa T± . Its
degree-one terms cancel because p is real scalar. The Weyl commutator gives Hp a at degree zero,
leaving exactly the left side of (6.5). In applying Lemma 4.2 one compares the regularized products
with the regularization of their finite classical expansion through degree zero. All omitted terms
gain at least one order relative to degree zero if the finite expansion and coefficient reserve are
taken sufficiently deep. The same bounds hold for the time derivative, since spatial regularization
commutes with time differentiation in fixed charts. Transport terms differentiating a partition by
∑
squares sum to zero since Hp ( χ2k ) = 0. Terms containing E in (6.3) gain one order on the full pair.
These operators map H −1/2 into H 1/2 with bounds linear in Na (t). In particular they imply the
asserted estimate. Changing the tests or the equation at bounded frequencies contributes errors
with the same mapping property. Approximation of the data proves the assertion in the integrated
sense and hence for the derivative almost everywhere.
For the upper bound divide by Na (t) if it is positive. One may first reduce h to min(h, CNa (t))
by the pointwise bound. For a nonnegative compact frequency cutoff χ0 equal to one on |ξ| ≤ 1,
the symbol (h/Na + Cχ0 )I − a/Na is nonnegative for a fixed C. Apply the matrix sharp Gårding
inequality of Lemma 4.2 directly to this symbol. Regularizing and quantizing χ0 gives a smoothing
operator, and for the constant symbol it gives the identity modulo smoothing. The order gain in
the inequality exceeds 2(0.02). Restoring the normalization multiplies only the error by Na , leaving
h as the leading bound. For Na = 0 the estimate is immediate.
The distinction between the two terms is useful for intervals increasing with a frequency parameter. At any fixed finite order, derivatives of Φ on the cosphere and of R grow at most exponentially
in elapsed time for uniform bounds through the required coefficient orders. This follows by differentiating the flow equations successively and using variation of constants. The same holds for
the logarithmic frequency change and its derivatives. Thus, for interval length O(log K) and fixed
terminal test, Na is at most polynomial in K. That loss does not multiply the principal upper
bound taken from (6.4).
For use with frequency cutoffs the same proof applies to order at most 0.05 with annular
derivative loss at most 0.01 per derivative, as in Lemma 4.2. On bounded intervals the pullback
preserves the spatial and covariable estimates through each available order, by the chain rule. A
time derivative may cost one further annular derivative. In the finite Weyl expansion each paired
derivative gains at least 1 − 2(0.01). After cancellation of the transport term, the next commutator
terms therefore have order at most 1.05 − 2(0.98) < −0.5. Products with the degree-zero term

## PDF page 32

6 Transport and the norm of the propagator

32

and terms involving E also have order below −0.5. Taking the regularization remainder below
that order gives the integrated pullback formula with error bounded, on the fixed interval, by a
constant times the initial squared H −1/4 norm of the normalized pair. The assertion for a positive
order test is a form identity on sufficiently regular data.
Propagation of defect measures. For a bounded weakly null sequence wn in L2 (M ), take a
subsequence on which the pairings against a countable dense family of smooth cosphere matrix tests
converge. Quantize the tests homogeneously away from zero. Compactness of operators of negative
order and the sharp bounds above show that the limit functional is positive and bounded in the
uniform∫norm. It is therefore integration against a positive matrix measure µ on the cosphere, with
pairing tr(a dµ) [20]. The same formula applies to homogeneous tests with the finite regularity of
Proposition 6.1. Indeed approximation in the uniform norm suffices by the sharp bounds, taking
the sequence limit before removing the approximation. If the tests vary with n with uniform
seminorm bounds and converge uniformly, the limit uses the limiting test.
Apply this extraction to the full normalized state and to its branches at the two endpoints.
Weak convergence to zero on the initial slice implies convergence to zero in a slightly lower norm
throughout a fixed slab by compactness and bounded propagation. With (6.4), Proposition 6.1
therefore gives
(
)
µ± (t1 ) = (Φt1 ,t0 )∗ R(t1 , t0 ) µ± (t0 ) R(t1 , t0 )∗
(6.6)
where the flow descends to the cosphere by positive homogeneity. The estimate for the difference
of the two propagators proves the same identity for ordinary waves. It also holds for sources
tending to zero in L1t Hj by Duhamel’s formula. Under coefficient convergence the pulled back
tests converge uniformly and have uniform higher seminorm bounds, so (6.6) uses the limiting flow
and matrix.
The branch measures are the projections of the full measure by the principal symbols of the
rows of S −1 . Their trace sum and the full trace bound one another as measures, by ellipticity.
This reasoning requires no cancellation of interference between the two branches at a fixed time.
A smooth scalar cutoff on W multiplies each measure by the squared modulus of the cutoff, even
though Lj is nonlocal. Indeed commutation with the cutoff gains an order.
We can now specify how the coefficient threshold is chosen. Fix the depth for computing
the graph defects to order zero, the branch generators to order −1 in the remainder, and the
products in Proposition 6.1 with remainder of order −1. Take the maximum of the finite jet
orders in Lemma 4.2 for these computations, including the finite seminorms for the pulled back
tests and the frequency-cutoff variant. To bound those seminorms, allow one further derivative of
the generator of the Hamilton flow, the jets entering b, and the time differentiations in the graph
defect. Enlarge the resulting order by one for compactness. These are finitely many requirements
involving fixed degrees after the Sobolev conjugations. By the conjugation assertion of Lemma 4.2
none increases with j. Their maximum, enlarged if needed for the order-two gain in the ordinary
multiplier comparison, is an admissible b0 in Theorem 3.1.

6.3

The lateral boundary

Domain uniqueness. Suppose first that the boundary is outflow. For the ordinary equation
the restriction of a solution is determined by the restricted initial data and sources. To see the
energy inequality including displacement sources, choose the inverse metric of the principal operator
with components g tt = −1, g ta = da , g ab = cab . For the moment work with regular fields. Set
q = (v, ∂x u) and form
Pαβ = Re(qα∗ qβ ) − 21 gαβ g µν qµ∗ qν .

## PDF page 33

6 Transport and the norm of the propagator

33

The curl of q has only the terms ∂a F0 up to sign. Its divergence is a sum of −F1 + da ∂a F0 and
terms bounded by C(|q| + |u|). In the divergence of P , derivatives of q occur only through this
divergence and curl. For a smooth future timelike multiplier X uniformly inside the cones, the
current −P α β X β + |u|2 X α is future causal or zero by the dominant energy inequality for a sum
of scalar wave stresses. Its flux through the lateral face is therefore nonnegative. Its positive
slice density is comparable to |u|2 + |q|2 . Stokes’ formula on the Lipschitz slab and Gronwall’s
inequality
bound the square root of the integrated slice density by a constant times its initial value
∫
plus ∥F ∥H1 (D(t)) dt. This calculation also works for q, u in spacetime H 1 by approximation and
the trace theorem.
In particular ordinary evolution preserves the kernel of restriction at level one. To see this from
regular solutions, approximate initial states in the kernel by smooth compactly supported tests in
the open complement, using Lemma 4.1. Duhamel’s formula gives the same property for sources
in the kernel. The difference of the two generators is bounded at level one and sends this kernel
to itself, by the direction of sampling. Iteration of Duhamel’s formula gives kernel preservation
for the paradifferential equation. Approximating kernel elements at any other admissible level by
the same class of tests proves the assertion at that level, since all whole-space evolutions agree on
their common data. The argument applies also at the slightly lower levels available in the ordinary
multiplier comparison.
We can therefore evolve any lift of the state and source, then restrict. The extensions of
Lemma 4.1 give integrable lifts of the sources. At inflow apply the outflow argument to the complement, whose kernel is the supported space in question. These constructions yield the continuity
and source interpretation of Theorem 3.1. With fixed endpoint spaces their Hilbert realizations
are compressions of the whole-space operators by fixed orthogonal projections and isometric lifts.
Taking adjoints reverses these factors, proving the strong convergence for adjoints. For the paradifferential equation the parameter estimates follow likewise, using extensions simultaneous at the
requisite levels. Real interpolation gives bounded Besov evolution between any two admissible
Sobolev levels with margins, using the common extension and support operators of Lemma 4.1.
It is defined by evolution at a lower Sobolev level. An estimate for the full B2,∞ norm does not
require continuity in that norm.
Rays on a Lipschitz face. At outflow every causal curve traced back from the closed domain
stays in it. This includes curves meeting a nondifferentiability point of a boundary graph. Indeed
write h = xd − f (t, x′ ), positive outside. At differentiability points of f , the face condition is
wd − ft − w′ · ∂x′ f ≥ 0
for every causal velocity (1, w) at height zero. The velocity ellipsoids are Lipschitz continuous
in Hausdorff distance by the coefficient bounds. For an arbitrary allowed velocity at height h
compare it with the ellipsoid at each graph point within chart distance ϵ in (t, x′ ). The inequality
for that velocity holds there with error C(|h| + ϵ), since the graph has bounded slope. Average in
(t, x′ ) against a positive mollifier and apply the chain rule along the curve. Integrate, then let ϵ
decrease to zero to obtain ḣ ≥ −C|h| along the curve in the distributional sense. The argument
near an end uses interior intervals and continuity at the end. A positive height stays positive
for later times, and a nonnegative height stays nonnegative, by the scalar differential inequality.
These local statements also show that an interior endpoint has only interior predecessors. At inflow
reverse time.
The endpoint estimate. Let WN be unit inputs and apply I − SN to them. At outflow use
the simultaneous extension of Lemma 4.1 at level j and at a slightly lower level. At inflow the

## PDF page 34

6 Transport and the norm of the propagator

34

inputs are already supported whole-space states. Either way, the result is bounded at level j by
endpoint constants and tends to zero in a lower norm. Take a subsequence realizing the limsup of
the output norms and extract measures as in (6.6). Set B = supγ ∥Rj (γ)∥ over surviving rays.
At outflow the terminal trace mass of each sign over D(t1 ) is at most B 2 times its entire initial
mass by the backward curve property. To bound the terminal restriction norm, multiply the
evolved whole-space state by a smooth cutoff equal to one near D(t1 ) and of values in [0, 1]. This
gives an admissible lift. For fixed cutoff the squared norm in the limit is bounded by the trace
masses weighted by its square, times the endpoint equivalence constant. Now let the cutoff shrink
to the closed domain. No derivative of the cutoff enters the final bound. At inflow the initial sign
measures are supported over D(t0 ), by the scalar cutoff rule. The forward curve property then
gives the same bound on the entire terminal trace mass. This proves (3.4), since the unit inputs
can approach the operator norms.
The argument works unchanged along a converging family. In particular a fixed terminal cutoff
in the outflow argument covers all sufficiently late terminal domains. At inflow a cutoff away from
the limiting initial domain misses all sufficiently late initial supports. The limiting face inequality
follows either by the graph mollification above or by weak-star convergence of the bounded graph
gradients, testing each prescribed velocity in the limiting ellipsoid by nearby velocities in the
varying ellipsoids. The measure formula uses the limiting coefficients. A failure of uniformity would
supply a converging subsequence violating the bound just proved. At each join of finitely many
segments the principal sign transformations agree because the principal coefficients agree. The
measure laws therefore compose without any intermediate norm equivalence factors. In particular
the constant in (3.4) involves only the two endpoints. The rate of approach to the limit may
depend on the entire interval.
Mixed boundaries. One useful extension has two disjoint faces. On each slice let A be the
excluded open region past the inflow face and B ′ the excluded open region past the outflow face,
with disjoint closures. Use states vanishing in A modulo states supported in B ′ . Viewed from A the
face is outflow, and viewed from B ′ the face is inflow. Choose the sampling side accordingly so both
subspaces are preserved. The propagator is again a compression to the orthogonal complement of
the smaller subspace within the larger one. For fixed endpoint spaces and weakly null inputs, take
orthogonal lifts. The measures vanish over open A initially. At the final slice multiply by a cutoff
equal to one near the complement of B ′ , then shrink its support. Every contributing ray avoids
open A by the forward curve property and open B ′ by the backward property. This proves the
same bound for weakly null unit inputs and hence for high-frequency inputs on the fixed initial
quotient. The latter are weakly null because they are bounded there and tend to zero in a lower
quotient norm into which it injects. The measure law with limiting coefficients proves the same
estimate for converging equations with fixed endpoint spaces. Convergence of adjoints follows by
the same compression. The result applies, in particular, to annuli with zero inflow and unrestricted
outflow.

6.4

Essential norm and long intervals

Corollary 6.2 (Exact essential norm). On a fixed slab with one of the three boundary conventions
of Theorem 3.1, use at each endpoint the whole-space Hilbert norm ∥S −1 Lj W ∥2 and the induced
restriction or supported norm. Then
inf

K compact

∥U − K∥ = sup ∥Rj (γ)∥
γ

with the ray and empty-set conventions of the Theorem.

## PDF page 35

6 Transport and the norm of the propagator

35

Proof. In Hilbert spaces the left side equals the supremum of lim supn ∥U Wn ∥ over weakly null sequences in the unit ball. Compact operators send them to zero in norm. Conversely one can choose
nearly maximizing vectors for U on the orthogonal complements of increasing finite-dimensional
spaces with dense union. The norm on each such complement bounds the essential norm from
above. At outflow take the orthogonal lift in the endpoint norm. It is isometric and preserves
weak convergence. The trace sum of the initial sign measures is now at most one. The argument
with the terminal cutoff gives the upper bound with constant one. At inflow the same proof needs
no lift.
For the reverse inequality take a surviving ray. Moving its terminal position slightly inward at
outflow, or its initial position inward at inflow, gives rays everywhere interior by the strict interior
curve property. Transport varies continuously. For such an interior ray put a unit fiber vector
in the desired branch at the initial phase point (x0 , ξ0 ), with zero in the other branch. In local
half-density coordinates multiply the vector by the packet
(√
)
(
)
N d/4 ψ N (x − x0 ) exp iN (x − x0 ) · ξ0 ,
ψ ∈ Cc∞ (Rd ), ∥ψ∥2 = 1,
where d = dim M . Apply L−1
j S and then a smooth cutoff supported inside the initial domain,
equal to one near x0 . The branch measure is the rank-one point mass of the chosen vector. Indeed
the packet concentrates at x0 and its relative frequency concentrates at ξ0 , by Fourier rescaling.
The cutoff preserves its measure. The inputs are weakly null with norm at most 1 + o(1). The
terminal trace mass on the ray is the squared length of the transported vector. At outflow the
orthogonal terminal lift agrees with the propagated state near the interior endpoint. Their weakly
null difference therefore has zero measure there, by the cutoff rule. The restriction norm retains
the entire transported mass. Taking the supremum proves the claim.
Corollary 6.3 (Decay on long blocks). Suppose the coefficients and domains are periodic. Include
time modulo the period in the cosphere and adjoin a projective amplitude direction [z] to each
branch. If for every invariant probability measure on trajectories staying in the closed domain for
all time the mean of
Re(z ∗ bj,± z)
|z|2
is negative, then the supremum in (3.4) is at most Ce−c(t1 −t0 ) for some C, c > 0. The same
conclusion holds for a discrete return with logarithmic growth per step.
Proof. Transport the direction by Rj . The displayed function is the derivative of log amplitude
norm. If there were no strictly negative bound on the mean over all sufficiently long surviving
segments, a sequence of normalized time averages with lengths tending to infinity would have a
weak limit with nonnegative mean. The extended phase space is compact. Translation through
any fixed time changes the averages on bounded tests by a term tending to zero, so the limit is
invariant. It is supported on points staying in the closed domain at every rational and hence every
real time. This is a contradiction. In the absence of trapped trajectories the same compactness
bounds all survival times. Uniform boundedness on short intervals and the identical averaging
argument for iterates prove the assertions.
Choose the block length first, so that the transport bound beats the endpoint constants. Then
choose a frequency cutoff on that fixed block. This gives arbitrarily small norm after removal of
the low frequencies. It gives no such estimate for the removed part. On a fixed compact domain
that part is compact for the smoothers of Lemma 4.1.

## PDF page 36

7 Transport and mean stress of gravitational waves

6.5

36

Density in the evolution graph

It remains to prove the last assertion of Theorem 3.1. Write F = (∂t − G)W . Since G costs
at most one level, ∂t W ∈ L2t Hj−1 . In particular u, ∂x u, v have spacetime H 1 regularity for the
boundary energy calculation. From a Lebesgue slice extend the data and F to M and solve there.
The restriction agrees with W by that calculation. For the paradifferential equation the generator
difference on the quotient is a bounded level-one perturbation and is absorbed in the same energy
inequality. The restriction gives a continuous representative and Duhamel’s formula on every short
interval.
Construct such whole-space extensions on overlapping intervals starting earlier than the portions to be used. Combine them by a smooth time partition of unity, respecting the scalar twist
in passing through the period. The extension belongs to the whole-space graph because differentiation of the partition costs only the state norm. Apply a spatial spectral cutoff there to both
slots. Its commutator with G is uniformly bounded at level j and tends strongly to zero by the
commutator estimate above (conjugate by Lj ) and the bounded multiplier comparison. Thus the
cutoff converges in the graph norm. For fixed cutoff, time mollification now converges in that norm
as well, since the state and its time derivative have arbitrarily high spatial regularity. Restrict back
to D. This proves the density, and adding a bounded operator to the generator leaves the graph
norm equivalent. The same spatial regularization proves density on the closed slice for the transpose graph at its dual levels. In particular an annihilator of the outflow graph can be tested on
restrictions of smooth whole-space states. Its two dual fields are supported in the closed domain.

7

Transport and mean stress of gravitational waves

For a gravitational wave, the part of the ray transport that acts on the two physical polarizations
can be computed without choosing a gauge. After accounting for the spreading of rays, a scalar
weight makes the polarization amplitude parallel along each ray. The weight involves the conformal
scale, slice volume and frequency. We derive this weight and the mean stress with the same
amplitude convention, following the geometric optics of Isaacson [26, 27].
Write the physical metric as ĝ = e2ℓ g and hold ℓ fixed, so H = δ ĝ = e2ℓ h for h = δg. For a
nonzero null covector ζ the screen
Sζ = ker ζ/Rg −1 ζ
is a Euclidean plane with the metric induced by g. If EA represent a g-orthonormal screen frame,
then e−ℓ EA represent a ĝ-orthonormal one. In these respective frames h and H have the same
components vAB = h(EA , EB ) whenever the restrictions descend to the screen.
Proposition 7.1 (Physical polarizations). Let ĝ be a smooth four-dimensional Lorentz metric.
Write Pζ for the principal symbol of the linearized Einstein tensor in physical metric variables,
with ∂ ↦→ iζ.
1. For ζ ̸= 0 the gauge tensors ζ ⊙ a lie in the kernel. They exhaust it off the null cone. On the
cone, restriction to the screen identifies the kernel modulo gauge with the trace-free symmetric
forms on the screen. The symbol is symmetric in the physical metric pairing. On the punctured
null cone its differential, paired on the kernel, descends to 21 d(ĝ −1 (ζ, ζ)) times the screen inner
product in physical orthonormal components.
2. Take a real phase ϕ with dϕ = ζ null and nonzero, and coordinates (t, x) with spacelike t-slices.
Set
(√
)1/2
l = g −1 dϕ,
q = eℓ | det g| |lt |
.

## PDF page 37

7 Transport and mean stress of gravitational waves

37

For a smooth leading amplitude H ∈ ker Pζ , solvability at the next order in the linearized
Einstein equation is equivalent to transport of qv |dx|1/2 by the ray flow between slices, in a
parallel g-screen frame.
3. Freeze g and ℓ and let H(s) ∈ ker Pζ be a smooth real periodic profile, with s linear and ds = ζ
null and nonzero. The period average of the coefficient of ϵ2 in the Einstein tensor of ĝ + ϵH(s)
is
− 41 ζ ⊗ ζ avg |v ′ (s)|2 .
(7.1)
Here the frame is constant, the norm sums over both screen indices, and ζ includes the frequency in the phase.

7.1

The symbol and the transport equation

Proof of Proposition 7.1, Items 1 and 2. Use ĝ for contractions and covariant differentiation. Let
JH = H − 21 ĝ tr H be trace reversal, C(H) = div JH and cζ (H) = (JH)(ζ ♯ , ·). Commuting
derivatives in the variation of the Ricci tensor gives
Ric′ H = − 21 □H + ∇(a Cb) (H) + terms of order zero in H.
Trace reversal gives the linearized Einstein tensor up to order zero. Thus for symmetric tensors
H, K and p = ĝ −1 (ζ, ζ),
⟨Pζ H, K⟩ = 21 p⟨JH, K⟩ − ⟨cζ (H), cζ (K)⟩.

(7.2)

This proves symmetry. Since J 2 = 1, the kernel equation reads 12 pH = ζ ⊙ cζ (H). Symmetrization
here includes averaging. In particular cζ (ζ ⊙ a) = 12 pa, which also proves the assertion away from
the cone.
At p = 0 the kernel equation reduces to cζ (H) = 0. In a coframe with ζ = du and ĝ =
−2 du dw + (dx1 )2 + (dx2 )2 at the point, it reads
Hww = HwA = 0,

H11 + H22 = 0.

The screen restriction therefore descends, and the entries with a u index can all be removed by
gauge. On two kernel elements the differential of the last term in (7.2) vanishes. The factor
⟨JH, K⟩ in the remaining term annihilates gauge in either slot because both cζ vanish. Evaluating
on lifts with only screen indices gives the asserted inner product.
Apply the linearized Einstein operator to eiλϕ (H + λ−1 H1 ). The coefficient of λ2 vanishes. At
order λ we have to solve Pζ H1 = −E1 , with E1 the residual from H alone. The linearized contracted
Bianchi identity gives ζ a (E1 )ab = 0. Indeed, differentiating the oscillation in this residual gives
order λ2 , whereas varying the divergence acting on the background Einstein tensor gives at most
order λ. This is why the transport equation applies also to backgrounds with nonzero Einstein
tensor.
Thus E1 pairs to zero with gauge. By symmetry and constant rank on the punctured null cone,
a local smooth H1 exists precisely when the two trace-free screen pairings vanish. In testing against
trace-free screen lifts, trace reversal has no effect. Since cζ (H) = 0 throughout the phase chart,
the order-λ term of ∇(a Cb) has a factor of ζ and disappears. Put ˆl = ĝ −1 dϕ. The wave term gives,
in a parallel physical screen frame,
ˆ
l(v) + 1 (div ˆl)v = 0.
2

ĝ

## PDF page 38

7 Transport and mean stress of gravitational waves

38

Indeed ˆl is affinely geodesic by the eikonal equation. The derivatives of representatives of a parallel
screen frame along it are multiples of ˆl, which pair to zero with screen vectors under H.
The conformal connection formula gives
ˆ l (e−ℓ EA ) = e−ℓ ∇g EA + EA (ℓ)l .
∇
l
(

)

Consequently √
the two parallel screen frames correspond. Set V i = li /lt and D = ∂t + V i ∂i . Using
| det ĝ| |ˆlt | = q 2 , we obtain

ˆ
l = e−2ℓ l and

divĝ lˆ
ˆ
lt

= ∂i V i + D log q 2 ,

D(qv) + 21 (∂i V i )qv = 0.

The last equation is transport of a half-density.
In a phase chart let F take initial to final slice positions along the rays. The preceding calculation
gives
q0 (x)
v1 (F (x)) = | det dF (x)|−1/2
Πv0 (x),
q1 (F (x))
where Π is the orthogonal map on polarizations induced by screen parallel transport. To use the
√
reference volume dµ = ρ |dx| of the wave estimate, put Q = q/ ρ. This is intrinsic to the slice and
the covector. In fact, writing gt for the induced metric and ξ for the spatial part of ζ = (−p± , ξ)
on the chosen wave branch, we have
Q2 = e2ℓ

d volgt
|ξ|gt .
dµ

√
√
Indeed if N = (−g tt )−1/2 is the lapse, nullness gives N |lt | = |ξ|gt , and | det g| = N det gt .
For the displacement amplitude |ξ|j v dµ1/2 the matrix remaining after half-density transport is

Rjphys =

(

|ξ1 |
|ξ0 |

)j

Q0
Π.
Q1

(7.3)

Here |ξ| uses the reference metric. Thus the net power of the frequency ratio is j − 1/2, with
additional endpoint factors depending on position and direction. The matrix is unchanged by
reversing the sign of the phase. It depends only on the ray, so the formula composes across caustics
in successive short phase charts. In a gauge-fixed system (7.3) applies on the physical quotient
provided the reduced transport preserves the subspace of amplitudes satisfying the constraints and
agrees there with the trace-free screen equations. Gauge and constraint components require their
own transport equations.

7.2

The quadratic Einstein tensor

Proof of Proposition 7.1, Item 3. First retain only the screen entries and use the null coordinates
above with u = s. The perturbed metric is −2 du dw + GAB (u)dxA dxB , with G = I + ϵv. Up to
symmetry the only nonzero Christoffel symbols are
−1 ′ A
1
ΓA
uB = 2 (G G ) B ,

1 ′
Γw
AB = 2 GAB .

The scalar curvature vanishes and the only possibly nonzero Ricci entry is
Ricuu = − 21 ∂u tr(G−1 G′ ) − 14 tr (G−1 G′ )2 .
(

)

## PDF page 39

8 Changing the Cauchy surface and recovering regularity

39

The total derivative has zero mean. The second term at order ϵ2 is − 14 tr((v ′ )2 ).
To add a zero-mean gauge term ζ ⊙ a(u), pull back by the time-ϵ flow of a periodic vector
field X(u) with (X ♭ )′ = a/2. Its Lie derivative of the background gives the desired term. The
extra second-order metric coefficient depends periodically on u, so its linearized Einstein tensor
has zero mean by constant coefficients and two differentiations. The pullback leaves the secondorder Einstein coefficient unchanged because the background is flat and the first-order Einstein
coefficient vanishes identically. Finally any constant metric perturbation contributes zero by itself,
and its cross terms with a zero-mean profile have zero mean. This proves (7.1).
In the averaged field equation the term in (7.1) moves to the source side with positive sign.
Since the frozen linearized Einstein tensor vanishes on the profile, algebraic metric-dependent
weights and contractions with a varying unit normal act on this mean by their background values.
Polarization of (7.1) gives the bilinear form for superpositions at the same phase. In particular,
for v(s) = Re(Aeis ) the average of |v ′ |2 is |A|2 /2.

8

Changing the Cauchy surface and recovering regularity

In comparing two vacuum regions we often know that one of them solves the equations only to
high finite regularity. To transfer smoothness from a common portion of the data we need two
facts. Energy controls the full Cauchy norm on a tilted spacelike cut, and a solution in a classical
atlas can be put in wave coordinates adapted to its higher-regularity data. We prove the analytic
assertion first. We then give the geometric comparison, including the case of data restricted to an
open subset of a Cauchy surface.

8.1

Cauchy estimates on spacelike cuts

Consider a system on a compact three-manifold without boundary. In local coordinates write its
equation as
∂t2 u = aik (t, x, u)∂i ∂k u + 2di (t, x, u)∂i ∂t u + F (t, x, u, ∂u).
(8.1)
The principal coefficients are scalar, a is symmetric and a + ddT is positive definite. Bounds below
are local on compact ranges of the arguments, with a positive lower bound for this matrix. Smooth
external fields, including an additive forcing, can be incorporated into the coefficients.
Proposition 8.1 (Traces and dependence on the data). Let j ≥ 10. Use the pair of orders (j, j −1)
in H or in B2,∞ . For coefficients of class C ⌈j⌉+4 , data of this level give a unique local solution of
(8.1). The time of existence can be chosen using just a level-seven Sobolev bound, the geometric
margins (including room in the coefficient domain), and the coefficient bounds at low order. The
same bounds suffice for continuation. On compact subintervals the solution has spacetime order j
in the chosen scale. Its traces, with one transverse derivative, have the original pair of orders on
smooth uniformly spacelike cuts. In the Sobolev case these traces are continuous in the data and in
a smooth foliation parameter, at the original level. In the Besov case they are bounded there and
continuous at every slightly lower level.
For smooth coefficients the map on a common short interval from Sobolev data to continuous
wave pairs at level j ′ is C q for integers q ≥ 1 with 10 ≤ j ′ < j − q. Smooth external parameters
can be varied in the same assertion.
Proof. We give the estimates that distinguish taking a trace from differentiating the solution map.
At integer levels local existence follows from symmetric hyperbolic energy theory [29]. For instance,

## PDF page 40

8 Changing the Cauchy surface and recovering regularity

40

write D = ∂t − di ∂i , adjoin wi = ∂i u and v = Du, and use a + ddT as the spatial gradient block of
the symmetrizer. Use the equations
Du = v,

Dwi = ∂i v + (∂xi dk + dku wi )wk ,

Dv = (aik + di dk )∂i wk + F − (Ddk )wk .

In F use wi and v + di wi for the first derivatives, and take Ddk = ∂t dk − di ∂xi dk + dku v with the
partial derivatives of dk at fixed u. Commuting D with ∂i in the first equation shows that wi − ∂i u
solves a homogeneous transport system. Hence the reduction preserves the gradient constraint.
Write Em for the Sobolev pair norm at level m. For smooth solutions with bounded E6 , spatial
commutation through m − 1 at integer m ≥ 6 gives
(

Em (t) ≤ Cm 1 + Em (0) +

∫ t

)

Em (s) ds
0

on bounded positive time intervals. Time reversal gives the past estimate. In the principal commutator at least one derivative hits a coefficient. The highest differentiated coefficient costs at
most m − 1 spatial derivatives of u, with the accompanying second derivative of u bounded in
L∞ . At the other extreme a first derivative of a coefficient multiplies a derivative controlled by
Em . The intermediate products obey the same estimate by the Sobolev product and commutator
inequalities. Lower-order terms require at most m − 1 derivatives of the first derivatives. This
also explains the low norm in the lifespan assertion. Differences satisfy a level-six Lipschitz estimate under level-seven bounds, since the difference of two principal coefficients multiplies second
derivatives of one solution. External coefficient differences enter as sources.
Successive time derivatives through order k ≤ m cost at most k spatial orders. Indeed the
first-order system for the field and its first derivatives replaces each time derivative by at most
one spatial derivative in each product, counted over all factors. The product inequalities therefore
bound the corresponding spacetime norm by Cm (1 + sup Em ). To estimate a trace, commute the
wave equation with spacetime derivatives through m − 1 before integrating the energy current up
to the cut. Terms where a derivative hits a principal coefficient involve at most m − 1 further
derivatives distributed over the first derivatives of u. Thus the volume terms in the energy identity
are bounded using the estimates on the original slices. Localize by a smooth cutoff with room
around the cut, starting at an earlier slice, or use time reversal. The spacelike flux controls all
first derivatives of each commuted field on the cut. Including the undifferentiated field gives the
level-m bound there, uniformly in a local smooth spacelike foliation. The same argument applies
to differences at level six. Positivity of this flux accounts for the absence of the half-derivative loss
of a general trace estimate.
For the passage to real orders take data smoothed through frequency 2n , starting sufficiently
high to retain the margins. Fix m = ⌈j⌉ + 1. The solutions live on a common interval. Their
consecutive differences have bounds
C2(6−j)n en

at level 6,

C2(m−j)n en

at level m.

(8.2)

Here en is the convolution of the level-j data block norms with a geometrically decreasing kernel,
with a unit added to the initial block before convolution. The first estimate uses difference stability.
The second adds the individual energy bounds and absorbs their low-frequency terms into the
convolution. The estimates hold for original slices, spacetime norms and the spacelike traces
just considered. Low-order convergence ensures spacelikeness on a smaller patch whenever the
limiting cut is strictly spacelike. Smooth approximation of the coefficients, if necessary at fixed
data smoothing, gives the same bounds by low-order stability and interpolation with the spare
level m + 1.

## PDF page 41

8 Changing the Cauchy surface and recovering regularity

41

At frequency 2l use the first bound for n ≥ l and the second for n < l. After weighting
at level j, the factors on en are 2−(n−l)(j−6) and 2−(l−n)(m−j) , respectively. Both are summable.
Equivalently one can use the interpolation K-functional between the two levels, also on spacetime
patches with boundary, by Lemma 4.1. Summation in ℓ2 proves the Sobolev estimates. The tails
tend to zero uniformly for converging data. Each fixed smoothing gives continuous traces by the
low difference bound and interpolation with a higher bound. This proves the asserted continuity,
including continuous dependence on coefficients in the indicated norms. Summation in ℓ∞ proves
the full Besov bound and convergence at slightly lower orders. No density assertion at the Besov
endpoint is needed.
For differentiability, freeze the principal coefficients along a level-j Sobolev solution. The linear
principal evolution is bounded at every level 6 ≤ k ≤ j. At integer levels through ⌊j⌋ + 1 the
commutator estimate uses at most k − 1 spatial coefficient derivatives in L2 . Approximation of the
coefficients proves the estimate by weak compactness and low-order uniqueness. Interpolation gives
the intermediate bounds, and approximation of the data by smoother data gives strong continuity
below the highest integer level. Duhamel’s formula handles integrable sources. The remaining
linearized terms, including the potential involving ∂ 2 u, map level k to the velocity space H k−1 for
6 ≤ k ≤ j − 1. These bounds apply also to divided differences of the equation.
Now solve the equations obtained by formal differentiation. At order i = 1, . . . , q the linearized
operator acts on the new variation. In the source every factor with two spacetime derivatives
belongs to a variation of order at most i − 1 or to the background. Products therefore take values
in H j−i−1 by induction, the equation determining any pure second time derivative. This bounds
the i-linear solution operator at level j − i. Compare two such operators for nearby base data at
level j −i−1. The difference of principal coefficients now multiplies second derivatives of the order-i
variation within the available bound. All source differences tend to zero by induction, uniformly
for direction vectors of norm at most one. Interpolation gives continuity in multilinear operator
norm into every level strictly below j − i.
For smooth data along smooth parameter lines these operators are the derivatives. Subtract
the linearized solution from the difference quotient and apply the difference estimate, using the
spare smooth orders for the coefficient times second derivative term. Iterating this argument in the
variation equations gives the higher derivatives. Integrate each derivative along a line segment and
pass to general data and directions by smooth approximation using the continuity just established.
The resulting integral identities and operator-norm continuity give Fréchet differentiability. The
same proof includes external coefficients with sufficiently many bounded continuous derivatives in
their parameters and arguments.

8.2

Localization along the known cones

Subtract two solutions of (8.1) with the same coefficients. Use the principal part of the first
solution on the left. Its coefficient difference from the second solution multiplies second derivatives
of the latter and is linear in the field difference with locally bounded coefficients. The level-one
energy uniqueness argument in the proof of Theorem 3.1 therefore needs the outflow condition
only for the first solution. It uses C 1 principal coefficients and bounded lower-order coefficients.
This choice is important when the second solution was constructed from extended data.
Lemma 8.2 (Persistence on compact sets). In a smooth spacelike foliation, suppose the past of
a compact set down to the initial slice lies compactly inside the known solution region, relative to
that slice, and every past-inextendible causal path from the set reaches the slice. The solution is
assumed to have bounded local level-seven Sobolev norms there and sufficient classical regularity for
energy uniqueness. If the data near the intersection of that past with the initial slice have higher

## PDF page 42

8 Changing the Cauchy surface and recovering regularity

42

regularity as in Proposition 8.1, this regularity persists near the compact set. Nearby data and
coefficients give solutions there with the continuity stated in Proposition 8.1. The same stability
holds on a compact slab with uniform Lipschitz lateral graphs and uniformly strict outflow for the
reference solution.
Proof. For the slab extend the reference slice data by Lemma 4.1 on short steps. Use extended
coefficient formulas agreeing near the reference range. Positivity is preserved by extending d and
the positive matrix a + ddT separately, using convex combinations with a fixed positive matrix
outside the patch. Extended solutions restrict to the reference by uniqueness. Strictness preserves
outflow for nearby data. Iterate with the uniform low bounds on finitely many steps.
For interior localization first widen the cones slightly and allow a small neighborhood of the
terminal set. The truncated past still lies in a compact region and meets the data only where
the higher order is available. Otherwise paths for widenings tending to zero, stopped at first exit
from a larger fixed compact region or at the initial slice, would limit to a violating path for the
original cones. In foliation time the speeds are bounded on that region. This gives the required
path compactness. Take the closed backward sweep of the terminal set for these wider cones. In a
short step about any point of the sweep, use a constant convex set of coordinate velocities strictly
enclosing the original velocities and strictly inside the widened ones. Finitely many charts and the
margins give a common step size. Each backward cone so obtained has base in the sweep.
Suppose the higher regularity is available near the sweep on the preceding slice. Extend the
data on a larger patch with bounded low norm and smooth the extension. Restore the exact data
near the cone base by a cutoff supported where the higher regularity holds. Choose the cutoff
before the smoothing scale. The smoothing error in level seven can be made small enough even
after multiplication by this cutoff. The resulting data are regular at the higher level and the time
of existence still has the original low-order lower bound. Uniqueness identifies the solution with
the known one on the cone. A slight enlargement of the base gives the identification near the
vertex. This proves persistence step by step even if the neighborhoods on which high regularity is
known become narrow.
For stability take finitely many such enlarged cones per step and add the small data differences
to the extensions near their bases. The local solutions are close by Proposition 8.1 and keep the
strict velocity margins. A backward path in the cones of either solution from an overlap point
cannot exit either lateral boundary, since both sets of allowed velocities remain strictly inside both
comparison cones there. Thus uniqueness identifies the solutions on overlaps. At intermediate
slices local two-sided solutions through the common data identify the germs across the slice. This
completes the finite iteration.

8.3

Geometric uniqueness across regularity classes

Let Σ be a connected smooth three-manifold with vacuum constraint data (h, k), locally of pair
level j ≥ 100 in H or B2,∞ , or smooth. For comparison allow any connected, Hausdorff, second
countable time-oriented vacuum spacetime with C 40 metric, C 41 atlas and a marked spacelike
C 40 embedding of Σ inducing (h, k). Its image must be Cauchy. Two-sided developments have
no boundary. In the future one-sided case the data surface is the entire boundary, with inward
future normal, and is reached by every past-inextendible causal curve in the interior, with the
time-reversed convention in the past. We allow locally Lipschitz causal curves. Isometries here
preserve the marking and the time orientation and are at least C 2 .
Theorem 8.3 (The maximal development in the classical comparison class). There exists a unique
maximal globally hyperbolic development M in this comparison class, up to marked isometry. Every

## PDF page 43

8 Changing the Cauchy surface and recovering regularity

43

development, including a one-sided development, embeds in M . For a connected open U ⊂ Σ the
maximal development of the restricted data identifies with
{p ∈ M : (J − (p) ∪ J + (p)) ∩ Σ ⊂ U }.
In any classical development there are local generalized wave coordinates in which the metric has
spacetime order j and slice pair level j in the original scale. The atlas so obtained is C 41 compatible
with the given atlas. Transitions and classical isometries in the new charts have spacetime order
j + 1. Near the data the charts can respect the given parametrization. These regularity assertions
hold with smooth charts and metric for smooth data, and locally in the domain of dependence of
data of higher regularity.
We give the comparison argument to specify the category in which maximality is used. The classical construction is due to Choquet-Bruhat and Geroch [7]. For Sobolev data and the construction
by gluing all common developments see [10, 50].
First we choose one regular wave gauge on a neighborhood of an entire truncated past. This
lets us apply persistence from the original data even if the given atlas has fewer derivatives. We
then show that the largest common isometry between two developments has closed graph. This is
the Hausdorff separation needed to glue all developments.
8.3.1

Recovering the data order in a given development

Use a smooth target connection Γ̄ and the coordinate condition that the wave map tension of the
coordinate map y equals a prescribed vector field f (y). In target coordinates the gauge vector is
C α = g ab (Γαab − Γ̄αab ) + f α .
The reduced equation Ricab − ∇(a Cb) = 0 has principal part − 12 g cd ∂c ∂d gab . Given a positive lapse
N and shift β, the initial metric is determined and ∂t h = 2N k + Lβ h on the initial slice. In the
four remaining velocities ∂t g0a the equations Ca = 0 are triangular with diagonal coefficients g 00 /2
for a = 0 and g 00 for spatial a. The contracted Bianchi identity gives □g Cb + Ricb a Ca = 0. The
vacuum constraints set the normal components of the Einstein tensor to zero. Since C already
vanishes there, the reduced equation then gives ∇n C = 0 for the unit normal n. Thus the gauge
propagates and the reduced solution is vacuum. With smooth gauge data the initial coordinate
metric pair has the original level.
Conversely, solve the coordinate wave map equation on a given classical metric. Its source
contains a quadratic first-derivative term from the target connection. Specify the initial values by
the marked data coordinates and the normal derivative by dy(n) = N −1 (∂t − β). This is a local
diffeomorphism near the data, with enough derivatives for wave uniqueness. For equal lapse, shift
and gauge source in two developments the metric data are equal, so their metrics agree in these
coordinates. The resulting local isometry is unique as a germ, since its differential on the data is
fixed also on the normal and isometries preserve geodesics. This argument works up to a one-sided
face.
For a point farther from Σ the original coordinates may have far fewer than j derivatives. We
construct a single regular gauge over its entire truncated causal past. Work first in a two-sided
development. The flow of a complete timelike field gives C 40 product coordinates from Σ, since
each orbit meets it once. Such a field is obtained by rescaling a timelike field to bounded length in
a complete auxiliary Riemannian metric. In the smooth product structure the continuous future
cones and the Lorentzian length define a closed Lorentz–Finsler structure and the initial slice is
smooth. By [39, Theorem 2.14], choose a smooth Cauchy temporal function with this zero slice.

## PDF page 44

8 Changing the Cauchy surface and recovering regularity

44

Reparametrizing the flow lines gives a product map x with spacelike slices. For the smooth splitting
theory see also [2].
Take a point p strictly to the future. Its past down to Σ is compact by global hyperbolicity. On
a neighborhood of the truncated past of a slightly later point, regard x as a wave map with source
f0 (x) defined by its own tension. The loss in passing to product coordinates and then taking the
tension leaves at least 25 continuous derivatives, enough for the 20 + 4 coefficient derivatives in
Proposition 8.1. Approximate f0 throughout the larger region in product coordinates and dx(n)
along the initial slice by smooth fields in the needed finite norms, keeping x|Σ fixed. With the
metric prescribed, Lemma 8.2 at level 20 gives a wave map y close to x on a neighborhood of
the original truncated past. In particular y is C 1 close, its time is temporal, and it is injective
there after shrinking the neighborhood. For injectivity, pairs separated by a fixed positive distance
remain separated by compactness, and nearby pairs lie in common small charts where the derivative
is close to that of the identity in product coordinates.
In the y coordinates the gauge source is smooth, the initial lapse and shift are smooth, and
the reduced system has the original high-order data. The level-20 construction leaves more than
seven classical derivatives of the transformed metric. The backward causal set is geometrically
unchanged. Apply Lemma 8.2 to this known solution to recover the original regularity near p. For
smooth data one can take a fixed compact neighborhood of p with its truncated past inside the
same coordinate region and apply the estimate there at each order. Near Σ the reduced initial
solution gives the charts directly. Time reversal proves the past assertion. In the one-sided case
the common collar constructed below allows the same procedure. If only an open part of the initial
data has higher order, compact localization uses just that part whenever the causal past reaches
it exclusively.
For an isometry z from g to h the equation for transitions is
∂a ∂b z µ = Γcab (g)∂c z µ − Γµαβ (h)(z)∂a z α ∂b z β .

(8.3)

It first gives C 41 compatibility with the classical atlas by iteration. Locally composition by an
H m diffeomorphism for integer m ≥ 5 is bounded on H r , 0 ≤ r ≤ m. Use change of variables
at order zero, the chain rule and multiplication by H m−1 inductively at the integer orders, then
interpolate. Thus whenever both metrics and z are in H m , (8.3) increases the order of z to m + 1.
For noninteger j this process reaches H ⌊j⌋+1 . Composition at order j − 1 and the same equation
j
⊂ H r for r < j locally. The integer steps give
give the full gain. In the Besov case use B2,∞
j−1
. Both factors involving first derivatives of
z ∈ H ⌈j⌉ , enough to interpolate composition at B2,∞
j+1
z belong to this algebra, which gives z ∈ B2,∞ . At a face all these arguments use half-space
charts. Finite reflection extensions matching the jets through an arbitrarily prescribed finite order
commute with taking two derivatives up to changing the reflection coefficients. This gives the same
gain up to the face.
8.3.2

The largest common development

We finish the proof of Theorem 8.3. Local reduced solutions in a common product gauge agree
as germs along the data. On a locally finite precompact cover, working on slightly larger patches,
glue these germs on a short collar. Take zero shift and a sufficiently small smooth positive lapse
so that the causal speeds in product time are bounded by one in a complete auxiliary Riemannian
metric on Σ. This bound with slack can be imposed initially and retained in a thin collar. Use
a locally finite partition of unity with sufficiently small positive coefficients to choose w > 0 with
|dw| < 1/2 and |t| < w(x) inside the collar. A causal curve toward the data cannot exit through
these edges, and its bounded speed prevents escape to spatial infinity. Thus Σ is Cauchy. Germ

## PDF page 45

8 Changing the Cauchy surface and recovering regularity

45

uniqueness identifies such collars in any two developments, after narrowing them. In particular a
one-sided development can be joined to the opposite half collar. The common half-neighborhood
charts provide the required regularity across the seam, and Σ is again Cauchy. It therefore suffices
from now on to compare two-sided developments.
A marking-preserving local isometry between developments is injective. If two future points
have the same image, lift the same past timelike path from that image to Σ. Both lifts continue
to Σ, since otherwise the inextendible lift in the past direction would miss Σ. They meet there, so
uniqueness of lifting identifies the two points. The argument in the past is the same, and the two
sides map to the corresponding sides.
Within a development, an open neighborhood of Σ is a subdevelopment exactly when it contains
the causal past of each of its future points down to Σ, and the corresponding future of each of its past
points. Indeed first exit toward the data would violate the Cauchy property, and under the stated
condition every ambient causal continuation toward Σ stays in the neighborhood until it reaches
Σ. Thus intersections are subdevelopments, and identifications agree on intersections by germ
uniqueness and continuation along geodesic segments. The union of all common identifications
between two developments gives a largest one Φ : O → O′ . Its inverse is given by the reverse union.
These identifications compose wherever defined.
Hausdorffness. We prove that the graph of Φ is closed in the product of the two developments.
Suppose (p0 , q0 ) is a missing limit pair. Neither point lies in the common region. Reverse time
if needed so both are to the future. In this argument truncate all past sets at the initial surface.
Then
I − (p0 ) ⊂ O,
Φ(I − (p0 )) = I − (q0 ).
A strict predecessor precedes all sufficiently late points of a sequence giving the limit pair, so
belongs to O. Its image is a causal predecessor of q0 by closedness of the causal relation. Inserting
an intermediate point makes the precedence strict. Apply the same reasoning to Φ−1 .
Minimize a temporal function on the nonempty compact J − (p0 ) \ O to obtain p. All its causal
predecessors except p are in O. Approach p inside I − (p0 ). By compactness of the truncated J − (q0 )
the images have a subsequential limit q. Again (p, q) is a missing pair and Φ(I − (p)) = I − (q).
We first extend the identification as a local diffeomorphism. Choose small causally convex
neighborhoods of p, q inside convex normal neighborhoods. There is a ≪ p in the first with
Φa ≪ q in the second. Indeed choose a nearby strict predecessor on each side, pull the second
back, and take a common later strict predecessor of p. Causal convexity on both sides gives the
inclusions. Along the sequence giving (p, q) the short timelike geodesics from a stay in O by past
closure. Their images are the short geodesics from Φa, by causal convexity. Taking the limit gives
−1
dΦa exp−1
a (p) = expΦa (q).

Hence expΦa ◦dΦa ◦ exp−1
a is defined near p, takes p to q, and agrees with Φ there on O by geodesic
uniqueness.
To extend equality of the metrics beyond O we need the field equations. Pull the second metric
back by the local diffeomorphism just constructed. The two metrics g, h on a small box about p
have at least 37 continuous derivatives and agree on O. Choose a common temporal coordinate
with t(p) = 0. For small δ > 0 solve for coordinates y on h with the wave source of the identity
map on g, evaluated at y. Prescribe the identity and its first derivatives on t = −δ. Local existence
and the uniform bounds on these short intervals give a diffeomorphism close to the identity in C 1
on a fixed smaller spatial box through t = 0. On the initial part in O, the coordinate equation
gives zero second derivatives of y there. Thus the two metrics in the common gauge have equal
Cauchy data on that part.

## PDF page 46

8 Changing the Cauchy surface and recovering regularity

46

The g-past of p down to t = −δ is inside the box for small δ, and its cut on that slice lies wholly
inside O by minimality of p. With δ fixed this holds also for nearby endpoints by causal path
compactness. Uniqueness using the cones of g identifies the two metrics in the common gauge near
p. For points in O near p the whole backward region down to the slice belongs to O, so wave map
uniqueness gives y = id there and, by continuity, y(p) = p. Consequently composing the extended
diffeomorphism with y −1 on the source side extends the isometry across p.
Enlarge O by the truncated chronological past of a point slightly to the timelike future of p.
This past lies in O together with the new neighborhood. Indeed, otherwise a sequence in a fixed
larger compact truncated past would limit to a causal predecessor of p outside that union. The
enlarged region is a subdevelopment, and the extended local isometry is injective by the lifting
argument. This contradicts maximality of the common identification and proves closedness.
The universal development. Take one representative of each marked isometry class of twosided developments. They form a set, since each can be encoded in a countable atlas. Glue them
by the largest common identifications. The composition property makes each copy embed openly
and the closed graphs separate inequivalent points. The result is also second countable. Indeed fix
a frame at a base point and parametrize broken geodesics starting there by the successive initial
velocities in the parallel transported frame, taking unit parameter time on each segment. For each
finite number of segments the admissible parameters form an open subset of a Euclidean space,
and the endpoint map is continuous by local dependence for the geodesic equation. The images
cover by connectedness and local normal neighborhoods. Consequently the manifold is Lindelöf,
hence second countable by local second countability.
The common data separate the two time directions consistently in all copies. From a future
point follow an inextendible causal curve backward in a copy containing it. The portion up to first
exit must already meet Σ, by the Cauchy property there. The same holds with time reversed. This
proves the Cauchy property in the union, which is the desired M . Any two universal developments
identify by embeddings in both directions, since their composites fix the data and are therefore
the identity.
Restricting the initial surface. For p ∈ M write P (p) = (J − (p)∪J + (p))∩Σ. These nonempty
compact sets vary continuously in the local Hausdorff topology. Upper semicontinuity follows from
closedness of the causal relation and compactness of a larger truncated past or future. Off Σ the
strictly timelike related data points are dense in P (p). To see this, approach a data point on a
causal curve and follow a short timelike path to the slice instead. Openness of the timelike relation
then gives lower semicontinuity. On Σ upper semicontinuity suffices since P (p) = {p}.
Hence V = {p : P (p) ⊂ U } is open. Every causal path from a point of V toward Σ remains in V
until it reaches U , so V is a development of U . It embeds in the maximal development MU of the
restricted data. That embedding preserves P by past and future closure toward the data. Glue
MU to M along this embedding of V . A missing limit pair would have equal sets P by continuity,
viewing both as compact subsets of Σ. The point on the M side would therefore already belong to
V , an impossibility. Thus the gluing is Hausdorff and the preceding Cauchy argument works for
Σ in the union. Embed the union into M . On the original copy the embedding is the identity, so
injectivity leaves no additional points. This proves the formula for MU and completes the proof of
Theorem 8.3.
The universality proved here compares precisely those spacetimes in which the marked data
surface remains Cauchy. It places no uniqueness requirement on continuations across a Cauchy
horizon.

## PDF page 47

9 Vacuum data across a prescribed surface

9

47

Vacuum data across a prescribed surface

Suppose that on a spacelike slice the metric and second fundamental form extend through a sphere,
but solve the vacuum constraints only on one side. We want a vacuum extension that retains the
data on that entire side, including their jet at the sphere. We leave the outer edge of the extension
free. This freedom allows a particularly simple solution of the constraints, even in the presence of
Killing fields. Compare the support properties of the solution operators of Mao and Tao [38] and
Mao, Oh and Tao [37].
For the metric h and second fundamental form k, set
H ij = (det h)hij ,

K ij = k ij − hij trh k,

v = (H, K).

These variables determine h, k since det H = (det h)2 and hij K ij = −2 trh k. In a fixed spatial
coordinate system the constraints become
Φ(v) = Lv + N (v) = 0,

Lv = (∂i ∂j H ij , ∂j K ij ).

(9.1)

Indeed, multiply R(h) + (trh k)2 − |k|2h by − det h. Its second-order terms are
(det h)(hij hab − hia hjb )∂i ∂j hab ,
also the second-order terms of ∂i ∂j H ij . The momentum equation is ∇j K ij = 0. Thus N is
quadratic in (∂H, K) with smooth coefficients in positive definite H.
Take a closed C 1 surface in a coordinate domain in R3 and a C 1 defining function ρ with
nonzero gradient in a neighborhood of the surface. The side ρ < 0 is prescribed. Denote the collar
−ℓ < ρ < d by Dd . Keep ℓ > 0 fixed and small. Use a finite covering in which the levels of ρ are
Lipschitz graphs with a common chart radius and slope bound. In each chart choose an open cone
of unit directions on which e · ∇ρ ≥ c0 > 0. Include among the margins the cone apertures and
a positive Euclidean separation between ρ = 0 and ρ = −ℓ. These margins exist on a sufficiently
small fixed collar. Write ∥ · ∥j for the pair norm of H j (Dd ) × H j−1 (Dd ).
Lemma 9.1 (Correction on one side). Let j ≥ 20 be an integer. Assume ∥v∥j ≤ M and H ≥ λI
with λ > 0. Suppose Φ(v) = 0 on ρ < 0. There are d0 , η, C > 0 depending only on these bounds, j, ℓ
and the chart margins such that if 0 < d ≤ d0 and ∥Φ(v)∥H j−2 (Dd ) ≤ η, then there is a correction
z with
Φ(v + z) = 0,
z|ρ<0 = 0,
∥z∥j ≤ C∥Φ(v)∥H j−2 (Dd ) .
For fixed data on a neighborhood of the surface, shrinking d ensures the residual bound. The
corrected data through any depth b < d depend only on data through that depth. Higher regularity
s × B s−1 , s > j, 1 ≤ p, q ≤ ∞, persists on the same collar. This includes higher Sobolev
in Bp,q
p,q
regularity and gives smooth persistence. At fixed geometry the correction is smooth in the data and
their residual in the stated Sobolev spaces. In particular, for a variation v̇ supported in ρ ≥ 0,
∥ż∥4 ≤ C∥DΦ(v + z)v̇∥H 2 (Dd ) .
Proof. For a unit e let Ie a(x) =
a scalar a and a vector b is
(

∫∞
0

e ⊗ e Ie2 a,

(9.2)

a(x − se) ds. Since e · ∂Ie = 1, a formal right inverse of L on
)

e ⊗ Ie b + Ie b ⊗ e − e ⊗ e Ie2 div b .

In the second component the divergence of the last term cancels eIe div b. Average over directions
with a smooth probability density compactly supported in the chart cone. This gives regularity in
all spatial directions while using sources only at smaller depths.

## PDF page 48

9 Vacuum data across a prescribed surface

48

Here are the details of the localization. Use a smooth partition of unity throughout 0 ≤ ρ ≤ d0 ,
with supports in ρ > −ℓ a fixed distance inside the charts and away from ρ = −ℓ. Apply the
formula to each localized source, taking the divergence after localization. Cut off the kernels for
Ie , Ie2 at a radius r0 smaller than these distances, leaving them unchanged within half that radius.
For norm estimates extend the sources from Dd before localization. Lipschitz extension [48] has
uniform bounds here because the two boundary components stay apart and the graph margins are
uniform. At an evaluation point in Dd , every segment contributing to the localized integral lies
in the chart. Along it ρ decreases at speed at least c0 . Thus the extension beyond ρ = d is never
used. Sources zero on ρ < 0 contribute only for s ≤ d/c0 . Taking d0 < c0 r0 /2 eliminates every
term where a derivative hits the radial cutoff. After summation the resulting operator R satisfies
LR = 1 on such sources and preserves vanishing below any level.
The averaged kernels for Ie , Ie2 , including the angular tensor factors, are smooth off zero and
homogeneous near zero of degrees −2, −1. On a dyadic shell of radius r their Fourier multipliers
are bounded by CM rk (1 + r|ξ|)−M , k = 1, 2, respectively, by rescaling and integration by parts.
Each frequency derivative gains another factor r. Summing the shells gives symbols of orders
−1, −2. The divergence costs one derivative, so
∥R(a, b)∥l+2 ≤ Cl ∥(a, b)∥H l (Dd ) ,

l ≥ 0.

l , 1 ≤ p, q ≤ ∞, by the uniform L1 kernel bound after frequency
The same gains hold in Bp,q
localization and removal of the indicated orders.
For w = 0 on ρ < 0, one has ∥w∥i−1 ≤ Ci d∥w∥i at integer levels i ≥ 2. Integrate each derivative
of the lower norm from the zero side along a chart direction over length at most Cd, then use
Cauchy–Schwarz and integrate over the chart. Now solve

[

]

z = −R Φ(v) + N (v + z) − N (v) .

(9.3)

On a small fixed level-j ball supported in ρ ≥ 0, positivity persists. Since N uses at most one
derivative of H and none of K, Sobolev multiplication gives
∥R[N (v + z1 ) − N (v + z2 )]∥j ≤ C∥z1 − z2 ∥j−1 ≤ C ′ d∥z1 − z2 ∥j .
Take d0 small enough that the Lipschitz constant is at most 1/2. Choose η so that the image of
zero has at most half the radius of the ball. This proves existence and the bound. For fixed data
the integral of each squared residual derivative over 0 < ρ < d tends to zero by absolute continuity.
Iteration from zero proves the depth assertion. In (9.3), the term with N gains one level over the
input regularity of z. Substitution thus recovers any higher level of the data. Suppose additionally
s × B s−1 , s > j. The correction is already at Besov pair order four by Sobolev
that v belongs to Bp,q
p,q
embedding on the bounded collar. From each order t ≥ 4 below s, the product and composition
estimates at positive order with bounded factors give order min(s, t + 1) by the fixed point identity.
This argument applies also for q = ∞. The fixed point depends smoothly on v and an independent
supported source replacing Φ(v). Returning to the actual residual gives
[

]

ż = −R DΦ(v + z)v̇ + DN (v + z)ż .
At level four the last term costs at most C∥ż∥3 . Decreasing d0 once more gives (9.2).
In particular, if a supported variation satisfies the linearized constraints at the corrected datum,
then ż = 0. Along this variation the correction changes only at second order, even if the original
data had a nonzero residual.

## PDF page 49

10 Regular reference spacetimes and compact perturbations

10

49

Regular reference spacetimes and compact perturbations

A stationary end allows us to bend the initial hypersurface through null infinity. The remaining
evolution takes place on a compact set. Toward the past the entire null boundary, including its
vertex, must survive a perturbation. Toward the future it is the intersection of two null hypersurfaces that must survive. We first specify the geometry, then prove the stability statement. The
conformal wave equations used in the proof also govern the evolution from incoming news.

10.1

The stationary end and the null faces

Time in the definition below points away from the initial hypersurface. We call this the outward
orientation. On a past region it reverses physical time. We specify both fundamental forms with
the physical future unit normal, reversing the second form when evolving in outward time toward
the past.
Let T be outward Schwarzschild time, r area radius, q the unit round metric, m > 0 and
Am = 1 − 2m/r. Put
r∗ (r) = r + 2m log(r − 2m),

U = T − r∗ (r),

w = 1/r.

A fixed unit of length is understood in the logarithm. At ordinary points of null infinity use
w2 ĝ = −w2 Am dU 2 + 2 dU dw + q.

(10.1)

The formula gives a conformal vacuum continuation through w = 0. Its difference from the
conformally flat expression at m = 0 is 2mw3 dU 2 , so the Weyl tensor divided by w is regular
there.
For the spatial point itself put t = T − 2m log(r − 2m). Then ĝ = −dt2 + dr2 + r2 q + (2m/r)(dt −
dr)2 . Invert the flat part by putting
(τ, ρ) =

(t, r)
,
r2 − t2

Ω = ρ2 − τ 2 ,

U =−

1
.
ρ+τ

(10.2)

In (τ, ρθ) coordinates, Ω2 ĝ is Minkowski plus
2m

(ρ − τ )3
(dρ + dτ )2 .
ρ(ρ + τ )

Between the static slice and null infinity this term is O(ρ) in Cartesian components. The metric
has a continuous Lorentzian limit at i0 = (0, 0). The static slice is a C 1 graph there, with
τ = O(ρ2 | log ρ|) and slope O(ρ| log ρ|). The flat coordinates (t, r) also give an Einstein cylinder
chart with the same smooth structure at i0 . Indeed the deviations of arctan(t ± r) from their
limiting values are ∓ arctan(ρ ∓ τ ). Their sum is even and their difference odd in ρ, giving a
regular Cartesian change of coordinates.
Definition 10.1 (Regular past and future regions). A regular leg of order k consists of a vacuum
spacetime, its initial spacelike hypersurface and a compact completion with the following properties.
Regularity of order k means C k up to the faces in ambient charts, with extensions in corner charts.
Use coordinate changes with one spare derivative for metrics. A smooth leg has these properties
in smooth charts.
1. The initial hypersurface has one end. A neighborhood of i0 , from this end to null infinity and
through it, is the stationary end just described. The initial end is T = 0 with isotropic radius
s0 , where r = s0 (1 + m/(2s0 ))2 . The alternative rest radius r − m = s0 + m2 /(4s0 ) gives a
smooth equivalent marking off i0 . At i0 only the regularity of the stationary model is required.

## PDF page 50

10 Regular reference spacetimes and compact perturbations

50

2. Away from i0 the metric has the form ĝ = Ω−2 g, with g regular Lorentzian and Ω > 0 on
the physical interior. Positive regular changes of representative are allowed. The conformal
vacuum fields extend regularly as a solution through null infinity, including its final corner
or vertex. At the future corner this includes one vacuum neighborhood of the entire meeting
sphere. In particular the divided Weyl tensor is regular there. Ordinary null infinity has Ω = 0
and dΩ ̸= 0.
3. The compactification has the following faces, with no others. Every null face is an outflow in
the outward orientation. Away from endpoints these faces are cylinders with spherical sections.
Their generators run between the indicated ends.
• On a past leg the initial surface A is diffeomorphic to R3 . Null infinity I − runs from i0
to a Morse zero i− of Ω. The full local null cone on the physical side of the vertex and its
interior are present.
• On a future leg the initial surface F is diffeomorphic to S2 × [0, ∞). A null face C runs
from ∂F to a spherical cut of I + . Null infinity runs from i0 to that cut.
The corners are transverse. Except at i0 and at the vertex the compactification is a manifold
with corners.
4. There is a bounded temporal function, regular up to the faces and at the vertex, and regular
in the chart (10.2) with differential still timelike for the limiting metric at i0 . No values on
the faces are prescribed.
An outflow means that outward timelike curves cross the face from inside to outside. A buffered
leg has vacuum neighborhoods in the preceding conventions, including across C. A one-sided
neighborhood at the physical initial surface suffices if it contains an initial margin past ∂F in the
future case.
In particular, C is specified geometrically. The definition makes no assertion about its being a
Cauchy horizon in a larger spacetime.
The temporal condition is equivalent in the mass-corrected Schwarzschild cylinder coordinates
described in Remark 10.4.
Theorem 10.2 (Persistence under compact changes of the data). Fix a buffered regular leg of
order 7000 and a compact subset of its initial surface, enlarged to include a margin through ∂F in
the future case. Vacuum data equal to the reference off that subset and sufficiently close in C 6500
on it admit a buffered regular leg of order 6000 with the same stationary end. The buffer can be
smaller. On compact sets off i0 the conformal fields and faces can be taken arbitrarily close in
order 6000. For smooth reference and smooth data the resulting leg is smooth.
The orders separate the estimates for coordinates, Cauchy data and conformal evolution. We
give the reduction first to specify which data have to be close and why the equations remain valid
up to and through a moving zero of the scale.

10.2

Conformal equations in wave gauge

We use Friedrich’s conformal equations [19, 18] and the wave reduction of Paetz [42, Sections 2–3].
Write P for the Schouten tensor and W for the Weyl tensor of g divided by Ω, with all slots
covariant. Use the convention [∇a , ∇b ]Vc = Rabci V i on covectors and put
(g ∧ P )abci = gac Pbi − gai Pbc − gbc Pai + gbi Pac .

## PDF page 51

10 Regular reference spacetimes and compact perturbations

51

Use d for covariant exterior differentiation in the first skew block and δ for the divergence with
positive sign in that block. The block has length one for P and two for curvature. For a scale Ω
and a scalar s the equations are
∇2 Ω = −ΩP + sg,
R = g ∧ P + ΩW,

ds = −P (·, ∇Ω),

|dΩ|2g = 2sΩ,

(dP )abc = −Wabci ∇i Ω,

δW = 0.

(10.3)
(10.4)

For physical vacuum, the Schouten transformation law gives the first and third identities of (10.3)
where Ω ̸= 0, with s = (□Ω + Ω tr P )/4. Differentiate the third there to obtain the second.
Commuting derivatives in the first and using contracted Bianchi gives (10.4). Thus vacuum on
the dense nonzero set of the scale and regularity of the fields imply the equations across its zeros.
Conversely the equations with P symmetric and W of Weyl type give physical vacuum wherever
Ω ̸= 0.
To fix the gauge, prescribe a background connection ¯
∇, a vector field Z and a scalar 6j. Set
V = dΩ and
H µ = g ab (Γ − Γ̄)µab − Z µ ,
M = g ∧ P + ΩW.
The desired gauge is H = 0 and Scal(g) = 6j. Use the curvature action R defined by (dδ + δd)U =
□U + R(R)U on bundle-valued forms. A subscript M on a commutator replaces R by M in its
algebraic curvature expression.
Lemma 10.3 (Conformal wave system). With compatible data, the conformal equations in this
gauge are equivalent on the domain of dependence to
Ricab −∇(a Hb) = 2Pab + jgab ,
□Ω = 4s − Ωj,
□s = −dj · V + ΩP ab Pab − sj,

(10.5)

r

□ W = −R(M )W,
□r Pbc = ∇b ∇c j + [∇a , ∇b ]M Pac + ΩWabci P ai .
On each covariant slot i, □r replaces the action of Rici k − ∇i H k in □ by that of 2Pi k + jδik .
Thus (10.5) has diagonal wave principal part, with at most one derivative of Z and two of j on the
right. For spacelike data, compatibility means vanishing initial values and normal derivatives of the
algebraic errors (tr P − j and the non-Weyl part of W ) and of H and the errors in (10.6), together
with |dΩ|2 − 2sΩ = 0 initially. Higher normal derivatives here are evaluated by the wave system.
Data from conformal solution germs in gauge are compatible. For a characteristic problem it suffices
that the formal jets solve the conformal equations in gauge, are realized by the wave solution and
lie on a characteristic surface for which the homogeneous wave problem has uniqueness.
Proof. In a covariant wave operator the second metric derivatives on slot i occur in −g ab ∂a Γkbi .
Their coefficients are exactly those in Rici k − ∇i H k . By the first equation of (10.5), the slot
correction in □r equals ∇[i Hl] g lk . Thus it is skew and commutes with natural projections and
contractions when summed over slots.
The scalar equations follow by tracing the Hessian and taking the divergence of ds. In the latter
calculation δP = dj follows by contracting the Cotton equation. Taking the divergence of the
Cotton equation gives the P equation after substitution of the Hessian. In four dimensions the
two Hodge duals of a Weyl tensor in its skew pairs agree. Consequently dW is algebraic in δW by
duality, giving the W equation. This proves the reduction on solutions.

## PDF page 52

10 Regular reference spacetimes and compact perturbations

52

Algebraic constraints. Two facts about curvature action are useful. For M = g ∧ P + ΩW ,
the tensor R(M )W has Weyl type, and
(δ 2 W )ij = 21 [∇b , ∇a ]Wabij
vanishes when the commutator uses curvature M . To verify these polynomial identities it suffices,
by complexification, to consider real Euclidean tensors. View two-forms as the sum of the two
three-dimensional eigenspaces of the Hodge star. Oriented orthogonal changes of frame act by
independent rotations on these spaces. The Weyl tensors are symmetric trace-free matrices on
each of the two diagonal blocks, zero off the diagonal.
Take the self-dual part W + as input, keeping the full W in M . The curvature action commutes
with both Hodge stars, since the Hodge Laplacian commutes with the first star and the second
star is parallel on the value bundle. One can check this at a point by realizing M as the curvature
there. The first output is therefore in the self-dual diagonal block, and the output of δ 2 in the
self-dual value space. Rotations on the other summand act trivially on both outputs and the input.
Averaging M over those rotations, by linearity, leaves its scalar part and Ω times the input matrix.
Diagonalize the latter. Paired sign reversals of the eigenvectors fix the input and force the matrix
output to be diagonal and the vector output zero. The matrix has trace zero. Indeed on a local
self-dual Weyl field the double trace of dδW vanishes by trace-freeness. For δdW , conjugate by the
first star and transfer the outer star across the double trace to the self-dual value slots. The rough
wave operator also preserves the traces. This proves both assertions, with the same argument on
the other summand.
Solve on symmetric P and on double two-forms, using the Weyl projection of W in the algebraic
sources. The W forcing then has Weyl type. The commutator in the P equation has zero contracted
trace and is symmetric, since Ric(M ) commutes with P . The trace of the forcing is □j. By the
skew slot correction, the non-Weyl projection and the error tr P − j therefore satisfy homogeneous
wave equations with zero data.
Differential constraints. With the algebraic constraints established, put
K = ∇H,

E = R − M,

T = ∇V + ΩP − sg,

S = ds + P (·, V ♯ ),

(10.6)

Cabc = (dP )abc + Wabci V i , B = δW.
Write Oi for terms linear in H, K, E, T, S, C, B and their derivatives through order i, with coefficients given by the solution and its derivatives. We show that the wave operator of each error
is O1 . It is important that the two curvature errors introduce no second derivatives of the other
errors.
Contracted Bianchi in the metric equation gives □H = O0 since δP − dj is a contraction of
C. Commuting gives □K = O1 . With ∆ = dδ + δd the preceding algebra yields ∆W = O0 and
δ 2 W = O0 , by R = M + E. Hence
∆B = δ∆W − δ 2 dW + dδ 2 W = O1 .
Here δ 2 is algebraic and dW uses only B.
In dT the terms from dP and ds cancel the curvature action of M on V modulo O0 . Thus
dT = O0 . The Ω equation gives tr T = 0, so δT = O0 by contraction. The s equation gives
δS = O0 . In dS the W term vanishes by skew symmetry in the slots paired with V , and the
Hessian term vanishes modulo T since P commutes with sg − ΩP . Therefore □T, □S = O1 .

## PDF page 53

10 Regular reference spacetimes and compact perturbations

53

For dC use (d2 P )abci = cyc Rabij Pc j . The g ∧ P part vanishes cyclically. The ΩW part cancels
the differentiation of V modulo T , by algebraic Bianchi on W . The only differentiated Weyl term
uses dW , so dC = O0 . By the P equation, δC = −d(δP − dj) + O0 . The inner covector is a
bundle-valued zero-form. A second d therefore acts by curvature, giving □C = O1 .
Finally dM = O0 . In fact
∑

∇a Mbcai = (dP )bci + gci (δP )b − gbi (δP )c + V a Wbcai + O0
(

)

= d(2P + jg) bci + O0 .
Thus the contraction of dM between its two skew blocks is O0 . Contraction on double forms of
degrees (3, 2) is injective in dimension four. To see this, write an element of its kernel as ϵabcd U d ij .
The contraction forces Udij to be symmetric in d, i and it is skew in i, j, hence zero. Bianchi now
gives dE = O0 . The same contracted identity expresses δE, modulo O0 , as the curl in the other
pair of sym ∇H. In dδE the two curls annihilate the principal part of a symmetric gradient, since
ξ ∧1 ξ ∧2 sym(ξ ⊗ H) = 0 with wedges in the two blocks. Commutators leave curvature times K
and differentiated curvature times H. Hence □E = O1 .
For data from solution germs the errors and their first derivatives vanish initially, by the reduced
equations and their differentiated identities. Wave uniqueness gives zero errors. The remaining
scalar |dΩ|2 −2sΩ now has zero derivative and vanishes by its initial value. The same homogeneous
system proves the characteristic assertion.

10.3

Bending the slice and moving the faces

Proof of Theorem 10.2. The bent slice. In the stationary end, use the graph in T of a smooth
maximum of
0,
r∗ (r) + a/r − B,
where a > 0 is small and B large. Take the rounding supported where the two arguments differ
by less than one, with its gradient a convex combination of their gradients. The rising part has
U = −B + O(1), lies entirely in the stationary patch, and crosses w = 0 on U = −B. Its
spacelikeness follows from (10.1), since d(U − aw) has square −2a + a2 w2 Am . The rounding is
spacelike by stationarity and convexity of the temporal cone. Fix B so that the bend starts strictly
beyond the compact support allowed in the theorem.
Call the remaining closed region K and its initial surface D. Both are compact. The surface
D is a ball or a spherical annulus. Take a temporal function λ on K equal to zero on D. Indeed
a defining function increasing into K is temporal near D. Shift the given temporal function to be
larger there, then interpolate from the defining function to the shifted one by a cutoff increasing in
the defining function. The differentiated cutoff adds a nonnegative multiple of a temporal covector.
Extend the function and the metric to a neighborhood of K with λ still temporal.
Domain of dependence. Every backward causal path from K, continued in this neighborhood,
stays in K until it meets D. To check the claim at two intersecting null faces, take their defining
functions di ≥ 0 toward the inside as part of a corner chart. With parameter −λ the negative
parts obey
∑
d
d−
d−
almost everywhere.
i ≤C
j
d(−λ)
j
Indeed, when di < 0, reset all negative depths to zero in the chart. The displacement and the
Hausdorff distance between the sets of normalized backward causal velocities at the two points
∑
are bounded by C j d−
j . At the new point all such velocities have nonnegative action on di by

## PDF page 54

10 Regular reference spacetimes and compact perturbations

54

outflow. Gronwall gives the claim, also for a single face. At the vertex use the local cone in a
convex normal neighborhood. The normalized velocities are uniformly bounded on compact sets.
Thus a backward path that is inextendible before reaching D would have a limit point at which it
could continue, a contradiction.
Flow along the normalized timelike normals to the level sets of λ. Each orbit from K reaches
D. By openness of the flow domain and compactness this gives product coordinates on a relative
neighborhood of K in λ ≥ 0. Enlarge D across its boundary and cap the spheres with balls,
using S3 as the closed spatial manifold. Extend the reference metric to a finite product slab by
extending lapse, shift and spatial metric with positive lapse and positive definite spatial metric.
For any given neighborhood of K and enlargement of D, backward cones from a small enough
neighborhood of K stay in the given neighborhood and meet the enlargement, also for all sufficiently
close metrics. Otherwise normalized paths have a uniform limit along a subsequence by the speed
bound. Closedness and convexity of the cones make the limit causal, contradicting the preceding
assertion.
Preparing the data. Use a conformal representative on the neighborhood of K, joining the
local scales by a partition of unity and transforming the other fields accordingly. Take its metric
as wave-map background, Z = 0, and its scalar curvature R∗ as prescribed curvature. On the
compact physical part of D, solve locally in physical wave gauge relative to the reference. Choose
the reference lapse and shift initially and fix their normal derivatives by the gauge. The vacuum
constraints give the physical solution, which agrees with the reference germ where both forms are
unchanged on an open set. See Section 8 and [7].
On this physical germ solve for the new scale and the map ϕ into the background by
−6□ĝ Ω = Ω3 R∗ ◦ ϕ,

trΩ2 ĝ ∇dϕ = 0,

using the target Levi-Civita connection in the second equation. Give Ω, ϕ the reference coordinate
values and time derivatives on the initial surface. The equations are a local wave system since Ω
stays positive here. The map remains a local diffeomorphism. In target coordinates these equations
impose the required scalar curvature and wave gauge. On the overlap with the unchanged part the
germs agree by local uniqueness. Use the reference germ itself along and through the stationary
bend. The result is compatible conformal wave data on an enlargement of D with differences small
through order 6300.
For clarity, the order reserve here is ample even using ordinary integer Sobolev estimates. On
compact coordinate patches C 6500 data give small differences for the physical wave problem at
level 6490. Embedding, the equations for time derivatives, and the same local estimate for the
scale and map give differences small in C 6450 for the transformed metric and scale. The conformal
data use at most three further derivatives on patches where Ω > 0. The regularity of the reference
suffices also for the prescribed curvature differentiated twice. No division estimate near Ω = 0 is
needed to prepare the perturbed data.
Solving on a fixed slab. Extend the remaining reference fields and gauge sources to the product
slab. On it add to (10.5) a fixed source equal to the residual of the extended reference. Extend the
data differences from the enlargement of D, retaining agreement on a slightly smaller enlargement.
The standard finite-time quasilinear estimate about a regular solution, by finitely many local steps
on the compact slab, gives a solution as close as desired through order 6200 [29, 58]. One can use
Sobolev level 6250 before embedding. The fixed source vanishes on a neighborhood of K where
the reference is a vacuum solution. By the domain-of-dependence property for nearby metrics and
Lemma 10.3, the result solves the conformal equations in a smaller neighborhood of K.

## PDF page 55

10 Regular reference spacetimes and compact perturbations

55

If the buffer along the lateral face was given only by local solution germs, the same construction
produces a common vacuum neighborhood. Here are details of this refinement. First retain the
specified initial vacuum margin, using its local development, and an open stationary neighborhood
of the bend on both sides of the zero of the scale. Extend the fields elsewhere by a partition of
unity in a common gauge background. On K the residual and its derivatives through order 6600
vanish. In the added source cut the residual off to zero within distance δ of K, leaving it unchanged
beyond 3δ. Smooth cutoffs with order-p bounds Cp δ −p follow by smoothing a distance cutoff at
scale δ/4 in charts. Taylor’s formula gives a change tending to zero in C 6300 . Solve first with
unchanged initial data. In the difference equation take the reference principal part. The difference
of the principal coefficients times the Hessian of the new solution is a zeroth-order term in the
difference. The forcing vanishes on K, so uniqueness in the reference cones gives equality there.
Local Cauchy uniqueness gives equality on both sides of the scale zero near the stationary bend.
By equality on K the new metric has the same outflows. Its backward cones from K therefore
stay in K until D. For fixed sufficiently small δ, the neighborhood assertion for these cones and
subsidiary uniqueness now give a vacuum neighborhood. Use this solution as comparison for the
data perturbation, keeping the modified source fixed. With smooth inputs all extensions and
solutions in this procedure may be taken smooth.
Recovering the boundary. Simple zeros persist by the implicit function theorem. At a vertex,
the nearby scale has a nearby Morse critical point. At the reference point s ̸= 0 by nondegeneracy
of the Hessian. Thus the nearby critical value is exactly zero by (10.3). On an affinely parametrized
geodesic from this point,
Ω′′ + P (γ̇, γ̇)Ω = s g(γ̇, γ̇),

Ω(0) = Ω′ (0) = 0.

At unit time in the normal chart this makes Ω the Lorentz square of the initial velocity times a
regular factor with value s/2 at the origin. The complete local cone and the sign in its interior are
preserved.
On the remaining compact portions between cuts, the null generators persist by transverse flow
between the cuts. In the future case propagate the chosen null normals of ∂F past the reference
meeting cut. On a compact parameter cylinder their map stays an embedding by C 1 closeness.
The first intersection with the moved scale-zero face is a nearby transverse cut, still met by all its
generators. Compact subsets separated from the reference zeros retain the sign of the scale. Thus
the faces bound a region of the same type. To identify the regions, first use normal coordinates
at the vertex and pairs of defining functions at corners. Continue along face interiors by normal
graphs, then taper the small coordinate changes in the interior. At least 6000 derivatives remain
after the geodesic flows, passage to these graphs and pullback of fields. The original temporal
function stays temporal on the moved region. The germ at the bend was unchanged, so the
removed stationary wedge reattaches across null infinity as well as on the physical side. This gives
the asserted buffer and finishes the proof.
Remark 10.4 (Cylinder coordinates at the spatial point). For the temporal condition one may also
use the cylinder obtained from the mass-corrected variables
r − T + 2m log r = p− + 4m log(p− /2),

r + T + 2m log r = p+ + 4m log(p+ /2).

We check the condition because this change need only be C 1 at i0 . Write a = 1/p− , b = 1/p+ =
al, with 0 ≤ l ≤ 1 in the wedge. The distance to the pole and the time in this cylinder are
arctan a + arctan b and arctan a − arctan b. For H0 = br, addition gives
2H0 + 4mb log(2H0 ) = 1 + l + 4mb log(1/(2a)).

## PDF page 56

10 Regular reference spacetimes and compact perturbations

56

Hence H0 is smooth in a, l, a log a with leading value (1 + l)/2, uniformly for bounded l ≥ 0. In
particular
r + t = 1/b − 4m log(2H0 ) − 2m log(1 − 2mb/H0 ),
so there is no log b singularity at l = 0. Substitution in (10.2) gives
ρ+τ =

1
= a(1 + O(a| log a|)),
r−t

ρ−τ =

1
= b(1 + O(a| log a|)),
r+t

with factors smooth in the same variables. Differentiation in a, b gives Jacobian errors O(a| log a|),
since ∂b l = 1/a and the derivatives of the factors in l are O(a| log a|). The radial ratio tends to
1/2 as well.
Jacobian is half the identity. The ratio of the cylinder
√ Thus the limiting Cartesian
2
2
2
2
scale 2ab/ (1 + a )(1 + b ) to ρ − τ has a finite positive limit. A temporal function transferred
between the charts retains a strict timelike margin. To make it regular in the target chart put its
affine Taylor polynomial near the point, interpolating on an annulus of radius ϵ by a cutoff with
gradient O(ϵ−1 ). The error in its values is o(ϵ) there, so the gradient changes by o(1).

10.4

An example with both reference regions

The two reference regions can belong to a single nonflat vacuum spacetime. In the following
example the future cut has a particularly simple meaning. It delimits the part of null infinity
determined by an exterior initial surface. The development of the full initial surface continues
past that cut.
Choose a nonzero smooth, compactly supported symmetric transverse traceless two-tensor p on
Euclidean R3 . By Corvino’s construction [16, Theorem 2 and Proposition 6.1], there are smooth
scalar-flat metrics hϵ = δ + ϵp + o(ϵ) on compact sets, exactly Schwarzschild outside a ball of fixed
radius. Take the second fundamental form to be zero. The first variation of the Ricci tensor is
− 12 ∆p, which cannot vanish identically by compact support. Thus for small nonzero ϵ the metric
is nonflat and its mass mϵ is positive by positive mass rigidity [51]. The mass tends to zero and the
centers stay bounded by the construction in [16, pp. 612–613]. Thus one can center the coordinates
at the Schwarzschild end and still use a single radius for the ball.
Here is how the hyperboloidal construction of Chruściel and Delay [13, Section 3], [14, Section 8.8] gives the particular past region of Definition 10.1. Orient Schwarzschild time T toward the physical past. Outside a second fixed ball, bend the initial plane until it is the graph
T = r∗ + a/r − B near I − , where r is area radius, r∗ its tortoise coordinate, a > 0 is small and B is
large. The rounding described in the proof of Theorem 10.2 stays in the domain of dependence of
the exact end. The bent surface is a compact ball in the conformal geometry and extends a little
through its boundary. Near that boundary identify the bent surfaces and their neighborhoods
in the coordinates (U, w) of (10.1), with w the conformal scale for both metrics. Interpolate to
the original coordinates in a compact overlap. On the extended bend the conformal fields then
converge smoothly to those for m = 0 by (10.1). On the unbent compact part the data are small
perturbations of the flat data through any prescribed finite order.
Friedrich’s hyperboloidal stability argument [18] now applies in reversed time. To see the margin
in Definition 10.1, use the compact evolution in the proof of Theorem 10.2 with the Minkowski
cone as comparison. The mass varies here. On the extended bend take the actual Schwarzschild
conformal metric as wave-map background and its scalar curvature as gauge source. The stationary
germ satisfies this gauge across w = 0. Interpolate both to the flat comparison on the unbent part,
where the conformal scale is positive. These changes are small on the compact evolution domain,
and the initial jets on the enlarged ball are constrained across its edge. Thus the conformal solution
persists through the cone and its vertex. The Morse zero at i− persists by (10.3). Smoothness

## PDF page 57

11 Optical coordinates and a regular characteristic system

57

follows by propagation on the same domain. Local uniqueness lets us adjoin the stationary piece
cut off by the bend. The Einstein cylinder time is temporal in the stationary chart near i0 and
in the flat comparison. On a compact overlap both times converge in C 1 to the same function.
Interpolating with a fixed smooth cutoff therefore preserves temporality for small mass.
In the physical future take the exterior of a large round sphere on the original slice. Its outgoing
radial null hypersurface lies in the stationary region with a margin. In the coordinates of (10.1),
now oriented toward the physical future, it has constant U and meets w = 0 transversely. This
supplies the second reference region.

11

Optical coordinates and a regular characteristic system

In the preceding Cauchy argument the scale was an unknown. Near a null boundary it is convenient
to make the scale itself an optical coordinate. The price is an extra copy of each of three Weyl
components. It lets us pair the angular derivatives in the Bianchi equations even when different
pairs will carry different weights. We give the system and explain where one can identify its copies.
For the characteristic problem for the conformal equations see also [22].

11.1

Null geometry

For this system write h = y 2 ĝ for the conformal metric, S for its Schouten tensor and d for its
Weyl tensor divided by y. Take y > 0 optical, with N = gradh y future directed. By (10.3) the
scalar s vanishes, so that
∇2 y = −yS,

S(N, ·) = 0,

R = h ∧ S + yd.

The Cotton equation in (10.4), together with (∇a S)N b = ySap Sb p , gives
(∇N S)ab = dN aN b + ySap Sb p .

(11.1)

Here all derivatives and contractions use h.
Choose a second optical coordinate u, increasing to the future, and angular labels transported
along the outgoing generators of u = const. With section metric σ, angular shift b and lapse f > 0
we have
h = 2f du dy + σAB (dθA − bA du)(dθB − bB du),
(11.2)
L = −∂y ,
N = f −1 (∂u + b),
h(L, N ) = −1.
Call the tangent plane of a section the screen and write Π for orthogonal projection onto it. Map
the pulled-back tangent bundle of the unit round sphere isometrically to the screen by E and
denote the images of a local oriented orthonormal frame by eA . The bundle map E encodes σ,
avoiding the choice of a single frame on the whole sphere. Transport E parallel along L for the
projected connection. Use the round connection, pulled back by θ, for derivatives of components in
this bundle. Write ω for the skew difference between the screen and round connections, so ωL = 0
and ωscr = (ω(eA ))A .
In this notation F = log f and P, Q are screen vectors. Using N = ∇y, −f −1 L = ∇u and
metric compatibility gives
∇L L = kL,

∇N N = 0,

∇N L = P,

∇L N = Q − kN,

∇A L = χAB eB + QA L,

∇A N = µAB eB − QA N,

eA F = PA + QA ,

LF = k.

(11.3)

## PDF page 58

11 Optical coordinates and a regular characteristic system

58

Here ∇A = ∇eA and both χ, µ are symmetric. The Hessian of y gives
k = −ySLL ,

QA = −ySLA ,

µAB = −ySAB .

In particular the right side of (11.1) is algebraic also after conversion to component derivatives.

11.2

Transport and the four Bianchi pairs

Lemma 11.1 (Double null system). Use the components of S in L, eA , the fields
G = (E, F, b, χ, P, ωN , ωscr )
and four independent pairs (di , di+1 ), 0 ≤ i ≤ 3, where di is a complex Weyl component of boost
weight 2 − i. They admit a first-order symmetric hyperbolic evolution regular through y = 0 as
long as E is invertible and f > 0. The pure transport directions are N for S and L for G. The
flux forms are positive on spacelike cuts with future-increasing conormal, and nonnegative on the
corresponding null faces.
Proof. The Lie brackets [L, N ] = Q − P − kN and [L, eA ] = −χAB eB give the angular equations.
Project R(L, X)L to the screen for X = eA , N to eliminate the differentiated inaffinity (Xk)L.
This yields
LF = k,
Lb = f (QA − P A )eA ,
LEA = −χAB eB ,
LχAB = kχAB − (χ2 )AB − ydLALB − SLL δAB ,

(11.4)

LP = ΠR(L, N )L + χ(Q − P ).
In the E equation the entries are angular coordinate components. The derivative of P uses the
round connection on frame components. Here and below substitute h ∧ S + yd for R. On a screen
vector v, the curvature of the projected connection in directions L, X is
ΠR(L, X)v − Π∇L (1 − Π)∇X v + Π∇X (1 − Π)∇L v.
In the last two terms the outer projections leave only products of off-diagonal connection blocks.
Since the round curvature vanishes in these directions and ωL = 0, this formula equals the round
derivative of ωX along L minus ω[L,X] , acting on v. This specifies both remaining G equations
with algebraic right sides.
√
Set m = (e1 + ie2 )/ 2 and represent the frame by pairs of indices AA′ taking the values 0, 1 in
(

)

L m
.
m̄ N

Here the letters A, B, . . . temporarily denote binary indices. In this basis hAA′ BB ′ = −ϵAB ϵA′ B ′
with ϵ01 = 1. The components of the divided Weyl tensor d in the four slots AA′ , BB ′ , CC ′ , DD′
have the form
ψABCD ϵA′ B ′ ϵC ′ D′ + ϵAB ϵCD ψ̄A′ B ′ C ′ D′ ,

ψABCD = ψ(ABCD) .

Indeed these arrays have the Weyl symmetries, are trace-free, and the two terms are distinguished
by projection onto the two duality types in the last pair. The five complex entries account for all
ten real components. Let di have i unprimed ones in ψ. This definition gives the stated weights
under (L, N ) ↦→ (aL, a−1 N ).

## PDF page 59

11 Optical coordinates and a regular characteristic system

59

Project ∇a dabcz = 0 onto the first duality type. Contracting the first binary index equates the
covariant derivative in direction 1A′ of ψ0BCD to that in direction 0A′ of ψ1BCD . Taking the two
values of A′ and passing to round component derivatives gives
N di = mdi+1 + Ai ,

Ldi+1 = m̄di + Bi ,

0 ≤ i ≤ 3.

(11.5)

The algebraic terms are precisely the frame corrections in this covariant prescription. Their possible
factors multiplying each indicated component are
Ai
Bi

di−1
di
di+1
di+2
−
ωN , µ P, Q, ωscr
χ
µ
Q, ωscr
k, χ
−

(11.6)

A dash means absent. Omit indices outside [0, 4]. Indeed screen rotations preserve each component
line. Apart from rotations, an N derivative introduces P with weight one lower. An L derivative
introduces k at the same weight and Q one higher. A screen derivative introduces Q at the same
weight, χ one lower and µ one higher. These rules follow by acting in each slot using (11.3).
Applied also to the angular principal terms they give (11.6).
Use a separate copy of the shared component in each adjacent pair. In algebraic terms either
copy can be chosen, with the choice fixed in each application. Off the set of geometric solutions
we symmetrize the symmetric tensor outputs and retain the indicated algebraic dependencies. For
a real conormal ξ the Hermitian block of (11.5) is
(

)

ξ(N ) −ξ(m)
,
−ξ(m̄) ξ(L)

det = − 21 h−1 (ξ, ξ).

The two diagonal entries are also the pure transport symbols. This proves positivity and the null
flux assertion. No negative power of y occurs in the equations.

11.3

Agreement with the physical fields

Lemma 11.2 (Local physical propagation). In y > 0 let a classical solution of the double null
system agree on one side of a spacelike cut, up to the cut, with the fields of a physical vacuum
metric. Then it does so locally across the cut in either direction. This includes agreement of
the copies in adjacent pairs. It suffices to have C 40 fields and cuts with a spare derivative. The
conclusion holds after an invertible smooth change of unknowns on y > 0.
Proof. Develop the induced vacuum data locally across the cut. Only the local wave-coordinate
argument of Section 8.3.1 is needed. Use common initial lapse and shift, with the gauge fixing their
time derivatives. Solve for wave coordinates on the given side with the same coordinate traces and
normal derivatives. The reduced vacuum problems then have identical data. Ordinary uniqueness
at Sobolev level 20 identifies the new germ on that side and leaves enough derivatives for a classical
solution of the frame equations. Solve the two eikonal equations from the cut with the same traces
and choices of roots, and transport the angles and the screen frame from the cut. The fields of the
resulting physical metric solve the symmetric system and by one-sided continuity agree in every
entry on the cut. Local uniqueness for this system gives equality on its other side as well.
On a neighborhood with uniform positivity, the usual integer Sobolev estimates for symmetric
hyperbolic systems apply to (11.1), (11.4) and (11.5), including the screen connection equations
[29, 58]. On a bounded time interval about a regular solution, commuting spatial derivatives and
estimating differences uses one spare reference derivative. Iteration gives persistence for small

## PDF page 60

12 The reference geometry from the initial slice to null infinity

60

perturbations, with time derivatives recovered from the equations. The same estimates on a
bounded-geometry cylinder follow by summing with a uniformly locally finite partition of unity.
In particular the local estimates in these variables do not deteriorate when the lower limit of y
decreases to zero. The identification in Lemma 11.2 needs only local uniqueness at each positive
y.

12

The reference geometry from the initial slice to null infinity

We now orient time toward the future. Even for the exact reference, Schwarzschild retarded time
need not label the last cut by a constant. We normalize time at that cut and keep the scale fixed
by the stationary end. The resulting angular shift in the origin of retarded time becomes small on
rescaled annuli.

12.1

An optical strip along future null infinity

Proposition 12.1 (Optical chart of the future leg). Let F be the initial surface of a regular future
leg of order 5000. There are −1 < um < 0 and Y∗ > 0 such that the chart (11.2) covers a strip
u ≤ um ,

0 ≤ Y = |u|y ≤ Y∗ .

The strip contains all of ordinary I + through its final cut, with a vacuum margin beyond that cut.
In the strip C lies at u = −1. At y = 0,
N u = 1,

f = 1,

b = P = ωN = 0,

E = Id,

σ = q.

Here P is the screen vector in (11.3). In the early stationary wedge u = U + c(θ) at infinity and
d4 = 0 throughout that part of the chart.
On the early end the chart covers the entire region back to F . In patches with u/D near −1,
D → ∞, rescale by
(12.1)
u′ = u/D,
y ′ = Dy,
ĝ ′ = D−2 ĝ.
The rescaled conformal fields differ from the flat fields in the corresponding chart by O(D−1 ) through
3100 derivatives on fixed patches up to y ′ = 0. Where y ′ is bounded below, the transitions to scaled
static coordinates (T /D, x/D) and back differ from the flat transitions by O(D−1 log D) through
the same orders. Here x uses isotropic radius. The graph Y = YF (u, θ) of F tends to 2 with error
O(D−1 log D) through these orders in scaled variables.
Proof. Selecting the scale. In the stationary patch choose y by
r∗ (1/y) = r∗ (r) + U/2.

(12.2)

The right side is half the advanced time. In the chart (U, y, θ) let R = yr. Then
∂U R = − 21 y(1 − 2my/R),

R(0, y) = 1,

f=

1 − 2my/R
,
1 − 2my

b = 0,

σ = R2 q.

Here the ODE can be solved in the comparison Schwarzschild geometry even where the leg itself
ceases to be stationary. These formulas extend regularly through y = 0, where R = f = 1.
Choose a sufficiently early fixed U . From a neighborhood of its spherical cut shoot the incoming
null geodesics normal to the y sections. Use affine parameter in a regular conformal representative.
At y = 0 the generators are those of null infinity. The angular and flow coordinates are nonsingular

## PDF page 61

12 The reference geometry from the initial slice to null infinity

61

there through the last cut with a margin. The scalar product of the affine tangent with each
variation of the rays is constant along a ray, by differentiating the null condition. This product
vanishes for angular variations and is nonzero for the initial y variation. Thus the ray map has full
rank on the boundary. Injectivity there and compactness of the remaining portion give a uniform
collar on which the map is injective. The label y is optical there by the same orthogonality. It
agrees with (12.2) on the stationary overlap.
The ratio of this y to the old simple defining function is positive and regular by division in a
normal coordinate. Thus the conformal fields, including the divided Weyl tensor, are regular for
h = y 2 ĝ. The Hessian of y in h vanishes at null infinity by (10.3). It follows that N transports the
section metric there. In the generator angles taken from the stationary end the metric stays unit
round.
Selecting the cuts. Solve N u = 1 at infinity with u = −1 on the final cut. Continue u optically
into the physical side along the transverse null normals to these cuts. More precisely, continue
the normals backward, keeping u and the angular labels constant along each ray. Their initial
normalization can be fixed by h(L, N ) = −1. Transversality and compactness give a collar, and
the constant-pairing argument again gives null level sets. The u = −1 leaf coincides locally with C
because they have the same null generators. Take E = Id on the round boundary and extend by
screen parallel transport along L.
On the boundary N u = 1 and N θ = 0 give f = 1, b = 0. The vanishing Hessian gives Q = µ = 0.
Thus P = 0 by (11.3). The angular frame is Lie transported there by N , so its projected covariant
derivative along N vanishes as well. This gives ωN = 0. In the stationary part N U = 1 at infinity,
hence u = U + c(θ) there. This fixes the entire early range of u on every generator. The incoming
normal N is unchanged throughout the early stationary wedge. The radial Schwarzschild null
frame has only boost-weight-zero Weyl curvature by spherical symmetry. Changing the screen
basis at fixed N rotates it and adds multiples of N . In particular the component with two N slots,
d4 , remains zero.
Estimates at the spatial end. Under (12.1) the conformal metric and lapse are unchanged geometrically. The frame entries L, N and shift b are multiplied by D−1 , D, D, respectively. Schouten
components of boost weight p acquire D−p and divided Weyl components D−p−1 . Apply the scaling first with U in place of u. On fixed patches with U/D near −1 and 0 ≤ Dy ≤ 4, the ODE for R
is the same with mass m/D. At zero mass R = 1 − U y/2 ≥ 1. Smooth parameter dependence and
the formula for the lapse give O(D−1 ) differences from flat space in all fixed orders. For the divided
Weyl field the undivided difference vanishes at y ′ = 0 and division there costs one derivative.
Make the change of cut in these scaled patches. Its boundary displacement is c(θ)/D. The
transverse null normals, with the indicated normalization, vary smoothly with the boundary metric
and the first derivatives of this displacement. The geodesic ODE, with y ′ as parameter on a
transverse range, gives the same rate for the ray maps as for their data. Indeed the flat transverse
rays have constant U/D, θ, and the limiting map is invertible on the whole indicated range. Extend
the comparison Schwarzschild geometry past T = 0 where necessary and use slightly larger patches
before restricting. ODE comparison on the fixed range gives transversality, invertibility and the
rate for the new map, its inverse and the transported frame. The maps agree on overlaps by their
common ray prescription. Uniform local invertibility together with closeness to the identity on the
rescaled patches excludes intersections from different patches, since labels of intersecting rays must
lie in one enlarged patch. This proves the scaled conformal estimates. The order reserve covers the
differentiated geodesic and parallel transport equations, a division and two curvature derivatives.

## PDF page 62

12 The reference geometry from the initial slice to null infinity

62

For y ′ bounded below, r/D = R/y ′ and
)
T
U
r
2m (
=
+
+
log D + log(r/D − 2m/D) .
D
D D
D

The isotropic change of radius is smooth in the scaled mass on this range. These formulas and
inversion give the claimed static comparison. The equation T = 0 has in the flat limit the graph
|u′ |y ′ = 2 and is uniformly transverse to the y ′ direction there. The implicit function theorem
gives the graph estimate. Thus on this end the collars extend to the initial surface. Taking a
common sufficiently small Y∗ for it and the compact remaining portion, and a possibly smaller
margin um > −1, proves the proposition.
In particular the boundary vanishing of P, µ, ωN holds on every scaled patch. Terms carrying
these factors or an explicit power of y ′ are small on a sufficiently thin strip, uniformly down the
early end. Nothing in this choice of cuts requires zero radiation memory.

12.2

The slab between the slice and the strip

Proposition 12.2 (Spacelike product up to the optical strip). For the reference of Proposition 12.1, fix sufficiently small 0 < Yg < Y∗ . The spacelike surface Y = Yg , called the gate,
and F bound a slab with only one lateral face, C. There are product coordinates [0, 1] × F on it with
temporal first coordinate λ and vertical lateral face. On the end take z = log |u| and angles as the
fixed spatial coordinates. There e−2z ĝ and its inverse are uniformly bounded through order 3000 in
cylinder charts, dλ is uniformly timelike for this metric, and the causal speeds in λ are bounded.
Proof. Both du and −dy are future-increasing null covectors. Consequently −dY = y du − |u|dy is
temporal for y > 0. By Proposition 12.1, on the early end the two boundary surfaces are separated
and uniformly spacelike for the rescaled metrics. Indeed YF → 2, and on translated z patches
the geometry in (z, Y, θ) for Yg ≤ Y ≤ YF converges after length rescaling to its flat counterpart.
Division of ĝ by e2z gives the same bounds since |u|/D is bounded above and below there. On the
compact remainder the gate is disjoint from F for Yg small by the collar construction. Removing
the strip on the infinity side of this gate and the spatial point leaves precisely the three indicated
faces.
Put a positive affine rescaling of −Y on the early end and a positive affine rescaling of the given
bounded temporal function on the compact part. Fit their ranges in disjoint subintervals of (0, 1),
the latter higher. Interpolate by a cutoff increasing in u where the optical chart covers the whole
slab. The extra term in the differential is a nonnegative multiple of du. Near the two spacelike
faces reset the time to zero and one by ordered interpolation as in the proof of Theorem 10.2. On
the end use small positive multiples of YF − Y and of Yg − Y added to zero and one, respectively.
Near each face these defining functions can be joined to local defining functions on the compact
part by a partition of unity, since the differentials agree up to positive multiples on the face. All
collar widths on the end can be fixed in the cylinder charts. There ∂Y λ is uniformly negative.
Take a vector field with unit λ rate, along the generators on C and at fixed z, θ on the end. Extend
and interpolate on the compact remainder, preserving unit rate. Its flow stays on the lateral face
there and cannot escape to the spatial end in finite time. It therefore gives the desired product.
Uniform metric bounds and uniform spacelikeness in the cylinder imply the speed bound.
Extending the comparison geometry. In the compact part one can continue the product
through C to a fixed small width with a C 2000 reference metric. Retain the actual vacuum continuation near the gate. Elsewhere extend regular jets, keeping the metric Lorentzian and the

## PDF page 63

13 Characteristic evolution up to null infinity

63

time temporal. The charts can be extended with the initial surface and gate still at constant time
by extending their collar charts first. Only jets on the original side are needed for this auxiliary
extension. In particular its Ricci tensor vanishes to order 1998 on C.
If a continuation of the two fundamental forms is prescribed on a margin of F , regular through
order 3000 and matching the original data through that order, we may realize it there. In product
coordinates with lapse α and shift β keep these two fields fixed. First prescribe the change ∆h of
the initial spatial metric, then the change
∆(∂λ h) = 2α ∆k + Lβ ∆h
of its time derivative. Here k denotes the second fundamental form for the physical future normal.
Use the linear Taylor polynomial in λ of this correction with a cutoff near λ = 0, starting from an
extension of the metric with at least two orders to spare. Both coefficients vanish through order
2000 at the vertical side. Extend them by zero on the original side and decrease the margin if
needed. This changes neither the determined geometry nor the vacuum continuation at the gate.
No vacuum equation is imposed on the auxiliary continuation in between.

13

Characteristic evolution up to null infinity

Consider two intersecting null hypersurfaces. A solution is known near one of them, and along
the other we wish to prescribe the two radiative degrees of freedom. Can we continue the solution
along the entire prescribed face, with a transverse width independent of its distance from null
infinity? Theorem 13.1 gives such a width under two optical bounds. In Corollary 13.5 we use it
to continue a positively expanding spherical cut to null infinity while retaining an open interval of
outgoing hypersurfaces around it.
We use the physical vacuum equations to obtain compatible jets on the faces and the regular
conformal equations to obtain the width. The distinction matters. The first construction can take
place in an arbitrarily thin neighborhood at positive y. All bounds used in the second will come
from transport on the faces. The thin neighborhoods will also let us identify the solution of the
conformal system as a vacuum solution. The reduction to a spacelike Cauchy problem follows
Rendall [47]. For existence along characteristic hypersurfaces in the conformal problem see also
[22].

13.1

Data and the uniform collar theorem

Use the frame, gauge and fields of Lemma 11.1. Here y is an optical function and conformal factor,
S the conformal Schouten tensor, d the divided Weyl tensor, L = −∂y and N = e−F (∂u + b). Call
a solution physical where y > 0, the metric y −2 h is vacuum and all the fields have their geometric
values, including both copies of each repeated Weyl component.
Let p = ε(u − u0 ), q = ε(y0 − y) with ε = 1 or −1. Our domain is [0, P∗ ] × [0, Q∗ ] × S2 . We call
it a rectangle and keep the sphere implicit. On the initial sphere p = q = 0 prescribe all the fields.
The free fields on the initial faces are
face
generator
free fields
p = 0 (outgoing)
L
d0 , SLL
q = 0 (incoming)
N
d4 , F, b, ωN .

(13.1)

The labels outgoing and incoming refer to the geometry. Both transport problems run backwards
when ε = −1. For corner compatibility we require the sphere data and the free data on initial

## PDF page 64

13 Characteristic evolution up to null infinity

64

segments of positive length to be induced by the same physical solution near the sphere. When a
solution is given near one face, use that solution for this condition.
There is one optical test on each face. Starting with the corner values, solve
Lχ = −ySLL χ − χ2 − y dLALB − SLL 1,
scr
DN
SAB = dN AN B + ySAC SCB ,

p = 0,

(13.2)

q = 0.

(13.3)

Here dLALB , dN AN B are the real screen matrices encoded by d0 , d4 respectively. The screen derivative along N uses the prescribed rotation ωN and the round connection. The test passes if the
solution stays bounded through the final sphere. This is an open condition. On y = 0 the incoming
test becomes linear.
For uniform estimates, fix positive upper and lower bounds on P∗ , Q∗ , an upper bound on y,
an upper bound on the inverse corner frame and on the two optical solutions, and C k bounds
on the sphere and free data. Face norms include all tangential derivatives, using the fixed round
connection in angular directions. These bounds control e±F , the section metric and its inverse on
both faces, as shown below. In comparisons on a full rectangle impose the same nondegeneracy
bounds and C k bounds on the reference fields throughout it.
Theorem 13.1 (Uniform characteristic evolution). Suppose y > 0 on the closed rectangle, a
physical solution is given near one initial face, and its data and those prescribed on the other face
satisfy corner compatibility and pass both optical tests. For each integer r ≥ 0 the following hold
for sufficiently large finite k = k(r) and solutions and data of that regularity.
1. There is a physical solution through the length of the prescribed face, in a one-sided collar
inside the rectangle. It has the prescribed free fields and agrees with the given solution near
their common initial sphere. If the prescribed face is p = 0, the collar contains [0, w] × [0, Q∗ ],
and for q = 0 it contains [0, P∗ ] × [0, w]. The width w > 0 and the C r bounds for the conformal
fields depend only on the uniform bounds above. Physical solutions for the same data agree on
common subrectangles based at the initial sphere.
2. If the sphere and free data are sufficiently close in C k to those of a physical solution on the
full rectangle, the solution exists there and its C r difference from the reference is bounded by a
constant times the C k data difference. The smallness threshold and the constant depend only
on the stated bounds, including those for the reference.
No constant requires a lower bound on y, the width of the given physical neighborhood, or the length
of the initial segments of compatibility. For smooth data and a smooth given solution, smoothness
persists on the region obtained at fixed sufficiently high finite order.
The theorem measures the solution in the conformal frame. Neither the physical metric nor its
ordinary coordinate derivatives need stay bounded as y decreases to zero. Figure 2 shows the two
geometries used in the proof of the width estimate.

13.2

Recovering the face traces and transverse derivatives

Lemma 13.2 (Transport on the faces). On each face the corner values and the free data determine
the traces of a physical solution. Given physical solutions along both faces agreeing near the initial
sphere, the two traces determine the full spacetime jets on both faces. For each finite jet order
the uniform bounds above through sufficiently many finite orders bound the jets. Differences are
bounded linearly by the corresponding data differences.
Proof. On the outgoing face, after (13.2), integrate LEA = −χAB eB and LF = −ySLL . The
first equation preserves invertibility and bounds the inverse frame by Gronwall’s inequality. The

## PDF page 65

13 Characteristic evolution up to null infinity
q

65
q

Physical neighborhoods

Q∗

Uniform collar

Q∗
constructed
w
given
p

p

P∗

P∗

Figure 2: Each point represents a sphere. The prescribed face is p = 0. The two neighborhoods
on the left determine compatible jets. On the right the conformal equations give the shaded collar.
Its width w does not depend on either of the widths on the left.
frame gives the intrinsic connection on each sphere, hence ωscr . By (11.6) the remaining order of
integration is
(d1 , SLA ), (d2 , SAB ), d3 , d4 , b, ωN .
For the first pair take the L Bianchi row and the Cotton equation with indices L, A, L. The
differentiated data are d0 , SLL . The new connection coefficient QA = −ySLA multiplies known
fields. For the second pair use the next L row and the Cotton equation with indices L, A, B.
Now µ = −ySAB can multiply d0 . Both pairs therefore solve inhomogeneous linear systems. The
remaining Bianchi rows are triangular. Recover PA from eA F = PA + QA before integrating for
the shift. The curvature of the projected connection gives LωN with at most linear dependence on
ωN .
On the incoming face, (13.3) gives µ. Project [eF N, eA ] onto the screen. In coordinates this
bracket is tangent to the cuts. The resulting frame equation along ∂u + b is linear, with coefficients
given by the screen rotation, µ, F and the angular derivative of b. It controls the frame and its
inverse, hence the intrinsic connection. The remaining order is
(d3 , SLA ),

(d2 , χ, SLL ),

d1 ,

d0 .

For the first group PA = eA F + ySLA , and P, Q multiply d4 in the N Bianchi row. The equation
for SLA involves P times the known SBA , and its quadratic term is linear in SLA . For the second
group project R(N, eA )L onto the screen. This gives the N derivative of χ in terms of d2 , S,
angular derivatives of the now known P , and connection products at most linear in χ. Indeed the
bracket [N, eA ] has only screen and N components, given by µ, P, Q and the screen connection.
The Bianchi row couples χ to d4 , and the SLL equation uses the already known SLA in its square
term. Again only linear transport remains after the optical test.
For transverse derivatives group the unknowns of the symmetric system by transport direction.
Put the N variables in X and the L variables in Z, including the appropriate copy of each duplicated
component. Then
(∂u + b)X = A(X, Z, ∇θ Z),
∂y Z = B(X, Z, ∇θ X).
Here b acts by angular differentiation and explicit coordinate dependence is suppressed. On p = 0
the first equation gives ∂uj X from lower transverse jets. Apply ∂uj to the second to obtain linear
transport for ∂uj Z, starting with its value on q = 0. On q = 0 first recover ∂yj Z and then solve

## PDF page 66

13 Characteristic evolution up to null infinity

66

linear transport along ∂u + b for ∂yj X. The shift is the same on every component of X, so the
angular derivatives of the unknown of highest transverse order stay in this transport operator.
Each pair of steps costs at most two tangential derivatives per transverse derivative. Differentiation of the transport equations and Gronwall’s inequality give the asserted bounds. For differences,
a change of transport vector field acts on a known derivative of one solution, costing one additional
derivative at that step. None of the equations divides by y.

13.3

Realizing the data at positive conformal factor

Lemma 13.3 (A physical neighborhood of one face). Suppose y > 0 throughout a compact face.
Take all corner values from a given physical solution. Free data as in (13.1), passing the optical
test and induced near the initial sphere by that solution, have a one-sided physical realization along
the face. It agrees with the given solution near the initial sphere. Each finite output order requires
only a finite input order. The width here may depend on min y.
Proof. We first prescribe the ordinary null data of the physical metric. Let T = L or N according
to the face. In a physical orthonormal screen frame let H denote the optical matrix and a the
ˆ T T = aT . The required data are
inaffinity, so that ∇
T
L
N

H
a
χ + y −1 1 −ySLL + 2/y
−ySAB
0

Indeed, the physical screen frame is yeA . Conformal rescaling subtracts T log y from each diagonal
optical entry and 2T log y from the inaffinity. The screen rotation along T is unchanged. Equations
(13.2) and (13.3) now read
DTscr H = aH − H 2 − ydT AT B .
The trace is the vacuum Raychaudhuri equation.
Carry the initial angular labels along the generators. On the incoming face this pulls back the
round bundle and the prescribed connection by the angular flow of ∂u + b. Construct the matrix
J of angular separation vectors in the prescribed screen frame by DTscr J = HJ, starting with the
physical corner identification. It stays invertible. Use J T J as the physical section metric in the
transported labels. In those coordinates take the physical screen frame to be (J −1 )i A ∂i modulo
T . Differentiating the Gram matrix determines the optical form since H is symmetric. In any
realization, the separation vectors commute with T modulo T , so their projected derivative equals
the optical endomorphism applied to them. Since J is invertible, this also recovers the prescribed
connection along T . By conformal invariance the physical Weyl tensor evaluated on T, yeA , T, yeB
equals ydT AT B . Thus in vacuum the optical equation recovers the prescribed extreme component
of d.
The first jet. Take v constant on sections and increasing from the initial sphere in the direction
of evolution. If ∂v = cT in transported labels, its inaffinity is av = ca + T c. In the known solution
choose a transverse null normal with inner product −1 with ∂v . Its affinely parametrized geodesics
give the Gaussian null coordinate r, positive on the evolution side. In this paragraph g denotes
the physical metric, and a prime is ∂r . Prescribe
grv = −1,

grA = grr = 0,

gvv = gvA = 0,

′
gvv
= 2av

′ = 0 there.
at r = 0, with gAB the constructed section metric. Set grα

## PDF page 67

13 Characteristic evolution up to null infinity

67

The tangential Ricci equations determine the remaining first jet. The vv equation is Raychaud′ , and the AB equations then transport g ′ , each linearly.
huri. The vA equations transport gvA
AB
vr
To verify the order, note that g = −1, g rr = g rA = 0 on the face. In the second-derivative part of
′ and ∂ g ′ . For
Ricci, the derivatives of the new unknown in the two successive groups are 12 ∂v gvA
v AB
the terms quadratic in first derivatives give each lower v index weight 1, each lower r index weight
−1, and angular indices weight zero, counting derivative indices too. The inverse metric contracts
indices of total weight zero. All nonzero first derivatives have weight at most one. Thus the group
′ , of weight −1, and is at most linear in g ′ , of weight zero. The
of weight one cannot contain gAB
vA
′ . Initial values come from the known solution.
group of weight zero is at most linear in gAB
Reduction and higher jets. Let C be the lowered metric contraction of the Christoffel difference from a fixed smooth connection, minus a prescribed covector J0 . Choose J0 on the face
to make C = 0. The tangential components of R(g) = Ric(g) − ∇(α Cβ) then vanish. The wave
principal part of R uses no second transverse derivative on the face. In its rr, rv, rA components
∂r J0,r , ∂r J0,v , ∂r J0,A occur with coefficients 1, 12 , 12 , respectively. Set them so that these components
also vanish. Extend the resulting gauge source off the face, using the exact source of the known
solution near the initial sphere.
Applying ∂rl−1 to R(g) = 0 now gives linear transport for ∂rl g, l ≥ 2. The derivative of this
jet comes from the mixed v, r term. The coefficient of the double transverse derivative vanishes
on the face, and differentiating it gives at most linear dependence on the new jet. The first-order
terms have the same property. Starting from the known solution makes the jets compatible on an
initial segment. Extend by a Taylor polynomial in r and blend with that solution on the segment.
This gives a background ḡ whose reduced residual vanishes to any stipulated finite order on the
face, given enough input derivatives.
Solving in a thin tube. Extend the construction slightly at the endpoints, starting inside
the given solution before the initial sphere. The slices of t = v + r are spacelike near the face.
Extend the background in lapse, shift and spatial metric to a cylinder in this time, retaining strict
spacelikeness. Extend the source as well. Take a cutoff ψw (r) equal to one for 0 ≤ r ≤ w and
zero for r ≥ 2w, with derivatives of order j bounded by Cj w−j on r ≥ 0. Take tin and w so the
strip 0 ≤ r ≤ 2w near t = tin lies wholly within the known solution, with its exact source. Extend
ψw R(ḡ) by zero for r < 0. The vanishing jets make this field small in any of the fixed norms
needed for Cauchy stability when w is small enough. With unchanged Cauchy data, solve
R(g) = R(ḡ) − ψw R(ḡ).
Cauchy stability on a finite time interval gives a nearby solution [29]. The forcing difference
vanishes in an initial time interval and in r < 0. Write the difference equation with the wave
operator of ḡ on the left. Terms involving the difference of the principal coefficients multiply the
known second derivatives of g and are of order zero in the difference. The face is outflow from
r < 0 for ḡ. Uniqueness there therefore gives agreement up to the face, including the required jets,
before one knows whether the face is null for g.
On 0 ≤ r ≤ w the contracted Bianchi identity gives □g Cα + Ricα β Cβ = 0. At tin both C and its
normal derivative vanish, by agreement with the known solution. On r = 0 we have C = 0 by the
prescribed first jet. The energy flux on this null face uses only tangential derivatives and vanishes.
At r = 0 the least causal speed dr/dt in the evolution direction is zero. Nearby it is at least −C∗ r,
by Lipschitz dependence of the cones. Choose C1 > C∗ . The boundary r = w exp(−C1 (t − tin )) is
outflow from the smaller tube starting at tin . Energy uniqueness gives C = 0 there and hence a
vacuum realization.

## PDF page 68

13 Characteristic evolution up to null infinity

68

Returning to optical coordinates. The optical label varying on the face has a noncharacteristic eikonal problem there because its derivative along the generator is nonzero. For the label
constant on the face start the eikonal flow on a short transverse hypersurface in the known solution. Its rays on the given level cover the embedded face with independent angular separation
vectors. A variation of the starting level stays transverse, since pairing the optical covector with
that variation is constant along the ray by the first variation identity. Thus the characteristics give
regular labels on a tube by compactness and local inversion. For this coordinate construction one
can extend the metric temporarily to both sides.
On an outgoing face L is fixed by Ly = −1, and its physical inaffinity recovers SLL . On an
incoming face the new ∇h y agrees with the prescribed N , since both are physically affine there and
agree at the start. Restore the given angular labels and screen rotation on that face. They give
F, b, ωN . In both cases transport the labels and frame along L, using the known initial solution
where needed. This realizes the free fields and the required agreement at the sphere.

13.4

From jets to a uniform width

Proof of Theorem 13.1. The given physical solution and the one from Lemma 13.3 agree near the
initial sphere. By Lemma 13.2 all the jets we shall use are bounded independently of the widths
of these two neighborhoods.
Matching both sets of jets. Write P(V ) = 0 for the symmetric hyperbolic conformal system
of Lemma 11.1. Multiply by the evolution sign ε. Its principal matrices for dp, dq are positive
semidefinite, with sum positive definite. Fix an integer m ≥ max{r + 10, 60}. We first construct
a bounded C m background Ṽ matching the jets through order m on both faces. Let Tp and Tq
denote the Taylor extensions in the indicated coordinate from its zero face, through degree m. Use
Ṽ = Tp V + Tq V − Tp Tq V.

(13.4)

Only face jets are used on the right. The last term is the common corner polynomial, of degree
at most m in each variable. Its subtraction cancels the unwanted jet of the extension from the
opposite face. For the comparison part of the theorem use (13.4) on the jet differences and add
the full reference. Taking full jets through order 3m in Lemma 13.2 suffices here, including the
angular derivatives of the corner coefficients.
In the first case the frame is invertible on a uniform neighborhood of the faces. In the second it
is invertible everywhere for small data difference. For the Cauchy argument extend any lower-order
nonlinearities smoothly away from the regular range, keeping them unchanged on a slightly larger
range than we need. The principal terms use E, F, b directly. Even at singular E they remain
symmetric, with the same semidefinite face matrices and time matrix bounded below for bounded
F.
A forced Cauchy problem. The residual P(Ṽ ) vanishes through order m − 1 on both initial
faces. If the prescribed face is p = 0, multiply the residual by a smooth cutoff of p/w, equal
to one through 1 and zero beyond 2. Use q/w for the other face. Taylor’s formula, including
the derivatives of the cutoff, bounds the result in C m−3 by Cw2 . Choose w small enough for
invertibility on the required collar and for Cauchy stability below. For the comparison on the
whole rectangle use the full residual. Subtraction of the reference equation bounds it in C m−3 by
a constant times the C k data difference. Denote the resulting small field in either case by r.
Extend r by zero across the initial faces. Extend it across the final faces by finite linear combinations of rescaled reflections matching the derivatives, followed by cutoffs. Doing this in each

## PDF page 69

13 Characteristic evolution up to null infinity

69

variable preserves support in p, q ≥ 0 and the bound just proved. Extend Ṽ without a support
condition to a cylinder with time p + q, spatial coordinate p − q, and angular sections S2 . The
extensions have uniform bounds because the rectangle side lengths are bounded above and below.
Bound the explicit coordinate coefficients smoothly outside the rectangle. Starting before the
quadrant with the Cauchy data of the background, solve
P(V ) = P(Ṽ ) − r.

(13.5)

On the relevant bounded time interval the symmetric hyperbolic Cauchy estimate gives existence
and bounds the difference in C m−7 by C∥r∥C m−3 . Indeed, commuting up to m−4 spatial derivatives
in the difference equation costs at most one extra derivative of the background. The forcing has
bounded spatial support. A small difference bound at this level preserves positivity and closes
the energy estimate by Gronwall. Time derivatives follow from the equation and spatial Sobolev
embedding costs two more derivatives.
On p < 0 the forcing is unchanged and the flux at p = 0 is outward. The same is true on
q < 0. Difference energy in each region gives V = Ṽ there. Thus both families of jets are retained
through the available solution order. The right hand side of (13.5) vanishes on the width-w collar
in Part 1 and on the whole rectangle in Part 2. The same energy estimate with zero initial traces
gives uniqueness on subrectangles, since the final faces have outward flux.
Recovering the vacuum equations. Near each initial face choose a subrectangle thinner than
both the physical neighborhood there and the segment of agreement on the other face. On its
long initial edge the traces agree by Lemma 13.2, and on its short one by corner compatibility.
Uniqueness gives agreement in this subrectangle. These auxiliary widths can be arbitrarily small.
In the rest of the rectangle use spacelike cuts given by levels of
(P ′ − p)−1 + (Q′ − q)−1 ,
where P ′ , Q′ are the final coordinate values of the region under consideration. Suppose there
were a first finite level beyond which physicality failed. At that level all geometric identities hold
by continuity. Near the initial faces physicality is already known. On the rest of the level it
propagates locally by Lemma 11.2, and compactness gives a positive advance. This contradiction
proves physicality at all finite levels and then on the final faces by continuity.
Smoothness at fixed width. All steps so far use only finite orders. Choose the needed face jets
first, then the input order for Lemma 13.2 and Lemma 13.3. Only the former lemma contributes
to the quantitative bounds. When the data are smooth the formal jets on each face are smooth
at every order. To retain the fixed width, take smooth backgrounds matching all these jets and
arbitrarily close in C m to the finite-order backgrounds. Here is one way to do this. If the comparison
reference has finite regularity, first approximate it smoothly in C 3m . Use the approximation both
as the interior background and when subtracting its face jets in (13.4). This changes the finiteorder background arbitrarily little in C m and preserves its prescribed jets through order m. On
the first face add each missing Taylor term of degree l > m times a cutoff in its normal variable
equal to one at zero and constant nearby. Choose successively smaller supports so that its C l−1
norm is at most δ2−l . On the second face the remaining discrepancies are flat at the corner and
start in degree greater than m. Extend them by the same procedure. The second correction is flat
on the first face. For the first correction this procedure preserves the order-m jet on the second
face because each missing coefficient and its first m derivatives normal to that face vanish at the
corner, by (13.4).

## PDF page 70

13 Characteristic evolution up to null infinity

70

The residual extended by zero at the initial faces is now smooth. Extend the background across
all faces and the residual across the final faces by correcting the higher jets of their reflection
extensions on the exterior, first in p, then in q. Use the same cutoffs, retaining arbitrarily close
C m bounds for the background and C m−3 bounds for the forcing. The forcing extensions preserve
vanishing across the opposite initial face. Thus all strict low-order margins persist. Smooth
Cauchy persistence on the same time interval gives a smooth solution. By uniqueness it is the
solution already estimated, including in the comparison case. The analogous one-face construction
in Lemma 13.3 needs no uniform width.
Corollary 13.4 (Limits of characteristic rectangles). Take a sequence as in Theorem 13.1 with
fixed evolution direction and choice of prescribed face. Suppose the initial coordinates and side
lengths converge, the data converge in C k after affine identification of the intervals, and the uniform
bounds hold. For each fixed r, taking k sufficiently large gives convergence in C r on a common
collar in these identifications. The limiting rectangle may have a face on y = 0. The limit is
physical at positive y and satisfies the regular conformal identities up to y = 0.
Proof. Use Theorem 13.1 through order max(r + 1, 3). The affine changes preserve the positivity
and flux signs and have uniformly bounded linear parts and inverses. Compactness gives subsequential convergence. The transport equations give the same limiting traces for every subsequence.
The coefficients of the symmetric system converge in the identified coordinates, so uniqueness on
rectangles identifies all limits. The geometric identities pass to the limit wherever y > 0, and their
regular conformal form extends by continuity.

13.5

Continuing a positively expanding cut

One application illustrates why a width independent of min y matters. A neighborhood of a
spherical cut is given, and we want to continue an outgoing null hypersurface through the cut all
the way to a regular conformal boundary. We have the freedom to choose the continuation beyond
that neighborhood.
Corollary 13.5 (Outgoing continuation). Let a smooth vacuum metric be given near a spherical
cut of a smooth outgoing null hypersurface. Suppose its physical expansion is strictly positive
there. A neighborhood of the cut admits a vacuum continuation along the hypersurface to a regular
spherical cut of future null infinity, with an open interval of outgoing labels on both sides of the
continued hypersurface. The assertion through any prescribed finite order holds given sufficiently
high finite regularity.
Proof. Choose double null coordinates near the cut with y = 1 there and the given hypersurface
a leaf u = uc . Keep a short incoming face at y > 1 with right endpoint fixed strictly beyond uc .
Start the outgoing data at u = u0 < uc nearby and preserve the solution there through a short
segment beyond y = 1. We continue these data to y = 0 with uniform bounds as u0 tends to uc .
Write χ = a1 + χ̂, with tr χ̂ = 0. Positive physical expansion gives a + 1/y > 0 with a strict
margin. Taper SLL and χ̂ smoothly to zero on a short interval within the given solution, common
to all nearby u0 . Solve
La = −ySLL a − a2 − 21 |χ̂|2 − SLL
and recover d0 from the trace-free part of (13.2). The transition takes place at positive y. No
cutoff derivative occurs in the trace equation, so a sufficiently short transition retains the strict
margin. Beyond it d0 = 0 and
a∗
a(y) =
1 + a∗ (y∗ − y)

## PDF page 71

14 From spatial infinity to a prescribed outgoing cut

71

for initial value a∗ at the end y∗ of the transition. The denominator stays positive down to y = 0
precisely because a∗ + 1/y∗ > 0.
Truncate at successively smaller positive y. Theorem 13.1 gives a common positive width in
u. Choose u0 close enough to uc that this width includes uc in its interior. The truncations
agree by uniqueness, and Corollary 13.4 gives a regular conformal metric at zero. In the smooth
case the bounded smooth face jets extend to zero by transport. Applying the smooth background
construction of Theorem 13.1 directly through that endpoint gives smoothness at the same loworder width. On every positive truncation the result is the physical solution by uniqueness. Since
dy ̸= 0 is null and Ly = −1, the boundary is null and transverse to the continued outgoing
hypersurface. Along each outgoing ray the physical inaffinity is L(F − 2 log y). Thus for a future
affine parameter λ, dλ/d(−y) is a positive constant times eF /y 2 , giving infinite physical affine
length. Agreement near the starting cut follows by uniqueness on the rectangle where the data
were left unchanged.
This continuation is local in the retarded label. It identifies a regular portion of the conformal
boundary and makes no assertion about completeness of its generators or matching at spatial
infinity.

14

From spatial infinity to a prescribed outgoing cut

A perturbation of the Cauchy data can be small at every radius and still lose a derivative at null
infinity. We prove a stability theorem that allows this loss. Along the boundary there will be
many continuous derivatives. Normal to it the first derivative can grow like the inverse square root
of the distance. Two improvements make this useful for studying light. The normal derivative is
square integrable, and the singular part of the connection acting twice on a causal velocity carries
a factor of the transverse speed. In particular even a ray running almost parallel to the boundary
experiences an integrable error.
There are two regions in the proof. In the first, measuring time and distance in units of the
local radius makes the Cauchy evolution a bounded-time problem. In the second, a single energy
estimate must reach all the way to null infinity. The two regions meet at a spacelike surface. We
call it the gate. We first state what the two estimates give together.

14.1

The strip theorem

Use the double null coordinates of Section 11 and the reference leg of Section 10.1. Write h for
the conformal spacetime metric, ĝ = c2 y −2 h for the physical metric, and L = −∂y , N = ∇h y. The
constant c > 0 restores length units. We label the outgoing face by u = −1 and use the coordinates
D = |u|,

t = − log D,

Y = Dy.

Thus the end approaching spatial infinity has t → −∞. The gate is Y = Yg > 0, and the radiation
boundary is Y = 0. The labels u, θ on the gate are carried along the outgoing rays. A cut with
constant optical label u need not have constant time in a round Bondi frame.
Theorem 14.1 (Stability up to the radiation boundary). Let a regular future leg of order 5000
have a vacuum margin through its outgoing face, including at the edge of its initial spacelike cut.
Take vacuum data on the cut extended through that edge, close to the reference at level 1000 in (1.1)
on the end and in the ordinary Sobolev norms on compact sets. Use the same smooth marking of
the edge and its outgoing side, allowing small displacements as in Lemma 14.2. Align the reference
and data in length units by their ADM energies.

## PDF page 72

14 From spatial infinity to a prescribed outgoing cut

72

For fixed sufficiently small Yg and sufficiently close data there is a vacuum evolution from the
cut through the gate and on
u ≤ um ,

0 < Y ≤ Yg ,

−1 < um < 0.

One may decrease the margin um + 1. The outgoing null hypersurface from the edge continues as
u = −1. The solution is smooth in the physical interior for smooth data.
1. Measured in local units D, the gate data for the optical, connection and curvature variables
are close to the reference through order 300. On the early tail the differences divided by D−1/2
are small in square sum over unit t-intervals. The estimate in Lemma 14.3 propagates these
differences through order 220.
2. The conformal metric extends with regularity C 0,1/2 and is nondegenerate at y = 0. On compact
u-bands, including through the final cut,
∂y (σ, log f ) = O(y −1/2 ),
∫ y1
0

∂y b = O(1),

∥∂y h∥2C 100 dy < ∞

(14.1)
(14.2)

u,θ

for sufficiently small y1 > 0. The pointwise bounds persist under up to 200 derivatives generated by ∂u , ∂θ , y∂y .
3. The Hessian satisfies
∇2h y(N, ·) = 0,

√
∇2h y = ψ dy ⊗ dy + O( y),

|ψ| ≤ Cy −1/2 .

The boundary generator flow preserves the section metric. Each section is unit round, N u is
bounded above and away from zero, and the generator parameter for N/c extends to −∞ at
the early end. The causal estimates of Lemma 14.5 hold.
For perturbations small in the rest-frame norm (1.2), after mass alignment the gain in the first
assertion is D−3/2 . Then h is C 1,1/2 , with ∇2h y = 0 at null infinity. This stronger estimate
also holds for small boosts, comparing the remainders after tilting the stationary reference cut and
aligning rest masses as in Section 14.3.2. The same metric regularity holds under the asymptotic
hypothesis of Proposition 14.8 with smallness required only in (1.1).
For the reference it suffices to have the optical strip and uniformly temporal middle product of
Sections 12.1, 12.2 and 14.2, with their estimates, the stationary end and the indicated margins.
Given these properties the proof uses no chart at the added point i0 .
The gate comparison is proved first. The energy estimate holds on each truncated strip Y ≥
ϵ > 0 with constants independent of ϵ. Its proof also shows that the additional regularity in the
rest frame comes from changing which Weyl components are estimated with a power of y. We
derive the boundary traces and the causal estimates from those bounds, then prove the assertion
about the angular asymptotic model.

14.2

The spacelike region between the cut and the gate

Let F be the initial cut of the regular future leg and C its outgoing null face. The evolution starts
with physical data on F and a small continuation across ∂F. We use the physical equations up
to the gate and the conformal equations beyond it. On the unbounded part of the intervening
slab the physical time of flight grows with radius. Measured in units of the local radius, it stays
bounded. This is why the weights in the initial norm can be carried all the way to the gate.

## PDF page 73

14 From spatial infinity to a prescribed outgoing cut

14.2.1

73

Fixing the reference and its marking

We recall the geometry from Sections 12.1 and 12.2. On the reference end, y vanishes at null
infinity, u = −1 on the outgoing face, and Y = |u|y. For every sufficiently small fixed Yg > 0 the
surface Y = Yg is a spacelike gate. The slab is a product in a temporal coordinate 0 ≤ λ ≤ 1, from
F to the gate. Its lateral boundary is C. Near this boundary use a signed spatial coordinate x,
positive on the side added by extension, with x = 0 on C. On the end the product keeps z = log |u|
and θ fixed. The metric in cylinder coordinates divided by e2z has uniform bounds, spacelike slices
with uniform margins, and bounded causal speeds. In particular, bounded intervals of λ require
only bounded enlargements of the intervals in z used for local estimates.
On a patch with D = ez0 , |z − z0 | ≤ 1, the length rescaling is
(u, y, ĝ) ↦−→ (u/D, Dy, D−2 ĝ).

(14.3)

The conformal metric is unchanged. The reference fields in these optical coordinates approach
the flat spherical fields at rate O(D−1 ), including at y = 0. The coordinate change to scaled
Schwarzschild time and isotropic Cartesian coordinates, and its inverse, approach their flat counterparts at rate O(D−1 log D) on the middle slab. Both estimates hold through at least 1001 scaled
derivatives by Section 12.1. The logarithm comes from the absolute tortoise coordinate. It cancels
in the difference of tortoise coordinates defining the optical chart.
We may keep given spatial markings near the inner sphere and near infinity provided their
angular orientations agree in a product annulus. When choosing the markings we can achieve
this by one reflection if necessary. The sphere parametrizations are then isotopic by Smale’s
theorem [55]. A path in the diffeomorphism group can be made smooth in the path parameter by
subdivision and local interpolation, constant near both ends. For finite regularity, first join each
map to a smooth approximation close in C 1 . This gives a marking between the sphere sections. To
match the prescribed collars as well, express one collar in the other’s coordinates. At depth zero
the angular map is now the identity and the transverse derivative of depth is positive. Interpolate
the depth linearly and the angles in short round geodesics. On a sufficiently thin collar these maps
are embeddings by their boundary differentials and compactness. Cutting off the velocity field of
this isotopy extends the change on a smaller collar to the interior of the annulus.
The product and its metric extend a fixed distance across the lateral face. Near the gate use
the reference optical extension. Near the initial cut one may prescribe an extension of the two
fundamental forms agreeing to the available order at the edge as in Section 12.2. Elsewhere on
the added side the extended metric need only be regular and have spacelike time slices. The Ricci
tensor of this extension vanishes to high order at x = 0.

14.3

Cauchy estimates up to the gate

14.3.1

The ADM fluxes at the weaker decay rate

We compare the solutions in common length units. In the broad topology (1.1) we use the ADM
energy for this purpose. For the geometric invariance of the ADM mass under changes of asymptotic
coordinates see Bartnik [1]. Its continuity requires the constraints even though the comparison of
the metrics on the slab will use a wave system.
In the Cauchy comparison h denotes the spatial metric. For Cartesian vacuum data (h, k) on the
end set H = h − δ, with δ the Euclidean metric. Write aR , bR for the annular norms of R1/2 H(R ·)
and R3/2 k(R ·) at orders 1000, 999. The linearization of scalar curvature at δ is the divergence of

## PDF page 74

14 From spatial infinity to a prescribed outgoing cut

74

Vi = ∂j hij − ∂i hjj . The scalar constraint therefore gives
∫
|X|∼R

|∂i Vi | dX ≤ C

∫
|X|∼R

(|∂h|2 + |H| |∂ 2 h| + |k|2 ) dX ≤ C ′ (a2R + b2R ),

where X is the Cartesian position. Each product contributes R−3 upon rescaling, canceled by the
volume factor. For the momentum constraint use Jij = kij − δij trδ k. The terms bounding |∂j Jij |
are C(|∂h| |k| + |H| |∂k|), with the same integral bound. Replacing the Euclidean trace and surface
factors by their metric counterparts in the momentum flux changes it by O(aR bR ) on spheres with
radius comparable to R, by scaled Sobolev embedding. This tends to zero.
The divergence bounds are summable over dyadic radii. For two nearby data, subtract the
products one factor at a time, including the smooth coefficients in h−1 . Cauchy–Schwarz in the
annular index gives continuity of both divergences into L1 . The flux across a fixed inner sphere
is continuous as well. Hence the energy and momentum have limits and depend continuously on
the constrained data in this marking. At the reference their values are m > 0 and zero, so nearby
four-momenta are future timelike.
14.3.2

Aligning length units and comparing the data

Let E ′ denote the energy of the perturbed data. For the broad comparison divide all actual lengths
by c = E ′ /m. On the end the change of coordinates and units gives the Cartesian data
h′ (cX),

c k ′ (cX).

Interpolate the coordinate dilation to the identity on a fixed annulus away from the edge. The
constant change of length units still acts on the compact part. Nearby dilations are bounded
uniformly on the annular spaces by finite overlap. Strong continuity on each fixed remainder
follows by approximation by compactly supported smooth tensors. Thus the rescaled data stay
close, including on the interpolation annulus.
At rest in (1.2) the mass parameter m′ equals E ′ , as follows by inserting the leading term in
the energy flux. With c = m′ /m the coefficient of 2/|X| is m in both metrics. A difference in
this coefficient would grow like R1/2 in the strong norm. The reference Schwarzschild metric in
isotropic coordinates differs from (1 + 2m/|X|)δ by O(R−2 ) with scaled derivatives.
For the strong comparison with a small boost, let the subtracted model be the data induced by
Schwarzschild of rest mass m′ on the boosted time-zero plane in asymptotically Cartesian static
coordinates, parametrized by the corresponding boosted spatial coordinates. Use c = m′ /m also in
this case. Matching energies alone can leave an inverse-radius discrepancy. Tilt the stationary part
of the reference cut by the same Lorentz transformation. Interpolate back to the original cut on
a fixed annulus and extend the change into the slab with a cutoff in a collar of fixed scaled width
at the bottom. The static solution extends to both sides of time zero there. The map is uniformly
close to the identity in scaled C 1 charts, and is the identity near the gate. Spacelikeness therefore
persists. Two points with coincident images must be close in a common scaled chart, where local
invertibility with uniform margins excludes a coincidence. In these coordinates the boosted model
terms agree. If the model uses Cartesian radius rarea − m instead of isotropic radius ϱ, then
rarea − m = ϱ +

m2
.
4ϱ

On scaled annuli this change is O(R−2 ) from the identity with derivatives, also after a small boost.
Its effect on the model pair (h, Rk) has the same order and varies continuously in the boost in the
strong remainder norm by dyadic summation. The change leaves the reference gate fields fixed.

## PDF page 75

14 From spatial infinity to a prescribed outgoing cut

75

Write γ = 1/2 for broad data and γ = 3/2 for either strong comparison. In product coordinates
the quantity small on the initial end is
eγz e−2z ∆h, e−z ∆k
(

)

in H 900 × H 899 .

(14.4)

Here ∆ means actual minus aligned reference, and the components are pulled back to the cylinder
before multiplication. In particular e−z k is the physical second form in local units. We avoid taking
derivatives of the local scale in the definition of the second form. On |z − z0 | ≤ 1, the factors
are equivalent, with bounded relative derivatives, to the corresponding powers of D = ez0 . In
scaled Cartesian components the pair in parentheses is comparable to (∆h, D∆k) by the uniformly
regular changes of coordinates. Summation therefore gives (14.4). On compact sets we use ordinary
Sobolev norms of the same orders and compare the edge as a spatial graph in C 900 .
Lemma 14.2 (Comparison on the extended gate). Fix the reference leg of Theorem 14.1 and an
admissible Yg > 0. Given any η > 0, sufficiently small differences in the preceding comparisons
give a physical vacuum solution up to the gate, with a margin beyond the outgoing null face from
the perturbed edge. Its gate labels u, θ, with y = Yg /|u|, have u = −1 at this face and range over
u ≤ um for some −1 < um < 0.
Let ∆Zn denote the differences of all optical metric, frame, connection, Schouten and divided
Weyl variables of Section 11 on the part n < z < n + 1 of the gate, in the units (14.3) with D = en .
For a fixed sufficiently large n0 they satisfy
1/2



∥∆Z∥C 301 (z≤n0 ) + 

∑

e2γn ∥∆Zn ∥2C 301 

< η.

n≥n0

On the compact part ∆Z uses the common length units. No inverse power of um + 1 enters the
bound. The compact data comparison may be taken at level 850 if the data there are already vacuum
on the required margin.
The following argument proves Lemma 14.2. Work in the aligned length units until the comparison is complete. Choose the width parameter ϵ > 0 below the fixed reference collar width. We
will take it small in terms of Yg , η and the fixed geometry. Then take the data and edge graph
close enough that their errors are at most ϵ3 . Initially suppose the vacuum margin reaches x = 3ϵ.
There are two useful ways of supplying the data near the edge. With an extended vacuum cut
we use them unchanged. If only the retained side is constrained and a level 900 comparison is given
on a regular continuation, use the one-sided constraint correction of Lemma 9.1 at level 850. In a
product annulus the new edge is a small radial graph. Take a fixed depth on the retained side and
a sufficiently large multiple of ϵ on the added side to include x = 3ϵ. The residual of the reference
constraints vanishes to high order on x = 0, so its H 848 norm on the band is O(ϵ3 ) by Taylor’s
formula. By the level 900 comparison the actual residual has the same bound. The correction has
size O(ϵ3 ) at level 850, preserves higher regularity, and leaves the retained side unchanged. To
continue differences over a fixed collar, use Sobolev extension from the whole band and a cutoff on
a fixed larger patch. The extension bounds are uniform because the retained depth is fixed and
the outer graphs have uniform Lipschitz charts. This step never requires extending from a band
of total width ϵ.
14.3.3

Reduced evolution on the slab

Cap off the product on the added side to make the spatial manifold boundaryless. Extend the
reference lapse, shift and spatial metric there, preserving positivity of the lapse and of the spatial

## PDF page 76

14 From spatial infinity to a prescribed outgoing cut

76

metric. Denote the physical reference metric so obtained by g0 . With g1 the unknown physical
metric, use the reduced equation
Ric(g1 )ab − ∇g(a1 Cb) = Jab ,

C a = g1ij Γaij (g1 ) − Γaij (g0 ) .
(

)

Here Cb = (g1 )ba C a . Take J = Ric(g0 ) on the cap, cutting it to zero between x = 3ϵ and x = 2ϵ,
and set J = 0 everywhere on the retained side. This changes the reference forcing by O(ϵ3 ) in C 800 .
Indeed a derivative of order l of the cutoff costs O(ϵ−l ), while every derivative of order k ≤ 800
of Ric(g0 ) on the band is O(ϵ803−k ) by vanishing on the retained side and the regularity of the
extension.
Complete the data using the lapse and shift of g0 on λ = 0. The second form fixes the spatial
metric velocities, and C = 0 determines the remaining velocities. These operations are smooth in
the data and first spatial derivatives of the metric and commute with constant changes of units.
Cut the differences off farther inside the cap. The completed data differ by O(ϵ3 ) at level 800, with
the weight of (14.4) on the end.
Write the metric difference in cylinder components as
g1 − g0 = e2z e−γz v.
Continue the two factors smoothly and positively on the compact part. On a unit z-patch divide
lengths first by ez0 and subtract the reference reduced equation. The reference coefficients and
the hyperbolicity bounds are uniform there. In a smooth coefficient difference, factor out the
difference of its arguments by integration along the segment between them. After division by e−γz
the coefficients in the equation for v and their derivatives are uniformly bounded near zero. Indeed
all relative derivatives of the exponential factors are bounded. With unchanged forcing v = 0
would solve the difference equation.
Apply the bounded-time wave estimate of Section 8 at level 750. To see its uniformity and
summability, on each unit patch measure the initial error and the forcing difference on a fixed
enlargement, chosen by the causal speed bound for metrics close to the reference. On a short
time interval the local energy inequality bounds the difference by a constant times these errors.
The constant depends only on the uniform coefficient bounds and geometric margins while the
difference stays small at low orders. The enlargements have bounded overlap. Sum the squares
and iterate on finitely many intervals to reach λ = 1, keeping the low norms small by the same
estimate and Sobolev embedding. Recovering time derivatives from the equation gives
1/2


∑


∥v∥2C 700 ([0,1]×[n,n+1]×S2 ) 

= O(ϵ3 )

n≥n0

and the ordinary C 700 estimate on compact sets. The gain e−γz for the metric difference in local
units is thus retained on the full slab.
Vacuum through the moving face. Flow the outgoing null normals from the displaced edge,
parametrizing by λ. The corresponding reference flow is a regular embedding across the compact
lateral face. Dependence of the geodesic flow and its inverse on the metric and initial normals
gives the new face as x = X1 (λ, θ), with ∥X1 ∥C 600 = O(ϵ3 ). The outflow orientation persists.
For future causal vectors with dλ = 1 the minimum reference x-speed on x = 0 is zero. The minimum depends locally Lipschitz continuously on the metric and position, as one sees by minimizing
over the spatial velocity ellipsoid given by the lapse, shift and spatial metric. Put b(λ) = ϵe−Aλ .
At x = b the minimum actual speed relative to this boundary is at least
(A − C)b − Cϵ3 .

## PDF page 77

14 From spatial infinity to a prescribed outgoing cut

77

Fix A > C before choosing ϵ. For small enough ϵ the bound is positive and X1 < b throughout.
Inside this boundary J = 0, and the initial constraints hold. The contracted Bianchi identity gives
a homogeneous wave equation for C there. Its initial value is zero by completion and its normal
derivative vanishes by the vacuum constraints. Outflow and bounded propagation speed imply
C = 0 throughout the region, so the metric there is vacuum.
If the extended pair is close as above but its vacuum margin is narrower, set ξ = x − X1 (λ, θ).
On ξ = 0 the minimum actual ξ-speed is exactly zero. At ξ = b0 e−Aλ the same argument now
gives the lower bound (A − C)b0 e−Aλ . Take b0 ≤ ϵ inside the actual initial margin. This region
still lies in x < 2ϵ near the face, so the gauge argument applies, with A increased at the outset if
needed. Narrowing the vacuum region in this way does not change the estimates for the reduced
solution on the fixed slab.
14.3.4

Matching the cut

When the cut already bounds an earlier vacuum solution, local geometric uniqueness identifies
the germs on the constrained part of the cut. If the earlier continuation beyond the edge was
unconstrained, use Gaussian normal coordinates based on the common marking. The metric jets
agree on the interior of the retained cut and hence up to its edge by continuity. The outgoing
branch is fixed by its orientation there. Its generator jets from the two sides agree by the geodesic
equation. Thus the joined metric and face have the available classical regularity on the retained
side through the edge.
14.3.5

Optical data on the gate

Start from the reference gate labels. The new intersection sphere is a small graph in u, θ. Subtract
its displacement in u with a fixed compact cutoff equal to one near that sphere, retain θ, and
put y = Yg /|u| on the gate. These operations take place in a fixed chart of the reduced solution.
Restrict to u ≤ um , decreasing um > −1 to lie inside the vacuum region. The label construction
has no cutoff on the scale um + 1.
On the gate, dy = (Yg /u2 ) du tangentially. Both tangential covectors are nonzero. Extend
them by the null roots with du positive and dy negative on the future unit normal. The resulting
covectors are transverse. Solve the eikonal equations locally, carrying the angles along the outgoing
generators. Identify the two families of gate sections by the common u, θ labels. Apply to the
reference screen frame, so identified, the positive symmetric inverse square root of its Gram matrix
in the new section metric. Continue this frame by parallel transport for the projected connection
along the outgoing generators. At u = −1 the outgoing root agrees with the propagated null face
by uniqueness. The same prescriptions used backwards and forwards from the gate give identical
optical and angular coordinates in their common metric germ.
Spacelikeness allows the eikonal and transport equations to determine normal jets successively
from tangential jets. Consequently every field being compared is a smooth function of finitely
many metric and label derivatives. For example, curvature requires two metric derivatives in the
new coordinates, hence at most three derivatives of the coordinate map. The scaled Jacobians
have uniform invertibility margins, and Dy in fixed patch units is bounded below by a positive
multiple of Yg . Division by the conformal factor in the Weyl variable therefore costs only a constant
depending on the chosen gate. The C 700 metric and C 600 graph comparisons yield the stated C 301
bound with right hand side C(Yg )ϵ3 . They give the same bound for the square sum because the
label adjustment vanishes on the end. Taking ϵ small and then imposing the prescribed initial
proximity proves the lemma.
□

## PDF page 78

14 From spatial infinity to a prescribed outgoing cut

78

The outgoing levels sufficiently close to u = −1 can also be followed backwards from the gate to
the initial cut. The central level has a nonsingular generator map. For the transverse variation, its
pairing with an affine generator tangent is nonzero on the gate and constant along the generator by
the null geodesic equation. This proves local invertibility along the entire central face. Compactness
and injectivity there give a product neighborhood, which we may shrink to stay vacuum. Choose a
temporary outer level u = um inside it. With this level excluded the corresponding open extended
cut is Cauchy for the slab up to the gate, in the one-sided sense. Indeed a past causal curve cannot
approach the excluded level from inside since u is nonincreasing to the past near it. Bounded
cylinder speeds exclude escape along the end. Parametrization by λ then gives a past endpoint on
the initial cut for every past-inextendible curve. The same side can now be used in the evolution
beyond the gate.

14.4

Two energy estimates from the gate to null infinity

At the gate the comparison with the reference gains a factor D−γ in units of length D = |u|. We
treat γ = 1/2 and γ = 3/2 together. The difference between the two cases is which components
of curvature we can afford to estimate. As Y = Dy decreases to zero, the incoming direction
becomes tangent to the surfaces of constant Y . The
√ energy on these surfaces therefore controls
the incoming variables only after multiplication by Y . Even with this loss, we must control the
nonlinear terms and propagate the full gain D−γ . A second flux, through the surfaces of constant u,
will give square integrability where the pointwise bound O(Y −1/2 ) alone would allow a logarithmic
divergence.
14.4.1

Weighting the Bianchi pairs

Start in fixed units with the optical system of Lemma 11.1. Recall that S is the Schouten tensor
of the conformal metric h, d is its Weyl tensor divided by y, and di has boost weight 2 − i. A circle
in a tensor slot denotes a screen index. Write
G = (E, F, b, χ, P, ωN , ωscr ),

P = ∇N L.

F = log f,

Here E identifies the round sphere bundle with the screen and is parallel along L for the projected
connection. The useful Ricci coefficients from (11.3) are
k = LF = −ySLL ,

Q = −ySL◦ ,

µ = −yS◦◦ .

The exterior stability theory of Klainerman and Nicolò [31] makes systematic use of weighted
estimates for null components of curvature. Here the weights must accommodate the singular
transverse derivative at y = 0. In each adjacent pair (di , di+1 ) in (11.5), multiply both equations
by the same power of y. This preserves the symmetry of the angular derivatives, since they
annihilate y. In particular each internal component d1 , d2 , d3 has two copies, which may now have
different weights. Keep both copies in the principal part.
Strong decay. For γ = 3/2 the four pair weights are y, 1, 1, 1. Denote the variables differentiated
along N by A, those differentiated along L by B. They are
A = (yd0 , d1 , d2 , d3 , SLL , SL◦ , S◦◦ ),
B = (yd1 , d2 , d3 , d4 , G).

(14.5)

In the algebraic terms take d1 from A and d2 , d3 from B. Since N y = 0 and Ly = −1, the only
product rule correction is −d1 in the equation for L(yd1 ). Outside the first pair, d0 occurs in

## PDF page 79

14 From spatial infinity to a prescribed outgoing cut

79

the Bianchi equations only in a term µd0 in the Ld2 row. This uses yd0 without division. The
Schouten equations involve no d0 , and the transport equations for G use curvature only through
yd and S.
Weak decay. For γ = 1/2 use the pair weights y 2 , y, 1, 1. Multiply the SLL equation by y and
set aside the equation for χ. This gives
A = (y 2 d0 , yd1 , d2 , d3 , ySLL , SL◦ , S◦◦ ),
B = (y 2 d1 , yd2 , d3 , d4 , E, F, b, P, ωN , ωscr ).

(14.6)

In the algebraic terms use the representatives of d0 , d1 , d2 in A and of d3 , d4 in B. The four L
rows acquire the corrections −2yd1 , −d2 , 0, 0. In (11.6) the terms two slots below the differentiated
component that could require division are
yµd0 = −S◦◦ y 2 d0 ,

µd1 = −S◦◦ yd1 ,

with the indicated screen contractions understood. In (11.1) the Schouten square contracts on the
screen, since S(N, ·) = 0. The frame corrections in the N direction do not increase the number
of L slots. In the LP equation the curvature has slots L, N, L, ◦, in which the coefficient of SLL
vanishes. In the screen connection equations the last two curvature slots are screen slots. Thus
the rows for B require neither SLL nor d0 without its weight.
There is one exception among the original outgoing equations. The Riccati equation for χ uses
SLL itself. Writing it as
yLχ = −(y 2 dL◦L◦ + ySLL Id) + y(kχ − χ2 )

(14.7)

eliminates division by y at the expense of a factor y on the derivative. Its right side uses only A, χ
with constant contractions in the transported frame.
Common structure. In both systems the principal coefficients, apart from the coordinate
weights, depend only on B. The algebraic terms in the first two groups have degree at most two
in A and, in the weak system, χ, with coefficients smooth in B, y through y = 0. The incoming
rows have two further properties.
1. Every quadratic in these potentially growing variables has a factor y. In the Schouten equation
this follows from the explicit factor y in the square. In the Bianchi rows use the factors in
Q, µ and the pair weights. In particular, in the weak system the terms involving χdi+2 are, in
order, y 2 χd2 , yχd3 , χd4 . Only the first is quadratic in the potentially growing variables.
2. At the reference boundary the linear coefficients on these variables vanish, with the possible
exception of the coefficient of χ in χd4 in the weak system. Indeed there P = ωN = µ = 0.
In the strong system the Schouten forcing dN aN b uses the outgoing copies of d2 , d3 , d4 . In the
weak system d2 enters that forcing only in the reweighted LL row and thus carries a factor y.
On the silent part of the reference boundary d4 vanishes as well.
These verifications also specify how to extend the algebraic terms to independent unknowns before
proving agreement of the copies.
14.4.2

The equations in local length units

Put t = − log |u|, D = e−t , Y = Dy, and tm = − log |um |. We work on
(t, Y, θ) ∈ (−∞, tm ] × (0, Yg ] × S2

## PDF page 80

14 From spatial infinity to a prescribed outgoing cut

80

with evolution toward smaller Y . First evaluate each field in units of a constant length D by
replacing (u, y, ĝ) by (u/D, Dy, D−2 ĝ). The conformal metric is unchanged as a tensor, the frame
vectors L, N scale by D−1 , D, and b scales by D. Consequently di scales by Di−3 . Now use the
value D = e−t at each point and write the same letters for the rescaled fields. In these variables
the rescaled directions are
L = −∂Y ,

f N = T = ∂t − Y ∂Y + b.

A field with scaling factor D−p acquires the reaction p along T , since T (D−p ) = pD−p . There is
no such change along L. The diagonal entries of p for A are, in the order of (14.5) and (14.6),
γ 0 1 2 3 LL L◦ ◦◦
3/2 2 2 1 0 2
1
0
1/2 1 1 1 0 1
1 0.
In particular p ≤ γ + 1/2 in both rows. This inequality explains the choice of the curvature weights.
After multiplying the incoming equations by f the two groups have the form
T A = f DE B + pA + R,

(14.8)

⊤
−∂Y B = DE
A + H.

Here DE uses the round connection for angular differentiation, and the transpose acts on its real
coefficient matrices. The algebraic terms have the structure just proved, with y replaced by Y . In
the weak system adjoin (14.7) in the rescaled variables.
The reference in these units is uniformly regular through Y = 0. In particular (E, F, b)ref =
(Id, 0, 0) + O(Y ) with tangential derivatives, and fref is bounded above and away from zero. Write
√
w0 = et/2 ,
w1 = e3t/2 ,
w = eγt ,
η = Y + w0 .
The exceptional reference coefficient d4 in the weak system is O(Y +w0 ) with tangential derivatives.
It is O(Y ) for sufficiently negative t by silence and regularity. On the remaining bounded interval
w0 has a positive lower bound. This is the only place in the estimate where early silence enters
directly.
14.4.3

Slice energy, transverse flux and continuation

Use a bar for the comparison fields, initially those of the reference. Define
a = (A − Ā)/w,

h1 = (B − B̄)/w,

ζ = (χ − χ̄)/w

in the weak system.

In the strong system χ is already in B. Set ζ = 0 there in all common estimates. Let Z I denote
∑
a composition of ∂t and the lifted generators of round rotations, and set |v|2J = |I|≤J |Z I v|2 . All
cylinder integrals use dt and round area dΩ. At constant Y put
2

X =

∫

|a|2J ,

2

Z =

∫

|h1 |2J ,

2

U =

∫

|ζ|2J ,

EJ (Y ) = Y (X 2 + U 2 ) + Z 2 .

For the exact reference comparison, Lemma 14.2 makes the normalized gate differences small
in H J+1 for J ≤ 220. Indeed on n ≤ −t ≤ n + 1 the ratio D/en and its reciprocal have uniformly
bounded derivatives. Each change from fixed to pointwise units thus uses bounded multipliers,
including the curvature weights at Yg . Division by w costs at most Ceγn with derivatives. Squaring
and summing gives the assertion.

## PDF page 81

14 From spatial infinity to a prescribed outgoing cut

81

Lemma 14.3 (Energy estimate on the exterior strip). Take J = 220 or J = 150, with reference
bounds through J + 2 orders as above. Take physical data in a neighborhood of the gate, with the
normalized differences there in H J+1 . For sufficiently small Yg and sufficiently small EJ (Yg ), the
solution continues as a physical solution for 0 < Y ≤ Yg and t < tm . It obeys
sup EJ (Y ) + sup
0<Y ≤Yg

∫ Yg ∫

t′ ≤tm 0

S2

∫ Yg ∫

∫

|a(t′ , Y, θ)|2J dΩ dY

+
0

S2

t≤tm

η(|a|2J + |ζ|2J ) + Y −1/2 |h1 |2J dΩ dt dY ≤ C EJ (Yg ).

{

}

(14.9)

The constants can be taken uniform as the upper face is moved toward the early end of the reference
strip.
For the strong estimate one may add to the reference a correction bounded by ϵw0 through J + 2
tangential orders, with ϵ sufficiently small. Let rA , rB be the two residuals of this comparison in
(14.8) after division by w1 . Add
PJ =

∫ Yg ∫
0

t≤tm

∫
S2

w0−1 (|rA |2J + |rB |2J ) dΩ dt dY

(14.10)

to EJ (Yg ) in the smallness condition and on the right of (14.9). For continuation in this version
assume also that the comparison is C J+2 on positive Y intervals and the residuals are locally
J+1
in L1Y Ht,θ
there. The estimate itself applies to an existing solution with the indicated spare
derivative.
Proof. Subtract the comparison from (14.8) before commuting. Principal coefficient differences
act only on known comparison derivatives. They depend on B alone and after division by w are
smooth in h1 , w and the comparison fields. Since T w = γw, the incoming reaction becomes p − γ.
Denote a commuted triple by a′ , h′1 , ζ ′ . With rA = rB = 0 for the reference comparison, the
equations take the form
T a′ = f DE h′1 + (p − γ)a′ + ea − Z I rA ,
⊤ ′
−∂Y h′1 = DE
a + eh − Z I rB ,

−Y ∂Y ζ ′ = eζ .
In the strong system omit the third equation. Work first on a positive Y interval where
√
Y (X + U ) + Z ≤ β
for small β. Sobolev embedding keeps the principal coefficients in a fixed regular range there.
Commutators. For a constant M ≥ 1 to be chosen, partition t ≤ tm into intervals of length
1/M . Temporarily use X, Z, U for the norms on one such interval times the sphere, set R = X + U ,
and use w, w0 at any point of the interval. The errors satisfy
∥ea ∥2 ≤ C{Z + (Y + w0 )R} + CM w(Z 2 + ZR + Y R2 ),
∥eh ∥2 ≤ C(Z + R) + CM w(Z 2 + R2 ),
∥eζ ∥2 ≤ C(X + Y R) + CM wY R2 .
The linear terms use pointwise comparison bounds independent of the interval length. The lifted
rotations commute with the round operators. Consequently only departures from the invariant

## PDF page 82

14 From spatial infinity to a prescribed outgoing cut

82

principal coefficients enter the angular and shift commutators. On the comparison these departures are O(Y ), with an additional O(ϵw0 ) allowed in the strong estimate. In each product of
differentiated differences the total order is at most J + 1 and no factor has order greater than
J. Place the lower derivative factors in L∞ by three-dimensional Sobolev multiplication. At least
one factor w remains after division, also when derivatives fall on w. The constant in this product
estimate may depend on M . The extra Y in the incoming quadratics follows from the equations
above. In the Riccati equation only the term linear in A lacks a factor Y .
A density for the borderline components. The divergence of −Y ∂Y contributes −1 to the
coefficient of the incoming square. For the largest p this cancels 2(p − γ) exactly. To recover a
strictly negative term set
√
(
)
ϖ = exp 2M ( Y − w0 ) .
This density relative to dt dY dΩ is bounded above and away from zero for fixed M . Its ratio
on any one of the chosen intervals at fixed Y is bounded independently of M . The logarithmic
derivatives are
T log ϖ = −M η,
−∂Y log ϖ = −M Y −1/2 .
√
Thus Y provides the outgoing damping, and w0 keeps the incoming damping positive at each
finite t all the way to Y = 0.
Compute the divergence in this density of
|a′ |2 T − f |h′1 |2 ∂Y − ηY |ζ ′ |2 ∂Y .
The angular principal terms cancel after integration by parts on the sphere, up to coefficient
derivatives bounded by CXZ on each interval, with the common density factored out. Including
the reaction, the upper bounds on the coefficients of the three squares are respectively
−M η + C(Y + w0 ),

−M Y −1/2 f + CY −1/2 ,

−η.

Indeed the shift divergence is O(Y + w0 ) by the global bootstrap and the comparison bound.
The F row of the reduced system is exactly LF = k = −Y SLL in moving units. It involves no
Weyl copy, and hence holds before geometric agreement is proved. Even for a comparison with
residual, the reconstructed fields satisfy this row by addition of the comparison equation. Thus
Lf = kf = O(Y −1/2 ) by the same bootstrap. Finally ∂Y (ηY ) ≥ η. The error pairings have factors
2a′ , 2f h′1 , 2ηζ ′ . The damping available on an interval is therefore, up to fixed positive factors,
M ηX 2 + M Y −1/2 Z 2 + ηU 2 .
In CZ(X + U ) spend a small fraction of ηU 2 first, using η −1 ≤ Y −1/2 . The remaining linear errors
are bounded by Cη(X 2 + XU ) + CηY U 2 + CZ 2 . Young’s inequality again absorbs the mixed XU
term using a small fraction of ηU 2 . For the cubic errors, use w ≤ Cw0 ≤ Cη and the bootstrap to
obtain
wZ(Z 2 + R2 ) + wY R3 ≤ Cβ(Z 2 + ηR2 ).
Choose M large enough for the linear bounds, then take β, Yg small enough for the terms with CM
and the remaining Y U 2 loss. In the forced estimate, pairing the residuals with the first two groups
spends a small fraction of the damping and costs at most CPJ after integration, since η ≥ w0 and
√
Y w0 is bounded.

## PDF page 83

14 From spatial infinity to a prescribed outgoing cut

83

The two fluxes. The outward flux density on the lower Y face is
ϖ Y |a′ |2 + f |h′1 |2 + ηY |ζ ′ |2 .
(

)

On the upper t face it is ϖ|a′ |2 , with no factor Y . Sum the estimates on the intervals and over
the derivatives. The left cutoff in t can be removed since all the norms are integrable in square on
compact intervals of positive Y . For a face t = t′ < tm repeat the calculation with the partition
starting at t′ and proceeding to the left. The same constants apply, and the starting
√ flux is bounded
by the full gate norm. This proves the bulk and upper-face estimates and gives Y X + Z ≤ Cδ in
the full cylinder norms, where δ 2 = EJ (Yg ) + PJ and PJ = 0 for the exact reference. The bounds
on integrals down to zero follow by monotone convergence once continuation is proved.
Removing the extra weight on χ. In the weak system the lower-face flux for ζ has an additional factor
η, whose infimum over the cylinder tends to zero with Y . This flux alone does not
√
bound Y U uniformly. Integrating the Riccati equation recovers precisely that bound. √
Use (14.7)
once more in the full cylinder norms, where w is bounded and Lw = 0. Since Y R2 ≤ β Y R, the
error estimate gives
)1/2
( ∑
√
≤ CδY −1/2 + C Y U.
∥eζ ∥22
|I|≤J

Integration of the commuted equation yields
U (Y ) ≤ U (Yg ) + CδY −1/2 + C

∫ Yg

s−1/2 U (s) ds.

Y

The first two terms√are nondecreasing as √
Y decreases. Grönwall’s inequality with the integrable
kernel s−1/2 gives Y U (Y ) ≤ Cδ, since Yg U (Yg ) ≤ δ. This closes the bootstrap also for the
weak weight.
Continuation and agreement with the geometric fields. For Y bounded away from zero
the system is symmetric hyperbolic in time −Y with positive time blocks Y I, f I and, when present,
ηY I. The upper t boundary is outflow. Extend the normalized data across it, using the reference
margin and simultaneous Sobolev extension at orders J, J + 1. At each restart the differences are
extended from the entire half-cylinder. A translated extension operator on a fixed-width collar
has norm independent of tm and the available physical margin. Keep the principal coefficients in
their regular range and continue them beyond the margin preserving symmetry. Local existence
followed by restriction gives a unique solution independent of the extension. The spare derivative
justifies the commuted identities. On compact positive Y intervals its energy estimate is tame.
The coefficients in the top-order estimate are bounded by the order J norm and the comparison
bounds. Thus it persists while the order J norm remains bounded. The strict improvement of the
bootstrap for sufficiently small δ permits continuation to every Y > 0.
Near the gate, uniqueness gives agreement with the physical solution inducing the data. For
y > 0 the changes of unknowns are invertible on the independent copies. Apply Lemma 11.2
successively on the cuts
1
1
+
= constant.
y um − u
Their conormals are strictly positive combinations of du and −dy. Each bounded sublevel is
compact back to the gate because y stays positive, u stays below um , and |u| ≤ Yg /y. If there were
any failure of geometric agreement, the closed set of points with no neighborhood of agreement
would have a first point in this ordering by compactness. Near the gate agreement is already

## PDF page 84

14 From spatial infinity to a prescribed outgoing cut

84

known. At every other point of the first failing level, agreement on the preceding side propagates
across the level by Lemma 11.2, a contradiction. In particular both copies of each Weyl component
represent the same tensor there. No agreement at y = 0 is required to start this argument.

14.5

The metric and curvature on the boundary

We first use the weaker of the two weights. There is a borderline point in passing from the estimate
on Y = const to a trace at Y = 0. The bound O(Y −1/2 ) is integrable, but its square need not be.
The bulk term in Lemma 14.3 supplies the missing integrability.
14.5.1

Traces with the broad weights

Work on a compact interval in u including, if desired, the outgoing margin. Use the groups A, B, χ
of the weaker system in Section 14.4.1. Undoing the scaling and subtraction of the reference costs
bounded factors on this interval. By the constant-Y estimate and Sobolev embedding,
A, χ = O(Y −1/2 ),

B = O(1)

with more than 200 tangential derivatives. These bounds persist under the derivatives Y ∂Y , ∂t , ∂θ
to total order 200. Indeed the incoming derivative determines Y ∂Y after subtraction of tangential
terms, and for the outgoing derivative we multiply its equation by Y . In each resulting equation
the product of two quantities of size O(Y −1/2 ) carries a factor of Y . Applying the same identities
after differentiation proves the assertion by induction on the number of normal derivatives. One
extra normal derivative here can cost one tangential derivative. The equations for E, F = log f, b
in Section 11 now give (14.1), since
LE = −χE,

LF = −ySLL ,

Lb = f (Q − P )A eA .

In particular, the two terms controlling the shift have bounded coefficients. In converting these
bounds to (u, y, θ), use
∣
∣
y∂y = Y ∂Y ,
D∂u ∣y = ∂t ∣Y − Y ∂Y .
The same induction on the whole half-cylinder before undoing the scaling preserves the small factor
D−1/2 in the differences from the reference. For example, the difference of the scaled shifts Db is
O(D−1/2 ), also after angular and Y ∂Y derivatives.
On compact t-intervals the damping weight in the bulk estimate is bounded below. Consequently
A, χ and their tangential derivatives are square integrable in (Y, t, θ). This holds also with conormal
derivatives to total order 110. In the induction just used, put one singular factor in L2 , estimating
the other pointwise with the accompanying power of Y . Terms in the outgoing equations for B
before multiplication by Y are at worst quadratic in these singular factors. They are integrable.
Change variables in the integral to (y, u, θ). On the compact band the Jacobian and its inverse
are bounded. Now take tangential Sobolev embedding at fixed y. This gives L2 (dy) bounds with
supremum over (u, θ) on the singular factors and their tangential derivatives through order 100,
and integrable bounds in the same variables on the outgoing right sides. In particular B has
continuous traces, and the metric equations above give (14.2).
√
For a normal segment of length d, Cauchy–Schwarz bounds the metric variation by d times
an L2 norm tending uniformly to zero by absolute continuity of the
√ integral. The tangential
derivatives are bounded. Thus the local modulus of continuity is o( d). Nondegeneracy follows
from uniform closeness of the frame and lapse to the reference.
To normalize the boundary use ∇2h y = −yS and S(N, ·) = 0. Only the LL component of the
Hessian can be unbounded. Removing ψ dy ⊗ dy, where ψ = −ySLL , leaves components of size

## PDF page 85

14 From spatial infinity to a prescribed outgoing cut

85

√
O( y). On each level of y the Lie derivative of the induced metric along N is the restriction of
twice the Hessian. It tends to zero with tangential derivatives. The limiting generator flow is well
defined and differentiable in its initial angle because N = f −1 (∂u + b) has continuous tangential
derivatives at the boundary. It carries section metrics into one another. As u → −∞, the angular
metric there tends to the standard round metric in C 2 , by the scaled difference estimate and the
stationary reference. Thus its Gauss curvature is one on every section. These are smooth enough
metrics on spheres, hence are isometric to the unit round sphere. This also gives a C 1 identification
with the sky of directions at any one section. The bounds on N u = f −1 give infinite past range
for the parameter of N/c.
14.5.2

The extra derivative with rest-frame smallness

Use the strong groups of Section 14.4.1. In this system χ belongs to the bounded group B. With the
same differentiation argument we have A, Y ∂Y A = O(Y −1/2 ) locally, with tangential derivatives.
The outgoing equations for χ, P have at worst linear singular terms. Therefore
Lχ, LP = O(y −1/2 ),

√
yS = O( y),

∂y (yS) = O(y −1/2 ).

The equations for E, F, b then give bounded first derivatives and second derivatives of size O(y −1/2 ).
Integration gives C 1,1/2 regularity across the full range of cuts, with vanishing Hessian of y at the
boundary.
The strong bulk estimate also gives A, Y ∂Y A locally in L2 (dy) with tangential supremum norms,
by precisely the change of variables used for (14.2). Thus the preceding bounds on Lχ, LP, ∂y (yS)
improve to square integrability. Second derivatives√and conformal curvature are locally square
integrable. The modulus of the first derivatives is o( d).
Corollary 14.4 (Curvature at null infinity). Measure the physical Weyl components in the frame
(y 2 L, N, yeA )/c, with the indexing of Section 11. Under the broad estimate, Ψ0 , Ψ1 , Ψ2 = o(y 5/2 ) on
compact bands, and Ψ3 /y 2 , Ψ4 /y have continuous limits. Under the rest-frame estimate, Ψ0 , Ψ1 =
o(y 7/2 ), and Ψ2 /y 3 also has a continuous limit. With γ = 1/2 in the first case and 3/2 in the
second, the radiation component of the rescaled Weyl tensor at the early end satisfies
d4 = o(D

−1−γ

∫ −1 ∫

),
−∞

S2

|u|1+2γ |d4 |2 dθ du < ∞.

Proof. In either grouping, yA vanishes at the boundary and its normal derivative is square inte√
grable with tangential supremum. Hence yA = o( y). Conformal covariance and the frame boost
give Ψi = c−2 y 5−i di . Use the incoming copies of di until there is an unweighted outgoing copy,
then use continuity of the latter. This gives the two lists of components.
On the stationary part of the reference boundary d4 = 0. Its rescaling factor on the cylinder is
220 the estimate
D, and the weight on the difference contributes Dγ . By weak compactness in Ht,θ
on the outgoing group holds also on its trace, identified by local continuity. The squared norm
of D1+γ d4 on the early half-cylinder therefore gives the stated integral since dt = du/D. Sobolev
embedding on successive unit intervals gives the uniform little-oh bound.

14.6

Causal directions at the boundary

√
A bound on the full connection by C/ y does not control its integral along a curve that lingers
near y = 0. The following refinement uses only the weaker estimate.

## PDF page 86

14 From spatial infinity to a prescribed outgoing cut

86

Lemma 14.5 (Transverse speed in the connection bound). Work in a compact optical chart and
let V be a future causal vector of unit auxiliary length. Put a = −dy(V ). At y > 0,
|Γ| + |∂u,θ Γ| ≤ Cy −1/2 ,

|Γ(N, ·)| ≤ C,

|Γ(V, V )| ≤ C(1 + ay −1/2 ),

|∇2h y(V, V )| ≤ Ca(1 + ay −1/2 ).

The first bound persists through 100 tangential derivatives. For a smooth past timelike flow Φd and
sufficiently small d > 0 we have
|(Φ∗d h − h)(V, V )| ≤ Cd 1 + a/ y + d
(

√

)

also at y = 0, on subcharts where the flow is defined.
Proof. Write V = aL + b0 N + Z, with Z in the screen. Then a, b0 ≥ 0, both are bounded, and
|Z|2h ≤ 2ab0 . In the Hessian estimate of Theorem 14.1 the remainder annihilates N . Its value on
√
(V, V ) is therefore bounded by C y (a + |Z|h )2 . This proves the Hessian bound.
For the connection, lower the upper index with h. Up to bounded terms the array is
2Γijk = (dy)j Hik + (dy)k Hij − (dy)i Hjk ,

H = ∂y h.

From the double null formula and ∂y b = O(1), H(N, ·) = (∂y log f )dy + O(1). Its singular term
cancels upon contraction of the array with N j . The full array and its tangential derivatives obey
the first bound by (14.1) and nondegeneracy. Applying them to the remaining slots aL + Z gives
the stated factor of a.
The flow increases y at
√ a rate bounded above and away from zero. By integration the changes
of f, σ are at most Cd/ y + d, and that of b is at most Cd. Replacing the flow differential by
the identity costs O(d). In the metric formula the variation of f multiplies 2du(V )dy(V ), and
the variation of σ acts on two copies of Z after accounting separately for the change of b. Both
contributions have the factor a.
√
For example, if s is auxiliary arclength on a future causal curve, the integral of a/ y equals the
√
decrease of 2 y. On a transverse part of a geodesic one can instead use y itself as parameter. The
equations for tangential position and affine velocity involve division by the normal velocity. On
compact ranges of velocities bounded away from tangency their derivatives in these state variables
are O(y −1/2 ) through at least 100 orders. Differentiating in the state does not differentiate the
connection in y. We use both observations in Theorem 2.1.
14.6.1

The extended cut is Cauchy

Temporarily exclude the outer side u = um and null infinity. In the far region a past causal curve
from (u0 , y0 , θ0 ) has u ≤ u0 , y ≥ y0 > 0 and |u|y ≤ Yg . It remains in a compact set until it reaches
the gate. Here −Y is temporal, since its differential y du − |u| dy is a positive combination of the
two future-increasing null covectors. Parametrizing by −Y bounds auxiliary speed on this compact
set. A past-inextendible curve must therefore reach the gate. From there the argument at the end
of Section 14.3.5 takes it to the extended initial cut. The cut is Cauchy in the one-sided sense,
and the region recovers the original physical regularity from its data by Sections 8.3 and 8.3.1.
Taking a slightly smaller closed outgoing margin gives the asserted results also on that margin.
This proves Theorem 14.1 apart from the angular model.
In particular, if the extended cut, including its margin, is an open part of a full initial hypersurface with the same data, Theorem 8.3 embeds this region on both sides of u = −1 in the full
Cauchy development. The face is then interior to that development.

## PDF page 87

14 From spatial infinity to a prescribed outgoing cut

87

If the exterior contains the full end of the initial surface Σ, as in Corollary 1.1, attaching
the strip boundary to the full development gives a Hausdorff space. To see this, from points in
the strip with yj → 0 follow the null direction N backwards at constant yj to the gate. There
|uj | = Yg /yj → ∞. By the bounded cylinder speeds on the intervening slab, these gate points have
causal predecessors escaping to infinity on Σ. If the original points converged to a physical event
of the full development, take q strictly to its timelike future. The predecessors would eventually
belong to the compact set J − (q) ∩ Σ, a contradiction. Thus a sequence approaching the new
boundary cannot also converge in the full physical development.
When only the unextended cut is given in a spacetime and its margin is supplied independently,
Cauchy uniqueness on the given cut identifies only the region determined by its data. Whether
u = −1 terminates the spacetime must then be decided separately.

14.7

The effect of the leading angular radiation field

The rest-frame estimate gives an extra derivative of the conformal metric. It requires control at
infinity of the metric after subtraction of its mass term. There is another contribution of order r−1
for which we can recover the same derivative. It is the initial value of a homogeneous linearized
vacuum wave. We will isolate this wave after constructing the solution with the broad estimate.
The coefficient of the wave and the strong norm of the remainder may both be large.
14.7.1

A circle average and its vanishing radial components

Let T increase to the physical future, x be Cartesian coordinates, r = |x|, n = x/r, and z = T /r.
In this subsection B denotes a symmetric trace-free tensor on the unit sphere, represented by
Cartesian components with Bij (ω)ω j = 0. Denote the Dirac mass at zero by δ0 . In the spacelike
wedge |T | < r set
(hB )ij (T, x) =

1
2π

∫
S2

δ0 (T − ω · x) Bij (ω) dSω ,

(hB )0a = 0.

(14.11)

Each integrand satisfies the flat wave equation and has zero trace and divergence. Thus hB solves
the linearized vacuum equations in harmonic gauge. Its spatial Cauchy data at T = 0 are
aB = hB (0, ·),

bB = 12 ∂T hB (0, ·).

Here the notation on the right denotes spatial slots. The lapse and shift variations vanish.
Lemma 14.6 (Radial components of the linear wave). The Cartesian components of rhB are
functions of z, n with endpoint values B(±n) at z = ±1. Up to both endpoints the quantities
rhB ,

rhB (n, ·)
,
1 − z2

rhB (n, n)
(1 − z 2 )2

are smooth for smooth B and of class C 2000 for B ∈ C 5000 .
Proof. Spherical area splits into √
azimuthal angle and d(ω · n). Hence rhB is the normalized circle
average of B(zn+ae), where a = 1 − z 2 and e runs over the unit circle in n⊥ . Near either endpoint
use a regular extension of B off the sphere. The average is even in a, and therefore regular
in a2 .
∫
1
Indeed differentiation in the squared variable acts on even functions by p′ (a)/(2a) = 12 0 p′′ (sa) ds,
costing at most two derivatives each time. This also applies with angular parameters. Evaluation
at a = 0 gives the endpoint values and the vanishing with one radial slot.

## PDF page 88

14 From spatial infinity to a prescribed outgoing cut

88

With two radial slots replace each n inside the average by n−zω = a2 n−zae, using transversality.
The coefficient of a2 is the average of B(±n)(e, e), half the√screen trace, which vanishes. Evenness
then gives a factor a4 . Taylor’s formula in a2 , with z = ± 1 − a2 near either endpoint, gives the
claimed bounds after division.
Definition 14.7 (Angular asymptotic model). We say that (h, k) in the broad class are asymptotically flat with angular model (Model AF) if, near spatial infinity, for some m and B ∈ C 5000 ,
1000
999
(h − hm − aB , k − bB ) ∈ H3/2
× H5/2
,

hm = (1 + m/(2r))4 δ.

Use the decay convention of (1.2). Replacing the isotropic Schwarzschild term hm by (1 + 2m/r)δ
does not affect membership, since the difference is O(r−2 ) with scaled derivatives. For the condition
at all orders, require the same m and a single smooth B at every order j ≥ 1000 in place of 1000,
with second index of regularity j − 1.
The ADM energy is still m, since aB has zero trace and divergence. We impose the vacuum
constraints on the full pair. The strong norm of the remainder need only be finite.
Proposition 14.8 (Boundary regularity with angular radiation). For Model AF data under the
broad smallness hypothesis of Theorem 14.1, the conformal metric is C 1,1/2 up to null infinity
through the final cut, and ∇2h y = 0 there. The additional asymptotic condition involves no smallness
threshold.
14.7.2

Separating the linear field on the gate

We prove the proposition in four steps. First keep the geometric construction giving the solution
of the broad estimate. Its mass normalization merely rescales B. Far enough along the gate
its labels are exactly those of the reference. Linearize the gate prescriptions of Section 14.3.5 at
the flat spherical chart in the direction hB , keeping the labels on the gate fixed and varying the
frame by the prescribed symmetric orthonormalization. In local length units the resulting linear
term is OB (D−1 ). We claim that after subtracting it and the reference, the data for the strong
system on the gate, multiplied by D3/2 , are square summable on unit cylinder intervals through
200 derivatives.
To see this, compare in the middle slab with the reference plus hB expressed in Schwarzschild
time and isotropic Cartesian coordinates. On the tail up to the fixed gate, T /r stays in a compact
subinterval of (−1, 1). In fixed local units on each enlarged unit interval the reference differs from
the flat metric by O(D−1 ) in these coordinates. The reduced equation applied to the comparison
has residual OB (D−2 ). In fact the flat linearization vanishes, the change of coefficients in the
linearization costs O(D−1 ), and the quadratic terms have two factors of size OB (D−1 ).
The same calculation applies to the initial data completion in Section 14.3. The reference
normal is a multiple of ∂T and hB has no normal slots. The linearized gauge vector vanishes
at flat space. The gauge residual on the reference is therefore OB (D−2 ), and solving for the
remaining initial velocities is a smooth operation. Thus the data error consists of the prescribed
square-summable remainder and an OB (D−2 ) error. The bounded-time wave comparison on the
enlarged intervals bounds the scaled metric error through 300 derivatives by these data errors and
the equation residual. After multiplication by D3/2 the bounds are square summable since the
enlarged intervals have bounded overlap.
Changing from the scaled isotropic coordinates to the reference optical chart costs O(D−1 log D)
relative to the flat coordinate change by Section 12.1. Acting on hB , this costs OB (D−2 log D).
Taking the linearization of the gate operation at flat space instead of at the reference costs OB (D−2 )

## PDF page 89

14 From spatial infinity to a prescribed outgoing cut

89

in the optical chart. Both errors are square summable with the prescribed weight. Smooth dependence of the gate variables on a finite number of jets now proves the claim.
14.7.3

The linearized optical functions

Next we continue this linearized comparison to Y = 0. Use the flat coordinates
u = T − r,

r = 1/y − u/2,

y = 2/(T + r),

γB = y 2 hB .

In fixed coordinates the two radial vanishing orders in Lemma 14.6 remove the apparent poles of
γB . For instance γB,yy = y −2 hB (n, n) is regular since 1 − z = −u/r. Also
γB,uu = y 3 F1 (Y, θ)
for a regular F1 , by homogeneity and yr = 1 + Y /2.
In the flat conformal metric ∇u = ∂y and ∇y = ∂u . The linearized eikonal equations with zero
variations of the gate labels give
2∂y u̇ = γB,yy ,

2∂u ẏ = γB,uu .

The first integral is regular. For the second the initial point is u = −Yg /y, which tends to −∞.
Changing variables in this integral gives
ẏ = 21 y 2

∫ Yg

F1 (q, θ) dq.
Y

In particular the conformal scale variation 2ẏ/y is regular. Inversion of the metric and first differentiation now give a regular variation of the outgoing vector. Transport along ∂y gives regular
angular and screen frame variations with the chosen gate values. Expressing the fields at fixed optical labels also subtracts the Lie derivative of the background tensors by the coordinate variation,
which is regular.
In the strong system the first component yd0 uses ordinary conformal curvature. Each di with
i > 0 can be represented with an N slot, so the identity in Section 11,
dabcN = −(∇a Sbc − ∇b Sac ),
gives its variation without division by y. All the optical equations hold to first order by the vacuum
identities. Indeed on compact physical patches the metric obtained by adding λhB to Minkowski
has Ricci tensor O(λ2 ) with derivatives, which suffices for differentiating those identities at λ = 0.
In local length units the formulas, including the gate limits of integration, are identical, with an
overall D−1 factor on the linear variation by homogeneity. The result is a solution of the strong
system linearized at the flat fields, bounded in these units through 300 derivatives by CB D−1 .
14.7.4

The stronger estimate on an early strip

For the third step add this linearized solution to the reference in (14.8). The reference approaches
the flat fields at rate O(D−1 ) through the required orders up to Y = 0. The residual before
normalization is OB (D−2 ), by the linearized equations and Taylor’s formula. On t ≤ t∗ the
correction is bounded by CB et∗ /2 w0 , with w0 = et/2 . After division by w1 = e3t/2 , the residuals
obey |rA |151 + |rB |151 ≤ CB et/2 . In particular
′
P150 ≤ CB
Yg et∗ /2 .

## PDF page 90

15 Stability of completeness to the past

90

The square-summability on the gate also gives arbitrarily small normalized gate energy by decreasing t∗ . We may now apply the forced estimate of Lemma 14.3 with J = 150. The gate depth
was fixed from the reference. Only the position of the upper cut t∗ depends on the size of the
asymptotic coefficient and the remainder.
For clarity, on every compact interval of positive Y the existing solution satisfies the strong
system because both systems describe the same physical fields. The broad estimates give bounded
coefficients through at least 180 orders there. Factoring the differences with the comparison gives
a linear system for the normalized errors, with the normalized residual as forcing. Ordinary
symmetric hyperbolic estimates at order 151 on enlarged unit intervals and summation give finite
cylinder norms on this interval. The upper t face remains outflow. Thus the forced estimate applies
directly to this solution. In particular, by the conormal differentiation argument of Section 14.5.1,
on compact bands of the early strip we have
SLL , yd0 = O(y −1/2 )

(14.12)

through 60 conormal derivatives.
14.7.5

Propagation to the last cut

Finally, fix a compact u-band starting in the early strip and extending through the final cut. At
fixed small y propagate only the two bounds in (14.12). In the N equation for SLL , the d2 term
and frame corrections with P are O(y −1/2 ) by the broad bounds. The Schouten square is a screen
contraction multiplied by y. In the N equation for yd0 the coefficient of yd0 is bounded. The
forcing, including angular derivatives of yd1 , is O(y −1/2 ). In particular, yχd2 is bounded since
each of χ, d2 is O(y −1/2 ). Dividing by N u gives transport on an interval of bounded length with
bounded angular speed and bounded angular derivatives of the speed. Integration propagates the
two estimates. Commuting with angular derivatives and y∂y gives the same bounds by induction,
and the equations recover u-derivatives.
In the Riccati Equation (14.7), divide by y. The forcing is now O(y −1/2 ). In χ2 keep one
factor as a coefficient estimated by the broad bound Cy −1/2 , which is integrable. Integration from
positive y gives bounded χ. Differentiated equations give the same bound, first tangentially and
√
then conormally. Consequently Lχ, LP = O(y −1/2 ) with tangential derivatives, and yS = O( y)
conormally in every component. As in Section 14.5, the second metric derivatives are O(y −1/2 )
and the Hessian of y vanishes on the boundary. This proves Proposition 14.8 and completes
Theorem 14.1.

15

Stability of completeness to the past

Smallness in the norm (1.1) gives no high-order control of the perturbed conformal geometry near
spatial infinity. The regular past cone of the reference nevertheless supplies a dispersive coordinate
description of that metric at large times. Throughout this section time increases toward the
physical past. We use the reference to solve two problems, one outside a late outgoing cone
and one inside it. All second fundamental forms in the evolution are taken with this reversed
orientation.
Theorem 15.1 (Stability of past completeness). Suppose vacuum data on R3 admit a regular
past leg of order 5000 in the sense of Definition 10.1. There is a neighborhood of these data in the
constraint space at level 1000 of (1.1) throughout which the maximal globally hyperbolic development
is past timelike and null geodesically complete.

## PDF page 91

15 Stability of completeness to the past

91

The perturbation need not have a stationary end or preserve the leading asymptotic terms of
either fundamental form. Nor do we claim that its past conformal boundary is smooth. In the
exterior we will obtain a Bondi chart in which the perturbation may decay as slowly as r−.498 but
its derivative in Bondi time decays as r−1 . Lemma 15.3 gives this estimate along the cone. In its
interior we extend the slow part of the exterior field as a prescribed background. Its Ricci tensor
need not vanish. We show that its only borderline component has the same null direction as the
only quadratic interaction that prevents a uniform bound for the full wave energy. Projecting away
that component gives a bounded second energy at the same derivative order. This is how the two
regions fit together.
We use the vector fields and weighted wave estimates of Lindblad and Rodnianski [34]. Luk and
Oh [35] study stability of large dispersive backgrounds for the Einstein–scalar field system. We
give the interior estimates here in order to account for the slowly decaying field entering through
the cone.

15.1

A dispersive chart for the reference past

Orient time on the past leg toward i− . In this orientation the radiation travels out to I − . We need
a time coordinate that is zero on the initial surface and for which t − |x| follows the radiation. The
Schwarzschild time delay grows logarithmically with radius. To keep a bounded interval of Bondi
times in a bounded interval of t − |x|, we absorb this delay by changing time and radius together.
Proposition 15.2 (Coordinates on the reference past). A regular past leg of order 5000 in Definition 10.1 has physical coordinates (t, x) onto [0, ∞) × R3 , with t temporal and the initial surface
at t = 0. Write g 0 for the physical metric in these coordinates, m for the Minkowski metric, and
put
H = g 0 − m,
r = |x|,
u = t − r,
S = t + r.
There is a δ > 0 such that, for S sufficiently large, the following estimates hold on Cartesian
components through order 300.
1. For |u| ≤ δS, (u, r, x/r) are Bondi coordinates with area radius r. Here HLL = HLA = 0 for
L = ∂t + ∂r |t and every vector A tangent to the coordinate spheres. We have H = O(S −1 ) also
after products of
⟨u⟩∂u |r ,

r∂r |u ,

smooth fields on the unit sphere,

⟨u⟩ = (1 + u2 )1/2 .

(15.1)

2. For every fixed η > 0,
{
k

|∂ H| ≤ Cη,k

S −2−k ,
S −1−k log S,

u ≥ ηS,
−u ≥ ηS,

0 ≤ k ≤ 300,

where ∂ denotes Cartesian spacetime differentiation.
For all sufficiently negative u, the entire region from the initial surface out to null infinity is
Schwarzschild. There u is optical, the angles x/r are constant on its null rays, and the Bondi
coefficients in the area radius are independent of u. On the initial end, x differs from the isotropic
coordinates by O(log r) with the same bound after up to 300 derivatives in units of r.
We prove the proposition by constructing the chart first near the ideal boundary. Only the
extension over a compact physical region will use the global temporal function. In the local chart
construction, regularity of the remainders up to the boundary will mean at least 500 continuous
derivatives away from i0 and the vertex.

## PDF page 92

15 Stability of completeness to the past

15.1.1

92

Round cuts and the area coordinate

By (10.3), the Hessian of the scale on I − is pure trace. Its gradient therefore transports the
conformal class of the angular metric. Carry the angles θ of the stationary end along the generators.
Choose a conformal representative on the punctured boundary in which the angular metric is the
unit round metric q in these labels. Its Lie derivative along the scale gradient N vanishes, so
the angular Hessian vanishes. Pure trace then gives vanishing of the full Hessian there. In this
normalization a Bondi time solves N u = 1. We fix its additive function of angle at i− below.
For any such choice of u, follow the transverse null normals of its cuts into the physical spacetime, keeping u, θ constant. Locally this gives null hypersurfaces, since the geodesic tangent stays
orthogonal to the variations tangent to the cut. Prescribe the area coordinate rB by requiring an2 dµ for the physical metric ĝ [5]. In any representative (g, Ω) near a regular
gular area density rB
q
cut, the resulting defining function is
−1
y = rB
=Ω

(

det q
det gAB

)1/4

.

Here the angular block can be computed at fixed transverse geodesic parameter, since adding
multiples of the ray tangent to the angular vectors leaves it unchanged. Thus y is regular and
transverse, and h = y 2 ĝ has the prescribed round normalization on the boundary. In (u, y, θ) we
have
hyy = hyA = 0,
huy = 1 + O(y 2 ),
huA = O(y 2 ),
(15.2)
huu = −y 2 + O(y 3 ), hAB = qAB + O(y), det hAB = det qAB .
The angular indices in this formula refer to any regular sphere chart. On compact cut intervals
the remainders divided by the displayed powers of y are regular up to the boundary.
Indeed ∇h y = N = ∂u there. The boundary Hessian still vanishes by the same round-metric
argument. The yy, yA, yu entries of Γyαβ = 0 at the boundary give ∂y huy = ∂y huA = ∂y huu = 0.
Matrix inversion now gives ∇h y = ∂u + O(y 2 ). Consequently the angular trace of ∇2h y = 12 L∇h y h
is O(y 2 ), by the determinant identity. For the Schouten tensor P of h, q AB PAB = 1 at the
boundary. In fact the null second form along N vanishes, so the Gauss equation identifies the
ambient angular sectional curvature with the unit curvature of the cut. The Weyl tensor vanishes
there by regularity of the divided Weyl field. Tracing (10.3) for (h, y) in the angular directions
therefore gives 2s = y + O(y 2 ). Hence hyy = 2sy = y 2 + O(y 3 ), which gives the asserted quadratic
term in huu .
15.1.2

Normalization at timelike infinity

Use a representative regular at i− and normal coordinates z = (z 0 , z⃗) centered there, with z 0 < 0
on approach. At the vertex dΩ = ds = 0 and ∇2 Ω = sg by (10.3). The Morse condition and
positivity inside the cone fix the sign of s. A constant rescaling and an orthonormal frame give
g = m + O(|z|2 ),

Ω = Q(z) + O(|z|4 ),

Q(z) = (z 0 )2 − |⃗z|2 .

The cubic term vanishes by differentiating the Hessian equation at the vertex. Along a null geodesic
from the vertex the same equation is a homogeneous second-order ODE for Ω with zero initial jet.
Thus the local boundary cone is exactly Q = 0 in these coordinates.
On an annulus |z| ≍ d, use w = z/d and the conformal pair (d−2 g, d−2 Ω), pulled back by
z = dw. Its physical metric is d2 ĝ. Taylor’s formula gives O(d2 ) proximity to (m, Q(w)) through

## PDF page 93

15 Stability of completeness to the past

93

1000 derivatives on fixed w annuli. In the flat model the physical coordinates and retarded time
are
(−z 0 , z⃗)
1
(t∗ , x∗ ) =
,
u∗ = t∗ − |x∗ | =
.
0
Q(z)
−z + |⃗z|
The last formula extends to the punctured cone. The direction z⃗/|⃗z| labels its generators. Its round
conformal structure agrees with that of θ, by the annular limit and conformal transport along the
cone. Conformal automorphisms of the round two-sphere are induced by Lorentz transformations
on the null directions. Choose the normal frame so that the two labels agree.
On the cone write z = (−a, aθ), a > 0. The round normalization multiplies the regular scale
by a−1 (1 + O(a2 )), as follows from the angular metric a2 (q + O(a2 )). On the zero set of the scale
its gradient is multiplied by the reciprocal factor. Since ∇g Ω = −2z α ∂z α + O(a3 ) and u∗ = 1/(2a)
there, we have N u∗ = 1+O(a2 ). The error has the same order under a∂a and angular differentiation.
Fix the cuts by
∫
u = u∗ −

∞(

(N u∗ )−1 (v, θ) − 1 dv
)

(15.3)

u∗

near the vertex, where v denotes the value of u∗ . The integrand is O(v −2 ), also under angular and
v∂v derivatives. Thus N u = 1 and u − u∗ = O(d) with scaled derivatives on the annulus. Continue
the cuts by N u = 1 along the generators.
For the rescaled physical metric the Bondi variables are u′ = d u, y ′ = y/d, and θ. The cuts in an
interval 0 < c1 ≤ u′ ≤ c2 < ∞ differ from the flat cuts by O(d2 ) in scaled coordinates. Normalize
the transverse null tangents by fixing their pairing with the generator in the scaled conformal
metric. The data for the transverse geodesic equation then differ from the flat data by O(d2 ). On
a slightly enlarged annulus the geodesic equation and its differentiated equations give the same
comparison on a fixed parameter interval. Passing to y ′ by the determinant formula preserves
it, since the transverse Jacobian for the flat chart is bounded away from zero. Consequently the
charts cover a collar
u ≫ 1,
0 ≤ uy ≤ c∗
for a fixed c∗ > 0, and a neighborhood of the punctured cone of uniform width in units of d.
Intersecting charts have comparable d, since |z| ≍ d throughout each short flow. They are injective
in a common enlarged flow neighborhood by C 1 proximity to the flat chart, and agree by the
geometric prescription.
In the scaled variables the conformal metric (y ′ )2 d2 ĝ satisfies (15.2) with y ′ in place of y. Each
difference from a flat coefficient is O(d2 ) with derivatives. It also vanishes at y ′ = 0 to the order
stated in (15.2). Taylor’s formula in y ′ combines the two estimates, giving O(d2 ) bounds even after
division by the indicated powers of y ′ , through order 500.
15.1.3

The stationary end

Let M be the Schwarzschild mass, R the areal radius and T ≥ 0 the outward static time. Put
R∗ = R + 2M log(R − 2M ) and U = T − R∗ . On the stationary part of null infinity the generator
in round gauge is ∂U , so u = U + c(θ) there. The range of u on each generator is all of R by this
formula and (15.3). On the negative tail, stationary translation carries cuts into cuts and preserves
the prescription for the null rays. Thus the coordinate change extends to a uniform interval in
1/R, and in the original angles ω we have
u = U + c(ω) + O(R−1 ),

θ = ω + O(R−1 ),

rB = R + O(1).

## PDF page 94

15 Stability of completeness to the past

94

The remainders are stationary and regular in (1/R, ω). For the radius, use that yR is regular and
equals one on the boundary. In particular
T = u + rB + 2M log rB + O(1)

(15.4)

with the bounded remainder regular in (1/rB , θ). For U sufficiently negative, T ≥ 0 forces R
uniformly large. In fact R ≳ |U |, and in (10.2)
2ρ =

1
1
+
= O(|U |−1 ),
−U
R + T − 2M log(R − 2M )

|τ | ≤ ρ.

Thus this wedge in the stationary model lies wholly in the prescribed neighborhood of i0 . Hence
the chart extends down to the initial slice on the whole negative tail. On the intervening compact
interval of cuts, a uniform collar follows by transversality and compactness.
15.1.4

Cartesian estimates

In the Bondi chart put t = u + rB , x = rB θ, except near spatial infinity where we use
∆ = χ(−u/rB )(T − u − rB ),

t = u + rB + ∆,

x = (rB + ∆)θ.

(15.5)

Here χ is smooth, zero below 3/10 and one above 6/10. On the end its support lies in the stationary
region. By (15.4), ∆ = O(log rB ) with derivatives in units of rB , so the change is locally invertible.
This gives t = T near the initial slice, t > 0 off it, and t − |x| = u everywhere in the adjusted chart.
On the initial slice, R differs from the isotropic radius by a bounded function regular at inverse
radius zero. The bounds on x in the proposition now follow from the changes of angle and radius.
Near i− , switch from the Bondi Cartesian coordinates to (t∗ , x∗ ) in the interior of the cone.
Interpolate by a smooth cutoff in |⃗z|/|z 0 | on a closed interval strictly below one and sufficiently
near one to lie in the uniform collar. There Q(z) ≍ d2 , and both coordinate maps multiplied by d
differ by O(d2 ) in the scaled variables. Their interpolation is locally invertible by comparison with
flat inversion. On the transition and farther inside, S ≍ d−1 and the annular comparison gives
H = O(d2 ) with each Cartesian derivative gaining d. This interior lies in u ≥ cS for some c > 0,
now writing u = t − r also off the Bondi chart.
On the unmodified Bondi collar r = rB ≍ S. In the coframe du, dr, r dθ the differences from
the flat coefficients are O(y) by (15.2), uniformly on compact cut intervals and on the stationary
tail. Near i− the scaled version gives O(d2 y ′ ) = O(d/r) instead. Indeed the coframe for the scaled
physical metric is d times the original one, so the coefficients being compared are the same. All
these estimates hold under (15.1), since on a vertex annulus the rescaled cut value u′ = d u is
bounded above and below by positive constants, and r∂r |u = −y ′ ∂y′ . Conversion to Cartesian
components uses only smooth angular coefficients. The exact zeros follow from hyy = hyA = 0.
For clarity, the Cartesian derivatives on this collar are
∂t = ∂u |r ,

∂xi = θi (∂r |u − ∂u |r ) + r−1 Di ,

Di = (∇q θi )A ∂θA .

Translations thus gain ⟨u⟩−1 , while L and unit angular derivatives gain r−1 . Rotations, boosts
and scaling have bounded coefficients in (15.1), also under those derivatives. For instance a boost
is θi (t∂r |u − u∂u |r ) + (t/r)Di . If u ≥ ηS in the collar, d ≍η S −1 , which gives the sharper interior
estimates there. If −u ≥ ηS, each derivative gains S −1 up to constants depending on η. Where
(15.5) acts, −u ≍ r ≍ S and the Jacobian correction is O(S −1 log S) with derivatives in units of S.
Choosing δ smaller than the lower bounds on |u|/S in both modified regions gives the exact Bondi
strip in the proposition. In particular g 0 tends uniformly to m on the end, so dt and ∂t |x are both
timelike there.

## PDF page 95

15 Stability of completeness to the past

15.1.5

95

Extension over the compact region

Choose a bounded temporal function τ0 that vanishes on the initial slice and is positive off it. To
obtain it from Definition 10.1, first take a temporal defining function b in a collar of the compactified
slice. At i0 one can take compactified time minus the graph of T = 0. In (10.2) the graph has
height O(ρ2 | log ρ|) and slope O(ρ| log ρ|) in the compactified radius ρ. Thus C 1 regularity suffices
at this point, and the defining function is regular elsewhere on the physical collar. Local defining
functions patch by a partition of unity since on the slice their gradients are positive multiples
of one another. Shift the given bounded temporal function to a positive function f > b in the
collar. Interpolate there by (1 − λ(b))b + λ(b)f , with λ nondecreasing from zero to one. The cutoff
contributes (f − b)λ′ (b) db, so the interpolation is temporal.
On the end the ratio t/τ0 extends across the physical initial slice by division of two defining
functions. It tends to infinity at the ideal boundary. Indeed t diverges at the vertex and on
approach to a regular cut. At i0 it diverges if T diverges, since t = T for −u/rB ≥ 6/10 and t ≳ rB
otherwise. For bounded T we have t = T , and (10.2) gives ∂T (τ, ρ) = O(R−2 ). The bounded first
derivatives of b thus give ∂T τ0 = o(1) uniformly as R → ∞. Integration from T = 0 proves the
ratio assertion in this last case.
On the end average max(t, aCτ0 ) against a smooth probability density in a supported near one
and of mean one. For large C this equals Cτ0 near the compact inner interface and extends by Cτ0
inside. Outside a larger compact set it equals t. The averaged function has nonnegative partial
derivatives in its two temporal arguments, never both zero. Factoring out τ0 shows regularity
through the physical initial surface. Denote the resulting global time again by t.
The unchanged end map is proper over the exterior of a large closed half-ball in the target.
Escape to the ideal boundary forces t + r → ∞, and the image of the inner interface is bounded.
Local invertibility, also at the initial boundary, therefore gives a covering of the connected exterior.
It has one sheet. Indeed at t = 0 any two preimages of the same large x have isotropic positions
within O(log r) of x. On the segment between them the derivative of the spatial map differs from
the identity by O(r−1 log r), proving injectivity there.
Choose a timelike vector field X with dt(X) = 1, equal to ∂t |x on the unchanged end outside a
larger half-ball. Such a choice follows by convex interpolation with the normalized metric normal
to the time levels. Choose a late slice above this larger half-ball and the compact interior. It
lies wholly in the chart and has spatial image R3 . Propagate its spatial labels along X. In any
bounded time interval escape to infinity is impossible, since x is constant along the flow at large
radius. On compact sets the flow continues up to time zero, where it meets the initial boundary
transversely. It identifies every slice with the late slice, and the labels agree with the original end
labels off a compact set.
Finally, t−r sufficiently negative forces S large and excludes the timelike interior of the inverted
cone. In the remaining end charts t−r is the original optical label, so every such point belongs to the
stationary wedge. The construction retains more than 300 derivatives and proves Proposition 15.2.

15.2

The exterior slab and a gain in decay on its null face

Use the half-space chart of Section 15.1, with t increasing into the physical past. Write r = |x|,
u = t − r, and choose u0 < 0 sufficiently negative. For large R0 the reference metric g 0 is in
stationary Bondi area coordinates on
C = {|u − u0 | ≤ 1, r ≥ R0 }.

## PDF page 96

15 Stability of completeness to the past

96

We will evolve the end first and use a portion of u = u0 as data for the remaining problem. At the
weights of (1.1) the leading perturbation on this cone can decay as slowly as o(r−1/2 ). In the area
coordinates the vacuum equations improve the decay of its time derivative to O(r−1 ).
Lemma 15.3 (Exterior slab). Fix the regular reference of Theorem 15.1. Take u0 and then R0
as above. Given any sufficiently large T0 and any ε > 0, vacuum data sufficiently close to the
reference in (1.1) at order 1000 have a vacuum development on
D = {t ≥ 0} \ {t > T0 , u > u0 }.
The coordinates have regularity C 120 . The surface t = 0 is Cauchy in this slab including the two
outflow faces
B = {t = T0 , u ≥ u0 },
C = {u = u0 , t ≥ T0 }.
The ball B is spacelike and C is null. Every causal geodesic continued towards the physical past
either reaches B ∪ C or has infinite affine length.
Near B the physical metric g is ε-close to g 0 through order 110. There is a vacuum solution
in Bondi area gauge on all of C, agreeing with g on the overlap. For its Cartesian component
differences f = g − g 0 we have
|f | ≤ εr−.498 ,

|∂u f | ≤ εr−1

(15.6)

also after up to 110 derivatives by ∂u , r∂r and smooth angular fields, with (u, r, θ) the independent
variables. Angular bounds use a fixed finite system of fields spanning the tangent planes to the unit
sphere.

C
ne

interior evolution

co

toward the physical past

t

collar
T0

ball B
slab D

0

initial surface

r

Figure 3: The two domains in the reversed time orientation, with angles suppressed. The ball ends
at r = T0 − u0 and the cone continues along t − r = u0 . The slab solution is available on both sides
of the cone in the indicated band. We use it there to construct the background for the interior
wave equation.
Figure 3 shows the two faces and their corner. We prove Lemma 15.3 in three steps. We
propagate the end in double null coordinates, derive (15.6) by radial integration in area coordinates,
and identify the resulting solution with a finite-time evolution on the compact part.
15.2.1

Evolution from the spacelike end

In the reference wedge t ≥ 0, t − r ≤ u0 + 10 use the optical functions of Section 12.1, taking the
outgoing cuts prescribed by Proposition 15.2. Write u′ for this outgoing optical label, which equals

## PDF page 97

15 Stability of completeness to the past

97

t − r throughout the reference wedge. Write R∗ (R) for the tortoise function of Section 15.1.3, and
choose the incoming optical function y by
R∗ (1/y) = 21 (T + R∗ (R)).
Here T, R are static time and Schwarzschild area radius. We take c = 1 in Section 14, so the
conformal metric is y 2 g. Set Y = y|u′ |. The whole wedge in these coordinates is u′ ≤ u0 + 10, 0 <
Y ≤ YA (u′ , θ). Indeed, t = 0 is the graph Y = YA , with YA → 2 through the scaled derivatives
of Section 12.1 as u′ → −∞. For such labels the stationary optical chart extends from the initial
surface to infinity.
The change of cut at infinity is u′ = U +c(θ) in the notation of Section 15.1.3. There yR → 1 and
∂u′ = ∂U . Carry the round angular labels along the transverse null rays and transport the reference
frame by the projected connection from the round frame at infinity. This gives (E, F, b) = (Id, 0, 0)
at Y = 0 in the notation of Lemma 11.1. Also d4 = 0 there. The change of cut fixes the generator
and adds multiples of it to the screen vectors, which cannot change a Weyl component with two
generator slots. In the original Schwarzschild frame only weight zero occurs.
Prescribe the same graph and the same label values there for the perturbed data. Each optical
label restricts to a submersion on the graph. Choose the two null roots close to the reference
ones and transport the angular coordinates. For the frame data, project and orthonormalize
the reference frame on the planes annihilated by the two optical covectors. These planes need
not be tangent to the initial graph. Transport along L = −∂y , transverse to the graph, gives
the remaining frame jets. These operations and the initial-jet construction of Section 14.3.5 are
uniformly bounded on scaled patches. Consequently (1.1) makes the weighted cylinder errors of
Section 14.3 small in square sum through order 270.
Between this graph and the gate Y = Yg , straighten the graph to Y = 2 by a change of time
coordinate equal to the identity for Y ≤ 1. Its scaled derivatives are close to those of the identity, so
the symmetric hyperbolic time matrix stays uniformly positive in the evolution orientation. Divide
the errors by the weight w = |u′ |−1/2 of Section 14.4. On this finite interval the scaled coefficients
are uniformly regular and the upper u′ face is outflow. Ordinary energy and continuation thus give
small weighted square sum at the gate through order 240. Local vacuum Cauchy evolution from
the graph identifies the fields next to it. On the slab where y > 0, use Lemma 11.2 by the compact
sublevel argument at the end of the proof of Lemma 14.3. Here replace um by u0 + 10 and bound
|u′ |y by sup YA . Thus the data on the gate are physical. Apply Lemma 14.3 with J = 220 in the
remaining strip down to Y = 0. The same identification holds throughout its physical interior.
With a margin at the upper u′ face, we have convergence to the reference on compact physical
subsets through order 190. On compact intervals of u′ , tangential convergence extends to y = 0
by the uniform 1/2-Hölder estimates of Section 14.5. Here and below convergence refers to taking
the initial distance to zero.
15.2.2

Time derivatives in Bondi area coordinates

The change of coordinates. On y = 0 select round angles on the cut u′ = u0 by prescribing
the image of one orthonormal frame in the isometry to the unit round sphere. Choose the frame
to converge to its reference value. By geodesic comparison in a finite chain of normal charts the
isometries converge with derivatives. Write n = (y 2 g)−1 dy on y = 0. Transport the angles by n
and solve nu = 1 with u = u0 on the chosen cut. Roundness and convergence of n follow from
Section 14.5. Since n0 u′ = 1 for the reference field n0 , the boundary values of u converge to u′ on
compact bands.

## PDF page 98

15 Stability of completeness to the past

98

On |u′ − u0 | ≤ 5 shoot the transverse null normals to the new cuts into the interior, carrying u
and the angles along them. Choose the initial conformal affine velocity to have pairing one with n,
so its y-component is one. In the geodesic system use y as parameter and keep the affine velocity
among the unknowns. The right-hand sides and their state derivatives on a fixed transverse range
√
are O(y −1/2 ) by the order-200 estimates of Section 14.5. Integration over 0 ≤ y ≤ δ costs O( δ)
in the equations and their successive variations. Away from this interval ordinary continuous
dependence applies. Hence the ray map and its first 171 label derivatives converge on a fixed
thin collar. Its y-derivative in position is a smooth function of the velocity there. This gives C 1
closeness of the coordinate maps. The pairing of an affine tangent with a variation along a cut is
constant and starts at zero, giving orthogonality throughout.
Call derivatives in the labels and by y∂y conormal derivatives. The Jacobian differs from its
√
boundary value by O( y) through 170 such derivatives. The label estimates follow by integration
as above, and the equation supplies the y∂y estimates. The transformed conformal metric has the
same bound. Define the area radius r by requiring physical angular area density r2 dAq , where q
is the round unit metric. Then
√
ρ = 1/r = y(1 + O( y)).
√
In particular ∂y ρ = 1 + O( y), and label derivatives of ρ − y are O(y 3/2 ). The chain rule gives
the same conormal control through 160 orders in (u, ρ, θ), now using ρ∂ρ = −r∂r . At ρ = 0 the
gradient of ρ for ρ2 g is ∂u .
Radial integration. In the Bondi–Sachs form [5, 49] write
g = −e2β (V /r) du2 + 2 du dr + r2 hAB (dθA − U A du)(dθB − U B du),
[

]

det h = det q.

The preceding bounds give h − q, β, U = O(r−1/2 ). All error bounds in the following integrations include conormal derivatives. Use D for the connection of h, D̊ for that of q, and Rh for
the scalar curvature of h. With JA = r4 e−2β hAB ∂r U B , the vacuum hypersurface equations [36,
Equations (28)–(30)] are
1
rβr = 16
|rhr |2h ,
4

∂r JA = 2r ∂r (r
2Vr = e

2β (

−2

(15.7)
2 EF

DA β) − r h

DE (∂r hAF ),

Rh − 2∆h β − 2|Dβ|h + r−2 DA ∂r (r4 U A ) − 21 r4 e−2β |Ur |2h .
2)

(15.8)
(15.9)

Integrate (15.7) from infinity, using β → 0, to get β = O(r−1 ). Now ∂r J = O(r1/2 ). Integrating
from a fixed large radius gives J = O(r3/2 ), hence Ur = O(r−5/2 ). Since U → 0, we get U =
O(r−3/2 ). Finally Vr = 1 + O(r−1/2 ), giving V /r = 1 + O(r−1/2 ) by integration from the fixed
radius.
The extra half power. Set H = rhu . The trace-free evolution equation [36, Equation (32)]
expresses the h-trace-free part of r∂r H in terms of angular and radial conormal derivatives through
order two of h, β, rU, V /r. For instance its radial second derivative term is the trace-free part of
1
2 ∂r (rV hr ). The expression is smooth in these jets and vanishes at the flat values. It is therefore
O(r−1/2 ). Since trh H = 0, differentiation gives trh (r∂r H) = ⟨rhr , H⟩h . Together these yield
|r∂r H| ≤ Cr−1/2 (1 + |H|).
The coefficient is integrable in dr/r. Gronwall’s inequality bounds H, and integrating again gives
a tensor N such that
rhu = N (u, θ) + O(r−1/2 ),
trq N = 0.
(15.10)

## PDF page 99

15 Stability of completeness to the past

99

The differentiated equation has the same integrable coefficient on the highest label derivatives of
H. Induction gives their limits with the same error. The equation then bounds the radial conormal
derivatives of the error.
Differentiate the radial equations in u. Equation (15.7) gives βu = O(r−3/2 ), using the zero
boundary value. In (15.8), hru = −N/r2 + O(r−5/2 ), so
∂r ∂u JA = D̊B NAB + O(r−1/2 ),

∂u JA = r D̊B NAB + O(r1/2 ).

Differentiating the coefficient of Ur in J contributes O(r1/2 ). Solving for Uru and integrating with
Uu → 0 gives
D̊B N AB
∂u U A = −
+ O(r−5/2 )
2r2
with indices raised by q.
In (15.9) two terms of order r−1 could produce a logarithm in Vu . The scalar curvature variation
is r−1 D̊A D̊B N AB + O(r−3/2 ), by the linearized scalar curvature formula at q and trace-freeness.
For any angular vector Z, DA Z A = D̊A Z A by equality of the area densities. Thus the differentiated
shift divergence contributes
r−2 D̊A ∂r (r4 ∂u U A ) = −r−1 D̊A D̊B N AB + O(r−3/2 ).
The terms cancel. All others are O(r−3/2 ), including the variation of r4 |Ur |2h . Hence
Vu = J0 (u, θ) + O(r−1/2 ).

(15.11)

The integrations retain at least 130 conormal derivatives.
In the coframe du, dr, r dθA we obtain


−J0
0

0
0
r∂u g = 
1 B
2 D̊ NAB 0

1 B
2 D̊ NAB

0
NAB



−1/2
),
 + O(r

(15.12)

where the mixed entries stand for a covector and its transpose. Passing to Cartesian components
with t = u + r changes this coframe by a matrix depending only on angle. The metric differs from
the flat metric by O(r−1/2 ). To obtain the small constants in (15.6), first take a fixed radius so large
that the uniform errors in (15.12) for both metrics are small from that radius onwards. Convergence
at this radius makes the leading coefficients close with their label derivatives. Positive-order radial
conormal derivatives annihilate the leading term. This gives smallness of r∂u f throughout the
collar by compact convergence on the remaining finite interval. For r.498 f the uniform tail bound
O(r−.002 ) itself suffices.
15.2.3

Joining the wedge to the compact evolution

Identify the wedge with the reference wedge by the original optical coordinates. Interpolate from
its compactified reference area coordinates to the new ones near infinity, with a cutoff supported in
|u′ − u0 | < 4 and away from the initial surface. Interpolate the angles along short round geodesics.
The change is a boundary-preserving diffeomorphism since it is small in C 1 and supported in a
compact band of the compactification. For R0 sufficiently large it gives the exact new coordinates
on C. Near u′ = u0 + 5 we still have u = t − r = u′ . On compact physical sets convergence holds
through order 125.
At fixed T0 the part of D with u ≥ u0 + 5 is compact. Enlarge it to include a neighborhood
and trace the enlargement back to the initial surface at speeds larger than the reference causal

## PDF page 100

15 Stability of completeness to the past

100

speeds. Those speeds are bounded and t is temporal for the reference. Finite Cauchy stability in
the reference wave gauge gives a vacuum solution on this compact region with the given initial
marking and convergence through order 210.
To compare the two solutions near u′ = u0 + 5, 0 ≤ t ≤ T0 , choose y∗ > 0 so small that the box
y ≥ y∗ ,

u′ ≤ u0 + 8

in the wedge contains a neighborhood of this interface. The box is compact since y|u′ | is bounded.
Both reference characteristic families run back to the initial graph in the box, since u′ decreases
weakly, y increases weakly and u′ − y is temporal. Enlarge the compact evolution to cover a
slightly larger box. The two optical functions there can be constructed from the same initial labels.
For each family the reference ray map has nonsingular inverse and transverse initial intersections.
These properties persist by continuous dependence, and the local inverses close to the reference
agree on overlaps. Transport angles and frames from the common graph as before. We obtain
two solutions of the same symmetric hyperbolic system with identical data. The energy identity
on u′ − y slices gives equality, since both additional faces of the box are outflow. Interpolate the
induced chart change in the compact piece back to the identity away from a wider neighborhood
of the interface and outside the time range needed. This preserves the initial marking.
Take T0 − u0 ≥ R0 . Then C is null outflow by the coordinate construction, and B is spacelike by
compact closeness. A causal curve can cross the interface only in one direction, by monotonicity
of u′ there. Towards the initial surface, a curve in the wedge stays in a compact range away from
infinity by monotonicity and the bound on y|u′ |. The temporal coordinate u′ − y gives endpoints
there, as does t in the compact piece. A curve can be continued towards the initial surface at any
other endpoint. This proves the Cauchy assertion. In the evolution direction, a curve remaining
in the wedge stays in a compact range after adjoining y = 0. By Theorem 2.1 applied with time
orientation reversed, a null geodesic arriving at y = 0 has infinite physical affine length and a
timelike geodesic cannot arrive there. At a physical endpoint it continues unless it has reached
B ∪ C. This proves Lemma 15.3.

15.3

Extending the slowly decaying field

Lemma 15.3 leaves the region
t ≥ T0 ,

u = t − r ≥ u0

to be constructed. Fix u0 . Below we first increase T0 and then decrease the tolerance ϵ of that
lemma. Write S = t + r, q = −u and Q = 1 + |q|. Near the cone, where |u|/S is small, conormal
derivatives are compositions of r∂r at fixed u, ⟨u⟩∂u and angular derivatives. In this subsection
and the interior wave estimates, g 0 and g denote physical metrics, and m is the Minkowski metric
in the reference Cartesian chart.
Use the Bondi area gauge on the reference and the collar. In the coframe du, dr, r dθA take as
variables z the deviations of the uu, ur, uA entries from their flat values and the matrix logarithm of
the angular block relative to the unit round metric. The rr, rA entries are zero and the logarithm
has trace zero. Linear interpolation in these variables preserves the area condition. Choose a
smooth function p on [u0 , ∞) with values in [u0 , u0 + 1], equal to u near u0 and constant for
u ≥ u0 + 1. With a smooth cutoff χ equal to one near zero and supported in the Bondi chart, form
the metric g∗ = m + b using
z∗ (u, r, θ) = z 0 (u, r, θ) + χ(u/S)(z col − z 0 )(p(u), r, θ).

(15.13)

Off this chart set g∗ = g 0 . Take T0 large enough that the sampled radii all lie in the collar
range. Thus g∗ agrees with the exact solution near the cone. Its difference from g 0 is O(ϵS −.498 )
conormally. Apart from the cutoff, the added data become independent of u once p is constant.

## PDF page 101

15 Stability of completeness to the past

101

Lemma 15.4 (Ricci tensor of the extended background). In Cartesian components,
Ric(g∗ ) = A + α du2 ,

|A| ≲ ϵS −2−.498 ,

|α| ≲ ϵS −2 .

Both terms are supported near the cone, with α supported in u ≤ u0 + 2. These bounds hold
conormally through order 100.
Proof. In the transition of χ every derivative gains S −1 since |u| ≍ S. Subtract the vacuum Ricci
tensor of the reference to obtain the bound for A there.
Where χ = 1, group terms by the number of u derivatives in the Bondi formula for Ricci. Terms
with none are r−2 times a smooth function of angle and the two-jet of z∗ in angular and radial
conormal derivatives. Terms with one are of the form r−1 CD∂u z∗ , summed over angular or radial
conormal operators D of order at most one. The coefficients depend smoothly on the same spatial
jets. To see the powers of r, rescale coordinate lengths in the null plane and the physical metric
length unit by the radius at the evaluation point.
Terms with two u derivatives can be computed by holding all other coordinates fixed in the
coordinate components of the metric. This gives
2c(u) du dr + a(u) du2 + 2Bi (u) du dy i + Dij (u) dy i dy j ,

det D = constant.

Translate the angular coordinates y i by functions of u to remove the mixed terms, translate r to
remove the du2 term and set ds = c du. For 2ds dr + Dij (s)dy i dy j the only Ricci component is
Ricss = − 12 ∂s tr(D−1 ∂s D) − 14 tr (D−1 ∂s D)2 .
[

]

The first term vanishes by the area condition. On returning to u, the two-derivative part is therefore
quadratic in ∂u z∗ and proportional to du2 . In particular the composition with p introduces no p′′
term.
On [u0 , u0 + 1] the reference is stationary and z∗ is exactly the collar field evaluated at p(u).
The three groups of terms acquire factors 1, p′ , (p′ )2 , respectively. Subtract p′ times the vacuum
identity at p(u). The one-derivative group cancels. The first group gives the bound for A by
comparison with the stationary vacuum metric. The last group gives the bound for α by the
∂u estimate of Lemma 15.3. Beyond this interval ∂u z∗ = ∂u z 0 while χ = 1. Compare with the
reference again. In the last two groups only coefficients change, by O(ϵS −.498 ), and ∂u z 0 = O(S −1 )
conormally by Proposition 15.2. The entire error satisfies the bound for A. All operations use
at most two derivatives before conormal differentiation. A cutoff before u0 + 2 gives the asserted
decomposition.

15.4

The interior wave equation

For a metric g let
Gi (g) = g ab (∂a gbi − 12 ∂i gab ),

Rij (g) = −2 Ricij (g) + ∂i Gj (g) + ∂j Gi (g).

Then R(g) = Pg g + P (g; ∂g, ∂g) with Pg = g ab ∂a ∂b and P quadratic in first derivatives. Put
g = g∗ + h and solve
R(g) − R(g∗ ) = 2 Ric(g∗ ).
(15.14)
On the ball t = T0 , use the two fundamental forms, lapse and shift of the slab. The second form
determines the velocities of the spatial components. Solve G(g) = G(g∗ ) for the other velocities,
using g 00 < 0. Thus the difference data are small at fixed T0 and vanish near the edge of the ball.

## PDF page 102

15 Stability of completeness to the past

102

Since g∗ equals the collar metric near u = u0 , its Ricci tensor vanishes throughout a fixed strip
along this level. The difference data also vanish in that strip, after narrowing it at fixed T0 if
necessary. For a whole-space Cauchy problem we can therefore extend both the difference data
and the right-hand side regularly by zero. Extend g∗ separately, continuing the collar a little and
cutting off to m beyond it. On finite time intervals this background has bounded derivatives to
spare. Outside the cone the extended right-hand side need not equal twice its Ricci tensor. We
use the wave problem there only to provide a zero extension for h. The quasilinear estimates of
Proposition 8.1 give existence at Sobolev level 80, with continuation under uniform hyperbolicity
and bounded local norms at level 10. One can apply the local estimates on enlarged unit balls,
shrinking the lateral margin faster than the characteristic speeds and identifying the solutions by
uniqueness.
In fact h = 0 for u ≤ u0 + η with a fixed small η > 0. Choose η so that the data and source
vanish there and g∗ has Bondi form near that level. Regard (g −1 − g∗−1 )∂ 2 h as linear of order
zero in h, with coefficients depending on the known solution and its Hessian. The remaining
difference terms are also linear in h, ∂h with regular solution-dependent coefficients. This gives
a homogeneous linear system with principal metric g∗ . The upper u face is null outflow in that
metric. Domain-of-dependence uniqueness gives the assertion on every interval of existence.
In the interior (15.14) reads 2 Ricij (g) = ∂i Hj + ∂j Hi , where H = G(g) − G(g∗ ). The constraints
and H = 0 initially give zero normal derivative of H there by contracting the trace-reversed
equation with the normal. Taking the divergence of that equation gives a homogeneous wave
system for H by the contracted Bianchi identity. The ordinary derivatives in the equation differ
from covariant derivatives by zeroth-order terms in H. The system extends with H = 0 across the
collar, so uniqueness gives H = 0 and vacuum throughout the interior.
15.4.1

Commutations that respect Lorentz weights

Let Z range over translations, rotations, boosts and scaling. Set LZ m = 2σZ m, Z = LZ − 2σZ ,
and hI = Z I h, bI = Z I b for words |I| ≤ N = 60. The metric action defining Z is pullback
by the flow followed by the constant rescaling that fixes m. Both R and G commute with affine
pullback and are unchanged by constant rescaling. Apply a composition of these actions to g, g∗
and differentiate once in each parameter. The resulting commuted equations have the following
structure.
1. The linear gauge expression mab (∂a hI,bi − 21 ∂i hI,ab ) is a sum of products with one ordinary
derivative in total.
2. The source Pg hI is a sum of products with two ordinary derivatives in total, plus twice the
corresponding iterated Lie derivative of Ric(g∗ ). Any difference Hessian in the products has
word length < N .
Here products have smooth bounded coefficients near m, at least two field factors, at least one
from h, and total word length at most |I|. Indeed, differentiating the principal Hessian alone gives
the principal term and an inverse-metric difference acting on a background Hessian. Factor the
latter difference as −g −1 hg∗−1 . All other differences of coefficients factor likewise by smoothness.
After extracting the quadratic terms at m, the coefficients of these terms are constant and Lorentz
′ , where v, v ′ are
equivariant. In particular each quadratic Hessian term contracts v ab with ∂a ∂b vij
commuted fields and indices on v are raised by m.
The commuted Ricci errors retain the decomposition and decay of Lemma 15.4. Indeed on
the support of α one has LZ du = d(Zu) equal to a bounded multiple of du modulo a conormally
O(S −1 ) covector. For boosts Zu is a bounded angular coefficient times u, for scaling it is u, and

## PDF page 103

15 Stability of completeness to the past

103

for translations and rotations it is independent of u. Terms leaving du2 thus satisfy the estimate
for A.

15.5

Two weighted energies

Let L = ∂t + ∂r , L = ∂t − ∂r and let A, A′ denote unit angular vectors. Write ∂¯ for the good
derivatives along L, A. We take Cartesian derivatives first and then evaluate tensor slots in this
frame. The boost weight of a field component counts L minus L on the two metric indices. We shall
project onto the weight-zero components LL, AA′ . They determine the only quadratic interaction
without improved decay. That interaction has weight −2, so it disappears from their own equations.
Let Π extract the weight-zero components multiplied by a smooth cutoff of r/t, zero for r ≤ t/3
and one for r ≥ t/2. For the angular slots use the orthogonal projections of the three Cartesian spatial vectors onto the tangent plane. This gives equivalent angular norms without frame
singularities and |∂ j Π| ≲ S −j . With q = r − t and Q = 1 + |q|, set
{
−.4

W =Q

,

w=

Q1.9
Q−.1

q ≥ 0,
q < 0.

For either λ = w or λ = wW 2 , λ′ ≍ λ/Q and (λ/Q)′ ≳ λ/Q2 almost everywhere in q. For an array
U let
∫ t∫
√
λ ¯ 2
2
Eλ (U ; t) = ∥ λ ∂U (t)∥L2x ,
Fλ (U ; t) =
|∂U | dx dt′ .
Q
T0
For U = (hI )|I|≤N write E = Ew (U ; t), F = Fw (U ; t) and B = EwW 2 (ΠU ; t). Our bootstrap
assumptions are
E(t) + F (t) ≤ atδ ,

B(t) ≤ a,

0 < a ≤ 1,

δ = .01.

(15.15)

All energies at T0 can be made arbitrarily small there by the collar and ball comparison, compact
support of the difference data, and recursion for time derivatives in (15.14).
Work on a possibly truncated time interval [D, 2D] with D ≥ T0 . Put e = aDδ , and use the
norms
∫
√
2
−1
∥f ∥w = ∥ wf ∥L2x ,
∥f ∥[w] = D
∥f (t)∥2w dt.
All integrals with this time normalization run over the interval in question. The support of h lies
in q ≤ −u0 , where S ≍ D. All constants below are uniform in D, T0 , a for sufficiently large T0 .
They may depend on u0 and the reference.
15.5.1

Decay and the positive weights

In estimating products we use the normalized factors
v/Q,

∂v,

Q∂ 2 v,

v = hI or bI .

For Hessians of hI require |I| ≤ N − 1. We call a component strong if it has a good derivative
slot or if, for the first two types, it has positive field weight. A factor is of low order if it is a
background factor or |I| ≤ N/2.
Lemma 15.5 (Estimates for the commuted fields). Assume (15.15). On q ≤ −u0 we have the
following bounds.

## PDF page 104

15 Stability of completeness to the past

104

1. For each low-order factor f let d = 1 on the background and d = e on the difference. Then
|f | ≲ dD−1 W and |fstrong | ≲ dD−1−.10 . For bI /Q replace the first bound by |bI | ≲ D−.498 ,
keeping the strong bound.
2. Each difference factor satisfies ∥f ∥w ≲ e and ∥W fstrong ∥[w] ≲ eD−.3 . On weight-zero components,
∥W (∂hI )0 ∥w ≲ B(t) + eD−.4 .
3. For the inverse background difference g∗−1 − m−1 and each of its commutations induced by the
metric action, denoting the resulting tensor by C, we have
|C| ≲ D−.498 ,

|C(dq, dq)| ≲ QD−1−.498 .

Proof. Background. Away from the cone Q ≍ D and each physical derivative gains D−1 by scaled
comparison in Proposition 15.2 and (15.13). Near the cone,
b = O(S −.498 ),

∂b = O(S −1 W )

conormally. Indeed the good derivatives gain S −1 . For ∂u use Lemma 15.3 where p varies and
Q is bounded, and the reference bound O(S −1 Q−1 ) where p is constant. In the cutoff transition
Q ≍ S. Passing back to Cartesian components preserves the estimates. Each Z is a bounded
combination of conormal derivatives with conormally bounded coefficients. Its commutator with
Cartesian derivatives and its action on the coordinate frame have constant coefficients. Thus the
bounds persist for bI , with another factor Q−1 for one more ordinary derivative. A good slot gives
O(S −1−.498 ) for the gradient and O(QW S −2 ) for the normalized Hessian.
Bondi gauge implies bLL = bLA = 0. For each Z, [Z, L] is proportional to L modulo O(Q/S).
This is exact for scaling and rotations. Translations cost O(1/r) and the angular term for a boost
is proportional to (t − r)/r. By conformality the L component of [Z, A] is also O(Q/S) in regular
angular patches. Induction gives conormal O(QS −1−.498 ) bounds for (bI )LL , (bI )LA . An ordinary
derivative gains Q−1 , and differentiating the frame costs O(1/r) times the full tensor. This proves
the positive-weight bounds. Since g∗ (L, ·) is proportional to m(L, ·), the same two zeros hold for
the inverse difference after lowering its indices with m. This lowering intertwines the normalized
actions because they fix m. Applying the bracket argument again proves the inverse estimate,
since m−1 dq = L.
Slice estimates. For either weight, integrating (λ/Q)′ by parts in r gives
√
√
∥ λ v/Q∥2 ≲ ∥ λ ∂r v∥2
for any difference component, also in frames constant on radial half-lines. The derivative of r2 has
the favorable sign and v vanishes for sufficiently large r at each t. For scalar fields f and Cartesian
components of hI we also have
Q|∂f | + S| ¯
∂f | ≲

∑
Z

|Zf |,

∑
Z

|Z∂hI | ≲

∑

|∂hJ |.

(15.16)

|J|≤|I|+1

Scaling and the radial boost give SL and (t − r)L. For angular derivatives use rotations at r ≳ S
and boosts for r ≪ S. Translations supply the unit in Q. These estimates prove the slice bound
for all difference factors. A good Hessian slot gains Q/S with W Q/S ≲ D−.4 . For good gradients,
¯ I ∥[w] ≲ eD−1/2 . Interpolating with the slice bound gives a
the spacetime integral gives ∥Q−1/2 ∂h
−.4
gain D
at weight W . Recovering W (∂hI )0 from W ∂(ΠhI ) costs O(W/S)hI plus a term where
Q ≍ S. The two errors cost O(eD−.4 ).

## PDF page 105

15 Stability of completeness to the past

105

Pointwise decay. As in the weighted Klainerman–Sobolev estimate [34, Appendix C], we have,
for low orders and several further commutations,
|∂hI | + |hI |/Q ≲ eS −1 Q−1/2 w−1/2 ≲ eD−1 W.
Indeed for r ≳ S take a patch of fixed small angular size and radial size a small multiple of Q at
its center. For r ≪ S take a small Cartesian ball in units of S. The volume is comparable to S 2 Q,
and on either patch the weights are comparable to their central values. Apply Sobolev embedding
with two spatial derivatives in scaled coordinates, freezing also the divisor Q. For derivatives on
scale Q use (15.16) twice, commuting through the first derivative. For angular derivatives use
rotations, which commute with ∂r . This proves the estimate from the slice bounds through two
further orders. Equation (15.16) gives the same estimate for the normalized Hessian and the extra
factor Q/S for good derivative slots. In particular |h| + |b| ≲ D−.39 .
Gauge. In the i = L, A equations the linear gauge expression reduces, modulo good derivatives,
to − 12 (∂L hI )Li . Here the derivative still acts on Cartesian components before contraction. A
product of n factors in the commuted gauge equation is Qn−1 times normalized factors. Put a
longest-word difference factor in L2w . The remaining factors are low, and each multiplied by Q
costs O(D−.39 ), even for bI /Q. Thus the product costs O(eD−.39 ) in L2w . At low orders it costs
O(eD−1−.39 ) pointwise by using a difference factor without the multiplier Q. The good-derivative
bounds now prove the strong gradient estimates, and the Hardy inequality with λ = wW 2 gives
the weighted estimate for the positive components of hI /Q. For their pointwise bound, integrate
the radial derivative inward from q = −u0 , where hI = 0. The frame is fixed on this radial line and
the distance of integration is at most C(u0 )Q. The positive gradient bound O(eD−1−.39 ) therefore
suffices.
15.5.2

The borderline source

Lemma 15.6 (Commuted sources). Under (15.15), for every |I| ≤ N ,
D∥Pg hI ∥[w] ≲ eD−.08 + (1 + e) sup B + ϵ,
D∥W Pg (ΠhI )∥[w] ≲ eD−.08 + ϵD−.048 .
The supremum is over the current time interval.
Proof. When a positive number of parameter derivatives in Section 15.4.1 fall on the inverse metric
multiplying a difference Hessian, separate the corresponding derivative of the background inverse.
Keep this entire coefficient together, since an undifferentiated background may decay more slowly
than a difference field. In the resulting C ab ∂a ∂b hI ′ we have |I ′ | < N . For two bad derivative slots
the coefficient is a multiple of C(dq, dq), bounded by CQD−1−.498 in absolute value by Lemma 15.5.
For a good derivative slot use
∥(∂ 2 hI ′ )one good ∥w ≲ eD−1
by (15.16), together with O(D−.498 ) for the coefficient. Both contributions cost O(eD−1−.498 )
before multiplication by D.
In a remaining product of n factors, normalization contributes Qn−2 . Put a difference factor of
greatest word length in L2w . For n ≥ 3 one of the other factors has the ordinary pointwise bound
of Lemma 15.5. Indeed, use a differentiated factor if available. If both derivatives fell on the
difference in L2w , another difference is present by the preceding separation. The chosen pointwise
factor multiplied by D costs O(1 + e). Each of the n − 2 others multiplied by Q costs O(D−.39 ).
Thus these products contribute O(eD−.08 ) or less.

## PDF page 106

15 Stability of completeness to the past

106

For n = 2 the remaining products have no undifferentiated background. Indeed the term with an
undifferentiated background multiplying a difference Hessian was included in the separated inverse
coefficient. A background Hessian has the ordinary low-order estimate. A strong component
suffices. If it is used in L2 , the other factor supplies D−1 (1 + e)W and the spacetime bound gains
D−.3 . If used pointwise it costs O((1 + e)D−1−.10 ). These estimates include all remaining Hessian
terms, since two bad derivative slots contract with a strong LL coefficient.
For two gradients use Lorentz equivariance under L ↦→ ρL, L ↦→ ρ−1 L. The sum of the input
boost weights, now counting derivative slots as well, equals the output weight. If neither input
is strong, both derivative slots have weight −1 and both field weights are nonpositive. Since the
least possible output weight is −2, the only remaining interaction is
(∂L v)0 (∂L v ′ )0

−→

LL.

It vanishes after projection. In the full equation the low input supplies D−1 (1 + e)W , and the
weight-zero estimate of Lemma 15.5 gives the cost (1 + e)(sup B + eD−.4 ) after multiplication by
D.
The projected equation contains the additional terms (Pg Π)hI + 2g ab (∂a Π)∂b hI . The first costs
O(eD−.4 ) since DW Q/S 2 ≲ D−.4 . In the second, substituting m−1 for g −1 costs O(eD−.39 ).
Derivatives of the radial cutoff occur where W ≲ D−.4 , and angular derivatives of the projection
¯ I ∥[w] ≲ eD−.3 .
pair under m with good derivatives. Their cost is bounded by CD∥S −1 W ∂h
Finally consider the commuted prescribed source. On each slice the integral of w over q ≤ −u0
is O(D2.9 ), by radial integration, and on the support of α it is O(D2 ). Thus the A term of
Lemma 15.4 costs O(ϵD1+2.9/2−2−.498 ) = O(ϵD−.048 ) in both estimates. The α term costs O(ϵ)
and Π(du2 ) = 0.
15.5.3

The current and the bootstrap

For either of the two weights and arrays V of compact spatial support in q ≤ −u0 , we claim
Eλ (V ; t) + Fλ (V ; t) ≲ Eλ (V ; T0 ) +

∫ t √

∥ λ Pg V ∥2 dt′ .

(15.17)

T0

For a scalar component ϕ use the time-translation current of [34, Section 6],
J a = −g ab ∂b ϕ ∂t ϕ + 21 δ0a g bc ∂b ϕ ∂c ϕ.
We have J 0 ≍ |∂ϕ|2 and
λ−1 ∂a (λJ a ) = − (Pg ϕ)∂t ϕ − (∂a g ab )∂b ϕ ∂t ϕ
+ 12 (∂t g bc )∂b ϕ ∂c ϕ + (λ′ /λ)J a ∂a q.
¯
Write dϕ = −(∂t ϕ)dq + ζ with ζ(∂t ) = 0 and |ζ| = |∂ϕ|.
Then exactly
2J a ∂a q = (∂t ϕ)2 g −1 (dq, dq) − g −1 (ζ, ζ).
The second term controls the spacetime integral. For the first we need |g −1 (dq, dq)|/Q ≲ D−1−.08 .
This holds for the background by Lemma 15.5. Linearizing g −1 − g∗−1 at m selects −hLL with error
O((|b| + |h|)|h|). The strong estimate on hLL /Q and the pointwise bound on h/Q suffice.
The derivatives of the inverse coefficients cost O(D−1+δ W ). Terms with ζ are absorbed by a
fraction of the favorable term plus
CQ(D−1+δ W )2 |∂ϕ|2 ≲ D−1−.08 |∂ϕ|2 .

## PDF page 107

15 Stability of completeness to the past

107

In the remaining terms every dϕ contributes −(∂t ϕ)dq. In the linearization of ∂t g −1 two slots
paired with dq select an LL component. In (∂a g ab )(dq)b the derivative is either good or has
covector proportional to dq, again selecting LL. The errors gain the extra factor |b| + |h|. These
terms therefore have the same integrable bound.
The weights are locally Lipschitz, and removing a ball about the spatial origin before integration
gives vanishing inner flux as its radius tends to zero. Sum the divergence identity and integrate in
time. If M is the supremum
of E (V ; ·) through t, the integrated errors are bounded by CT0−.08 M 2
∫t √ λ
and the source by CM T0 ∥ λPg V ∥2 dt′ . Taking the supremum on the left and absorbing the first
term proves (15.17).
Apply this estimate first to ΠU , then to U . On one time interval the left sides of Lemma 15.6
bound the respective source integrals by Cauchy–Schwarz. Sum on intervals starting at D = 2j T0 .
Using B ≤ a and 1 ≤ T0−δ Dδ gives
B(t) ≲ B(T0 ) + aT0−.07 + ϵT0−.048 ,
E(t) + F (t) ≲ E(T0 ) + aT0−.07 + (T0−δ + a)atδ + ϵ(1 + log(t/T0 )).
Choose T0 large, then a small, then the collar tolerance and the initial energies sufficiently small.
This improves both bootstrap bounds by a factor of two. The pointwise estimates give uniform
hyperbolicity and the required local bounds for continuation on bounded time intervals. The
interior solution therefore exists for all t ≥ T0 .

15.6

Affine length and the maximal development

Consider a causal geodesic in the interior with t → ∞, with affine parameter s increasing in the
direction of evolution. Write v = d(t, x)/dt, ṫ = dt/ds and pµ = g(∂µ , v)ṫ. By uniform closeness to
Minkowski space the coordinate speeds are bounded and −p0 ≍ ṫ. The geodesic equation gives
dpµ
= 12 ṫ (∂µ g)(v, v).
dt
Decay away from the outgoing cone and the strong LL estimate near it imply
∫ 2D
D

|(∂µ g)(v, v)| dt ≲ D−.07 .

(15.18)

Indeed on |q| > D.2 the factor W gives D−.08 . On the remaining set AD we have |∂g| ≲ D−.99 and
|(∂µ g)(L, L)| ≲ D−1−.09 . Causality and |g − m| ≲ D−.39 give
|v − L|2 ≤ −2 dq/dt + CD−.39 .
To allow repeated exits
and reentries, clip q to [−D.2 , D.2 ]. Its derivative equals 1AD dq/dt almost
∫
everywhere. Thus AD |v − L|2 dt ≲ D.2 + D.61 . Replacing v by L costs at most CD−.99+1/2+.61/2
by Cauchy–Schwarz, proving (15.18). The same estimate holds on truncated dyadic intervals.
Summation bounds the total variation of log(−p0 ). Hence ṫ stays bounded above and below by
positive constants depending on the geodesic, and the affine length is infinite.
Completion of the proof of Theorem 15.1. Join the interior to the slab of Lemma 15.3. The metrics
agree in the collar, including at the corner. Elsewhere on the ball they have identical first and
second fundamental forms. Take Gaussian normal coordinates with the same spatial labels on
the ball. The spatial Ricci equations solve for the second normal derivatives of the spatial metric.
Successive normal derivatives of these equations therefore give matching jets through order 50,

## PDF page 108

16 Prescribing the incoming radiation

108

more than required by Section 8.3. The Gaussian charts have the requisite derivatives by the
order-80 wave solution and ordinary dependence of the geodesic flow on initial data. They agree
smoothly to the available orders with the collar charts, since the collar metrics already coincide.
The glued spacetime is Hausdorff and second countable. In particular the seams are closed in their
respective pieces, with coinciding local charts at their intersection.
In the chosen orientation causal curves starting in the closed interior stay there. Curves in the
slab traced oppositely stay in the slab. This follows from the orientation of the spacelike ball and
the monotone optical coordinate u in the cone collar, using both conditions at the corner. A causal
curve traced back from the interior reaches the slab, since t is bounded below, speeds are bounded,
and finite interior endpoints allow continuation. The original surface is therefore Cauchy for the
union in the one-sided sense.
By Lemma 15.3 an inextendible causal geodesic in the direction of evolution either has infinite
affine length in the slab or enters the closed interior. There it must reach arbitrarily large t. Indeed,
on bounded time intervals bounded speeds keep the curve in a compact set and the geodesic
equation bounds d log ṫ/dt there. Thus it continues at any finite upper endpoint of coordinate
time. Equation (15.18) now gives infinite affine length also in this case.
Restore the physical time orientation. By Theorem 8.3 the constructed past embeds in the
maximal globally hyperbolic development, fixing the initial surface. A maximal causal geodesic
there meets the Cauchy surface. For this use of the Cauchy property, an interior endpoint of a
geodesic as a curve would imply geodesic continuation by the same temporal-coordinate speed
argument in a small chart. The part to the past of the surface is the complete geodesic with those
initial conditions in the constructed region. This proves the theorem.

16

Prescribing the incoming radiation

A perturbation of the incoming radiation can have two quite different effects at the ends of past null
infinity. Removing a small early tail can change the curvature jet at the regular vertex. Adding
a short pulse can change the leading spatial asymptotics, even if its energy is very small. We
allow both changes. The conclusion is local in the space of radiation fields about a possibly large
reference field.

16.1

The data and the solution class

Mark the generators of past null infinity by n ∈ S2 , and take advanced time v in a unit round
Bondi frame, with round metric q. In the inverse affine radius w of Section 17.1 the metric has
expansion
w2 ĝ = −2 dv dw + (qAB + wSAB ) dnA dnB + O(w2 ),

q AB SAB = 0.

The shear here is the full coefficient S. We require S(−∞, ·) = 0 and take the incoming news to
be N = ∂v S. For calculations in the outward time u = −v, we use N = ∂u S = −N (−u, ·). In
particular the sign matters when integrating to recover the late shear. See [49] for the asymptotic
symmetry group.
Definition 16.1 (Marked retarded solution). A smooth retarded solution is a connected timeoriented vacuum spacetime with smooth conformal past boundary I − ∪ {i− }. It contains the full
local closed future cone at the vertex in the completion. The scale has a Morse zero there and a
simple zero at ordinary points of I − . The regular conformal equations hold smoothly through the
vertex, including regularity of the divided Weyl tensor. Every generator issues from the vertex,

## PDF page 109

16 Prescribing the incoming radiation

109

with v ranging over R. In the round gauge ∂v = −∇w at the boundary. Every past-inextendible
causal curve in the physical spacetime has an endpoint on this boundary.
The marking consists of the frame just specified, including the normalization of shear. A
solution is universal if every smooth retarded solution of the same marked news has a unique
time-orientation-preserving open isometric embedding into it extending to a smooth conformal
diffeomorphism of the marked past boundary germs.
No Cauchy surface or spatial asymptotics are prescribed for a competitor. The condition on all
past-inextendible curves rules out an additional source of data. It will allow us to find a common
Cauchy surface even if the neighborhood on which two solutions initially agree narrows without
limit as v → +∞.
Let News be the full Schwartz space of smooth symmetric trace-free fields on these spheres,
with seminorms
sup(1 + |v|)a |∂vb ∇cq N (v, n)|q ,
a, b, c ∈ N0 .
v,n

A pulse has compact v-support. There is no condition on the integral of the news. We measure
proximity by
∥N ∥k,∗ = ∥N ∥C k ([−1,1]×S2 ) +

sup
D=1,2,4,...

D3.9 ∥N (D ·, ·)∥C k ({1/2≤|v|≤2}×S2 ) .

(16.1)

This norm is continuous in the Schwartz topology and finite for the reference news below, which
need not be Schwartz.

16.2

Realization near a given spacelike slice

Theorem 16.2 (Realization by incoming news). Let A ≃ R3 be the initial surface of a smooth
regular past leg as in Definition 10.1, with exact Schwarzschild end of mass m∗ > 0. Use the rest
angles of that end and a Bondi time normalized at i− as in Lemma 16.4. Write N∗ for the reference
news. For every finite order j ≥ 1 and every neighborhood U of the reference vacuum data in (1.1)
at order j, there are a finite k and ϵ0 > 0 such that
O = {N ∈ News : ϵ = ∥N − N∗ ∥k,∗ < ϵ0 }
is nonempty and has the following properties.
1. Each N ∈ O has a universal smooth retarded solution. It is past timelike and null geodesically
complete and is the maximal globally hyperbolic development of smooth data (h, kA ) ∈ U on
R3 .
2. In the spatial chart supplied by the construction these data have ADM four-momentum (m, 0)
and the angular asymptotic model of Definition 14.7 to every order, with one smooth tensor B.
At any prescribed finite orders, by first increasing k and decreasing ϵ0 , the mass change, the
tensor B, and the data change in (1.1) are O(ϵ). The stronger remainder estimate is (19.1).
In this chart the data satisfy (1.2) to all orders precisely when B = 0.
3. Pulses are dense in O in the Schwartz topology. Whenever the news vanishes sufficiently early,
the solution contains an entire Minkowski region t+|x| < v∗ for some v∗ , with the corresponding
marked past boundary. There are infinite-dimensional families of pulses in O, supported in a
common bounded interval, with ADM four-momentum (m∗ , 0) and B = 0. The two profiles
∫
R

N (v, n) dv,

1
8

∫

|N (v, n)|2q dv

R

are identical across each family at every angle. They need not equal the profiles of the reference.

## PDF page 110

16 Prescribing the incoming radiation

110

Only the reference needs an exactly stationary end. For the perturbations the rest frame used to
match spatial asymptotics may differ from the prescribed frame by a small Lorentz transformation.
The final boundary marking is always the prescribed one. We will also prove Theorem 19.2, which
gives retarded uniqueness without any reference or smallness assumption once the news have a
smooth retarded realization.
How the two ends enter the proof. At the vertex the reference has news O(|v|−4 ). For
Schwartz news we prepare the flat jet there. Uniform control comes from a decay estimate on
successively smaller annuli, with many derivatives along the cone and only a few across it. At
spatial infinity the time integral of the energy flux fixes a rest frame, the mass and a change of
cuts. The remaining change of shear fixes B. Together these parameters account for both leading
boundary traces of the metric. We compute the traces first and then describe the domain on which
we solve the conformal equations. Propositions 16.5 and 16.6 give the two estimates needed to
recover spacelike data. Finally we compare two solutions, first at the vertex, then along the cone
and in their physical interiors.

16.3

Boundary traces of the angular field

Let hB be the linear vacuum field of (14.11), with zero time components. Set r = |x|, n = x/r,
z = t/r. At either null face put u = ±t − r < 0, using plus at the future face and minus at the
past face, and set w = 1/r. By Lemma 14.6, the angular, mixed angular–w and ww components
of w2 hB are, respectively,
O(w),

O(1 − z 2 ),

O w−1 (1 − z 2 )2 .
(

)

After extracting the indicated factors the coefficients are smooth up to the faces. Since z =
±(1 + wu), all three components vanish at w = 0 for bounded u. The other components vanish
identically. Thus through first variation about Minkowski,
g|w=0 = 2 du dw + q,

∇2g w|w=0 = 0.

Indeed the raised normal ∂u preserves the screen metric, so the Hessian vanishes on angular vectors,
and the vacuum scale equation makes it pure trace. The following division also applies to the formal
jets used on the cone.
Lemma 16.3 (Division at a round null face). Let g = w2 ĝ be a smooth vacuum compactification
with a simple null face, unit round sphere cuts and ∇2g w = 0 on the face. Then C[g]/w is smooth
there. The conclusion also holds for formal vacuum expansions and to first order about flat space.
Proof. Write P for the Schouten tensor and L = ∇w. The identities ∇2 w = −wP +sg, |dw|2 = 2ws
give ds = −P (·, L) by differentiation in the interior. Curling the first identity now gives La Cabcd = 0
on the face. Take V null, normal to a cut, with g(L, V ) = 1. The Weyl symmetries leave only
CAV V B , a symmetric trace-free screen tensor, and its permutations. Indeed the four screen indices
give a two-dimensional curvature tensor with zero Ricci trace. A component with three screen
indices and one V also vanishes by taking the screen trace.
Physical vacuum gives ∇a Cabcd = w−1 La Cabcd . Since V w = 1 and ∇V L = 0 at the face,
the limit of the right side cancels La ∇V Cabcd on the left. Evaluate the remaining equation at
(b, c, d) = (V, V, B). Skew symmetry kills the other null derivative. In the screen derivative,
parallelism of L excludes any V component from the frame derivatives and the L components
annihilate C. Hence DA CAV V B = 0 for the round connection D. Any symmetric trace-free

## PDF page 111

16 Prescribing the incoming radiation

111

divergence-free TAB in dimension two satisfies DA TBC − DB TAC = 0 by skew symmetry and
contraction. Commuting on the unit sphere gives DA DA TBC = 2TBC . Integration against T gives
T = 0. Thus C = 0 on the face and smooth division applies. The proof uses only the equations
on jets and works also over the algebra of first variations.
Quantitatively, the average∫in Lemma 14.6 through order p costs at most 2p + 2 derivatives of
B, by iteration of f ′ (a)/a = 01 f ′′ (sa) ds on even functions. Allow two divisions for the metric
coefficients and one after two more derivatives for Weyl. Thus ∥B∥C 2p+30 bounds all linearized
conformal fields through order p on a fixed patch. Homogeneity gives the corresponding estimates
in rescaled patches.
Shear and Coulomb curvature. In the indicated cuts the two shears are B(±n), with antipodal pullback understood at the past face. Indeed ∂w gAB is twice the second form of the cut
in the direction V = ∂w on the face. Affine Bondi normalization with the same cuts fixes this
normal there. The multiplier equals one and changes only the trace of the first coefficient. In the
′
convention R0i0j
= − 12 ∂t2 (hB )ij one also has
(C ′ /w)LV LV = − 12 (div div B)(±n).

(16.2)

′
In fact the left side is the limit of r3 R0n0n
in the physical metric. Inside the plane-wave integral
differentiation in time twice gives

Bω (n, n)δ ′′ (t − rω · n) = r−2 B AB DA DB δ(t − rω · n)
on the integration sphere. Here D2 (ω · n) is pure trace and B annihilates radial vectors. Integrate
by parts twice and take the limiting circle average to obtain (16.2).

16.4

The conformal domain

We orient time toward the physical future. Write g = Ω2 ĝ. We use the regular past leg including
a future margin through A. On the compact part this margin exists by local Cauchy evolution.
On the end we use the germ of Schwarzschild by Cauchy uniqueness. The spatial point itself is
omitted throughout the evolution.
16.4.1

The two endpoint charts

We record the local choice of gauge at i− for smooth regular past legs and smooth retarded solutions.
It uses no hypothesis on the endpoints of physical causal curves. This will also be the gauge in
which we compare vertices of solutions far from the reference.
Lemma 16.4 (Normalization at the vertex). In each prescribed round system of generator labels
there are a conformal representative and Cartesian metric normal coordinates (T, X), T future,
R = |X|, such that the cone is T = R, the labels are n = X/R, and at its vertex
s = −1,

∇(a1 · · · ∇aj Pbc) = 0

(j ≥ 0).

(16.3)

There is a round time with u = −v = 1/R + O(R∞ ) on the cone and zero limiting shear. Here
O(R∞ ) is smooth and flat in (R, n). All round times with these labels and zero limiting shear arise
in this way. In the vertex chart, with ρ = |(T, X)|,
g = η + O(ρ4 ),

Ω = (T 2 − R2 )/2 + O(ρ6 ).

(16.4)

## PDF page 112

16 Prescribing the incoming radiation

112

Proof. By (10.3) the Hessian at the vertex is sg. It is nondegenerate and Ω is positive inside the
cone, so s < 0. A constant rescaling makes s = −1. Under g ↦→ e2ψ g, Ω ↦→ eψ Ω, with ψ = 0 at the
vertex, the change of P is
−∇2 ψ + dψ ⊗ dψ − 21 |dψ|2g g.
With dψ arbitrary there, the symmetric condition at order j fixes the new Taylor coefficient of
order j + 2 by an equation with coefficient −1 on the new derivative. Borel’s theorem realizes
the resulting jet. The curl Equation (10.4) and (16.3) imply P = ∇P = 0 at the vertex. Since
C = ΩW , ordinary curvature and its first derivative vanish there too. The normal-coordinate
Taylor formula gives the metric estimate in (16.4). Now ds = −P (·, ∇Ω) = O(ρ3 ). Substitution in
the Hessian equation, with Γ = O(ρ3 ), gives the asserted scale estimate.
Parametrize the cone rays affinely by R, with initial tangent L(n) = (1, n). A small cut meets
each generator once by the full local cone condition. The quotient metric varies conformally along
generators by the Hessian equation, and the cut metric divided by R2 tends to the unit round
metric. Thus the prescribed angles are related to the normal-frame angles by a conformal map of
the entire sphere. A Lorentz change of frame, with a reflection if needed, realizes it.
Write L = ∂R along a ray and ∇Ω = f L. Every radial derivative of PLL at zero vanishes by
(16.3). Since f ′ = s, s′ = −f PLL , with f (0) = 0, we get f = −R + O(R∞ ). Let JA be the Jacobi
field of angular variation and EA the parallel translate of ∂A L(n). The screen curvature operator
is PLL times the identity, since C vanishes on the cone. Thus
JA = REA + O(R∞ )

(mod ⟨L⟩).

(16.5)

The multiplier to the round scale is R−1 + O(R∞ ). The raised scale gradient transforms by
its reciprocal on the cone, so ∂u = (−R2 + O(R∞ ))L. Integration with suitable origins gives
u = 1/R + O(R∞ ).
The transverse null normal V to a cut pairing to one with ∂u in round scale satisfies g(V, L) =
−1 + O(R∞ ). In Cartesian components its orthogonality, pairing and null conditions form a
regular system after dividing the angular tangents by R. By (16.4) its difference from the flat
normal is O(R4 ). The cuts at fixed u differ from the affine cuts by flat errors. Their second
form −g(V, ∇JA JB ) therefore differs from the flat pure-trace form by O(R5 ). Indeed the second
angular derivative of RL(n) is O(R), and the connection term is O(R3 ) on two vectors of size
O(R). Rescaling multiplies the trace-free part by R−2 + O(R∞ ). Thus S = O(R3 ) with a smooth
expansion in R. In particular N = O(u−4 ) with scaled derivatives.
For a further normalized change of scale the affine parameter changes by dR′ /dR = e2ψ , keeping
initial tangent fixed. Hence u′ − u → −dψ(L(n)). The difference is constant on each generator.
Conversely, for a cut shift α(n) preserving zero limiting shear, the transformation law in Section 17.1
gives (D2 α)tf = 0. Taking a divergence yields D(∆ + 2)α = 0. Only constants and dipoles remain,
exactly the functions −dψ(L(n)) allowed in the normalization.
At the other end use (10.2) with the time sign reversed. In physical Schwarzschild coordinates
(τ, r, n) set t = τ + 2m∗ log(r − 2m∗ ), x = rn. In a second Cartesian chart, also denoted (T, X),
put
(T, X)
(t, x) = 2
,
R = |X|,
Ω = R2 − T 2 .
(16.6)
R − T2
The physical metric is η + (2m∗ /r)(dt + dr)2 . Since t + r = (R − T )−1 ,
Ω
g = η + 2m∗
R

(

R+T
R−T

)2

(dT − dR)2 .

## PDF page 113

16 Prescribing the incoming radiation

113
bent disk
T = .1R

i0

T
θ=

I−

A

−d 0

R
compact slab

Figure 4: The end of the compact evolution in the inversion chart. The first tilted annulus joins
the slab to the shaded triangle. Successive annuli shrink to the omitted spatial point i0 . The
evolution crosses A in both regions.
On −R ≤ T ≤ .1R, with a margin at the upper edge, g − η = O(R) with all scaled derivatives. The
stationary germ covers this wedge near i0 . Indeed the part added beyond the time-zero slice has
t/r ≤ .1 and lies in the domain of dependence of the exact exterior data for large r. Choose the
labels n on this end and keep them along the generators, applying Lemma 16.4 at the other end.
The time u near i0 differs from −(t + r) by a smooth cut shift. Together the endpoint formulas
give the full range of the marked time.
Use the bounded temporal function t of Definition 10.1, increasing toward the future. Near i0 we
may replace it by its first Taylor polynomial. Interpolating at radius σ with cutoff derivative O(σ −1 )
changes the differential by o(1), since the value error is o(σ). The affine function is uniformly
temporal on the extended wedge by the Minkowski limit of the metric. Extend t smoothly through
the rest of A, reducing the compact margin as necessary.
16.4.2

Compact evolution and shrinking annuli

The compact evolution ends on a spacelike disk meeting the cone before i0 . The remaining region
has time function
θ = T − .4R,
−d0 ≤ θ < 0,
−R ≤ T ≤ .1R.
A slice θ = −d is the annulus d/1.4 ≤ R ≤ d/.3. We join the two regions along the first annulus,
as shown in Figure 4.
Indeed A = {τ = 0} has height O(R2 | log R|) and slope O(R| log R|) in this chart. Follow
θ = −d0 a little beyond T = .1R, then bend with a mild negative slope to meet a slight future lift
of A over the compact part. Remain in θ ≤ −d0 during the bend and round the corners within
the spacelike margins. For d0 small this disk is in the available extension. The combined final
boundary is above A with a margin at least a constant times R near i0 .
On the compact slab modify the temporal function near the disk so the disk is a level. Interpolate
in a collar to a higher-valued temporal defining function with a cutoff increasing toward the disk.
The term with a derivative of the cutoff then has the required time orientation. Near the vertex
interpolate from T to the temporal function shifted upward in a small band. The time is submersive
along the smooth null face and has no interior critical points, so its extrema are at the vertex and
final disk. Thus the first levels are balls entirely in the vertex chart. A vector field with time
component one and tangent to the face there identifies all intermediate levels with these balls by
compactness between levels.

## PDF page 114

16 Prescribing the incoming radiation

114

On a dyadic slab centered at T = d near the vertex, or at θ = −d near i0 , divide the Cartesian
coordinates by the fixed number d. Scaled derivatives are ordinary derivatives in these charts.
Elsewhere use ordinary compact charts and take d of order one.

16.5

The two estimates for the characteristic problem

16.5.1

Equations and units

Write CE for (10.3)–(10.4), including
∇2 Ω = −ΩP + sg,

|dΩ|2 = 2sΩ,

∇a Wabcd = 0.

C[g] = ΩW,

(16.7)

¯ using the flat metric
All indices of W are down. Prescribe a smooth background connection ∇,
near the two origins and interpolating to the reference. In the incoming problem denote the two
prescribed sources by H, J, so the gauge equations are
g ab (Γ − Γ̄)µab = H µ ,

Scal(g) = J.

In applying the conformal wave equations (CWE) (10.5), set Z = H, j = J/6 there. The violation
called H in that equation is thus the left side minus the right side of the first gauge equation. The
equations and the subsidiary system of Lemma 10.3 have unchanged form in the units
g,

d2 P,

d4 W,

d−2 Ω,

s,

dH,

d2 J.

(16.8)

These are the original Cartesian components as functions of the scaled coordinates. In fact both
the pulled-back conformal metric and the scale are divided by d2 . The physical metric is the
pullback multiplied by d2 , so the physical unit of length is 1/d.
16.5.2

Choice of comparison

On the compact part, including the vertex, take the smooth reference fields and their gauge sources.
In the inversion chart take the sum of the Schwarzschild fields of mass m and the variations at
Minkowski for the physical perturbation hB with Ω fixed. Apply this rule to the sources as well.
Keep this sum on all the shrinking annuli and join it to the reference by a fixed cutoff in the spatial
chart.
In scaled units the parameters are dm, dB. The Schwarzschild fields are smooth through zero
mass even at the face. Indeed w = 1/r has smooth positive ratio to the inversion scale on a fixed
annulus, and Lemma 16.3 applies in the round gauge. The same holds for the linearized fields by
Section 16.3. Thus all comparison fields on the annuli differ by O(d) from the flat fields in these
units.
Suppose |m − m∗ | + ∥B∥C l = O(ϵ). The CE, CWE and gauge residuals are O(ϵ) in the compact
transition. In the annuli they are
O ∥dB∥C l (|dm| + ∥dB∥C l ) = O(ϵd2 ).
(

)

(16.9)

Indeed the residual vanishes for B = 0 for every mass, and its differential in B vanishes at the flat
solution. Integrate the differential along the segment from 0 to dB, using smooth dependence on
the scaled parameters. This gives any fixed number of scaled derivatives upon increasing l.

## PDF page 115

17 Cone data determined by the incoming news

115

Error weight. For the two propositions and their proofs allow ϵ > 0 to be an upper bound on
the distance in (16.1), strictly below ϵ0 . Write

3.85 ,


d

f = ϵ d2 ,


1,

near i− ,
near i0 ,
on the compact remainder.

At the vertex we leave a margin below the exponent 3.9 in (16.1). At the spatial point the mixed
mass and angular term in (16.9) fixes the exponent. All comparisons use (16.8). By persistence we
mean that the estimates at higher orders hold with constants allowed to depend on the individual
smooth solution and the order. Uniform bounds are needed only at prescribed finite orders.
Proposition 16.5 (Preparation on the cone). Fix any finite orders for the estimates below. For
sufficiently large k and sufficiently small ϵ0 , the news in Theorem 16.2 yield comparison parameters
m, B, smooth gauge sources on the domain, and the complete jets along the cone of smooth fields
satisfying CE and the gauge identities formally to all orders. The cone is null, the scale vanishes
simply on it away from the vertex, and the full vertex jet is flat with Ω = (T 2 − R2 )/2 there to
all orders. The news in the prescribed marking are the given news. The comparison parameters
satisfy |m − m∗ | + ∥B∥C l ≤ Cl ϵ. With persistence,
1. the gauge sources differ from comparison by O(f ) with conormal derivatives and up to four
unrestricted derivatives in any order. At exactly four unrestricted derivatives a loss λ−1/4 is
allowed, with λ a regular defining function of the cone in scaled coordinates, positive on the
interior side.
2. on the cone the differences from comparison of
∂ ≤3 g,

∂ ≤2 P,

W,

∂ ≤1 Ω,

s

are O(f ) with tangential derivatives.
Here ∂ allows all scaled spacetime derivatives before restriction. Conormal derivatives use smooth
vector fields tangent at the cone, from bounded smooth families in the scaled charts.
Proposition 16.6 (Propagation through the spacelike slice). Given prepared data as in Proposition 16.5, the conformal equations in gauge have a unique smooth solution realizing the prepared
jets on the domain of Section 16.4.2, excluding i0 . The differences of g, Ω from comparison are
O(f ) through one unrestricted derivative throughout. At fixed positive scaled distance from the cone
the bounds hold through any prescribed finite order, with persistence. For each such order require
sufficiently high finite preparation orders and sufficiently small ϵ0 .
We prove the two propositions in that order. The full Taylor series makes it possible to start
a smooth solution. Only the indicated transverse orders need uniform estimates throughout the
neighborhood of news.

17

Cone data determined by the incoming news

This section proves Proposition 16.5. At the timelike end of the cone, rapid decay of the news will
allow us to take the full jet of Minkowski space at the vertex. At the spatial end, changing the
news even on a single bounded interval can change the leading metric term. To identify that term
we track the shear and the divided Weyl tensor along the generators. Two time integrals of the
news will determine the mass, the change of Bondi cuts and the angular field hB . We also prove
that compact pulses can realize a neighborhood of leading data with central values m = m∗ and
B = 0.

## PDF page 116

17 Cone data determined by the incoming news

17.1

116

Affine Bondi coordinates and changes of frame

We use the Bondi–Sachs radiation field [5, 49] and the affine radial coordinate of Newman and
Unti [40]. See also [21, Section 6] for the conformal Gaussian null construction. Here u = −v
increases toward the vertex of I − . Write q for the unit round metric in the generator labels n and
D for its Levi-Civita connection. In round scale, the induced metric on the face is the pullback of
q and the gradient of the defining function is ∂u there.
Lemma 17.1 (Affine extension of a round frame). Locally along the nonvertex face there is a
unique extension of the frame to coordinates (u, w, n) for which w is a defining function in the
chosen round scale and
g = w2 ĝ = 2 du dw + hij dy i dy j ,
2

hui = O(w ),

y = (u, n),

hAB = qAB + wSAB + O(w2 ),

q AB SAB = 0.

(17.1)

Here i, j range over the three tangential coordinates and A, B over the two angular coordinates.
The extension and its inverse at any finite jet order depend smoothly on finitely many derivatives
of the original conformal fields and the boundary frame. The same construction works on formal
jets and under linearization.
Proof. Extend the round scale smoothly to a preliminary scale Ω. On the face the induced metric
is constant along ∇Ω. The Hessian equation in (16.7) therefore gives s = 0 and ∇2 Ω = 0 there.
Extend y constantly along the transverse null geodesics normal to the cuts. In the preliminary
metric Ω2 ĝ use an affine parameter ξ with ξ = 0 and ∂ξ Ω = 1 on the face. The mixed coefficients
with first index ξ are constant along each ray by affineness and nullity, and their initial values give
2 du dξ in the line element. The Hessian identity gives Ω = ξ + O(ξ 3 ).
To keep the mixed coefficients fixed when changing both the scale and the parameter we must
have dw/w2 = dξ/Ω2 along the rays. Hence
1
1
= + b(y) +
w
ξ

∫ ξ(
0

1
1
−
dr.
2
r
Ω(r, y)2
)

The integrand is smooth, and w = ξ − bξ 2 + O(ξ 3 ). Varying b from zero changes the linear
coefficient of the angular metric by −2bq, so the trace condition fixes b. In the final scale ∇2wi w|0 =
−∂w hui |0 /2 = 0, and hui |0 = 0 by the induced metric.
Conversely (17.1) makes ∂w the affine tangent to these normal rays. Their paths are conformally
invariant, so the same calculation between any two final choices proves uniqueness. The geodesic
equations, smooth division at a simple zero and inversion of a regular coordinate change give the
asserted dependence on jets.
In this gauge S is twice the trace-free null second form of a cut for the normal ∂w . We use
N = ∂u S = −N (−u, n), where N denotes the incoming news in physical time v. Put L = ∂u and
V = ∂w . On the face the connection satisfies
∇A V = 21 SA B ∂B ,

∇A ∂B = DA ∂B − 12 SAB L,

∇a L = 0.

(17.2)

In particular ∇L V = ∇L ∂A = 0 there.
A second round frame has n′ = F (n), F ∗ q = K 2 q and u′ = Ku + β(n). Indeed the ratio of
the two scales on the face is K, so the raised normal changes by K −1 . On a fixed new cut, write
u = h(n) = (u′ − β(n))/K(n). Its tangents are EA = ∂A + hA L and its transverse null normal in
the old scale is Vh = V − DA h ∂A − |Dh|2 L/2. By (17.2), −g(Vh , ∇EA EB ) = SAB (h)/2 − DA DB h.

## PDF page 117

17 Cone data determined by the incoming news

117

The conformal change multiplies the trace-free part by K 2 for a fixed normal, and its normalization
costs K −1 . Thus
F ∗ S ′ (u′ ) = K S(h) − 2(D2 h)tf ,
(

)

F ∗ N ′ (u′ ) = N (h).

(17.3)

For the second formula differentiate the first and use (D2 K −1 )tf = 0. Indeed a conformal diffeomorphism of the whole sphere is a Möbius transformation up to a reflection. Its Lorentz action on null
rays takes (1, n) to a(n)(1, F (n)). Taking the squared length of the differential gives q = a2 F ∗ q,
so K −1 = a is affine in n. In particular a shift u′ = u + α(n) adds 2(D2 α)tf to the shear at
corresponding events. A pure Lorentz transformation multiplies the pulled-back shear by K.
In physical length units 1/d the physical metric is multiplied by d2 . With ū = du, w̄ = w/d, the
affine conformal metric tensor is unchanged. Its components in the new coordinates give S̄ = dS
and N̄ = N .

17.2

The transverse Taylor series

Tafel [57, Section 2 and Theorem 2.1] gives a recursive description of the vacuum Taylor coefficients in affine gauge. Here we fix the constants of integration at infinite Bondi time. A formal
solution means a series in w with smooth coefficients in (u, n) satisfying the equations coefficient
by coefficient. We use it to prescribe smooth characteristic data. Convergence of the series will
play no role.
u
Lemma 17.2 (Recursion with zero early data). For Schwartz news set S(u) = +∞
N (ξ) dξ.
There is a unique formal vacuum solution in (17.1) with shear S for which every coefficient of the
difference from 2 du dw + q − w2 du2 decays rapidly as u → +∞, with all tangential derivatives. It
gives regular jets for the conformal equations, with the same rapid agreement with flat space. If
N = 0 for u > u0 , all jets there are exactly the flat jets.

∫

Proof. For the affine metric g let E be the physical Ricci tensor. In four dimensions,
E = Ric(g) + 2w−1 ∇2 w + g w−1 □w − 3w−2 |dw|2 .
(

)

Every metric of the form (17.1) satisfies ∇2 w|0 = 0 and |dw|2 = O(w2 ), so E is regular as a series.
We first impose
tf
Eww = 0,
Eui = 0,
EAB
= 0,
taking the trace-free part with respect to hAB (w). The first equation will determine one trace
algebraically. The others will transport the remaining coefficients in u.
Vary hij by wm kij , m ≥ 2. The variation of Eww begins at order m − 2 with coefficient
1
− 2 m(m − 1)q AB kAB , since ∇2ww w = 0 and only two transverse derivatives in the Ricci tensor
contribute. For the other equations the variation begins at order m − 1 with coefficient given by
the corresponding projection of
(m/2 − 1)(∇i kuj + ∇j kui ) − (m − 1)∂u kij .

(17.4)

The projection here uses q.
To check this, extend k by kwa = 0. In the Ricci variation, two derivatives falling on the power
wm give no contribution at this order. The two factors of dw must meet a tangential slot or be
contracted together, and ∇2 w vanishes on the face. One derivative on each factor gives
m
2 (∇i kuj + ∇j kui − 2∂u kij ),

## PDF page 118

17 Cone data determined by the incoming news

118

using ∇w = ∂u and Γaub = 0 there. The connection variation in 2w−1 ∇2 w adds −∇i kuj − ∇j kui +
∂u kij . The angular trace-free projection annihilates the scalar multiple of g before variation, identically along the path. In the ui slots its scalar variation is O(wm−2 ) multiplying an O(w2 ) coefficient.
Varying the projection on the remaining terms costs O(wm ) since ∇2 w = O(w) along the path.
This regularity holds also for the order-one shear variation, which preserves hui = O(w2 ) and
hAB |w=0 = qAB .
At each order m ≥ 2, use the ww equation at order m − 2 to fix the angular trace, then the uu,
uA and trace-free AB equations at order m − 1, in that order. In (17.4) the respective coefficients
of the unknown u derivatives are −1, −m/2, −(m − 1). All other terms involving k depend only
on components already determined, by (17.2). This argument applies along the whole path of
variation, hence also to finite changes of a Taylor coefficient. At order m = 1 a variation of the
shear alone contributes zero to the order-zero tangential equations in (17.4), since kua = 0 and
∇i L = 0 there. We may therefore start with the Minkowski series plus wSAB dnA dnB . At each
subsequent step the source for the difference from Minkowski decays rapidly at the early end, by
induction. Integration from +∞ gives the asserted decay, uniqueness and exact agreement when
the news vanishes on the early interval.
The physical contracted Bianchi identity reads
0 = ∇a Eab − 2w−1 ∇a w Eab − 21 ∂b trg E.
Suppose the first nonzero coefficient of E is e at order j ≥ 0. Only ewi and the pure angular trace
can remain. For tangential b the pole term is O(wj+1 ) because Eui = 0 and g wa = δua + O(w2 ).
At order j the equation for b = u gives ∂u (q AB eAB ) = 0. Indeed the divergence contributes
∂u ewu , which cancels the mixed part of the trace derivative. The connection terms vanish since
Γaub = Γw
ab = 0 on the face. Thus the angular trace vanishes by decay. For b = w at order j − 1
the two derivative terms jeuw and −j trg e/2 now cancel, leaving −2euw = 0. Finally the angular
equations at order j reduce to ∂u ewA = 0, again by the same connection identities. This contradicts
the choice of e.
By Lemma 16.3, C[g] vanishes at w = 0 also in this formal calculation. Division by w gives
regular W , and the conformal identities now hold to every order by the same algebra as in vacuum
on w > 0.
Each integration at the early end costs at most one power of decay on rapidly decreasing sources.
Thus the construction at any finite order is continuous in the Schwartz data, in all smooth norms on
compact u-intervals and rapid decay seminorms toward the vertex. It uses angular differentiation
and the preceding history on each generator. One can also continue a compatible vacuum jet from
a finite cut if the prescribed shear joins smoothly there. The cut then supplies the integration
constants, including the zero values of the remaining equations in the Bianchi argument.

17.3

Jets controlled by shear and curvature

The full recursion specifies the boundary jet for smooth evolution. Its successive integrations cost
too much decay to yield uniform estimates at all transverse orders from (16.1). For the orders
in Proposition 16.5 we can instead recover the needed derivatives pointwise from the shear and
divided Weyl tensor on the face. The key is that the two gauge sources use only certain contractions
of the highest radial derivatives.

## PDF page 119

17 Cone data determined by the incoming news

17.3.1

119

Radial derivatives and the gauge sources

Lemma 17.3 (Recovery from tangential data). For formal or smooth solutions of the conformal
vacuum equations in affine gauge, the values of S, W on the face and finitely many of their tangential derivatives determine, by smooth operations, the metric jet through order three, the Schouten jet
through order two, and the jets of the contracted Christoffel symbols and scalar curvature through
order three. These orders include transverse derivatives. The conclusion persists under a prescribed
regular change of coordinates and conformal scale and under linearization.
Proof. The shear determines the first metric jet. In particular curvature components with a tangential skew pair are known by tangential differentiation. Since C = wW , they give the corresponding
slots of the Kulkarni–Nomizu product of g and P . Together with PV V = 0 this determines P .
Indeed in a difference the four angular slots force the angular trace to vanish. Three angular slots
force the mixed components with one angular index to vanish. The LALB and LAV B slots then
give PLL = 0 and PAB + qAB PLV = 0. The identity PV V = 0 holds throughout the affine collar by
the Hessian equation for w.
We alternate the radial curvature identity with the Schouten curl,
2
RV iV j = − 12 ∂w
hij + 14 g ab ∂w gia ∂w gjb ,
a

∇V Pib = ∇i PV b + ∇ w WabV i .

(17.5)
(17.6)

Equation (17.5) first gives the second metric derivative. Equation (17.6) gives the first transverse
derivative of P , and then (17.5) gives the third metric derivative.
The differentiated equations require care since the full transverse derivative of W is unavailable.
Its components with one L slot are known. Put that slot first by the Weyl symmetries and use
(∇V W )Lbcd = −(∇L W )V bcd − q AB (∇A W )Bbcd .
This suffices for a second transverse derivative of P in (17.6) since ∇w = L on the face. On
differentiating (17.5) twice, the only undetermined terms in the fourth metric derivative therefore
come from (∇V W )V AV B . They are angular and trace-free. In the third derivatives of the contracted
Christoffel symbols the fourth pure transverse metric derivative occurs only with a u slot or in the
trace. Indeed the contraction either raises the differentiating covector dw to L or takes the metric
trace. Both possibilities eliminate the unknown term.
For scalar curvature we need one more component. Differentiate the divergence identity covariantly in the V direction with remaining slots V, V, L. Apart from (∇2V V W )LV V L the terms have
a tangential derivative and retain the last L slot. Commute that derivative to the outside. The
commutators are known curvature terms, and L is parallel along the face, so the terms with a
transverse derivative retain a slot L. Derivatives of V and angular basis vectors along the face in
this calculation are given by (17.2). The preceding divergence calculation therefore determines all
these terms.
2 to (17.6) with i = u, b = w. For Z = ∇w, the Weyl term on the face differentiates
Now apply ∂w
to
)
2(
∂w
W (Z, V, V, L) = (∇2V V W )LV V L + W (∇2V V Z, V, V, L) + W (L, V, V, ∇2V V L).
Indeed V is affine, Z = L on the face and both ∇V Z and ∇V L vanish there. Thus no first
transverse derivative of W is needed in this formula. The second vector derivatives use at most
the second metric jet. On the Schouten side of the equation Pww = 0, and the connection terms
3 P . Finally, in
use at most third metric and second Schouten derivatives. This determines ∂w
uw
∂w trg P = ∇a Paw

## PDF page 120

17 Cone data determined by the incoming news

120

3 P . This gives the
differentiated twice, the only pure third transverse derivative on the right is ∂w
uw
required scalar curvature jet.
For a prescribed regular change to coordinates x′µ and metric g ′ = a2 g, the Schouten transformation through order two requires the old metric only through order three. For the contracted
′
connection G′µ = g ′αβ Γ′µ
αβ and scalar curvature J we have

G′µ = −a−2 □g x′µ + 2g −1 (d log a, dx′µ ) ,
(

)

J ′ = a−3 (aJ − 6□g a).
On functions □g uses only the metric and the old contracted connection. Thus three derivatives of
these expressions require only the jets just recovered and up to five derivatives of the prescribed
a, x′ . All these operations are smooth, which proves the linearized assertion as well.
In a prescribed compact chart the scale is determined by the change of gauge and s by the trace
of its Hessian equation. Subtracting the background connection in H costs only the third metric
jet. Thus both H and J are controlled through order three even when the full fourth metric jet is
unavailable.
17.3.2

Transport and the integrated charge

Group the components of W by j = 2 + #V − #L, and write Wj for each group. Representatives
are
j
0
1
2
3
4
slots LALB LV LA LV LV, LV AB LV V A V AV B.
Indeed components with three angular slots are determined by traces in dimension two. For
LAV B the trace follows from LV LV and the antisymmetric part from LV AB. The symmetric
trace-free part vanishes by Weyl trace-freeness since the purely angular curvature has pure-trace
Ricci contraction. Its scalar is then determined too.
On the face the transport equations have the form
W0 = − 12 ∂u N,

∂u Wj+1 = Dj Wj + S ∗ Wj−1

(0 ≤ j ≤ 3).

(17.7)

Here Dj is a first-order round angular operator, ∗ denotes fixed algebraic contractions, and W−1 = 0.
For the first identity, the second derivatives in RuAuB give −w∂u2 SAB /2 + O(w2 ). In the quadratic
terms the mixed connection coefficients Γaui vanish on the face. The order-one term in w of ∇L L
is parallel to L, orthogonal to ∇A ∂B there. Moreover Pui |0 = 0 since s|0 = 0 and ds = −P (·, ∇w).
Thus the only possible order-one Schouten contribution is pure angular trace. Taking the trace-free
part and dividing by w gives the result.
For j ≤ 2 use ∇a WaLcd = 0. Its transverse derivative vanishes by skew symmetry. In angular
derivatives, the connection terms beyond D replace a V by an angular vector or an angular vector
by L, lowering the index by one further step. For j = 3 take the angular symmetric trace-free
part of ∇a WaAV B = 0. The transverse term (∇V W )LAV B drops out by the same algebraic Weyl
symmetries as for WLAV B .
In physical length units 1/d, division by w̄ gives a factor d, and each V contributes d while each
L contributes d−1 . Thus
W̄j = dj−1 Wj .
(17.8)
In particular W2 scales like the shear. Both must be matched at leading order to obtain an O(ϵd2 )
error at spatial infinity. Write
Q = WLV LV ,

MAB = WLV AB .

## PDF page 121

17 Cone data determined by the incoming news

121

Taking cd = LA, LV in the divergence calculation gives
∂u (W1 )A = −DB (W0 )BA ,

∂u Q = −DA (W1 )A + 21 S AB (W0 )AB .

Suppose S, N, W1 , Q tend to zero at u = +∞. Then (W1 )A = 21 DB NBA . Use a subscript ∞ for
the limit at late physical time, v = −u → +∞. When N tends to zero there and the integrals
converge with angular derivatives, integration by parts gives
Q∞ = − 12 DA DB (S∞ )AB − 14

∫

|N |2 du.

(17.9)

R

The sign of the flux comes from integrating the transport equation from u = +∞ to u = −∞.
This is the angle-dependent balance law in the present normalization. See [5, 49, 21] for the mass
and flux laws at null infinity.
For M the Schouten curl gives MAB = ∇A PBV −∇B PAV . The first step of Lemma 17.3 therefore
expresses M smoothly in tangential shear jets alone. If the shear tends with its jets to a timeindependent tensor S∞ , the resulting expression M∞ = M(S∞ ) is linear on such data. Indeed
(17.8) applied at fixed d > 0 and then passed to the limit gives M(dS∞ ) = dM(S∞ ). Taking the
derivative at d = 0 identifies the value with the differential of M at zero applied to S∞ . The same
differential computes the limiting value for the linearized problem.

17.4

The two ends of the reference cone

Use the common generator labels n = X/R in the two end charts, and the time normalized by
u = 1/R + O(R∞ ) at the vertex, as in Section 16.4.1. The frame extends along the generators by
integration. In the stationary collar −(t + r) is another Bondi time in the same labels, so
u = −(t + r) + α∗ (n)
there. The smooth shift α∗ is determined on one cut. In particular u ranges over R on every
generator.
At the vertex the flat model is g = η, Ω = (T 2 − R2 )/2, with inertial coordinates (t, x) =
(−T, X)/Ω. Its affine coordinates are
u = −(t + |x|) = 2/(T + R),

w = 1/|x| = Ω/R.

On a fixed annulus in (T /d, X/d) about the nonvertex face, (16.4) and (16.8) put the metric and
scale of the reference within O(d4 ) of these flat fields to every fixed scaled order. On the face the
angles coincide, ū agrees with the flat value up to a rapidly decreasing error, and the multiplier
giving the round metric is determined on the face by the angular metric. One can extend it locally
constantly along coordinate time lines.
All coordinate and scale changes in Lemma 17.1 are regular on this fixed annulus. Both changes
of gauge and the transformed fields, including W by smooth division, therefore agree with their
flat counterparts up to O(d4 ) in scaled jets. In particular, if the compact scale is aw, the scaled
compact scale is (a/d)w̄. Taking d ≍ 1/u and undoing (17.8) gives
S∗ = O(u−3 ),

N∗ = O(u−4 ),

W∗,j = O(u−5+j )

(u → +∞)

(17.10)

with all angular and scaled time derivatives. Hence the reference has the zero early limits needed
in (17.9) even when its news is not Schwartz.
At the other end, in the unshifted frame, the Schwarzschild conformal metric is the product
2 du dw + (−w2 + 2m∗ w3 ) du2 + q.

## PDF page 122

17 Cone data determined by the incoming news

122

The two factors have sectional curvatures k = −1 + 6m∗ w and 1, respectively. Subtracting the
metric–Schouten product gives Cuwuw = −(k + 1)/3 = −2m∗ w. The shear vanishes, and sphere
isotropy gives W0 = W1 = 0. A shift of time leaves L and the scale on the face unchanged. Angular
tangents change by multiples of L and V by a tangential vector. Hence the three Weyl values are
unchanged, while (17.3) gives, for sufficiently negative u,
S∗ = 2(D2 α∗ )tf ,

17.5

Q∗ = −2m∗ .

N∗ = 0,

The mass, the change of cuts and the angular tensor

Write
I(n) = 81

∫

|N |2 du,

DDB = DA DB BAB .

Hα = 2(D2 α)tf ,

R

The shear is zero at the vertex. Since N (u, n) = −N (−u, n), its late value and the angular energy
flux in the marked frame are
∫ −∞

∫ +∞

N (u) du =

S∞ =

N (v) dv,

−∞

+∞

I = 18

∫ +∞

|N (v)|2 dv.

−∞

The limits on the first integral are in the direction of physical evolution.
Applying (17.9) to the reference gives the first identity below. The second follows by commuting
derivatives on the unit sphere.
m∗ = I∗ + 14 DDHα∗ ,

DDH = ∆(∆ + 2),

∆ = DA DA .

In particular the average of I∗ is m∗ > 0 and its dipole vanishes.
Take 0 < ϵ < ϵ0 and ∥N − N∗ ∥k,∗ ≤ ϵ with N Schwartz and the norm of (16.1). To reproduce
the mass identity with flux I we must first remove its dipole, since DDH annihilates the first
harmonics. Define the flux four-vector by
p = avgS2 I(n)(1, n),
using normalized round area. We use the outward label n here. Using the incoming direction −n
reverses the spatial signs and leaves the rest mass and the zero-dipole condition unchanged. Under
a Lorentz change of frame I ′ ◦ F = K −3 I by (17.3), since the squared norm acquires K −4 and
the time differential acquires K. The area measure contributes K 2 . Hence p transforms by the
Lorentz map taking (1, n) to K −1 (1, F (n)). By integration p = (m∗ , 0) + O(ϵ). Since m∗ > 0, a
boost of size O(ϵ) takes p to its rest frame.
We now use N, I, S for the data after this boost, continuing to compare them with the unchanged
reference. In the time coordinates rescaled on the dyadic intervals of (16.1), the boost and its
inverse are O(ϵ) from the identity in each fixed smooth norm. Thus transforming the difference
N − N∗ preserves its weighted bound up to a constant. Transforming N∗ changes it by O(ϵ) in
the same norm, by (17.10) with one more derivative and stationarity at the other end. This also
proves persistence at higher orders. The boosted news remains Schwartz. At the end we use the
inverse frame change to recover the specified marking.
In the rest frame define
m = avgS2 I,

I + 14 DDHα = m,

B − = S∞ − Hα.

(17.11)

The kernel of ∆(∆ + 2) on the unit sphere consists of the constants and first harmonics, and
4(m − I) is orthogonal to them. Fix the kernel components of α to equal those of α∗ . Take B to
have antipodal pullback B − . Integration and elliptic estimates give
|m − m∗ | + ∥α − α∗ ∥C l + ∥B∥C l ≤ Cl ϵ

## PDF page 123

17 Cone data determined by the incoming news

123

for each prescribed finite l if k is sufficiently large.
By (17.9), Q∞ = −2m − 21 DDB − . Thus the shear and Q at the late end equal the sum of
the Schwarzschild values in the frame u = −(t + r) + α and the variations for hB at unshifted
Minkowski space, by (16.2). The same holds for M by its linear dependence on limiting shear.
This matches all of W2 . We next check that the components left unmatched are small enough in
the rescaled charts.

17.6

Quantitative matching in affine coordinates

All bounds below include angular and scaled time derivatives through any fixed order upon choosing
k sufficiently high. They persist at every higher order with constants allowed to depend on the
news and the order. For clarity, a bound O(|u|p ) with scaled time derivatives means that (u∂u )a Db
preserves this bound in the indicated range of orders.
17.6.1

The vertex and bounded time intervals

Near the vertex,
S − S∗ = O(ϵu−2.9 ),

Wj − W∗,j = O(ϵu−4.9+j ).

Integrate the news difference from the early limit for the first estimate. For the second, start with
the derivative of the news for W0 and integrate (17.7), using the zero limits from Lemma 17.2 and
(17.10). Angular derivatives preserve powers and the products involving S decay faster. Even at
j = 3 the bound on the derivative of W4 − W∗,4 is integrable. The same equations give the scaled
derivative bounds. In units d ≍ 1/u the errors are O(ϵd3.9 ) by (17.8), smaller than the allowed
error O(ϵd3.85 ). Continuing the integration gives O(ϵ) errors on every fixed compact portion.
17.6.2

The spatial end

Form the sum of the exact shifted Schwarzschild fields and the linear variation for hB at unshifted
Minkowski space, taking the variation after conversion to affine gauge. For d ≍ |u|−1 the rescaled
parameters are dm, dα and dB. The departures from flat space of the exact fields and the size of the
linear variation in these units are O(d) and O(ϵd) respectively, by Section 16.5.2 and Lemma 17.1.
This applies also to the coordinate and scale changes.
The comparison shear and W2 are constant in u with the matched values. Both contributions
to W0 , W1 vanish. For the linearized field this follows for W0 from constant shear, hence W1 is
constant by transport. Its scaling weight is zero and its rescaled size is O(ϵd) for arbitrarily small
d, proving W1 = 0.
For v = −u sufficiently large the unscaled errors satisfy
S
W0
W1
W2 W3 W4
bound up to Cϵ v −2.9 v −4.9 v −3.9 v −2.9 1
v.

(17.12)

The first three follow from the news and the formula for W1 . Integrate the W2 equation from
the matching limit at infinity. For the last two components integrate instead from a fixed large
v, where errors are O(ϵ) by Section 17.6.1 and the choice of model. The derivative error in W3
is integrable, being bounded by angular derivatives of the W2 error and the product of bounded
shear with W1 . In the W4 equation the derivative error is O(ϵ). In particular the product S ∗ W2
on the comparison side uses only the exact Schwarzschild factors, since the transport equations
for hB are linearized at flat space. These bounded factors differ from their counterparts in the
solution by O(ϵ), including the constant linearized corrections. This proves (17.12) and, by the

## PDF page 124

17 Cone data determined by the incoming news

124

same equations, its differentiated versions. The weights d2 , d3 of W3 , W4 now give O(ϵd2 ) in units.
Thus no choice of integration constants for these two components is needed at the spatial end.

17.7

Cone data in the compact charts

We prescribe a change from compact to affine coordinates and a positive multiplier a for which
the compact scale is aw. Only the jets of this change along the face enter the formal solution. By
Lemma 17.3 and Section 17.6, the remaining task for the cone estimates is to control this change
with enough derivatives. In particular we shall control the jets of H, J through order three in
addition to the field jets in Proposition 16.5.
17.7.1

On bounded intervals

Use the reference change of coordinates and multiplier. The field and gauge jets then have errors
O(ϵ) on each fixed compact interval, by Lemma 17.3 and Section 17.6.1. On the fixed transition
region of Section 16.5.2 the comparison fields also differ from the reference by O(ϵ).
17.7.2

At the timelike vertex

Use the flat change of Section 17.4 sufficiently near the vertex. Interpolate to the reference change
on a single dyadic annulus by a fixed scaled cutoff. Use the round exponential map to interpolate the
angular components. Both changes send the cone to w = 0 and induce the same angles there. They
differ in scaled jets by O(d4 ). Choose the annulus so close to the vertex that d4 ≤ ϵd3.85 throughout
the region of change. Thus the interpolation keeps the multiplier positive, the coordinate change
regular and the time strictly monotone. Changing the evaluation point on the affine face adds
at most O(d4 ) by the smooth scaled reference bounds. Combining with the O(ϵd3.9 ) errors of
Section 17.6.1 gives the required estimates by Lemma 17.3. From this annulus out to a fixed small
radius we use the unmodified reference change. Its scaled bounds in Section 17.4 and the same
affine error bounds apply uniformly, independently of where we place the transition.
We must also verify smoothness in the original Cartesian chart. Where the change is flat, every
transformed jet agrees with its flat counterpart up to errors vanishing to all orders at the vertex.
Indeed the flat change, including division by powers of R and differentiation, costs only finitely
many powers of d at each fixed order. This loss is harmless by Lemma 17.2.
Assign the flat jets at the vertex itself. These are jets of smooth fields by Whitney’s theorem [59,
Theorem I]. To check the remainder condition, use the graph T = |X|.
√ Two points x, y on it are
joined by lifting the straight spatial segment, with length at most 2 |x − y|. Subtract the full
Taylor polynomial of order l at x from the jets
√ along this path. At order l the difference is
bounded by a modulus of continuity at distance 2 |x − y|. The jets differentiate tangentially into
one another off the vertex, so successive integrations bound the order j remainder by o(|x − y|l−j ),
for j ≤ l. Paths through the vertex split there by continuity. This argument works equally for the
gauge sources.
17.7.3

At spatial infinity

Start with the exact change from the inversion chart (16.6) for Schwarzschild mass m to affine
coordinates with shift α. To this change and its scale multiplier add their variations for hB at
unshifted flat space. For the sphere-valued component add in R3 and project back radially. Both
models send the face to w = 0. The variations of the angles and the time vanish on the face

## PDF page 125

17 Cone data determined by the incoming news

125

because the frame for hB uses the fixed unshifted cuts and labels. Thus the resulting frame there
has exactly
n = X/R,
u = −(R − T )−1 + α(n).
In scaled units the exact changes differ from the flat ones by O(d), and the variations are O(ϵd),
including the multiplier a/d. Regularity and positivity follow on the small annuli.
The estimates must compare the output jets to the exact Schwarzschild jets plus a variation
taken at flat space. To see why this is legitimate, let Φ denote any of the smooth finite-jet maps of
Lemma 17.3, including the prescribed gauge change. Write x0 for its flat inputs, xm for the shifted
Schwarzschild inputs, and b for the linear variation of inputs at x0 . These inputs consist of the
shear and Weyl data with tangential derivatives, and the jets of the changes. In the scaled compact
charts the new inputs have the form xm + b + O(ϵd2 ). In fact (17.12) gives this accuracy in affine
coordinates. Evaluating b at the shifted point costs only O(ϵd2 ) by its O(ϵd) derivative bound
and the O(d) shift. The same bound covers the difference between adding the angular variation in
local coordinates and projecting the ambient sum. Since xm − x0 = O(d) and b = O(ϵd), Taylor’s
formula gives
(
)
Φ xm + b + O(ϵd2 ) = Φ(xm ) + DΦ(x0 )b + O(ϵd2 ).
The two explicit terms are precisely the compact comparison fields and sources of Section 16.5.2,
since in the exact and linearized calculations the two changes of gauge undo one another. The
chain rule gives the same estimate after tangential differentiation. For persistence only the loworder quantities needed for invertibility and positivity must stay in fixed regular ranges.
Join to the reference change on a fixed annulus in the stationary collar. The changes differ
there by O(ϵ) because (m, α, B) is close to (m∗ , α∗ , 0). The interpolation used at the vertex again
preserves the angles on the face and strict monotonicity of time. Thus the rescaled estimates
hold throughout, and the frame covers the whole real time axis on each generator. Undoing the
rest-frame boost in the marking restores the prescribed news and preserves the zero early shear by
(17.3).

17.8

Extension of the gauge sources

The gauge sources must be defined on the whole evolution region. We have uniform cone estimates
for their jets through order three. The allowed loss of a quarter power of the distance to the
cone at order four lets us extend all jets without imposing any further bounds on the transverse
coefficients.
Let G denote either source minus its comparison value, and let f be the error weight of Section 16.5. Choose any smooth realization of G, using Section 17.7.2 at the vertex. It already
satisfies the bounds sufficiently close to the vertex. Indeed the new sources have zero jet there,
since the metric jet is flat and the background is Minkowski. In scaled units the realized new
sources are bounded by d4 in each of the prescribed finitely many orders after shrinking the neighborhood. The comparison sources are O(d4 ) there by (16.4), and d4 ≤ f after further shrinking.
The radius may depend on the solution and ϵ.
Elsewhere use product charts at the face with scaled depth coordinate z ≥ 0, uniformly regular
on the dyadic regions. On a slightly enlarged chart let P3 be the Taylor polynomial of the realization
in z through order three, multiplied by a fixed cutoff equal to one near zero. It has the required
O(f ) bounds, by the tangential cone estimates. Write G − P3 = z 4 a with a smooth. The local
replacement
P3 + χ(z/δ) z 4 a
has all the prescribed jets if χ is smooth, supported in [−1, 1] and equal to one near zero.

## PDF page 126

17 Cone data determined by the incoming news

126

For l ≤ 4 unrestricted derivatives and any fixed number of conormal derivatives, in any order,
the second term is bounded by Cδ 4−l on the chart. Indeed after setting z = δζ it has a factor δ 4 .
Each unrestricted derivative costs at most δ −1 . Conormal vector fields are smooth combinations
of tangential coordinate derivatives and z∂z = ζ∂ζ , costing no power. The constant may depend
on the realization on this chart. At l = 4 multiplying by z 1/4 improves the bound to Cδ 1/4 . Thus
we can choose δ separately for each chart to meet the required estimates. Control at least the
prescribed conormal orders on every chart, and let the number controlled tend to infinity toward
spatial infinity. Every higher order is then covered except on a compact region and at the vertex,
where smoothness and the vertex estimates give persistence.
Use a partition of unity of bounded overlap with bounded scaled derivatives. Extend by zero
away from the face charts and join by a scaled cutoff to the original realization inside its region
of validity at the vertex. All jets agree on overlaps, and the bounds persist by the product rule.
Adding back the comparison sources completes the construction in Proposition 16.5.

17.9

Compact pulses with prescribed leading data

Truncating the early tail gives Schwartz news arbitrarily close to the reference by (17.10). A truncation alone changes both integrals in (17.11). We now show how to prescribe them simultaneously.
This statement depends only on the two reference integrals and the decay of the reference news.
Lemma 17.4 (A local right inverse on compact pulses). Let N∗ (u) be a smooth family, u ∈ R, of
symmetric trace-free two-tensors on the unit sphere. Assume it vanishes for sufficiently negative u
and satisfies the bound in (17.10) with all scaled time and angular derivatives. Suppose
−

∫
R

N∗ du = Hα∗ ,

1
8

∫
R

|N∗ |2 du = m∗ − 14 DDHα∗ ,

m∗ > 0.

Fix any finite order k in (16.1) and ϵ > 0. Write Π≥2 for projection off constants and dipoles. For
all sufficiently large L the map (17.11) from news with vanishing flux dipole to (m, α, B − ) has a
continuous local right inverse near
(m∗ , α∗ − L−4 Π≥2 α∗ , 0).
Use the product of the real line, smooth functions with the constant and dipole of α∗ fixed, and
smooth symmetric trace-free two-tensors on the sphere. The right inverse takes values in Schwartz
space, with support in a common bounded time interval for fixed L and with distance less than ϵ
from the reference in (16.1). Each such triple admits an infinite-dimensional family of pulses with
these properties. In particular one can keep m = m∗ and B = 0.
Proof. Use a smooth cutoff in u/L to keep N∗ on u ≤ L and set it to zero on u ≥ 2L. The loss in
the integrated shear is O(L−3 ) and that in the flux is O(L−7 ) with every fixed number of angular
derivatives. Multiply the truncated news by 1 − δ, where δ = L−4 . For a target triple prescribe
Star = Hα + B − ,

Itar = m − 41 ∆(∆ + 2)α.

At the central triple these are (1 − δ)Hα∗ and (1 − δ)I∗ + δm∗ , respectively. In a fixed late interval
on which N∗ = 0, add a bump of integral −1 times the difference between the target shear and the
shear so far. The sign accounts for integration from +∞ to −∞. At the center the correction has
size O(L−3 ) and costs O(L−6 ) in flux by disjointness of supports. Thus at the center the resulting
flux Ipre satisfies
(
)
Itar − Ipre = δ m∗ + (1 − δ)I∗ + O(L−6 ).

## PDF page 127

18 Evolution from past null infinity

127

The deficit is positive even at zeros of I∗ , since m∗ > 0. Fix L large. By continuity it stays strictly
positive on the sphere throughout a neighborhood of the triple.
∑
Choose finitely many smooth trace-free tensor sections Ei with i |Ei |2 = 1 by using local unit
sections and a smooth partition with sum of squares one. ∫ In further disjoint late intervals take
smooth, compactly supported zero-mean functions bi with b2i du = 8. Add
√

Itar − Ipre

∑

bi Ei .

i

The flux and shear now agree exactly with the targets. In particular the dipole of the flux is zero.
At the central triple the square root is L−2 times a function bounded in every fixed smooth norm as
L → ∞. The cutoff error is O(L−0.1 ) by (16.1) and (17.10). The amplitude error tends to zero in
this weighted norm and the corrections on fixed intervals tend to zero there too. Choosing L large
and then shrinking the neighborhood proves the assertion on size. All operations are continuous
into Schwartz space since the support is fixed. Finally, a small arbitrary smooth perturbation on
a separate bounded interval can be included before both corrections. Positivity and the strict size
bound persist, and the resulting news retain the prescribed perturbation there.

18

Evolution from past null infinity

We prove Proposition 16.6 using the data of Proposition 16.5. The full jets on the cone give local
smooth solvability. The harder question is how to reach the entire spacelike surface with small
error, including the portion arbitrarily close to i0 . The cone estimates control three transverse
derivatives of g, two of P and only the value of W . Ordinary high-order wave energies would
require data outside these ranges.
We keep the three different counts when commuting the equations and add many derivatives
tangent to the cone. Two features make this possible. The term coupling W into the P equation
has a factor Ω, and commuting the wave operator with a vector field tangent to the cone gives a
second transverse derivative whose coefficient vanishes there. Each zero allows us to replace one
transverse derivative by a vector field tangent to the cone. A second difficulty is that the resulting
energies may diverge at i0 . We integrate with a fixed multiplier in each end chart and use the error
weight f to sum the fluxes all the way from the vertex and along the shrinking annuli.

18.1

Local evolution and the conformal constraints

18.1.1

Structure of the wave system

We use (10.5), with coordinate source H and scalar curvature source J as in Section 16.5.1. Thus
j = J/6 and the gauge violation in (10.6) is g ab (Γ − Γ̄)µab − H µ . In a Cartesian end chart with flat
background put
d = g ab ∂a ∂b ,
D = (∂g, H),
D2 = (P, J, ∂H, D2 ).
Here D2 denotes the products of two entries of D. Up to sums, contractions and coefficients smooth
in g, the component equations are
F
g
P
W

dF
D2
D ∂P + D2 P + ΩW P + ∂ 2 J + D ∂J
D ∂W + D2 W + ΩW W.

(18.1)

## PDF page 128

18 Evolution from past null infinity

128

In particular the reduced tensor wave operator has eliminated second metric derivatives from the
equations for P, W . The equations for Ω, s have the same wave principal part. In other charts
we also allow smooth background terms in D, D2 and smooth dependence of the coefficients on
position. We solve on symmetric g, P and double two-forms W using the algebraic projection of
Lemma 10.3.
18.1.2

Inflow and outflow

Use the compact evolution from the vertex to the bent disk, then the evolution from an annulus
on that disk along θ = T − .4R < 0 in Section 16.4. For now assume that the metric stays close
enough to the reference to preserve strict temporality of the two foliations and the spacelike outflow
condition at T = .1R. On the cone the jets already prescribe nullness and the inflow orientation.
At the ends the strict inequalities for the spacelike faces have a fixed margin in the units (16.8).
Any smooth wave solution realizing the jets solves the conformal equations in gauge. Indeed
all the algebraic and differential errors of Lemma 10.3 vanish to infinite order on the cone. In
the energy uniqueness argument for each homogeneous subsidiary system the null inflow flux is
therefore zero. The energy on the first balls tends to zero by smoothness as they contract to the
vertex. On any closed truncation of the annular evolution the initial energy is zero by the result
on the disk, and the spacelike outflow contributes with favorable sign. This proves the required
uniqueness for the subsidiary systems. In particular we can use the first-order conformal identities
in estimates for the wave solution.
18.1.3

From full jets to a smooth solution

For characteristic constructions at past timelike infinity see Friedrich [17], Paetz [42] and Chruściel–
Paetz [15]. Here the existence of a smooth realization of compatible full jets enables a direct
reduction to a spacelike Cauchy problem, in the spirit of Rendall [47]. We give the argument also
for restarting at a cut of the cone.
Choose a smooth realization F0 of the jets of all the fields, extending the gauge sources smoothly
through the cone. Shrink the neighborhoods so that the metric of F0 is Lorentzian and the time
levels are spacelike for it. The residual obtained by substituting F0 into the reduced equations
vanishes to infinite order on the cone, vertex included. Add this residual as forcing on the exterior
side only. Extension by zero to the interior gives a smooth forcing, since all derivatives match,
including at the vertex. Start at T = 0 with the Cauchy data of F0 . The spacelike Cauchy theorem
for smooth quasilinear wave systems applies locally [58, Chapter 16].
In the exterior the new solution agrees with F0 . To see this, write the linear difference equation
with the principal metric of F0 . The principal coefficient difference times the second derivatives of
the new solution is a zeroth-order term with bounded coefficients on the local existence interval.
The cone is a null outflow boundary for this exterior problem with the metric of F0 . Energy
uniqueness thus applies, with outer walls moving inward faster than the characteristic speeds if
localization is needed. This choice of principal metric justifies the flux sign before the boundary
values of the new solution are known. Smoothness across the cone gives precisely the prescribed
interior jets.
At a later cut, extend the interior Cauchy data by those of F0 on the exterior. All derivatives
agree at the cut. The same forced Cauchy problem continues the solution. Interior points use
ordinary spacelike evolution. On the first annulus take the data of the disk, which extends past
the outflow edge. At later cuts the smooth data may be extended freely through that edge. The sign
of the flux gives independence of the extension. The null and spacelike side faces of each annulus

## PDF page 129

18 Evolution from past null infinity

129

are disjoint. Local solutions agree on overlaps by difference energy in shrinking neighborhoods,
using the common exterior solution where necessary. At the join the two solutions agree to all
orders by the spacelike equations. This also proves uniqueness for the given jets.
On any compact truncation, it now suffices to preserve the metric margins and bound all
derivatives up to a putative last time outside the vertex. Indeed the balls or annuli form a smoothly
trivialized family there. Bounds on space and time derivatives of every order give smooth limiting
data right up to their edges, with the prescribed jets on the cut. These data allow another
restart. The constants in this continuation criterion may depend on the truncation. We first
obtain estimates whose constants are independent of it.

18.2

Slice norms and the scale equation

18.2.1

Conormal derivatives

Write ∆F = F − Fc for the difference from the comparison field of Section 16.5.2. In either end
chart let Z range over the rotations, boosts T ∂X i +X i ∂T and dilation T ∂T +X i ∂X i . We use the flat
wave commutations of the vector field method [30]. These fields generate over smooth coefficients,
locally in the scaled charts, all smooth vector fields tangent at the cone. Indeed the radial boost
and dilation give the two null dilations (T ± R)∂T ±R by taking linear combinations. One generates
the longitudinal direction on the cone, while the other vanishes simply in the transverse coordinate.
Rotations span the angular directions. At the center of a vertex ball, T > 0 and the boosts and
dilation already span. Off the cone all directions are spanned, uniformly at fixed positive scaled
distance from it.
Fix K ≥ 40. Write ∂ p Z k for any word of p ordinary coordinate derivatives followed by k of
these conormal derivatives, acting on components. Use the ranges 0 ≤ p ≤ p∗ , 0 ≤ k ≤ k∗ in the
table
F p∗
k∗
l
g 3
K
3
(18.2)
P 2
K
4
W 0 K + 1 4.
The extra conormal derivative of W is needed for the coupling to P . Here l equals the exponent
in (16.8) plus p∗ .
In the end charts let YF be the sum of the slice L2 norms of ∂(∂ p∗ Z k ∆F ) for all these words
and components, with fields and derivatives in scaled units. We freeze d when differentiating. The
corresponding square root of the unscaled derivative energy is comparable to
el (d)YF ,

el (d) = d1/2−l .

(18.3)

Indeed Z is invariant under rescaling, the final derivative costs d−1 , and the volume contributes
d3/2 to the norm. On the intervening compact region use a fixed finite cover, with local conormal generators. There YF includes the undifferentiated fields ∂ p Z k ∆F and their first spacetime
derivatives for all p ≤ p∗ . Cutoffs and smooth changes of frame are allowed in this convention.
Commuting an ordinary derivative and a conormal field gives a smooth combination of ordinary
derivatives.
18.2.2

Traces and products

Write ∥a∥H = ∥a∥L2 + ∥∂a∥L2 on a slice, including time differentiation. In scaled units,
∥∂ p Z k ∆F ∥H ≲ f + YF ,

p ≤ p∗ ,

p + k ≤ p∗ + k∗ .

(18.4)

## PDF page 130

18 Evolution from past null infinity

130

First take k ≤ k∗ . Move the conormal derivatives to the outside to see from the given data that the
traces of the commuted fields on the cut are O(f ), also after tangential differentiation. At p = p∗
Poincaré’s inequality with these boundary values controls the undifferentiated fields. It applies
uniformly on the scaled balls and annuli, using just the boundary sphere on the cone. Descending
in p, the first derivatives at each level have already been estimated. For k > k∗ expand the excess
conormal fields into ordinary derivatives with bounded scaled coefficients. This proves (18.4) and
allows passage between the two norm conventions on fixed slices.
Call a factor with the H bound in (18.4) regular, and a factor with one additional ordinary
derivative, controlled only in L2 , rough. Call orders p + k ≤ K − 6 low, counting any additional
derivative. This leaves room for at least three more conormal derivatives. Use the same terminology
for factors with the corresponding bounds from other sources.
Lemma 18.1 (Products near the null boundary). On a scaled slice a product with at most one
rough factor and at most one factor above low order has L2 norm bounded by a constant times the
product of the respective bounds. For low factors include the bounds with up to three additional
conormal derivatives. The rough factor and the factor above low order may be distinct.
Proof. In a collar use product coordinates (z, ω) on each slice, where z ≥ 0 measures depth from
the cut and ω labels points on it. Two angular derivatives and one depth derivative give L∞ for
each low regular factor by Sobolev in the two variables separately. A low rough factor is in L2z L∞
ω ,
2 . Thus their product is in L2 . A high rough
while a regular factor of any order in range is in L∞
L
z
ω
factor can be put directly in L2 . Away from the collar, including at spacelike outflow, use ordinary
slice Sobolev since the conormal fields span.
For a regular factor a vanishing on the face we can divide by z at the expense of one further
ordinary derivative in the regular bounds. In the product chart,
∫ 1

(∂z a)(σz) dσ.

a/z =
0

The averaging operator on the right has depth L2 norm at most 01 σ −1/2 dσ = 2. Differentiate the
formula in depth, time at fixed depth, or angle for the H estimate. Additional angular estimates
follow in the same way.
The comparison fields and sources have bounded scaled derivatives. Their deviations at the
ends from flat space with its specified quadratic scale are bounded through the orders in use by
∫

{

Cbd ,

bd =

d4
d

at i− ,
at i0 .

(18.5)

This follows from (16.4) and Section 16.5.2. In particular the full P, W have bounds of size
O(bd + f + YF ) in their respective ranges. In the same units the residuals of the comparison
equations are O(f ), by (16.9) and the use of the exact reference near the vertex.
18.2.3

Recovering the scale on each slice

Set U = (Ω, dΩ, s) in scaled units. The first two equations in (10.3) give a linear system in every
direction,
∂a U = Aa U,
Aa = Aa (g, ∂g, P ).
The coefficients are smooth functions of the displayed entries. When f + Yg + YP ≤ 1 and the
metric margins hold, we claim
∥Z k ∆U ∥H + ∥∂ p Z k ∆Ω∥H ≲ f + Yg + YP ,

k ≤ K + 1,

p ≤ 2.

(18.6)

## PDF page 131

18 Evolution from past null infinity

131

Subtract the comparison equation and integrate from the cut along paths on the slice of bounded
scaled length. At order zero the coefficients are bounded and the forcing (Aa − Aa,c )Uc minus the
comparison residual is O(f + Yg + YP ) pointwise. The cut values are O(f ). At successive conormal
orders the leading coefficient remains Aa . Commutators with ∂a use first derivatives at lower
conormal orders only, which the system gives directly. Thus integration gives pointwise bounds for
Z k ∆U and its first derivatives, say for k ≤ K − 7.
For higher orders the differentiated forcing is bounded in slice L2 since in each product the factor
of highest order uses (18.4) or the preceding induction step, and the others have the pointwise
bounds just obtained. The cut values are still controlled by tangency. On a ball, take radial paths
in smooth ball coordinates. After Gronwall along each radius, the L2 bound for the source integral
follows from
∣
∣∫
∫
∫
1

0

∣ 1

r2 ∣∣

r

∣2

h(s) ds∣∣ dr ≤ 31

1

s3 |h(s)|2 ds

0

by Cauchy–Schwarz and reversal of integration order. On annuli use bounded interval integration.
For the compact slices one can extend local conormal generators by cutoffs and use a smooth frame
on each ball. Recover first derivatives from the system at each step. Finally ∂ 2 Ω is algebraic in
U, g, ∂g, P . Both ∂g and P are regular with K + 1 conormal derivatives by (18.4). Moving the two
ordinary derivatives past Z k adds terms with at most two ordinary derivatives and fewer conormal
ones, controlled inductively. Differentiating the algebraic identity once more for the H bound uses
at most one rough factor. This proves (18.6) without dividing by Ω.

18.3

Wave estimates with few transverse derivatives

Set X = f + Yg + YP + YW and assume X small. For each a = ∂ p Z k ∆F in the Table (18.2), we
will prove in scaled units
{

∥□g a∥L2 ≲

X
f + (bd + X)X + 1{F =g} YP

on the compact middle region,
in the end charts.

(18.7)

Here □g acts on each component as a scalar. The difference from d consists of first derivatives
with coefficients O(bd + X) at the ends. There the linear P term in the metric equation is the only
coupling among the unknowns that need not carry a small coefficient.
18.3.1

Nonlinear sources

Subtract the comparison equations, using the true principal operator on ∆F . The coefficient
difference multiplying ∂ 2 Fc satisfies the regular bounds, and ∂ 2 Fc costs O(bd ) at the ends, also
after the required differentiations. It remains to estimate differences of the right sides of (18.1) and
commutators with d. The product rule distributes at most K + 3 derivatives among terms with
at most two derivatives initially. Even allowing an extra derivative for division by z, two factors
above order K − 6 cannot occur.
In the metric equation three ordinary derivatives of P are allowed as a rough factor. A rough
∂g in D2 requires all three ordinary derivatives on that factor. Gauge source differences satisfy
regular bounds of size O(f ) through three ordinary derivatives and rough bounds through four,
with the required conormal derivatives. Indeed the squared loss at the fourth derivative is at worst
z −1/2 , integrable in depth. Four ordinary derivatives arise only from ∂H in the metric equation
and ∂ 2 J in the Schouten equation. Their multipliers are regular.
In the Schouten equation ∂P can be rough, but its multipliers are regular. The term ΩW P
requires a separate argument. One ordinary derivative of W is allowed. If both land on W , then

## PDF page 132

18 Evolution from past null infinity

132

the scale has only conormal derivatives, so it still vanishes at the cut. This holds for both the
actual and the comparison scale, hence also for their difference. In a collar the relevant pair of
factors can be written
(Z i Ω) ∂a ∂b Z j W =

Z iΩ
(z∂a )∂b Z j W,
z

i + j ≤ K,

with the same identity for the comparison or difference factors. The quotient is regular by (18.6)
and the depth estimate. The field z∂a is conormal. Commuting it past ∂b costs only a first
derivative, leaving at most K + 1 conormal derivatives and one ordinary derivative on W . Off the
collar use conormal spanning directly.
In the W equation there are K + 1 conormal derivatives and no ordinary commutations. The
factor ∂W may be rough, while g, ∂g, P, Ω are regular at this order. This verifies the hypotheses of
Lemma 18.1 in all three equations. In a difference of products, the factor carrying the difference
costs O(X). Each remaining factor of D, D2 , P, W costs O(bd + X) at the ends. In particular
the terms with ΩW contain two curvature factors, so differencing one leaves another. Apart from
the linear P term, terms with just one small factor are prescribed gauge terms or comparison
residuals. Gauge differences and residuals cost O(f ). If the difference instead falls on a smooth
metric coefficient, the small factor remains. This gives the asserted source bounds.
18.3.2

Commutators at the null face

For each conormal generator form
dZ − (Z + cZ )d,

cZ = 2 for the dilation,

cZ = 0 otherwise.

On the compact middle region take cZ = 0 for all local generators. The second-order coefficient
is −LZ g −1 − cZ g −1 . At either end the entire commutator vanishes for the constant Minkowski
′
metric. After k commutations each error is a differential operator of order at most two on Z k ∆F ,
k ′ < k. Its coefficients are linear in g −1 and its conormal derivatives through order k − k ′ , with
smooth fixed factors. By flat cancellation we may replace g −1 by g −1 − η −1 at the ends.
Each second-order coefficient tensor A satisfies A(dz, dz) = 0 on the face. Indeed the initial
principal tensor has this property by nullness, and Lie differentiation along Z preserves it. The flow
preserves the face and therefore its conormal line. In the iteration, commuting an error operator
produces a Lie derivative of its principal tensor and terms of lower differential order. This proves
the assertion at every step.
Now apply the p ordinary derivatives. If any hits a coefficient, even that of the original principal
operator, at most p + 1 ordinary derivatives land on the input. The input may be rough but the
coefficient is regular, and at the ends differentiation kills the constant flat part. If all p land
on the input of a second-order error, put the two derivatives of the operator outermost. Pass to
coordinates adapted to z. Unless both derivatives are transverse, one is conormal. In the transverse
term write
Azz ∂z2 = (Azz /z)(z∂z )∂z .
The coefficient quotient is regular even if the coefficient has K + 1 conormal derivatives, since
one more ordinary metric derivative still fits (18.4). Commuting the chosen conormal field inward
past the ordinary derivatives leaves at most k ′ + 1 ≤ k conormal derivatives and p + 1 ordinary
derivatives on the input. Changes of frame contribute only lower-order terms. Outside the collar
any one derivative can be taken as conormal.
The coefficient and input share the total derivative count. Thus Lemma 18.1 bounds each
commutator by O(X) on the compact region and O((bd + X)X) at the ends. This proves (18.7).

## PDF page 133

18 Evolution from past null infinity

18.4

133

Summing the energies at the two ends

For a scalar component a use the stress tensor
Qbc [a] = ∂b a ∂c a − 12 gbc g ij ∂i a ∂j a.
For a uniformly future timelike multiplier L, ∇b (Qbc Lc ) = (La)□g a + 12 Qbc (LL g)bc . The slice
flux controls the first derivatives, null flux involves only derivatives tangent to the cone, and the
outflow flux can be discarded. On the compact middle region replace Q by Q − 21 ga2 to include
the undifferentiated field. The extra bulk terms are bounded by the full energy. Sum over a
partition of unity and use a fixed future timelike multiplier for the reference. Changes of frame
and derivatives of cutoffs cost at most the full energy by (18.4). With O(ϵ) initial norms and
incoming traces, (18.7) and Gronwall give X = O(ϵ) on this fixed interval as long as the smallness
and metric margins hold.
At each end use the same unscaled fields and the single constant multiplier L = ∂T throughout
the interval. Thus no energy comparison constant is iterated when the scale changes. Both ∂T and
the slice normals retain their timelike margins by closeness to Minkowski space. Sum the fluxes
for the top ordinary orders p = p∗ . The slice energy is comparable to e2l YF2 by (18.3). Set wl = el f .
The table gives the powers of d in wl /ϵ,
l
i−
i0
3 1.35 −0.5
4 0.35 −1.5.
The change of sign is essential. Since d = T increases from i− and d = −θ decreases towards i0 ,
the weights grow geometrically in the direction of evolution at both ends.
Integrate the unscaled divergence identity once, from the initial slice or vertex to the current
slice. Estimate its flux and bulk integrals separately on dyadic intervals of d. On an interval of
scale d the null inflow costs at most Cwl (d)2 . Indeed the scaled tangential derivatives are O(f ) on
the cone and the scaled face measure is bounded. The scaled time length is bounded, and metric
derivatives cost O(bd + X) there. Thus the absolute bulk integral on each interval, or part of one,
is bounded by a constant times the supremum there of
(

[

e2l (bd + X)YF2 + YF f + (bd + X)X + 1{F =g} YP

])

.

(18.8)

In fact the two terms in the divergence have scaling d−2l−3 and the spacetime volume contributes
d4 . The bound now follows from (18.7) and Cauchy–Schwarz on the slices.
Let MF be the supremum so far of YF /f on the end interval and M = Mg + MP + MW . At
the vertex the unscaled initial energy tends to zero by smoothness, and MF is finite. Indeed the
prescribed full jet is flat, so the solution differs from the flat fields to arbitrarily high order there.
By (18.5), YF /f = O(d.15 /ϵ) → 0 for each fixed ϵ > 0. At the spatial end start with YF = O(f )
on the first slice of the interval.
Suppose bd + X ≤ δ. After division by wl2 at the current slice, the earlier dyadic contributions
in (18.8) are summable by the table. Taking the supremum over current slices gives
MF2 ≤ Cin + CMF 1 + δ(1 + M ) + 1{F =g} MP .
(

)

Here Cin includes the inflow and initial energy bounds. The constant C is independent of the
initial
energy. Solve these quadratic inequalities first for MP , MW . Both are bounded by C ′ (1 +
√
Cin + δM ). Substitute the bound for MP into the metric inequality to obtain the same estimate

## PDF page 134

18 Evolution from past null infinity

134

for Mg with a larger constant. For δ sufficiently small the term proportional to δM is absorbed.
We have proved X = O(f ).
Choose the two end intervals first, short enough in d that bd < δ/2 there. The absorption
threshold uses only the uniform scaled constants, independently of the bound obtained on the
intervening compact region. Proceed from the vertex through that region and then along the
shrinking annuli. At fixed cuts (18.4) controls the switch of norms, and the first annular data come
from the disk. Small enough ϵ now strictly improves the assumed smallness of X and preserves the
metric margins, by (18.4) and the closeness of the comparison metric to the reference. Continuity
gives the bounds throughout the smooth existence interval.
By (18.4), (18.6) and the low-order Sobolev estimates, the metric and scale thus have the
required O(f ) difference through one derivative everywhere. At any fixed positive scaled distance
from the cone, spanning and Sobolev give the estimates through any order n with, for example,
K ≥ max(40, n + 10). For each such K only finitely many uniform comparison, source and trace
estimates have entered. We still need smooth existence up to every regular point of the cone and
persistence of the interior estimates on a single solution.

18.5

Smooth continuation and higher orders

18.5.1

Bounds on compact truncations

Suppose a compact truncation has a last time of existence after the vertex. Work from a slightly
earlier regular slice. The constants below may depend on this interval and on the full smooth
jets. The estimates already proved bound g pointwise through order three and P through order
two. They also bound W and many conormal derivatives, including two tangential derivatives in
a collar of the cone. The system ∂a U = Aa U bounds U through order three, since Aa is bounded
through order two.
We first bound the missing transverse derivative of W . In collar coordinates (z, t, ω), with t the
slice time, regard the W equation as a transport system for ∂z W , with transport operator
g zz ∂z + 2

∑

g zi ∂i .

i̸=z

The remaining second derivatives are tangential to the depth levels. The forcing and coefficients
are bounded, with at most linear dependence on ∂z W . Nullness and temporality imply g zt ̸= 0
on the cone, uniformly there on the compact interval. After division by 2g zt the transport field
is uniformly Lipschitz in a collar and its depth component is O(z), since g zz = 0 on the cone.
Backward characteristics from a smaller collar therefore remain in the larger one up to the earlier
slice. One may use angular patches on short intervals or a smooth connection in the collar, with
bounded frame terms. Integration bounds ∂z W . Outside the smaller collar the bound already
follows from conormal spanning.
Now commute the wave equations for all five unknowns with up to three ordinary derivatives
and take the full energy including zeroth order. The new sources in slice L2 are bounded by a
constant times one plus the square root of that energy. Indeed in each principal commutator at
least one derivative hits g −1 , whose first three derivatives are bounded. In D ∂W the first two
derivatives of D are bounded. If all three hit D, put the fourth derivative of g in L2 and use the
transport bound on ∂W . Otherwise put the differentiated ∂W in L2 . This applies also to D ∂P .
The factors of D2 are bounded through order two, and in ΩW W at most one W receives more
than one derivative. In the scalar wave equations the sources dj · dΩ and ΩP ab Pab require at most
a fourth derivative of Ω or a third derivative on one P . All gauge sources are smooth here. Thus

## PDF page 135

19 Recovery and uniqueness of the retarded development

135

every term has at most one factor needing the energy estimate. The prescribed jets bound the null
flux at all orders, so Gronwall bounds the energy.
Induct with n ≥ 4 ordinary commutations. The previous energies bound derivatives through
n − 2 in L∞ by three-dimensional slice Sobolev. A source or commutator term has at most n + 2
derivatives distributed among the unknowns, with at most n + 1 on any one factor. Two factors
can exceed n − 2 only for the split 3 + 3 at n = 4. Then both factors are in slice H 1 , hence in
L4 . In all other terms a single L2 estimate from the new energy suffices. The same flux argument
and Gronwall give the induction step. The slice Sobolev and localization constants are uniform
on this compact interval up to the edges. We have obtained all the bounds needed for the restart
in Section 18.1.3, excluding breakdown on any compact truncation. Uniqueness gives one smooth
solution on their union.
18.5.2

Persistence on the shrinking annuli

On compact pieces persistence follows from smoothness, and at the vertex from the flat jet and
(18.5). At the spatial end we increase K one step at a time on the solution just constructed. In this
induction constants may depend on the solution and the order. We no longer assume smallness of
X at the new order.
Lower the threshold for low factors to K −9. All bounds for such factors, including the additional
derivatives for products and division by depth, now follow at the preceding order. There is still at
most one factor above the threshold. In (18.6) the path integration uses bounded low coefficients,
and the higher-order bounds remain linear in f + Yg + YP . For the wave sources (18.7) the estimate
at the new order becomes
∥□g a∥L2 ≲ f + (bd + f )X + 1{F =g} YP .
Indeed each term previously bounded by (bd + X)X contains both a difference and a factor small
near the end. If the former has high order, the latter costs O(bd + f ). If the latter has high order,
the difference costs O(f ). If a smooth coefficient has high order, the differentiated coefficient costs
at most O(1 + X) and both small bounds remain available. In the principal commutators the
coefficient built from the metric deviation retains its O(bd + f ) low-order bound also after division
by z. The deformation term in the divergence identity uses only low derivatives of g.
For this fixed order start sufficiently close to i0 that the coefficient of X can be absorbed as in
Section 18.4. This choice precedes any estimate of the initial energy at the new order. That energy
is finite on the chosen annulus by smooth continuation, and the incoming flux has the required
weight by persistence of the prepared estimates. Summation gives X = O(f ) at the new order.
This proves persistence by induction and completes the proof of Proposition 16.6.

19

Recovery and uniqueness of the retarded development

19.1

The induced data in a rest frame

Proposition 19.1 (Recovery on a Cauchy surface). For each accuracy and order in (1.1), sufficiently high finite orders and small radius in Propositions 16.5 and 16.6 give a spacelike surface
close to A whose data satisfy that accuracy and have the angular asymptotic model of Theorem 16.2.
Their maximal globally hyperbolic development is a smooth retarded realization of the prescribed
news.

## PDF page 136

19 Recovery and uniqueness of the retarded development

136

Proof. The scale is positive inside. In a collar use its exact zero on the cone, the first derivative
estimate and the uniformly simple zero of the comparison in scaled patches. Elsewhere use the
zeroth-order estimate in the same units. Equations (16.7) therefore give a physical vacuum solution.
Near the end replace A by the static time-zero slice of the matched mass and use its isotropic
radius s0 ,
r = s0 (1 + m/(2s0 ))2 ,
t = 2m log(r − 2m).
Interpolate the graph and marking to the original ones in a fixed annulus. The new graph is
spacelike and inside the margin by Section 16.4.2 and the estimate on m − m∗ . In units 1/d
at s0 ≍ 1/d, the graph and marking differ from the flat ones by O(d(1 + | log d|)), with scaled
derivatives. The slice stays a fixed positive scaled distance from the cone. Inversion and division
by the scaled scale are regular near it. Thus the physical metric there differs from Schwarzschild
plus hB by O(ϵd2 ) in these units. Since hB has size O(ϵd), computing its first variation of the
induced data at the flat metric and flat graph costs O(ϵd2 (1 + | log d|)) by smooth dependence on
the metric and embedding jets. The quadratic error is O(ϵ2 d2 ).
4
Write hSch
m = (1 + m/(2s0 )) δ. With aB , bB from Definition 14.7, in the marked Cartesian chart
we obtain
(
)
( 2
)
−1
h − hSch
(19.1)
m − aB , d (kA − bB ) = O ϵd (1 + | log d|) .
The estimate holds with scaled derivatives at the requested orders and persists to all orders. Multiplying by d−3/2 gives square-summable bounds over dyadic annuli. So does the O(d2 ) difference
−1/2 . The mass
between hSch
m and (1+2m/s0 )δ. For proximity to the reference multiply instead by d
change and angular terms in the normalized pair before multiplication are O(ϵd), also summable
after weighting. The compact-region estimates complete the comparison in (1.1).
The tensor aB is trace-free and divergence-free, so contributes no ADM energy. The trace-free
bB = 12 ∂t hB (0, ·) contributes no linear momentum. Its flux on the unit sphere is proportional to
(∫

∫
S2

Bij (ω)

S2

j ′

)

n δ (−ω · n) dSn dSω = 0,

since the inner vector is parallel to ω. Homogeneity gives this identity at every radius. The errors
in both ADM integrals vanish by (19.1), giving (m, 0).
Suppose the data obey (1.2) in this chart for a possibly different mass. A nonzero homogeneous
term of degree −1 in h or −2 in kA has infinite strong weighted norm. Taking the trace first shows
that the masses agree. Then aB = bB = 0. These are the value and half the time derivative of
hB on t = 0, r > 0. Wave uniqueness in |t| < r implies hB = 0 there. The limiting circle average
gives B = 0. The converse follows directly from (19.1).
The Cauchy property. Join the physical interiors of the two regions across the first annulus,
including its relative interior. The adjusted slice separates the past boundary from the final
boundary. On the compact part it lies in a collar of A, and on the end it lies strictly between the
two bounding graphs. The single temporal function t before the local slab modifications satisfies
dt(Y ) ≥ c|Y |, c > 0, on future causal vectors for an auxiliary smooth Riemannian norm on the
compactification. This follows from compactness and the uniform margin in the end chart, retained
by the perturbed metric. Since t is bounded, every inextendible causal curve has finite auxiliary
length and endpoints in the compactification. Neither endpoint is in the interior.
A future endpoint cannot lie on the smooth null face. For velocities normalized by a temporal
coordinate the derivative of an interior defining function λ is nonnegative on the face and at least
−Cλ near it. Indeed the compact balls of causal velocities depend locally Lipschitz continuously
on the metric. Integration excludes approach to zero from the interior. The same argument works

## PDF page 137

19 Recovery and uniqueness of the retarded development

137

near i0 with λ = T + R. The metric has bounded first derivatives off the origin by the scaled O(R)
estimate. At fixed X, compare the velocity ball to its value on the face, a vertical distance λ away.
The covector d(T + R) stays constant along that segment, so dλ/dT ≥ −Cλ. A past endpoint at
i0 is impossible too. A future curve leaving the origin satisfies R ≤ (1 + o(1))T , whereas T ≤ .1R
near the origin. The vertex i− can only be a past endpoint by its local time T .
At the junction of the two final spacelike faces the upper graph is T = max(.1R, .4R − d0 ). Both
defining differences increase strictly on future causal curves. Consequently no past endpoint lies
there or on the smooth final faces. Every inextendible causal curve therefore crosses the adjusted
surface, exactly once since it always crosses to the future side. This gives a globally hyperbolic
vacuum development with the full marked past cone. In particular every past-inextendible causal
curve there ends on the cone or at the vertex.
By the completeness and past-saturation argument of Lemma 19.3 below, passage to the maximal globally hyperbolic development retains the entire marked past, including the endpoint condition. The marking is the original one by undoing the boost of Section 17.5.

19.2

Uniqueness without a prescribed Cauchy surface

Theorem 19.2 (Uniqueness from the marked past). Suppose that a news field has at least one
smooth retarded solution. Every such solution is globally hyperbolic and past timelike and null
geodesically complete. There is a universal smooth retarded solution, unique up to marked isometry.
It is a maximal globally hyperbolic development.
If two marked news fields with smooth retarded solutions agree just for v < v0 , the past boundary
germs of the solutions there, including at the vertex, are related by a unique marked physical
isometry. In particular, news vanishing on such an interval give a full Minkowski early region as
in Theorem 16.2.
There are two uniqueness problems. To identify the boundary germs we use the radiation and
the regular vertex. The news need not be Schwartz. Their expansion at v = −∞ recovers the
possibly nonflat vertex jet. To compare the interiors we use the past endpoint condition to put a
common Cauchy surface in the identified collar. First we give a completeness consequence of that
condition.
Lemma 19.3 (Completeness and passage to a maximal development). A smooth retarded solution
is past timelike and null geodesically complete. If it has a smooth spacelike Cauchy surface, its
embedding into the maximal globally hyperbolic development of the induced data covers the entire
past of that surface. This development admits the same marked past boundary and is itself a smooth
retarded solution.
Proof. A past-inextendible causal geodesic cannot have a physical past endpoint. Indeed in a
compact chart about such a point the geodesic equation bounds the logarithmic derivative of its
temporal velocity with respect to local time. This uses boundedness of time-normalized causal
velocities. Thus the affine velocity would stay bounded above and away from zero, with bounded
affine derivative, giving a finite affine endpoint and a nonzero limiting tangent. It follows that the
geodesic is past inextendible as a causal curve and has a past boundary endpoint.
In a compact conformal chart there let T be a temporal coordinate, Y a smooth future timelike
field, U the future affine tangent and κ = −ĝ(U, U ) ∈ {0, 1}. Use primes for affine derivatives.
Write E = −ĝ(U, Y ). In coordinate norm, by the cone bounds and the reverse Cauchy–Schwarz
inequality,
√
T ′ ≍ |U | ≍ Ω2 E,
E ≳ κ/Ω.

## PDF page 138

19 Recovery and uniqueness of the retarded development

138

Differentiation gives
E ′ = − 21 Ω−2 (LY g)(U, U ) − κY (Ω)/Ω,

|(log E)′ | ≲ T ′ +

√

κ.

If the affine length were finite, E would be bounded. But |(1/Ω)′ | ≲ E and 1/Ω → ∞. This also
excludes finite length at the vertex.
Now embed the solution as a Cauchy development, with Cauchy surface Σ, by [7]. Every
point in I − (Σ) of the maximal development lies on a future null segment to Σ, by extending a
future null geodesic to the Cauchy surface. The preceding interior endpoint argument ensures
inextendibility as a curve if it is extended maximally as a geodesic. Reverse the segment at Σ.
Past null completeness of the embedded solution and geodesic uniqueness keep the entire segment
in the image.
Near each fixed past boundary point the physical collar lies in I − (Σ) after shrinking. Indeed
take an interior point slightly to its timelike future, still below Σ, by following a timelike curve
issuing from the boundary up to its Cauchy crossing. Openness gives the assertion on a smaller
collar, using the local future side of the cone. This works at the vertex as well. A sequence tending
to the boundary there can have no physical limit in the maximal development. Such a limit would
be in the closed set J − (Σ), already covered by the embedded solution, contradicting Hausdorffness
of its completion. Thus attaching the same smooth boundary collars gives a Hausdorff completion.
Every past-inextendible causal curve in the development has a tail in the embedded past by the
Cauchy property, and so ends on this boundary.

19.3

The vertex jet from the news

Equal news give equal shears by the common zero limit. To deduce equality of the transverse derivatives by (17.4) we must also fix all integration constants at the vertex. The following calculation
recovers them. It uses only the infinitesimal cone and the spinor description of a divergence-free
Weyl field [44, 45]. For the conformal equations and Taylor data on a light cone see also [17, 15].
Lemma 19.4 (Determination of the vertex jet). Use the given marking in the gauge of Lemma 16.4.
At the vertex put L = (1, n), EA = ∂A L(n), and
Tm,AB (n) = (∇m
L,...,L W )(L, EA , L, EB ).
Then as u → +∞,
NAB (u, n) ∼

2u−m−4
Tm,AB (n).
(m + 4)m!
m≥0
∑

(19.2)

The coefficients through u−m−4 determine the curvature field W and its covariant derivatives
through order m at the vertex. In fact, it suffices to know these coefficients through angular derivative order 2m + 4 at a single direction. The full series determines the entire normal-coordinate jet
of the conformal fields.
Proof. Under a conformal change with multiplier b, all-lowered W is multiplied by b. In passing to
the round frame this gives R−1 up to flat terms. The two u-tangents give R4 and the two angular
tangents give R2 by (16.5). Additions parallel to L, also those needed to fix u, vanish by skew
symmetry. Taylor expansion in a parallel frame thus gives
− 21 ∂u NAB = (W0 )AB ∼ R5

∑ Rm
m≥0

m!

Tm,AB

## PDF page 139

19 Recovery and uniqueness of the retarded development

139

by (17.7). Integrate using N → 0 and R = u−1 + O(u−∞ ).
We show that the contractions in the formula determine the components they do not directly
measure. If derivatives of W through order j−1 are known, the derivatives of Ω, P, s and of ordinary
curvature through order j are known. At zero use Ω = dΩ = 0, (16.3) and (10.4). At order j ≥ 1 the
Hessian equation first determines the needed scale derivatives. In ∇j P , interchanging derivatives
costs only known curvature commutators. Interchanging the innermost derivative with a tensor
slot uses j − 1 derivatives of the curl equation in (10.4). Together with symmetry of P , these
differences determine the tensor modulo its full symmetrization, fixed to zero by (16.3). Now use
the equation for ds, then R[g] = g ∧ P + ΩW , where Ω = 0 at the vertex. The metric jet through
order j + 2 follows by Taylor expansion of the Jacobi equation for variations of radial geodesics in
normal coordinates.
Suppose two normalized jets first differ in ∇j W , 0 ≤ j ≤ m. The difference has commuting
derivative slots by the preceding recursion. For j ≥ 1 it has zero contraction of a derivative with a
curvature slot by taking j − 1 derivatives of the divergence equation. Thus it obeys the algebraic
identities of the j-th derivative of a flat divergence-free Weyl field.
Here is the pointwise spinor argument. Identify complexified vectors with bispinors AA′ in an
orthonormal frame at the vertex. The self-dual Weyl spinor ΨABCD is symmetric, and the real
field is recovered by adding its conjugate with the primed and unprimed roles reversed. In these
′
conventions the divergence equation reads ∇AA ΨABCD = 0. For the difference, contraction by
the alternating spinor of any unprimed derivative index with any field index therefore vanishes.
In two dimensions this is exactly symmetry under their interchange. Hence all j + 4 unprimed
indices are symmetric, and the j primed indices are separately symmetric since whole derivative
slots commute. This includes j = 0.
Let o, ι be a spin dyad with alternating pairing one and L proportional to oō. Contract the
difference of Tj twice against the complex screen vector oῑ. Up to a nonzero normalization this
evaluates the symmetric difference spinor on j + 4 copies of o and j copies of ō. Indeed the two
primed alternating forms of the self-dual field pair ō with ῑ, and the conjugate field has a zero
alternating pairing of o with itself.
Choose a stereographic
coordinate z centered at the observed direction and a spin frame in
√
which o = (1, z)/ 1 + |z|2 . The contraction, multiplied by (1 + |z|2 )j+2 and a smooth nonzero
normalization, is a polynomial in z, z̄ of bidegree at most (j + 4, j). Hence if the coefficients in
(19.2) agree through angular derivative order 2m + 4 at this direction the polynomial vanishes
identically. All its coefficients vanish, since the change from z, z̄ to real and imaginary parts is
invertible. By separate symmetry these coefficients are all the components of the difference spinor
times nonzero binomial factors. This contradicts the first difference. The argument to each order
and the preceding curvature recursion prove the lemma.
For Schwartz news the lemma compares the vertex with Minkowski and gives the flat jet. For
arbitrary equal early news it compares the two actual jets. In the respective normal coordinates
the differences of all fields and of the cut functions vanish to infinite order at the vertex. In affine
Bondi coordinates the differences of all fixed transverse orders are therefore O(u−∞ ). Indeed the
scaled changes of coordinates and of representative in Section 17.4 and their inverses are regular
near the flat values on an annulus R ≍ d. Undoing the scaling costs only a fixed power of d−1 at
each fixed order.
At the first possibly different order wm , m ≥ 2, the ww equation fixes the angular trace. For
the remaining coefficient difference k, use (17.4) successively in the uu, uA, AB tf slots. After the
previous slots have been set to zero the equations are
∂u kuu = 0,

m
2 ∂u kuA = 0,

tf
(m − 1)∂u kAB
= 0.

## PDF page 140

19 Recovery and uniqueness of the retarded development

140

The rapid decay just proved eliminates every integration constant. Induction gives equal affine
metric jets on the interval of agreement. All conformal field jets then agree, including those of the
divided Weyl tensor by smooth division by w.
Near the vertex compose the two affine changes to obtain jets of an identification and a conformal
multiplier. In the vertex charts these differ from the identity and one by flat jets, by the same
annular estimates with the two scale factors canceling in their ratio. Realize the jets smoothly as
in Section 17.7.2. This gives common coordinates and scale with equal field jets on the cone. For
uniqueness, any marked physical isometry must give the affine identification near an ordinary point
of the boundary. Indeed the transverse null curves and their affine normalization in Section 17.1
are intrinsic to the physical metric and marking. The ratio of defining functions then fixes the
multiplier. This determines the germ also at the vertex by isometry uniqueness on a connected
overlap.

19.4

From jets to a physical isometry

19.4.1

A common wave gauge

In the common coordinates take the first metric for the background, prescribe zero coordinate
source and the first metric’s scalar curvature J. For the second metric g seek a map F to the
background and a positive multiplier b. Require F to be a wave map for b2 g and impose
−6□g b + Scal(g)b = b3 (J ◦ F ).
Multiplication of the map equation by b2 gives the same wave principal part. The system is
semilinear on g, and (Id, 1) has residual flat on the cone. We solve with this full boundary jet.
In the target coordinates the transformed fields, with scale multiplied by b, then solve the same
conformal wave system as the first fields and have the same jets.
19.4.2

Agreement at the vertex

Give the differences from (Id, 1) zero spacelike data at vertex time. As in Section 18.1.3, modify
the forcing outside the cone so the zero difference solves the equations there. Flatness makes
the modification smooth. Outflow uniqueness on the exterior gives the full boundary jet. The
local solution gives an invertible map near the vertex. In a short truncated cone the wave energy
estimate for the difference of the two sets of conformal fields gives zero. Here the lower cut tends
to the vertex with vanishing energy and the flux on the characteristic face is zero. This proves
agreement of the marked physical germs there.
For news vanishing sufficiently early compare with Minkowski in the given frame. In the flat
vertex chart (t, x) = (−T, X)/Ω, Ω = (T 2 − R2 )/2, so
−(t + |x|) = 2/(T + R).
Thus the vertex neighborhood contains an entire region t + |x| < v∗ for some sufficiently negative
v∗ . The value of v∗ need not be the first time of nonzero news.
19.4.3

Agreement up to any finite cut

Take a compact portion of the face away from the vertex with a margin at each end, beginning in
the region of actual agreement. Use affine coordinates there and temporal function τ = −u + w.
Affine uniqueness makes the two fields identical near the first cut. We need a gauge change through

## PDF page 141

19 Recovery and uniqueness of the retarded development

141

the whole slab, possibly on a narrow collar. For the map use difference variables, taking the round
exponential in the angular variables near the identity. In the difference system separate the source
at zero. It is flat at w = 0 and vanishes on the physical side near the first cut. Extend it by zero
for w < 0, and on the positive side cut it off outside a collar of width δ. Its norm through any
given finite order tends to zero as δ → 0 by flatness.
Extend the remaining equation, for which zero is a solution, to the sphere times a long periodic
w interval. With τ as time one can extend the lapse, shift and positive spatial metric to product
choices and cut off nonlinear terms away from the collar. Keep characteristic speeds bounded
independently of the length of the interval. Choose the length first. Finite-time wave stability of
the zero solution [58] gives a solution near zero from zero initial data over the slab for small enough
δ. It vanishes at first and remains zero near w = 0 on the negative side by outflow uniqueness.
For the latter comparison put a wall sufficiently far away on the negative side and move it inward
faster than the characteristic speeds, so no signal can enter from the periodic end. This gives the
required boundary jets and an invertible gauge change solving the unmodified system on a smaller
collar.
In the resulting common coordinates use the first metric as principal metric in the difference
equation. Restrict to 0 ≤ w ≤ ce−aτ , with initial width in the region of agreement. The outer
wall has conormal proportional to dw + aw dτ . By Section 17.1, |dw|2 = O(w2 ) and g −1 (dw, dτ ) =
−1 + O(w2 ). For a > 0 sufficiently large and c small this conormal is timelike and increasing
toward the future. Hence the wall is spacelike outflow. On the inner wall the characteristic data
agree. Difference energy now gives equality on this collar.
The isometries agree as germs by affine uniqueness. To patch them one can take a locally finite
refinement with closures inside the germ charts and remove the closure of the disagreement set,
which misses the boundary. Do the same for the inverse maps and shrink once more to where the
two compositions are the identity. This proves the local assertion in Theorem 19.2.

19.5

A common Cauchy surface

If the marked news agree everywhere, we now have a common neighborhood of the entire past
boundary. There is no uniform lower bound on its transverse width near the late end. We put
a Cauchy surface inside this very neighborhood. The argument applies also to a single retarded
solution.
Use a common representative g, Ω on the collar. We first choose a smooth temporal function
T increasing to the future whose restriction to the boundary is proper and bounded below. Begin
with normal time near the vertex. Interpolate on the boundary to v + C in an early band by
a cutoff increasing along the generators, taking C large enough that the new value exceeds the
old on the band. The resulting function is proper by the uniform vertex asymptotics. Extend
off the regular face with timelike differential by adding a sufficiently large positive multiple of dΩ
to the differential of a local extension. This works since ∇Ω is past null there and the boundary
differential increases along the generators. Patch the extensions keeping normal time near the
vertex. They have the same boundary values, so the differential there is a convex combination of
increasing timelike covectors.
In each completion keep only the physical spacetime and the past boundary including its vertex,
omitting any other endpoints. The past boundary is closed there. Choose a neighborhood of
the boundary closed in both past completions, still within the common collar, on which T stays
temporal, proper and bounded below. Indeed take compact neighborhoods of the boundary bands
j ≤ T ≤ j + 1, within j − 1 < T < j + 2. The bands escape every compact set of both completions
as j → ∞, by closedness of the past boundary there and continuity of T on it. Using compact

## PDF page 142

19 Recovery and uniqueness of the retarded development

142

exhaustions in both spaces, shrink the neighborhoods to be locally finite in both. Their union has
the required properties, preserved by further closed shrinking about the boundary.
On the physical side define
λ = Ωeh(T ) .
Choose a smooth h so that d log λ − dT is increasing timelike and λ > 2 on the physical frontier of
the closed neighborhood. Near the vertex dΩ is increasing timelike in the interior by |dΩ|2 = 2sΩ,
s < 0. Away from it shrink so g −1 (dΩ, dT ) < 0. The square of the desired covector is
2s + 2(h′ − 1)g −1 (dΩ, dT )
+ (h′ − 1)2 |dT |2 .
Ω
On each compact band a sufficiently large lower bound on h′ makes this negative with the specified
time orientation. The scale has a positive minimum on the frontier in each band where the frontier
is nonempty. Starting h high enough and increasing its derivative on each preceding band gives
the required lower bounds on the values as well.
The level Σ = {λ = 1} is spacelike. In either solution an inextendible causal curve starts at the
past boundary by assumption, hence in λ < 1. If it missed Σ, the frontier condition would keep it
in this region. On its future tail T would then be bounded above, since log λ − T increases. The
tail lies in a compact subset of the completion by properness. Its speed in T is bounded there, so
it has an endpoint. This endpoint is physical since λ increases, contradicting inextendibility. The
sublevel λ ≤ 1 is closed in each physical spacetime and does not meet the frontier of the collar.
Reentry even after leaving the collar would require a crossing of Σ in the forbidden direction. Hence
every inextendible causal curve meets Σ exactly once. This proves global hyperbolicity and the
common Cauchy property.
19.5.1

Universality

Completion of the proof of Theorem 19.2. Take one realization and form the maximal globally hyperbolic development of its data on the surface just constructed [7]. It remains retarded by
Lemma 19.3. Comparing this development with any other retarded solution gives a common
Cauchy surface, possibly different from the original one.
Maximality holds for this second surface too. Indeed embed the development into a maximal
globally hyperbolic development for the second surface. Every inextendible causal curve of the
larger spacetime meets the original open spacetime since it meets the second surface. Each component of the curve in the open spacetime is inextendible there and therefore crosses the second
surface. There can be only one component. Consequently the first surface is still Cauchy in the
enlargement, and maximality for it excludes any proper enlargement.
By Cauchy uniqueness the other solution now embeds in our development. On the common
surface the embedding agrees to first order with the collar identification, including on the future
unit normal. Every point with λ < 1 can be joined to the surface inside the sublevel by following
a future causal curve. The two isometries agree along this path since their value and differential
at one point determine them. Thus the embedding induces the required marked identification.
Uniqueness of the germ and connectedness give uniqueness of the embedding. Applying universality
in both directions to two universal solutions gives mutually inverse marked isometries. This also
shows that any retarded realization already maximal for a Cauchy surface is universal.

19.6

The open set and the compact pulses

Proof of Theorem 16.2. Fix the desired accuracy in (1.1) and the finite orders in (19.1). They fix
finite orders of interior estimates in Proposition 16.6, hence finite preparation orders in Propo-

## PDF page 143

19 Recovery and uniqueness of the retarded development

143

sition 16.5, and finally a finite news order k. Choose the news radius small enough for these
estimates and Proposition 19.1. For positive distance from the reference use that distance as the
upper bound ϵ in the two propositions. At distance zero, if the reference news are Schwartz, use
the original leg and the unchanged data. Its marked past satisfies the endpoint condition by the
same temporal-function argument as in Proposition 19.1. In either case the resulting maximal
development is universal by Theorem 19.2. The early flat region follows from Section 19.4.2.
The reference has zero news for sufficiently large v by stationarity and has news O(|v|−4 ) with
scaled derivatives at the other end by Lemma 16.4. Cutting off the early tail at scale L costs
O(L−.1 ) in (16.1), proving nonemptiness. For Schwartz news, multiplication by a smooth compact
cutoff χ(v/L) equal to one near zero converges in every Schwartz seminorm by the product rule
and rapid decay. This proves density in the strict neighborhood.
Finally fix a sufficiently large L in Lemma 17.4. Take m = m∗ , B = 0 and the single shift
α = α∗ − L−4 Π≥2 α∗ , where Π≥2 removes the constant and dipole. The family there requires no
boost and has a common bounded support interval. By (17.11) all its members have the same
integrated news and the same integrated energy flux at each angle. These two profiles can differ
from the reference profiles because the shift may have changed. By (19.1) each member has the
strong asymptotics in the same rest frame and exactly the reference ADM four-momentum.
For a fixed bounded interval containing a pulse in O, the induced set of smooth fields supported
there is relatively open in C k , since (16.1) is equivalent to that norm on the subspace. There is also
freedom in the original marking. A fixed Lorentz transformation of the labels and a translation
act by smooth bundle maps and an affine change of time whose angular coefficients and inverse
coefficients are bounded with derivatives. They act isomorphically on the Schwartz space and
preserve equivalence of the finite norms (16.1). Indeed on each large dyadic annulus the transformed
times lie in a bounded number of comparable annuli, and the scaled coordinate changes have
uniform derivative bounds. By Lemma 16.4 and Section 17.1 these changes, allowing a reflection,
exhaust the round markings with zero limiting shear. Thus one may prescribe a different fixed
marking while recovering data in the original spatial chart.
Corollary 19.5 (Strong decay on the recovered slices). Within O, the set of news for which
the slices and charts of Theorem 16.2 satisfy (1.2) is closed and nowhere dense in the Schwartz
topology.
Proof. By (19.1) and its converse in Proposition 19.1, the condition is B = 0. The integrated news
and flux, the boost to the rest frame and the elliptic solve (17.11) depend continuously on the
news, giving closedness.
If B = 0, the integrated news in the rest frame are in the image of H = 2(D2 )tf . This necessary
condition holds also in the given marking. Indeed in (17.3), apply a cut shift β and then a Lorentz
transformation F , or apply F first and then the shift (Kβ)◦F −1 . Comparing the two shear changes
gives
(
)
F ∗ H (Kβ) ◦ F −1 = KHβ.
This is exactly the transformation of the integrated news.
To see that the condition has empty interior, take a nonzero degree-two harmonic Y and rotate
one slot of HY by the parallel right-angle rotation J of the sphere. The result TAB = JA C (HY )CB
is nonzero, symmetric and trace-free. Its divergence in the second slot is the rotation of D(∆+2)Y ,
so its double divergence vanishes. Hence T is orthogonal to the image of H by integration by parts.
Add to the marked news an arbitrarily small nonzero multiple of T times a smooth compact time
bump of integral one. Starting at B = 0, this violates the necessary condition while remaining in
O.

## PDF page 144

References

144

References
[1] R. Bartnik, The mass of an asymptotically flat manifold, Comm. Pure Appl. Math. 39 (1986), 661–693.
[2] A. N. Bernal and M. Sánchez, Smoothness of time functions and the metric splitting of globally hyperbolic spacetimes, Comm. Math. Phys. 257 (2005), 43–50. arXiv:gr-qc/0401112.
[3] L. Bieri, An extension of the stability theorem of the Minkowski space in general relativity, J. Differential
Geom. 86 (2010), 17–70.
[4] L. Bieri, Radiation and asymptotics for spacetimes with non-isotropic mass, Pure Appl. Math. Q. 20
(2024), 1601–1634.
[5] H. Bondi, M. G. J. van der Burg and A. W. K. Metzner, Gravitational waves in general relativity. VII.
Waves from axi-symmetric isolated systems, Proc. Roy. Soc. London Ser. A 269 (1962), 21–52.
[6] J.-M. Bony, Calcul symbolique et propagation des singularités pour les équations aux dérivées partielles
non linéaires, Ann. Sci. École Norm. Sup. (4) 14 (1981), 209–246.
[7] Y. Choquet-Bruhat and R. Geroch, Global aspects of the Cauchy problem in general relativity, Comm.
Math. Phys. 14 (1969), 329–335.
[8] D. Christodoulou, On the global initial value problem and the issue of singularities, Classical Quantum
Gravity 16 (1999), A23–A35.
[9] D. Christodoulou and S. Klainerman, The Global Nonlinear Stability of the Minkowski Space, Princeton
Mathematical Series 41, Princeton University Press, Princeton, NJ, 1993.
[10] P. T. Chruściel, On maximal globally hyperbolic vacuum space-times, J. Fixed Point Theory Appl. 14
(2013), 325–353. arXiv:1112.5779.
[11] P. T. Chruściel, Long time existence from interior gluing, Classical Quantum Gravity 34 (2017),
145016.
[12] P. T. Chruściel, Conformal boundary extensions of Lorentzian manifolds, J. Differential Geom. 84
(2010), 19–44.
[13] P. T. Chruściel and E. Delay, Existence of non-trivial, vacuum, asymptotically simple spacetimes,
Classical Quantum Gravity 19 (2002), L71–L79. Erratum, ibid., 3389.
[14] P. T. Chruściel and E. Delay, On mapping properties of the general relativistic constraints operator in
weighted function spaces, with applications, Mém. Soc. Math. Fr. (N.S.) no. 94 (2003).
[15] P. T. Chruściel and T.-T. Paetz, Solutions of the vacuum Einstein equations with initial data on past
null infinity, Classical Quantum Gravity 30 (2013), 235037. arXiv:1307.0321.
[16] J. Corvino, On the existence and stability of the Penrose compactification, Ann. Henri Poincaré 8
(2007), 597–620.
[17] H. Friedrich, The Taylor expansion at past time-like infinity, Comm. Math. Phys. 324 (2013), 263–300.
arXiv:1306.5626.
[18] H. Friedrich, On the existence of n-geodesically complete or future complete solutions of Einstein’s field equations with smooth asymptotic structure, Comm. Math. Phys. 107 (1986), 587–609.
doi:10.1007/BF01205488.
[19] H. Friedrich, Cauchy problems for the conformal vacuum field equations in general relativity, Comm.
Math. Phys. 91 (1983), 445–472.
[20] P. Gérard, Microlocal defect measures, Comm. Partial Differential Equations 16 (1991), 1761–1794.

## PDF page 145

References

145

[21] A. M. Grant, K. Prabhu and I. Shehzad, The Wald–Zoupas prescription for asymptotic charges at null
infinity in general relativity, Classical Quantum Gravity 39 (2022), 085002. arXiv:2105.05919.
[22] D. Hilditch, J. A. Valiente Kroon and P. Zhao, Improved existence for the characteristic initial value
problem with the conformal Einstein field equations, Gen. Relativ. Gravit. 52 (2020), Art. 85.
[23] P. Hintz, Exterior stability of Minkowski space in generalized harmonic gauge, Arch. Ration. Mech.
Anal. 247 (2023), Art. 99.
[24] P. Hintz and A. Vasy, Stability of Minkowski space and polyhomogeneity of the metric, Ann. PDE 6
(2020), Art. 2.
[25] L. Hörmander, The Analysis of Linear Partial Differential Operators III, Springer, Berlin, 1985. Classics reprint.
[26] R. A. Isaacson, Gravitational radiation in the limit of high frequency. I. The linear approximation and
geometrical optics, Phys. Rev. 166 (1968), 1263–1271. doi:10.1103/PhysRev.166.1263.
[27] R. A. Isaacson, Gravitational radiation in the limit of high frequency. II. Nonlinear terms and the
effective stress tensor, Phys. Rev. 166 (1968), 1272–1280. doi:10.1103/PhysRev.166.1272.
[28] I. Kadar and L. Kehrberger, Scattering, polyhomogeneity and asymptotics for quasilinear wave equations from past to future null infinity, preprint (2025), arXiv:2501.09814.
[29] T. Kato, The Cauchy problem for quasi-linear symmetric hyperbolic systems, Arch. Rational Mech.
Anal. 58 (1975), 181–205. doi:10.1007/BF00280740.
[30] S. Klainerman, Uniform decay estimates and the Lorentz invariance of the classical wave equation,
Comm. Pure Appl. Math. 38 (1985), 321–332.
[31] S. Klainerman and F. Nicolò, The Evolution Problem in General Relativity, Birkhäuser, Boston, 2003.
[32] J. Li and X.-P. Zhu, Local existence in retarded time under a weak decay on complete null cones, Sci.
China Math. 59 (2016), 85–106.
[33] J. Li and X.-P. Zhu, On the local extension of the future null infinity, J. Differential Geom. 110 (2018),
73–133.
[34] H. Lindblad and I. Rodnianski, The global stability of Minkowski space-time in harmonic gauge, Ann.
of Math. (2) 171 (2010), 1401–1477.
[35] J. Luk and S.-J. Oh, Global nonlinear stability of large dispersive solutions to the Einstein equations,
Ann. Henri Poincaré 23 (2022), 2391–2521. arXiv:2108.13379v2.
[36] T. Mädler and J. Winicour, Bondi–Sachs formalism, Scholarpedia 11 (2016), no. 12, 33528.
arXiv:1609.01731v3.
[37] Y. Mao, S.-J. Oh and Z. Tao, Initial data gluing in the asymptotically flat regime via solution operators
with prescribed support properties, arXiv:2308.13031 (2023).
[38] Y. Mao and Z. Tao, Localized initial data for Einstein equations, arXiv:2210.09437 (2022).
[39] E. Minguzzi, On the regularity of Cauchy hypersurfaces and temporal functions in closed cone structures,
Rev. Math. Phys. 32 (2020), 2050033. arXiv:1909.09352.
[40] E. T. Newman and T. W. J. Unti, Behavior of asymptotically flat empty spaces, J. Math. Phys. 3
(1962), 891–901.
[41] OpenAI, Vacuum gravitational collapse I: Failure of weak and strong cosmic censorship in vacuum,
OpenAI Math Release preprint OAI:Vacuum-gravitational-collapse-I-Failure-of-weak-and-strongcosmic-censorship-in-vacuum-December-30-2026, 2026.

## PDF page 146

References

146

[42] T.-T. Paetz, Conformally covariant systems of wave equations and their equivalence to Einstein’s field
equations, Ann. Henri Poincaré 16 (2015), 2059–2129. arXiv:1306.6204.
[43] R. Penrose, Asymptotic properties of fields and space-times, Phys. Rev. Lett. 10 (1963), 66–68.
[44] R. Penrose, Null hypersurface initial data for classical fields of arbitrary spin and for general relativity,
Gen. Relativ. Gravit. 12 (1980), 225–264.
[45] R. Penrose and W. Rindler, Spinors and Space-Time. Vol. 1. Two-Spinor Calculus and Relativistic
Fields, Cambridge Monographs on Mathematical Physics, Cambridge University Press, Cambridge,
1984.
[46] J. Rauch, Hyperbolic Partial Differential Equations and Geometric Optics, Graduate Studies in Mathematics 133, American Mathematical Society, Providence, 2012.
[47] A. D. Rendall, Reduction of the characteristic initial value problem to the Cauchy problem and its
applications to the Einstein equations, Proc. Roy. Soc. London Ser. A 427 (1990), 221–239.
[48] V. S. Rychkov, On restrictions and extensions of the Besov and Triebel–Lizorkin spaces with respect
to Lipschitz domains, J. Lond. Math. Soc. (2) 60 (1999), 237–257.
[49] R. K. Sachs, Gravitational waves in general relativity. VIII. Waves in asymptotically flat space-time,
Proc. Roy. Soc. London Ser. A 270 (1962), 103–126.
[50] J. Sbierski, On the existence of a maximal Cauchy development for the Einstein equations: a dezornification, Ann. Henri Poincaré 17 (2016), 301–329. arXiv:1309.7591.
[51] R. Schoen and S.-T. Yau, On the proof of the positive mass conjecture in general relativity, Comm.
Math. Phys. 65 (1979), 45–76.
[52] D. Shen, Exterior stability of Minkowski spacetime with borderline decay, Ann. Sci. Éc. Norm. Supér.
(4) 59 (2026), 867–907. arXiv:2405.00735.
[53] D. Shen, Global stability of Minkowski spacetime with borderline decay,
arXiv:2611.36865.

preprint (2026),

[54] Y. Shlapentokh-Rothman, Weak cosmic censorship, trapped surfaces, and naked singularities for the
Einstein vacuum equations, C. R. Mécanique 353 (2025), 379–410.
[55] S. Smale, Diffeomorphisms of the 2-sphere, Proc. Amer. Math. Soc. 10 (1959), 621–626.
doi:10.2307/2033664.
[56] E. M. Stein, Singular Integrals and Differentiability Properties of Functions, Princeton University Press,
1970.
[57] J. Tafel, The Einstein equations and multipole moments at null infinity, Classical Quantum Gravity
39 (2022), 115013. arXiv:2105.09372.
[58] M. E. Taylor, Partial Differential Equations III. Nonlinear Equations, second edition, Applied Mathematical Sciences 117, Springer, New York, 2011.
[59] H. Whitney, Analytic extensions of differentiable functions defined in closed sets, Trans. Amer. Math.
Soc. 36 (1934), 63–89.
[60] P. Zhao, D. Hilditch and J. A. Valiente Kroon, The conformal Einstein field equations and the local
extension of future null infinity, J. Math. Phys. 62 (2021), 102501.
