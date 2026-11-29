Source: https://arxiv.org/abs/2611.09716v1
PDF sha256: 7d1d7d33072cbc38f224393f43b791bc87c58a0e25a45a53d3bb264eb6d71a1f
License: CC-BY-4.0
Language: eng
Fidelity: machine (failed: text-layer, display-math)

# Transcription of dogan_2026_tensor_value_9_4_bound_matrix_multiplication.pdf

Transcription of `dogan_2026_tensor_value_9_4_bound_matrix_multiplication.pdf` in this directory, 21 pages; each `## PDF page` heading marks a page of the PDF.

Method: Marker 1.10.2 (surya-ocr 0.17.1 on CUDA) over the whole PDF; formulas are LaTeX between `$` signs. Display equations are machine output, so the PDF is the authority for every quotation. The earlier transcription is in this file's history.

## PDF page 1

## Tensor value and the 9/4 bound for matrix multiplication

M. Levent Doğan \* Vladimir Lysikov Keiya Sakabe Michael Walter

November 9, 2026

#### **Abstract**

We give an exposition of OpenAI's recent result that the exponent of matrix multiplication is at most 9/4 valid over every field. Our main tool is a fractional symmetrized variant of the tensor value introduced by Coppersmith and Winograd, used in place of spectral points (tensor characters) in the original proof. We prove a superadditivity inequality for a power of this value on partially direct sums, whose summands share one tensor factor and occupy independent subspaces in the other two. Together with the degenerations of polynomial multiplication tensors from the OpenAI proof, this inequality yields the bound.

#### 1 Introduction

For a field  $\mathbb{F}$ , the exponent of matrix multiplication  $\omega_{\mathbb{F}}$  is the infimum of all real numbers  $\rho$  such that two  $n \times n$  matrices over  $\mathbb{F}$  can be multiplied using  $O(n^{\rho})$  arithmetic operations in  $\mathbb{F}$ . OpenAI recently proved that the exponent of matrix multiplication over the complex numbers satisfies  $\omega_{\mathbb{C}} \leq 9/4$  [OAI26]. Their proof combines explicit degenerations of *polynomial multiplication tensors* with Strassen's theory of the *asymptotic spectrum* of tensors [Str86, Str88]. In this paper, we present a simplified variant of their proof that avoids spectral points (called tensor characters in [OAI26]) and establishes  $\omega_{\mathbb{F}} \leq 9/4$  over every field  $\mathbb{F}$ . The proof uses a fractional symmetrized variant of the tensor value introduced by Coppersmith and Winograd [CW90], together with an elementary case of Schönhage's asymptotic sum inequality [Sch81].<sup>1</sup>

A central ingredient of the OpenAI proof is a separation principle for tensor blocks that share one tensor factor. We express this principle as a superadditivity inequality for the  $1/\tau$ -th power of the fractional symmetrized value. This inequality provides a direct route from degenerations for polynomial multiplication tensors to the exponent upper bound.

#### 1.1 Fractional symmetrized value

Fix an arbitrary field  $\mathbb{F}$ , and write  $\omega = \omega_{\mathbb{F}}$ . For a 3-tensor  $T \in \mathbb{F}^{n_1} \otimes \mathbb{F}^{n_2} \otimes \mathbb{F}^{n_3}$ , we define the *Kronecker symmetrization* of T as

$$T^{\otimes\mathfrak{S}_3}\coloneqq\bigotimes_{\sigma\in\mathfrak{S}_3}\sigma\cdot T\in\left(\mathbb{F}^{n_1^2n_2^2n_3^2}\right)^{\otimes 3},$$

where  $\sigma \cdot T$  denotes the tensor obtained by permuting the three factors according to  $\sigma$ . For a real number  $\tau > 0$ , we define the fractional symmetrized value of T as

$$V_{\tau}(T) \coloneqq \sup_{a,b,c,d,N \in \mathbb{Z}_{\geq 1}} \left\{ \left( \frac{ab^{3\tau}}{cd^{3\tau}} \right)^{\frac{1}{6N}} \; \middle| \; \langle d,d,d \rangle^{\oplus c} \otimes \left( T^{\otimes \mathfrak{S}_3} \right)^{\otimes N} \trianglerighteq \langle b,b,b \rangle^{\oplus a} \right\}$$

<sup>\*</sup>LMU Munich, Germany. {mahmut.dogan, V.Lysikov, keiya.sakabe, michael.walter}@lmu.de

<sup>&</sup>lt;sup>1</sup>We provide a Lean formalization at http://github.com/qit-lmu/omega.

## PDF page 2

with  $V_{\tau}(0) \coloneqq 0$ . Here, for  $\ell, m, n \ge 1$ ,

$$\langle \ell, m, n \rangle \coloneqq \sum_{i=1}^{\ell} \sum_{j=1}^{m} \sum_{k=1}^{n} e_{ij} \otimes e_{jk} \otimes e_{ik} \in \mathbb{F}^{\ell \times m} \otimes \mathbb{F}^{m \times n} \otimes \mathbb{F}^{\ell \times n}$$

denotes the matrix multiplication tensor.

The fractional formulation allows auxiliary matrix multiplication tensors, divides out their contribution and normalizes the ratio by taking the 6N-th root that accounts for the number of permuted factors, while the symmetrization makes the value invariant under permutation of the tensor factors. On the interval  $\tau \in \left[\frac{2}{3}, \frac{\omega}{3}\right]$ , the value is finite<sup>2</sup> and satisfies


$$V_{\tau}(T \otimes (\ell, m, n)) = (\ell m n)^{\tau} V_{\tau}(T) \qquad (2 \le 3\tau \le \omega) \tag{1.1}$$

whereas Schönhage's asymptotic sum inequality yields


$$V_{\tau}(T) \le \widetilde{R}(T), \qquad (2 \le 3\tau \le \omega)$$
 (1.2)

where  $\widetilde{R}$  denotes the asymptotic rank of T (Definition 2.1). We establish these and further properties in Section 4.

#### 1.2 Partially direct sums

Suppose  $T_h \in U \otimes V_h \otimes W_h$  for h = 1, ..., m. Their partially direct sum is defined as their sum under the canonical inclusions

$$T := T_1 \oplus \cdots \oplus T_m \in U \otimes \left(\bigoplus_{h=1}^m V_h\right) \otimes \left(\bigoplus_{h=1}^m W_h\right).$$

The blocks share their first factor, but occupy independent subspaces in their second and third factors. We prove in Lemma 4.12 that  $V_{\tau}(T)^{1/\tau}$  is superadditive on partially direct sums:


$$V_{\tau}(T)^{\frac{1}{\tau}} \ge \sum_{h=1}^{m} V_{\tau}(T_h)^{\frac{1}{\tau}}.$$
 (1.3)

Thus, after taking the  $\frac{1}{\tau}$ -th powers, the contributions of the blocks to the value can be added even though they share a common tensor factor. The link to the upper bounds for  $\omega$  is provided by the inequality  $V_{\omega/3}(T) \le \widetilde{R}(T)$  which follows from Eq. (1.2). To prove this inequality, we only need a special case of Schönhage's asymptotic sum inequality, namely  $\widetilde{R}(\langle b,b,b\rangle^{\oplus a}) = ab^{\omega}$ , for which we provide a direct proof in Lemma 2.7.

The strength of this principle is already visible in Strassen's tensor [Str87]:

$$S_n := \sum_{i=1}^n e_i \otimes (e_{n+1} \otimes e_i + e_i \otimes e_{n+1}) \cong \langle n, 1, 1 \rangle \oplus \langle 1, n, 1 \rangle.$$

Its classical border-rank upper bound and a matching flattening lower bound give  $\widetilde{R}(S_n) = n + 1$ . Equations (1.1) to (1.3) therefore yield

$$n+1 \ge V_{\omega/3}(S_n) \ge (2n)^{\omega/3},$$

which implies  $\omega \le \frac{3\log(n+1)}{\log(2n)}$  for every  $n \ge 1$ . Taking n = 3 gives

$$\omega \le \frac{3\log(4)}{\log(6)} < 2.32112,$$

improving on the upper bounds obtained using the Coppersmith–Winograd tensor in [CW90, Sto10, VW12, LG14, AVW21, DWZ23, VWXXZ24, DEK<sup>+</sup>26].

This example illustrates the role of Eq. (1.3) in the context of the classical framework of Strassen and Schönhage: it converts the known asymptotic rank of a familiar tensor into the bound above.

<sup>&</sup>lt;sup>2</sup>For  $\tau \in \mathbb{R}_{>0} \setminus [2/3, \omega/3]$ , the supremum in the definition of  $V_{\tau}(T)$  is infinite for  $T \neq 0$ , see Lemma 4.5.

## PDF page 3

## **1.3 Polynomial multiplication and the 9/4 upper bound**

To obtain *ω* ≤ 9/4, we apply the same principle to the polynomial multiplication tensors:

$$\mathrm{PM}_{a,b} \coloneqq \sum_{i=1}^a \sum_{j=1}^b e_i \otimes e_j \otimes e_{i+j-1} \in \mathbb{F}^a \otimes \mathbb{F}^b \otimes \mathbb{F}^{a+b-1} \qquad (a,b \ge 1),$$

which encode the multiplication of two polynomials of degrees less than *a* and *b*. These tensors have asymptotic rank


$$\widetilde{R}(PM_{a,b}) = a + b - 1 \tag{1.4}$$

over every field **F**, see [Lemma 2.6.](#page-6-0) We note that

$$PM_{1,b} \cong \langle 1, 1, b \rangle.$$

For <sup>2</sup> 3 ≤ *τ* ≤ *ω* 3 , and positive integers *a* and *b*, set

$$P_{\tau}(a,b) \coloneqq V_{\tau}(\mathrm{PM}_{a,b})^{1/\tau}.$$

Symmetry and [Eq. \(1.1\)](#page-1-2) give

$$P_{\tau}(a,b) = P_{\tau}(b,a)$$
 and  $P_{\tau}(1,b) = b$ .

Following [\[OAI26\]](#page-20-0), PM*a*,*<sup>b</sup>* satisfy the following degeneration relations

$$PM_{a,b} \oplus PM_{a,b} \trianglerighteq PM_{a,b-1} \oplus PM_{a,b+1} \qquad (a \ge 1, b \ge 2)$$

and

$$PM_{a,a+b+c+d-1} \ge PM_{a,b} \oplus (23) \cdot PM_{a,c} \oplus PM_{a,d}$$
  $(a,b,c,d \ge 1),$ 

where (23) ⋅ PM*a*,*<sup>c</sup>* denotes the polynomial multiplication tensor PM*a*,*<sup>c</sup>* with the second and third tensor factors swapped. We prove these degenerations in [Section 5.](#page-14-0) In terms of the function *Pτ*(*a*, *b*), they imply its discrete concavity

$$2P_{\tau}(a,b) \ge P_{\tau}(a,b-1) + P_{\tau}(a,b+1)$$
  $(a \ge 1,b \ge 2)$ 

and a tripling inequality

$$P_{\tau}(a,4a-1) \geq 3P_{\tau}(a,a) \qquad (a \geq 1).$$

Together with symmetry and *Pτ*(1, *b*) = *b*, these inequalities imply

$$P_{\tau}(a,a) \ge a^{4/3}.$$

We prove a stronger explicit lower bound in [Section 6.](#page-17-0)

On the other hand, the value is bounded above by the asymptotic rank in the specified range for *τ*, so, by [Eqs. \(1.2\)](#page-1-1) and [\(1.4\),](#page-2-0)

$$P_{\tau}(a,a) \leq (2a-1)^{1/\tau}.$$

Taking *τ* = *ω*/3 yields

$$a^{4/3} \le (2a - 1)^{3/\omega}.$$

Comparing the growth rates as *a* → ∞ gives 4/3 ≤ 3/*ω*, and hence

$$\omega \leq \frac{9}{4}$$
.

## PDF page 4

#### 1.4 Related work

Several works simplified the original proof by OpenAI and extended its consequences. Lü [Lü26] improved OpenAI's separation principle for tensor characters under partially direct sums, allowing the argument to work in arbitrary characteristic. Uznański [Uzn26] obtained bounds for general rectangular matrix multiplication over fields of characteristic zero, including a lower bound on the dual exponent  $\alpha$ . Song [Son26] obtained bounds for asymmetric rectangular matrix multiplication over arbitrary fields, obtaining lower bounds for the classical and asymmetric dual exponents. Amanov, van den Berg, and Zuiddam [AvdBZ26] gave an exposition of the proof and established square and rectangular bounds over every field; they also proved that their specified degeneration and combination rules cannot improve these bounds. Filmus [Fil26] developed an approach based on classical tensor value and asymptotic cancellation, including a separation principle for partially direct sums, recovering the square and rectangular upper bounds without using spectral points. Pass [Pas26] and Shpilka [Shp26] gave constructive proofs of  $\omega \leq 9/4$ , yielding explicit matrix multiplication algorithms with exponent below  $9/4 + \varepsilon$  for every  $\varepsilon > 0$ .

The approach based on fractional symmetrized value presented in this paper was developed independently of the works discussed above.

#### 2 Preliminaries

We work over an arbitrary base field  $\mathbb{F}$ . All vector spaces are finite-dimensional over  $\mathbb{F}$ . The symbol [n] denotes the set of the first n positive integers, that is,  $[n] := \{1, 2, ..., n\}$ . The standard basis vectors in  $\mathbb{F}^n$  are  $e_1, ..., e_n$ . The tensor product  $\mathbb{F}^{n_1} \otimes \mathbb{F}^{n_2} \otimes \mathbb{F}^{n_3}$  is denoted by  $\mathbb{F}^{n_1 \times n_2 \times n_3}$ . Given two tensors  $T \in \mathbb{F}^{n_1 \times n_2 \times n_3}$  and  $S \in \mathbb{F}^{m_1 \times m_2 \times m_3}$ , we say that T restricts to S and write  $T \ge S$  if there exist linear maps  $g_i \in \mathbb{F}^{m_i \times n_i}$  such that


$$(g_1 \otimes g_2 \otimes g_3)T = S. \tag{2.1}$$

We say that T and S are equivalent and write  $T \cong S$  if  $T \geq S$  and  $S \geq T$ . If  $\forall i = 1, 2, 3, n_i = m_i$  then we have  $T \cong S$  if and only if Eq. (2.1) holds for *invertible* matrices  $g_i \in GL_{\mathbb{F}}(n_i)$ .

Let  $\varepsilon$  denote an indeterminate and let  $\mathbb{F}(\varepsilon)$  denote the field of rational functions with indeterminate  $\varepsilon$  over  $\mathbb{F}$ . If  $\lambda(\varepsilon) \in \mathbb{F}(\varepsilon)^n$  is a vector with rational function entries, then define  $\lim_{\varepsilon \to 0} \lambda(\varepsilon)$  by evaluation at  $\varepsilon = 0$  whenever all its coordinates are regular there. We say that T degenerates to S and write  $T \trianglerighteq S$  if there exist matrices  $\lambda_i(\varepsilon) \in \mathbb{F}(\varepsilon)^{m_i \times n_i}$  such that

$$\lim_{\varepsilon \to 0} (\lambda_1(\varepsilon) \otimes \lambda_2(\varepsilon) \otimes \lambda_3(\varepsilon)) T = S.$$

Equivalently, there exist polynomial matrices  $g_i(\varepsilon)$ , i = 1, 2, 3, an integer  $d \ge 0$  and a tensor  $U(\varepsilon)$  with polynomial entries such that


$$(g_1(\varepsilon) \otimes g_2(\varepsilon) \otimes g_3(\varepsilon)) T = \varepsilon^d S + \varepsilon^{d+1} U(\varepsilon).$$
 (2.2)

Degeneration is transitive and compatible with Kronecker products and direct sums; recall that given two tensors  $T \in \mathbb{F}^{n_1 \times n_2 \times n_3}$  and  $S \in \mathbb{F}^{m_1 \times m_2 \times m_3}$ , these are the tensors

$$T \otimes S \in \mathbb{F}^{n_1 m_1 \times n_2 m_2 \times n_3 m_3}, \quad T \oplus S \in \mathbb{F}^{(n_1 + m_1) \times (n_2 + m_2) \times (n_3 + m_3)},$$

defined in the obvious way.

**Definition 2.1.** *For an integer*  $r \ge 0$ *, the* diagonal tensor of rank r *is the tensor* 

$$\langle r \rangle = \sum_{i=1}^{r} e_i \otimes e_i \otimes e_i \in \mathbb{F}^{r \times r \times r}.$$

## PDF page 5

*The* rank *of a tensor T is defined as*

$$R(T) := \min\{r \mid T \le \langle r \rangle\}.$$

*If we change the restriction in the definition of rank to degeneration, then we obtain the* border rank *of T, denoted by* R(*T*)*. The* asymptotic rank *of T is defined as*

$$\widetilde{\mathrm{R}}(T) \coloneqq \inf_{N \ge 1} \; \mathrm{R}(T^{\otimes N})^{1/N}.$$

*The* subrank *of a tensor T is defined as*

$$Q(T) \coloneqq \max\{r \mid T \ge \langle r \rangle\}.$$

*If we change the restriction in the definition of subrank to degeneration, then we obtain the* border subrank *of T, denoted by* Q(*T*)*. The* asymptotic subrank *is defined as*

$$\widetilde{\mathrm{Q}}(T) \coloneqq \sup_{N \ge 1} \, \mathrm{Q}(T^{\otimes N})^{1/N}.$$

It follows directly from the definitions and ⟨*r*⟩ <sup>⊗</sup>*<sup>N</sup>* = ⟨*r <sup>N</sup>*⟩ for *N* ≥ 1 that

$$\widetilde{\mathrm{Q}}(\langle r \rangle) = \widetilde{\mathrm{R}}(\langle r \rangle) = r.$$

Moreover, it is easy to see that R is monotone under restriction, subadditive with respect to direct sums and submultiplicative with respect to Kronecker products, i.e.,

$$T \leq S \quad \Rightarrow \quad R(T) \leq R(S), \qquad R(T \oplus S) \leq R(T) + R(S), \qquad R(T \otimes S) \leq R(T) R(S).$$

Since the sequence *N* ↦ R(*T* <sup>⊗</sup>*N*) is submultiplicative, Fekete's lemma gives

$$\widetilde{\mathrm{R}}(T) = \lim_{N \to \infty} \mathrm{R}(T^{\otimes N})^{1/N}.$$

Moreover, it can easily be shown from its definition that the asymptotic rank is monotone, subadditive and submultiplicative:

$$T \leq S \quad \Rightarrow \quad \widetilde{R}(T) \leq \widetilde{R}(S), \qquad \widetilde{R}(T \oplus S) \leq \widetilde{R}(T) + \widetilde{R}(S), \qquad \widetilde{R}(T \otimes S) \leq \widetilde{R}(T)\widetilde{R}(S).$$

It follows easily from the definition and the submultiplicativity that


$$\widetilde{R}(T^{\otimes N}) = \widetilde{R}(T)^N.$$
 (2.3)

It is well known that the asymptotic rank is also monotone under degeneration. We provide a proof for the sake of completeness.

**Lemma 2.2.** *S* ⊴ *T implies* R̃(*S*) ≤ R̃(*T*)*. In particular,* R̃(*T*) ≤ R(*T*)*.*

*Proof.* By [Eq. \(2.2\),](#page-3-2) we have


$$(g_1(\varepsilon) \otimes g_2(\varepsilon) \otimes g_3(\varepsilon)) T = \varepsilon^d S + \varepsilon^{d+1} U(\varepsilon)$$
(2.4)

for matrices *gi*(*ε*) with polynomial entries for *i* = 1, 2, 3. For *N* ≥ 1 write

$$g_i(\varepsilon)^{\otimes N} = \sum_{j \geq 0} \varepsilon^j g_{i,j,N}$$
 (i = 1,2,3).

Taking *N*-th powers of both sides of [Eq. \(2.4\)](#page-4-0) and comparing the coefficients of *ε dN* we have

$$S^{\otimes N} = \sum_{j_1+j_2+j_3=dN} \left(g_{1,j_1,N} \otimes g_{2,j_2,N} \otimes g_{3,j_3,N}\right) T^{\otimes N}.$$

## PDF page 6

Every summand on the right-hand side is a restriction of *T* <sup>⊗</sup>*<sup>N</sup>* and there are ( *dN*+2 2 ) many summands. Hence,

$$R(S^{\otimes N}) \le {dN+2 \choose 2} R(T^{\otimes N}).$$

Taking *N*-th roots and letting *N* → ∞ yields

$$\widetilde{\mathrm{R}}(S) \leq \widetilde{\mathrm{R}}(T).$$

This proves the first assertion. Now, *T* ⊴ ⟨R(*T*)⟩ implies R̃(*T*) ≤ R̃(⟨R(*T*)⟩) = R(*T*), and this proves the second assertion.

A tensor *T* ∈ **F** *<sup>n</sup>*1×*n*2×*n*<sup>3</sup> can be naturally identified with linear maps *T* (1) ∶ **F** *<sup>n</sup>*<sup>1</sup> → **F** *n*2×*n*<sup>3</sup> , *T* (2) ∶ **F** *<sup>n</sup>*<sup>2</sup> → **F** *n*1×*n*<sup>3</sup> , *T* (3) ∶ **F** *<sup>n</sup>*<sup>3</sup> → **F** *n*1×*n*<sup>2</sup> . We call these maps the *flattenings* of *T*. The flattening ranks of *T* are defined by

$$R^{(i)}(T) = rk(T^{(i)})$$
  $(i = 1, 2, 3),$ 

where rk(●) denotes the rank of a linear map. The flattening ranks provide natural lower bounds for the asymptotic rank of a tensor.

**Lemma 2.3.** *For every tensor T and i* ∈ [3] *we have* R (*i*) (*T*) ≤ R̃(*T*)*.*

*Proof.* It is immediate from the definition that R(*i*) (*T*) ≤ R(*T*) for every *i* ∈ [3] and tensor *T*. On the other hand, the rank of a linear map is multiplicative under Kronecker products, which implies

$$\mathbf{R}^{(i)}(T)^N = \mathbf{R}^{(i)}(T^{\otimes N}) \le \mathbf{R}(T^{\otimes N}).$$

Taking 1/*N*-th powers and then the infimum over *N* ≥ 1, we obtain the required inequality for the asymptotic rank.

**Definition 2.4.** *For integers* ℓ, *m*, *n* ≥ 1*, the* matrix multiplication tensor ⟨ℓ, *m*, *n*⟩ *is the tensor*

$$\langle \ell, m, n \rangle = \sum_{i=1}^\ell \sum_{j=1}^m \sum_{k=1}^n e_{ij} \otimes e_{jk} \otimes e_{ik} \in \mathbb{F}^{\ell \times m} \otimes \mathbb{F}^{m \times n} \otimes \mathbb{F}^{\ell \times n}.$$

*In particular, the tensors* ⟨*n*, 1, 1⟩*,* ⟨1, *n*, 1⟩*, and* ⟨1, 1, *n*⟩ *can equivalently be presented as*

$$\begin{split} \langle n,1,1 \rangle &\cong \sum_{i=1}^n e_i \otimes e_1 \otimes e_i \in \mathbb{F}^{n \times 1 \times n} \\ \langle 1,n,1 \rangle &\cong \sum_{i=1}^n e_i \otimes e_i \otimes e_1 \in \mathbb{F}^{n \times n \times 1} \\ \langle 1,1,n \rangle &\cong \sum_{i=1}^n e_1 \otimes e_i \otimes e_i \in \mathbb{F}^{1 \times n \times n} \end{split}$$

*The exponent of matrix multiplication is defined as*

$$\omega_{\mathbb{F}} = \log_2 \widetilde{R}(\langle 2, 2, 2 \rangle).$$

We will drop the subscript **F** when the underlying field is clear from the context. We note that

$$2 \le \omega_{\mathbb{F}} \le 3$$

over every field **F**: the lower bound follows from the flattening lower bound R(*i*) (⟨2, 2, 2⟩) = 4, and the upper bound holds since R(⟨2, 2, 2⟩) ≤ 8.

## PDF page 7

The matrix multiplication tensor ⟨ℓ, *m*, *n*⟩ is equivalent to the structure tensor of the bilinear map that multiplies an ℓ × *m* matrix by an *m* × *n* matrix. It satisfies

$$\begin{split} \left\langle n_1,n_2,n_3\right\rangle &\leq \left\langle m_1,m_2,m_3\right\rangle \quad \text{if } \forall i=1,2,3,\ n_i\leq m_i,\\ \left\langle n_1,n_2,n_3\right\rangle &\otimes \left\langle m_1,m_2,m_3\right\rangle &\cong \left\langle n_1m_1,n_2m_2,n_3m_3\right\rangle. \end{split}$$

For *m* ≥ 1, *n* ≥ 2, put ℓ*m*,*<sup>n</sup>* ∶= ⌊*m* log<sup>2</sup> *n*⌋ and *km*,*<sup>n</sup>* ∶= ⌈*m* log<sup>2</sup> *n*⌉ so 2ℓ*m*,*<sup>n</sup>* ≤ *n <sup>m</sup>* ≤ 2 *km*,*n* . Then,

$$\langle 2,2,2\rangle^{\otimes \ell_{m,n}} \le \langle n,n,n\rangle^{\otimes m} \cong \langle n^m,n^m,n^m\rangle \le \langle 2,2,2\rangle^{\otimes k_{m,n}}. \tag{2.5}$$

Taking ranks, *m*-th roots and letting *m* → ∞ yields


$$\widetilde{\mathbf{R}}(\langle n, n, n \rangle) = n^{\omega}. \tag{2.6}$$

We now define a family of tensors that will be crucial for the proof of *ω* ≤ 9/4.

**Definition 2.5.** *For positive integers a*, *b, the* polynomial multiplication tensor PM*a*,*<sup>b</sup> is defined as*

$$\mathrm{PM}_{a,b} \coloneqq \sum_{i=1}^a \sum_{j=1}^b e_i \otimes e_j \otimes e_{i+j-1} \in \mathbb{F}^{a \times b \times (a+b-1)}.$$

It is equivalent to the structure tensor of the bilinear map that multiplies polynomials of degree less than *a* and *b*, and we will use both perspectives in the proofs. We record the following properties of PM*a*,*<sup>b</sup>* .

**Lemma 2.6.** *If the base field* **F** *contains at least a* + *b* − 2 *elements, then* R(PM*a*,*b*) = *a* + *b* − 1*. If* **F** *is finite with q* < *a* + *b* − 2 *elements, then* R(PM*a*,*b*) ≤ (*a* + *b* − 1)⌈log*<sup>q</sup>* (*a* + *b* − 2)⌉<sup>2</sup> *. Moreover, over every field we have*

$$\underline{\mathrm{R}}(\mathrm{PM}_{a,b}) = \widetilde{\mathrm{R}}(\mathrm{PM}_{a,b}) = a+b-1.$$

*Proof.* A straightforward calculation yields R(3) (PM*a*,*b*) = *a* + *b* − 1 for the flattening rank of PM*a*,*<sup>b</sup>* in the third direction. Hence, R(PM*a*,*b*) ≥ *a* + *b* − 1 over every field. The upper bound for fields with at least *a* + *b* − 2 elements follows from interpolation by evaluating the polynomials at *a* + *b* − 2 distinct points and at infinity.

For the second assertion, set *k* ∶= ⌈log*<sup>q</sup>* (*a* + *b* − 2)⌉, which is greater than 1 by assumption. Let **E** = **F***<sup>q</sup> <sup>k</sup>* . For every 3-tensor *T* defined over **F**, a standard argument gives

$$R_{\mathbb{F}}(T) \le k^2 R_{\mathbb{E}}(T),\tag{2.7}$$

see, e.g., [\[AFT11,](#page-19-8) Lemma 6.10]. Applying this to PM*a*,*<sup>b</sup>* we have

$$\mathsf{R}_{\mathbb{F}}(\mathsf{PM}_{a,b}) \leq k^2 \, \mathsf{R}_{\mathbb{E}}(\mathsf{PM}_{a,b}) = k^2 \big(a+b-1\big)$$

where the second step follows since ∣**E**∣ = *q <sup>k</sup>* ≥ *a* + *b* − 2, which implies R**E**(PM*a*,*b*) = *a* + *b* − 1 by the first assertion. This proves the second assertion.

For the last assertion, consider the field **F**ˆ ∶= **F**(*ε*). For any tensor *T* over the field **F**, we have (see, e.g., [\[Sch81,](#page-20-3) Example 2.4])

$$\underline{\mathbf{R}}_{\mathbb{F}}(T) \leq \mathbf{R}_{\hat{\mathbb{F}}}(T),$$

since a restriction over **F**ˆ gives rational matrices that satisfy (*λ*1(*ε*) ⊗ *λ*2(*ε*) ⊗ *λ*3(*ε*))⟨*r*⟩ = *T* identically. The resulting tensor is constant, hence its limit as *ε* → 0 is *T*, which proves ⟨*r*⟩ ⊵ *T* over **F**. We now take *T* = PM*a*,*<sup>b</sup>* . Since **<sup>F</sup>**<sup>ˆ</sup> is an infinite field, we have R**F**<sup>ˆ</sup> (PM*a*,*b*) <sup>=</sup> *<sup>a</sup>* <sup>+</sup> *<sup>b</sup>* <sup>−</sup> 1 by the first assertion. Hence,

$$a+b-1=R^{(3)}(\mathrm{PM}_{a,b})\leq \widetilde{\mathrm{R}}(\mathrm{PM}_{a,b})\leq \underline{\mathrm{R}}(\mathrm{PM}_{a,b})\leq a+b-1,$$

where the second inequality follows from [Lemma 2.2.](#page-4-1) This finishes the proof.

## PDF page 8

We will need a simple version of the asymptotic sum inequality of Schönhage, which we state in the following form.

**Lemma 2.7.** Suppose  $a, b \ge 1$ . Then,  $\widetilde{R}(\langle b, b, b \rangle^{\oplus a}) = ab^{\omega}$ .

*Proof.* The inequality  $\widetilde{\mathbb{R}}(\langle b,b,b\rangle^{\oplus a}) \leq ab^{\omega}$  follows from the subadditivity of the asymptotic rank and Eq. (2.6). The opposite inequality follows from Schönhage's asymptotic sum inequality [Sch81] but we add a short argument: For a=1, it follows from Eq. (2.6). Suppose  $a\geq 2$ , and define  $r_m:=\mathbb{R}(\langle 2,2,2\rangle^{\otimes m}),\ N_m=\lceil\log_a r_m\rceil$ . Then,  $a^{N_m}\geq r_m$  and  $N_m/m\to\omega\log_a 2$  as  $m\to\infty$ . Consequently,

$$\left(\langle b,b,b\rangle^{\oplus a}\right)^{\otimes N_m}\cong \langle a^{N_m}\rangle\otimes \langle b^{N_m},b^{N_m},b^{N_m}\rangle\geq \langle 2^mb^{N_m},2^mb^{N_m},2^mb^{N_m}\rangle.$$

Taking asymptotic ranks and using Eq. (2.3) gives

$$\widetilde{\mathbf{R}}(\langle b,b,b\rangle^{\oplus a})^{N_m} \geq \left(2^m b^{N_m}\right)^{\omega}.$$

Taking  $N_m$ -th roots and letting  $m \to \infty$ , we get

$$\widetilde{\mathbf{R}}(\langle b, b, b \rangle^{\oplus a}) \geq ab^{\omega}$$
.

This finishes the proof.

We denote by

$$H(q) \coloneqq -\sum_{i \in I} q_i \log_2 q_i$$

the Shannon entropy of a probability distribution q supported on a finite set I, with the convention  $0 \log 0 = 0$ . The following statement is well-known and follows from the weighted arithmetic-geometric mean inequality.

**Lemma 2.8.** Let I be a nonempty finite set. For every  $a \in \mathbb{R}^{I}_{\geq 0}$  we have

$$\max\{2^{H(q)}\prod_{i\in I}a_i^{q_i}\mid q \text{ is a probability distribution on }I\}=\sum_ia_i,$$

where we use the convention  $0^0 = 1$ .

## 3 A separation principle for partially direct sums

The main new technique used in the proof is the separation of a sum of tensor blocks with one common factor. Such a sum containing m blocks can be separated by taking a Kronecker product with a tensor of border rank 2m-1 and distilling a direct sum of m tensors, each containing m identical blocks.

**Definition 3.1.** Given tensors  $T_h \in U \otimes V_h \otimes W_h$  for h = 1, ..., m, we define their partially direct sum  $T = T_1 \oplus T_2 \oplus \cdots \oplus T_m$  as the sum  $T_1 + \cdots + T_m$  mapped into the space  $U \otimes \left(\bigoplus_{h=1}^m V_h\right) \otimes \left(\bigoplus_{h=1}^m W_h\right)$  via canonical inclusions.

The following lemma summarizes the basic properties of partially direct sums, which are similar to the properties of direct sums.

**Lemma 3.2.** *The following properties of partially direct sums hold:* 

- 1.  $T_1 \oplus T_2 \ge T_1$  and  $T_1 \oplus T_2 \ge T_2$ ,
- 2.  $T_1 \oplus T_2 \cong T_2 \oplus T_1$ ,
- 3.  $(T_1 \oplus T_2) \oplus T_3 \cong T_1 \oplus (T_2 \oplus T_3)$ ,
- 4.  $S \otimes (T_1 \oplus T_2) \cong (S \otimes T_1) \oplus (S \otimes T_2)$ ,

## PDF page 9

*5.* (*T*<sup>1</sup> | *T*2)⊗ *S* ≅ (*T*<sup>1</sup> ⊗ *S*) | (*T*<sup>2</sup> ⊗ *S*)*;*

6. 
$$T^{\oplus r} \cong T \otimes \langle 1, 1, r \rangle$$
; in particular,  $\langle 1 \rangle^{\oplus r} \cong \langle 1, 1, r \rangle$ .

*Proof.* Straightforward.

**Remark 3.3.** *We note that it is not true in general that S*<sup>1</sup> | *S*<sup>2</sup> ≅ *T*<sup>1</sup> | *T*<sup>2</sup> *when S*<sup>1</sup> ≅ *T*<sup>1</sup> *and S*<sup>2</sup> ≅ *T*<sup>2</sup> *since the equivalences may require different maps on the first factor. Similarly, S*<sup>1</sup> ≥ *S*<sup>2</sup> *and T*<sup>1</sup> ≥ *T*<sup>2</sup> *do not imply S*<sup>1</sup> | *T*<sup>1</sup> ≥ *S*<sup>2</sup> | *T*2*.*

The following lemma replaces [\[OAI26,](#page-20-0) Proposition 3.1].

**Lemma 3.4.** *Let T* = |*<sup>m</sup> h*=1 *T<sup>h</sup> and r* ≥ 1*. Then*

$$T^{\oplus m+r-1} \trianglerighteq \left(\bigoplus_{h=1}^m T_h\right) \otimes \langle 1,1,r \rangle.$$

*Proof.* By [Lemma 2.6,](#page-6-0) we have

$$PM_{m,r} \leq \langle m+r-1 \rangle$$
.

Hence,

$$T^{\oplus m+r-1} \cong T \otimes \langle m+r-1 \rangle \trianglerighteq T \otimes PM_{m,r}$$
.

It remains to prove

$$T \otimes PM_{m,r} \trianglerighteq \left( \bigoplus_{h=1}^{m} T_h \right) \otimes \langle 1, 1, r \rangle.$$

We have

$$T \otimes \mathrm{PM}_{m,r} = \sum_{h=1}^m \sum_{i=1}^m \sum_{j=1}^r T_h \otimes \left( e_i \otimes e_j \otimes e_{i+j-1} \right).$$

Consider the following three one-parameter families of linear maps:

$$\begin{split} &\lambda(\varepsilon) \colon U \otimes \mathbb{F}^m \to U \otimes \mathbb{F}^m, &\lambda(\varepsilon)_{|U \otimes \mathbb{F}e_i} = \varepsilon^{i^2} \operatorname{id}, \\ &\mu(\varepsilon) \colon \left(\bigoplus_{h=1}^m V_h\right) \otimes \mathbb{F}^r \to \left(\bigoplus_{h=1}^m V_h\right) \otimes \mathbb{F}^r, &\mu(\varepsilon)_{|V_h \otimes \mathbb{F}e_j} = \varepsilon^{h^2 + 2h(j-1)} \operatorname{id}, \\ &\nu(\varepsilon) \colon \left(\bigoplus_{h=1}^m W_h\right) \otimes \mathbb{F}^{m+r-1} \to \left(\bigoplus_{h=1}^m W_h\right) \otimes \mathbb{F}^{m+r-1}, &\nu(\varepsilon)_{|W_h \otimes \mathbb{F}e_k} = \varepsilon^{-2hk} \operatorname{id}. \end{split}$$

The summand *T<sup>h</sup>* ⊗(*e<sup>i</sup>* ⊗ *e<sup>j</sup>* ⊗ *ei*+*j*−1) ∈ (*U*⊗**F***ei*)⊗(*Vh*⊗**F***ej*)⊗(*Wh*⊗**F***ei*+*j*−1) is scaled by

$$\varepsilon^{i^2+h^2+2h(j-1)-2h(i+j-1)} = \varepsilon^{(i-h)^2}$$

under *λ*(*ε*)⊗ *µ*(*ε*)⊗ *ν*(*ε*). Hence

$$(\lambda(\varepsilon)\otimes\mu(\varepsilon)\otimes\nu(\varepsilon))(T\otimes\mathrm{PM}_{m,r})=\sum_{h=1}^{m}\sum_{i=1}^{m}\sum_{j=1}^{r}\varepsilon^{(i-h)^{2}}T_{h}\otimes(e_{i}\otimes e_{j}\otimes e_{i+j-1}).$$

Taking the limit as *ε* → 0, we obtain a degeneration

$$T \otimes \mathrm{PM}_{m,r} \trianglerighteq S \coloneqq \sum_{h=1}^m \sum_{j=1}^r T_h \otimes (e_h \otimes e_j \otimes e_{h+j-1}) = \sum_{h=1}^m T_h \otimes (e_h \otimes \sum_{j=1}^r (e_j \otimes e_{h+j-1})).$$

For every *h* ∈ [*m*], the summand *T<sup>h</sup>* ⊗(*e<sup>h</sup>* ⊗ ∑ *r j*=1 (*e<sup>j</sup>* ⊗ *eh*+*j*−1)) belongs to the subspace

$$(U \otimes \mathbb{F}e_h) \otimes (V_h \otimes \mathbb{F}^r) \otimes (W_h \otimes \mathbb{F}^{m+r-1}).$$

## PDF page 10

In each of the three tensor factors, the displayed subspaces form a direct sum as h varies. This shows that the outer sum in the definition of S is a direct sum.

Moreover, by relabeling the basis vectors we get the equivalence

$$e_h \otimes \sum_{j=1}^r (e_j \otimes e_{h+j-1}) \cong e_1 \otimes \sum_{j=1}^r (e_j \otimes e_j) \cong \langle 1, 1, r \rangle.$$

Hence,

$$T\otimes \mathrm{PM}_{m,r}\trianglerighteq \bigoplus_{h=1}^m (T_h\otimes \langle 1,1,r\rangle)\cong \left(\bigoplus_{h=1}^m T_h\right)\otimes \langle 1,1,r\rangle.$$

This finishes the proof.

Applying this statement to Kronecker powers of partially direct sums, we get the following asymptotic version.

**Lemma 3.5.** Let  $T = \bigoplus_{h=1}^m T_h$  be a partially direct sum,  $N_h \ge 0$  be integers with  $N := \sum_{h=1}^m N_h$  their sum and  $Q := \binom{N}{N_1, \dots, N_m}$  be the multinomial coefficient. Then

$$(T^{\otimes N})^{\oplus (2Q-1)} \trianglerighteq \left(\bigotimes_{h=1}^m T_h^{\otimes N_h}\right)^{\oplus Q} \otimes \langle 1, 1, Q \rangle.$$

*Proof.* Consider the Kronecker power  $T^{\otimes N}$ . Using Lemma 3.2, we can prove that

$$T^{\otimes N} = \bigoplus_{i_1, \dots, i_N \in [m]} \bigotimes_{k=1}^N T_{i_k}.$$

Let I be the set of all tuples  $(i_1, ..., i_N)$  that contain exactly  $N_h$  elements equal to h for all  $h \in [m]$ . The tuples in I are permutations of each other, and the number of tuples in I is Q. Restricting to the index tuples in I, we get

$$T^{\otimes N} \ge \bigoplus_{(i_1,\dots,i_N)\in I} \bigotimes_{k=1}^N T_{i_k}.$$

Applying Lemma 3.4 to the right-hand side, we obtain a degeneration

$$(T^{\otimes N})^{\oplus (2Q-1)} \geq \left(\bigoplus_{(i_1,\dots,i_N)\in I} \bigotimes_{k=1}^N T_{i_k}\right)^{\oplus (2Q-1)} \geq \left(\bigoplus_{(i_1,\dots,i_N)\in I} \bigotimes_{k=1}^N T_{i_k}\right) \otimes \langle 1,1,Q\rangle.$$

Now, note that the Kronecker products  $\bigotimes_{k=1}^{N} T_{i_k}$  for  $(i_1, \ldots, i_N) \in I$  are obtained from each other by permuting the factors, and are therefore equivalent. The product corresponding to the sorted tuple is  $\bigotimes_{h=1}^{m} T_h^{\otimes N_h}$ . Hence

$$\left(\bigoplus_{(i_1,\dots,i_N)\in I}\bigotimes_{k=1}^N T_{i_k}\right)\otimes\langle 1,1,Q\rangle\cong \left(\bigotimes_{h=1}^m T_h^{\otimes N_h}\right)^{\oplus Q}\otimes\langle 1,1,Q\rangle,$$

and we obtain the required statement.

## 4 Fractional symmetrized value

Many matrix multiplication algorithms are based on the asymptotic sum inequality of Schönhage (also known as the  $\tau$ -theorem), which derives a bound on  $\omega$  from a bound on the border rank or asymptotic rank of a direct sum of matrix multiplication tensors. Algorithms using intermediate tensors, such as the Coppersmith–Winograd algorithm, use various constructions

## PDF page 11

to distill a direct sum of matrix multiplication tensors from Kronecker powers of an intermediate tensor. Coppersmith and Winograd [CW90] define a tensor invariant, called the *value*, which measures the asymptotic average value of matrix multiplication tensors distillable per Kronecker factor. We introduce a variation of this  $\tau$ -value that accounts for possible preprocessing by taking a Kronecker product with another tensor, as in the separation construction of the previous section.

**Definition 4.1.** *For a tensor*  $T \in U \otimes V \otimes W$  *its* Kronecker symmetrization *is* 

$$T^{\otimes \mathfrak{S}_3} \coloneqq \bigotimes_{\pi \in \mathfrak{S}_3} \pi \cdot T.$$

**Lemma 4.2.** The following properties of the Kronecker symmetrization are true:

- 1.  $(\pi \cdot T)^{\otimes \mathfrak{S}_3} \cong T^{\otimes \mathfrak{S}_3}$  for  $\pi \in \mathfrak{S}_3$ ;
- 2.  $(T \otimes S)^{\otimes \mathfrak{S}_3} \cong T^{\otimes \mathfrak{S}_3} \otimes S^{\otimes \mathfrak{S}_3}$ ;
- 3.  $(T^{\oplus r})^{\otimes \mathfrak{S}_3} \cong (T^{\otimes \mathfrak{S}_3})^{\oplus r^6}$ ; in particular,  $\langle r \rangle^{\otimes \mathfrak{S}_3} = \langle r^6 \rangle$ ;
- 4.  $\langle \ell, m, n \rangle^{\otimes \mathfrak{S}_3} \cong \langle (\ell m n)^2, (\ell m n)^2, (\ell m n)^2 \rangle$ .

Proof. Straightforward.

**Definition 4.3.** *For*  $\tau$  > 0*, define the* fractional symmetrized  $\tau$ -value of T as

$$V_{\tau}(T) = \sup_{a,b,c,d,N \in \mathbb{Z}_{\geq 1}} \left\{ \sqrt[6N]{\frac{ab^{3\tau}}{cd^{3\tau}}} \, \middle| \, \langle d,d,d \rangle^{\oplus c} \otimes (T^{\otimes \mathfrak{S}_3})^{\otimes N} \trianglerighteq \langle b,b,b \rangle^{\oplus a} \right\}$$

where the supremum is taken in  $[0, +\infty]$ ; in particular,  $V_{\tau}(0) = 0$ .

For  $T \neq 0$ , the a = b = c = d = N = 1 case is admissible and hence  $V_{\tau}(T) \geq 1$ .

**Remark 4.4.** The use of the exponent  $3\tau$  is consistent with the previous definitions of value, e.g., [CW90], which assign the value  $(\ell mn)^{\tau}$  to the matrix multiplication tensor  $(\ell, m, n)$ .

**Lemma 4.5.** Suppose  $T \neq 0$ . Then  $V_{\tau}(T) = +\infty$  for all  $\tau \in \mathbb{R}_{>0} \setminus \left[\frac{2}{3}, \frac{\omega}{3}\right]$ .

*Proof.* First assume that  $\tau > \omega/3$ . Eq. (2.6) implies  $\langle n, n, n \rangle \le \langle n^{\omega + o(1)} \rangle \cong \langle 1, 1, 1 \rangle^{\oplus n^{\omega + o(1)}}$ . Hence,

$$(1,1,1)^{\oplus n^{\omega+o(1)}} \otimes T^{\otimes \mathfrak{S}_3} \trianglerighteq (n,n,n)$$

for every nonzero tensor *T*. Thus,

$$V_{\tau}(T) \ge \sup_{n \ge 1} \frac{n^{\tau/2}}{n^{(\omega + o(1))/6}} = +\infty.$$

Now assume that  $0 < \tau < 2/3$ . By [Str87, Theorem 6.6] (see also [KMZ20, Theorem 3]), we have  $Q(\langle n, n, n \rangle) \ge \lceil 3n^2/4 \rceil$  for every  $n \ge 1$ . This implies

$$\langle n, n, n \rangle \ge \langle \lceil 3n^2/4 \rceil \rangle \cong \langle 1, 1, 1 \rangle^{\oplus \lceil 3n^2/4 \rceil}.$$

Thus, for every nonzero tensor *T* we have

$$\langle n,n,n\rangle\otimes T^{\otimes\mathfrak{S}_3}\trianglerighteq\langle 1,1,1\rangle^{\oplus\lceil 3n^2/4\rceil}$$

so

$$V_{\tau}(T) \ge \sup_{n \ge 1} \frac{3n^{1/3}}{4n^{\tau/2}} = +\infty.$$

## PDF page 12

**Lemma 4.6.** For every  $\tau > 0$ , the following properties of the fractional symmetrized value are true:

- 1. If  $T \supseteq S$ , then  $V_{\tau}(T) \ge V_{\tau}(S)$ ;
- 2.  $V_{\tau}(\pi \cdot T) = V_{\tau}(T)$  for all  $\pi \in \mathfrak{S}_3$ ;
- 3.  $V_{\tau}(T^{\otimes n}) = V_{\tau}(T)^n$  for all integers  $n \geq 1$ ;
- 4.  $V_{\tau}(T \otimes S) \geq V_{\tau}(T) \cdot V_{\tau}(S)$  (assuming  $0 \cdot \infty = 0$ );
- 5.  $V_{\tau}(\langle r \rangle \otimes T) = rV_{\tau}(T);$
- 6.  $V_{\tau}(\langle \ell, m, n \rangle \otimes T) = (\ell m n)^{\tau} V_{\tau}(T);$

*Proof.* (1): The assumption  $T \trianglerighteq S$  implies that  $\langle d,d,d \rangle^{\oplus c} \otimes (T^{\otimes \mathfrak{S}_3})^{\otimes N} \trianglerighteq \langle d,d,d \rangle^{\oplus c} \otimes (S^{\otimes \mathfrak{S}_3})^{\otimes N}$ , and hence the set over which the supremum is taken in the definition of  $V_{\tau}(T)$  includes that of  $V_{\tau}(S)$ .

- (2): This follows directly from the definition and Lemma 4.2 (1).
- (4): If  $(d,d,d)^{\oplus c} \otimes (T^{\otimes \mathfrak{S}_3})^{\otimes N} \supseteq (b,b,b)^{\oplus a}$  and  $(d',d',d')^{\oplus c'} \otimes (S^{\otimes \mathfrak{S}_3})^{\otimes N'} \trianglerighteq (b',b',b')^{\oplus a'}$ , then

$$\begin{split} & \langle d^{N'}d'^{N}, d^{N'}d'^{N}, d^{N'}d'^{N} \rangle^{\oplus c^{N'}c'^{N}} \otimes ((T \otimes S)^{\otimes \mathfrak{S}_{3}})^{\otimes NN'} \\ & \cong \left( \langle d, d, d \rangle^{\oplus c} \otimes (T^{\otimes \mathfrak{S}_{3}})^{\otimes N} \right)^{\otimes N'} \otimes \left( \langle d', d', d' \rangle^{\oplus c'} \otimes (S^{\otimes \mathfrak{S}_{3}})^{\otimes N'} \right)^{\otimes N} \\ & \trianglerighteq \left( \langle b, b, b \rangle^{\oplus a} \right)^{\otimes N'} \otimes \left( \langle b', b', b' \rangle^{\oplus a'} \right)^{\otimes N} \\ & \cong \langle b^{N'}b'^{N}, b^{N'}b'^{N}, b^{N'}b'^{N} \rangle^{\oplus a^{N'}a'^{N}}. \end{split}$$

This implies that

$$\begin{split} V_{\tau}(T \otimes S) &\geq \sup_{\substack{\langle d,d,d \rangle^{\oplus c} \otimes (T^{\otimes \mathfrak{S}_{3}}) \otimes^{N} \trianglerighteq \langle b,b,b \rangle^{\oplus a} \\ \langle d',d',d' \rangle^{\oplus c'} \otimes (S^{\otimes \mathfrak{S}_{3}}) \otimes^{N'} \trianglerighteq \langle b',b',b' \rangle^{\oplus a'}}} \\ &= \begin{pmatrix} \sup_{\substack{(d,d,d) \cong c \otimes (T^{\otimes \mathfrak{S}_{3}}) \otimes^{N} \trianglerighteq \langle b',b',b' \rangle^{\oplus a'} \\ \langle d',d',d' \rangle^{\oplus c'} \otimes (S^{\otimes \mathfrak{S}_{3}}) \otimes^{N} \trianglerighteq \langle b,b,b \rangle^{\oplus a}} \end{pmatrix} \begin{pmatrix} \sup_{\substack{(d',d',d') \cong c' \otimes (S^{\otimes \mathfrak{S}_{3}}) \otimes^{N'} \trianglerighteq \langle b',b',b' \rangle^{\oplus a'} \\ \langle d',d',d' \rangle^{\oplus c'} \otimes (S^{\otimes \mathfrak{S}_{3}}) \otimes^{N'} \trianglerighteq \langle b',b',b' \rangle^{\oplus a'}} \end{pmatrix} = V_{\tau}(T) \cdot V_{\tau}(S). \end{split}$$

(3): One direction  $V_{\tau}(T^{\otimes n}) \geq V_{\tau}(T)^n$  follows from (4). The converse inequality is proved by

$$\begin{split} V_{\tau}(T^{\otimes n}) &= \sup \left\{ \sqrt[6N]{\frac{ab^{3\tau}}{cd^{3\tau}}} \middle| \langle d,d,d \rangle^{\oplus c} \otimes (T^{\otimes \mathfrak{S}_3})^{\otimes nN} \trianglerighteq \langle b,b,b \rangle^{\oplus a} \right\} \\ &= \left( \sup \left\{ \sqrt[6nN]{\frac{ab^{3\tau}}{cd^{3\tau}}} \middle| \langle d,d,d \rangle^{\oplus c} \otimes (T^{\otimes \mathfrak{S}_3})^{\otimes nN} \trianglerighteq \langle b,b,b \rangle^{\oplus a} \right\} \right)^n \\ &\leq \left( \sup \left\{ \sqrt[6N']{\frac{ab^{3\tau}}{cd^{3\tau}}} \middle| \langle d,d,d \rangle^{\oplus c} \otimes (T^{\otimes \mathfrak{S}_3})^{\otimes N'} \trianglerighteq \langle b,b,b \rangle^{\oplus a} \right\} \right)^n = V_{\tau}(T)^n. \end{split}$$

(5): By using Lemma 4.2 (2) and (3), we have

$$\begin{split} V_{\tau}(\langle r \rangle \otimes T) &= \sup \left\{ \sqrt[6N]{\frac{ab^{3\tau}}{cd^{3\tau}}} \left| \langle d, d, d \rangle^{\oplus c} \otimes ((\langle r \rangle \otimes T)^{\otimes \mathfrak{S}_3})^{\otimes N} \trianglerighteq \langle b, b, b \rangle^{\oplus a} \right. \right\} \\ &= \sup \left\{ \sqrt[6N]{\frac{ab^{3\tau}}{cd^{3\tau}}} \left| \langle d, d, d \rangle \otimes \langle c \rangle \otimes \langle r^{6N} \rangle \otimes (T^{\otimes \mathfrak{S}_3})^{\otimes N} \trianglerighteq \langle b, b, b \rangle^{\oplus a} \right. \right\} \end{split}$$

## PDF page 13

$$= r \sup \left\{ \sqrt[6N]{\frac{ab^{3\tau}}{(cr^{6N})d^{3\tau}}} \left| \langle d,d,d \rangle^{\oplus cr^{6N}} \otimes (T^{\otimes \mathfrak{S}_3})^{\otimes N} \trianglerighteq \langle b,b,b \rangle^{\oplus a} \right\}.$$

Therefore,  $V_{\tau}(\langle r \rangle \otimes T) \leq rV_{\tau}(T)$  follows by restricting c to be a multiple of  $r^{6N}$  in the definition of  $V_{\tau}(T)$ , while  $V_{\tau}(\langle r \rangle \otimes T) \geq rV_{\tau}(T)$  follows because  $\langle d, d, d \rangle^{\oplus c} \otimes (T^{\otimes \mathfrak{S}_3})^{\otimes N} \trianglerighteq \langle b, b, b \rangle^{\oplus a}$  implies, by taking the Kronecker product with  $\langle r^{6N} \rangle$  on both sides, that  $\langle d, d, d \rangle^{\oplus cr^{6N}} \otimes (T^{\otimes \mathfrak{S}_3})^{\otimes N} \trianglerighteq \langle b, b, b \rangle^{\oplus ar^{6N}}$ .

(6): The proof proceeds similarly to (5). Set  $L = \ell mn$ . Then,

$$V_{\tau}(\langle \ell, m, n \rangle \otimes T)$$

$$= \sup \left\{ \sqrt[6N]{\frac{ab^{3\tau}}{cd^{3\tau}}} \middle| \langle d, d, d \rangle^{\oplus c} \otimes ((\langle \ell, m, n \rangle \otimes T)^{\otimes \mathfrak{S}_{3}})^{\otimes N} \trianglerighteq \langle b, b, b \rangle^{\oplus a} \right\}$$

$$= \sup \left\{ \sqrt[6N]{\frac{ab^{3\tau}}{cd^{3\tau}}} \middle| \langle d, d, d \rangle^{\oplus c} \otimes \langle L^{2N}, L^{2N}, L^{2N} \rangle \otimes (T^{\otimes \mathfrak{S}_{3}})^{\otimes N} \trianglerighteq \langle b, b, b \rangle^{\oplus a} \right\}$$

$$= L^{\tau} \sup \left\{ \sqrt[6N]{\frac{ab^{3\tau}}{c(dL^{2N})^{3\tau}}} \middle| \langle dL^{2N}, dL^{2N}, dL^{2N} \rangle^{\oplus c} \otimes (T^{\otimes \mathfrak{S}_{3}})^{\otimes N} \trianglerighteq \langle b, b, b \rangle^{\oplus a} \right\},$$

where we used Lemma 4.2 (2,4). Then,  $V_{\tau}(\langle \ell, m, n \rangle \otimes T) \leq L^{\tau}V_{\tau}(T)$  follows by restricting d to be a multiple of  $L^{2N}$  in the definition of  $V_{\tau}(T)$ , while  $V_{\tau}(\langle \ell, m, n \rangle \otimes T) \geq L^{\tau}V_{\tau}(T)$  follows because  $\langle d, d, d \rangle^{\oplus c} \otimes (T^{\otimes \mathfrak{S}_3})^{\otimes N} \trianglerighteq \langle b, b, b \rangle^{\oplus a}$  implies  $\langle dL^{2N}, dL^{2N}, dL^{2N} \rangle^{\oplus c} \otimes (T^{\otimes \mathfrak{S}_3})^{\otimes N} \trianglerighteq \langle bL^{2N}, bL^{2N}, bL^{2N} \rangle^{\oplus a}$ .

To use our variant of the  $\tau$ -value to derive bounds on the matrix multiplication exponent, we need to relate it to the asymptotic rank of the tensor. While we only need the inequality  $V_{\omega/3}(T) \leq \widetilde{\mathbb{R}}(T)$  for the main result, we prove a slightly stronger statement below for completeness.

**Lemma 4.7.**  $V_{\tau}(\langle 1 \rangle) = 1$  for all  $\frac{2}{3} \leq \tau \leq \frac{\omega}{3}$ .

*Proof.* We first note that  $\langle 1 \rangle^{\otimes \mathfrak{S}_3} = \langle 1 \rangle$  and  $\langle 1 \rangle^{\otimes N} = \langle 1 \rangle$ . The lower bound follows from the trivial degeneration  $\langle 1,1,1 \rangle^{\oplus 1} \otimes \langle 1 \rangle \trianglerighteq \langle 1,1,1 \rangle^{\oplus 1}$ .

We now prove the upper bound. Suppose  $\langle d,d,d\rangle^{\oplus c}\otimes\langle 1\rangle \trianglerighteq \langle b,b,b\rangle^{\oplus a}$ . To prove that  $\frac{ab^{3\tau}}{cd^{3\tau}}\leq 1$ , consider two cases: if  $b\leq d$ , then

$$\frac{ab^{3\tau}}{cd^{3\tau}} = \frac{a}{c} \left(\frac{b}{d}\right)^{3\tau} \le \frac{a}{c} \left(\frac{b}{d}\right)^2 = \frac{ab^2}{cd^2} \le 1$$

where the last inequality is obtained by comparing the flattening ranks of both sides of the degeneration, and if b > d, then

$$\frac{ab^{3\tau}}{cd^{3\tau}} = \frac{a}{c} \left(\frac{b}{d}\right)^{3\tau} \le \frac{a}{c} \left(\frac{b}{d}\right)^{\omega} = \frac{ab^{\omega}}{cd^{\omega}} \le 1$$

where the last inequality is obtained by comparing the asymptotic ranks of both sides of the degeneration given by Lemma 2.7. It follows that  $V_{\tau}(\langle 1 \rangle) \leq 1$  as the supremum of a set of elements bounded from above by 1.

**Corollary 4.8.**  $V_{\tau}(\langle r \rangle) = r$  and  $V_{\tau}(\langle \ell, m, n \rangle) = (\ell m n)^{\tau}$  for all  $\frac{2}{3} \leq \tau \leq \frac{\omega}{3}$ .

*Proof.* Use Lemma 4.6 (5,6) with  $T = \langle 1 \rangle$ .

**Corollary 4.9.**  $\widetilde{Q}(T) \leq V_{\tau}(T) \leq \widetilde{R}(T)$  for all  $\frac{2}{3} \leq \tau \leq \frac{\omega}{3}$ .

## PDF page 14

*Proof.* By Lemma 4.6 (1,3) and Corollary 4.8, we have

$$Q(T^{\otimes N}) \leq V_{\tau}(T^{\otimes N}) = V_{\tau}(T)^{N} \leq R(T^{\otimes N}).$$

Taking N-th roots and supremum on the left-hand side and infimum on the right-hand side yields

$$\widetilde{\mathrm{Q}}(T) = \sup_{N \geq 1} \mathrm{Q}(T^{\otimes N})^{1/N} \leq V_{\tau}(T) \qquad \text{and} \qquad \widetilde{\mathrm{R}}(T) = \inf_{N \geq 1} \mathrm{R}(T^{\otimes N})^{1/N} \geq V_{\tau}(T),$$

which finishes the proof.

Now we can use the separation from Lemma 3.5 to prove a lower bound on the value of a partially direct sum. This replaces [OAI26, Corollary 3.2] which proves the analogous statement for spectral points (referred to as "tensor characters" in the OpenAI paper).

**Lemma 4.10.** Let  $\frac{2}{3} \le \tau \le \frac{\omega}{3}$  and  $T = \bigoplus_{h=1}^{m} T_h$ . Then for every probability distribution q on [m] we have

$$V_{\tau}(T) \geq 2^{\tau H(q)} \prod_{h=1}^{m} V_{\tau}(T_h)^{q_h}.$$

*Proof.* Consider first a rational probability distribution with  $q_i = \frac{K_i}{K}$ , where  $K_1, \ldots, K_m$  are nonnegative integers and  $K := K_1 + \cdots + K_m$ . Applying Lemma 3.5 with N = nK and  $N_i = q_iN = nK_i$ , we obtain

$$(T^{\otimes N})^{\oplus 2Q(N)} \ge (T^{\otimes N})^{\oplus (2Q(N)-1)} \ge (\bigotimes_{h=1}^m T_h^{\otimes q_h N})^{\oplus Q(N)} \otimes \langle 1, 1, Q(N) \rangle$$

where  $Q(N) = \binom{N}{q \cdot N} = 2^{NH(q) + o(N)}$  as  $N \to \infty$ .

Using basic properties of  $V_{\tau}$  from Lemma 4.6, we have

$$\begin{split} 2Q(N)V_{\tau}(T)^{N} &= V_{\tau}((T^{\otimes N})^{\oplus 2Q(N)}) \geq V_{\tau}((\bigotimes_{h=1}^{m} T_{h}^{\otimes q_{h}N})^{\oplus Q(N)} \otimes \langle 1, 1, Q(N) \rangle) \\ &= Q(N)^{\tau} \cdot V_{\tau}((\bigotimes_{h=1}^{m} T_{h}^{\otimes q_{h}N})^{\oplus Q(N)}) = Q(N)^{1+\tau}V_{\tau}(\bigotimes_{h=1}^{m} T_{h}^{\otimes q_{h}N}) \geq Q(N)^{1+\tau} \prod_{h=1}^{m} V_{\tau}(T_{h})^{q_{h}N}, \end{split}$$

that is,

$$2V_{\tau}(T)^{N} \geq Q(N)^{\tau} \prod_{h=1}^{m} V_{\tau}(T_{h})^{q_{h}N}.$$

Taking the *N*-th root and considering the limit as  $N \to \infty$ , we get the required inequality.

Since we proved the inequality for all rational probability distributions q, it also holds for arbitrary probability distributions by continuity, approximating q by rational distributions with the same support.

**Remark 4.11.** Lemma 4.10 is a direct improvement over the laser method, which, when applied to partially direct sums, gives the bound  $V_{\tau}(T) \geq 2^{\frac{2}{3}H(q)} \prod_{h=1}^{m} V_{\tau}(T_h)^{q_h}$ . Strassen applies this bound in the analysis of the tensor  $\langle n, 1, 1 \rangle \oplus \langle 1, n, 1 \rangle$ , now often called Strassen's tensor, which has border rank n+1, see [Str87, Lemma 7.4]. The improved bound of Lemma 4.10 gives  $\omega \leq \log_6 64 \lesssim 2.32112$  for n=3, better than the bounds obtained from Coppersmith-Winograd tensors.

By optimizing the inequality in Lemma 4.10, we can prove superadditivity of  $V_{\tau}(T)^{1/\tau}$  with respect to partially direct sums.

**Lemma 4.12.** Let 
$$\frac{2}{3} \le \tau \le \frac{\omega}{3}$$
 and  $T = \bigoplus_{h=1}^{m} T_h$ . Then  $V_{\tau}(T)^{1/\tau} \ge \sum_{h=1}^{m} V_{\tau}(T_h)^{1/\tau}$ .

## PDF page 15

*Proof.* From Lemma 4.10 we have for every probability distribution q on [m] the inequality

$$V_{\tau}(T)^{1/\tau} \ge 2^{H(q)} \prod_{h=1}^{m} \left( V_{\tau}(T_h)^{1/\tau} \right)^{q_h}.$$

By maximizing the right-hand side over all probability distributions (see Lemma 2.8) we obtain the required superadditivity.  $\Box$ 

## 5 Degenerations of polynomial multiplication tensors

In this section we discuss the main relations between polynomial multiplication tensors used in the proof of the main result. We mostly follow the ideas of [OAI26], but prove slightly more general statements.

The first degeneration, which we use to prove the concavity of  $V_{\tau}(PM_{a,b})^{1/\tau}$  with respect to the parameter b, is a reflection of a common pattern in algebra which gives degenerations of filtered algebraic structures into graded algebraic structures of the same kind.

**Lemma 5.1.** Suppose  $U, V, V_0, V_1, W, W_0, W_1$  are vector spaces,  $\iota_V \colon V_0 \to V$ ,  $\pi_V \colon V \to V_1$  and  $\iota_W \colon W_0 \to W$  and  $\pi_W \colon W \to W_1$  are linear maps such that  $\pi_V$  is surjective,  $\iota_W$  is injective, and  $\pi_W \iota_W = 0$ . Let  $\varphi \colon U \times V \to W$  and  $\varphi_i \colon U \times V_i \to W_i$  be bilinear maps such that for every  $u \in U$ ,  $v_0 \in V_0$ , and  $v \in V$ , the identities  $\varphi(u, \iota_V(v_0)) = \iota_W(\varphi_0(u, v_0))$  and  $\varphi_1(u, \pi_V(v)) = \pi_W(\varphi(u, v))$  hold. Denote by  $T, T_0$ , and  $T_1$  the structure tensors of  $\varphi$ ,  $\varphi_0$ , and  $\varphi_1$  respectively. Then  $T \trianglerighteq T_0 \circledast T_1$ .

*Proof.* Since  $\pi_V$  is surjective, it has an injective right inverse which we denote by  $\alpha_V \colon V_1 \to V$ , and since  $\iota_W$  is injective, it has a surjective left inverse  $\beta_W \colon W \to W_0$ . The maps  $\iota_V$  and  $\alpha_V$  map elements of  $V_0$  and  $V_1$  to V, and the maps  $\beta_W$  and  $\pi_W$  map W to  $W_0$  and  $W_1$  respectively. Consider how these maps interact with the bilinear map  $\varphi$ .

For every  $u \in U$  and  $v_0 \in V_0$  we have

$$\beta_W \varphi(u, \iota_V(v_0)) = \beta_W \iota_W \varphi_0(u, v_0) = \varphi_0(u, v_0)$$

and

$$\pi_W \varphi(u,\iota_V(v_0)) = \pi_W \iota_W \varphi_0(u,v_0) = 0.$$

In addition, for every  $u \in U$  and  $v_1 \in V_1$  we have

$$\pi_W \varphi(u, \alpha_V(v_1)) = \varphi_1(u, \pi_V \alpha_V(v_1)) = \varphi_1(u, v_1).$$

Let  $B(\varepsilon)$ :  $V_0 \oplus V_1 \to V$  be the family of linear maps acting as  $\iota_V$  on  $V_0$  and  $\varepsilon \alpha_V$  on  $V_1$ , and let  $C(\varepsilon)$ :  $W \to W_0 \oplus W_1$  be the family  $\beta_W + \varepsilon^{-1} \pi_W$ . We have

$$C(\varepsilon)\varphi(u,B(\varepsilon)(v_0+v_1)) = \beta_W\varphi(u,\iota_V(v_0)) + \varepsilon^{-1}\pi_W\varphi(u,\iota_V(v_0)) + \varepsilon\beta_W\varphi(u,\alpha_V(v_1)) + \pi_W\varphi(u,\alpha_V(v_1)) = \varphi_0(u,v_0) + \varepsilon^{-1} \cdot 0 + \varepsilon\beta_W\varphi(u,\alpha_V(v_1)) + \varphi_1(u,v_1) \rightarrow \varphi_0(u,v_0) + \varphi_1(u,v_1),$$

that is,  $(id \otimes B(\varepsilon)^* \otimes C(\varepsilon))$  gives a degeneration from T to  $T_0 + T_1 \in U^* \otimes (V_0^* \oplus V_1^*) \otimes (W_0 \oplus W_1)$ , and the last sum is partially direct.

**Remark 5.2.** Lemma 5.1 is most useful when the maps  $\pi_V$  and  $\pi_W$  are the projections to  $V/\iota_V(V_0)$  and  $W/\iota_W(W_0)$  (or, what is essentially the same, the maps  $\iota_V$ ,  $\pi_V$  and  $\iota_W$ ,  $\pi_W$  form short exact sequences). If the compatibility condition  $\iota_W \varphi_0(u, v_0) = \varphi(u, \iota_V(v_0))$  holds in this situation, then the bilinear map  $\varphi/(V_0, W_0)$ :  $U \times V/\iota_V(V_0) \to W/\iota_W(W_0)$  given by  $(\varphi/(V_0, W_0))(u, [v]) = [\varphi(u, v)]$  is well defined and is the only map that satisfies the second compatibility condition, and we have  $\varphi \triangleright \varphi_0 \oplus \varphi/(V_0, W_0)$ .

## PDF page 16

**Lemma 5.3.** *For all integers a, b, p such that a, p*  $\geq$  1 *and b*  $\geq$  2*, we have* 

$$\mathrm{PM}_{a,b} \otimes \langle 1,1,p+1 \rangle \trianglerighteq \mathrm{PM}_{a,b-1} \otimes \langle 1,1,p \rangle \oplus \mathrm{PM}_{a,b+p} \,.$$

*Proof.* Let  $V = \mathbb{F}[x,y]_{< b < p+1}$ ,  $V_0 = \mathbb{F}[x,y]_{< b < 1, < p}$ , and  $V_1 = \mathbb{F}[x]_{< b + p}$ . Consider the maps  $\iota_V \colon V_0 \to V$  and  $\pi_V \colon V \to V_1$  given by  $\iota_V \colon g \mapsto (x-y)g$  and  $\pi_V \colon f \mapsto f(x,x)$ . Similarly, let  $W = \mathbb{F}[x,y]_{< a+b-1, < p+1}$ ,  $W_0 = \mathbb{F}[x,y]_{< a+b-2, < p}$ ,  $W_1 = \mathbb{F}[x]_{< a+b+p-1}$ , and let  $\iota_W \colon W_0 \to W$  and  $\pi_W \colon W \to W_1$  be again given by  $\iota_W \colon g \mapsto (x-y)g$  and  $\pi_W \colon f \mapsto f(x,x)$ . Clearly,  $\pi_V$  is surjective,  $\iota_W$  is injective, and  $\pi_W \iota_W = 0$ . The maps  $\iota_V, \pi_V$  and  $\iota_W, \pi_W$  respect multiplication by polynomials in  $\mathbb{F}[x]_{< a}$ , that is, for every  $f \in \mathbb{F}[x]_{< a}$  we have  $f \cdot \iota_V(g) = \iota_W(fg)$  and  $f \cdot \pi_V(g) = \pi_W(fg)$ .

Let M be the structure tensor of the polynomial multiplication  $\mathbb{F}[x]_{< a} \times V \to W$ , and  $M_i$  be the structure tensors of the polynomial multiplication  $\mathbb{F}[x]_{< a} \times V_i \to W_i$ . By Lemma 5.1 we have  $M \trianglerighteq M_0 \oplus M_1$ .

Note that for  $g = \sum_{h=0}^p g_h y^h \in \mathbb{F}[x,y]_{< b, < p+1}$  we have  $fg = \sum_{h=0}^p f g_h y^h$ , which means that M is a partially direct sum with respect to the decomposition  $\mathbb{F}[x,y]_{< b, < p+1} = \bigoplus_{h=0}^p y^h \mathbb{F}[x]_{< b}$  (and analogously for  $\mathbb{F}[x,y]_{< a+b-1, < p+1}$ ), with each summand being  $PM_{a,b}$ . Thus,  $M \cong PM_{a,b}^{\bigoplus (p+1)} \cong PM_{a,b} \otimes \langle 1,1,p+1 \rangle$ . Similarly,  $M_0 \cong PM_{a,b-1} \otimes \langle 1,1,p \rangle$ . It is clear that  $M_1 = PM_{a,b+p}$ .

**Corollary 5.4.** We have  $V_{\tau}(PM_{a,b})^{1/\tau} \geq \frac{pV_{\tau}(PM_{a,b-1})^{1/\tau} + V_{\tau}(PM_{a,b+p})^{1/\tau}}{p+1}$  for all  $\frac{2}{3} \leq \tau \leq \frac{\omega}{3}$  and all integers  $a, p \geq 1, b \geq 2$ .

*Proof.* Using Lemma 4.6 (6) and the superadditivity inequality given by applying Lemma 4.12 to the degeneration from the preceding Lemma, we obtain

$$\begin{split} (p+1)V_{\tau}(\mathrm{PM}_{a,b})^{1/\tau} &= V_{\tau}(\mathrm{PM}_{a,b} \otimes \langle 1,1,p+1 \rangle)^{1/\tau} \geq \\ &\geq V_{\tau}(\mathrm{PM}_{a,b-1} \otimes \langle 1,1,p \rangle)^{1/\tau} + V_{\tau}(\mathrm{PM}_{a,b+p})^{1/\tau} = pV_{\tau}(\mathrm{PM}_{a,b-1})^{1/\tau} + V_{\tau}(\mathrm{PM}_{a,b+p})^{1/\tau}. \end{split}$$

In particular, when p = 1, we get the degeneration

$$PM_{a,b} \otimes \langle 1, 1, 2 \rangle \geq PM_{a,b-1} \oplus PM_{a,b+1}$$

from the proof of [OAI26, Lemma 4.1]. This yields the inequality

$$V_{\tau}(\mathrm{PM}_{a,b})^{1/\tau} \geq \frac{V_{\tau}(\mathrm{PM}_{a,b-1})^{1/\tau} + V_{\tau}(\mathrm{PM}_{a,b+1})^{1/\tau}}{2},$$

which gives discrete concavity of  $V_{\tau}(PM_{a,b})^{1/\tau}$  with respect to b.

**Lemma 5.5.**  $PM_{a,a+b+c+d-1} \trianglerighteq PM_{a,b} \oplus (23) \cdot PM_{a,c} \oplus PM_{a,d}$  for all positive integers a, b, c, d.

*Proof.* Consider the decompositions

$$\mathbb{F}^{a+b+c+d-1} = V_1 \oplus V_2 \oplus V_3$$
,  $\mathbb{F}^{2a+b+c+d-2} = W_1 \oplus W_2 \oplus W_3$ ,

where

$$V_1 = \text{span}\{e_1, \dots, e_b\},\$$
  
 $V_2 = \text{span}\{e_{b+1}, \dots, e_{a+b+c-1}\},\$   
 $V_3 = \text{span}\{e_{a+b+c}, \dots, e_{a+b+c+d-1}\},\$ 

and

$$W_1 = \text{span}\{e_1, \dots, e_{a+b-1}\},\$$

## PDF page 17

$$W_2 = \text{span}\{e_{a+b}, \dots, e_{a+b+c-1}\},$$
  
 $W_3 = \text{span}\{e_{a+b+c}, \dots, e_{2a+b+c+d-2}\}.$ 

The tensor PM*a*,*a*+*b*+*c*+*d*−<sup>1</sup> decomposes into the sum

$$PM_{a,a+b+c+d-1} = T_1 + T_{21} + T_2 + T_{23} + T_3,$$

where

$$T_{1} = \sum_{i=1}^{a} \sum_{j=1}^{b} e_{i} \otimes e_{j} \otimes e_{i+j-1} \in \mathbb{F}^{a} \otimes V_{1} \otimes W_{1},$$

$$T_{21} = \sum_{i=1}^{a} \sum_{j=b+1}^{a+b-i} e_{i} \otimes e_{j} \otimes e_{i+j-1} \in \mathbb{F}^{a} \otimes V_{2} \otimes W_{1},$$

$$T_{2} = \sum_{i=1}^{a} \sum_{j=a+b+1-i}^{a+b+c-i} e_{i} \otimes e_{j} \otimes e_{i+j-1} \in \mathbb{F}^{a} \otimes V_{2} \otimes W_{2},$$

$$T_{23} = \sum_{i=1}^{a} \sum_{j=a+b+c+1-i}^{a+b+c-1} e_{i} \otimes e_{j} \otimes e_{i+j-1} \in \mathbb{F}^{a} \otimes V_{2} \otimes W_{3},$$

$$T_{3} = \sum_{i=1}^{a} \sum_{j=a+b+c}^{a+b+c+d-1} e_{i} \otimes e_{j} \otimes e_{i+j-1} \in \mathbb{F}^{a} \otimes V_{3} \otimes W_{3}.$$

Empty sums are understood to be zero.

Let *B*(*ε*) act as the identity on *V*<sup>1</sup> and *V*<sup>3</sup> and as multiplication by *ε* on *V*2. Similarly, let *C*(*ε*) act as the identity on *W*<sup>1</sup> and *W*<sup>3</sup> and as multiplication by *ε* <sup>−</sup><sup>1</sup> on *W*2. Then

$$(\operatorname{id} \otimes B(\varepsilon) \otimes C(\varepsilon))\operatorname{PM}_{a,a+b+c+d-1} = T_1 + \varepsilon T_{21} + T_2 + \varepsilon T_{23} + T_3.$$

The right-hand side is polynomial in *ε*, and its value at *ε* = 0 is *T*<sup>1</sup> + *T*<sup>2</sup> + *T*3. Hence

$$PM_{a,a+b+c+d-1} \ge T_1 + T_2 + T_3 = T_1 \oplus T_2 \oplus T_3.$$

Under the natural coordinate identifications, *T*<sup>1</sup> = PM*a*,*<sup>b</sup>* . For the third block, define isomorphisms

$$B_3: V_3 \longrightarrow \mathbb{F}^d$$
,  $C_3: W_3 \longrightarrow \mathbb{F}^{a+d-1}$ 

by

$$B_3(e_j) = e_{j-a-b-c+1}, C_3(e_k) = e_{k-a-b-c+1}.$$

Writing *r* = *j* − *a* − *b* − *c* + 1, we obtain

$$(\mathrm{id} \otimes B_3 \otimes C_3) T_3 = \sum_{i=1}^a \sum_{r=1}^d e_i \otimes e_r \otimes e_{i+r-1} = \mathrm{PM}_{a,d}.$$

For the middle block, first rewrite

$$T_2 = \sum_{i=1}^a \sum_{k=a+b}^{a+b+c-1} e_i \otimes e_{k-i+1} \otimes e_k.$$

Define isomorphisms

$$B_2: V_2 \longrightarrow \mathbb{F}^{a+c-1}, \qquad C_2: W_2 \longrightarrow \mathbb{F}^c$$

by

$$B_2(e_j) = e_{a+b+c-j}, C_2(e_k) = e_{a+b+c-k}$$

.

## PDF page 18

With r = a + b + c - k, this gives

$$(id \otimes B_2 \otimes C_2)T_2 = \sum_{i=1}^a \sum_{r=1}^c e_i \otimes e_{i+r-1} \otimes e_r$$
$$= (23) \cdot PM_{a,c}.$$

All these identifications act as the identity on the first factor. Their maps on the second and third factors can therefore be combined blockwise, yielding

$$T_1 \oplus T_2 \oplus T_3 \cong PM_{a,b} \oplus (23) \cdot PM_{a,c} \oplus PM_{a,d}$$
.

Combining this equivalence with the degeneration above proves the claim.

Figure 1: Decomposition used in Lemma 5.5. The column blocks correspond to the subspaces  $V_1$ ,  $V_2$ ,  $V_3$ , and the row blocks to  $W_1$ ,  $W_2$ ,  $W_3$ .

**Corollary 5.6.**  $V_{\tau}(\mathrm{PM}_{a,4a-1})^{1/\tau} \geq 3V_{\tau}(\mathrm{PM}_{a,a})^{1/\tau}$  for all  $\frac{2}{3} \leq \tau \leq \frac{\omega}{3}$  and all positive integers a.

*Proof.* In the previous Lemma, take a = b = c = d and apply Lemma 4.12.

# 6 Lower bound on the value of polynomial multiplication tensors

We are now ready to prove the lower bound on  $V_{\tau}(PM_{a,b})$  and, as its implication, the upper bound on the matrix multiplication exponent  $\omega$ .

**Lemma 6.1.** For all  $\frac{2}{3} \le \tau \le \frac{\omega}{3}$  and for every positive integer a, it holds that


$$V_{\tau}(PM_{a,a})^{1/\tau} \ge \frac{1}{2\Gamma(\frac{4}{3})} \frac{\Gamma(a + \frac{1}{3})}{\Gamma(a)} (3a - 1) \ge a^{\frac{4}{3}}.$$
 (6.1)

*Proof.* Let  $P(a,b) = V_{\tau}(PM_{a,b})^{1/\tau}$ . The function P satisfies the following properties: P(1,a) = a, since  $PM_{1,a} \cong \langle 1,1,a \rangle$  and therefore  $V_{\tau}(PM_{1,a}) = a^{\tau}$ ; P(a,b) = P(b,a), because  $PM_{b,a} = (12) \cdot PM_{a,b}$ ; and the inequalities  $P(a,b) \geq \frac{pP(a,b-1)+P(a,b+p)}{p+1}$  and  $P(a,4a-1) \geq 3P(a,a)$  obtained in the previous Section.

## PDF page 19

The concavity together with  $P(a, 4a-1) \ge 3P(a, a)$  allows us to bound P(a+1, a+1) in terms of P(a, a). Applying the concavity inequality with b = a+1, p = 3a-2, we get

$$P(a+1,a) \ge \frac{(3a-2)P(a,a)+P(a,4a-1)}{3a-1} \ge \frac{(3a-2)P(a,a)+3P(a,a)}{3a-1} = \frac{3a+1}{3a-1}P(a,a),$$

and applying the same inequality for  $P(a+1,\cdot)$  with b=a+1, p=3a+2,

$$P(a+1,a+1) \ge \frac{(3a+2)P(a+1,a) + P(a+1,4a+3)}{3a+3} \ge \frac{(3a+2)P(a+1,a) + 3P(a+1,a+1)}{3a+3} = \frac{3a+2}{3a+3}P(a+1,a) + \frac{P(a+1,a+1)}{a+1},$$

which we rewrite as

$$\frac{a}{a+1}P(a+1,a+1) \ge \frac{3a+2}{3a+3}P(a+1,a) \ge \frac{(3a+1)(3a+2)}{(3a-1)(3a+3)}P(a,a),$$

or


$$P(a+1,a+1) \ge \frac{(3a+1)(3a+2)}{3a(3a-1)}P(a,a). \tag{6.2}$$

By induction, using P(1,1) = 1 as the base, we get

$$P(a,a) \ge \prod_{i=1}^{a-1} \frac{(3i+1)(3i+2)}{3i(3i-1)} = \prod_{i=1}^{a-1} \frac{3i+2}{3i-1} \cdot \prod_{i=1}^{a-1} \frac{3i+1}{3i} = \frac{3a-1}{2} \prod_{i=1}^{a-1} \frac{3i+1}{3i},$$

where in the last equality we note that the first product is telescopic. This bound can be expressed in terms of gamma-functions as


$$P(a,a) \ge \frac{3a-1}{2} \prod_{i=1}^{a-1} \frac{3i+1}{3i} = \frac{3a-1}{2} \prod_{i=1}^{a-1} \frac{i+\frac{1}{3}}{i} = \frac{3a-1}{2} \frac{\Gamma(a+\frac{1}{3})}{\Gamma(\frac{4}{3})\Gamma(a)} = \frac{1}{2\Gamma(\frac{4}{3})} \frac{\Gamma(a+\frac{1}{3})}{\Gamma(a)} (3a-1), \quad (6.3)$$

which proves the first inequality in Eq. (6.1).

The coefficient in Eq. (6.2) is lower bounded by

$$\frac{(3a+1)(3a+2)}{3a(3a-1)} = \left(1+\frac{1}{3a}\right)\left(1+\frac{3}{3a-1}\right) \ge \left(1+\frac{1}{3a}\right)\left(1+\frac{1}{a}\right) \ge \left(1+\frac{1}{a}\right)^{\frac{4}{3}} = \frac{(a+1)^{\frac{4}{3}}}{a^{\frac{4}{3}}}.$$

Applying this inequality by induction shows the second inequality in Eq. (6.1).

**Remark 6.2.** Applying Stirling's approximation  $\Gamma(x) = \sqrt{\frac{2\pi}{x}} \left(\frac{x}{e}\right)^x (1 + o(1))$  to Eq. (6.3), we obtain a better asymptotic bound on P(a,a):  $\frac{\Gamma(a+\frac{1}{3})}{\Gamma(a)} = a^{\frac{1}{3}}(1+o(1))$  and

$$P(a,a) \ge \frac{3}{2\Gamma(\frac{4}{3})}a^{\frac{4}{3}}(1+o(1)),$$

where the coefficient satisfies  $\frac{3}{2\Gamma(\frac{4}{3})} \in (1.67976, 1.67977)$ .

**Theorem 6.3.**  $\omega \leq \frac{9}{4}$ .

*Proof.* By using Lemma 2.6, the inequality Corollary 4.9 between asymptotic rank and value for PM<sub>a,a</sub>, and Lemma 6.1 with  $\tau = \omega/3$ , we have for all  $a \ge 1$ ,

$$2a-1=\widetilde{\mathrm{R}}(\mathrm{PM}_{a,a})\geq V_{\omega/3}(\mathrm{PM}_{a,a})\geq a^{\frac{4}{9}\omega}.$$

In order for this inequality to be true for all  $a \ge 1$ , it must hold that  $\frac{4}{9}\omega \le 1$ , that is,  $\omega \le \frac{9}{4}$ .

## PDF page 20

## **Acknowledgments**

The authors acknowledge the financial support by the European Union (ERC Grant SYMOP-TIC, 101040907), by the Deutsche Forschungsgemeinschaft (DFG, German Research Foundation, 556164098), by the Deutsche Forschungsgemeinschaft under Germany's Excellence Strategy –EXC-2111– 390814868, by the German Federal Ministry of Research, Technology and Space (QuSol, 13N17173), the Klaus Tschira Foundation, and the ChatGPT for Academic Researchers program.

## **AI disclosure**

We used ChatGPT to help us understand the arguments in [\[OAI26\]](#page-20-0) and to proofread the manuscript.

## **References**

- [AFT11] B. Alexeev, M. A. Forbes, and J. Tsimerman, *Tensor rank: Some lower and upper bounds*, 2011 IEEE 26th Annual Conference on Computational Complexity, 2011, pp. 283–291. [7](#page-6-2)
- [AvdBZ26] A. Amanov, M. van den Berg, and J. Zuiddam, *Multiplying matrices via polynomials: exposition and barriers*, [arXiv:2610.30054,](https://arxiv.org/abs/2610.30054) 2026. [4](#page-3-3)
- [AVW21] J. Alman and V. Vassilevska Williams, *A refined laser method and faster matrix multiplication*, Proceedings of the 2021 ACM-SIAM Symposium on Discrete Algorithms (SODA), Society for Industrial and Applied Mathematics, 2021, pp. 522– 539. [2](#page-1-4)
- [CW90] D. Coppersmith and S. Winograd, *Matrix multiplication via arithmetic progressions*, Journal of Symbolic Computation **9** (1990), no. 3, 251–280, Computational algebraic complexity editorial. [1,](#page-0-1) [2,](#page-1-4) [11](#page-10-3)
- [DEK<sup>+</sup> 26] E. Dupont, M. Eisenberger, B. Kozlovskii, A. Mehrabian, F. J. R. Ruiz, A. See, R. Zhou, J. Alman, V. Vassilevska Williams, and M. Balog, *Improving the matrix multiplication exponent with modern optimization and AlphaEvolve*, [arXiv:2608.16884,](https://arxiv.org/abs/2608.16884) 2026. [2](#page-1-4)
- [DWZ23] R. Duan, H. Wu, and R. Zhou, *Faster matrix multiplication via asymmetric hashing*, 2023 IEEE 64th Annual Symposium on Foundations of Computer Science (FOCS), 2023, pp. 2129–2138. [2](#page-1-4)
- [Fil26] Y. Filmus, *Matrix multiplication from block identities*, [https://github.com/](https://github.com/YuvalFilmus/matrix-multiplication-block-identities) [YuvalFilmus/matrix-multiplication-block-identities,](https://github.com/YuvalFilmus/matrix-multiplication-block-identities) 2026, Manuscript and accompanying Lean formalization. [4](#page-3-3)
- [KMZ20] S. Kopparty, G. Moshkovitz, and J. Zuiddam, *Geometric rank of tensors and subrank of matrix multiplication*, Proceedings of the 35th Computational Complexity Conference (Dagstuhl, DEU), Leibniz International Proceedings in Informatics (LIPIcs), vol. 169, Schloss Dagstuhl–Leibniz-Zentrum fuer Informatik, 2020, pp. 35:1–35:21. [11](#page-10-3)
- [LG14] F. Le Gall, *Powers of tensors and fast matrix multiplication*, Proceedings of the 39th International Symposium on Symbolic and Algebraic Computation (New York, NY, USA), ISSAC '14, Association for Computing Machinery, 2014, pp. 296–303. [2](#page-1-4)
- [Lü26] H. Lü, *Polynomial separation of a shared tensor leg and matrix multiplication in arbitrary characteristic*, [arXiv:2610.18914,](https://arxiv.org/abs/2610.18914) 2026. [4](#page-3-3)

## PDF page 21

- [OAI26] OpenAI, *An Upper Bound of* 9/4 *for the Matrix Multiplication Exponent*, OpenAI Math Release preprint [OAI:Matrix-Multiplication-Nine-Fourths-October-2-2026,](https://github.com/openai/math/blob/main/preprints/Matrix-Multiplication-Nine-Fourths-October-2-2026/paper.pdf) 2026. [1,](#page-0-1) [3,](#page-2-1) [9,](#page-8-1) [14,](#page-13-2) [15,](#page-14-2) [16,](#page-15-1) [20](#page-19-10)
- [Pas26] R. Pass, *Matrix multiplication from polynomial packings: A constructive and elementary proof of ω* ≤ 9/4, [arXiv:2610.28627,](https://arxiv.org/abs/2610.28627) 2026. [4](#page-3-3)
- [Sch81] A. Schönhage, *Partial and total matrix multiplication*, SIAM Journal on Computing **10** (1981), no. 3, 434–455. [1,](#page-0-1) [7,](#page-6-2) [8](#page-7-3)
- [Shp26] A. Shpilka, *Exposition of OpenAI's matrix multiplication in exponent* 9/4 *(and an explicit algorithm)*, [https://eccc.weizmann.ac.il/report/2026/281/,](https://eccc.weizmann.ac.il/report/2026/281/) October 2026. [4](#page-3-3)
- [Son26] Z. Song, *Faster asymmetric rectangular matrix multiplication*, [SSRN:7600178,](https://ssrn.com/abstract=7600178) October 2026. [4](#page-3-3)
- [Sto10] A. J. Stothers, *On the complexity of matrix multiplication*, Ph.D. thesis, University of Edinburgh, 2010. [2](#page-1-4)
- [Str86] V. Strassen, *The asymptotic spectrum of tensors and the exponent of matrix multiplication*, 27th Annual Symposium on Foundations of Computer Science, 1986, pp. 49– 54. [1](#page-0-1)
- [Str87] , *Relative bilinear complexity and matrix multiplication*, Journal für die reine und angewandte Mathematik **375/376** (1987), 406–443. [2,](#page-1-4) [11,](#page-10-3) [14](#page-13-2)
- [Str88] , *The asymptotic spectrum of tensors*, Journal für die reine und angewandte Mathematik **384** (1988), 102–152. [1](#page-0-1)
- [Uzn26] P. Uzna ´nski, *Rectangular matrix multiplication from polynomial products*, [arXiv:2610.10494,](https://arxiv.org/abs/2610.10494) 2026. [4](#page-3-3)
- [VW12] V. Vassilevska Williams, *Multiplying matrices faster than Coppersmith-Winograd*, Proceedings of the Forty-Fourth Annual ACM Symposium on Theory of Computing (New York, NY, USA), STOC '12, Association for Computing Machinery, 2012, pp. 887–898. [2](#page-1-4)
- [VWXXZ24] V. Vassilevska Williams, Y. Xu, Z. Xu, and R. Zhou, *New bounds for matrix multiplication: from alpha to omega*, Proceedings of the 2024 Annual ACM-SIAM Symposium on Discrete Algorithms (SODA), Society for Industrial and Applied Mathematics, 2024, pp. 3792–3835. [2](#page-1-4)
