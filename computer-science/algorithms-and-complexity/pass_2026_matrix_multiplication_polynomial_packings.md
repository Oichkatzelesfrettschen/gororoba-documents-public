Source: https://arxiv.org/abs/2610.28627v2
PDF sha256: 888a2e2d98e0029040a78c427188154c89152293d2dde732aafebe5e4022cccf
License: CC-BY-4.0
Language: eng
Fidelity: machine (failed: text-layer, display-math)

# Transcription of pass_2026_matrix_multiplication_polynomial_packings.pdf

Transcription of `pass_2026_matrix_multiplication_polynomial_packings.pdf` in this directory, 24 pages; each `## PDF page` heading marks a page of the PDF.

Method: Marker 1.10.2 (surya-ocr 0.17.1 on CUDA) over the whole PDF; formulas are LaTeX between `$` signs. Display equations are machine output, so the PDF is the authority for every quotation. The earlier transcription is in this file's history.

## PDF page 1

# Matrix Multiplication from Polynomial Packings: A Constructive Proof of ω ≤ 9/4

Rafael Pass<sup>∗</sup>

October 30, 2026

#### Abstract

We give a self-contained constructive proof that the matrix multiplication exponent satisfies ω ≤ 9/4. In a recent breakthrough, OpenAI [\[Ope26a\]](#page-21-0) established this bound in the model of exact scalar arithmetic over the complex numbers, using non-constructive arguments in Strassen's asymptotic spectral framework. We explicitly construct a Strassen-style matrix multiplication identity and obtain the bound by ordinary block recursion. For every γ > 0, the resulting algorithm multiplies two n × n integer matrices using O(n 9/4+γ ) integer arithmetic operations.

As an independent contribution, we develop a framework of polynomial packings—methods for reducing many polynomial multiplications to fewer ones using linear operations. We isolate and generalize a construction of OpenAI [\[Ope26a\]](#page-21-0) to obtain a simple packing, and show how packings can be composed to amplify their "compression rate", which finally yields Strassen-like identities.

<sup>∗</sup>Pearl Research, Cornell Tech, Technion, TAU

## PDF page 2

# 1 Introduction

The exponent ω of matrix multiplication is the infimum of all τ such that two n × n matrices can be multiplied with O(n τ ) arithmetic operations. Strassen [\[Str69\]](#page-21-1) showed ω ≤ log<sup>2</sup> 7 < 2.81. Later bounds follow a scheme developed by Bini, Capovani, Romani, and Lotti [\[BCRL79,](#page-20-0) [Bin80\]](#page-20-1), Sch¨onhage [\[Sch81\]](#page-21-2), and Strassen [\[Str87\]](#page-21-3). An explicit identity computes several products together, possibly with an error that vanishes with a parameter. Combining identities amplifies the saving, and the resulting independent products give a bound on ω. Refinements of Strassen's laser method, starting from the identity of Coppersmith and Winograd [\[CW90\]](#page-20-2), reached ω < 2.371339 [\[ADV](#page-20-3)+25] and ω < 2.371177 [\[DEK](#page-20-4)+26].

In a recent breakthrough, OpenAI showed ω ≤ 9/4 [\[Ope26a\]](#page-21-0), following a companion bound ω < 2.258 [\[Ope26b\]](#page-21-4), starting from identities for polynomial multiplication. Their theorem is stated for exact arithmetic over the complex numbers, charging unit cost per scalar operation. Their proof uses Strassen's asymptotic spectrum [\[Str88\]](#page-21-5), an algebraic and topological framework for comparing bilinear maps through numerical invariants. Concavity strengthens inequalities for these invariants; spectral duality then converts them into the exponent bound. Their argument establishes the exponent bound without explicitly constructing the corresponding algorithms.

We give an explicit, constructive algorithm reaching the same bound using integer arithmetic throughout; furthermore, our construction is self-contained. Our starting point is the three-for-one polynomial degeneration of [\[Ope26a,](#page-21-0) Lemma 4.2]. We generalize it to a (c + 2)-for-c polynomial packing and next use our (c + 2)-for-c gadget, together with tensoring, to construct a Strassen-style identity: a fixed v×v block matrix product can be computed using r products of linear combinations of its blocks, with log<sup>v</sup> r arbitrarily close to 9/4. This replaces the usual v <sup>3</sup> block products by r, just as Strassen replaces eight by seven. Applying the fixed identity recursively then gives the exponent bound.

Theorem 1.1. For every γ > 0, there is an explicit recursive algorithm that, for every positive integer n, multiplies two n × n integer matrices with O(n 9/4+γ ) integer arithmetic operations. In particular, ω ≤ 9/4.

The algorithm remains "galactic": the constants hidden in the O(·) notation are enormous.

#### 1.1 Our techniques

Our approach develops a framework of polynomial packings: methods for reducing many polynomial multiplications to fewer ones using linear operations. We first isolate and generalize a construction of OpenAI [\[Ope26a\]](#page-21-0) to obtain a simple packing; we next show how packings can be composed to amplify their "compression rate", and finally how they yield Strassen-like identities achieving the desired exponent bound.

Polynomial packing. Informally, given m pairs of polynomials (A<sup>i</sup> , Bi), an m-for-n polynomial packing computes C<sup>i</sup> = AiB<sup>i</sup> for all i, or perhaps a selected subset of their coefficients using n polynomial multiplications of encoded inputs, with only linear operations for encoding and recovery. We keep track of both the number of multiplications and the sizes of the polynomials involved.

We first show how to construct a so-called same-left (SL) (c + 2)-for-c packing modulo a formal

## PDF page 3

parameter  $\varepsilon^1$ , generalizing the three-for-one construction of [Ope26a, Lemma 4.2]. Same-left here means that all the left polynomials  $A_i$  are the same. More precisely, consider univariate polynomials  $A, P_1, \ldots, P_{c+1}$  with scalar coefficients, where A has length a (degree less than a) and each  $P_i$  has length b. Write  $[z^k]H$  for the coefficient of  $z^k$  in H, taking coefficients outside its range to be zero. We want to compute all coefficients of the c+1 products  $AP_1, \ldots, AP_{c+1}$ , which we call full products. We denote the full-product operation with input lengths a, b by Full<sub>a,b</sub>, or simply Full. Naively, this takes c+1 polynomial multiplications. We can trivially reduce the number of polynomial multiplications to c by replacing  $P_c, P_{c+1}$  with  $P_c + z^{a+b-1}P_{c+1}$ : the two products then occupy disjoint coefficient ranges and can be read off separately. But this encoded input has length a+2b-1, at least the combined length 2b of the two original inputs. The smaller number of polynomial multiplications therefore gives no saving in the total number of input coefficients.

Alternatively, we can use c encoded right polynomials with just one extra coefficient each. For  $c \ge a + b - 1$ , set

$$E_j^{(0)} = P_j - zP_{j+1}, \qquad 1 \le j \le c.$$

Each  $E_j^{(0)}$  has length b+1. After multiplying these polynomials by A, take the following telescoping sum:

$$\sum_{j=1}^{c} z^{j-1} A E_j^{(0)} = (AP_1 - zAP_2) + (zAP_2 - z^2 A P_3) + \dots + (z^{c-1} A P_c - z^c A P_{c+1})$$
$$= AP_1 - z^c A P_{c+1}.$$

This sum is computed by adding coefficients. Writing  $W_j = AE_j^{(0)}$  and W for the displayed sum, we have  $[z^k]W = \sum_{j=1}^c [z^{k-j+1}]W_j$ . Thus forming W is a linear decoding operation. The intermediate products cancel, so the first a+b-1 coefficients give  $AP_1$ , and the differences  $AE_j^{(0)} = AP_j - zAP_{j+1}$  then recover the remaining products successively. This still gives no saving in the total number of right-input coefficients:  $c(b+1) \geq (c+1)b$ .

But notice the *empty space* in the combined output:  $AP_1$  ends before position a+b-1, while  $z^cAP_{c+1}$  starts at position c. Taking  $c \ge a+2b-1$  leaves at least b zero coefficient positions between them. We use this space to obtain an additional product output, without making the encoded polynomials any longer.

So let us introduce an additional right-input polynomial Q of length a+b-1, aiming for a (c+2)-for-c packing, and write  $Q = \sum_{j=0}^{c-1} q_j z^j$ .

We now make use of the formal parameter  $\varepsilon$  and modify the encoding to:

$$E_j = P_j - zP_{j+1} + \varepsilon z^b q_{j-1}, \qquad 1 \le j \le c.$$

That is, we add just one coefficient of  $\varepsilon Q$  to each  $E_j$ , at position b. Each  $P_j$  ends at position b-1, but the shifted  $zP_{j+1}$  already reaches position b: the added coefficient overlaps with its last coefficient.

The same telescoping sum now gives:

$$\sum_{i=1}^{c} z^{j-1} A E_j = A P_1 - z^c A P_{c+1} + \varepsilon z^b A Q.$$

<sup>&</sup>lt;sup>1</sup>Here  $\varepsilon$  is an additional symbolic variable. In other words, we use linear maps whose coefficients are polynomials in  $\varepsilon$  and  $\varepsilon^{-1}$ . After decoding, the output is polynomial in  $\varepsilon$ , with the desired answer as its constant term. Bini's standard interpolation argument [Bin80] removes the parameter at the end; see Lemma 2.4.

## PDF page 4

Figure 1: The telescoping sum before and after adding εQ, shown for c = a + 2b − 1. The b highlighted coefficients of εzbAQ fill the zero gap; its remaining coefficients can overlap the endpoint products.

The coefficients at positions a−1, . . . , a+b−2 of εAQ, shifted by z b , lie entirely in the gap. Dividing them by ε recovers these coefficients of AQ exactly; we call this operation the middle product, denoted Mida,b, or simply Mid.[2](#page-3-0) For the full products, use the same successive decoder as before and reduce modulo ε: every contribution from Q vanishes. Our so-called same-left primal packing therefore computes

$$\underbrace{(AP_i)_{i=1}^{c+1}}_{c+1 \text{ full products}} \underbrace{([z^k](AQ))_{k=a-1}^{a+b-2}}_{1 \text{ middle product}} \pmod{\varepsilon}.$$

Reduction modulo ε means taking the constant coefficient of the fully decoded result. The only division by ε is applied to the middle output, which is divisible by ε, so no negative powers remain. Thus we compute c + 2 polynomial-product outputs modulo ε using c multiplications, with only one extra coefficient in each encoded right polynomial.

The (c + 1)-for-c saving alone is offset by the increased input lengths; the additional middle product provides the improvement. (Introducing ε also has a cost, but its degree is only one here. We use a single formal parameter throughout, which Bini's standard technique (Lemma [2.4\)](#page-10-0) removes at the end without affecting the exponent bound. We can thus ignore this cost in the discussion below.)

More concretely, to see the gain and its cost, take a = b = L ≥ 3 and c = 3L. The encoded polynomials then have length L + 1 = (1 + 3/c)L. In return, c source products provide c + 1 full outputs and one middle output, giving an output-count gain of (c + 2)/c = 1 + 2/c. (As we shall see below, we can amplify this gain multiplicatively by applying the same method in multiple variables.)

Exchanging the roles in a packing. A polynomial product is linear in either input when the other is fixed. Write its shape as P = (I,J , K), the allowed monomials in the left input, right input, and output, which we call roles 1, 2, 3. Exchanging two roles gives

$$P^{12} = (\mathcal{J}, \mathcal{I}, \mathcal{K}),$$

$$P^{23} = (\mathcal{I}, \mathcal{K}^{-1}, \mathcal{J}^{-1}),$$

$$P^{13} = (\mathcal{K}^{-1}, \mathcal{J}, \mathcal{I}^{-1}),$$

<sup>2</sup> In the formal proof and the tensor formulas below, we shift the right-input and output exponents of the middle product by −(a + b − 2). This only relabels coefficients and leaves the left input unchanged.

## PDF page 5

where  $S^{-1} = \{u^{-1} : u \in S\}$  inverts monomial labels, so  $z^k$  becomes  $z^{-k}$ . These inverses preserve the multiplication relation: uv = w becomes  $uw^{-1} = v^{-1}$  or  $w^{-1}v = u^{-1}$ .

For a packing with independent inputs, applying the same exchange to every target and source gives another such packing with the same counts and the same exactness or validity modulo  $\varepsilon$ . The exchange (12) swaps the input roles; the input–output exchanges follow from the standard transposition principle [BCS97, Chapter 13]. The exchange (23) also preserves the same-left requirement because it keeps the left-input role fixed. We call this exchange duality, write  $\hat{P} = P^{23}$ , and recover the original product by applying it twice. We next observe that<sup>3</sup>

$$\operatorname{Full}_{a,b}^{23} = \operatorname{Mid}_{a,b}$$
.

Thus our primal packing gives a dual same-left packing, modulo  $\varepsilon$ , of c+1 middle products and one full product at lengths a, b, using c middle products at lengths a, b+1.

Amplifying the gain: Multivariate Packing. Running the primal and dual packings side by side gives c+2 full and c+2 middle outputs from c full and c middle source products. Their counts add, so the gain remains 2(c+2)/(2c) = (c+2)/c. To multiply the gain, we move to multivariate polynomials and apply the packings in separate variables. In two variables x, y, one primal step in x and one dual step in y give  $(c+2)^2$  outputs from  $c^2$  source products; continuing in additional variables multiplies the gain further. To see why, start with a common left polynomial A(x,y) of length a in each variable and  $(c+2)^2$  independent right polynomials  $B_1(x,y), B_2(x,y), \ldots$  Arrange the right polynomials in a  $(c+2) \times (c+2)$  table, writing  $B_{i,j}$  for the polynomial in row i and column j. We want coefficients of each product  $AB_{i,j}$ . For rows  $1, \ldots, c+1$ , we want Full in x; for the last row, Mid in x. For columns  $1, \ldots, c+1$ , we want Mid in y; for the last column, Full in y. Each  $B_{i,j}$  has length b in a variable where we want Full and length a+b-1 where we want Mid. Figure 2 shows every row and column for c=4. For example, each of the  $(c+1)^2$  upper-left

Figure 2: The bivariate construction for c=4. Each original column contains five Full inputs and one Mid input in x; each original row contains five Mid inputs and one Full input in y. After encoding, compute the sixteen products  $AV_{r,s}$ , Full in x and Mid in y, at the longer source lengths. Decode in y and then in x to recover all thirty-six requested outputs modulo  $\varepsilon$ .

<sup>&</sup>lt;sup>3</sup>Formally, this relies on the coefficient shift noted in footnote 2.

## PDF page 6

products requests [x ky ℓ ](ABi,j ) for 0 ≤ k < a + b − 1 and a − 1 ≤ ℓ < a + b − 1; its right input has lengths (b, a + b − 1). Every column supplies the c + 1 full-range inputs and one middle-range input needed by the primal packing in x. Every row supplies the c + 1 middle-range inputs and one full-range input needed by the dual packing in y.

As above, take c ≥ a + 2b − 1. In each column, apply the primal encoder in x, viewing the coefficients as polynomials in y. Within each column, all inputs have the same y-length bound. The encoder takes linear combinations of their x-coefficients with weights independent of y, so this bound is preserved. This leaves c rows, each still containing the required c + 1 Mid inputs and one Full input in y. In each resulting row, apply the dual encoder in y, viewing the coefficients as polynomials in x. We now have a c × c table of encoded right polynomials, each of length b + 1 in x and a + b in y. Multiply each by A, computing all x-coefficients and the y-coefficients at exponents a − 1, . . . , a + b − 1. Apply the dual decoder in y, then the primal decoder in x.

Encoding in x and then in y, computing the source products, and decoding in reverse order recovers all the requested outputs modulo ε. This follows by applying the correctness of the two univariate packings along their separate coefficient indices.

We therefore recover (c + 2)<sup>2</sup> outputs from c 2 source products. Continuing this process in additional variables raises the univariate compression rate to higher powers. Use 2d variables z1, . . . , z2d, applying the primal packing in the first d and the dual packing in the last d. Encode in each variable, compute the resulting products, and decode in reverse order. This gives (c + 2)2<sup>d</sup> outputs from c 2d source products, an output-to-source count ratio of ((c + 2)/c) 2d . Accounting also for the longer source polynomials gives the compression rate defined below.

However, there is one issue: after the above operations, the source products are all Full in the first d variables and Mid in the last d, whereas the recovered outputs can have different numbers of variables with Full and Mid requirements. Write P ⊗ Q for combining two product shapes on separate variable lists, and P ⊗d for d copies. Put

$$T_{a,b} = (\operatorname{Full}_{a,b} \otimes \operatorname{Mid}_{a,b})^{\otimes d}.$$

The sources have this form at the longer source lengths. To ensure that source computations and target computations have the same "shape", only keep targets with Full in exactly d variables and Mid in the other d, so their shapes agree with Ta,b up to renaming variables. We refer to such products as balanced. For example, in the two-variable table, the yellow and green outputs require Full in both variables or Mid in both, respectively, so they do not qualify. The (c + 1)<sup>2</sup> blue outputs and the single purple output have one of each: 26 of the 36 outputs when c = 4. With 2d variables, we recover at least

$$\frac{(c+2)^{2d}}{d+1}$$

outputs of this shape.[4](#page-5-0) Thus requiring this common shape costs at most a factor d+1 in compression. (Note that even in a balanced product, the Full and Mid requirements may be assigned to different variables; the next step lets us deal with this.)

<sup>4</sup>To see why, consider the following equivalent counting question. Form a word whose first d letters are chosen from {F1, . . . , Fc+1, M} and whose last d letters are chosen from {F, M1, . . . , Mc+1}. All F-letters have type Full and all M-letters have type Mid; subscripts distinguish different letters of the same type. How many words contain exactly d letters of each type? Cauchy–Schwarz gives at least (c + 2)<sup>2</sup><sup>d</sup> /(d + 1) such words; see Claim [3.3.](#page-14-0)

## PDF page 7

Removing the same-left restriction. So far, the same-left polynomial packing (SL-PP) computes w retained targets sharing one left input A. Index them by i = 0, ..., w - 1. We now want independent pairs  $A_i, B_i$ . Write each right input as

$$B_i = [B_{i,0} \cdots B_{i,w-1}],$$

where each  $B_{i,j}$  is a scalar polynomial and the brackets concatenate them into a polynomial with row-vector coefficients of length w. The entries of each  $B_i$  are all multiplied by the same scalar polynomial  $A_i$ . We batch the  $A_i$  into one auxiliary univariate polynomial  $A(\xi)$  satisfying  $A(i) = A_i$ . For each i, encode the column blocks  $B_{i,j}$  in a univariate polynomial  $B'_i(\xi)$  satisfying  $B'_i(i+\varepsilon j) = B_{i,j}$ . Both encodings have degree at most w-1, so the requested coefficients of  $A(\xi)B'_i(\xi)$  are polynomials of degree at most 2w-2 in  $\xi$ . We recover these polynomials by interpolation from 2w-1 common evaluation points. Fix one such point k. We need the requested coefficients of the products  $A(k)B'_0(k),\ldots,A(k)B'_{w-1}(k)$ . Their right inputs differ, but their left input is the single value A(k) of the polynomial encoding all the  $A_i$ . Thus one application of the same-left packing computes all these products' requested coefficients modulo  $\varepsilon$ . We repeat this for each of the 2w-1 evaluation points; A(k) may change between applications.

The points  $i + \varepsilon j$  were chosen for two reasons. They are distinct, allowing  $B'_i$  to take the independently prescribed values  $B_{i,j}$ , but they are all congruent to i modulo  $\varepsilon$ . Thus they distinguish the right inputs while keeping the left input equal to  $A_i$  modulo  $\varepsilon$ , since  $A(i) = A_i$ . Evaluating the recovered coefficient polynomials at these points therefore gives the requested coefficients of  $A_i B_{i,j}$  modulo  $\varepsilon$ .<sup>5</sup> Concatenating these output blocks recovers the requested coefficients of  $A_i B_i$  for each i. (OpenAI [Ope26a] proves a related result using finite Fourier projection followed by scaling variables by powers of  $\varepsilon$  to eliminate mismatched labels.)

At each interpolation point, all  $c^{2d}$  source products share the same left polynomial, so we concatenate their right inputs into a single row. The resulting packing computes w targets with w columns using 2w-1 sources with  $c^{2d}$  columns. For sufficiently large d,  $w > c^{2d}$ , giving the desired reduction in the column dimension.

The left inputs are now independent, so we can rename variables separately in each target to put all targets in the common form  $T_{a,b}$ . To obtain a recursive matrix-multiplication algorithm, we still need to reduce the row and inner dimensions.

A Strassen-like identity. To provide the other dimension reductions, we now tensor the column reduction with two role-exchanged copies: exchanging the inputs gives a row reduction, and exchanging the left input with the output gives an inner-dimension reduction. Their tensor product reduces all three matrix dimensions simultaneously.

The resulting shape is

$$Q_{a,b} = T_{a,b} \otimes T_{a,b}^{12} \otimes T_{a,b}^{13}.$$

This step reduces all three matrix dimensions, but it still increases only the polynomial-length parameter b. Keeping a fixed while b grows would eventually cancel the asymptotic saving. We therefore need a way to increase a as well.

For Full, exchanging the lengths a and b is exactly exchanging the two input roles. Consequently, in the combined product  $Q_{a,b}$ , this exchange merely reorders the factors, which amounts to renaming

<sup>&</sup>lt;sup>5</sup>The formal proof replaces the original packing's parameter by  $\varepsilon^w$ , ensuring that divisions by  $\varepsilon$  in the right-input encoding leave the error divisible by  $\varepsilon$ .

## PDF page 8

polynomial variables.<sup>6</sup> More generally, the gadget permits an integer shift  $t \ge 1$ , increasing the source length from b to b+t, whenever  $ct \ge a+2b-1$ . Thus, after increasing b, we can exchange the two parameters by renaming variables and apply the construction again. Starting with equal lengths a = b = L, apply one step to increase b to L' = L + t.<sup>7</sup> Rename the resulting product using this symmetry, then apply the step again:

$$Q_{L,L} \longrightarrow Q_{L,L'} \xrightarrow{\text{rename variables}} Q_{L',L} \longrightarrow Q_{L',L'}.$$

The first and last arrows reduce all three matrix dimensions; the middle arrow only renames variables. Together these two steps form a round, increasing both polynomial lengths from L to L'. Its sources have the same equal-length form as its targets, so rounds can be repeated.

The resulting product is ordinary matrix multiplication at a=b=1, and at a=b=L can be computed using  $O(L^{6d})$  matrix multiplications. For each fixed integer  $c \geq 2$ , choosing sufficiently many variables and rounds gives any exponent strictly above

$$\frac{3}{2} \frac{\log(1 + 3/(c - 1))}{\log(1 + 2/c)}.$$

This threshold tends to 9/4 as  $c \to \infty$ , as shown in the application of Theorem 4.3 in the proof of Corollary 4.4. After finitely many rounds, block recursion and interpolation (to remove  $\varepsilon$ , as in [Bin80]) give a fixed exact rational identity with this saving. Clearing its denominators and applying ordinary block recursion gives our integer-arithmetic algorithm.

## 2 Polynomial packing

We here introduce our notion of polynomial packing, and show some simple ways of composing them. We start by recalling some standard notation.

**Polynomials and their coefficients.** We use polynomials with matrix coefficients over a fixed field of characteristic zero; scalar coefficients are the  $1 \times 1$  case. An ordinary univariate polynomial has length a if its degree is less than a. For every integer k, we write  $[z^k]A$  for the coefficient of  $z^k$  in A, which is zero when that monomial is absent. We represent a polynomial of length a by its a coefficients at exponents  $0, \ldots, a-1$ , including zero coefficients.

We also allow monomials  $u = z_1^{i_1} \cdots z_m^{i_m}$  with integer exponents  $i_1, \dots, i_m \in \mathbb{Z}$ , and finite linear combinations of such monomials. We write [u]A for the coefficient of u in A. The constant monomial is 1.

For sets of monomials  $\mathcal{I}, \mathcal{J}$ , write

$$\mathcal{I}\mathcal{J} = \{uv : u \in \mathcal{I}, \ v \in \mathcal{J}\}, \qquad \mathcal{I}^{-1} = \{u^{-1} : u \in \mathcal{I}\}.$$

We use  $\prod_i \mathcal{I}_i$  for the iterated set product.

A permutation  $\pi$  of  $\{1,\ldots,m\}$  acts on monomials by replacing each variable  $z_i$  with  $z_{\pi(i)}$ :

$$\pi(z_1^{e_1}\cdots z_m^{e_m}) = z_{\pi(1)}^{e_1}\cdots z_{\pi(m)}^{e_m}.$$

For a set of monomials, define  $\pi(\mathcal{I}) = \{\pi(u) : u \in \mathcal{I}\}.$ 

<sup>&</sup>lt;sup>6</sup>For example,  $\operatorname{Mid}_{a,b}^{13} = (\operatorname{Full}_{a,b}^{23})^{13} = (\operatorname{Full}_{a,b}^{12})^{23} = \operatorname{Mid}_{b,a}$ , so the Mid factor in  $T_{a,b}$  pairs with the one in  $T_{a,b}^{13}$ .

For  $c \ge 2$ , take  $t = \lceil (3L-1)/(c-1) \rceil$ . Then  $ct \ge 3L+t-1$ , so the shift condition holds at both (a,b) = (L,L) and (L+t,L); moreover,  $L' \le (1+3/(c-1))L+1$ .

## PDF page 9

**Linear maps.** A linear map on coefficient lists takes fixed scalar linear combinations of their entries. It is represented by a matrix E, and we write E(x) = Ex. For matrix coefficients, the coordinates are their scalar entries. Coefficient extraction, shifts, matrix transposition, and rearranging or concatenating matrix blocks are linear operations.

#### 2.1 Selected matrix-polynomial products

Our computations multiply two matrix polynomials with prescribed allowed monomials and retain a prescribed set of product coefficients.

**Definition 2.1** (Selected matrix-polynomial product). Let  $m \geq 1$ , put  $\mathbf{z} = (z_1, \dots, z_m)$ , and let  $\mathcal{I}, \mathcal{J}, \mathcal{K}$  be finite sets of monomials in  $\mathbf{z}$  with integer exponents. For positive integers p, q, r, the inputs are

$$A(\mathbf{z}) = \sum_{u \in \mathcal{I}} A_u u, \qquad B(\mathbf{z}) = \sum_{v \in \mathcal{J}} B_v v,$$

where  $A_u = [u]A$  and  $B_v = [v]B$  are arbitrary matrices of sizes  $p \times q$  and  $q \times r$ , respectively. Coefficients outside  $\mathcal{I}, \mathcal{J}$  are zero. The selected matrix-polynomial product  $\operatorname{Prod}_{\mathcal{I},\mathcal{J},\mathcal{K}}[p,q,r]$  returns


$$\operatorname{Prod}_{\mathcal{I},\mathcal{J},\mathcal{K}}[p,q,r](A,B) = \sum_{w \in \mathcal{K}} [w](AB) w. \tag{1}$$

Its output coefficients have size  $p \times r$ . We also represent the output by its coefficient list indexed by  $\mathcal{K}$  in a fixed order. We call  $P = (\mathcal{I}, \mathcal{J}, \mathcal{K})$  its *shape*, and write P[p, q, r] for the corresponding selected product. The monomial sets are independent of p, q, r, and we omit these dimensions when they are clear from context.

Ordinary matrix multiplication is the case  $\mathcal{I} = \mathcal{J} = \mathcal{K} = \{1\}$ . At the other extreme, taking matrix dimensions [1,1,1] and  $\mathcal{K} = \mathcal{I}\mathcal{J}$  gives ordinary scalar polynomial multiplication.

Role exchanges and duality. We call the left input, right input, and output roles 1, 2, 3, respectively. A role exchange swaps two of these roles. Input monomials u, v contribute to an output monomial w when uv = w. Exchanging an input with the output inverts both monomial labels: the relation becomes  $uw^{-1} = v^{-1}$  or  $w^{-1}v = u^{-1}$ . The matrix dimensions follow the shared indices: p links the left input and output, q links the two inputs, and r links the right input and output. Thus the three exchanges are

$$(\operatorname{Prod}_{\mathcal{I},\mathcal{J},\mathcal{K}}[p,q,r])^{12} = \operatorname{Prod}_{\mathcal{J},\mathcal{I},\mathcal{K}}[r,q,p],$$

$$(\operatorname{Prod}_{\mathcal{I},\mathcal{J},\mathcal{K}}[p,q,r])^{23} = \operatorname{Prod}_{\mathcal{I},\mathcal{K}^{-1},\mathcal{J}^{-1}}[q,p,r],$$

$$(\operatorname{Prod}_{\mathcal{I},\mathcal{J},\mathcal{K}}[p,q,r])^{13} = \operatorname{Prod}_{\mathcal{K}^{-1},\mathcal{J},\mathcal{I}^{-1}}[p,r,q].$$

We call  $P^{23}$  the dual of P, written  $\widehat{P}$ ; it keeps the left support unchanged. For successive exchanges,  $P^{\sigma}$ ,  $\sigma \in S_3$ , denotes the corresponding permutation of  $(\mathcal{I}, \mathcal{J}, \mathcal{K}^{-1})$ , moving the support in position i to position  $\sigma(i)$ , with the resulting third support inverted to obtain the output support. Matrix dimensions are permuted by the exchanges above. Successive exchanges satisfy  $(P^{\sigma})^{\tau} = P^{\tau\sigma}$  for  $\sigma, \tau \in S_3$ ; in particular,  $\widehat{\widehat{P}} = P$ .

## PDF page 10

Full and middle products. Throughout the polynomial constructions, write s = a + b − 1. For positive integers a, b, define the univariate full-product shape by

$$\operatorname{Full}_{a,b} := \left( \{ z^i : 0 \le i < a \}, \ \{ z^j : 0 \le j < b \}, \ \{ z^k : 0 \le k < a + b - 1 \} \right).$$

Define the middle-product shape as its dual:


$$\operatorname{Mid}_{a,b} := \widehat{\operatorname{Full}}_{a,b}.$$
 (2)

Attaching matrix dimensions [p, q, r] gives the selected products ProdI,<sup>J</sup> ,K[p, q, r] with the supports in the following table:

$$\begin{array}{|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c$$

Full returns all s coefficients of AB; Mid returns [z 1−b+j ](AQ) for 0 ≤ j < b, in that order. This is a shifted convention for the usual middle product [\[BLS03,](#page-20-6) Section 4].

#### 2.2 Packings and same-left packings

We are now ready to state our definition of polynomial packing, which formalizes how to "pack" a list of selected matrix-polynomial products into another list using linear operations.

Definition 2.2 (Polynomial packing). Let T = (Ti) and S = (S<sup>j</sup> ) be finite lists of selected products. An exact polynomial packing (PP) of T using S consists of rational linear maps EL, E<sup>R</sup> from the target left- and right-input coefficient lists to the corresponding source input lists, and a rational linear decoding map D from source output lists to target output lists. For all allowed target inputs A = (Ai), B = (Bi), they satisfy


$$D\Big(\big(S_j((E^L(A))_j, (E^R(B))_j)\big)_j\Big) = \big(T_i(A_i, B_i)\big)_i.$$
(3)

The left-hand side is the output of the packing; its difference from the target output is the error. When all targets and sources have the same left polynomial space, a same-left polynomial packing (SL-PP) requires the identity only when all A<sup>i</sup> = A, and requires the left encoder to copy A:

$$(E^L(A,...,A))_j = A$$
 for every source  $j$ .

A packing modulo ε allows the three maps to have coefficients in Q[ε, ε−<sup>1</sup> ] and adds an error εRε(A, B) to the right-hand side of [\(3\)](#page-9-0), where R<sup>ε</sup> is polynomial in ε and the scalar input entries.

Effort and Compression Rate. For a shape P = (I,J , K) with nonempty supports, let a<sup>k</sup> be the largest exponent of z<sup>k</sup> in I minus the smallest, plus one (i.e., the length of the exponent range). Define b<sup>k</sup> and h<sup>k</sup> in the same way using J and K. We define a notion of "effort" for the selected product, as follows:


$$e_k = \min\{a_k + b_k - 1, \ a_k + h_k - 1, \ b_k + h_k - 1\},$$

$$\text{eff}(P) = \prod_{k=1}^m e_k, \qquad \text{eff}(P[p, q, r]) = pqr \, \text{eff}(P).$$
(4)

## PDF page 11

If a support is empty, set the effort to zero. For Full and Mid, the three range lengths are (a, b, s) and (a, s, b), where s = a + b - 1. In both cases  $e_1 = s$ , so their effort is spqr. The compression rate of a packing is its total target effort divided by its total source effort, i.e.  $\sum_{j=\text{eff}(S_j)}^{seff(T_i)}$ , when the denominator is positive.

The above notion of effort is motivated by the following standard result, showing that effort bounds the number of scalar multiplications needed to compute the product. To formalize this, we consider the notion of a rational bilinear algorithm [BCS97, Chapter 14]. A map F admits such an algorithm using r scalar multiplications if there exist scalar-valued rational linear maps  $\ell_{\nu}, m_{\nu}$  and fixed outputs  $W_{\nu}$  with rational coefficients such that, for all allowed inputs  $A, B, F(A, B) = \sum_{\nu=1}^{r} \ell_{\nu}(A)m_{\nu}(B)W_{\nu}$ . An algorithm modulo  $\varepsilon$  allows coefficients in  $\mathbb{Q}[\varepsilon, \varepsilon^{-1}]$  and returns  $F(A, B) + \varepsilon R_{\varepsilon}(A, B)$ , where  $R_{\varepsilon}$  is polynomial in  $\varepsilon$  and the scalar input entries. For selected products, a bilinear algorithm using r scalar multiplications is precisely a PP with r scalar multiplication sources; the same correspondence holds modulo  $\varepsilon$ .

**Lemma 2.3** (Evaluation bound; cf. [BLS03, Section 4]). Every selected product P admits an exact rational bilinear algorithm using at most eff(P) scalar multiplications.

We also recall how interpolation removes the formal parameter, following Bini [Bin80]. For completeness, we give a proof in Appendix A.3.

**Lemma 2.4** (Bini's approximate-to-exact conversion [Bin80]). For each integer  $s \ge 1$ , let  $F_s(A, B) = AB$  for  $A, B \in \mathbb{Q}^{s \times s}$ . Let  $v \ge 2$ ,  $r \ge 1$  be integers and  $\tau \in \mathbb{R}$ . If  $F_v$  admits a rational bilinear algorithm modulo  $\varepsilon$  using  $r < v^{\tau}$  scalar multiplications, then there exists an integer  $V \ge 2$  such that  $F_V$  admits an exact rational bilinear algorithm using fewer than  $V^{\tau}$  scalar multiplications.

**Useful properties of packing.** Polynomial packings are special cases of bilinear algorithms [BCS97, Chapters 14–15] and inherit some of their useful properties, which we recall here. For completeness, we provide the standard proofs in Appendix A.2.

Discarding unneeded outputs and adding zero inputs let us match the sizes of successive packings. Repeating a packing lets us process several complete batches.

Observation 2.5 (Elementary operations). In a PP, we may zero-pad source matrices, delete targets, or add unused sources. For every integer  $k \geq 1$ , repeating a packing k times multiplies both counts by k and preserves its compression rate when defined. These operations preserve exactness or validity modulo  $\varepsilon$ . Deleting targets while keeping the source list fixed also preserves SL-PPs.

**Tensoring.** We recall the tensoring operator, specialized to our selected products.

**Definition 2.6** (Tensor product of selected products). When tensoring shapes, we first rename their variables into disjoint lists. Let

$$P = \operatorname{Prod}_{\mathcal{I}, \mathcal{J}, \mathcal{K}}[p, q, r], \qquad P' = \operatorname{Prod}_{\mathcal{I}', \mathcal{J}', \mathcal{K}'}[p', q', r']$$

be selected products in disjoint variable lists  $\mathbf{z}$  and  $\mathbf{z}'$ . Define the tensor product by

$$P \otimes P' := \operatorname{Prod}_{\mathcal{II'}, \mathcal{JJ'}, \mathcal{KK'}}[pp', qq', rr'].$$

Disjoint variable lists ensure that each product monomial uniquely determines its two factors. Tensoring with ordinary matrix multiplication multiplies the matrix dimensions and leaves the polynomial supports unchanged.

## PDF page 12

**Lemma 2.7** (Tensoring packings [BCS97, Chapters 14–15]). Suppose PPs pack  $(T_i)_{i=1}^m$  using  $(S_j)_{j=1}^n$ , and  $(T_k')_{k=1}^{m'}$  using  $(S_\ell')_{\ell=1}^{n'}$ . Then there exists a PP with mm' targets and nn' sources,

$$(T_i \otimes T'_k)_{i,k}$$
 using  $(S_j \otimes S'_\ell)_{j,\ell}$ .

Exactness or validity modulo  $\varepsilon$  is preserved. If the outputs of the two packings have degrees at most  $d_{\varepsilon}, d'_{\varepsilon}$  in  $\varepsilon$ , respectively, the output of the combined packing has degree at most  $d_{\varepsilon} + d'_{\varepsilon}$ . The same holds for SL-PPs. For all selected products P, P',


$$\operatorname{eff}(P \otimes P') = \operatorname{eff}(P)\operatorname{eff}(P'). \tag{5}$$

Consequently, tensoring multiplies compression rates.

**Role exchanges.** We recall the standard transposition principle for bilinear algorithms [BCS97, Chapter 13].

**Lemma 2.8** (Role exchanges for packings). A PP of  $(T_i)_{i=1}^m$  using  $(S_j)_{j=1}^n$  gives, for every permutation  $\sigma \in S_3$  of the three roles, a PP of

$$(T_i^{\sigma})_{i=1}^m$$
 using  $(S_j^{\sigma})_{j=1}^n$ .

The counts, the effort of each product, and exactness or validity modulo  $\varepsilon$  are preserved. For  $\sigma = (23)$ , the same conclusion holds for SL-PPs.

Composition. We can replace each source computation by another packing.<sup>8</sup>

**Lemma 2.9** (Composition [BCS97, Chapters 14–15]). PPs of  $(T_i)_{i=1}^m$  using  $(S_j)_{j=1}^n$  and of  $(S_j)$  using  $(R_k)_{k=1}^{\ell}$  give a PP of  $(T_i)$  using  $(R_k)$ , with m targets and  $\ell$  sources. Exactness or validity modulo  $\varepsilon$  is preserved. If all three lists have positive total effort, the compression rate of the composed packing is the product of the two compression rates.

**Isomorphism.** Two shapes are *isomorphic*, written  $P \cong Q$ , if they differ only by renaming polynomial variables. Formally,  $(\mathcal{I}, \mathcal{J}, \mathcal{K}) \cong (\mathcal{I}', \mathcal{J}', \mathcal{K}')$  if a permutation  $\pi$  of the variables satisfies

$$(\mathcal{I}',\mathcal{J}',\mathcal{K}')=(\pi(\mathcal{I}),\pi(\mathcal{J}),\pi(\mathcal{K})).$$

We use the same notation for selected products with the same matrix dimensions and isomorphic shapes.

**Lemma 2.10** (Isomorphism). Isomorphism is an equivalence relation. For all shapes P, Q, R, P', Q' and  $\sigma \in S_3$ ,

$$(P \otimes Q) \otimes R \cong P \otimes (Q \otimes R), \quad P \otimes Q \cong Q \otimes P,$$
  
 $(P \otimes Q)^{\sigma} \cong P^{\sigma} \otimes Q^{\sigma}.$ 

If  $P \cong Q$ , then  $P^{\sigma} \cong Q^{\sigma}$ ; if also  $P' \cong Q'$ , then  $P \otimes P' \cong Q \otimes Q'$ . Replacing any target or source of a PP by an isomorphic selected product preserves the counts and exactness or validity modulo  $\varepsilon$ . Applying one common variable renaming to all tasks also preserves SL-PPs.

<sup>&</sup>lt;sup>8</sup>We use  $(f \circ g)(x) = f(g(x))$ : apply g first, then f.

## PDF page 13

## 3 Constructing polynomial packings

We construct the primal and dual packings, combine them on separate variables, and then remove the same-left requirement.

#### 3.1 The primal and dual gadgets

Our first packing extends the three-for-one gadget of [Ope26a, Lemma 4.2]. For  $ct \ge a + 2b - 1$ , it computes c + 1 full products and one middle product from c full products with t additional coefficients in each source right input.

**Theorem 3.1** (Primal packing). For all integers  $a, b, c, t, p, q, r \ge 1$  with  $ct \ge a + 2b - 1$ , there exists an SL-PP modulo  $\varepsilon$  of c + 1 copies of  $Full_{a,b}[p,q,r]$  and one middle product  $Mid_{a,b}[p,q,r]$  using c copies of  $Full_{a,b+t}[p,q,r]$ .

*Proof.* We are given A of length a, polynomials  $P_1, \ldots, P_{c+1}$  of length b, and Q supported on  $\{z^j: 1-s \leq j \leq 0\}$ . Set  $\widetilde{Q}=z^{s-1}Q$ , which has length s. We will encode only the right inputs, multiply the encoded polynomials by the unchanged A, and recover the requested coefficients from these products.

**Encoding procedure.** Since  $ct \ge s + b > s$ , we can split the coefficient list of  $\widetilde{Q}$  into c consecutive blocks of length t, padding with zeros:

$$Q^{(j)}(z) = \sum_{v=0}^{t-1} [z^{t(j-1)+v}] \widetilde{Q} z^{v}, \qquad \widetilde{Q}(z) = \sum_{j=1}^{c} z^{t(j-1)} Q^{(j)}(z).$$

For  $1 \leq j \leq c$ , set

$$E_j = P_j - z^t P_{j+1} + \varepsilon z^b Q^{(j)}.$$

The first two terms combine adjacent right inputs using a shift of t. The last term places one block of  $\varepsilon \widetilde{Q}$  in positions  $b, \ldots, b+t-1$ . All three terms have degree less than b+t, so each  $E_j$  is a valid right input to  $\operatorname{Full}_{a,b+t}$ .

Compute the c full source products  $W_j = AE_j$ , each of length s + t.

**Decoding procedure.** From these products, form the following telescoping sum:


$$W = \sum_{j=1}^{c} z^{t(j-1)} W_{j}$$

$$= \sum_{j=1}^{c} z^{t(j-1)} A P_{j} - \sum_{j=1}^{c} z^{tj} A P_{j+1} + \varepsilon z^{b} A \sum_{j=1}^{c} z^{t(j-1)} Q^{(j)}$$

$$= A P_{1} + \varepsilon z^{b} A \widetilde{Q} - z^{ct} A P_{c+1}.$$
(6)

**Recover the middle product.** The first endpoint product  $AP_1$  has no coefficients at exponents s or above. The last endpoint product  $z^{ct}AP_{c+1}$  has no coefficients below  $ct \geq s + b$ . Thus neither contributes at exponents  $s, \ldots, s + b - 1$ . For  $0 \leq k < b$ , we obtain

$$\varepsilon^{-1}[z^{s+k}]W = [z^{a-1+k}](A\widetilde{Q}) = [z^{1-b+k}](AQ).$$

These are exactly the *b* coefficients of  $Mid_{a,b}(A,Q)$ .

## PDF page 14

**Recover the full products.** First take the first s coefficients of W:

$$Z_1 = \sum_{k=0}^{s-1} [z^k] W z^k.$$

Equation (6) gives  $Z_1 \equiv AP_1 \pmod{\varepsilon}$ : the final endpoint product does not reach this range, and the contribution from  $\widetilde{Q}$  is divisible by  $\varepsilon$ .

Once  $Z_j$  is known, subtract  $W_j$ , discard the first t coefficients, and take the next s coefficients. In formulas, define the length-s polynomial  $Z_{j+1}$  by

$$[z^k]Z_{j+1} = [z^{k+t}](Z_j - W_j), \qquad 0 \le k < s, \quad 1 \le j \le c.$$

To verify this step, suppose  $Z_j \equiv AP_j \pmod{\varepsilon}$ . Then

$$Z_j - W_j = Z_j - AP_j + z^t AP_{j+1} - \varepsilon z^b AQ^{(j)}$$
  

$$\equiv z^t AP_{j+1} \pmod{\varepsilon}.$$

Thus  $Z_{j+1} \equiv AP_{j+1} \pmod{\varepsilon}$ , and induction gives  $Z_j \equiv AP_j \pmod{\varepsilon}$  for all  $1 \leq j \leq c+1$ .

The encoder and decoder are linear with coefficients in  $\mathbb{Q}[\varepsilon, \varepsilon^{-1}]$ . The  $Z_j$  are polynomial in  $\varepsilon$ , and the middle output is exact, so these formulas give the required packing modulo  $\varepsilon$ .

For c = 1 and t = a + 2b - 1, this specializes to the three-for-one degeneration of [Ope26a, Lemma 4.2].

#### 3.2 Amplifying compression through multiple variables

We next pair a packing with its dual using Lemma 2.8 and tensor the result to amplify the compression rate. For  $d \ge 1$ , let


$$T_{a,b}^d := (\operatorname{Full}_{a,b} \otimes \operatorname{Mid}_{a,b})^{\otimes d}. \tag{7}$$

When d is clear from context, we write  $T_{a,b} = T_{a,b}^d$ .

Tensoring a packing with its dual squares its compression rate. Taking d tensor copies of the result raises the original rate to the power 2d. Retaining only targets with equally many Full and Mid factors loses at most a factor d+1, so an initial compression rate greater than one can be amplified exponentially.

**Lemma 3.2** (Same-left amplification). Let  $d, m, n, a, b, b', p, q, r \ge 1$  be integers. Suppose an SL-PP packs m targets, each Full<sub>a,b</sub>[p, q, r] or Mid<sub>a,b</sub>[p, q, r], using n copies of Full<sub>a,b'</sub>[p, q, r]. Let


$$u = n^{2d}, \qquad w = \left\lceil \frac{m^{2d}}{d+1} \right\rceil. \tag{8}$$

Then there exist shapes  $U_i \cong T_{a,b}$  and an SL-PP of

$$(U_i[(pq)^d, (pq)^d, r^{2d}])_{i=1}^w$$

using u copies of

$$T_{a,b'}[(pq)^d, (pq)^d, r^{2d}].$$

Exactness or validity modulo  $\varepsilon$  is preserved.

## PDF page 15

We first show a simple counting fact providing a lower bound on how many products we can retain.

Claim 3.3 (Counting words by type). Let f, g ≥ 0 and d ≥ 1 be integers, with m = f + g ≥ 1, and put

$$\mathcal{P} = \{\mathsf{F}_1, \dots, \mathsf{F}_f, \mathsf{M}_1, \dots, \mathsf{M}_g\},\$$
  
$$\mathcal{D} = \{\mathsf{F}_1, \dots, \mathsf{F}_g, \mathsf{M}_1, \dots, \mathsf{M}_f\}.$$

Every F-letter has type Full and every M-letter has type Mid. Let M<sup>d</sup> be the number of words whose first d letters lie in P, whose last d letters lie in D, and which contain exactly d letters of each type. Then

$$M_d \ge \frac{m^{2d}}{d+1}.$$

Proof. For 0 ≤ h ≤ d, a first half with exactly h Mid letters can be chosen in

$$N_h = \binom{d}{h} g^h f^{d-h}$$

ways: choose the h Mid positions, fill each with one of the g Mid letters in P, and fill each remaining position with one of its f Full letters.

To obtain d letters of each type overall, the second half must have exactly h Full letters. Since D has g Full letters and f Mid letters, it has the same N<sup>h</sup> choices. Each of these can follow any of the N<sup>h</sup> first halves. Thus

$$M_d = \sum_{h=0}^d N_h^2 \ge \frac{\left(\sum_{h=0}^d N_h\right)^2}{d+1} = \frac{(f+g)^{2d}}{d+1} = \frac{m^{2d}}{d+1}$$

where the inequality follows from Cauchy–Schwarz, the next equality from the binomial theorem, and the final equality from m = f + g.

Proof of Lemma [3.2.](#page-13-0) Apply Lemma [2.8](#page-11-1) with σ = (23) to obtain the dual packing. Tensor the original packing with its dual, then tensor d copies of the result. The dual has matrix dimensions [q, p, r], so pairing gives [pq, pq, r<sup>2</sup> ] and the d tensor copies give [(pq) d ,(pq) d , r2<sup>d</sup> ]. By Lemma [2.7,](#page-11-2) the result is an SL-PP with m2<sup>d</sup> targets and n 2d sources of shape Ta,b′ at these dimensions, preserving exactness or validity modulo ε. Its targets are indexed by pairs of length-d words from the original target list and its dual. Since Full and Mid are each other's duals, f Full and g Mid targets in the original list give g Full and f Mid targets in its dual, with f + g = m. After labeling these targets as in Claim [3.3,](#page-14-0) the claim supplies at least w targets with exactly d factors of each type, hence shapes U<sup>i</sup> ∼= Ta,b by Lemma [2.10.](#page-11-3) Retain w of them by Observation [2.5.](#page-10-1)

The target shapes U<sup>i</sup> may differ. Putting each target in canonical form may therefore require different variable renamings, which also change its left input. We first make the left inputs independent so that these changes can be chosen separately.

## PDF page 16

#### 3.3 Removing the same-left requirement

We now show how to turn a same-left polynomial packing (SL-PP) into a general polynomial packing (PP), allowing independent left inputs. OpenAI [Ope26a, Section 3] proved an analogous result using finite Fourier projection followed by scaling variables by powers of  $\varepsilon$  to eliminate mismatched labels. We give a direct and elementary proof using polynomial interpolation.

**Lemma 3.4** (From SL-PP to PP). Let  $u, w, p, q, r \ge 1$  be integers and  $F_1, \ldots, F_w, S$  be shapes. An SL-PP modulo  $\varepsilon$  of

$$(F_i[p,q,r])_{i=1}^w$$
 using u copies of  $S[p,q,r]$ 

gives a PP modulo  $\varepsilon$  of the targets  $(F_i[p,q,wr])_{i=1}^w$  using 2w-1 copies of S[p,q,ur].

The transformation multiplies the compression rate by w/(2w-1), so allowing independent left inputs costs less than a factor of two.

*Proof.* Since every source has the same left input A,

$$S[p, q, ur](A, [V_1 \cdots V_u]) = [S[p, q, r](A, V_1) \cdots S[p, q, r](A, V_u)].$$

Concatenating the u encoded right inputs gives  $q \times ur$  coefficient matrices. Splitting the output into column blocks before applying the original decoder gives an SL-PP using one copy of S[p, q, ur].

Write  $B_i = [B_{i,0} \cdots B_{i,w-1}]$ , with  $q \times r$  coefficient matrices in each block. It suffices to recover the block products  $F_i[p, q, r](A_i, B_{i,j})$  and concatenate them.

Interpolate coefficientwise polynomials  $A(\xi)$ ,  $B'_i(\xi)$  of degree at most w-1 satisfying<sup>9</sup>

$$A(i) = A_i,$$
  $B'_i(i + \varepsilon j) = B_{i,j}$   $(1 \le i \le w, \ 0 \le j < w).$ 

These interpolations preserve the allowed monomials.<sup>10</sup> The coefficients of A are independent of  $\varepsilon$ ; the Lagrange formula for  $B_i'$  has denominators equal to nonzero rational multiples of  $\varepsilon^{w-1}$ . Thus  $\varepsilon^{w-1}B_i'$  has coefficients polynomial in  $\varepsilon$ , and  $A(i+\varepsilon j)\equiv A_i\pmod{\varepsilon}$ .

Let  $E_{\eta}^{R}$ ,  $D_{\eta}$  be the right encoder and decoder of this one-source packing, with its parameter denoted by  $\eta$ . Since the left encoder is the identity, at each  $k = 0, \ldots, 2w - 2$  compute

$$D_{\varepsilon^w}\big(S[p,q,ur]\big(A(k),E^R_{\varepsilon^w}\big((B_i'(k))_{i=1}^w\big)\big)\big)\,.$$

This uses one copy of S[p,q,ur] per point. By Definition 2.1, each source is linear in its right input. Since the encoders and decoder are linear, the packing output and its error are also linear in the right inputs. Before substituting the right inputs, the error is divisible by  $\varepsilon^w$ . Since it is linear in those inputs, their denominators cancel at most w-1 powers of  $\varepsilon$ . Hence these values agree modulo  $\varepsilon$  with  $P_i(k) = F_i(A(k), B'_i(k))$ . Since  $F_i$  multiplies inputs of degree at most w-1 in  $\xi$  and selects coefficients,  $\deg_{\xi} P_i \leq 2w-2$ . Interpolation from these 2w-1 values therefore gives

$$\widetilde{P}_i(\xi) = P_i(\xi) + \varepsilon R_i(\xi, \varepsilon),$$

where  $R_i$  is polynomial in  $\xi, \varepsilon$ . Evaluating at  $\xi = i + \varepsilon j$  yields

$$\widetilde{P}_i(i+\varepsilon j) \equiv F_i(A(i+\varepsilon j), B_{i,j}) \equiv F_i(A_i, B_{i,j}) \pmod{\varepsilon}.$$

All encoders and decoders are linear with coefficients in  $\mathbb{Q}[\varepsilon, \varepsilon^{-1}]$ . Concatenating the recovered blocks gives the w independent targets with the original polynomial shapes.

<sup>&</sup>lt;sup>9</sup>Lagrange interpolation at fixed points is linear in the prescribed values, as are evaluation at a fixed point and coefficient extraction from the resulting polynomial.

<sup>&</sup>lt;sup>10</sup>The encoding at the points  $i + \varepsilon j$  was proposed by Codex after I prompted it to prove this result using Reed–Muller decoding [Sud02, Section 2.2].

## PDF page 17

## 4 A fixed matrix multiplication identity

We iterate the round constructed below until the coefficient matrices have fixed size, then evaluate the remaining polynomial products by interpolation.

#### 4.1 From columns to all matrix dimensions

We first define the shape on which the round will operate and establish its symmetry in a, b:  $Q_{a,b} \cong Q_{b,a}$ . This will let us use the same reduction to increase either length. The key identity is


$$\operatorname{Full}_{b,a} = \operatorname{Full}_{a,b}^{12}. \tag{9}$$

The combined shape contains every role permutation of Full equally often, so exchanging a and b merely reorders its tensor factors.

**Lemma 4.1** (The product for a round). For each integer  $d \geq 1$ , let  $T_{a,b}$  be as in (7) and put

$$Q_{a,b} := T_{a,b} \otimes T_{a,b}^{12} \otimes T_{a,b}^{13}.$$

For all integers a, b > 1,

$$Q_{a,b} \cong Q_{b,a}, \quad \text{eff}(Q_{a,b}) = (a+b-1)^{6d}.$$

For every  $p, q, r \ge 1$ ,  $Q_{1,1}[p, q, r]$  is ordinary matrix multiplication with dimensions [p, q, r].

*Proof.* Equation (7) and Lemma 2.10 give

$$Q_{a,b} \cong \left[ (\operatorname{Full}_{a,b} \otimes \operatorname{Mid}_{a,b}) \right. \\ \otimes \left( \operatorname{Full}_{a,b}^{12} \otimes \operatorname{Mid}_{a,b}^{12} \right) \\ \otimes \left( \operatorname{Full}_{a,b}^{13} \otimes \operatorname{Mid}_{a,b}^{13} \right) \right]^{\otimes d}.$$

By (9),  $\operatorname{Full}_{a,b}^{12} = \operatorname{Full}_{b,a}$ . Using (2) and the convention for successive role exchanges, the two exchanged Mid factors satisfy

$$\operatorname{Mid}_{a,b}^{12} = (\operatorname{Full}_{a,b}^{23})^{12} = (\operatorname{Full}_{a,b}^{12})^{13} = \operatorname{Full}_{b,a}^{13},$$
  
 $\operatorname{Mid}_{a,b}^{13} = (\operatorname{Full}_{a,b}^{23})^{13} = (\operatorname{Full}_{a,b}^{12})^{23} = \operatorname{Mid}_{b,a}.$ 

Substituting and regrouping by Lemma 2.10 gives

$$Q_{a,b} \cong \left[ (\operatorname{Full}_{a,b} \otimes \operatorname{Full}_{b,a}) \\ \otimes \left( \operatorname{Mid}_{a,b} \otimes \operatorname{Mid}_{b,a} \right) \\ \otimes \left( \operatorname{Full}_{a,b}^{13} \otimes \operatorname{Full}_{b,a}^{13} \right) \right]^{\otimes d}.$$

Exchanging a, b reverses each pair. By Lemma 2.10, this only renames variables, proving  $Q_{a,b} \cong Q_{b,a}$ . Each Full factor has scalar effort a+b-1; Lemma 2.8 and (5) therefore give  $\operatorname{eff}(Q_{a,b}) = (a+b-1)^{6d}$ . At a=b=1, every Full and Mid support is  $\{1\}$ , which role exchanges and tensoring preserve. Thus  $Q_{1,1}[p,q,r]$  is ordinary matrix multiplication by Definition 2.1.

## PDF page 18

We now construct a packing for  $Q_{a,b}$  from the packing for  $T_{a,b}$ . This packing reduces all three matrix dimensions simultaneously. Applying it twice, using  $Q_{a,b} \cong Q_{b,a}$  between applications, gives a round that increases both polynomial lengths.

**Lemma 4.2** (A round). Fix an integer  $d \ge 1$  and use the shapes  $T_{a,b}$ ,  $Q_{a,b}$  above. Let  $L, L', u, w \ge 1$  be integers with  $w \ge u$ . Suppose that, for both (a,b,b') = (L,L,L') and (L',L,L'), a PP, exact or modulo  $\varepsilon$ , packs w copies of  $T_{a,b}[1,1,w]$  using at most 2w copies of  $T_{a,b'}[1,1,u]$ . Put  $\Lambda = \lfloor w/u \rfloor^2$ . Then, for every integer  $x \ge 1$ , there is a PP of  $w^3$  copies of

$$Q_{L,L}[w^2\Lambda x, w^2\Lambda x, w^2\Lambda x]$$

using  $64w^3$  copies of  $Q_{L',L'}[w^2x,w^2x,w^2x]$ . Exactness or validity modulo  $\varepsilon$  is preserved.

*Proof.* For either triple (a, b, b') and any integers  $p, q, r \ge 1$ , tensor the given packing with its (12) and (13) transposes and the identity packing for  $\operatorname{Full}_{1,1}[p,q,r]$ . The last factor changes only matrix dimensions by Definition 2.6. Lemmas 2.8 and 2.7 give  $w^3$  copies of  $Q_{a,b}[wp, wq, wr]$  using at most  $(2w)^3 = 8w^3$  copies of  $Q_{a,b'}[up, uq, ur]$ . Pad the source count to  $8w^3$  by Observation 2.5.

Apply the first packing at  $p = q = r = w\Lambda x$ . Its  $8w^3$  sources have shape  $Q_{L,L'}$  and square coefficient matrices of side  $wu\Lambda x$ . By Lemmas 4.1 and 2.10, we may rename these sources to shape  $Q_{L',L}$ .

The second packing, at  $p=q=r=u\Lambda x$ , handles  $w^3$  such products using  $8w^3$  sources of shape  $Q_{L',L'}$  and side  $u^2\Lambda x$ . Repeat it eight times (Observation 2.5) to handle all  $8w^3$  intermediate products, using  $64w^3$  sources in total. Composing with the first packing (Lemma 2.9) gives the required  $w^3$  targets of shape  $Q_{L,L}$  and side  $w^2\Lambda x$ . Pad the final sources to side  $w^2x$ , since  $u^2\Lambda \leq w^2$ . All operations preserve exactness or validity modulo  $\varepsilon$ .

#### 4.2 Construction of a Strassen-type identity

We finally use our PP to provide a Strassen-like matrix multiplication identity.

**Theorem 4.3** (A finite identity from scalar polynomial packings). Fix integers  $m > n \ge 2$ . Suppose that, for every triple of integers  $a, b, \delta \ge 1$  with  $n\delta \ge a + 2b - 1$ , there exists an SL-PP modulo  $\varepsilon$  of m scalar targets, each of shape  $\operatorname{Full}_{a,b}$  or  $\operatorname{Mid}_{a,b}$ , using n scalar sources of shape  $\operatorname{Full}_{a,b+\delta}$ . Then, for every

$$\tau > \frac{3\log(1 + 3/(n-1))}{2\log(m/n)},$$

there exists an exact rational bilinear algorithm for matrix multiplication of some side  $v \ge 2$  using  $r < v^{\tau}$  scalar multiplications.

*Proof.* For every  $L \geq 1$ , put

$$\delta_L = \left\lceil \frac{3L-1}{n-1} \right\rceil, \qquad L' = L + \delta_L, \qquad \rho = 1 + \frac{3}{n-1}.$$

Then  $n\delta_L \geq 3L + \delta_L - 1$ , so the hypothesis supplies the two SL-PPs with (a, b) = (L, L) and (L', L), both with source right-input length L'. Also  $L' \leq \rho L + 1$ .

For each  $d \ge 1$ , take u, w from (8) and put  $\Lambda = \lfloor w/u \rfloor^2$ . As  $d \to \infty$ , these formulas give  $w/u \to \infty$  and  $\log \Lambda = 4d \log(m/n) + O(\log d)$ . Consequently,

$$\frac{\log 64 + 6d\log \rho}{\log \Lambda} \longrightarrow \frac{3\log \rho}{2\log(m/n)} < \tau.$$

## PDF page 19

Fix d large enough that


$$64\rho^{6d} < \Lambda^{\tau}. \tag{10}$$

Since  $\tau > 0$ , this also gives  $\Lambda > 1$  and hence  $w \geq u$ .

For each  $a \in \{L, L'\}$ , apply Lemmas 3.2 and 3.4 at p = q = r = 1, then rename the targets by Lemma 2.10. This gives w copies of  $T_{a,L}[1,1,w]$  using 2w - 1 copies of  $T_{a,L'}[1,1,u]$ . Since  $2w - 1 \le 2w$ , the hypotheses of Lemma 4.2 hold, with counts independent of L, L'. By Lemma 4.1 and (4), each round has compression rate

$$\frac{\Lambda^3}{64} \left( \frac{2L-1}{2L'-1} \right)^{6d},$$

independent of x.

Starting from  $L_0 = 1$ , set  $L_{j+1} = L_j + \delta_{L_j}$ . Since  $L_{j+1} \leq \rho L_j + 1$  and  $\rho > 1$ , we have  $L_k = O(\rho^k)$ . Fix  $k \geq 1$  and put  $v_k = w^2 \Lambda^k$ . Apply the rounds  $(L_j, L_{j+1})$  with  $x = \Lambda^{k-j-1}$  for  $j = 0, \ldots, k-1$ . Successive shapes and matrix dimensions match. The fixed counts  $w^3$ ,  $64w^3$  give 64 complete batches for the next round from each batch in the current round. Repetition (Observation 2.5) and composition (Lemma 2.9) therefore pack  $w^3$  copies of  $Q_{1,1}[v_k, v_k, v_k]$  using sources  $Q_{L_k, L_k}[w^2, w^2, w^2]$ , with compression rate

$$C_k = \prod_{j=0}^{k-1} \left[ \frac{\Lambda^3}{64} \left( \frac{2L_j - 1}{2L_{j+1} - 1} \right)^{6d} \right] = \frac{\Lambda^{3k}}{64^k (2L_k - 1)^{6d}}.$$

The length factors telescope, and validity modulo  $\varepsilon$  is preserved throughout.

By Lemma 4.1, the targets are matrix products, with total effort  $w^3v_k^3$ . The definition of compression rate and Lemma 2.3 therefore bound the scalar multiplications needed to evaluate all sources by

$$E_k := \frac{w^3 v_k^3}{C_k} = 64^k w^9 (2L_k - 1)^{6d} \le C(64\rho^{6d})^k,$$

where C depends only on the fixed data and d. Compose the evaluations by Lemma 2.9 and retain one target by Observation 2.5. This computes one matrix product of side  $v_k$ ; retaining it leaves the constant batch factor  $w^3$  in the cost. By (10), a sufficiently large computable k gives  $E_k < v_k^{\tau}$ . Lemma 2.4 gives the claimed exact identity.

For the primal packing, the two required length increases follow from the same inequality. The theorem then gives the desired exponent.

Corollary 4.4 (A fixed matrix multiplication identity). For every  $\tau > 9/4$ , there exist computable integers  $v \geq 2$ ,  $r \geq 1$  with  $r < v^{\tau}$  and an exact rational bilinear algorithm for matrix multiplication of side v using r scalar multiplications.

*Proof.* For every integer  $c \ge 2$ , Theorem 3.1 at p = q = r = 1 and  $t = \delta$  supplies the packings required by Theorem 4.3 with m = c + 2 and n = c. The exponent threshold is

$$\frac{3}{2} \frac{\log(1+3/(c-1))}{\log(1+2/c)} \longrightarrow \frac{9}{4}.$$

For any prescribed  $\tau > 9/4$ , choose c large enough that this threshold is below  $\tau$ , and apply the theorem.

## PDF page 20

#### 4.3 Integer arithmetic

We finish by applying standard block recursion to the fixed identity, as in Strassen's algorithm [Str69]. Its parameters and coefficients are constants once the requested exponent is fixed.

Proof of Theorem 1.1. Choose the identity in Corollary 4.4 with  $\tau = 9/4 + \gamma$ . Clear the fixed denominators in the encoders and decoder to obtain integer linear maps whose output is  $\Delta AB$  for a fixed positive integer  $\Delta$ .

For  $n = v^j$ , partition each input into a  $v \times v$  array of blocks of side n/v and apply the fixed identity to these blocks. This substitution is valid because, after expanding the linear combinations in the bilinear algorithm, every term contains one entry of A followed by one entry of B. Equality of their scalar coefficients therefore also gives the identity for matrix blocks. Compute its r block products recursively, using the integer encodings and decodings and dividing each output entry exactly by  $\Delta$  at every level, until the blocks are scalars. All operations outside the recursive products cost  $O(n^2)$ , so

$$T(n) \le rT(n/v) + O(n^2) = O(n^{\tau}),$$

since  $r < v^{\tau}$  and  $\tau > 2$ . Padding to the next power of v handles every positive integer n.

For *B*-bit integer inputs, encoding adds only O(1) bits per level. Products have at most twice the resulting input length, and decoding adds  $O(\log n)$  bits over the remaining levels. All intermediate integers therefore have  $O(B + \log n)$  bits. The bit cost is  $O(n^{9/4+\gamma}M(B + \log n))$ , where M(b) is the cost of multiplying *b*-bit integers; multiplication and exact division by the fixed constants take linear time.

Remark 4.5 (Other products and their duals). Nothing after the primal construction requires Full and Mid specifically. We may replace them by shapes  $P_{a,b}$  and their duals, provided that  $P_{b,a} \cong P_{a,b}^{12}$  for all integers  $a,b \geq 1$  and  $P_{1,1}[p,q,r]$  is ordinary matrix multiplication for all integers  $p,q,r \geq 1$ . These two properties give the parameter symmetry and matrix-multiplication base case needed for recursion.

Fix integers  $m > n \ge 1$  and constants  $\rho > 1$ ,  $C \ge 0$ . Suppose  $\operatorname{eff}(P_{L,L}) = O(L^{\kappa})$  for some fixed  $\kappa > 0$ . Suppose that for every integer  $L \ge 1$  there exists an integer  $1 \le L' \le \rho L + C$  such that, for both a = L and a = L', there exists an SL-PP modulo  $\varepsilon$  of m scalar targets, each  $P_{a,L}$  or  $\widehat{P}_{a,L}$ , using n scalar sources  $P_{a,L'}$ .

The proofs of Lemmas 3.2, 3.4, 4.1, and 4.2 apply with these replacements. Since  $eff(Q_{L,L}) = eff(P_{L,L})^{6d}$ , the same iteration as in Theorem 4.3 gives, for every

$$\tau > \frac{3\kappa\log\rho}{2\log(m/n)},$$

there exists an exact rational bilinear algorithm for matrix multiplication using  $r < v^{\tau}$  scalar multiplications for some  $v \geq 2$ . In particular, exponents arbitrarily close to 2 would follow from such packings with  $\kappa \log \rho / \log(m/n) \longrightarrow 4/3$ .

**Lean formalization.** In a single run, Aristotle generated Lean 4 code to formalize the rational matrix-multiplication identities and the resulting arithmetic-operation bound [Lean26], using Mathlib's standard definitions of matrices and matrix multiplication. (We have not independently verified the generated code or its correspondence with the paper.) The formalization comprises

## PDF page 21

approximately 3,600 lines, compared with approximately 20,700 lines in OpenAI's development (which also includes substantial general-purpose infrastructure) for the 9/4 bound. It proves that, for every γ > 0, every positive size n admits a correct program for rational matrix multiplication using O(n 9/4+γ ) scalar operations, including all operations in the linear encodings and decoding. Beyond its compactness, the formalization certifies the rational identities underlying our construction: all coefficients and program constants lie in Q. OpenAI's formalized arithmetic bound is over C. Rational coefficients allow our identities to be implemented exactly by clearing denominators, without approximating complex constants.

AI Use Statement. OpenAI Codex (Astra) was used extensively to study [\[Ope26a\]](#page-21-0), learn about the problem, and explore candidate constructions. While the main ideas behind the constructions and abstractions are my own, Codex was invaluable in exploring definitions and proof approaches and in formalizing proof ideas and sketches. Most of the text has been written and revised with Codex through detailed and repeated prompts from me. Claude provided feedback on the manuscript and its presentation.

# References

- [ADV+25] Josh Alman, Ran Duan, Virginia Vassilevska Williams, Yinzhan Xu, Zixuan Xu, and Renfei Zhou. More asymmetry yields faster matrix multiplication. In Proceedings of the 2025 Annual ACM-SIAM Symposium on Discrete Algorithms, pages 2005–2039, 2025. [doi:10.1137/1.9781611978322.63.](https://doi.org/10.1137/1.9781611978322.63)
- [BCRL79] Dario Bini, Milvio Capovani, Francesco Romani, and Grazia Lotti. O(n <sup>2</sup>.7799) complexity for n×n approximate matrix multiplication. Information Processing Letters, 8(5):234–235, 1979. [doi:10.1016/0020-0190\(79\)90113-3.](https://doi.org/10.1016/0020-0190(79)90113-3)
- [BCS97] Peter B¨urgisser, Michael Clausen, and Mohammad Amin Shokrollahi. Algebraic Complexity Theory. Volume 315 of Grundlehren der mathematischen Wissenschaften. Springer, 1997. [doi:10.1007/978-3-662-03338-8.](https://doi.org/10.1007/978-3-662-03338-8)
- [Bin80] Dario Bini. Relations between exact and approximate bilinear algorithms. Applications. Calcolo, 17(1):87–97, 1980. [doi:10.1007/BF02575865.](https://doi.org/10.1007/BF02575865)
- [BLS03] Alin Bostan, Gr´egoire Lecerf, and Eric Schost. Tellegen's principle into practice. In ´ Proceedings of the 2003 International Symposium on Symbolic and Algebraic Computation, pages 37–44. ACM, 2003. [Author's version.](https://mathexp.eu/bostan/publications/BoLeSc03.pdf)
- [CW90] Don Coppersmith and Shmuel Winograd. Matrix multiplication via arithmetic progressions. Journal of Symbolic Computation, 9(3):251–280, 1990. [doi:10.1016/S0747-](https://doi.org/10.1016/S0747-7171(08)80013-2) [7171\(08\)80013-2.](https://doi.org/10.1016/S0747-7171(08)80013-2)
- [DEK+26] Emilien Dupont, Marvin Eisenberger, Borislav Kozlovskii, Abbas Mehrabian, Francisco J. R. Ruiz, Abigail See, Renfei Zhou, Josh Alman, Virginia Vassilevska Williams, and Matej Balog. Improving the matrix multiplication exponent with modern optimization and AlphaEvolve. Preprint, 2026. [arXiv:2608.16884.](https://arxiv.org/abs/2608.16884)
- [Lean26] Lean 4 formalization accompanying this paper. Aristotle project, 2026. [Project page.](https://aristotle.harmonic.fun/projects/49c70ea6-754e-4480-aefa-df75bf515f07)

## PDF page 22

- [Ope26a] OpenAI. An Upper Bound of 9/4 for the Matrix Multiplication Exponent. Preprint, October 2, 2026. [Official preprint.](https://github.com/openai/math/blob/main/preprints/Matrix-Multiplication-Nine-Fourths-October-2-2026/paper.pdf)
- [Ope26b] OpenAI. Complex Matrix Multiplication Below 2.258 and Rectangular Bounds. Preprint, September 24, 2026. [Official preprint.](https://github.com/openai/math/blob/main/preprints/Complex-Matrix-Multiplication-Below-2.258-and-Rectangular-Bounds-September-24-2026/Complex-Matrix-Multiplication-Below-2.258-and-Rectangular-Bounds-September-24-2026.pdf)
- [Sch81] Arnold Sch¨onhage. Partial and total matrix multiplication. SIAM Journal on Computing, 10(3):434–455, 1981. [doi:10.1137/0210032.](https://doi.org/10.1137/0210032)
- [Str69] Volker Strassen. Gaussian elimination is not optimal. Numerische Mathematik, 13:354– 356, 1969. [doi:10.1007/BF02165411.](https://doi.org/10.1007/BF02165411)
- [Str87] Volker Strassen. Relative bilinear complexity and matrix multiplication. Journal f¨ur die reine und angewandte Mathematik, 375/376:406–443, 1987. [doi:10.1515/crll.1987.375-](https://doi.org/10.1515/crll.1987.375-376.406) [376.406.](https://doi.org/10.1515/crll.1987.375-376.406)
- [Str88] Volker Strassen. The asymptotic spectrum of tensors. Journal f¨ur die reine und angewandte Mathematik, 384:102–152, 1988. [doi:10.1515/crll.1988.384.102.](https://doi.org/10.1515/crll.1988.384.102)
- [Sud02] Madhu Sudan. Algorithmic Introduction to Coding Theory, Lecture 15. MIT 6.897, October 30, 2002. Notes by Yael Tauman. [Lecture notes.](https://people.csail.mit.edu/madhu/FT02/scribe/lect15.pdf)

# A Standard results

#### A.1 Supporting lemmas

Lemma A.1 (Linearity in the inputs). The output of a PP and its error are linear in either input list when the other is fixed. For an SL-PP, the same holds for the common left input and the right-input list.

Proof. Selected products are linear in either input when the other is fixed by [\(1\)](#page-8-1). Applying separate linear encoders and a linear decoder, identifying the left inputs, and subtracting the target output preserve this property.

#### A.2 Properties of polynomial packings

Proof of Observation [2.5.](#page-10-1) Use zero insertion and output projection for padding, set discarded inputs to zero for target deletion, and ignore unused sources. For SL target deletion, zero only the unwanted right inputs, preserving the common left input. Independent copies of the maps repeat a PP; repetition multiplies both counts and both total efforts by k. These operations preserve exactness and polynomial errors divisible by ε.

Proof of Lemma [2.8.](#page-11-1) Role exchanges permute exponent-range lengths and preserve pqr, so [\(4\)](#page-9-2) gives eff(P σ ) = eff(P).

The exchange (12) follows from (AB) <sup>T</sup> = BTAT, by swapping the encoders and transposing coefficient matrices.

## PDF page 23

For (23), let  $P = \operatorname{Prod}_{\mathcal{I},\mathcal{J},\mathcal{K}}[p,q,r]$ , write  $P_A(B) = P(A,B)$ , and let  $\iota$  invert monomial labels. Here transposing a linear map means transposing its matrix on coefficient lists. For any output list Z, extending coefficient lists by zero, (1) gives

$$[v^{-1}]\widehat{P}(A^{\mathsf{T}}, \iota Z) = \sum_{u \in \mathcal{I}} A_u^{\mathsf{T}} Z_{uv} = (P_A^{\mathsf{T}} Z)_v \qquad (v \in \mathcal{J}).$$

Thus transposing the packing identity with fixed left inputs gives

$$T_A = DS_{EL_A}E^R \implies T_A^\mathsf{T} = (E^R)^\mathsf{T}S_{EL_A}^\mathsf{T}D^\mathsf{T}.$$

Under these coefficient identifications, the dual encoders and decoder are  $E^L, D^\mathsf{T}, (E^R)^\mathsf{T}$ . Transposition and reindexing preserve their allowed coefficients, the counts, and polynomial errors divisible by  $\varepsilon$ . Every role permutation is a composition of (12) and (23), so repeated application proves the PP conclusion for every  $\sigma \in S_3$ .

For an SL-PP, fix the common left input A and apply the same transpose identity to its right-input map. Since every source receives A unchanged, every dual source receives the same  $A^{\mathsf{T}}$  unchanged. Thus the new left encoder is again the copying map, and the preceding count and error conclusions also apply.

Proof of Lemma 2.9. Write  $E_i = (E_i^L, E_i^R)$  for the encoder of packing i = 1, 2. Use

$$E = (E_2^L \circ E_1^L, E_2^R \circ E_1^R), \qquad D = D_1 \circ D_2.$$

Substitution proves exact correctness, with m targets and  $\ell$  sources. Modulo  $\varepsilon$ , choose nonnegative integers  $p_L, p_R, p_D$  such that  $\varepsilon^{p_L} E_1^L$ ,  $\varepsilon^{p_R} E_1^R$ , and  $\varepsilon^{p_D} D_1$  have entries polynomial in  $\varepsilon$ . First replace  $\varepsilon$  by  $\varepsilon^{p_L+p_R+p_D+1}$  in  $(E_2, D_2)$ . By Lemma A.1, substituting the outer encoders and applying  $D_1$  cancels at most  $p_L + p_R + p_D$  powers of  $\varepsilon$  from the inner error. The added error is therefore polynomial and divisible by  $\varepsilon$ . The compression rates multiply because the total effort of  $(S_j)$  cancels in their product.

Proof of Lemma 2.7. Pair the lists, giving mm' targets and nn' sources. For each encoder and decoder  $M \in \{E^L, E^R, D\}$ , define its entries by

$$M_{(a,a'),(b,b')} = (M_1)_{a,b}(M_2)_{a',b'}.$$

By Definition 2.6, expanding the source products and these maps gives sums that separate over the two sets of indices. Thus, if  $c_{o,a,b}^{(i)}$  is the coefficient of the product of left-input entry  $A_a$  and right-input entry  $B_b$  in output o of packing i, the combined coefficient is

$$c_{(o,o'),(a,a'),(b,b')} = c_{o,a,b}^{(1)} c_{o',a',b'}^{(2)}.$$

Together with Lemma A.1, this proves exact correctness for arbitrary inputs. Modulo  $\varepsilon$ , these products remain polynomial with the required constant terms, and their degrees are at most  $d_{\varepsilon} + d'_{\varepsilon}$ . For SL-PPs, use the common left indices; the product of the copying encoders copies the combined left input.

Effort multiplies by (4), since the variable lists are disjoint and the matrix dimensions multiply. Summing over the paired lists multiplies the total target efforts and the total source efforts, so the compression rates multiply as well.

## PDF page 24

Proof of Lemma 2.10. Identity, inverse, and composed variable permutations prove reflexivity, symmetry, and transitivity. Regrouping or exchanging tensor factors only regroups or exchanges their disjoint variable lists. Renamings on separate factors combine into one renaming of their union, proving compatibility with tensoring. Role exchanges permute the three supports and invert the appropriate monomials; these operations commute with variable renaming and distribute over products in disjoint variables. This proves both assertions involving role exchanges.

A variable renaming induces coefficient permutations on inputs and outputs. For a target replacement, undo its input permutations before encoding and apply its output permutation after decoding. For a source replacement, permute its encoded inputs and undo its output permutation before decoding. These changes preserve the counts and correctness. For an SL-PP, one common renaming leaves the left encoder a copying map. Coefficient permutations also preserve polynomial errors divisible by  $\varepsilon$ .

Proof of Lemma 2.3. Empty supports give the zero product. Otherwise, univariate interpolation at a+b-1 distinct nonzero rational points gives an exact packing for input intervals of lengths a,b: their product occupies an interval of a+b-1 exponents, and multiplying by a monomial reduces coefficient recovery to ordinary interpolation. Evaluation and recovery are linear, and any requested output coefficients outside this interval are zero. For output interval length h, apply the same construction to the (23) and (13) role exchanges, whose input interval lengths are (a,h) and (h,b), respectively. Exchanging the roles back by Lemma 2.8 gives bounds a+h-1 and b+h-1; the scalar multiplication sources are unchanged. Thus the minimum bound is  $e_1$ . Tensor these interval packings over the variables by Lemma 2.7. To restrict to the actual supports, insert zeros at missing input monomials and discard unwanted output coefficients; these linear maps preserve exactness and the source count. Apply the resulting scalar packing to each triple of matrix indices and sum over the inner index; this uses  $pqr \prod_k e_k = \text{eff}(P)$  scalar multiplications.

#### A.3 Bini's approximate-to-exact conversion

Proof of Lemma 2.4. Regard the given bilinear algorithm as a PP with r scalar multiplication sources, as above. Let  $d_{\varepsilon}$  bound the degree in  $\varepsilon$  of the output of this packing; the output is polynomial in  $\varepsilon$  by the definition of validity modulo  $\varepsilon$ . Tensor h copies of the packing using Lemma 2.7. Constant matrix products remain constant matrix products, so this gives side  $v^h$  using  $r^h$  scalar products. Its output has degree at most  $hd_{\varepsilon}$  in  $\varepsilon$  and the required matrix product as the constant term. Evaluate the rule at  $hd_{\varepsilon} + 1$  distinct nonzero rational values of  $\varepsilon$  and interpolate its constant coefficient. Evaluation and interpolation use rational linear maps, so this gives an exact rational bilinear algorithm using at most  $(hd_{\varepsilon} + 1)r^h$  scalar multiplications. Since

$$(hd_{\varepsilon}+1)\left(\frac{r}{v^{\tau}}\right)^h\longrightarrow 0,$$

some finite h gives fewer than  $V^{\tau}$  scalar multiplications for  $V = v^h \ge 2$ . All steps are computable from the given algorithm.
