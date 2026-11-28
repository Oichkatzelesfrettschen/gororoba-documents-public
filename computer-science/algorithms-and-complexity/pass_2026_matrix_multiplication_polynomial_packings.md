Source: https://arxiv.org/abs/2610.28627v2
PDF sha256: 888a2e2d98e0029040a78c427188154c89152293d2dde732aafebe5e4022cccf
License: CC-BY-4.0

# Transcription of pass_2026_matrix_multiplication_polynomial_packings.pdf

Transcription of `pass_2026_matrix_multiplication_polynomial_packings.pdf` in this directory, 24 pages; each `## PDF page` heading marks a page of the PDF.

Method: no page was sent to OCR; pages 1-24 from the PDF's own text layer (pdftotext version 26.01.0 with the TeX glyph-name table sha256 964f0780f6b9, one page at a time). No page was compared against its rendered image; OCR errors remain where a scan is unclear, so the PDF is the authority for every quotation.

## PDF page 1

Matrix Multiplication from Polynomial Packings:
A Constructive Proof of ω ≤ 9/4
Rafael Pass∗

arXiv:2610.28627v2 [cs.CC] 30 Oct 2026

October 30, 2026

Abstract
We give a self-contained constructive proof that the matrix multiplication exponent satisfies
ω ≤ 9/4. In a recent breakthrough, OpenAI [Ope26a] established this bound in the model of
exact scalar arithmetic over the complex numbers, using non-constructive arguments in Strassen’s
asymptotic spectral framework. We explicitly construct a Strassen-style matrix multiplication
identity and obtain the bound by ordinary block recursion. For every γ > 0, the resulting
algorithm multiplies two n × n integer matrices using O(n9/4+γ ) integer arithmetic operations.
As an independent contribution, we develop a framework of polynomial packings—methods
for reducing many polynomial multiplications to fewer ones using linear operations. We isolate
and generalize a construction of OpenAI [Ope26a] to obtain a simple packing, and show how
packings can be composed to amplify their “compression rate”, which finally yields Strassen-like
identities.

∗

Pearl Research, Cornell Tech, Technion, TAU

## PDF page 2

1

Introduction

The exponent ω of matrix multiplication is the infimum of all τ such that two n × n matrices
can be multiplied with O(nτ ) arithmetic operations. Strassen [Str69] showed ω ≤ log2 7 < 2.81.
Later bounds follow a scheme developed by Bini, Capovani, Romani, and Lotti [BCRL79, Bin80],
Schönhage [Sch81], and Strassen [Str87]. An explicit identity computes several products together,
possibly with an error that vanishes with a parameter. Combining identities amplifies the saving,
and the resulting independent products give a bound on ω. Refinements of Strassen’s laser method,
starting from the identity of Coppersmith and Winograd [CW90], reached ω < 2.371339 [ADV+ 25]
and ω < 2.371177 [DEK+ 26].
In a recent breakthrough, OpenAI showed ω ≤ 9/4 [Ope26a], following a companion bound
ω < 2.258 [Ope26b], starting from identities for polynomial multiplication. Their theorem is stated
for exact arithmetic over the complex numbers, charging unit cost per scalar operation. Their proof
uses Strassen’s asymptotic spectrum [Str88], an algebraic and topological framework for comparing
bilinear maps through numerical invariants. Concavity strengthens inequalities for these invariants;
spectral duality then converts them into the exponent bound. Their argument establishes the
exponent bound without explicitly constructing the corresponding algorithms.
We give an explicit, constructive algorithm reaching the same bound using integer arithmetic
throughout; furthermore, our construction is self-contained. Our starting point is the three-for-one
polynomial degeneration of [Ope26a, Lemma 4.2]. We generalize it to a (c + 2)-for-c polynomial
packing and next use our (c + 2)-for-c gadget, together with tensoring, to construct a Strassen-style
identity: a fixed v × v block matrix product can be computed using r products of linear combinations
of its blocks, with logv r arbitrarily close to 9/4. This replaces the usual v 3 block products by r, just
as Strassen replaces eight by seven. Applying the fixed identity recursively then gives the exponent
bound.
Theorem 1.1. For every γ > 0, there is an explicit recursive algorithm that, for every positive
integer n, multiplies two n × n integer matrices with O(n9/4+γ ) integer arithmetic operations. In
particular, ω ≤ 9/4.
The algorithm remains “galactic”: the constants hidden in the O(·) notation are enormous.

1.1

Our techniques

Our approach develops a framework of polynomial packings: methods for reducing many polynomial
multiplications to fewer ones using linear operations. We first isolate and generalize a construction
of OpenAI [Ope26a] to obtain a simple packing; we next show how packings can be composed to
amplify their “compression rate”, and finally how they yield Strassen-like identities achieving the
desired exponent bound.
Polynomial packing. Informally, given m pairs of polynomials (Ai , Bi ), an m-for-n polynomial
packing computes Ci = Ai Bi for all i, or perhaps a selected subset of their coefficients using n
polynomial multiplications of encoded inputs, with only linear operations for encoding and recovery.
We keep track of both the number of multiplications and the sizes of the polynomials involved.
We first show how to construct a so-called same-left (SL) (c + 2)-for-c packing modulo a formal

1

## PDF page 3

parameter ε1 , generalizing the three-for-one construction of [Ope26a, Lemma 4.2]. Same-left here
means that all the left polynomials Ai are the same. More precisely, consider univariate polynomials
A, P1 , . . . , Pc+1 with scalar coefficients, where A has length a (degree less than a) and each Pi has
length b. Write [z k ]H for the coefficient of z k in H, taking coefficients outside its range to be
zero. We want to compute all coefficients of the c + 1 products AP1 , . . . , APc+1 , which we call
full products. We denote the full-product operation with input lengths a, b by Fulla,b , or simply
Full. Naively, this takes c + 1 polynomial multiplications. We can trivially reduce the number
of polynomial multiplications to c by replacing Pc , Pc+1 with Pc + z a+b−1 Pc+1 : the two products
then occupy disjoint coefficient ranges and can be read off separately. But this encoded input has
length a + 2b − 1, at least the combined length 2b of the two original inputs. The smaller number of
polynomial multiplications therefore gives no saving in the total number of input coefficients.
Alternatively, we can use c encoded right polynomials with just one extra coefficient each. For
c ≥ a + b − 1, set
(0)
Ej = Pj − zPj+1 ,
1 ≤ j ≤ c.
(0)

Each Ej
sum:

has length b + 1. After multiplying these polynomials by A, take the following telescoping

c
∑

(0)

z j−1 AEj

= (AP1 − zAP2 ) + (zAP2 − z 2 AP3 ) + · · · + (z c−1 APc − z c APc+1 )

j=1

= AP1 − z c APc+1 .
(0)

This sum is computed by adding coefficients. Writing Wj = AEj and W for the displayed sum, we
∑
have [z k ]W = cj=1 [z k−j+1 ]Wj . Thus forming W is a linear decoding operation. The intermediate
(0)

products cancel, so the first a+b−1 coefficients give AP1 , and the differences AEj = APj −zAPj+1
then recover the remaining products successively. This still gives no saving in the total number of
right-input coefficients: c(b + 1) ≥ (c + 1)b.
But notice the empty space in the combined output: AP1 ends before position a + b − 1, while
z c APc+1 starts at position c. Taking c ≥ a + 2b − 1 leaves at least b zero coefficient positions between
them. We use this space to obtain an additional product output, without making the encoded
polynomials any longer.
So let us introduce an additional∑right-input polynomial Q of length a + b − 1, aiming for a
j
(c + 2)-for-c packing, and write Q = c−1
j=0 qj z .
We now make use of the formal parameter ε and modify the encoding to:
Ej = Pj − zPj+1 + εz b qj−1 ,

1 ≤ j ≤ c.

That is, we add just one coefficient of εQ to each Ej , at position b. Each Pj ends at
position b − 1, but the shifted zPj+1 already reaches position b: the added coefficient
overlaps with its last coefficient.
The same telescoping sum now gives:
c
∑

z j−1 AEj = AP1 − z c APc+1 + εz b AQ.

j=1
1
Here ε is an additional symbolic variable. In other words, we use linear maps whose coefficients are polynomials
in ε and ε−1 . After decoding, the output is polynomial in ε, with the desired answer as its constant term. Bini’s
standard interpolation argument [Bin80] removes the parameter at the end; see Lemma 2.4.

2

## PDF page 4

Without Q
AP1
With εQ
overlapping
contributions
0

zero coefficients

−z c APc+1

middle of εAQ
shifted by z b

overlapping
contributions

a+b−1

c = a + 2b − 1
coefficient position

Figure 1: The telescoping sum before and after adding εQ, shown for c = a + 2b − 1. The b
highlighted coefficients of εz b AQ fill the zero gap; its remaining coefficients can overlap the endpoint
products.
The coefficients at positions a − 1, . . . , a + b − 2 of εAQ, shifted by z b , lie entirely in the gap. Dividing
them by ε recovers these coefficients of AQ exactly; we call this operation the middle product,
denoted Mida,b , or simply Mid.2 For the full products, use the same successive decoder as before
and reduce modulo ε: every contribution from Q vanishes. Our so-called same-left primal packing
therefore computes
( k
)a+b−2
(APi )c+1
[z ](AQ) k=a−1
(mod ε).
i=1
⏟ ⏞⏞ ⏟
⏞⏞
⏟
⏟
c+1 full products

1 middle product

Reduction modulo ε means taking the constant coefficient of the fully decoded result. The only
division by ε is applied to the middle output, which is divisible by ε, so no negative powers remain.
Thus we compute c + 2 polynomial-product outputs modulo ε using c multiplications, with only one
extra coefficient in each encoded right polynomial.
The (c + 1)-for-c saving alone is offset by the increased input lengths; the additional middle
product provides the improvement. (Introducing ε also has a cost, but its degree is only one here.
We use a single formal parameter throughout, which Bini’s standard technique (Lemma 2.4) removes
at the end without affecting the exponent bound. We can thus ignore this cost in the discussion
below.)
More concretely, to see the gain and its cost, take a = b = L ≥ 3 and c = 3L. The encoded
polynomials then have length L + 1 = (1 + 3/c)L. In return, c source products provide c + 1 full
outputs and one middle output, giving an output-count gain of (c + 2)/c = 1 + 2/c. (As we shall see
below, we can amplify this gain multiplicatively by applying the same method in multiple variables.)
Exchanging the roles in a packing. A polynomial product is linear in either input when the
other is fixed. Write its shape as P = (I, J , K), the allowed monomials in the left input, right input,
and output, which we call roles 1, 2, 3. Exchanging two roles gives
P 12 = (J , I, K),
P 23 = (I, K−1 , J −1 ),
P 13 = (K−1 , J , I −1 ),
2

In the formal proof and the tensor formulas below, we shift the right-input and output exponents of the middle
product by −(a + b − 2). This only relabels coefficients and leaves the left input unchanged.

3

## PDF page 5

where S −1 = {u−1 : u ∈ S} inverts monomial labels, so z k becomes z −k . These inverses preserve
the multiplication relation: uv = w becomes uw−1 = v −1 or w−1 v = u−1 .
For a packing with independent inputs, applying the same exchange to every target and source
gives another such packing with the same counts and the same exactness or validity modulo ε.
The exchange (12) swaps the input roles; the input–output exchanges follow from the standard
transposition principle [BCS97, Chapter 13]. The exchange (23) also preserves the same-left
requirement because it keeps the left-input role fixed. We call this exchange duality, write P̂ = P 23 ,
and recover the original product by applying it twice. We next observe that3
Full23
a,b = Mida,b .
Thus our primal packing gives a dual same-left packing, modulo ε, of c + 1 middle products and one
full product at lengths a, b, using c middle products at lengths a, b + 1.
Amplifying the gain: Multivariate Packing. Running the primal and dual packings side by
side gives c + 2 full and c + 2 middle outputs from c full and c middle source products. Their counts
add, so the gain remains 2(c + 2)/(2c) = (c + 2)/c. To multiply the gain, we move to multivariate
polynomials and apply the packings in separate variables. In two variables x, y, one primal step in
x and one dual step in y give (c + 2)2 outputs from c2 source products; continuing in additional
variables multiplies the gain further. To see why, start with a common left polynomial A(x, y) of
length a in each variable and (c + 2)2 independent right polynomials B1 (x, y), B2 (x, y), . . .. Arrange
the right polynomials in a (c + 2) × (c + 2) table, writing Bi,j for the polynomial in row i and
column j. We want coefficients of each product ABi,j . For rows 1, . . . , c + 1, we want Full in x; for
the last row, Mid in x. For columns 1, . . . , c + 1, we want Mid in y; for the last column, Full in
y. Each Bi,j has length b in a variable where we want Full and length a + b − 1 where we want
Mid. Figure 2 shows every row and column for c = 4. For example, each of the (c + 1)2 upper-left
Right inputs Bi,j

Encoded inputs Ur,j

Encoded inputs Vr,s

6×6

4×6

4×4

Mid Mid Mid Mid Mid Full

Mid Mid Mid Mid Mid Full

Mid Mid Mid Mid

Full B1,1 B1,2 B1,3 B1,4 B1,5 B1,6

Full U1,1 U1,2 U1,3 U1,4 U1,5 U1,6

Full V1,1 V1,2 V1,3 V1,4

Full B2,1 B2,2 B2,3 B2,4 B2,5 B2,6

Primal in x
each column

Full U2,1 U2,2 U2,3 U2,4 U2,5 U2,6

Dual in y
each row

Full V2,1 V2,2 V2,3 V2,4

Full B3,1 B3,2 B3,3 B3,4 B3,5 B3,6

Full U3,1 U3,2 U3,3 U3,4 U3,5 U3,6

Full V3,1 V3,2 V3,3 V3,4

Full B4,1 B4,2 B4,3 B4,4 B4,5 B4,6

Full U4,1 U4,2 U4,3 U4,4 U4,5 U4,6

Full V4,1 V4,2 V4,3 V4,4

Full B5,1 B5,2 B5,3 B5,4 B5,5 B5,6
Mid B6,1 B6,2 B6,3 B6,4 B6,5 B6,6

Six inputs become four
in each column

Six inputs become four
in each row

Rows: requirement in x
Columns: requirement in y

Figure 2: The bivariate construction for c = 4. Each original column contains five Full inputs
and one Mid input in x; each original row contains five Mid inputs and one Full input in y. After
encoding, compute the sixteen products AVr,s , Full in x and Mid in y, at the longer source lengths.
Decode in y and then in x to recover all thirty-six requested outputs modulo ε.
3

Formally, this relies on the coefficient shift noted in footnote 2.

4

## PDF page 6

products requests [xk y ℓ ](ABi,j ) for 0 ≤ k < a + b − 1 and a − 1 ≤ ℓ < a + b − 1; its right input
has lengths (b, a + b − 1). Every column supplies the c + 1 full-range inputs and one middle-range
input needed by the primal packing in x. Every row supplies the c + 1 middle-range inputs and one
full-range input needed by the dual packing in y.
As above, take c ≥ a + 2b − 1. In each column, apply the primal encoder in x, viewing the
coefficients as polynomials in y. Within each column, all inputs have the same y-length bound.
The encoder takes linear combinations of their x-coefficients with weights independent of y, so this
bound is preserved. This leaves c rows, each still containing the required c + 1 Mid inputs and
one Full input in y. In each resulting row, apply the dual encoder in y, viewing the coefficients as
polynomials in x. We now have a c × c table of encoded right polynomials, each of length b + 1 in x
and a + b in y. Multiply each by A, computing all x-coefficients and the y-coefficients at exponents
a − 1, . . . , a + b − 1. Apply the dual decoder in y, then the primal decoder in x.
Encoding in x and then in y, computing the source products, and decoding in reverse order
recovers all the requested outputs modulo ε. This follows by applying the correctness of the two
univariate packings along their separate coefficient indices.
We therefore recover (c + 2)2 outputs from c2 source products. Continuing this process in
additional variables raises the univariate compression rate to higher powers. Use 2d variables
z1 , . . . , z2d , applying the primal packing in the first d and the dual packing in the last d. Encode in
each variable, compute the resulting products, and decode in reverse order. This gives (c + 2)2d
outputs from c2d source products, an output-to-source count ratio of ((c + 2)/c)2d . Accounting also
for the longer source polynomials gives the compression rate defined below.
However, there is one issue: after the above operations, the source products are all Full in the
first d variables and Mid in the last d, whereas the recovered outputs can have different numbers
of variables with Full and Mid requirements. Write P ⊗ Q for combining two product shapes on
separate variable lists, and P ⊗d for d copies. Put
Ta,b = (Fulla,b ⊗ Mida,b )⊗d .
The sources have this form at the longer source lengths. To ensure that source computations and
target computations have the same “shape”, only keep targets with Full in exactly d variables and
Mid in the other d, so their shapes agree with Ta,b up to renaming variables. We refer to such
products as balanced. For example, in the two-variable table, the yellow and green outputs require
Full in both variables or Mid in both, respectively, so they do not qualify. The (c + 1)2 blue outputs
and the single purple output have one of each: 26 of the 36 outputs when c = 4. With 2d variables,
we recover at least
(c + 2)2d
d+1
outputs of this shape.4 Thus requiring this common shape costs at most a factor d+1 in compression.
(Note that even in a balanced product, the Full and Mid requirements may be assigned to different
variables; the next step lets us deal with this.)
4
To see why, consider the following equivalent counting question. Form a word whose first d letters are chosen
from {F1 , . . . , Fc+1 , M} and whose last d letters are chosen from {F, M1 , . . . , Mc+1 }. All F-letters have type Full and
all M-letters have type Mid; subscripts distinguish different letters of the same type. How many words contain exactly
d letters of each type? Cauchy–Schwarz gives at least (c + 2)2d /(d + 1) such words; see Claim 3.3.

5

## PDF page 7

Removing the same-left restriction. So far, the same-left polynomial packing (SL-PP) computes w retained targets sharing one left input A. Index them by i = 0, . . . , w − 1. We now want
independent pairs Ai , Bi . Write each right input as
Bi = [ Bi,0 · · · Bi,w−1 ],
where each Bi,j is a scalar polynomial and the brackets concatenate them into a polynomial with
row-vector coefficients of length w. The entries of each Bi are all multiplied by the same scalar
polynomial Ai . We batch the Ai into one auxiliary univariate polynomial A(ξ) satisfying A(i) = Ai .
For each i, encode the column blocks Bi,j in a univariate polynomial Bi′ (ξ) satisfying Bi′ (i+εj) = Bi,j .
Both encodings have degree at most w − 1, so the requested coefficients of A(ξ)Bi′ (ξ) are polynomials
of degree at most 2w − 2 in ξ. We recover these polynomials by interpolation from 2w − 1 common
evaluation points. Fix one such point k. We need the requested coefficients of the products
′
A(k)B0′ (k), . . . , A(k)Bw−1
(k). Their right inputs differ, but their left input is the single value A(k)
of the polynomial encoding all the Ai . Thus one application of the same-left packing computes all
these products’ requested coefficients modulo ε. We repeat this for each of the 2w − 1 evaluation
points; A(k) may change between applications.
The points i + εj were chosen for two reasons. They are distinct, allowing Bi′ to take the
independently prescribed values Bi,j , but they are all congruent to i modulo ε. Thus they distinguish
the right inputs while keeping the left input equal to Ai modulo ε, since A(i) = Ai . Evaluating
the recovered coefficient polynomials at these points therefore gives the requested coefficients of
Ai Bi,j modulo ε.5 Concatenating these output blocks recovers the requested coefficients of Ai Bi for
each i. (OpenAI [Ope26a] proves a related result using finite Fourier projection followed by scaling
variables by powers of ε to eliminate mismatched labels.)
At each interpolation point, all c2d source products share the same left polynomial, so we
concatenate their right inputs into a single row. The resulting packing computes w targets with w
columns using 2w − 1 sources with c2d columns. For sufficiently large d, w > c2d , giving the desired
reduction in the column dimension.
The left inputs are now independent, so we can rename variables separately in each target to
put all targets in the common form Ta,b . To obtain a recursive matrix-multiplication algorithm, we
still need to reduce the row and inner dimensions.
A Strassen-like identity. To provide the other dimension reductions, we now tensor the column
reduction with two role-exchanged copies: exchanging the inputs gives a row reduction, and
exchanging the left input with the output gives an inner-dimension reduction. Their tensor product
reduces all three matrix dimensions simultaneously.
The resulting shape is
12
13
Qa,b = Ta,b ⊗ Ta,b
⊗ Ta,b
.
This step reduces all three matrix dimensions, but it still increases only the polynomial-length
parameter b. Keeping a fixed while b grows would eventually cancel the asymptotic saving. We
therefore need a way to increase a as well.
For Full, exchanging the lengths a and b is exactly exchanging the two input roles. Consequently,
in the combined product Qa,b , this exchange merely reorders the factors, which amounts to renaming
5
The formal proof replaces the original packing’s parameter by εw , ensuring that divisions by ε in the right-input
encoding leave the error divisible by ε.

6

## PDF page 8

polynomial variables.6 More generally, the gadget permits an integer shift t ≥ 1, increasing the
source length from b to b + t, whenever ct ≥ a + 2b − 1. Thus, after increasing b, we can exchange
the two parameters by renaming variables and apply the construction again. Starting with equal
lengths a = b = L, apply one step to increase b to L′ = L + t.7 Rename the resulting product using
this symmetry, then apply the step again:
rename variables

QL,L −→ QL,L′ −−−−−−−−−−→ QL′ ,L −→ QL′ ,L′ .
The first and last arrows reduce all three matrix dimensions; the middle arrow only renames variables.
Together these two steps form a round, increasing both polynomial lengths from L to L′ . Its sources
have the same equal-length form as its targets, so rounds can be repeated.
The resulting product is ordinary matrix multiplication at a = b = 1, and at a = b = L can be
computed using O(L6d ) matrix multiplications. For each fixed integer c ≥ 2, choosing sufficiently
many variables and rounds gives any exponent strictly above
3 log(1 + 3/(c − 1))
.
2
log(1 + 2/c)
This threshold tends to 9/4 as c → ∞, as shown in the application of Theorem 4.3 in the proof
of Corollary 4.4. After finitely many rounds, block recursion and interpolation (to remove ε, as
in [Bin80]) give a fixed exact rational identity with this saving. Clearing its denominators and
applying ordinary block recursion gives our integer-arithmetic algorithm.

2

Polynomial packing

We here introduce our notion of polynomial packing, and show some simple ways of composing
them. We start by recalling some standard notation.
Polynomials and their coefficients. We use polynomials with matrix coefficients over a fixed
field of characteristic zero; scalar coefficients are the 1 × 1 case. An ordinary univariate polynomial
has length a if its degree is less than a. For every integer k, we write [z k ]A for the coefficient of z k
in A, which is zero when that monomial is absent. We represent a polynomial of length a by its a
coefficients at exponents 0, . . . , a − 1, including zero coefficients.
im with integer exponents i , . . . , i ∈ Z, and finite linear
We also allow monomials u = z1i1 · · · zm
1
m
combinations of such monomials. We write [u]A for the coefficient of u in A. The constant monomial
is 1.
For sets of monomials I, J , write
IJ = {uv : u ∈ I, v ∈ J },

I −1 = {u−1 : u ∈ I}.

∏
We use i Ii for the iterated set product.
A permutation π of {1, . . . , m} acts on monomials by replacing each variable zi with zπ(i) :
e1
em
em
π(z1e1 · · · zm
) = zπ(1)
· · · zπ(m)
.

For a set of monomials, define π(I) = {π(u) : u ∈ I}.
6

23 13
23
13
For example, Mid13
= (Full12
= Midb,a , so the Mid factor in Ta,b pairs with the one in Ta,b
.
a,b = (Fulla,b )
a,b )
For c ≥ 2, take t = ⌈(3L − 1)/(c − 1)⌉. Then ct ≥ 3L + t − 1, so the shift condition holds at both (a, b) = (L, L)
and (L + t, L); moreover, L′ ≤ (1 + 3/(c − 1))L + 1.
7

7

## PDF page 9

Linear maps. A linear map on coefficient lists takes fixed scalar linear combinations of their entries.
It is represented by a matrix E, and we write E(x) = Ex. For matrix coefficients, the coordinates
are their scalar entries. Coefficient extraction, shifts, matrix transposition, and rearranging or
concatenating matrix blocks are linear operations.

2.1

Selected matrix-polynomial products

Our computations multiply two matrix polynomials with prescribed allowed monomials and retain
a prescribed set of product coefficients.
Definition 2.1 (Selected matrix-polynomial product). Let m ≥ 1, put z = (z1 , . . . , zm ), and let
I, J , K be finite sets of monomials in z with integer exponents. For positive integers p, q, r, the
inputs are
∑
∑
A(z) =
Au u,
B(z) =
Bv v,
u∈I

v∈J

where Au = [u]A and Bv = [v]B are arbitrary matrices of sizes p × q and q × r, respectively.
Coefficients outside I, J are zero. The selected matrix-polynomial product ProdI,J ,K [p, q, r] returns
∑
ProdI,J ,K [p, q, r](A, B) =
[w](AB) w.
(1)
w∈K

Its output coefficients have size p × r. We also represent the output by its coefficient list indexed
by K in a fixed order. We call P = (I, J , K) its shape, and write P [p, q, r] for the corresponding
selected product. The monomial sets are independent of p, q, r, and we omit these dimensions when
they are clear from context.
Ordinary matrix multiplication is the case I = J = K = {1}. At the other extreme, taking
matrix dimensions [1, 1, 1] and K = IJ gives ordinary scalar polynomial multiplication.
Role exchanges and duality. We call the left input, right input, and output roles 1, 2, 3,
respectively. A role exchange swaps two of these roles. Input monomials u, v contribute to an output
monomial w when uv = w. Exchanging an input with the output inverts both monomial labels: the
relation becomes uw−1 = v −1 or w−1 v = u−1 . The matrix dimensions follow the shared indices: p
links the left input and output, q links the two inputs, and r links the right input and output. Thus
the three exchanges are
)12
ProdI,J ,K [p, q, r]
= ProdJ ,I,K [r, q, p],
(
)23
ProdI,J ,K [p, q, r]
= ProdI,K−1 ,J −1 [q, p, r],
(
)13
ProdI,J ,K [p, q, r]
= ProdK−1 ,J ,I −1 [p, r, q].
(

We call P 23 the dual of P , written P̂ ; it keeps the left support unchanged. For successive exchanges,
P σ , σ ∈ S3 , denotes the corresponding permutation of (I, J , K−1 ), moving the support in position
i to position σ(i), with the resulting third support inverted to obtain the output support. Matrix
dimensions are permuted by the exchanges above. Successive exchanges satisfy (P σ )τ = P τ σ for
ˆ
σ, τ ∈ S3 ; in particular, P̂ = P .

8

## PDF page 10

Full and middle products. Throughout the polynomial constructions, write s = a + b − 1. For
positive integers a, b, define the univariate full-product shape by
(
)
Fulla,b := {z i : 0 ≤ i < a}, {z j : 0 ≤ j < b}, {z k : 0 ≤ k < a + b − 1} .
Define the middle-product shape as its dual:
ˆ a,b .
Mida,b := Full

(2)

Attaching matrix dimensions [p, q, r] gives the selected products ProdI,J ,K [p, q, r] with the supports
in the following table:
Map
I (left)
J (right)
K (output)
i
j
k
Fulla,b {z : 0 ≤ i < a}
{z : 0 ≤ j < b}
{z : 0 ≤ k < s}
Mida,b {z i : 0 ≤ i < a} {z j : 1 − s ≤ j ≤ 0} {z k : 1 − b ≤ k ≤ 0}
Full returns all s coefficients of AB; Mid returns [z 1−b+j ](AQ) for 0 ≤ j < b, in that order. This is
a shifted convention for the usual middle product [BLS03, Section 4].

2.2

Packings and same-left packings

We are now ready to state our definition of polynomial packing, which formalizes how to “pack” a
list of selected matrix-polynomial products into another list using linear operations.
Definition 2.2 (Polynomial packing). Let T = (Ti ) and S = (Sj ) be finite lists of selected products.
An exact polynomial packing (PP) of T using S consists of rational linear maps E L , E R from the
target left- and right-input coefficient lists to the corresponding source input lists, and a rational
linear decoding map D from source output lists to target output lists. For all allowed target inputs
A = (Ai ), B = (Bi ), they satisfy
((
) ) (
)
D Sj ((E L (A))j , (E R (B))j ) j = Ti (Ai , Bi ) i .
(3)
The left-hand side is the output of the packing; its difference from the target output is the error.
When all targets and sources have the same left polynomial space, a same-left polynomial packing
(SL-PP) requires the identity only when all Ai = A, and requires the left encoder to copy A:
( L
)
E (A, . . . , A) j = A
for every source j.
A packing modulo ε allows the three maps to have coefficients in Q[ε, ε−1 ] and adds an error
εRε (A, B) to the right-hand side of (3), where Rε is polynomial in ε and the scalar input entries.
Effort and Compression Rate. For a shape P = (I, J , K) with nonempty supports, let ak be
the largest exponent of zk in I minus the smallest, plus one (i.e., the length of the exponent range).
Define bk and hk in the same way using J and K. We define a notion of “effort” for the selected
product, as follows:
ek = min{ak + bk − 1, ak + hk − 1, bk + hk − 1},
m
∏
eff(P ) =
ek ,
eff(P [p, q, r]) = pqr eff(P ).
k=1

9

(4)

## PDF page 11

If a support is empty, set the effort to zero. For Full and Mid, the three range lengths are (a, b, s)
and (a, s, b), where s = a + b − 1. In both cases e1 = s, so their effort is spqr.∑The compression
eff(T )
rate of a packing is its total target effort divided by its total source effort, i.e. ∑ i eff(Sij ) , when the
j
denominator is positive.
The above notion of effort is motivated by the following standard result, showing that effort
bounds the number of scalar multiplications needed to compute the product. To formalize this,
we consider the notion of a rational bilinear algorithm [BCS97, Chapter 14]. A map F admits
such an algorithm using r scalar multiplications if there exist scalar-valued rational linear maps
ℓν , mν and fixed
A, B,
∑r outputs Wν with rational coefficients such that, for all allowed inputs
−1
F (A, B) =
ν=1 ℓν (A)mν (B)Wν . An algorithm modulo ε allows coefficients in Q[ε, ε ] and
returns F (A, B) + εRε (A, B), where Rε is polynomial in ε and the scalar input entries. For
selected products, a bilinear algorithm using r scalar multiplications is precisely a PP with r scalar
multiplication sources; the same correspondence holds modulo ε.
Lemma 2.3 (Evaluation bound; cf. [BLS03, Section 4]). Every selected product P admits an exact
rational bilinear algorithm using at most eff(P ) scalar multiplications.
We also recall how interpolation removes the formal parameter, following Bini [Bin80]. For
completeness, we give a proof in Appendix A.3.
Lemma 2.4 (Bini’s approximate-to-exact conversion [Bin80]). For each integer s ≥ 1, let Fs (A, B) =
AB for A, B ∈ Qs×s . Let v ≥ 2, r ≥ 1 be integers and τ ∈ R. If Fv admits a rational bilinear
algorithm modulo ε using r < v τ scalar multiplications, then there exists an integer V ≥ 2 such that
FV admits an exact rational bilinear algorithm using fewer than V τ scalar multiplications.
Useful properties of packing. Polynomial packings are special cases of bilinear algorithms
[BCS97, Chapters 14–15] and inherit some of their useful properties, which we recall here. For
completeness, we provide the standard proofs in Appendix A.2.
Discarding unneeded outputs and adding zero inputs let us match the sizes of successive packings.
Repeating a packing lets us process several complete batches.
Observation 2.5 (Elementary operations). In a PP, we may zero-pad source matrices, delete targets,
or add unused sources. For every integer k ≥ 1, repeating a packing k times multiplies both counts
by k and preserves its compression rate when defined. These operations preserve exactness or
validity modulo ε. Deleting targets while keeping the source list fixed also preserves SL-PPs.
Tensoring.

We recall the tensoring operator, specialized to our selected products.

Definition 2.6 (Tensor product of selected products). When tensoring shapes, we first rename
their variables into disjoint lists. Let
P = ProdI,J ,K [p, q, r],

P ′ = ProdI ′ ,J ′ ,K′ [p′ , q ′ , r′ ]

be selected products in disjoint variable lists z and z′ . Define the tensor product by
P ⊗ P ′ := ProdII ′ , J J ′ , KK′ [pp′ , qq ′ , rr′ ].
Disjoint variable lists ensure that each product monomial uniquely determines its two factors.
Tensoring with ordinary matrix multiplication multiplies the matrix dimensions and leaves the
polynomial supports unchanged.
10

## PDF page 12

Lemma 2.7 (Tensoring packings [BCS97, Chapters 14–15]). Suppose PPs pack (Ti )m
i=1 using
′
′
n
′
m
′
n
′
′
(Sj )j=1 , and (Tk )k=1 using (Sℓ )ℓ=1 . Then there exists a PP with mm targets and nn sources,
(Ti ⊗ Tk′ )i,k

using

(Sj ⊗ Sℓ′ )j,ℓ .

Exactness or validity modulo ε is preserved. If the outputs of the two packings have degrees at most
dε , d′ε in ε, respectively, the output of the combined packing has degree at most dε + d′ε . The same
holds for SL-PPs. For all selected products P, P ′ ,
eff(P ⊗ P ′ ) = eff(P ) eff(P ′ ).

(5)

Consequently, tensoring multiplies compression rates.
Role exchanges. We recall the standard transposition principle for bilinear algorithms [BCS97,
Chapter 13].
n
Lemma 2.8 (Role exchanges for packings). A PP of (Ti )m
i=1 using (Sj )j=1 gives, for every permutation σ ∈ S3 of the three roles, a PP of

(Tiσ )m
i=1

using

(Sjσ )nj=1 .

The counts, the effort of each product, and exactness or validity modulo ε are preserved. For σ = (23),
the same conclusion holds for SL-PPs.
Composition.

We can replace each source computation by another packing.8

n
Lemma 2.9 (Composition [BCS97, Chapters 14–15]). PPs of (Ti )m
i=1 using (Sj )j=1 and of (Sj )
using (Rk )ℓk=1 give a PP of (Ti ) using (Rk ), with m targets and ℓ sources. Exactness or validity
modulo ε is preserved. If all three lists have positive total effort, the compression rate of the composed
packing is the product of the two compression rates.

Isomorphism. Two shapes are isomorphic, written P ∼
= Q, if they differ only by renaming
polynomial variables. Formally, (I, J , K) ∼
= (I ′ , J ′ , K′ ) if a permutation π of the variables satisfies
(I ′ , J ′ , K′ ) = (π(I), π(J ), π(K)).
We use the same notation for selected products with the same matrix dimensions and isomorphic
shapes.
Lemma 2.10 (Isomorphism). Isomorphism is an equivalence relation. For all shapes P, Q, R, P ′ , Q′
and σ ∈ S3 ,
(P ⊗ Q) ⊗ R ∼
= P ⊗ (Q ⊗ R), P ⊗ Q ∼
= Q ⊗ P,
σ ∼ σ
σ
(P ⊗ Q) = P ⊗ Q .
If P ∼
= Q, then P σ ∼
= Qσ ; if also P ′ ∼
= Q′ , then P ⊗ P ′ ∼
= Q ⊗ Q′ . Replacing any target or source of
a PP by an isomorphic selected product preserves the counts and exactness or validity modulo ε.
Applying one common variable renaming to all tasks also preserves SL-PPs.
8

We use (f ◦ g)(x) = f (g(x)): apply g first, then f .

11

## PDF page 13

3

Constructing polynomial packings

We construct the primal and dual packings, combine them on separate variables, and then remove
the same-left requirement.

3.1

The primal and dual gadgets

Our first packing extends the three-for-one gadget of [Ope26a, Lemma 4.2]. For ct ≥ a + 2b − 1,
it computes c + 1 full products and one middle product from c full products with t additional
coefficients in each source right input.
Theorem 3.1 (Primal packing). For all integers a, b, c, t, p, q, r ≥ 1 with ct ≥ a + 2b − 1, there
exists an SL-PP modulo ε of c + 1 copies of Fulla,b [p, q, r] and one middle product Mida,b [p, q, r]
using c copies of Fulla,b+t [p, q, r].
Proof. We are given A of length a, polynomials P1 , . . . , Pc+1 of length b, and Q supported on
{z j : 1 − s ≤ j ≤ 0}. Set Q̃ = z s−1 Q, which has length s. We will encode only the right inputs,
multiply the encoded polynomials by the unchanged A, and recover the requested coefficients from
these products.
Encoding procedure. Since ct ≥ s + b > s, we can split the coefficient list of Q̃ into c consecutive
blocks of length t, padding with zeros:
Q(j) (z) =

t−1
∑
[z t(j−1)+v ]Q̃ z v ,
v=0

Q̃(z) =

c
∑

z t(j−1) Q(j) (z).

j=1

For 1 ≤ j ≤ c, set
Ej = Pj − z t Pj+1 + εz b Q(j) .
The first two terms combine adjacent right inputs using a shift of t. The last term places one block
of εQ̃ in positions b, . . . , b + t − 1. All three terms have degree less than b + t, so each Ej is a valid
right input to Fulla,b+t .
Compute the c full source products Wj = AEj , each of length s + t.
Decoding procedure.
W =

=

From these products, form the following telescoping sum:
c
∑
j=1
c
∑
j=1

z t(j−1) Wj
z t(j−1) APj −

c
∑

z tj APj+1 + εz b A

j=1

c
∑

z t(j−1) Q(j)

(6)

j=1

= AP1 + εz b AQ̃ − z ct APc+1 .
Recover the middle product. The first endpoint product AP1 has no coefficients at exponents
s or above. The last endpoint product z ct APc+1 has no coefficients below ct ≥ s + b. Thus neither
contributes at exponents s, . . . , s + b − 1. For 0 ≤ k < b, we obtain
ε−1 [z s+k ]W = [z a−1+k ](AQ̃) = [z 1−b+k ](AQ).
These are exactly the b coefficients of Mida,b (A, Q).
12

## PDF page 14

Recover the full products.

First take the first s coefficients of W :
Z1 =

s−1
∑

[z k ]W z k .

k=0

Equation (6) gives Z1 ≡ AP1 (mod ε): the final endpoint product does not reach this range, and
the contribution from Q̃ is divisible by ε.
Once Zj is known, subtract Wj , discard the first t coefficients, and take the next s coefficients.
In formulas, define the length-s polynomial Zj+1 by
[z k ]Zj+1 = [z k+t ](Zj − Wj ),

0 ≤ k < s,

1 ≤ j ≤ c.

To verify this step, suppose Zj ≡ APj (mod ε). Then
Zj − Wj = Zj − APj + z t APj+1 − εz b AQ(j)
≡ z t APj+1

(mod ε).

Thus Zj+1 ≡ APj+1 (mod ε), and induction gives Zj ≡ APj (mod ε) for all 1 ≤ j ≤ c + 1.
The encoder and decoder are linear with coefficients in Q[ε, ε−1 ]. The Zj are polynomial in ε,
and the middle output is exact, so these formulas give the required packing modulo ε.
For c = 1 and t = a + 2b − 1, this specializes to the three-for-one degeneration of [Ope26a,
Lemma 4.2].

3.2

Amplifying compression through multiple variables

We next pair a packing with its dual using Lemma 2.8 and tensor the result to amplify the
compression rate. For d ≥ 1, let
d
Ta,b
:= (Fulla,b ⊗ Mida,b )⊗d .

(7)

d .
When d is clear from context, we write Ta,b = Ta,b
Tensoring a packing with its dual squares its compression rate. Taking d tensor copies of the
result raises the original rate to the power 2d. Retaining only targets with equally many Full and
Mid factors loses at most a factor d + 1, so an initial compression rate greater than one can be
amplified exponentially.

Lemma 3.2 (Same-left amplification). Let d, m, n, a, b, b′ , p, q, r ≥ 1 be integers. Suppose an SL-PP
packs m targets, each Fulla,b [p, q, r] or Mida,b [p, q, r], using n copies of Fulla,b′ [p, q, r]. Let
⌈ 2d ⌉
m
2d
u=n ,
w=
.
(8)
d+1
Then there exist shapes Ui ∼
= Ta,b and an SL-PP of
(
)w
Ui [(pq)d , (pq)d , r2d ] i=1
using u copies of
Ta,b′ [(pq)d , (pq)d , r2d ].
Exactness or validity modulo ε is preserved.
13

## PDF page 15

We first show a simple counting fact providing a lower bound on how many products we can
retain.
Claim 3.3 (Counting words by type). Let f, g ≥ 0 and d ≥ 1 be integers, with m = f + g ≥ 1, and
put
P = {F1 , . . . , Ff , M1 , . . . , Mg },
D = {F1 , . . . , Fg , M1 , . . . , Mf }.
Every F-letter has type Full and every M-letter has type Mid. Let Md be the number of words whose
first d letters lie in P, whose last d letters lie in D, and which contain exactly d letters of each type.
Then
m2d
Md ≥
.
d+1
Proof. For 0 ≤ h ≤ d, a first half with exactly h Mid letters can be chosen in
( )
d h d−h
Nh =
g f
h
ways: choose the h Mid positions, fill each with one of the g Mid letters in P, and fill each remaining
position with one of its f Full letters.
To obtain d letters of each type overall, the second half must have exactly h Full letters. Since
D has g Full letters and f Mid letters, it has the same Nh choices. Each of these can follow any of
the Nh first halves. Thus
(∑
)2
d
d
N
∑
h
h=0
(f + g)2d
m2d
=
=
Md =
Nh2 ≥
d+1
d+1
d+1
h=0

where the inequality follows from Cauchy–Schwarz, the next equality from the binomial theorem,
and the final equality from m = f + g.
Proof of Lemma 3.2. Apply Lemma 2.8 with σ = (23) to obtain the dual packing. Tensor the
original packing with its dual, then tensor d copies of the result. The dual has matrix dimensions
[q, p, r], so pairing gives [pq, pq, r2 ] and the d tensor copies give [(pq)d , (pq)d , r2d ]. By Lemma 2.7, the
result is an SL-PP with m2d targets and n2d sources of shape Ta,b′ at these dimensions, preserving
exactness or validity modulo ε. Its targets are indexed by pairs of length-d words from the original
target list and its dual. Since Full and Mid are each other’s duals, f Full and g Mid targets in the
original list give g Full and f Mid targets in its dual, with f + g = m. After labeling these targets
as in Claim 3.3, the claim supplies at least w targets with exactly d factors of each type, hence
shapes Ui ∼
= Ta,b by Lemma 2.10. Retain w of them by Observation 2.5.
The target shapes Ui may differ. Putting each target in canonical form may therefore require
different variable renamings, which also change its left input. We first make the left inputs
independent so that these changes can be chosen separately.

14

## PDF page 16

3.3

Removing the same-left requirement

We now show how to turn a same-left polynomial packing (SL-PP) into a general polynomial packing
(PP), allowing independent left inputs. OpenAI [Ope26a, Section 3] proved an analogous result
using finite Fourier projection followed by scaling variables by powers of ε to eliminate mismatched
labels. We give a direct and elementary proof using polynomial interpolation.
Lemma 3.4 (From SL-PP to PP). Let u, w, p, q, r ≥ 1 be integers and F1 , . . . , Fw , S be shapes. An
SL-PP modulo ε of
(
)w
Fi [p, q, r] i=1 using u copies of S[p, q, r]
(
)w
gives a PP modulo ε of the targets Fi [p, q, wr] i=1 using 2w − 1 copies of S[p, q, ur].
The transformation multiplies the compression rate by w/(2w − 1), so allowing independent left
inputs costs less than a factor of two.
Proof. Since every source has the same left input A,
S[p, q, ur](A, [ V1 · · · Vu ]) = [ S[p, q, r](A, V1 ) · · · S[p, q, r](A, Vu ) ].
Concatenating the u encoded right inputs gives q × ur coefficient matrices. Splitting the output into
column blocks before applying the original decoder gives an SL-PP using one copy of S[p, q, ur].
Write Bi = [ Bi,0 · · · Bi,w−1 ], with q × r coefficient matrices in each block. It suffices to recover
the block products Fi [p, q, r](Ai , Bi,j ) and concatenate them.
Interpolate coefficientwise polynomials A(ξ), Bi′ (ξ) of degree at most w − 1 satisfying9
A(i) = Ai ,

Bi′ (i + εj) = Bi,j

(1 ≤ i ≤ w, 0 ≤ j < w).

These interpolations preserve the allowed monomials.10 The coefficients of A are independent of ε;
the Lagrange formula for Bi′ has denominators equal to nonzero rational multiples of εw−1 . Thus
εw−1 Bi′ has coefficients polynomial in ε, and A(i + εj) ≡ Ai (mod ε).
Let EηR , Dη be the right encoder and decoder of this one-source packing, with its parameter
denoted by η. Since the left encoder is the identity, at each k = 0, . . . , 2w − 2 compute
(
(
(
)))
Dεw S[p, q, ur] A(k), EεRw (Bi′ (k))w
.
i=1
This uses one copy of S[p, q, ur] per point. By Definition 2.1, each source is linear in its right input.
Since the encoders and decoder are linear, the packing output and its error are also linear in the
right inputs. Before substituting the right inputs, the error is divisible by εw . Since it is linear in
those inputs, their denominators cancel at most w − 1 powers of ε. Hence these values agree modulo
ε with Pi (k) = Fi (A(k), Bi′ (k)). Since Fi multiplies inputs of degree at most w − 1 in ξ and selects
coefficients, degξ Pi ≤ 2w − 2. Interpolation from these 2w − 1 values therefore gives
P̃i (ξ) = Pi (ξ) + εRi (ξ, ε),
where Ri is polynomial in ξ, ε. Evaluating at ξ = i + εj yields
P̃i (i + εj) ≡ Fi (A(i + εj), Bi,j ) ≡ Fi (Ai , Bi,j )

(mod ε).

All encoders and decoders are linear with coefficients in Q[ε, ε−1 ].

Concatenating the recovered
blocks gives the w independent targets with the original polynomial shapes.
9

Lagrange interpolation at fixed points is linear in the prescribed values, as are evaluation at a fixed point and
coefficient extraction from the resulting polynomial.
10
The encoding at the points i + εj was proposed by Codex after I prompted it to prove this result using Reed–Muller
decoding [Sud02, Section 2.2].

15

## PDF page 17

4

A fixed matrix multiplication identity

We iterate the round constructed below until the coefficient matrices have fixed size, then evaluate
the remaining polynomial products by interpolation.

4.1

From columns to all matrix dimensions

We first define the shape on which the round will operate and establish its symmetry in a, b:
Qa,b ∼
= Qb,a . This will let us use the same reduction to increase either length. The key identity is
Fullb,a = Full12
a,b .

(9)

The combined shape contains every role permutation of Full equally often, so exchanging a and b
merely reorders its tensor factors.
Lemma 4.1 (The product for a round). For each integer d ≥ 1, let Ta,b be as in (7) and put
12
13
Qa,b := Ta,b ⊗ Ta,b
⊗ Ta,b
.

For all integers a, b ≥ 1,
Qa,b ∼
= Qb,a ,

eff(Qa,b ) = (a + b − 1)6d .

For every p, q, r ≥ 1, Q1,1 [p, q, r] is ordinary matrix multiplication with dimensions [p, q, r].
Proof. Equation (7) and Lemma 2.10 give
[
Qa,b ∼
= (Fulla,b ⊗ Mida,b )
12
⊗ (Full12
a,b ⊗ Mida,b )
]
13 ⊗d
⊗ (Full13
.
a,b ⊗ Mida,b )

By (9), Full12
a,b = Fullb,a . Using (2) and the convention for successive role exchanges, the two
exchanged Mid factors satisfy
23 12
13
Mid12
= (Full12
= Full13
a,b = (Fulla,b )
a,b )
b,a ,
23 13
23
Mid13
= (Full12
= Midb,a .
a,b = (Fulla,b )
a,b )

Substituting and regrouping by Lemma 2.10 gives
[
Qa,b ∼
= (Fulla,b ⊗ Fullb,a )
⊗ (Mida,b ⊗ Midb,a )
]
13 ⊗d
⊗ (Full13
.
a,b ⊗ Fullb,a )
Exchanging a, b reverses each pair. By Lemma 2.10, this only renames variables, proving Qa,b ∼
= Qb,a .
Each Full factor has scalar effort a + b − 1; Lemma 2.8 and (5) therefore give eff(Qa,b ) = (a + b − 1)6d .
At a = b = 1, every Full and Mid support is {1}, which role exchanges and tensoring preserve. Thus
Q1,1 [p, q, r] is ordinary matrix multiplication by Definition 2.1.

16

## PDF page 18

We now construct a packing for Qa,b from the packing for Ta,b . This packing reduces all three
matrix dimensions simultaneously. Applying it twice, using Qa,b ∼
= Qb,a between applications, gives
a round that increases both polynomial lengths.
Lemma 4.2 (A round). Fix an integer d ≥ 1 and use the shapes Ta,b , Qa,b above. Let L, L′ , u, w ≥ 1
be integers with w ≥ u. Suppose that, for both (a, b, b′ ) = (L, L, L′ ) and (L′ , L, L′ ), a PP, exact or
modulo ε, packs w copies of Ta,b [1, 1, w] using at most 2w copies of Ta,b′ [1, 1, u]. Put Λ = ⌊w/u⌋2 .
Then, for every integer x ≥ 1, there is a PP of w3 copies of
QL,L [w2 Λx, w2 Λx, w2 Λx]
using 64w3 copies of QL′ ,L′ [w2 x, w2 x, w2 x]. Exactness or validity modulo ε is preserved.
Proof. For either triple (a, b, b′ ) and any integers p, q, r ≥ 1, tensor the given packing with its (12)
and (13) transposes and the identity packing for Full1,1 [p, q, r]. The last factor changes only matrix
dimensions by Definition 2.6. Lemmas 2.8 and 2.7 give w3 copies of Qa,b [wp, wq, wr] using at most
(2w)3 = 8w3 copies of Qa,b′ [up, uq, ur]. Pad the source count to 8w3 by Observation 2.5.
Apply the first packing at p = q = r = wΛx. Its 8w3 sources have shape QL,L′ and square
coefficient matrices of side wuΛx. By Lemmas 4.1 and 2.10, we may rename these sources to shape
QL′ ,L .
The second packing, at p = q = r = uΛx, handles w3 such products using 8w3 sources of
shape QL′ ,L′ and side u2 Λx. Repeat it eight times (Observation 2.5) to handle all 8w3 intermediate
products, using 64w3 sources in total. Composing with the first packing (Lemma 2.9) gives the
required w3 targets of shape QL,L and side w2 Λx. Pad the final sources to side w2 x, since u2 Λ ≤ w2 .
All operations preserve exactness or validity modulo ε.

4.2

Construction of a Strassen-type identity

We finally use our PP to provide a Strassen-like matrix multiplication identity.
Theorem 4.3 (A finite identity from scalar polynomial packings). Fix integers m > n ≥ 2. Suppose
that, for every triple of integers a, b, δ ≥ 1 with nδ ≥ a + 2b − 1, there exists an SL-PP modulo ε of
m scalar targets, each of shape Fulla,b or Mida,b , using n scalar sources of shape Fulla,b+δ . Then,
for every
3 log(1 + 3/(n − 1))
τ>
,
2 log(m/n)
there exists an exact rational bilinear algorithm for matrix multiplication of some side v ≥ 2 using
r < v τ scalar multiplications.
Proof. For every L ≥ 1, put
⌈
⌉
3L − 1
δL =
,
n−1

L′ = L + δL ,

ρ=1+

3
.
n−1

Then nδL ≥ 3L + δL − 1, so the hypothesis supplies the two SL-PPs with (a, b) = (L, L) and (L′ , L),
both with source right-input length L′ . Also L′ ≤ ρL + 1.
For each d ≥ 1, take u, w from (8) and put Λ = ⌊w/u⌋2 . As d → ∞, these formulas give
w/u → ∞ and log Λ = 4d log(m/n) + O(log d). Consequently,
log 64 + 6d log ρ
3 log ρ
−→
< τ.
log Λ
2 log(m/n)
17

## PDF page 19

Fix d large enough that
64ρ6d < Λτ .

(10)

Since τ > 0, this also gives Λ > 1 and hence w ≥ u.
For each a ∈ {L, L′ }, apply Lemmas 3.2 and 3.4 at p = q = r = 1, then rename the targets
by Lemma 2.10. This gives w copies of Ta,L [1, 1, w] using 2w − 1 copies of Ta,L′ [1, 1, u]. Since
2w − 1 ≤ 2w, the hypotheses of Lemma 4.2 hold, with counts independent of L, L′ . By Lemma 4.1
and (4), each round has compression rate
(
)
Λ3 2L − 1 6d
,
64 2L′ − 1
independent of x.
Starting from L0 = 1, set Lj+1 = Lj + δLj . Since Lj+1 ≤ ρLj + 1 and ρ > 1, we have Lk = O(ρk ).
Fix k ≥ 1 and put vk = w2 Λk . Apply the rounds (Lj , Lj+1 ) with x = Λk−j−1 for j = 0, . . . , k − 1.
Successive shapes and matrix dimensions match. The fixed counts w3 , 64w3 give 64 complete
batches for the next round from each batch in the current round. Repetition (Observation 2.5) and
composition (Lemma 2.9) therefore pack w3 copies of Q1,1 [vk , vk , vk ] using sources QLk ,Lk [w2 , w2 , w2 ],
with compression rate
[
]
k−1
∏ Λ3 ( 2Lj − 1 )6d
Λ3k
Ck =
= k
.
64 2Lj+1 − 1
64 (2Lk − 1)6d
j=0

The length factors telescope, and validity modulo ε is preserved throughout.
By Lemma 4.1, the targets are matrix products, with total effort w3 vk3 . The definition of
compression rate and Lemma 2.3 therefore bound the scalar multiplications needed to evaluate all
sources by
(
)k
w3 vk3
Ek :=
= 64k w9 (2Lk − 1)6d ≤ C 64ρ6d ,
Ck
where C depends only on the fixed data and d. Compose the evaluations by Lemma 2.9 and retain
one target by Observation 2.5. This computes one matrix product of side vk ; retaining it leaves
the constant batch factor w3 in the cost. By (10), a sufficiently large computable k gives Ek < vkτ .
Lemma 2.4 gives the claimed exact identity.
For the primal packing, the two required length increases follow from the same inequality. The
theorem then gives the desired exponent.
Corollary 4.4 (A fixed matrix multiplication identity). For every τ > 9/4, there exist computable
integers v ≥ 2, r ≥ 1 with r < v τ and an exact rational bilinear algorithm for matrix multiplication
of side v using r scalar multiplications.
Proof. For every integer c ≥ 2, Theorem 3.1 at p = q = r = 1 and t = δ supplies the packings
required by Theorem 4.3 with m = c + 2 and n = c. The exponent threshold is
3 log(1 + 3/(c − 1))
9
−→ .
2
log(1 + 2/c)
4
For any prescribed τ > 9/4, choose c large enough that this threshold is below τ , and apply the
theorem.
18

## PDF page 20

4.3

Integer arithmetic

We finish by applying standard block recursion to the fixed identity, as in Strassen’s algorithm [Str69].
Its parameters and coefficients are constants once the requested exponent is fixed.
Proof of Theorem 1.1. Choose the identity in Corollary 4.4 with τ = 9/4 + γ. Clear the fixed
denominators in the encoders and decoder to obtain integer linear maps whose output is ∆AB for a
fixed positive integer ∆.
For n = v j , partition each input into a v × v array of blocks of side n/v and apply the fixed
identity to these blocks. This substitution is valid because, after expanding the linear combinations
in the bilinear algorithm, every term contains one entry of A followed by one entry of B. Equality
of their scalar coefficients therefore also gives the identity for matrix blocks. Compute its r block
products recursively, using the integer encodings and decodings and dividing each output entry
exactly by ∆ at every level, until the blocks are scalars. All operations outside the recursive products
cost O(n2 ), so
T (n) ≤ rT (n/v) + O(n2 ) = O(nτ ),
since r < v τ and τ > 2. Padding to the next power of v handles every positive integer n.
For B-bit integer inputs, encoding adds only O(1) bits per level. Products have at most twice the
resulting input length, and decoding adds O(log n) bits over the remaining levels. All intermediate
integers therefore have O(B + log n) bits. The bit cost is O(n9/4+γ M(B + log n)), where M(b) is
the cost of multiplying b-bit integers; multiplication and exact division by the fixed constants take
linear time.
Remark 4.5 (Other products and their duals). Nothing after the primal construction requires Full
12
and Mid specifically. We may replace them by shapes Pa,b and their duals, provided that Pb,a ∼
= Pa,b
for all integers a, b ≥ 1 and P1,1 [p, q, r] is ordinary matrix multiplication for all integers p, q, r ≥ 1.
These two properties give the parameter symmetry and matrix-multiplication base case needed for
recursion.
Fix integers m > n ≥ 1 and constants ρ > 1, C ≥ 0. Suppose eff(PL,L ) = O(Lκ ) for some fixed
κ > 0. Suppose that for every integer L ≥ 1 there exists an integer 1 ≤ L′ ≤ ρL + C such that,
for both a = L and a = L′ , there exists an SL-PP modulo ε of m scalar targets, each Pa,L or P̂a,L ,
using n scalar sources Pa,L′ .
The proofs of Lemmas 3.2, 3.4, 4.1, and 4.2 apply with these replacements. Since eff(QL,L ) =
eff(PL,L )6d , the same iteration as in Theorem 4.3 gives, for every
τ>

3κ log ρ
,
2 log(m/n)

there exists an exact rational bilinear algorithm for matrix multiplication using r < v τ scalar
multiplications for some v ≥ 2. In particular, exponents arbitrarily close to 2 would follow from
such packings with κ log ρ/ log(m/n) −→ 4/3.
Lean formalization. In a single run, Aristotle generated Lean 4 code to formalize the rational matrix-multiplication identities and the resulting arithmetic-operation bound [Lean26], using
Mathlib’s standard definitions of matrices and matrix multiplication. (We have not independently
verified the generated code or its correspondence with the paper.) The formalization comprises

19

## PDF page 21

approximately 3,600 lines, compared with approximately 20,700 lines in OpenAI’s development
(which also includes substantial general-purpose infrastructure) for the 9/4 bound. It proves that, for
every γ > 0, every positive size n admits a correct program for rational matrix multiplication using
O(n9/4+γ ) scalar operations, including all operations in the linear encodings and decoding. Beyond
its compactness, the formalization certifies the rational identities underlying our construction:
all coefficients and program constants lie in Q. OpenAI’s formalized arithmetic bound is over
C. Rational coefficients allow our identities to be implemented exactly by clearing denominators,
without approximating complex constants.
AI Use Statement. OpenAI Codex (Astra) was used extensively to study [Ope26a], learn about
the problem, and explore candidate constructions. While the main ideas behind the constructions
and abstractions are my own, Codex was invaluable in exploring definitions and proof approaches
and in formalizing proof ideas and sketches. Most of the text has been written and revised with
Codex through detailed and repeated prompts from me. Claude provided feedback on the manuscript
and its presentation.

References
[ADV+ 25] Josh Alman, Ran Duan, Virginia Vassilevska Williams, Yinzhan Xu, Zixuan Xu, and
Renfei Zhou. More asymmetry yields faster matrix multiplication. In Proceedings of the
2025 Annual ACM-SIAM Symposium on Discrete Algorithms, pages 2005–2039, 2025.
doi:10.1137/1.9781611978322.63.
[BCRL79] Dario Bini, Milvio Capovani, Francesco Romani, and Grazia Lotti. O(n2.7799 ) complexity
for n×n approximate matrix multiplication. Information Processing Letters, 8(5):234–235,
1979. doi:10.1016/0020-0190(79)90113-3.
[BCS97]

Peter Bürgisser, Michael Clausen, and Mohammad Amin Shokrollahi. Algebraic Complexity Theory. Volume 315 of Grundlehren der mathematischen Wissenschaften. Springer,
1997. doi:10.1007/978-3-662-03338-8.

[Bin80]

Dario Bini. Relations between exact and approximate bilinear algorithms. Applications.
Calcolo, 17(1):87–97, 1980. doi:10.1007/BF02575865.

[BLS03]

Alin Bostan, Grégoire Lecerf, and Éric Schost. Tellegen’s principle into practice. In
Proceedings of the 2003 International Symposium on Symbolic and Algebraic Computation,
pages 37–44. ACM, 2003. Author’s version.

[CW90]

Don Coppersmith and Shmuel Winograd. Matrix multiplication via arithmetic progressions. Journal of Symbolic Computation, 9(3):251–280, 1990. doi:10.1016/S07477171(08)80013-2.

[DEK+ 26] Emilien Dupont, Marvin Eisenberger, Borislav Kozlovskii, Abbas Mehrabian, Francisco
J. R. Ruiz, Abigail See, Renfei Zhou, Josh Alman, Virginia Vassilevska Williams, and
Matej Balog. Improving the matrix multiplication exponent with modern optimization
and AlphaEvolve. Preprint, 2026. arXiv:2608.16884.
[Lean26]

Lean 4 formalization accompanying this paper. Aristotle project, 2026. Project page.
20

## PDF page 22

[Ope26a] OpenAI. An Upper Bound of 9/4 for the Matrix Multiplication Exponent. Preprint,
October 2, 2026. Official preprint.
[Ope26b] OpenAI. Complex Matrix Multiplication Below 2.258 and Rectangular Bounds. Preprint,
September 24, 2026. Official preprint.
[Sch81]

Arnold Schönhage. Partial and total matrix multiplication. SIAM Journal on Computing,
10(3):434–455, 1981. doi:10.1137/0210032.

[Str69]

Volker Strassen. Gaussian elimination is not optimal. Numerische Mathematik, 13:354–
356, 1969. doi:10.1007/BF02165411.

[Str87]

Volker Strassen. Relative bilinear complexity and matrix multiplication. Journal für die
reine und angewandte Mathematik, 375/376:406–443, 1987. doi:10.1515/crll.1987.375376.406.

[Str88]

Volker Strassen. The asymptotic spectrum of tensors. Journal für die reine und
angewandte Mathematik, 384:102–152, 1988. doi:10.1515/crll.1988.384.102.

[Sud02]

Madhu Sudan. Algorithmic Introduction to Coding Theory, Lecture 15. MIT 6.897,
October 30, 2002. Notes by Yael Tauman. Lecture notes.

A

Standard results

A.1

Supporting lemmas

Lemma A.1 (Linearity in the inputs). The output of a PP and its error are linear in either input
list when the other is fixed. For an SL-PP, the same holds for the common left input and the
right-input list.
Proof. Selected products are linear in either input when the other is fixed by (1). Applying separate
linear encoders and a linear decoder, identifying the left inputs, and subtracting the target output
preserve this property.

A.2

Properties of polynomial packings

Proof of Observation 2.5. Use zero insertion and output projection for padding, set discarded
inputs to zero for target deletion, and ignore unused sources. For SL target deletion, zero only the
unwanted right inputs, preserving the common left input. Independent copies of the maps repeat
a PP; repetition multiplies both counts and both total efforts by k. These operations preserve
exactness and polynomial errors divisible by ε.
Proof of Lemma 2.8. Role exchanges permute exponent-range lengths and preserve pqr, so (4) gives
eff(P σ ) = eff(P ).
The exchange (12) follows from (AB)T = B T AT , by swapping the encoders and transposing
coefficient matrices.

21

## PDF page 23

For (23), let P = ProdI,J ,K [p, q, r], write PA (B) = P (A, B), and let ι invert monomial labels.
Here transposing a linear map means transposing its matrix on coefficient lists. For any output list
Z, extending coefficient lists by zero, (1) gives
∑
T
[v −1 ]P̂ (AT , ιZ) =
AT
(v ∈ J ).
u Zuv = (PA Z)v
u∈I

Thus transposing the packing identity with fixed left inputs gives
TA = DSE L A E R

=⇒

T
T
TAT = (E R )T SE
LAD .

Under these coefficient identifications, the dual encoders and decoder are E L , DT , (E R )T . Transposition and reindexing preserve their allowed coefficients, the counts, and polynomial errors divisible
by ε. Every role permutation is a composition of (12) and (23), so repeated application proves the
PP conclusion for every σ ∈ S3 .
For an SL-PP, fix the common left input A and apply the same transpose identity to its rightinput map. Since every source receives A unchanged, every dual source receives the same AT
unchanged. Thus the new left encoder is again the copying map, and the preceding count and error
conclusions also apply.
Proof of Lemma 2.9. Write Ei = (EiL , EiR ) for the encoder of packing i = 1, 2. Use
E = (E2L ◦ E1L , E2R ◦ E1R ),

D = D1 ◦ D2 .

Substitution proves exact correctness, with m targets and ℓ sources. Modulo ε, choose nonnegative
integers pL , pR , pD such that εpL E1L , εpR E1R , and εpD D1 have entries polynomial in ε. First replace
ε by εpL +pR +pD +1 in (E2 , D2 ). By Lemma A.1, substituting the outer encoders and applying D1
cancels at most pL + pR + pD powers of ε from the inner error. The added error is therefore
polynomial and divisible by ε. The compression rates multiply because the total effort of (Sj )
cancels in their product.
Proof of Lemma 2.7. Pair the lists, giving mm′ targets and nn′ sources. For each encoder and
decoder M ∈ {E L , E R , D}, define its entries by
M(a,a′ ),(b,b′ ) = (M1 )a,b (M2 )a′ ,b′ .
By Definition 2.6, expanding the source products and these maps gives sums that separate over
(i)
the two sets of indices. Thus, if co,a,b is the coefficient of the product of left-input entry Aa and
right-input entry Bb in output o of packing i, the combined coefficient is
(1)

(2)

c(o,o′ ),(a,a′ ),(b,b′ ) = co,a,b co′ ,a′ ,b′ .
Together with Lemma A.1, this proves exact correctness for arbitrary inputs. Modulo ε, these
products remain polynomial with the required constant terms, and their degrees are at most dε + d′ε .
For SL-PPs, use the common left indices; the product of the copying encoders copies the combined
left input.
Effort multiplies by (4), since the variable lists are disjoint and the matrix dimensions multiply.
Summing over the paired lists multiplies the total target efforts and the total source efforts, so the
compression rates multiply as well.
22

## PDF page 24

Proof of Lemma 2.10. Identity, inverse, and composed variable permutations prove reflexivity,
symmetry, and transitivity. Regrouping or exchanging tensor factors only regroups or exchanges
their disjoint variable lists. Renamings on separate factors combine into one renaming of their
union, proving compatibility with tensoring. Role exchanges permute the three supports and invert
the appropriate monomials; these operations commute with variable renaming and distribute over
products in disjoint variables. This proves both assertions involving role exchanges.
A variable renaming induces coefficient permutations on inputs and outputs. For a target
replacement, undo its input permutations before encoding and apply its output permutation after
decoding. For a source replacement, permute its encoded inputs and undo its output permutation
before decoding. These changes preserve the counts and correctness. For an SL-PP, one common
renaming leaves the left encoder a copying map. Coefficient permutations also preserve polynomial
errors divisible by ε.
Proof of Lemma 2.3. Empty supports give the zero product. Otherwise, univariate interpolation
at a + b − 1 distinct nonzero rational points gives an exact packing for input intervals of lengths
a, b: their product occupies an interval of a + b − 1 exponents, and multiplying by a monomial
reduces coefficient recovery to ordinary interpolation. Evaluation and recovery are linear, and any
requested output coefficients outside this interval are zero. For output interval length h, apply the
same construction to the (23) and (13) role exchanges, whose input interval lengths are (a, h) and
(h, b), respectively. Exchanging the roles back by Lemma 2.8 gives bounds a + h − 1 and b + h − 1;
the scalar multiplication sources are unchanged. Thus the minimum bound is e1 . Tensor these
interval packings over the variables by Lemma 2.7. To restrict to the actual supports, insert zeros
at missing input monomials and discard unwanted output coefficients; these linear maps preserve
exactness and the source count. Apply the resulting
scalar packing to each triple of matrix indices
∏
and sum over the inner index; this uses pqr k ek = eff(P ) scalar multiplications.

A.3

Bini’s approximate-to-exact conversion

Proof of Lemma 2.4. Regard the given bilinear algorithm as a PP with r scalar multiplication
sources, as above. Let dε bound the degree in ε of the output of this packing; the output is
polynomial in ε by the definition of validity modulo ε. Tensor h copies of the packing using
Lemma 2.7. Constant matrix products remain constant matrix products, so this gives side v h using
rh scalar products. Its output has degree at most hdε in ε and the required matrix product as the
constant term. Evaluate the rule at hdε + 1 distinct nonzero rational values of ε and interpolate its
constant coefficient. Evaluation and interpolation use rational linear maps, so this gives an exact
rational bilinear algorithm using at most (hdε + 1)rh scalar multiplications. Since
(hdε + 1)

( r )h
vτ

−→ 0,

some finite h gives fewer than V τ scalar multiplications for V = v h ≥ 2. All steps are computable
from the given algorithm.

23
