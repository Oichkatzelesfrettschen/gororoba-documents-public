Source: https://doi.org/10.22331/q-2023-02-21-931
PDF sha256: 639752f07f10034c69853e2cd4b731d4b1519aeabc4b436c89d02dde104aebcf
License: https://creativecommons.org/licenses/by/4.0/
Language: eng
Fidelity: machine-gated

# Transcription of heurtel_2023_perceval_software_platform_discrete_variable_photonic_quantum_computing.pdf

Transcription of `heurtel_2023_perceval_software_platform_discrete_variable_photonic_quantum_computing.pdf` in this directory, 52 pages; each `## PDF page` heading marks a page of the PDF.

Method: pages 34 by Surya OCR 0.17.0 with Tesseract page orientation at 200 dpi (layout-ordered text, formulas as LaTeX between `<math>` tags), read from the page-image OCR pass of the documents repositories; pages 1-33, 35-52 from the PDF's own text layer (pdftotext version 26.10.0 with the TeX glyph-name table sha256 964f0780f6b9, one page at a time). No page was compared against its rendered image; OCR errors remain where a scan is unclear, so the PDF is the authority for every quotation.

## PDF page 1

Perceval: A Software Platform for Discrete Variable
Photonic Quantum Computing

arXiv:2204.00602v3 [quant-ph] 20 Feb 2023

Nicolas Heurtel1,2 , Andreas Fyrillas1,3 , Grégoire de Gliniasty1 , Raphaël Le Bihan1 ,
Sébastien Malherbe4 , Marceau Pailhas1 , Eric Bertasi1 , Boris Bourdoncle1 ,
Pierre-Emmanuel Emeriau1 , Rawad Mezher1 , Luka Music1 , Nadia Belabas3 ,
Benoît Valiron2 , Pascale Senellart3 , Shane Mansfield1 , and Jean Senellart1
1

Quandela, 7 Rue Léonard de Vinci, 91300 Massy, France

2

Université Paris-Saclay, Inria, CNRS, ENS Paris-Saclay, CentraleSupélec, LMF, 91190, 15 Gif-sur-Yvette, France

3

Centre for Nanosciences and Nanotechnology, CNRS, Université Paris-Saclay, UMR 9001, 10 Boulevard Thomas
Gobert, 91120, Palaiseau, France

4

Département de Physique de l’Ecole Normale Supérieure - PSL, 45 rue d’Ulm, 75230, Paris Cedex 05, France

We introduce Perceval , an open-source software platform for simulating and interfacing with discrete-variable photonic quantum computers, and describe its
main features and components. Its Python front-end allows photonic circuits
to be composed from basic photonic building blocks like photon sources, beam
splitters, phase-shifters and detectors. A variety of computational back-ends
are available and optimised for different use-cases. These use state-of-the-art
simulation techniques covering both weak simulation, or sampling, and strong
simulation. We give examples of Perceval in action by reproducing a variety of
photonic experiments and simulating photonic implementations of a range of
quantum algorithms, from Grover’s and Shor’s to examples of quantum machine
learning. Perceval is intended to be a useful toolkit for experimentalists wishing to easily model, design, simulate, or optimise a discrete-variable photonic
experiment, for theoreticians wishing to design algorithms and applications for
discrete-variable photonic quantum computing platforms, and for application
designers wishing to evaluate algorithms on available state-of-the-art photonic
quantum computers.

1 Introduction
Quantum computing has gained huge interest and momentum in recent decades because
of its promise to deliver computational advantages and speedups compared to the classical
computing paradigm. The essential idea is that information processing takes place on
physical devices, and if the components of those devices behave according to the laws of
quantum rather than classical physics then it opens the door to exploiting quantum effects
to process information in radically different and potentially advantageous ways.
Quantum algorithms like Shor’s factorisation algorithm [1], which gives an exponential
speedup over its best known classical counterpart, or Grover’s search algorithm [2], which
nicolas.heurtel@quandela.com
shane.mansfield@quandela.com
jean.senellart@quandela.com

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

1

## PDF page 2

gives a quadratic speedup over its classical counterparts, are often cited, and have captured
the imagination and provided motivation for the rapid developments that have taken place
in quantum technologies. However, for such algorithms to have practical significance will
require large-scale fault-tolerant quantum computers. Yet the quantum devices that are
available commercially or in research laboratories today are somewhat more limited and
belong, for now at least, to the so-called noisy-intermediate scale quantum (NISQ) regime
[3].
Of course NISQ devices are a necessary step on the path to large-scale fault-tolerant
quantum computers, but in principle they could already enable quantum computational
advantages [4] – in which they could outperform even the most powerful classical supercomputers available today – for tasks with practical relevance. Several experiments have
already claimed to demonstrate quantum computational advantage in sampling tasks [5–
9]. The practical significance of these is still being explored [10–12], but meanwhile many
other promising proposals for quantum algorithms that may deliver practical advantages
in this regime are also being pursued. Among others, these include the quantum variational eigensolver [13], universal function approximators like that of [14] (both of which
we will return to later in this paper), the quantum approximate optimisation algorithm
[15], as well as a host of other algorithms [16] with applications that range from chemistry
[17, 18] and many-body physics [19, 20] to combinatorial optimisation [21, 22] and machine
learning [23, 24].
In fact, a number of technological routes to building quantum computers are being
actively pursued, in which quantum information is encoded in very different kinds of physical systems. These include matter-based approaches that rely on superconducting circuits,
cold atoms, or trapped ions, but also light-based approaches in which photons are the basic information-carrying systems. Among these, photons have a privileged status, as they
are the natural and indeed only viable support for communicating quantum information,
which will eventually be required for networking quantum processors and devices. As such
they will necessarily be a part of any longer-term developments in quantum computational
hardware and infrastructure. More than this, photons provide viable routes to both NISQ
[25] and large-scale fault-tolerant quantum computing through measurement-based models
[26, 27] in their own right.
Perceval is a complete and efficient software platform for the discrete variable (DV)
model for photonic quantum computing.1 It especially uses Fock state descriptions of photons generated by sources, evolving through linear optical networks – composed for example
of beam splitters, phase shifters, waveplates or other linear optical components – and then
being detected. The familiar qubit and measurement-based models for quantum computing can be encoded within the DV model (see e.g. [25, 26]). However, the DV model is
also of significant interest in its own right – not least because it has led to some of the
first proposals [28] for quantum computational advantage to be demonstrated with NISQ
devices. This concerns a computational problem known as Boson Sampling, discussed in
detail in Section 4.2, which essentially consists of sampling from the output distribution
of photons that interfere in a generic interferometer. We will also demonstrate direct DV
photonic approaches to quantum machine learning in Section 4.6.
Perceval ’s features can be useful for designing, optimising, simulating, and eventually
transpiling DV linear optical circuits and executing them on cloud-based physical processors. Although Perceval provides bridges (see Section 3.2.6) with other open-source
1
Perceval does not aim to treat the continuous variable (CV) model of photonic quantum computing,
which is concerned with infinite dimensional observables of the electromagnetic field, and which is the
natural realm of the Strawberry Fields platform [29].

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

2

## PDF page 3

quantum computing toolkits [30] such as Qiskit [31], it further allows users to work at a
level that is closer to the photonic hardware than these toolkits regular gate-based qubit
quantum circuit model, which is already the focus of a number of other software platforms.
It is also more flexible and supports many more functionalities than existing packages for
linear optical quantum systems [32]. The finer-grained control of the physical hardware
can be valuable both for the NISQ regime, where it is crucial to achieve the maximum performance from the specific hardware resources available, and for optimising the building
block photonic modules in schemes for reaching the large-scale fault-tolerant regime.
Perceval is intended to be useful for experimentalists wishing to design photonic experiments, including allowing for realistic modelling of noise and imperfections, and for
computer scientists and theoreticians seeking to develop algorithms and applications for
photonic quantum computers. It is an open source platform that is intended for community
development via GitHub, the project forum website and an updated documentation.
Perceval integrates several state-of-the-art algorithms for running simulations optimised
with low-level single instruction, multiple data (SIMD) implementations, allowing users to
push close to the limits of classical simulability with desktop computers. Extensions to the
framework are also intended for high-performance computing (HPC) cluster deployment
which can permit simulation to scale further. Since version 0.7, Perceval is able to run
samples from real photonic chips through the Cloud, giving the user access in real-time
to the exact hardware characteristics of the photonic source (brightness, purity, indistinguishability), the chip, and the detectors. Remote computers are also available if the user
wants to perform classical simulation with greater computational power.2
The remainder of this white paper is structured as follows. We provide some brief
background on photonic quantum computing in Section 2, before outlining the structure
and key features of Perceval in Section 3, and then go on to give a number of illustrative
examples of Perceval in action in Section 4. The code of the examples can be found in
Appendix B. This paper is based on version 0.7.3 of Perceval .

2 Photonic Quantum Computing
Similar to the qubit quantum circuit model, the DV photonic model can be presented as
a gate-based model, in which states are prepared, transformed as they are acted upon by
gates, and measured.
We consider a number m ∈ N of spatial modes. Physically these could correspond to
waveguides in an integrated circuit, optical fibres, or paths in free space. Photon sources
prepare initial states in these spatial modes. These are number states |n⟩, where n is the
number of photons in the mode, or superpositions of number states. We use the shorthand
notation |0, 1⟩ for a two-mode system with state |0⟩ in the first and |1⟩ in the second, etc.
Unless otherwise specified, photons are assumed to be indistinguishable. Sometimes we
will wish to keep track of the polarisation of the photons, which can be achieved by further
splitting each spatial mode into two polarisation modes, e.g. horizontal (denoted by |H⟩)
and vertical (denoted by |V ⟩), and recording the (superpositions of) number states for
each. Perceval also allows the possibility of tracking other attributes of photons.
Transformations are performed on the states by evolving them through linear optical
networks. The simplest linear optical operations (gates) are: phase shifters, which act
on a single spatial mode, and beam splitters, which act on pairs of spatial modes. These
operations preserve photon number and are best described as unitary matrices that act on
2

More details on https://perceval.quandela.net/docs/notebooks/Remote%20computing.html

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

3

## PDF page 4

the creation operator of each mode (see [33,√34] for a more detailed treatment). A creation
operator is defined by its action a† |n⟩ = n + 1 |n + 1⟩. The unitary associated with a
phase shifter Pφ with phase parameter φ ∈ [0, 2π] is simply the scalar eiφ , while in the Rx
convention the unitary matrix associated to a beam splitter Bθ is given in Equation 1. We
have included for clarity the basis on which the matrix acts in gray above and on the left.
|1, 0⟩
⎛

θ
(2 )
⎝
⟨0, 1| i sin 2θ

⟨1, 0| cos
ÛBS (θ) =

( )

|0, 1⟩
i sin
cos

( )⎞
θ

( 2) ⎠ ,
θ
2

(1)

where the parameter θ relates to the reflectivity and |1, 0⟩ denotes the state in which the
photon travels in the first spatial mode. Perceval introduces all theoretically equivalent
beam splitter matrix conventions as shown in Table 1. The action of any linear optical
circuit is thus given by the unitary matrix obtained by composing and multiplying the
matrices associated with its elementary components. Interestingly, it can be shown that
conversely any unitary evolution can be decomposed into a combination of beam splitters
and phase shifters, e.g. in a ‘triangular’ [35] or ‘square’ [36] array.
Perceval also allows for swaps or permutations of spatial modes, and can include operations like waveplates, which act on polarisation modes of a single spatial mode and are
described by the following unitary [37]:
|H⟩
|V ⟩
)
⟨H| i sin (δ) cos (2ξ) + cos (δ)
i sin (δ) sin (2ξ)
.
ÛWP (δ, ξ) =
⟨V |
i sin (δ) sin (2ξ)
−i sin (δ) cos (2ξ) + cos (δ)
(

(2)

Here δ is a parameter proportional to the thickness of the waveplate and ξ represents
the angle of the waveplate’s optical axis in the {|H⟩ , |V ⟩} plane. Especially important is
the case that δ = π/2, known as a half-wave plate, which rotates linear polarisations in the
{|H⟩ , |V ⟩} plane. Quarter-wave
√ plates (δ = π/4) convert circular polarisations to linear
ones (e.g. |L⟩ = (|H⟩ + i |V ⟩)/ 2) and vice-versa.
Polarising beam splitters will convert a superposition of polarisation modes in a single
spatial mode to the corresponding equal-polarisation superposition of two spatial modes,
and vice versa, and so in this sense allow us to translate between polarisation and spatial
modes. The unitary matrix associated to a polarising beam splitter acting on the tensor
product of the spatial mode and the polarisation mode is
|H, 0⟩ |V, 0⟩ |0, H⟩ |0, V ⟩
⎞
⟨H, 0|
0
0
1
0
⟨V, 0| ⎜
1
0
0 ⎟
⎜ 0
⎟
ÛPBS =
⎜
⎟,
⟨0, H|⎝ 1
0
0
0 ⎠
⟨0, V |
0
0
0
1
⎛

(3)

where |H, 0⟩ denotes the single-photon state in which the photon travels in the first spatial
mode with a horizontal polarisation.
Similarly then, any unitary evolution on spatial and polarisation modes can be decomposed into an array of polarising beam splitters, beam splitters and phase shifters.
Finally measurement, or readout, is made by single photon detectors (these may be
partially or fully number resolving). Both photon generation and measurement are nonlinear operations. In particular, measurements can be used to induce probabilistic or postselected non-linearities in linear optical circuits. This could be used to further implement
feedforward, whereby measurement events condition parameters further along in a circuit.
Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

4

## PDF page 5

The basic post-selection-, feedforward- and polarisation-free (without polarisation modes or operations) fragment of the DV model described above is precisely the model considered by Aaronson and Arkhipov in [28]. For classical computers, simulating this simple
model, straightforward though its description may be, is known to be #P -hard, and up
to complexity-theoretic assumptions the same is true for approximate classical simulation. The reason for this essentially comes down to the fact that calculating the detection
statistics requires evaluating the permanents of unitary matrices, a problem which itself is
known to be #P-hard [38]. We describe this in a little more detail when we look at Boson
Sampling in Section 4.2.
Similarly the polarisation-free fragment was shown by Knill, Laflamme and Milburn
to be quantum computationally universal [25]. In particular, it can be used to represent
qubits and qubit logic gates.
Just as the bit – any classical two level system – is generally taken as the basic informational unit in classical computer science, the qubit – any two level quantum system – is
usually taken as the basic informational unit in quantum computer science. Photons have
many degrees of freedom and offer a rich variety of ways to encode qubits. One of the most
common approaches is to use the dual-rail path encoding of [25]. Each qubit is encoded
by one photon which may be in superposition over two spatial modes, which correspond
to the qubit’s computational basis states:
|0⟩qubit := |1, 0⟩ ,

|1⟩qubit := |0, 1⟩ .

(4)

Single-qubit unitary gates are particularly straightforward to implement in this encoding,
requiring only a fully parametrisable beam splitter, as in Equation 1, and a phase shifter.
An example of an entangling two-qubit gate (CNOT), which uses heralding, i.e. postselection over auxiliary modes, will be presented in Section 3.
Another common qubit encoding is the polarisation encoding, and indeed versions
of the KLM scheme also exist for this encoding [39]. Here each qubit is encoded in the
polarisation degree of freedom of a single photon. This encoding will be used in the example
of Section 4.3. In practice, encodings may be chosen based on the availability or ease of
implementation of different linear optical elements in laboratory settings. For instance
path-encoding is at present more accessible than polarisation encoding in integrated optics,
where linear optical circuits are implemented ‘on-chip’. Although we have discussed ways
of encoding qubit quantum circuits into the DV model, it should be reiterated that the
DV model has interesting features in its own right, and the examples of Boson Sampling
in Section 4.2 and quantum machine learning in Section 4.6 give some illustrations of
interesting applications that bypass qubit descriptions.
We have presented the idealised DV model, but it is important to note that in realistic implementations various noise, imperfections, and errors will arise. Perceval is also
intended as a tool for designing, modelling, simulating and optimising realistic DV linear optical circuits and experiments, and to incorporate realistic noise-models. We briefly
demonstrate how Perceval handles imperfect photon purity at source and distinguishability due to imperfect synchronisation in Section 4.1. Other relevant factors are losses at
all stages from source to detection, imperfect or imperfectly characterised linear optical
components, cross-talk effects, detector dark-counts, etc. Future versions of Perceval will
contain increasingly sophisticated and parametrised modelling of such factors.

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

5

## PDF page 6

3 Presentation of Perceval
3.1 Global Architecture
Perceval is a linear optical circuit development framework whose design is based on the
following core ideas:
• It is simple to use, both for theoretical and experimental physicists and for computer
scientists.
• It does not constrain the user to any framework-specific conventions that are theoretically equivalent (for example it was noticed early on that many different conventions
for beam splitters can be found in the literature).
• It provides state-of-the-art optimised algorithms – as benchmarked on specific use
cases.
• It provides – when possible and appropriate – access to symbolic calculations for
finding analytical solutions.
• It provides companion tools, such as a unitary matrix toolkit, and LATEXor HTML
rendering of algorithms.
• It incorporates realistic, parameterisable error and noise modelling.
• It aims to provide a seamless transition from simulators to actual photonic processors
(QPU). As such, most of the programmatic interfaces are designed for QPU control.
In particular, fixing a specific QPU automatically hides methods giving access to
properties (such as probability amplitudes) and features which would be unavailable
on the actual hardware.
Perceval is a modular object-oriented Python code, with optimised functions written
in C making use of SIMD vectorisation. In the following section, we give an overview of
the main classes available to the user. A full documentation is maintained on GitHub and
available online through the project website.

3.2 Main Classes
3.2.1

States

Information in a linear optical circuit is encoded in the state of photons in certain “modes”
that are defined by the circuit designer. States are implemented in Perceval by the following
two classes:
• BasicState is used to describe Fock states of n photons over m modes.By default,
photons are indistinguishable but each photon can be annotated, controlling its distinguishability. An annotation is a way to associate additional information to each
photon and can thus represent additional degrees of freedom — for instance, polarisation is represented as a photon annotation;
• StateVector extends BasicState to represent superpositions of states.

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

6

## PDF page 7

3.2.2

Circuits

The Circuit class provides a practical way to assemble a linear optical circuit from predefined elementary components, other circuits, or unitary matrices. It can also compute the
unitary matrix associated to a given circuit, or conversely decompose a unitary into a linear
optical circuit consisting of user-defined components. A library of predefined elementary
components is provided (see Table 1). Those components can be added on the desired
mode(s) on the right of a Circuit with the Circuit.add(modes, component) method.
An example of code using this class can be found in Code 1.
Name

Unitary Matrix

Representation

RX convention:
⎡

( )

θ
⎣
(2 )
iei(φtl +φbr ) sin 2θ

ei(φtl +φtr ) cos

iei(φbl +φtr ) sin
ei(φbl +φbr ) cos

( )⎤
θ

( 2) ⎦
θ
2

RY convention:
⎡

( )

θ
⎣
( 2)
ei(φtl +φbr ) sin 2θ

ei(φtl +φtr ) cos

Beam Splitter

−ei(φbl +φtr ) sin

( )⎤

ei(φbl +φbr ) cos

θ
2

θ

( 2) ⎦

H convention:
⎡

( )

θ
⎣
( 2)
ei(φtl +φbr ) sin 2θ

ei(φtl +φtr ) cos

[

Phase Shifter

Mode Permutation

ei(φbl +φtr ) sin

−ei(φbl +φbr ) cos
eiφ

⎡

0 1

⎤

⎣

⎦

1 0

i sin (δ) cos (2ξ) + cos (δ)

⎣

θ

(2 )⎦
θ
2

]

⎡

Wave Plate

( ) ⎤

i sin (δ) sin (2ξ)
−i sin (δ) cos (2ξ) + cos (δ)

i sin (δ) sin (2ξ)
⎡

⎤
⎦

⎤

0 0 1 0

⎢
⎢
⎢0 1 0
⎢
⎢
⎢1 0 0
⎣

Polarising
Beam Splitter

⎥
⎥
⎥
⎥
0⎥
⎦

0⎥

0 0 0 1
⎡

Polarising Rotator

⎣

cos (δ)

sin (δ)

− sin (δ) cos (δ)

⎤
⎦

Time Delay

Table 1: Components available in the components library. Note that the beam splitter differs from
the one given in Equation 1. The extra parameters allow the user to fix their own preferred convention
for the beam splitter. Perceval includes a library which allows the user to define their own personal set
of components, each with its own visual representation and unitary matrix. By default, all the phases
φ of the beam splitters are set to zero.

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

7

## PDF page 8

3.2.3

Back-ends

Perceval allows the user to choose between its four back-ends – CliffordClifford2017,
Naive, SLOS and Stepper – each one taking a different computational approach to circuit
simulation. They perform the following tasks:
• Sample individual single output states – CliffordClifford2017;
• Compute the probability, or probability amplitude, of obtaining a given output state
from a given input state – Naive;
• Describe the exact complete output state – SLOS, Stepper.
The CliffordClifford2017 Back-end. This back-end is the implementation of the
algorithm introduced in [40]. The algorithm, applied to Boson Sampling, aims to “produce
provably correct random samples from a particular
quantum) mechanical distribution”. Its
( n
time and space complexity are respectively O n2 + mn2 and O(m). The algorithm
has been implemented in C++, and uses an adapted Glynn algorithm [41] to efficiently
compute n simultaneous “sub-permanents”.
Recently, the same authors have proposed a faster algorithm in [42] with an average
time complexity of O(nρnθ ) for a number of modes m = θn which is linear in the number
of photons n, where:
(2θ + 1)2θ+1
ρθ =
(5)
(4θ)θ (θ + 1)θ+1
For example, taking θ = 2, which corresponds to dual rail (path encoding
without
)
55 n
auxiliary modes, the average performance of this algorithm is O n( 82 33 ) ≈ O(n1.8n )
as opposed to O(n2n ) for the original algorithm of [40]. The implementation of [42] in
Perceval is in progress.
The Naive Back-end. This back-end implements direct permanent calculation and is
therefore suited for single output probability computation with small memory cost. Both
Ryser’s [43] and Glynn’s [41] algorithms have been implemented. Extra care has been taken
on the implementation of these algorithms, with usage of different optimisation techniques
including native multithreading and SIMD vectorisation primitives. A benchmark of these
algorithms against the implementation present in the The Walrus library [44] is provided
in Figure 1.
The SLOS Back-end. The Strong Linear Optical Simulation SLOS algorithm developed
by a subset of the present authors is introduced in [45]. It unfolds
( ( the )full
) computation
m+n−1
path in memory, leading to a remarkable time complexity of O n
for computing
n
the full distribution. The current implementation also allows restrictive sets of outputs,
with average computing time in O(nρnθ ) for single output computation. As discussed in
[45], it is possible to use the SLOS algorithm in a hybrid manner that can combine both
weak and strong simulation, though it has not yet been implemented in the current
( ( version
))
of Perceval . The tradeoff in the SLOS algorithm is a huge memory usage of O n m+n−1
n
that limits usage to circuits with ≈ 20 photons on personal computers and with ≈ 24
photons on super-computers.
3

Following the methodology presented at https://the-walrus.readthedocs.io/en/latest/gallery/
permanent_tutorial.html.
Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

8

## PDF page 9

Figure 1: Comparison of the average time to calculate a permanent3 of an n × n Haar random matrix.
The processor is a 32 core, 3.1GHz Intel Haswell. For The Walrus, version 0.19 is used and installed
from pypi. The Ryser implementation is run on 4 or 32 threads. The Glynn implementation is run
on a single thread. What is interesting to note is that all implementations have convergence to the
theoretical performance but the factor between optimised and less optimised implementation still makes
a perceptible time difference for the end-user. Based on different behaviour between Ryser and Glynn
with n and potential multi-threading, Perceval has some built-in logic to switch between the two
algorithms.

The Stepper Back-end. This back-end takes a completely different approach. Without
computing the circuit’s overall unitary matrix first, it applies the unitary matrix associated
with the components (see Table 1) in each layer of the circuit one-by-one, simulating the
evolution of the state vector. The complexity of this back-end is therefore proportional to
the number of components. It has the nice features that:
• it can support more complex components like Time Delay;
• it is very flexible with simulating noise in the circuit, like photon loss, or more
generally with simulating any non-linear operation the user would wish to implement;
• it simplifies the debugging of circuits by exposing intermediate states.
The Stepper back-end is really meant for circuit simulation with losses or non linear
components. In all other cases, it is more efficient to directly consider the unitary matrix
of the whole circuit and compute the output state with SLOS, instead of performing a
computation for each component using the Stepper back-end.
Theoretical performances and specific features of the different back-ends are summarised in Table 2.
3.2.4

Processors

The Processor class allows the user to emulate a real photonic quantum processor, taking
into account the single photon source, the circuit and the detectors. The Perceval source
model allows tuning of the transmittance, multiple photon emission probability, and indistinguishability. By default, the source is perfect. The circuit can be composed of unitary
or non-unitary components. Detector imperfections can be emulated – one can switch
between number resolving detectors and threshold detectors. Post-selection features can
Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

9

## PDF page 10

Feature

CC2017

SLOS

Naive

Stepper

Sampling
Efficiency

O n2n + p(m, n2 ) (∗)

(**)

O n2n m+n−1
n

Single Output
Efficiency

N/A

(**)

O(n2n )

Full Distribution
Efficiency

N/A

O n m+n−1
n

O n2n m+n−1
n

Probability
Amplitude

No

Yes

Yes

Yes

Supports Symbolic
Computation

No

No

Yes

Yes

Supports
Time-Circuit

No

No

No

Yes

Practical
Limits (***)

n ≈ 30

n, m < 20

n ≈ 30

(

)

(

))

( (

(

(

(

))
(

(

(

(

))

o Nc m+n−1
n
))

))

o Nc m+n−1
n

Table 2: Theoretical performance and specific features of Perceval back-ends. (*) An implementation
based on “Faster Classical Boson Sampling” [42] is in progress; p is a polynomial function. (**) An
implementation of SLOS Sampling and single output efficiency is in progress. (***) Practical limits
are subjective and corresponding to a memory usage < 16Gb, and a usage time for a given function
of less than a few seconds. For Stepper, it is hard to evaluate exactly the complexity since it is
really proportional to the number of “components” (Nc ) and the size of the output space that are
circuit-specific.

also be added to a Processor via heralded modes and/or a final post-selection function.
See the Appendix A.4 for more details.
3.2.5

Algorithms

The algorithm library provides a set of tasks which can be performed on a Processor.
These tasks can be as simple as obtaining a sample result (see Appendix A.4), or slightly
more complex Analyzer will output a probability table of expected input-output correlations, as illustrated in Figure 4.
3.2.6

Bridges to Other Quantum Computing Toolkits

In order to facilitate work across multiple platforms, Perceval provides both a catalog of
predefined components and specific converters:
• The predefined component catalog is available in Perceval.components.catalog,
where each element is an instance of CatalogItem providing a ready-to-use circuit
(as_circuit() method), a processor (as_processor() method), and a complete
documentation (doc property).
• Converters to Perceval from other frameworks are available in perceval.converters.
Their task is to provide a photonic Perceval equivalent of circuits and algorithms defined in other open source frameworks. Currently a qiskit4 converter is available
and converters for tket and QLM are in development.
4

https://qiskit.org

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

10

## PDF page 11

Examples for both tools are provided in a notebook of the Perceval documentation.
3.2.7

Step-by-Step Example

The following code implements a simple linear optical circuit corresponding to a pathencoded CNOT gate (after post-selection in the coincidence basis) [46].
import perceval as pcvl
from perceval . components import BS
import numpy as np
theta_13 = BS . r_to_theta ( r = 1 / 3 )
cnot = ( pcvl . Circuit (6 , name = " Ralph CNOT " )
. add (( 0 , 1 ) , BS . H ( theta_13 , phi_bl = np . pi ,
phi_tr = np . pi /2 , phi_tl = - np . pi / 2 ) )
. add (( 3 , 4 ) , BS . H () )
. add (( 2 , 3 ) , BS . H ( theta_13 , phi_bl = np . pi ,
phi_tr = np . pi /2 , phi_tl = - np . pi / 2 ) )
. add (( 4 , 5 ) , BS . H ( theta_13 ) )
. add (( 3 , 4 ) , BS . H () ) )
pcvl . pdisplay ( cnot ) # displays the circuit
pcvl . pdisplay ( cnot . compute_unitary () , output_format = pcvl . Format . LATEX )
# outputs the unitary matrix of the circuit

Code 1: Implementation of the CNOT of [46]
Let us explain how it works. We remind that the CNOT gate is a two-qubit gate that
acts in the following way:
CNOT(|x, y⟩) = |x, x ⊕ y⟩ ,

(6)

i.e. it’s a controlled-not gate where the first qubit acts as control and the second qubit is
the target. We use dual-rail encoding (see Equation 4) and thus need four spatial modes
to represent the target and the control. We additionally need two auxiliary empty modes
to implement this post-selected linear optical CNOT. The circuit is made of three central
beam splitters of reflectivity 2/3, whereas the two to the left and right of the central ones
have a reflectivity of 1/2. The corresponding circuit displayed by Perceval is depicted in
Figure 2.

Figure 2: The circuit generated by Perceval, output of the Code 1.
The first and last spatial modes correspond to the auxiliary empty modes, the second
and third to the control qubit, and the fourth and fifth to the target qubit. The associated
Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

11

## PDF page 12

unitary matrix acting on the six spatial modes computed with Perceval is displayed in
Figure 3.
⎡ √3

√

3
√

⎢
⎢− 36i
⎢
⎢ 0
⎢
⎢
⎢ 0
⎢
⎢
⎣ 0

0

−√ 36i
3
3

0
0
0
0

0
0
√

0
0
√

3
3
√
− √33i
− 33i

−√ 33i

0

3
3

3
3

0
0
√

− 33i
0
√

0

√

3
3√

− 33

0
0
0
√

⎤

⎥
⎥
⎥
⎥
⎥
⎥
3 ⎥
3√ ⎥
⎥
− √33 ⎦

− 33

Figure 3: The unitary matrix computed symbolically, output of the Code 1.
We then need to post-select on measuring two (dual-rail encoded) qubits in the modes
corresponding to the target and the control, i.e. on measuring exactly one photon in the
second or third spatial modes and exactly one photon in the fourth or fifth spatial modes.
One can check that this measurement event happens with probability 1/9 – we call this
number the ‘performance’ of a post-selected gate. We say that the error rate is 0 if the
implementation of the gate is perfect (after post-selection). This computation can be done
with Perceval : we define a processor, use the SLOS back-end, and perform a full output
distribution and performance analysis, as illustrated in Figure 4.
def post_process ( output_state ) :
’’’ postselected states are those containing one photon in the modes
{1 , 2 } and the other in the modes {3 , 4 } ’’’
return ( output_state [ 1 ] + output_state [ 2 ] ) = = 1 \
and ( output_state [ 3 ] + output_state [ 4 ] ) = = 1
cnot_processor = pcvl . Processor ( " SLOS " , cnot )
cnot_processor . set_postprocess ( post_process )
states = {
pcvl . BasicState ( [0 ,
pcvl . BasicState ( [0 ,
pcvl . BasicState ( [0 ,
pcvl . BasicState ( [0 ,
}

1,
1,
0,
0,

0,
0,
1,
1,

1,
0,
1,
0,

0,
1,
0,
1,

0]):
0]):
0]):
0]):

" 00 " ,
" 01 " ,
" 10 " ,
" 11 "

analyzer = pcvl . algorithm . Analyzer ( cnot_processor , states )
analyzer . compute ( expected = { " 00 " : " 00 " , " 01 " : " 01 " , " 10 " : " 11 " , " 11 " : " 10 " } )
pcvl . pdisplay ( analyzer , output_format = pcvl . Format . LATEX )
print ( " = > performance = %s , fidelity = % . 1f % % " %
( pcvl . simple_float ( analyzer . performance ) [ 1 ] , analyzer . fidelity * 100 ) )

Code 2: Analysis of the input-output map of the CNOT from Code 1

4 Perceval in Action
In this section we provide examples of the Perceval software in use. We reproduce several
photonic experiments that implement important quantum algorithms and then demonstrate a photonic quantum machine learning algorithm on a simulated photonic quantum
processor.

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

12

## PDF page 13

00 01 10 11
00
1
0
0
0
01
0
1
0
0
10
0
0
0
1
11
0
0
1
0
=> performance=1/9, fidelity=100.0%
Figure 4: Output of Code 2

4.1 The Hong-Ou-Mandel Effect
4.1.1

Introduction

The Hong-Ou-Mandel (HOM) effect [47] is an interference effect between pairs of indistinguishable photons, which, when incident on a balanced beam splitter via the respective
input modes, will bunch and emerge together in either of the output modes with equal
probability. In 2002, Santori et al. demonstrated the HOM effect with a unique source of
single photons [48], evidencing the indistinguishability of consecutive photons and paving
the way to many developments in experimental quantum optics.
In this experiment, “two pulses separated by 2 ns and containing 0 or 1 photons, arrive
through a single-mode fibre. The pulses are interfered with each other using a Michelsontype interferometer with a (2 ns+∆t) path-length difference. [. . . ] The interferometer
outputs are collected by photon counters, and the resulting electronic signals are correlated
using a time-to-amplitude converter followed by a multi-channel analyser card, which generates a histogram of the relative delay time τ = t2 − t1 between a photon detection at one
counter (t1 ) and the other (t2 )” [48]. An equivalent experiment was carried out in [49]
with similar results, presented in Figure 5.

Figure 5: Measured correlation histogram between the HOM outputs in linear scale [49]. The red line
shows the theoretical histogram for a perfect two-photon interference.

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

13

## PDF page 14

4.1.2

Perceval Implementation

The implementation on Perceval uses a simple circuit composed of a beam splitter (corresponding to the main beam splitter of [48, Figure 3(a)]), the lower output mode of which
then passes through a 1-period time-delay, and then a second beam splitter on the modes
where the interference happens.
The circuit and result are presented in Figure 6. The resolution is less fine-grained than
the original experiments due to the absence of modelling of photon length in the current
implementation of Perceval . However, we clearly recognise the same distinctive peaks in
the relative amplitude. The very small coincidence rate at τ = 0 is the signature of photon
interference. The implementation of the algorithm is provided in Appendix.

(a)

(b)

Figure 6: Reproduction of the experiments of [48] and [49] in Perceval. (a) The circuit as constructed
in Perceval. (b) Time simulation is run with Perceval and the difference between two consecutive
detections on both arms is plotted. An imperfect source emitting a photon with a 30% probability,
(0)
and with probability 1% of generating two photons at each cycle has been simulated. This slight g2
imperfection explains the nonzero value at τ = 0.

4.2 Boson Sampling
4.2.1

Introduction

Boson Sampling5 is a sampling problem originally proposed by Aaronson and Arkhipov
[28]. We give a detailed description of the problem below. It essentially consists of sampling
from the probability distribution of outcome detection coincidences when single photons
are introduced into a random linear optical circuit.
Let m, n ∈ N∗ be positive integers with m ≥ n. Let Sm,n be the set of all possible tuples
∑
(s1 , . . . , sm ) of m non-negative integers si ∈ N, with m
i=1 si = n. Let U be an m × m
Haar-random unitary matrix. From U we construct an n × n matrix UT,S as follows. For
a given S = (s1 , . . . , sm ) ∈ Sm,n , first construct an n × m matrix US by copying si times
the ith row of U . Then, for a given (fixed) T = (t1 , . . . , tm ) ∈ Sm,n , construct UT,S from
US by taking tj copies of the j th column of US . Let Perm(UT,S ) be the permanent [51,
Chapter 7] of UT,S , and let
P (S) =

|Perm(UT,S )|2
.
s1 ! . . . sm !t1 ! . . . tm !

(7)

5

The technical introduction to the problem here draws heavily on a previous work by a subset of the
authors of this paper [50].
Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

14

## PDF page 15

It can be shown that P (S) ∈ [0, 1], and that the set DU = {P (S) | S ∈ Sm,n } is a
probability distribution over outcomes S [28].
Let ε ∈ [0, 1] be a given precision. Approximate Boson Sampling can then be defined
as the problem of sampling outcomes S from a probability distribution D̃ such that
∥D̃ − DU ∥ ≤ ε,

(8)

where ∥.∥ denotes the total variational distance between two probability distributions.
Exact Boson Sampling corresponds to the case in which ε = 0.
For m ≫ n2 , it was shown in [28] that:
• No classical algorithm can solve Exact Boson Sampling in time poly(n),
• No classical algorithm can solve Approximate Boson Sampling in time poly(n, 1ε ),
unless some widely accepted complexity theoretic conjectures turn out to be false.
These hardness results are closely related to the hardness of computing the permanent of
matrices [28, 38].
On the other hand, Boson Sampling can be solved efficiently in the exact case on
a photonic quantum device which is noiseless [28], while the approximate version only
requires sufficiently low noise levels [52–54]. This is done by passing n identical single
photons through a lossless m-mode universal linear optical circuit [35, 36] configured in such
a way that it implements the desired Haar-random unitary transformation U . Universal
here is meant in the sense of photonic unitaries and refers to the ability of the circuit
to generate any arbitrary unitary evolution on the creation operators of the modes. A
universal linear optical circuit can be configured to implement any m × m unitary chosen
from the Haar measure, for example using the recipe of [55]. The input configuration of
single photons corresponds to a tuple T . We then measure the output modes of the circuit
using perfect single photon detectors, and will obtain the output configuration tuple S
according to the distribution DU [28]. The detectors should be photon-number resolving
in general, but not necessarily when working in the no-collision regime (n2 << m) [28].
4.2.2

Perceval Implementation6

Boson Sampling with single photons in a 60 mode linear optical circuit with up to 14photon coincidences at the outputs was reported in [56]. In this Section, we report the
results of a noiseless Boson Sampling simulation performed with Perceval for n = 14 single
photons and m( = 60 modes.
For this Boson Sampling, the total number of possible output
) (73)
14 [28].
states is M = m+n−1
=
n
14 ≈ 10
For an input state of 14 photons in 14 arbitrarily chosen modes k1 , ..., k14 ∈ {0, ..., 59},
we generated 300 Haar random 60 × 60 unitaries, and performed for each of these unitaries
5 × 106 runs of Boson Sampling, where each run consists of sampling a single output. In
total, we collected 1.5 × 109 samples.
The classical algorithm for Boson Sampling integrated into Perceval and which was
used for this simulation is that of Clifford and Clifford [40]. Note that faster versions of
this algorithm have been found by the same authors in the case where m is proportional
to n [42]. Integration of the algorithm of [42] into Perceval is a subject of on-going work.
The simulations were performed on a 32-core 3.1GHz Intel Haswell processor, at the rate
of 8547 runs (samples) per second. It took roughly 2 days to collect 1.5 × 109 samples.
6

This implementation is accompanied by a notebook.

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

15

## PDF page 16

Brute-force certification that our simulation has correctly implemented Boson Sampling
would require, for each of the 300 Haar random unitaries, calculation of approximately 1014
permanents (to get the ideal probability distribution of the Boson Sampler), then performing ≈ 1014 runs of Boson Sampling using our simulation, in order to get the distribution
of the simulated Boson Sampler to within the desired accuracy. Clearly, this task is computationally intractable. In order to get around this issue, while still having some level
of confidence that our Boson Sampling simulation has indeed been implemented correctly,
we have appealed to computing partial certificates [50, 57]. These certificates are usually
efficiently computable, but nevertheless can be used to rule out some common adversarial
strategies designed to spoof Boson Sampling [58, 59], although they cannot provably rule
out every possible adversarial spoofing strategy [50, 57–59].
The partial certificate we used here is the probability P (K) that all n input photons
are measured in the first K output modes of the Boson Sampler [57], where K ≤ m. We
believe this choice of partial certificate is natural for benchmarking our simulation mainly
for the following reasons. First, it can be computed straightforwardly from the output
probabilities of Boson Sampling. Second, it relies on computing high order marginals,
which are most likely difficult to compute efficiently classically [28]. Finally, for some
values of n, m, and K, P (K) can be computed to very good accuracy by using only a
polynomial number of samples from the device [57].
∑

P (K) := P (0K+1 , . . . , 0m ) =

P (S),

(9)

{S|sK+1 =···=sm =0}

where, for a given m × m unitary U , P (S) is computed as in Equation 7. The average ⟨P (K)⟩ of P (K) over the Haar measure of m × m unitaries U has been computed
analytically in [57]:
K(K + 1) . . . (K + n − 1)
⟨P (K)⟩ =
.
(10)
m(m + 1) . . . (m + n − 1)
We computed an estimate ⟨P̃ (K)⟩ of ⟨P (K)⟩ by computing an estimate P̃ (K) of P (K)
using 5×106 samples for each of the 300 Haar random unitaries, then performing a uniform
average over all these 300 unitaries. Our calculations for various values of K, together with
the standard deviation of the distribution of P̃ (K) are presented in Table 3.
K

30

40

50

55

57

⟨P̃ (K)⟩

0.015%

0.54%

9.30%

32.03%

50.89%

⟨P (K)⟩

0.021%

0.65%

10.11%

33.33%

52.20%

Std. Dev.

0.00005%

0.0014%

0.015%

0.035%

0.045%

Table 3: Analytical values (⟨P (K)⟩, and values computed with Perceval (⟨P̃ (K)⟩) of the probability
that all 14 photons gather in the first K out of 60 output modes, for various values of K.
We observe a good agreement between the analytical values and the values computed
with Perceval , in particular when the value of K is close to 60. This is to be expected,
since these values of K are closest to the regime in which n(m−K) ≪ m, where it has been
shown [57] that ⟨P (K)⟩ is polynomially close to one in n and m, and therefore a poly(n, m)
number of samples from the Boson Sampler is enough to compute P̃ (K) to good precision
so as to allow a reliable certification.
As a final remark, note that Perceval can also simulate imperfect Boson Sampling,
where the imperfections integrated so far include photon loss and the possibility of multiphoton emissions. For further details we refer the reader to the documentation.
Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

16

## PDF page 17

4.3 Grover’s Algorithm
4.3.1

Introduction

(√ )
Grover’s algorithm [2] is an O N -runtime quantum algorithm for searching an unstructured database of size N . It is remarkable for providing a polynomial speedup over the
best known classical algorithm for this task, which runs in time O(N ). We now provide
an intuitive explanation of how this algorithm works, similar to that which can be found
in the Qiskit documentation or in [60].
We work in the n-qubit Hilbert space (C2 )⊗n , which allows us to treat a database
of size N = 2n . In its standard formulation, the goal of Grover’s algorithm is to look
for an unknown computational basis state |T ⟩, which we will call the target state, with
T ∈ {0, 1}n .
Let |R⟩ be the (normalised) uniform superposition of all the N − 1 computational basis
states other than |T ⟩, which is orthogonal to |T ⟩. The uniform superposition |S⟩ of all N
computational basis states can then be written as
√
1
N −1
|S⟩ := √ |T ⟩ + √
|R⟩.
(11)
N
N

Describing the problem setting in this way allows us to describe Grover’s algorithm in a
geometric picture. Indeed, we can now think of the states |T ⟩, |R⟩, and |S⟩ as lying in a 2dimensional plane with a basis {|R⟩, |T ⟩}. For example, |S⟩ forms an angle θ = arcsin( √1N )
with respect to |R⟩ (or π2 − θ with respect to |T ⟩).
Grover’s algorithm relies on the application of two unitaries noted UO and Ud . The
former is an oracle unitary7 defined on computational basis states |x⟩ as
{

UO |x⟩ :=

−|x⟩ if x = T
;
|x⟩
otherwise

(12)

while the latter is the diffusion unitary Ud is defined as
Ud := 2|S⟩⟨S| − 1n ,

(13)

where 1n the n-qubit identity matrix. On the uniform superposition, the unitary UO acts
as
√
1
N −1
UO |S⟩ := − √ |T ⟩ + √
|R⟩ .
(14)
N
N
Geometrically, UO reflects the state |S⟩ through the vector |R⟩. Let’s call the resulting
reflected state |S0 ⟩. Then, Ud performs a reflection of |S0 ⟩ through the vector |S⟩. Let the
resulting reflected state be denoted |SO,d ⟩. One can see that these transformations keep
the states in the same 2D-plane, and that |SO,d ⟩ forms an angle of 2θ with respect to |S⟩
(or π2 − 3θ with respect to |T ⟩). The state after applying Ud UO is thus closer to |T ⟩ than
the initial state |S⟩ was.
The reflections that we described correspond to one iteration of Grover’s algorithm.
The full algorithm first creates the state |S⟩ by applying n Hadamard gates H⊗n to an
input state |0⟩⊗n . It then transforms the state |S⟩ into |T ⟩ by applying k times the unitary
7

An oracle is a unitary which the algorithm can apply without having knowledge about its internal
implementation.

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

17

## PDF page 18

Ud UO to |S⟩. Following the geometric reasoning above, the required number of iterations
k is given by:
⎡
⎤
⌉
⌈π
(√ )
−
θ
π
1
⎥≈O
=⎢
−
k≈ 2
N ,
(15)
⎢ 4arcsin( √1 )
2θ
2⎥
⎢
⎥
N

where ⌈·⌉ is the ceiling function.
As a closing remark, let us mention that the original version of Grover’s algorithm
presented here is non-deterministic, albeit with a probability of success approaching one
exponentially quickly with increasing N [2]. Fully deterministic versions of Grover’s algorithm can be obtained, for example by using different oracles and diffusion unitaries than
those used here [61], or by using two different types of diffusion unitaries while keeping the
same UO [60].
4.3.2

Perceval Implementation8

Here we reproduce the photonic demonstration of Grover’s algorithm of [62]. It uses
the spatial and polarisation degrees of freedom to implement a mode realisation of the
algorithm with two spatial modes. We spell out the correspondence between the marked
database element and the associated quantum state in Table 4.
Marked database element
00
01
10
11

Quantum state
|0, P : H⟩
|0, P : V ⟩
|P : H, 0⟩
|P : V, 0⟩

Table 4: Equivalence between database elements and states in Perceval.

Quantum Circuit. Figure 7 represents the quantum circuit that implements Grover’s
algorithm on two qubits, encoded over two spatial modes and their polarisation modes as
described in Table 4. It features a state initialisation stage creating a uniform quantum
superposition over all states, an oracle stage, and a diffusion stage. Replacing N = 4 in
Equation 15 gives k ≈ 4.ππ − 12 = 1. Thus, one application of the oracle and diffusion gates
6
suffices.
|0⟩s

H

H

|0⟩p

H

H
|0⟩s |0⟩p ⟨0|s ⟨0|p − 12

Oracle
H

H

Figure 7: Quantum circuit implementing Grover’s algorithm using the spatial (s) and polarisation (p)
degrees of freedom. H denotes a Hadamard gate. The first set of Hadamard gates creates a uniform
superposition over all states. Subsequently, the oracle is applied on the superposition, followed by a
Grover diffusion operation coupled to detection devices.

Linear Optical Circuit. The linear optical circuit we will use in our simulation is shown
in Figure 8. This circuit was experimentally realised by Kwiat et al. [62] using bulk (i.e.
8

This implementation is accompanied by a notebook.

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

18

## PDF page 19

free-space) optics and compiled to limit the number of optical elements introduced in the
experimental setup, by moving and combining operations like phase shifts.

Figure 8: Linear optical circuit implementing Grover’s algorithm. The oracle is set here to mark
the element ’00’, which encodes the state |0, P : H⟩. Because the circuit has been compiled, the
initialisation, oracle and inversion stages do not strictly apply the expected operation. The half-wave
plates in this figure are followed by a −π/2 phase shift to match the half-wave plate definition of Kwiat
et al. The figure has been generated using Perceval.

Simulation. Here, we simulate in Perceval the linear optical circuit of [62] (see Figure
8), a photonic realisation of the quantum circuit in Figure 7, which implements Grover’s
algorithm for marked elements 00, 01, 10 and 11. The results are displayed in Figure 9,
along with the experimental results of Kwiat et al. [62].

Figure 9: Left: experimental results from Kwiat et al. [62]. Right: results of the simulation in Perceval.
The simulated results are as expected and thus match the results obtained in the experiment (up to
experimental error).

4.4 Shor’s Algorithm
4.4.1

Introduction

The problem of factoring an integer is thought to be in NP-intermediate and the best known
classical algorithms only achieve sub-exponential running times. Its classical complexity
is well studied since it has been used as the basis of the most widely adopted encryption
scheme, Rivest-Shamir-Adleman (RSA) [63], where the secret key consists in two large
primes p and q, while their product N = pq is the corresponding public key. In this
context, Shor’s algorithm [1] greatly boosted interest in quantum algorithms by showing
that such composite numbers can in fact be factored in polynomial time on a quantum
computer.
Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

19

## PDF page 20

From Period-Finding to Factoring (Classically). We start by assuming that there
exists a period-finding algorithm for functions over integers given as a black-box. This
algorithm is used to find the order of integers a in the ring ZN , i.e. the smallest value r
such that ar ≡ 1 (mod N ). In particular, the values of a are sampled at random until the
associated r is even.
r
r
Once such an a has been found,9 we have that ar − 1 = (a 2 − 1)(a 2 + 1) is a multiple
r
r
of N but not a 2 − 1 (otherwise the period would be r/2). We test whether a 2 + 1 is a
multiple of N and if so restart the procedure.10 Otherwise, we have found a multiple of
r
one of the prime factors p, q since a 2 + 1 divides a multiple of N . Taking the greatest
r
common divisor (GCD) of a 2 + 1 and N easily yields this prime factor. Indeed, the GCD
can be found efficiently classically for example by using Euclid’s algorithm.
In summary, all the steps described are basic arithmetic operations, simple to implement on a classical machine, and most of the complexity is hidden in the period-finding
algorithm.
Shor’s Quantum Period-Finding Algorithm. The key contribution of Shor’s work
was to show that the period-finding algorithm can be done in polynomial time on a quantum
computer.
Indeed, finding the order for a value a can be reduced to a problem of phase estimation
for the unitary Ua implementing the Modular Exponentiation Function (MEF) x → ax
(mod N ) on computational basis states. It can be shown that all eigenvalues of these
2iπk
operators are of the form e r for an integer k and the value of interest r. The phase
estimation algorithm uses as basis the Quantum Fourier Transform and its inverse, along
with controlled versions of unitaries of the type Ua2p up to 2p ≈ N 2 .11 This part of the
circuit is specific to the value of a and N and can therefore be optimised once they have
been chosen. Although the most costly part of the algorithm in terms of gates, the unitaries
C-Ua2p (controlled Ua2p gates) can still be implemented in polynomial time on a quantum
computer, making the overall procedure efficient as well.
4.4.2

Perceval Implementation12

Here we reproduce the photonic realisation of Shor’s algorithm from [64].
Quantum Circuit. The quantum circuit shown in Figure 10 for factoring N = 15 using
parameter a = 2, whose order is r = 4. It acts on 5 qubits labelled x0 , x1 , x2 (for the top
three) and f1 , f2 (for the bottom two). The CNOT gates apply a version of the MEF which
has been optimised for this specific value of a to the qubits xi in superposition, storing the
outcome in qubits fi . The outcome is given by measuring the qubits x1 , x2 , followed by
classical post-processing.
Linear Optical Circuit. Since qubit x0 remains unentangled from the other qubits it
can be removed from the optical implementation of this circuit. Furthermore, the CNOT
9

Values of a that verify this property are common in ZN .

10
It can be proven that the probability of not restarting at this step is high, and on average the algorithm
needs to be repeated only once.
11
Using this family of unitaries reduces the precision required of the phase estimation procedure from
1/N 2 to constant.
12

This implementation is accompanied by a notebook.

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

20

## PDF page 21

|0⟩x0

H

|0⟩x1

H

|0⟩x2

H

QFT−1

•
•

|0⟩f1
|1⟩f2
Figure 10: Quantum circuit implementing Shor’s algorithm for N = 15 and a = 2.
gates on xi , fi can be realised as
CNOT1,2 = H2 ◦ CZ1,2 ◦ H2 ,

(16)

where the indices denote the qubits to which the gate is applied (in the case of CNOT,
the first qubit is the control). Finally, the inverse Quantum Fourier Transform can be
performed via classical post-processing, and so does not need to be implemented as a
quantum gate in the circuit. The circuit after these simplifications is given in Figure 11.
|0⟩x1

H

|0⟩x2

H

|0⟩f1

H

|1⟩f2

H

•
•
•
•

H
H

Figure 11: Simplified Shor quantum circuit.
The expected output state of the circuit above is
1
(|0⟩x1 |0⟩f1 + |1⟩x1 |1⟩f1 ) ⊗ (|0⟩x2 |1⟩f2 + |1⟩x2 |0⟩f2 ) .
2

(17)

We work with path encoded qubits, as in [64]. With path encoding, each H gate in the
quantum circuit is implemented with a beam splitter with reflectivity R = 1/2 between the
two paths corresponding to the qubit. In our implementation in Perceval , phase shifters
are added to properly tune the phase between each path.
CZ gates are implemented with 3 beam splitters with reflectivity R = 2/3 acting on
6 modes: one inner beam splitter creates interference between the two qubits, and two
outer beam splitter balance detection probability using auxiliary modes. This optical
implementation succesfully yields the output state produced by a CZ gate with probability
1/9; otherwise it creates a dummy state, which can be removed by post-selection.
The circuit implemented in Perceval is illustrated in Figure 12.
The matrix associated to the optical circuit, giving the probability amplitude of each
combination of input and output modes, is given in Figure 13.
Simulation. After entering the initial Fock state associated to the input qubit state
|0⟩x1 |0⟩x2 |0⟩f1 |1⟩f2 , we plot the probability amplitudes of the output state, post-selected
Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

21

## PDF page 22

Figure 12: Linear optical circuit implementing Shor’s algorithm. The 12 modes are ordered from 0 to
11, from top to bottom. Modes (1, 2), (3, 4), (7, 8), (9, 10) encode qubits x1 , x2 , f1 , f2 respectively.
Modes 0, 5, 6, 11 are the auxiliary modes for CZ gates.
on Fock states corresponding to a qubit state with path encoding. The results are given
in Figure 14.
After re-normalisation we find that the output amplitudes computed with Perceval
match the expected output state described in Equation 17 up to numerical precision.
When decomposing the expected output state in the qubit basis, the qubit states
with non-zero amplitude are |0001⟩, |0100⟩, |1011⟩ and |1110⟩ for qubits x1 , x2 , f1 , f2 .
We plot the output distribution of the circuit, post-selected on these states, without renormalisation; the result is presented in Table 5.

|0, 0, 0, 1⟩

|0, 0, 0, 1⟩

|0, 1, 0, 0⟩

|1, 0, 1, 1⟩

|1, 1, 1, 0⟩

0.003086

0.003086

0.003086

0.003086

Table 5: The output distribution for qubits x1 , x2 , f1 , f2 .
The distribution obtained with Perceval is uniform over each outcome, which matches
the expected distribution in [64].
Outcome Distribution Interpretation. For each outcome, the values of qubits x2 , x1 ,
x0 (with x0 = 0) represent a binary number between 0 and 7, here corresponding to 0, 4, 2, 6
in the order of Table 5. After sampling the circuit, obtaining outcomes 2 or 6 allows to
Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

22

## PDF page 23

Figure 13: Unitary matrix associated with the optical circuit from Figure 12.
successfully compute the order r = 4 [64]. Obtaining outcome 0 is an expected failure of
the quantum circuit, inherent to Shor’s algorithm. Outcome 4 is an expected failure as
well, as it only allows to compute the trivial factors 1 and 15.
Since the distribution from Figure 5 is uniform the circuit successfully yields a successful
outcome with probability 1/2. This probability can be amplified exponentially close to 1
by sampling the circuit multiple times [64].

4.5 Variational Quantum Eigensolver
4.5.1

Introduction

The Variational Quantum Eigensolver (VQE) introduced by [13] is an algorithm for finding
eigenvalues of an operator. Applications range from finding ground state energies and
properties of atoms and molecules to various combinatorial optimisation problems.
Since the eigenvector |ψ ∗ ⟩ associated to the smallest eigenvalue of H minimises the
Rayleigh-Ritz quotient
⟨ψ ∗ |H|ψ ∗ ⟩
,
(18)
⟨ψ ∗ |ψ ∗ ⟩
the eigenvalue problem can be rephrased as a variational problem on this quantity. The
VQE algorithm uses as a sub-routine the Quantum Expectation Estimation (QEE) algorithm, developed in the same paper, whose task is precisely to compute the expectation
value ⟨H⟩ := ⟨ψ|H|ψ⟩ of Hamiltonian H for an input state |ψ⟩ (here assumed to be normalised). Given an ansatz represented by tunable experimental parameters {θi }, set to
some initial values {θiinit }, the VQE algorithm works by iterating a loop which first applies
the QEE algorithm on a state generated using the initial parameters {θiinit }. Then, based
on the outcome, it tunes these parameters using a classical minimisation algorithm. This
process is repeated until a termination condition specified by the classical minimisation
algorithm is satisfied.
Let n be the number of qubits of our system, σx , σy , and σz the single qubit Pauli X,
Y, and Z matrices, and 1 the single qubit identity matrix.
Any n-qubit Hamiltonian H can be decomposed as
H=

∑

hσ σ,

(19)

σ

where σ = ⊗ni=1 σi , σi ∈ {σx , σy , σz , 1}, and hσ ∈ R.
Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

23

## PDF page 24

Output state amplitude: (post-selected on qubit states, not renormalized)
|x1 ,x2 ,f1 ,f2 >
|0,0,0,0> 0j
|0,0,0,1> (0.055555555555555566+0j)
|0,0,1,0> 0j
|0,0,1,1> 0j
|0,1,0,0> (-0.055555555555555557-1.734723475976807e-18j)
|0,1,0,1> (-1.3877787807814457e-17-1.734723475976807e-18j)
|0,1,1,0> (-1.734723475976807e-18j+0j)
|0,1,1,1> 0j
|1,0,0,0> 0j
|1,0,0,1> (-1.3877787807814457e-17+0j)
|1,0,1,0> (-1.734723475976807e-18j+0j)
|1,0,1,1> (-0.055555555555555557-1.734723475976807e-18j)
|1,1,0,0> (1.3877787807814457e-17+0j)
|1,1,0,1> 0j
|1,1,1,0> (0.05555555555555558+0j)
|1,1,1,1> (1.3877787807814457e-17+5.204170427930421e-18j)
Figure 14: The output state amplitudes computed with Perceval, j2 = −1.
The expectation value ⟨ψ|σ|ψ⟩ of an n-qubit Pauli operator σ with respect to a state
|ψ⟩ can be estimated efficiently by performing local measurements on |ψ⟩ [13]. Thus, if
the number of terms in the sum in Equation 19 is poly(n), then computing ⟨H⟩ can be
performed efficiently on a quantum device, as it reduces to computing poly(n) expectations
of the form ⟨ψ|σ|ψ⟩, each of which can be done efficiently. Unfortunately, various issues
regarding the scalability of the VQE approach manifest with increasing the system size.
Notably, VQE circuits having a good expressivity [65] generally have a number of parameters scaling rapidly with the system size. Furthermore, in some cases, the expectation value
⟨ψ|σ|ψ⟩ might be exponentially small in n, requiring, from standard statistical arguments
[66], an exponential, and thus prohibitive, number of experimental samples to compute
accurately.
4.5.2

Perceval Implementation13

Here we use Perceval to reproduce the original photonic implementation of the VQE from
[13]. For small enough instances of the problem, Perceval is able to compute explicitly the
complete state vector |ψ⟩. This allows us to skip the QEE subroutine and directly compute
the mean value ⟨H⟩.
Linear Optical Circuit. We use the linear optical circuit of the original paper [13]
which was first introduced in [67]. The circuit has 6 optical modes, consists of 13 beam
splitters, 8 tunable phase shifters and 4 single-photon detectors, and is shown in Figure
15. This circuit is essentially a 2-qubit circuit where qubits 1 and 2 are path encoded
respectively in mode pairs (1, 2) and (3, 4) (here mode numbering is from 0 to 5, from
top to bottom). Modes 0 and 5 are auxiliary modes. The circuit consists of two parts.
The first part being the 3 central beam splitters in Figure 15, together with the 2 beam
splitters to the left and right of these central beam splitters, and which act on modes 3
13

This implementation is accompanied by a notebook.

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

24

## PDF page 25

and 4. The 3 central beam splitters have reflectivity 1/3, whereas the two to the left and
right of the central ones have reflectivity 1/2. These 5 beam splitters are used, together
with modes 0 and 5, to apply a CNOT gate to qubits 1 and 2 [46]. This CNOT is successful
with probability 1/9 under post-selection. The second part of the circuit consists of the
remaining 8 beam splitters and phase shifters, and is used to implement arbitrary single
qubit rotations on qubits 1 and 2. All 8 phase shifters have tunable phase shifts, and all 8
beam splitters have reflectivity 1/2.

Figure 15: Linear optical circuit implementing the VQE algorithm. The 6 modes are ordered from
0 to 5. Modes (1, 2) and (3, 4) encode the 2 qubits. Modes 0 and 5 are the auxiliary modes for the
CNOT.
Simulation. Our strategy for the simulation of the VQE is as follows. We first compute
the output state vector |ψ⟩ of the linear optical circuit, which depends on the phase shifters
parameters (φi )i∈{1,...,8} [13], for some random initial configuration of these parameters.
This enables the evaluation of the Rayleigh-Ritz quotient in Equation 18. Then, we proceed
to minimise this quantity by using the Nelder-Mead minimisation algorithm [68].
Using these techniques, we computed the ground-state molecular energies for the Hamiltonians of three different experiments [13] [69] [70]. In all these experiments, we used the
circuit of Figure 15 to compute the output states |ψ⟩. In line with the VQE algorithm, at
each iteration we produce a different |ψ⟩ by tuning the angles of the phase shifters of the
circuit in Figure 15. To test the validity of our techniques, we computed the theoretical
ground-state molecular energies of the Hamiltonians of each of the 3 experiments. This
was done with the NumPy [71] linear algebra package. A plot of these energies computed
both theoretically and with Perceval is shown in Figure 16.

(a) Perceval simulation of

(b) Perceval simulation of

(c) Perceval simulation of

the Hamiltonian given in [13].

the Hamiltonian given in [69].

the Hamiltonian given in [70].

Figure 16: Simulations of ground-state molecular energies.
The circuit of Figure 15 was originally used in [13] to compute the ground-state energies
of the Hamiltonian in Figure 16a. We observe a very good overlap between theoretical
Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

25

## PDF page 26

and computed energies, indicating that the Perceval simulation was succesful. In [69, 70],
different circuits than that of Figure 15 were used for computing the ground-state energies.
Nevertheless, and in order to explore the expressivity [65] of the circuit of Figure 15, we
computed and plotted in 16b,16c the results of ground-state energy computations of the
Hamitonians in [69, 70] using a VQE with the circuit of Figure 15. Our results in Figures
16b,16c indicate in general a good overlap between theoretical and computed energies, with
the deviations between theoretical and computed energies probably due to the fact that
the circuit of Figure 15 is not expressive enough to give better accuracies.

4.6 Quantum Machine Learning
4.6.1

Introduction

Linear optics has proven to be a fascinating playground for exploring the advantages offered
by quantum devices over their classical counterparts. For example, as discussed in Section
4.2, Boson Sampling [28], shows how a quantum device composed only of single photons,
linear optical circuits, and single-photon detectors, can perform a computational task which
quickly becomes unfeasible for the most powerful classical computers.
In [14], the authors show how linear optical circuits, similar to those used in Boson
Sampling, can be used to solve other problems of more practical use than sampling. The
basic idea is, following the work of [72, 73] for qubit-based quantum circuits, to encode
data points x ∈ R onto the angles of phase shifters of a universal linear optical circuit. Effectively, this allows a non-linear manipulation of these data points. Indeed, this encoding
of the data points x allows to express the expectation value of some observable, computed
using the linear optical circuit, as a Fourier series
f (x) =

∑

cω eiwx ,

(20)

ω∈Ω

of the data points x [14]. The Fourier series, being a well known universal (periodic)
function approximator, can be used for a variety of tasks, including approximating the
solution of differential equations, which we will study here.
Interestingly, Ω = {−n, . . . , n} where n is the number of photons inputted into the
linear optical circuit [14]; meaning that the expressivity of the Fourier series – how well it
can approximate a given function – depends (among other things) on the number of input
photons of the linear optical circuit.
In the coming sections, we give an example of a quantum machine learning algorithm,
using the above encoding, which solves a differential equation.
4.6.2

Expression of Photonic Quantum Circuit Expectation Values as Fourier Series

We focus on constructing a universal function approximator of a one-dimensional function
f (x) with a photonic quantum device of n photons and m modes. This device consists of
the following components: n sources of single photons, m-mode universal linear optical
circuits, and m number-resolving single-photon detectors [74]. Linear optical circuits can
be configured to implement m × m unitary matrices U . A linear optical circuit is called
universal if it can implement any such unitary U [35]. The n single photon sources produce
input Fock states of the form |n1 , ..., nm ⟩, where ni is the number of photons in mode i,
∑
and i=1,..,m ni = n. The Fock space of n photons in m modes is isomorphic to the Hilbert
(
)
space CM , with M = m+n−1
[28]. This isomorphism, together with a homomorphism
n
from U(m) to U(M ) (the m and M -dimensional unitary groups) detailed in [28], allows to
Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

26

## PDF page 27

understand the action of the m × m unitary U implemented by the linear optical circuit as
an M × M unitary U acting on the input Fock state. In the rest of this section, as in [14],
we will work with these M × M unitary matrices when computing the universal function
approximator.
The circuit architecture of [14] implements the M × M unitary transformation
U(x, θ) := W (2) (θ2 ) S(x)W (1) (θ1 ) .

(21)

The phase shift operator S(x) incorporates the x dependency of the function we wish to
approximate. It is sandwiched between two universal linear optical circuits W (1) (θ1 ) and
W (2) (θ2 ). The parameters (angles of beam splitters and phase shifters of the linear optical
circuits) θ1 and θ2 are tunable to enable training of the circuit, θ := {θ1 , θ2 }.
(i) (i)
(i)
(i)
Let |n(i) ⟩ = |n1 , n2 , . . . , nm ⟩ be the input state consisting of n photons where nj is
the number of photons in input mode j. Consider the operator M(λ), given by
M(λ) =

∑

λ|n(f ) ⟩ |n(f ) ⟩⟨n(f ) | ,

(22)

|n(f ) ⟩

where the sum is taken over all M possible Fock states |n(f ) ⟩ of n photons in m modes,
and {λ|n(f ) ⟩ } some tunable set of parameters. The expectation value
∣
∣

⟨

∣
∣

⟩

f (n) (x, θ, λ) := n(i) ∣U † (x, θ)M(λ)U(x, θ)∣ n(i) ,

(23)

of M(λ) with respect to the output state U(x, θ)|n(i) ⟩ of the linear optical circuit can be
computed by measuring the output modes of this circuit using number-resolving detectors.
f (n) (x, θ, λ) can be rewritten as the following Fourier series [14]
f (n) (x, θ, λ) =

∑

cω (θ, λ)eiωx ,

(24)

ω∈Ωn

where Ωn = J−n, nK is the frequency spectrum one can reach with n incoming photons
and {cω (θ, λ)} are the Fourier coefficients. Hence this specific architecture can be used as
a universal function approximator.
4.6.3

Application to Differential Equation Solving

The most general form of a differential equation verified by a function f (x) is
F [{dm f /dxm }m , f, x] = 0 ,

(25)

F [.] being an operator acting on f (x), its derivatives and x.
Given such an expression, we wish to optimise the parameters θ such that f (n) (x, θ, λ)
is a good approximation to a solution f (x). More precisely, in this Quantum Machine
Learning task, we aim at minimising a loss function L(θ) whose value is related to the
closeness of our approximator to a solution. This is done via a classical optimisation of
the quantum free parameters θ, yielding ideally in the end
θ ∗ := arg min L(θ) .

(26)

θ

For the solving of differential equations, the loss function described in [75] consists of two
terms
(diff)

Lθ [{dm g/dxm }m , f, x] := Lθ

(boundary)

[{dm g/dxm }m , g, x] + Lθ

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

[g, x] .

(27)
27

## PDF page 28

(diff)

The first term Lθ
[{dm g/dxm }m , g, x] corresponds to the differential equation which has
been discretised over a set of M points {xi }:
(diff)

Lθ

[{dm g/dxm }m , g, x] :=

M
1 ∑
L (F [dm
x g (xi ) , g (xi ) , xi ] , 0) ,
M i=1
(boundary)

where L(a, b) := (a − b)2 for a, b ∈ R. The second term Lθ
the initial conditions of our desired solution. It is defined as
(boundary)

Lθ

[g, x] := ηL (g(x0 ), f0 ) ,

(28)

[g, x] is associated to
(29)

where η is the weight granted to the boundary condition and f0 is given by f (x0 ) = f0 , for
some initial data point x0 . These functions will be applied to the iterated approximations
f (n) (x, θ, λ).
4.6.4 Perceval Implementation14
Our aim is to reproduce some of the results of [75], where the authors use so-called differentiable quantum circuits, together with the classical optimisation BFGS method of SciPy
[76], to provide an approximation to the solution of the nonlinear differential equation
df
+ λf (x)(κ + tan(λx)) = 0,
dx

(30)

with λ, κ ∈ R, and boundary condition f (0) = f0 ∈ R. The analytical solution of this
differential equation is
f (x) = exp(−κλx) cos(λx) + f0 − 1.

(31)

Here, we solve this differential equation using the linear optical circuit architectures of
Section 4.6.2 simulated in Perceval , together with classical optimisation. Note that the
authors of [75] use Chebyshev polynomials as universal function approximators, whereas
here we will use the Fourier series.
In our Perceval implementation, η is chosen empirically as η = 5, granting sufficient
weight to the boundary condition. Concerning the λ parameters, each one of them is
sampled uniformly randomly in the interval {−200, . . . , 200}, which is also empirically
chosen. One could tune these λ parameters as well for greater accuracy, at the cost of
a considerably slower minimisation procedure. The number of modes m is taken to be
df
equal to the number of photons n. Differentiation is numerically conducted, dx
≃ ∆f
∆x , ∆x
−3
taken as 10 . The discretised version of the loss function is taken on a grid of 50 points,
uniformly spaced between 0 and 1.
Results are shown for various photon numbers in Figure 17a, demonstrating the increase in expressivity of the quantum circuit with growing n. The converged solution for 6
input photons provides a convincing approximation to the analytical solution. Increasing
the number of photons further should yield even more accurate results, allowing for the
realisation of more complex Quantum Machine Learning tasks.
A common indicator of the performance of a machine learning algorithm is the convergence of its loss function [77]. Confirming the results from Figure 17a, additional photons
allow us to reach lower values of the loss function, as shown in Figure 17b. However this
results in a longer convergence time due to an increased number of tunable parameters.
Further details concerning the simulation in Perceval can be found in the documentation.
14

This implementation is accompanied by a notebook.

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

28

## PDF page 29

1.0

Analytical solution
3 photons
4 photons
5 photons
6 photons

Loss function value

y

0.5
0.0
0.5
0.0

0.2

0.4

x

0.6

3 photons
4 photons
5 photons
6 photons

107

0.8

1.0

105
103
101
10 1
0

100
200
Number of epochs

300

(a) Comparison of the analytical solution to the

(b) Loss evolution as a function of the number of

considered differential equation to converged solutions of the discretised quantum loss function in
terms of input photon number. Parameters of the
differential equation are taken as λ = 8, κ = 0.1,
f0 = 1 matching that of [75].

epochs for various input photon numbers.

Figure 17: Results of QML simulation using Perceval.
To summarise, we have used Perceval to simulate linear optical circuits providing universal function approximators [14], and shown that these can be used together with techniques from Quantum Machine Learning to accurately compute the solutions of differential
equations. The accuracy of these function approximators depends, among other things, on
the number of input photons of the linear optical circuits. An interesting future direction
we aim to pursue is using Perceval and our developed techniques to solve other types of
differential equations of significant practical interest [78, 79].

5 Conclusion
Perceval is a unique framework dedicated to linear optics and photonic quantum computing. This white paper has aimed to provide an overview of the platform, the motivations
for its development, its structure and main features, and to give a variety of examples of
Perceval in action. These examples are intended to be illustrative of some of the immediate
uses of the platform.
Perceval ’s simulation back-ends are optimised to run on local desktop devices, with
extensions for HPC clusters. They can be used to run computational experiments to finetune algorithms, compare with experimental data from actual experiments and photonic
quantum computing platforms, and can reproduce published articles in few lines of code.
Perceval is intended to be accessible to physicists, both experimental and theoretical,
and computer scientists alike, with a goal of providing a bridge between these communities. With the intention of keeping a strong connection between software and hardware for
photonic quantum computing, a major focus of future development will be on the continued development of realistic noise-models, that can describe with increasing accuracy the
functioning of specific hardware components.
Perceval allows users to design algorithms and linear optical circuits through a large
collection of predefined components. The collection of algorithms described here are available and presented as tutorials in the documentation. This is an open source project, with
a modular architecture, and is welcoming of contributions from the community.
It is intended that future versions of Perceval will include more optimised simulaAccepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

29

## PDF page 30

tors, noisy simulators, features for working with density matrices and cluster states, more
advanced features and options for detectors to cover both threshold and photon-number
resolving detectors, as well as features for treating circuits with feedforward.

Acknowledgements
The authors wish to thank Mario Valdiva for invaluable technical support, Arno Ricou for
code and discussions on variational algorithms, and Jeanne Bourgeois, William Howard,
Rayen Mahjoub, and Bechara Nasr, whose internships nourished early developments on the
way to this paper. Finally, the authors would like to thank N. Quesada and the referees
for their very valuable feedback that has greatly improved the quality of the paper.

References
[1] Shor, P., “Algorithms for quantum computation: discrete logarithms and factoring,”
in Proceedings 35th Annual Symposium on Foundations of Computer Science,
pp. 124–134. IEEE, Nov., 1994.
[2] Grover, L.K., “A fast quantum mechanical algorithm for database search,” in
Proceedings of the twenty-eighth annual ACM symposium on Theory of Computing,
STOC ’96, pp. 212–219. Association for Computing Machinery, July, 1996.
[3] Preskill, J., “Quantum computing in the NISQ era and beyond,” Quantum 2, 79
(2018).
[4] Preskill, J., “Quantum computing and the entanglement frontier,” arXiv:1203.5813
[quant-ph] (2011).
[5] Arute, F., Arya, K., Babbush, R., Bacon, D. et al, “Quantum supremacy using a
programmable superconducting processor,” Nature 574, 505–510 (2019).
[6] Zhong, H.S., Wang, H., Deng, Y.H., Chen, M.C. et al, “Quantum computational
advantage using photons,” Science 370, 1460–1463 (2020).
[7] Wu, Y., Bao, W.S., Cao, S., Chen, F. et al, “Strong quantum computational
advantage using a superconducting quantum processor,” Physical Review Letters
127, 180501 (2021).
[8] Zhong, H.S., Deng, Y.H., Qin, J., Wang, H. et al, “Phase-programmable Gaussian
Boson Sampling using stimulated squeezed light,” Physical Review Letters 127,
180502 (2021). Publisher: American Physical Society.
[9] Madsen, L.S., Laudenbach, F., Askarani, M.F., Rortais, F. et al, “Quantum
computational advantage with a programmable photonic processor,” Nature 606,
75–81 (2022).
[10] Nikolopoulos, G.M. and Brougham, T., “Decision and function problems based on
Boson Sampling,” Physical Review A 94, 012315 (2016).
[11] Nikolopoulos, G.M., “Cryptographic One-Way Function based on Boson Sampling,”
Quantum Information Processing 18, 259 (2019).
[12] Banchi, L., Fingerhuth, M., Babej, T., Ing, C. and Arrazola, J.M., “Molecular
docking with Gaussian Boson Sampling,” Science Advances 6, eaax1950 (2020).
[13] Peruzzo, A., McClean, J., Shadbolt, P., Yung, M.H. et al, “A variational eigenvalue
solver on a photonic quantum processor,” Nature Communications 5, 4213 (2014).
[14] Gan, B.Y., Leykam, D. and Angelakis, D.G., “Fock State-enhanced expressivity of
Quantum Machine Learning models,” in Conference on Lasers and Electro-Optics,
p. JW1A.73. Optica Publishing Group, 2021.

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

30

## PDF page 31

[15] Farhi, E., Goldstone, J. and Gutmann, S., “A Quantum Approximate Optimization
Algorithm,” arXiv:1411.4028 [quant-ph] (2014).
[16] Bharti, K., Cervera-Lierta, A., Kyaw, T.H., Haug, T. et al, “Noisy intermediate-scale
quantum algorithms,” Rev. Mod. Phys. 94, 015004 (2022).
[17] Cao, Y., Romero, J., Olson, J.P., Degroote, M. et al, “Quantum chemistry in the age
of quantum computing,” Chemical Reviews 119, 10856–10915 (2019).
[18] McArdle, S., Endo, S., Aspuru-Guzik, A., Benjamin, S.C. and Yuan, X., “Quantum
computational chemistry,” Rev. Mod. Phys. 92, 015003 (2020).
[19] Jiang, Z., Sung, K.J., Kechedzhi, K., Smelyanskiy, V.N. and Boixo, S., “Quantum
algorithms to simulate many-body physics of correlated fermions,” Phys. Rev.
Applied 9, 044036 (2018).
[20] Davoudi, Z., Hafezi, M., Monroe, C., Pagano, G. et al, “Towards analog quantum
simulations of lattice gauge theories with trapped ions,” Phys. Rev. Research 2,
023015 (2020).
[21] Vikstål, P., Grönkvist, M., Svensson, M., Andersson, M. et al, “Applying the
Quantum Approximate Optimization Algorithm to the tail-assignment problem,”
Phys. Rev. Applied 14, 034009 (2020).
[22] Zhu, L., Tang, H.L., Barron, G.S., Calderon-Vargas, F.A. et al, “An adaptive
quantum approximate optimization algorithm for solving combinatorial problems on
a quantum computer,” arXiv.2005.10258 [quant-ph] (2020).
[23] Schuld, M., Brádler, K., Israel, R., Su, D. and Gupt, B., “Measuring the similarity of
graphs with a Gaussian Boson sampler,” Phys. Rev. A 101, 032314 (2020).
[24] Huang, H.Y., Broughton, M., Cotler, J., Chen, S. et al, “Quantum advantage in
learning from experiments,” arXiv.2112.00778 [quant-ph] (2021).
[25] Knill, E., Laflamme, R. and Milburn, G.J., “A scheme for efficient quantum
computation with linear optics,” Nature 409, 46–52 (2001).
[26] Kieling, K., Rudolph, T. and Eisert, J., “Percolation, renormalization, and quantum
computing with nondeterministic gates,” Physical Review Letters 99, 130501 (2007).
[27] Bartolucci, S., Birchall, P., Bombin, H., Cable, H. et al, “Fusion-based quantum
computation,” arXiv:2101.09310 [quant-ph] (2021).
[28] Aaronson, S. and Arkhipov, A., “The computational complexity of linear optics,” in
Proceedings of the forty-third annual ACM symposium on Theory of computing,
STOC ’11, pp. 333–342. Association for Computing Machinery, June, 2011.
[29] Killoran, N., Izaac, J., Quesada, N., Bergholm, V. et al, “Strawberry Fields: A
software platform for photonic quantum computing,” Quantum 3, 129 (2019).
[30] Fingerhuth, M., Babej, T. and Wittek, P., “Open source software in quantum
computing,” PLOS ONE 13, e0208561 (2018).
[31] tA v, A., ANIS, M.S., Abby-Mitchell, Abraham, H. et al, “Qiskit: An Open-source
Framework for Quantum Computing,” 2021.
[32] Aguado, D.G., Gimeno, V., Moyano-Fernández, J.J. and Garcia-Escartin, J.C.,
“QOptCraft: A Python package for the design and study of linear optical quantum
systems,” arXiv.2108.06186 [quant-ph] (2021).
[33] Kok, P., Munro, W.J., Nemoto, K., Ralph, T.C. et al, “Linear optical quantum
computing with photonic qubits,” Rev. Mod. Phys. 79, 135–174 (2007).
[34] Kok, P. and Lovett, B.W., “Introduction to optical quantum information
processing,”. Cambridge University Press, 2010.
[35] Reck, M., Zeilinger, A., Bernstein, H.J. and Bertani, P., “Experimental realization of
any discrete unitary operator,” Phys. Rev. Lett. 73, 58–61 (1994).

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

31

## PDF page 32

[36] Clements, W.R., Humphreys, P.C., Metcalf, B.J., Kolthammer, W.S. and Walmsley,
I.A., “Optimal design for universal multiport interferometers,” Optica 3, 1460–1465
(2016).
[37] Chekhova, M. and Banzer, P., “Polarization of Light: In Classical, Quantum, and
Nonlinear Optics,”. De Gruyter, 2021.
[38] Valiant, L.G., “The complexity of computing the permanent,” Theoretical Computer
Science 8, 189–201 (1979).
[39] Spedalieri, F., Lee, H., Lee, H., Dowling, J. and Dowling, J., “Linear optical
quantum computing with polarization encoding,” in Frontiers in Optics (2005),
paper LMB4, p. LMB4. Optica Publishing Group, Oct., 2005.
[40] Clifford, P. and Clifford, R., “The classical complexity of Boson Sampling,” in
Proceedings of the 2018 Annual ACM-SIAM Symposium on Discrete Algorithms
(SODA), Proceedings, pp. 146–155. Society for Industrial and Applied Mathematics,
Jan., 2018.
[41] Glynn, D.G., “The permanent of a square matrix,” European Journal of
Combinatorics 31, 1887–1891 (2010).
[42] Clifford, P. and Clifford, R., “Faster classical Boson Sampling,” arXiv:2005.04214
[quant-ph] (2020).
[43] Ryser, H.J., “Combinatorial mathematics,”, vol. 14. American Mathematical Society,
1963.
[44] Gupt, B., Izaac, J. and Quesada, N., “The Walrus: a library for the calculation of
hafnians, Hermite polynomials and Gaussian boson sampling,” Journal of Open
Source Software 4, 1705 (2019).
[45] Heurtel, N., Mansfield, S., Senellart, J. and Valiron, B., “Strong Simulation of Linear
Optical Processes,” arXiv:2206.10549 [quant-ph] (2022).
[46] Ralph, T.C., Langford, N.K., Bell, T.B. and White, A.G., “Linear optical
controlled-NOT gate in the coincidence basis,” Physical Review A 65, 062324 (2002).
[47] Hong, C.K., Ou, Z.Y. and Mandel, L., “Measurement of subpicosecond time intervals
between two photons by interference,” Physical Review Letters 59, 2044–2046 (1987).
Publisher: American Physical Society.
[48] Santori, C., Fattal, D., Vučković, J., Solomon, G.S. and Yamamoto, Y.,
“Indistinguishable photons from a single-photon device,” Nature 419, 594–597 (2002).
[49] Giesz, V., Cavity-enhanced photon-photon interactions with bright quantum dot
sources. Theses, Université Paris Saclay (COmUE), Dec., 2015.
[50] Mezher, R. and Mansfield, S., “Assessing the quality of near-term photonic quantum
devices,” arXiv:2202.04735 [quant-ph] (2022).
[51] Brualdi, R.A. and Ryser, H.J., “Combinatorial Matrix Theory,”. Encyclopedia of
Mathematics and its Applications. Cambridge University Press, 1991.
[52] Aaronson, S. and Brod, D.J., “BosonSampling with lost photons,” Phys. Rev. A 93,
012335 (2016).
[53] Arkhipov, A., “BosonSampling is robust against small errors in the network matrix,”
Phys. Rev. A 92, 062326 (2015).
[54] Kalai, G. and Kindler, G., “Gaussian noise sensitivity and Boson Sampling,”
arXiv:1409.3093 [quant-ph] (2014).
[55] Russell, N.J., Chakhmakhchyan, L., O’Brien, J.L. and Laing, A., “Direct dialling of
Haar random unitary matrices,” New Journal of Physics 19, 033007 (2017).
[56] Wang, H., Qin, J., Ding, X., Chen, M.C. et al, “Boson Sampling with 20 input
photons and a 60-mode interferometer in a 1014 -dimensional Hilbert space,” Physical
Review Letters 123, 250503 (2019).

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

32

## PDF page 33

[57] Shchesnovich, V.S., “Universality of generalized bunching and efficient assessment of
Boson Sampling,” Phys. Rev. Lett. 116, 123601 (2016).
[58] Tichy, M.C., Mayer, K., Buchleitner, A. and Mølmer, K., “Stringent and efficient
assessment of Boson-Sampling devices,” Phys. Rev. Lett. 113, 020502 (2014).
[59] Walschaers, M., Kuipers, J., Urbina, J.D., Mayer, K. et al, “Statistical benchmark
for BosonSampling,” New Journal of Physics 18, 032001 (2016).
[60] Roy, T., Jiang, L. and Schuster, D.I., “Deterministic Grover search with a restricted
oracle,” arXiv:2201.00091 [quant-ph] (2022).
[61] Long, G.L., “Grover algorithm with zero theoretical failure rate,” Phys. Rev. A 64,
022307 (2001).
[62] Kwiat, P.G., Mitchell, J.R., Schwindt, P.D.D. and White, A.G., “Grover’s search
algorithm: An optical approach,” Journal of Modern Optics 47, 257–266 (2000).
[63] Rivest, R.L., Shamir, A. and Adleman, L., “A Method for Obtaining Digital
Signatures and Public-Key Cryptosystems,” Commun. ACM 21, 120–126 (1978).
[64] Politi, A., Matthews, J.C.F. and O’Brien, J.L., “Shor’s quantum factoring algorithm
on a photonic chip,” Science 325, 1221–1221 (2009).
[65] Du, Y., Hsieh, M.H., Liu, T. and Tao, D., “Expressive power of parametrized
quantum circuits,” Physical Review Research 2, 033125 (2020).
[66] Hoeffding, W., “Probability inequalities for sums of bounded random variables,” in
The collected works of Wassily Hoeffding, pp. 409–426. Springer, 1994.
[67] Shadbolt, P.J., Verde, M.R., Peruzzo, A., Politi, A. et al, “Generating, manipulating
and measuring entanglement and mixture with a reconfigurable photonic circuit,”
Nature Photonics 6, 45–49 (2012).
[68] Nelder, J.A. and Mead, R., “A Simplex Method for Function Minimization,” The
Computer Journal 7, 308–313 (1965).
[69] O’Malley, P.J.J., Babbush, R., Kivlichan, I.D., Romero, J. et al, “Scalable quantum
simulation of molecular energies,” Phys. Rev. X 6, 031007 (2016).
[70] Colless, J.I., Ramasesh, V.V., Dahlen, D., Blok, M.S. et al, “Computation of
molecular spectra on a quantum processor with an error-resilient algorithm,” Phys.
Rev. X 8, 011021 (2018).
[71] Harris, C.R., Millman, K.J., van der Walt, S.J., Gommers, R. et al, “Array
programming with NumPy,” Nature 585, 357–362 (2020).
[72] Pérez-Salinas, A., Cervera-Lierta, A., Gil-Fuster, E. and Latorre, J.I., “Data
re-uploading for a universal quantum classifier,” Quantum 4, 226 (2020).
[73] Schuld, M., Sweke, R. and Meyer, J.J., “Effect of data encoding on the expressive
power of variational quantum-machine-learning models,” Phys. Rev. A 103, 032430
(2021).
[74] Hadfield, R.H., “Single-photon detectors for optical quantum information
applications,” Nature Photonics 3, 696–705 (2009).
[75] Kyriienko, O., Paine, A.E. and Elfving, V.E., “Solving nonlinear differential
equations with differentiable quantum circuits,” Physical Review A 103, 052416
(2021).
[76] Virtanen, P., Gommers, R., Oliphant, T.E., Haberland, M. et al, “SciPy 1.0:
Fundamental Algorithms for Scientific Computing in Python,” Nature Methods 17,
261–272 (2020).
[77] Raschka, S. and Mirjalili, V., “Python machine learning: Machine learning and deep
learning with Python, scikit-learn, and TensorFlow 2,”. Packt Publishing Ltd, 2019.
[78] Widder, D.V., “The heat equation,”, vol. 67. Academic Press, 1976.

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

33

## PDF page 34

[79] Constantin, P. and Foias, C., "Navier-stokes equations,". University of Chicago
Press, 2020.
34
Accepted in <math>\</math> \underline{\text{uanturn}} 2023-02-07, click title to verify. Published under CC-BY 4.0.

## PDF page 35

A Examples Codes of the Back-ends and the Processor class
A.1 CliffordClifford2017
import perceval as pcvl
from perceval . components import Unitary
circuit = Unitary ( pcvl . Matrix . random_unitary ( 8 ) )
input_state = pcvl . BasicState ( [1 , 0 ] * 4 )
nsamples = 5
clifford_backend = pcvl . BackendFactory . get_backend ( " CliffordClifford2017 " )
circ uit_simulator = clifford_backend ( circuit )
# Clifford & Clifford back - end is specialized in sampling tasks
samples = circuit_simulator . samples ( input_state , nsamples )
for s in samples :
print ( s )

Code 3: Example of how to use the back-end CliffordClifford2017 described in Section 3.2.3
|1,0,0,0,0,1,2,0>
|0,1,1,1,1,0,0,0>
|0,0,4,0,0,0,0,0>
|1,0,0,0,0,3,0,0>
|1,0,0,0,1,1,1,0>
Figure 18: Output of Code 3

A.2 Naive
import perceval as pcvl
from perceval . components import Unitary
circuit = Unitary ( pcvl . Matrix . random_unitary ( 4 ) )
input_state = pcvl . BasicState ( [1 , 0 , 1 , 0 ] )
output_states = [ pcvl . BasicState ( [1 , 0 , 1 , 0 ] ) ,
pcvl . BasicState ( [1 , 0 , 0 , 1 ] ) ,
pcvl . BasicState ( [0 , 1 , 1 , 0 ] ) ,
pcvl . BasicState ( [0 , 0 , 2 , 0 ] ) ]
nsamples = 5
naive_backend = pcvl . BackendFactory . get_backend ( " Naive " )
circ uit_simulator = naive_backend ( circuit )
# Naive is able to compute probabilities and probability amplitudes
# for an input / output state pair
for os in output_states :
p = circuit_simulator . prob ( input_state , os )
pa = circuit_simulator . probampli ( input_state , os )
print ( f " { input_state } -> { os } : p = { p } , p . ampl .= { pa } " )

Code 4: Example of how to use the back-end Naive described in Section 3.2.3

A.3 SLOS
import perceval as pcvl
from perceval . components import Unitary
circuit = Unitary ( pcvl . Matrix . random_unitary ( 4 ) )
Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

35

## PDF page 36

|1,0,1,0> -> |1,0,1,0>: p=0.11351, p.ampl.=(-0.23806+0.23841j)
|1,0,1,0> -> |1,0,0,1>: p=0.09711, p.ampl.=(0.30757+0.05013j)
|1,0,1,0> -> |0,1,1,0>: p=0.19920, p.ampl.=(-0.02982+0.44532j)
|1,0,1,0> -> |0,0,2,0>: p=0.11104, p.ampl.=(-0.33287-0.01555j)
Figure 19: Output of Code 4
input_state = pcvl . BasicState ( [1 , 0 , 1 , 0 ] )
nsamples = 5
slos_backend = pcvl . BackendFactory . get_backend ( " SLOS " )
circ uit_simulator = slos_backend ( circuit )
# SLOS computes all output probabilities at once
# They can be retrieved via a specialized iterator in the back - end
s tat e_ distribution = pcvl . BSDistribution ()
for ostate , prob in circuit_simulator . al lstat epro b_it erat or ( input_state ) :
st ate_distribution [ ostate ] = prob
pcvl . pdisplay ( state_distribution , output_format = pcvl . Format . LATEX )

Code 5: Example of how to use the back-end SLOS described in Section 3.2.3
state
|1,0,1,0>
|2,0,0,0>
|0,0,1,1>
|0,0,2,0>
|0,0,0,2>
|1,0,0,1>
|0,1,1,0>
|0,1,0,1>
|0,2,0,0>
|1,1,0,0>

probability
0.18959
0.162852
0.158684
0.138282
0.117126
0.088445
0.075928
0.056393
0.01188
0.000819328

Figure 20: Output of Code 5

A.4 Processor and Algorithm
import perceval as pcvl
import numpy as np
from perceval . algorithm import Sampler , Analyzer
from perceval . components import Processor , Source

# SLOS backend does not support sampling natively
# However , the Sampler algorithm is able to reconstruct sampling results ,
transparently , through probability
computing
cnot = pcvl . Circuit (6 , " Raplh CNOT " )
cnot . add (( 3 , 4 ) , pcvl . BS () )
cnot . add (( 0 , 1 ) , pcvl . BS ( pcvl . BS . r_to_theta ( 1 / 3 ) , phi_bl = np . pi , phi_tr = np
. pi /2 , phi_tl = - np . pi / 2 ) )
cnot . add (( 2 , 3 ) , pcvl . BS ( pcvl . BS . r_to_theta ( 1 / 3 ) , phi_bl = np . pi , phi_tr = np
. pi /2 , phi_tl = - np . pi / 2 ) )
cnot . add (( 4 , 5 ) , pcvl . BS ( pcvl . BS . r_to_theta ( 1 / 3 ) ) )
cnot . add (( 3 , 4 ) , pcvl . BS () )

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

36

## PDF page 37

def po stselection_func ( ostate ) :
return ostate [ 0 ] = = 0 and ( ostate [ 1 ] + ostate [ 2 ] = = 1 ) \
and ostate [ 5 ] = = 0 and ( ostate [ 3 ] + ostate [ 4 ] = = 1 )
cnot_processor = pcvl . Processor ( " SLOS " , cnot )
cnot_processor . set_postprocess ( postselection_func )
nsample = 50000
sampler = Sampler ( cnot_processor )
cnot_processor . with_input ( pcvl . BasicState ( [0 , 1 , 0 , 1 , 0 , 0 ] ) ) #
Corresponds to logical qubit state |0
,0 >
output = sampler . sample_count ( nsample )
pcvl . pdisplay ( output [ ’ results ’] , output_format = pcvl . Format . LATEX )
print ( f " Ratio of samples with 2 photons : { pcvl . simple_float ( output [ ’
physical_perf ’]) [ 0 ] } " )
print ( f " Gate performance : { pcvl . simple_float ( output [ ’ logical_perf ’]) [ 0 ] } " )
cnot_processor . source = Source ( emission_probability = 0 . 5 ) # Now use a
source with a 50 % first lens
brigthness
# With an imperfect source , the expected state is turned to an actual input
distribution by the source model .
cnot_processor . with_input ( pcvl . BasicState ( [0 , 1 , 0 , 1 , 0 , 0 ] ) )
output = sampler . sample_count ( nsample )
# Here we expect perfect results , with a low physical performance
# ( a lot of samples are discarded because they do not produce a 2 photon
coincidence )
pcvl . pdisplay ( output [ ’ results ’] , output_format = pcvl . Format . LATEX )
print ( f " Ratio of samples with 2 photons : { pcvl . simple_float ( output [ ’
physical_perf ’]) [ 0 ] } " )
print ( f " Gate performance : { pcvl . simple_float ( output [ ’ logical_perf ’]) [ 0 ] } " )
# Now use a source that may emit distinguishable photons , or 2 photons at
once
cnot_processor . source = Source ( emission_probability = 0 .5 ,
indistinguishability = 0 . 95 ,
mul tiph oton _comp onen t = 0 . 1 )
cnot_processor . with_input ( pcvl . BasicState ( [0 , 1 , 0 , 1 , 0 , 0 ] ) )
output = sampler . sample_count ( nsample )
# Here the results start being noisy
pcvl . pdisplay ( output [ ’ results ’] , output_format = pcvl . Format . LATEX )
print ( f " Ratio of samples with 2 photons : { pcvl . simple_float ( output [ ’
physical_perf ’]) [ 0 ] } " )
print ( f " Gate performance : { pcvl . simple_float ( output [ ’ logical_perf ’]) [ 0 ] } " )

Code 6: Example of how to use the Processor described in Section 3.2.4

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

37

## PDF page 38

state
count
|0,1,0,1,0,0> 50000
Ratio of samples with 2 photons:

1

Gate performance: 1/9
state
count
|0,1,0,1,0,0> 50000
Ratio of samples with 2 photons:

1/4

Gate performance: 1/9
state
count
|0,1,0,1,0,0> 47347
|0,0,1,1,0,0>
2653
Ratio of samples with 2 photons:
Gate performance:

0.257315

0.108027

Figure 21: Output of Code 6

B Codes of Section 4
B.1 The Hong-Ou-Mandel Effect
import perceval as pcvl
from random import random
from collections import Counter
import matplotlib . pyplot as plt
# register_click function will register each consecutive click
# and calculate the distance between
# click on different arms of the inteferometer
# last_click is where we found the last photon
last_click = None
# distance is how many click away it was
distance = None
def register_click ( sample ) :
global counts , last_click , distance
if sample [ 0 ] and sample [ 1 ] :
counts [ 0 ] + = 1
last_click = None
else :
if sample [ 1 ] :
if last_click = = 0 :
counts [ distance ] + = 1
last_click = 1
distance = 1
elif sample [ 0 ] :
if last_click = = 1 :
counts [ - distance ] + = 1
last_click = 0
distance = 1
elif distance :
distance + = 1
# imperfect source with a slight g_2
source = pcvl . Source ( m ultip hoto n_co mpone nt = 0 . 01 )
Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

38

## PDF page 39

# we define the circuit
HOM = pcvl . Processor ( " SLOS " , 2 , source )
HOM . add (( 0 , 1 ) , pcvl . BS () )
HOM . add (1 , pcvl . TD ( 1 ) )
HOM . add (( 0 , 1 ) , pcvl . BS () )
pcvl . pdisplay ( HOM )
# the circuit is " expanded " - ie , time loop is converted into
# additional modes
# and we define a new processor for this circuit
expand_components , extend_m = pcvl . computation . expand_TD ( HOM . flatten () , 2 ,
2 , 1 , False )
p = pcvl . Processor ( " CliffordClifford2017 " , extend_m , source )
for r , c in expand_components :
p . add (r , c )
pcvl . pdisplay ( p )

counts = Counter ()
photon_delay = 0
# generate 2000 photons , since we have expanded time in
# additional modes , each iteration is 2 time - steps
for i in range ( 1000 ) :
# photon have 30 % of being emitted
input = [ random () > 0 . 3 and 1 or 0 , 0 , random () > 0 . 3 and 1 or 0 , 0 ,
photon_delay ]
if sum ( input ) :
# if there is at least one photon
p . with_input ( pcvl . BasicState ( input ) )
out = pcvl . algorithm . Sampler ( p ) . samples ( 1 ) [ " results " ] [ 0 ]
register_click ( out [ 0 : 2 ] )
register_click ( out [ 2 : 4 ] )
photon_delay = out [ 4 ]
else :
# otherwise , we register the 2 following clicks as 0
register_click (( 0 , 0 ) )
register_click (( 0 , 0 ) )
photon_delay = 0
# the distribution
print ( counts )
fig = plt . figure ()
dist = list ( range ( -2 , 3 ) )
ax = fig . add_axes ( [0 ,0 ,1 , 1 ] )
count_dist = [ counts [ d ] for d in dist ]
ax . bar ( dist , count_dist )
plt . show ()

Code 7: Example code - 4.1 Hong-Ou-Mandel Effect

B.2 Boson Sampling
from collections import Counter
import gzip
import pickle
import time
import random
Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

39

## PDF page 40

import perceval as pcvl
from perceval . algorithm import Sampler
n = 14
m = 60
N = 5000000
Unitary_60 =

# number of photons at the input
# number of modes
# number of samples
pcvl . Matrix . random_unitary ( m )

mzi = ( pcvl . BS () // (0 , pcvl . PS ( phi = pcvl . Parameter ( " \ phi_a " ) ) )
// pcvl . BS () // (1 , pcvl . PS ( phi = pcvl . Parameter ( " \ phi_b " ) ) ) )
Line ar_Circuit_60 = pcvl . Circuit . decomposition ( Unitary_60 , mzi ,
phase_shifter_fn = pcvl . PS ,
shape = " triangle " )
QPU = pcvl . Processor ( " CliffordClifford2017 " , Linear_Circuit_60 )
# one can choose which mode he / she wants at input , or we can choose it
randomly
def Generating_Input (n , m , modes = None ) :
" This function randomly chooses an input with n photons in m modes . "
if modes = = None :
modes = sorted ( random . sample ( range ( m ) ,n ) )
state = " | "
for i in range ( m ) :
state = state + " 0 " * ( 1 - ( i in modes ) ) + " 1 " * ( i in modes ) + " ," * ( i <
m-1)
return pcvl . BasicState ( state + " >" )
input_state = Generating_Input (n , m )
QPU . with_input ( input_state )
# Keep all outputs
QPU . m od e_post_selection ( 0 )
sampler = Sampler ( QPU )
# if we want to launch parallel process
worker_id = 1
# store the input and the unitary
with open ( " % dphotons_ % dmodes_ % dsamples - worker %s - unitary . pkl " % (n ,m ,N ,
worker_id ) , ’ wb ’) as f :
pickle . dump ( Unitary_60 , f )
with open ( " % dphotons_ % dmodes_ % dsamples - worker %s - inputstate . pkl " % (n ,m ,N ,
worker_id ) , ’w ’) as f :
f . write ( str ( input_state ) + " \ n " )

with gzip . open ( " % dphotons_ % dmodes_ % dsamples - worker %s - samples . txt . gz " % (n ,m ,
N , worker_id ) , ’ wb ’) as f :
start = time . time ()
for _ in range ( N ) :
f . write (( str ( sampler . samples ( 1 ) [ " results " ] [ 0 ] ) + " \ n " ) . encode () )
end = time . time ()
f . write ( str ( " == > % d \ n " % ( end - start ) ) . encode () )
count = 0
b u n c h i n g_di strib utio n = Counter ()
with gzip . open ( " % dphotons_ % dmodes_ % dsamples - worker %s - samples . txt . gz " % (n ,m ,N
, worker_id ) , " rt " ) as f :

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

40

## PDF page 41

for l in f :
l = l . strip ()
if l . startswith ( " | " ) and l . endswith ( " >" ) :
try :
st = pcvl . BasicState ( l )
count + = 1
bun chin g_di strib utio n [ st . photon2mode ( st . n - 1 ) ] + = 1
except Exception :
pass
print ( count , " samples " )
print ( " Bunching Distribution : " , " \ t " . join ( [ str ( bun chin g_dis trib utio n [ k ] )
for k in range ( m ) ] ) )

Code 8: Example code - 4.2 Boson Sampling

B.3 Grover’s Algorithm
import
import
import
import

numpy as np
sympy as sp
matplotlib . pyplot as plt
perceval as pcvl

states = [ pcvl . BasicState ( " |0 , { P : H } >" ) ,
pcvl . BasicState ( " |0 , { P : V } >" ) ,
pcvl . BasicState ( " | { P : H } ,0 > " ) ,
pcvl . BasicState ( " | { P : V } ,0 > " ) ,
]
states_modes = [
pcvl . BasicState ( [0 ,
pcvl . BasicState ( [0 ,
pcvl . BasicState ( [0 ,
pcvl . BasicState ( [1 ,
]

0,
0,
1,
0,

0,
1,
0,
0,

1]),
0]),
0]),
0])

BS = pcvl . BS . Ry ()
pcvl . pdisplay ( BS . U )
def HWP ( xsi ) :
hwp = pcvl . Circuit ( m = 1 )
hwp . add (0 , pcvl . HWP ( xsi ) ) . add (0 , pcvl . PS ( - sp . pi / 2 ) )
return hwp
init_circuit = pcvl . Circuit ( m =2 , name = " Initialization " )
init_circuit . add (0 , HWP ( sp . pi / 8 ) )
init_circuit . add (( 0 , 1 ) , BS )
init_circuit . add (0 , pcvl . PS ( - sp . pi ) )
def oracle ( mark ) :
""" Values 0 , 1 , 2 and 3 for parameter ’ mark ’ respectively mark the
elements " 00 " , " 01 " , " 10 " and " 11
" of the list . """
oracle_circuit = pcvl . Circuit ( m =2 , name = ’ Oracle ’)
# The following dictionnary translates n into the corresponding
component settings
oracle_dict = { 0 : (1 , 0 ) , 1 : (0 , 1 ) , 2 : (1 , 1 ) , 3 : (0 , 0 ) }
PC_state , LC_state = oracle_dict [ mark ]
# Mode b
if PC_state = = 1 :
oracle_circuit . add (0 , HWP ( 0 ) )
Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

41

## PDF page 42

oracle_circuit . add (0 , pcvl . PR ( sp . pi / 2 ) )
if LC_state = = 1 :
oracle_circuit . add (0 , HWP ( 0 ) )
# Mode a
if LC_state = = 1 :
oracle_circuit . add (1 , HWP ( 0 ) )
if PC_state = = 1 :
oracle_circuit . add (1 , HWP ( 0 ) )
return oracle_circuit
inve rsion_circuit = pcvl . Circuit ( m =2 , name = ’ Inversion ’)
inve rsion_circuit . add (( 0 , 1 ) , BS )
inve rsion_circuit . add (0 , HWP ( sp . pi / 4 ) )
inve rsion_circuit . add (( 0 , 1 ) , BS )
dete ction_circuit = pcvl . Circuit ( m =4 , name = ’ Detection ’)
dete ction_circuit . add (( 0 , 1 ) , pcvl . PBS () )
dete ction_circuit . add (( 2 , 3 ) , pcvl . PBS () )
def grover_circuit ( mark ) :
grover_circuit = pcvl . Circuit ( m =4 , name = ’ Grover ’)
grover_circuit . add (0 , init_circuit ) . add (0 , oracle ( mark ) ) . add (0 ,
inversion_circuit )
grover_circuit . add (1 , pcvl . PERM ( [1 , 0 ] ) ) . add (0 , detection_circuit )
return grover_circuit

# Circuit simulation
input_state = pcvl . BasicState ( " | { P : H } ,0 , 0 , 0 > " )
results_list = [ ] # probability amplitudes storage
for mark in range ( 4 ) :
sim = pcvl . Processor ( " Naive " , grover_circuit ( mark ) )
ca = pcvl . algorithm . Analyzer ( sim ,
input_states = [ input_state ] ,
output_states = states_modes ,
)
results_list . append ( ca . distribution [ 0 ] )
# Plot data
labels = [ ’" 00 " ’ , ’" 01 " ’ , ’" 10 " ’ , ’" 11 " ’]
stat e_0_prob_list = results_list [ 0 ]
stat e_1_prob_list = results_list [ 1 ]
stat e_2_prob_list = results_list [ 2 ]
stat e_3_prob_list = results_list [ 3 ]
x = np . arange ( 4 ) # label locations
width = 0 . 1 # the width of the bars
fig , ax = plt . subplots ( dpi = 150 )
rects_0 = ax . bar ( x - 3 * width / 2 , state_0_prob_list , width , label = str (
states [ 0 ] ) )
rects_1 = ax . bar ( x - width / 2 , state_1_prob_list , width , label = str ( states [
1]))
rects_2 = ax . bar ( x + width / 2 , state_2_prob_list , width , label = str ( states [
2]))
rects_3 = ax . bar ( x + 3 * width / 2 , state_3_prob_list , width , label = str (
states [ 3 ] ) )
ax . set_xlabel ( ’ Marked database element ’)
ax . set_ylabel ( ’ Detection probability ’)
ax . set_xticks (x , labels )

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

42

## PDF page 43

ax . legend ()
ax . grid ( True , axis = ’x ’)
plt . show ()

Code 9: Example code - 4.3 Grover’s algorithm

B.4 Shor’s Algorithm
import perceval as pcvl
def toFockState ( qubitState ) :
# path encoding
pe = { 0 : [1 , 0 ] , 1 : [0 , 1 ] }
return [ 0 ] + pe [ qubitState [ 0 ] ] \
+ pe [ qubitState [ 2 ] ] + [0 , 0 ] \
+ pe [ qubitState [ 1 ] ] + pe [ qubitState [ 3 ] ] + [ 0 ]
def toQubitState ( fockState ) :
# qubit modes
x1 = [1 , 2 ]
f1 = [3 , 4 ]
x2 = [7 , 8 ]
f2 = [9 , 10 ]
# auxiliary modes
am1 = [0 , 5 ]
am2 = [6 , 11 ]
# auxiliary modes
for i in am1 + am2 :
if fockState [ i ] ! = 0 :
return None
L = []
# qubit modes
for q in [ x1 , x2 , f1 , f2 ] :
if fockState [ q [ 0 ] ] + fockState [ q [ 1 ] ] ! = 1 :
return None
else :
L . append ( fockState [ q [ 1 ] ] )
return L
def strState ( state ) :
return str ( pcvl . BasicState ( state ) )
# Build the circuit
circ = pcvl . Circuit ( 12 )
# qubit modes
# for qubit states 0 , 1
x1 = [1 , 2 ]
f1 = [3 , 4 ]
x2 = [7 , 8 ]
f2 = [9 , 10 ]
# auxiliary modes
am1 = [0 , 5 ]
am2 = [6 , 11 ]

# H gates
for q in [ x1 , f1 , x2 , f2 ] :
circ . add (q , pcvl . BS . H () )
Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

43

## PDF page 44

# CZ gates
for x , f , am in [ ( x1 , f1 , am1 ) , ( x2 , f2 , am2 ) ] :
circ . add (( am [ 0 ] , x [ 0 ] ) , pcvl . BS ( pcvl . BS . r_to_theta ( 1 / 3 ) ) ) # R = 1 / 3
circ . add (( x [ 1 ] , f [ 0 ] ) , pcvl . BS ( pcvl . BS . r_to_theta ( 1 / 3 ) ) )
circ . add (( f [ 1 ] , am [ 1 ] ) , pcvl . BS ( pcvl . BS . r_to_theta ( 1 / 3 ) ) )
# H gates
for q in [ f1 , f2 ] :
circ . add (q , pcvl . BS . H () )
# Create input state
qubit_istate = [0 ,0 ,0 , 1 ]
istate = toFockState ( qubit_istate )
# Simulation
backend = pcvl . BackendFactory () . get_backend ( " Naive " )
simulator = backend ( circ )
o ut p u t _qubit_states = [
[ x1 , x2 , f1 , f2 ]
for x1 in [0 , 1 ] for x2 in [0 , 1 ] for f1 in [0 , 1 ] for f2 in [0 , 1 ]
]
print ( " Output state amplitudes : ( post - selected on qubit states , not
renormalized ) " )
print ( " | x1 , x2 , f1 , f2 > " )
for oqstate in output_qubit_states :
ostate = toFockState ( oqstate )
a = simulator . probampli ( pcvl . BasicState ( istate ) , pcvl . BasicState ( ostate
))
print ( strState ( oqstate ) , a )
input_states = {
pcvl . BasicState ( pcvl . BasicState ( istate ) ) : strState ( qubit_istate )
}
e x p e c t e d _ou tp ut _st at es = {
pcvl . BasicState ( toFockState ( [ x1 , x2 , x1 , 1 - x2 ] ) ) : strState ( [ x1 , x2 , x1 , 1 - x2 ]
)
for x1 in [0 , 1 ] for x2 in [0 , 1 ]
}
p = pcvl . Processor ( " Naive " , circ )
ca = pcvl . algorithm . Analyzer (p , input_states , exp ec te d_ out pu t_ st ate s )
ca . compute ()
print ( " Output state distribution : ( post - selected on expected qubit states ,
not renormalized ) " )
print ( " | x1 , x2 , f1 , f2 > " )
pcvl . pdisplay ( ca )

Code 10: Example code - 4.4 Shor’s algorithm

B.5 Variational Quantum Eigensolver
from tqdm . auto import tqdm
import numpy as np
from scipy . optimize import minimize
Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

44

## PDF page 45

import random
import matplotlib . pyplot as plt
import perceval as pcvl
simu lator_backend = pcvl . BackendFactory () . get_backend ( " Naive " )
# List of the parameters phi1 , phi2 ,... , phi8
List_Parameters = [ ]
# VQE is a 6 optical mode circuit
VQE = pcvl . Circuit ( 6 )
VQE . add (( 1 , 2 ) , pcvl . BS () )
VQE . add (( 3 , 4 ) , pcvl . BS () )
List_Parameters . append ( pcvl . Parameter ( " phi1 " ) )
VQE . add (( 2 ,) , pcvl . PS ( phi = List_Parameters [ - 1 ] ) )
List_Parameters . append ( pcvl . Parameter ( " phi3 " ) )
VQE . add (( 4 ,) , pcvl . PS ( phi = List_Parameters [ - 1 ] ) )
VQE . add (( 1 , 2 ) , pcvl . BS () )
VQE . add (( 3 , 4 ) , pcvl . BS () )
List_Parameters . append ( pcvl . Parameter ( " phi2 " ) )
VQE . add (( 2 ,) , pcvl . PS ( phi = List_Parameters [ - 1 ] ) )
List_Parameters . append ( pcvl . Parameter ( " phi4 " ) )
VQE . add (( 4 ,) , pcvl . PS ( phi = List_Parameters [ - 1 ] ) )

# CNOT ( Post - selected with a success probability of 1 / 9 )
VQE . add ( [0 ,1 ,2 ,3 ,4 , 5 ] , pcvl . PERM ( [0 ,1 ,2 ,3 ,4 , 5 ] ) ) # Identity PERM ( permutation
) for the purpose of drawing a nice
circuit
VQE . add (( 3 , 4 ) , pcvl . BS () )
VQE . add ( [0 ,1 ,2 ,3 ,4 , 5 ] , pcvl . PERM ( [0 ,1 ,2 ,3 ,4 , 5 ] ) ) # Identity PERM ( permutation
) for the same purpose
VQE . add (( 0 , 1 ) , pcvl . BS ( pcvl . BS . r_to_theta ( 1 / 3 ) ) )
VQE . add (( 2 , 3 ) , pcvl . BS ( pcvl . BS . r_to_theta ( 1 / 3 ) ) )
VQE . add (( 4 , 5 ) , pcvl . BS ( pcvl . BS . r_to_theta ( 1 / 3 ) ) )
VQE . add ( [0 ,1 ,2 ,3 ,4 , 5 ] , pcvl . PERM ( [0 ,1 ,2 ,3 ,4 , 5 ] ) ) # Identity PERM ( permutation
) for the same purpose
VQE . add (( 3 , 4 ) , pcvl . BS () )
VQE . add ( [0 ,1 ,2 ,3 ,4 , 5 ] , pcvl . PERM ( [0 ,1 ,2 ,3 ,4 , 5 ] ) ) # Identity PERM ( permutation
) for the same purpose
List_Parameters . append ( pcvl . Parameter ( " phi5 " ) )
VQE . add (( 2 ,) , pcvl . PS ( phi = List_Parameters [ - 1 ] ) )
List_Parameters . append ( pcvl . Parameter ( " phi7 " ) )
VQE . add (( 4 ,) , pcvl . PS ( phi = List_Parameters [ - 1 ] ) )
VQE . add (( 1 , 2 ) , pcvl . BS () )
VQE . add (( 3 , 4 ) , pcvl . BS () )
List_Parameters . append ( pcvl . Parameter ( " phi6 " ) )
VQE . add (( 2 ,) , pcvl . PS ( phi = List_Parameters [ - 1 ] ) )
List_Parameters . append ( pcvl . Parameter ( " phi8 " ) )
VQE . add (( 4 ,) , pcvl . PS ( phi = List_Parameters [ - 1 ] ) )
VQE . add (( 1 , 2 ) , pcvl . BS () )
VQE . add (( 3 , 4 ) , pcvl . BS () )
# Mode 0 and 5 are auxillary .
# 1st qubit is path encoded in modes 1 & 2
# 2nd qubit in 3 & 4
# Input states of the photonic circuit
input_states = {

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

45

## PDF page 46

pcvl . BasicState ( [0 ,1 ,0 ,1 ,0 , 0 ] ) : " | 00 > " }
# Outputs in the computational basis
output_states = {
pcvl . BasicState ( [0 ,1 ,0 ,1 ,0 , 0 ] ) : " | 00 > " ,
pcvl . BasicState ( [0 ,1 ,0 ,0 ,1 , 0 ] ) : " | 01 > " ,
pcvl . BasicState ( [0 ,0 ,1 ,1 ,0 , 0 ] ) : " | 10 > " ,
pcvl . BasicState ( [0 ,0 ,1 ,0 ,1 , 0 ] ) : " | 11 > " }
def minimize_loss ( lp = None ) :
# Updating the parameters on the chip
for idx , p in enumerate ( lp ) :
List_Parameters [ idx ] . set_value ( p )
# Simulation , Quantum processing part of the VQE
s_VQE = simulator_backend ( VQE . compute_unitary ( use_symbolic = False ) )
# Collecting the output state of the circuit
psi = [ ]
for input_state in input_states :
for output_state in output_states : # | 00 > , | 01 > , | 10 > , | 11 >
psi . append ( s_VQE . probampli ( input_state , output_state ) )
# Evaluating the mean value of the Hamiltonian . # The Hamiltonians
H is defined in the
following block
psi_prime = np . dot ( H [ R ] [ 1 ] , psi )
loss = np . real ( sum ( sum ( np . conjugate ( psi ) * np . array ( psi_prime [ 0 ] ) ) ) ) /
( sum ( [ i * np . conjugate ( i ) for i
in psi ] ) )
loss = np . real ( loss )
tq . set_description ( ’% g / % g
return ( loss )

loss function = % g ’ % (R , len ( H ) , loss ) )

# Hamiltonian # 1
Hamiltonian_elem = np . array ( [ [ [0 ,0 ,0 , 0 ] ,[0 ,0 ,0 , 0 ] ,[0 ,0 ,0 , 0 ] ,[0 ,0 ,0 , 0 ] ] ,
# 00
[ [1 ,0 ,0 , 0 ] ,[0 ,1 ,0 , 0 ] ,[0 ,0 ,1 , 0 ] ,[0 ,0 ,0 , 1 ] ] ,
# II
[ [0 ,1 ,0 , 0 ] ,[1 ,0 ,0 , 0 ] ,[0 ,0 ,0 , 1 ] ,[0 ,0 ,1 , 0 ] ] ,
# IX
[ [1 ,0 ,0 , 0 ] ,[0 , -1 ,0 , 0 ] ,[0 ,0 ,1 , 0 ] ,[0 ,0 ,0 , - 1 ] ] ,
# IZ
[ [0 ,0 ,1 , 0 ] ,[0 ,0 ,0 , 1 ] ,[1 ,0 ,0 , 0 ] ,[0 ,1 ,0 , 0 ] ] ,
# XI
[ [0 ,0 ,0 , 1 ] ,[0 ,0 ,1 , 0 ] ,[0 ,1 ,0 , 0 ] ,[1 ,0 ,0 , 0 ] ] ,
# XX
[ [0 ,0 ,1 , 0 ] ,[0 ,0 ,0 , - 1 ] ,[1 ,0 ,0 , 0 ] ,[0 , -1 ,0 , 0 ] ] ,
# XZ
[ [1 ,0 ,0 , 0 ] ,[0 ,1 ,0 , 0 ] ,[0 ,0 , -1 , 0 ] ,[0 ,0 ,0 , - 1 ] ] ,
# ZI
[ [0 ,1 ,0 , 0 ] ,[1 ,0 ,0 , 0 ] ,[0 ,0 ,0 , - 1 ] ,[0 ,0 , -1 , 0 ] ] ,
# ZX
[ [1 ,0 ,0 , 0 ] ,[0 , -1 ,0 , 0 ] ,[0 ,0 , -1 , 0 ] ,[0 ,0 ,0 , 1 ] ] ] )
# ZZ

Hamiltonian_coef = np . matrix (
# [R , II , IX , IZ , XI , XZ , XX , ZI , ZX , ZZ ]

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

46

## PDF page 47

[ [ 0 . 05 , 33 . 9557 , - 0 . 1515 , - 2 . 4784 , - 0 . 1515 , 0 . 1412 , 0 . 1515 , - 2 . 4784 , 0 . 1515 , 0 . 2746 ]
,
[ 0 .1 , 13 . 3605 , - 0 . 1626 , - 2 . 4368 , - 0 . 1626 , 0 . 2097 , 0 . 1626 , - 2 . 4368 , 0 . 1626 , 0 . 2081 ] ,
[ 0 . 15 , 6 . 8232 , - 0 . 1537 , - 2 . 3801 , - 0 . 1537 , 0 . 2680 , 0 . 1537 , - 2 . 3801 , 0 . 1537 , 0 . 1512 ] ,
[ 0 .2 , 3 . 6330 , - 0 . 1405 , - 2 . 2899 , - 0 . 1405 , 0 . 3027 , 0 . 1405 , - 2 . 2899 , 0 . 1405 , 0 . 1176 ] ,
[ 0 . 25 , 1 . 7012 , - 0 . 1324 , - 2 . 1683 , - 0 . 1324 , 0 . 3211 , 0 . 1324 , - 2 . 1683 , 0 . 1324 , 0 . 1010 ] ,
[ 0 .3 , 0 . 3821 , - 0 . 1306 , - 2 . 0305 , - 0 . 1306 , 0 . 3303 , 0 . 1306 , - 2 . 0305 , 0 . 1306 , 0 . 0943 ] ,
[ 0 . 35 , - 0 . 5810 , - 0 . 1335 , - 1 . 8905 , - 0 . 1335 , 0 . 3344 , 0 . 1335 , - 1 . 8905 , 0 . 1335 , 0 . 0936 ] ,
[ 0 .4 , - 1 . 3119 , - 0 . 1396 , - 1 . 7568 , - 0 . 1396 , 0 . 3352 , 0 . 1396 , - 1 . 7568 , 0 . 1396 , 0 . 0969 ] ,
[ 0 . 45 , - 1 . 8796 , - 0 . 1477 , - 1 . 6339 , - 0 . 1477 , 0 . 3339 , 0 . 1477 , - 1 . 6339 , 0 . 1477 , 0 . 1030 ] ,
[ 0 .5 , - 2 . 3275 , - 0 . 1570 , - 1 . 5236 , - 0 . 1570 , 0 . 3309 , 0 . 1570 , - 1 . 5236 , 0 . 1570 , 0 . 1115 ] ,
[ 0 . 55 , - 2 . 6844 , - 0 . 1669 , - 1 . 4264 , - 0 . 1669 , 0 . 3264 , 0 . 1669 , - 1 . 4264 , 0 . 1669 , 0 . 1218 ] ,
[ 0 .6 , - 2 . 9708 , - 0 . 1770 , - 1 . 3418 , - 0 . 1770 , 0 . 3206 , 0 . 1770 , - 1 . 3418 , 0 . 1770 , 0 . 1339 ] ,
[ 0 . 65 , - 3 . 2020 , - 0 . 1871 , - 1 . 2691 , - 0 . 1871 , 0 . 3135 , 0 . 1871 , - 1 . 2691 , 0 . 1871 , 0 . 1475 ] ,
[ 0 .7 , - 3 . 3893 , - 0 . 1968 , - 1 . 2073 , - 0 . 1968 , 0 . 3052 , 0 . 1968 , - 1 . 2073 , 0 . 1968 , 0 . 1626 ] ,
[ 0 . 75 , - 3 . 5417 , - 0 . 2060 , - 1 . 1552 , - 0 . 2060 , 0 . 2958 , 0 . 2060 , - 1 . 1552 , 0 . 2060 , 0 . 1791 ] ,
[ 0 .8 , - 3 . 6660 , - 0 . 2145 , - 1 . 1117 , - 0 . 2145 , 0 . 2853 , 0 . 2145 , - 1 . 1117 , 0 . 2145 , 0 . 1968 ] ,
[ 0 . 85 , - 3 . 7675 , - 0 . 2222 , - 1 . 0758 , - 0 . 2222 , 0 . 2738 , 0 . 2222 , - 1 . 0758 , 0 . 2222 , 0 . 2157 ] ,
[ 0 .9 , - 3 . 8505 , - 0 . 2288 , - 1 . 0466 , - 0 . 2288 , 0 . 2613 , 0 . 2288 , - 1 . 0466 , 0 . 2288 , 0 . 2356 ] ,
[ 0 . 95 , - 3 . 9183 , - 0 . 2343 , - 1 . 0233 , - 0 . 2343 , 0 . 2481 , 0 . 2343 , - 1 . 0233 , 0 . 2343 , 0 . 2564 ] ,
[1 , - 3 . 9734 , - 0 . 2385 , - 1 . 0052 , - 0 . 2385 , 0 . 2343 , 0 . 2385 , - 1 . 0052 , 0 . 2385 , 0 . 2779 ] ,
[ 1 . 05 , - 4 . 0180 , - 0 . 2414 , - 0 . 9916 , - 0 . 2414 , 0 . 2199 , 0 . 2414 , - 0 . 9916 , 0 . 2414 , 0 . 3000 ] ,
[ 1 .1 , - 4 . 0539 , - 0 . 2430 , - 0 . 9820 , - 0 . 2430 , 0 . 2053 , 0 . 2430 , - 0 . 9820 , 0 . 2430 , 0 . 3225 ] ,
[ 1 . 15 , - 4 . 0825 , - 0 . 2431 , - 0 . 9758 , - 0 . 2431 , 0 . 1904 , 0 . 2431 , - 0 . 9758 , 0 . 2431 , 0 . 3451 ] ,
[ 1 .2 , - 4 . 1050 , - 0 . 2418 , - 0 . 9725 , - 0 . 2418 , 0 . 1756 , 0 . 2418 , - 0 . 9725 , 0 . 2418 , 0 . 3678 ] ,
[ 1 . 25 , - 4 . 1224 , - 0 . 2392 , - 0 . 9716 , - 0 . 2392 , 0 . 1610 , 0 . 2392 , - 0 . 9716 , 0 . 2392 , 0 . 3902 ] ,
[ 1 .3 , - 4 . 1356 , - 0 . 2353 , - 0 . 9728 , - 0 . 2353 , 0 . 1466 , 0 . 2353 , - 0 . 9728 , 0 . 2353 , 0 . 4123 ] ,
[ 1 . 35 , - 4 . 1454 , - 0 . 2301 , - 0 . 9757 , - 0 . 2301 , 0 . 1327 , 0 . 2301 , - 0 . 9757 , 0 . 2301 , 0 . 4339 ] ,
[ 1 .4 , - 4 . 1523 , - 0 . 2239 , - 0 . 9798 , - 0 . 2239 , 0 . 1194 , 0 . 2239 , - 0 . 9798 , 0 . 2239 , 0 . 4549 ] ,
[ 1 . 45 , - 4 . 1568 , - 0 . 2167 , - 0 . 9850 , - 0 . 2167 , 0 . 1068 , 0 . 2167 , - 0 . 9850 , 0 . 2167 , 0 . 4751 ] ,
[ 1 .5 , - 4 . 1594 , - 0 . 2086 , - 0 . 9910 , - 0 . 2086 , 0 . 0948 , 0 . 2086 , - 0 . 9910 , 0 . 2086 , 0 . 4945 ] ,
[ 1 . 55 , - 4 . 1605 , - 0 . 1998 , - 0 . 9975 , - 0 . 1998 , 0 . 0837 , 0 . 1998 , - 0 . 9975 , 0 . 1998 , 0 . 5129 ] ,
[ 1 .6 , - 4 . 1602 , - 0 . 1905 , - 1 . 0045 , - 0 . 1905 , 0 . 0734 , 0 . 1905 , - 1 . 0045 , 0 . 1905 , 0 . 5304 ] ,
[ 1 . 65 , - 4 . 1589 , - 0 . 1807 , - 1 . 0116 , - 0 . 1807 , 0 . 0640 , 0 . 1807 , - 1 . 0116 , 0 . 1807 , 0 . 5468 ] ,
[ 1 .7 , - 4 . 1568 , - 0 . 1707 , - 1 . 0189 , - 0 . 1707 , 0 . 0555 , 0 . 1707 , - 1 . 0189 , 0 . 1707 , 0 . 5622 ] ,
[ 1 . 75 , - 4 . 1540 , - 0 . 1605 , - 1 . 0262 , - 0 . 1605 , 0 . 0479 , 0 . 1605 , - 1 . 0262 , 0 . 1605 , 0 . 5766 ] ,
[ 1 .8 , - 4 . 1508 , - 0 . 1503 , - 1 . 0334 , - 0 . 1503 , 0 . 0410 , 0 . 1503 , - 1 . 0334 , 0 . 1503 , 0 . 5899 ] ,
[ 1 . 85 , - 4 . 1471 , - 0 . 1403 , - 1 . 0404 , - 0 . 1403 , 0 . 0350 , 0 . 1403 , - 1 . 0404 , 0 . 1403 , 0 . 6023 ] ,
[ 1 .9 , - 4 . 1431 , - 0 . 1305 , - 1 . 0473 , - 0 . 1305 , 0 . 0297 , 0 . 1305 , - 1 . 0473 , 0 . 1305 , 0 . 6138 ] ,
[ 1 . 95 , - 4 . 1390 , - 0 . 1210 , - 1 . 0540 , - 0 . 1210 , 0 . 0251 , 0 . 1210 , - 1 . 0540 , 0 . 1210 , 0 . 6244 ] ,
[2 , - 4 . 1347 , - 0 . 1119 , - 1 . 0605 , - 0 . 1119 , 0 . 0212 , 0 . 1119 , - 1 . 0605 , 0 . 1119 , 0 . 6342 ] ,
[ 2 . 05 , - 4 . 1303 , - 0 . 1031 , - 1 . 0667 , - 0 . 1031 , 0 . 0178 , 0 . 1031 , - 1 . 0667 , 0 . 1031 , 0 . 6432 ] ,
[ 2 .1 , - 4 . 1258 , - 0 . 0949 , - 1 . 0727 , - 0 . 0949 , 0 . 0148 , 0 . 0949 , - 1 . 0727 , 0 . 0949 , 0 . 6516 ] ,
[ 2 . 15 , - 4 . 1214 , - 0 . 0871 , - 1 . 0785 , - 0 . 0871 , 0 . 0124 , 0 . 0871 , - 1 . 0785 , 0 . 0871 , 0 . 6594 ] ,
[ 2 .2 , - 4 . 1169 , - 0 . 0797 , - 1 . 0840 , - 0 . 0797 , 0 . 0103 , 0 . 0797 , - 1 . 0840 , 0 . 0797 , 0 . 6666 ] ,
[ 2 . 25 , - 4 . 1125 , - 0 . 0729 , - 1 . 0893 , - 0 . 0729 , 0 . 0085 , 0 . 0729 , - 1 . 0893 , 0 . 0729 , 0 . 6733 ] ,
[ 2 .3 , - 4 . 1082 , - 0 . 0665 , - 1 . 0944 , - 0 . 0665 , 0 . 0070 , 0 . 0665 , - 1 . 0944 , 0 . 0665 , 0 . 6796 ] ,
[ 2 . 35 , - 4 . 1040 , - 0 . 0606 , - 1 . 0993 , - 0 . 0606 , 0 . 0058 , 0 . 0606 , - 1 . 0993 , 0 . 0606 , 0 . 6854 ] ,
[ 2 .4 , - 4 . 0998 , - 0 . 0551 , - 1 . 1040 , - 0 . 0551 , 0 . 0047 , 0 . 0551 , - 1 . 1040 , 0 . 0551 , 0 . 6909 ] ,
[ 2 . 45 , - 4 . 0957 , - 0 . 0500 , - 1 . 1085 , - 0 . 0500 , 0 . 0039 , 0 . 0500 , - 1 . 1085 , 0 . 0500 , 0 . 6961 ] ,
[ 2 .5 , - 4 . 0918 , - 0 . 0454 , - 1 . 1128 , - 0 . 0454 , 0 . 0032 , 0 . 0454 , - 1 . 1128 , 0 . 0454 , 0 . 7010 ] ,
[ 2 . 55 , - 4 . 0879 , - 0 . 0411 , - 1 . 1170 , - 0 . 0411 , 0 . 0026 , 0 . 0411 , - 1 . 1170 , 0 . 0411 , 0 . 7056 ] ,
[ 2 .6 , - 4 . 0841 , - 0 . 0371 , - 1 . 1210 , - 0 . 0371 , 0 . 0021 , 0 . 0371 , - 1 . 1210 , 0 . 0371 , 0 . 7099 ] ,
[ 2 . 65 , - 4 . 0805 , - 0 . 0335 , - 1 . 1248 , - 0 . 0335 , 0 . 0017 , 0 . 0335 , - 1 . 1248 , 0 . 0335 , 0 . 7141 ] ,
[ 2 .7 , - 4 . 0769 , - 0 . 0303 , - 1 . 1285 , - 0 . 0303 , 0 . 0014 , 0 . 0303 , - 1 . 1285 , 0 . 0303 , 0 . 7181 ] ,
[ 2 . 75 , - 4 . 0735 , - 0 . 0273 , - 1 . 1321 , - 0 . 0273 , 0 . 0011 , 0 . 0273 , - 1 . 1321 , 0 . 0273 , 0 . 7218 ] ,
[ 2 .8 , - 4 . 0701 , - 0 . 0245 , - 1 . 1356 , - 0 . 0245 , 0 . 0009 , 0 . 0245 , - 1 . 1356 , 0 . 0245 , 0 . 7254 ] ,
[ 2 . 85 , - 4 . 0669 , - 0 . 0221 , - 1 . 1389 , - 0 . 0221 , 0 . 0007 , 0 . 0221 , - 1 . 1389 , 0 . 0221 , 0 . 7289 ] ,
[ 2 .9 , - 4 . 0638 , - 0 . 0198 , - 1 . 1421 , - 0 . 0198 , 0 . 0006 , 0 . 0198 , - 1 . 1421 , 0 . 0198 , 0 . 7322 ] ,
[ 2 . 95 , - 4 . 0607 , - 0 . 0178 , - 1 . 1452 , - 0 . 0178 , 0 . 0005 , 0 . 0178 , - 1 . 1452 , 0 . 0178 , 0 . 7354 ] ,
[3 , - 4 . 0578 , - 0 . 0159 , - 1 . 1482 , - 0 . 0159 , 0 . 0004 , 0 . 0159 , - 1 . 1482 , 0 . 0159 , 0 . 7385 ] ,

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

47

## PDF page 48

[ 3 . 05 , - 4 . 0549 , - 0 . 0142 , - 1 . 1511 , - 0 . 0142 , 0 . 0003 , 0 . 0142 , - 1 . 1511 , 0 . 0142 , 0 . 7414 ] ,
[ 3 .1 , - 4 . 0521 , - 0 . 0127 , - 1 . 1539 , - 0 . 0127 , 0 . 0002 , 0 . 0127 , - 1 . 1539 , 0 . 0127 , 0 . 7443 ] ,
[ 3 . 15 , - 4 . 0494 , - 0 . 0114 , - 1 . 1566 , - 0 . 0114 , 0 . 0002 , 0 . 0114 , - 1 . 1566 , 0 . 0114 , 0 . 7470 ] ,
[ 3 .2 , - 4 . 0468 , - 0 . 0101 , - 1 . 1592 , - 0 . 0101 , 0 . 0001 , 0 . 0101 , - 1 . 1592 , 0 . 0101 , 0 . 7497 ] ,
[ 3 . 25 , - 4 . 0443 , - 0 . 0090 , - 1 . 1618 , - 0 . 0090 , 0 . 0001 , 0 . 0090 , - 1 . 1618 , 0 . 0090 , 0 . 7522 ] ,
[ 3 .3 , - 4 . 0418 , - 0 . 0081 , - 1 . 1643 , - 0 . 0081 , 0 . 0001 , 0 . 0081 , - 1 . 1643 , 0 . 0081 , 0 . 7547 ] ,
[ 3 . 35 , - 4 . 0394 , - 0 . 0072 , - 1 . 1666 , - 0 . 0072 , 0 . 0001 , 0 . 0072 , - 1 . 1666 , 0 . 0072 , 0 . 7571 ] ,
[ 3 .4 , - 4 . 0371 , - 0 . 0064 , - 1 . 1690 , - 0 . 0064 , 0 . 0001 , 0 . 0064 , - 1 . 1690 , 0 . 0064 , 0 . 7595 ] ,
[ 3 . 45 , - 4 . 0349 , - 0 . 0056 , - 1 . 1712 , - 0 . 0056 , 0 . 0000 , 0 . 0056 , - 1 . 1712 , 0 . 0056 , 0 . 7617 ] ,
[ 3 .5 , - 4 . 0327 , - 0 . 0050 , - 1 . 1734 , - 0 . 0050 , 0 . 0000 , 0 . 0050 , - 1 . 1734 , 0 . 0050 , 0 . 7639 ] ,
[ 3 . 55 , - 4 . 0306 , - 0 . 0044 , - 1 . 1756 , - 0 . 0044 , 0 . 0000 , 0 . 0044 , - 1 . 1756 , 0 . 0044 , 0 . 7661 ] ,
[ 3 .6 , - 4 . 0285 , - 0 . 0039 , - 1 . 1776 , - 0 . 0039 , 0 . 0000 , 0 . 0039 , - 1 . 1776 , 0 . 0039 , 0 . 7681 ] ,
[ 3 . 65 , - 4 . 0265 , - 0 . 0035 , - 1 . 1796 , - 0 . 0035 , 0 . 0000 , 0 . 0035 , - 1 . 1796 , 0 . 0035 , 0 . 7702 ] ,
[ 3 .7 , - 4 . 0245 , - 0 . 0030 , - 1 . 1816 , - 0 . 0030 , 0 . 0000 , 0 . 0030 , - 1 . 1816 , 0 . 0030 , 0 . 7721 ] ,
[ 3 . 75 , - 4 . 0226 , - 0 . 0027 , - 1 . 1835 , - 0 . 0027 , 0 . 0000 , 0 . 0027 , - 1 . 1835 , 0 . 0027 , 0 . 7740 ] ,
[ 3 .8 , - 4 . 0208 , - 0 . 0024 , - 1 . 1854 , - 0 . 0024 , 0 . 0000 , 0 . 0024 , - 1 . 1854 , 0 . 0024 , 0 . 7759 ] ,
[ 3 . 85 , - 4 . 0190 , - 0 . 0021 , - 1 . 1872 , - 0 . 0021 , 0 . 0000 , 0 . 0021 , - 1 . 1872 , 0 . 0021 , 0 . 7777 ] ,
[ 3 .9 , - 4 . 0172 , - 0 . 0018 , - 1 . 1889 , - 0 . 0018 , 0 . 0000 , 0 . 0018 , - 1 . 1889 , 0 . 0018 , 0 . 7795 ] ,
[ 3 . 95 , - 4 . 0155 , - 0 . 0016 , - 1 . 1906 , - 0 . 0016 , 0 . 0000 , 0 . 0016 , - 1 . 1906 , 0 . 0016 , 0 . 7812 ] ]
)
# Building the Hamiltonian H [ 0 ]= Radius , H [ 1 ]= H ( Radius )
H=[]
(n , m ) = Hamiltonian_coef . shape
for i in range ( n ) : # i = Radius
h_0 = 1 . 0 * np . matrix ( Hamiltonian_elem [ 0 ] )
for j in range (1 , m ) :
h_0 + = Hamiltonian_coef [i , j ] * np . matrix ( Hamiltonian_elem [ j ] )
H . append ( [ Hamiltonian_coef [i , 0 ] , h_0 ] )
# Simulation
tq = tqdm ( desc = ’ Minimizing ... ’)
radius1 = [ ]
E1 = [ ]
init_param = [ ]

# Displaying progress bar

for R in range ( len ( H ) ) :

# We try to find the ground state eigenvalue for
each radius R
radius1 . append ( H [ R ] [ 0 ] )
if ( init_param = = [ ] ) : #
init_param = [ 2 * ( np . pi ) * random . random () for _ in
List_Parameters ]
else :
for i in range ( len ( init_param ) ) :
init_param [ i ] = VQE . get_parameters () [ i ] . _value

# Finding the ground state eigen value for each H ( R )
result = minimize ( minimize_loss , init_param , method = ’ Nelder - Mead ’)
E1 . append ( result . get ( ’ fun ’) )
tq . set_description ( ’ Finished ’)
E1_th = [ ]
for h in H :
l0 = np . linalg . eigvals ( h [ 1 ] )
l0 . sort ()
E1_th . append ( min ( l0 ) )
plt . plot ( 100 * np . array ( radius1 ) , E1_th , ’ orange ’)
plt . plot ( 100 * np . array ( radius1 ) ,E1 , ’x ’)
plt . ylabel ( ’ Energy ( MJ / mol ) ’)

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

48

## PDF page 49

plt . xlabel ( ’ Atomic separation R ( pm ) ’)
plt . legend ( [ ’ Theoretical eigenvalues ’ , ’ Eigenvalues computed with Perceval ’
])
plt . show ()
plt . plot ( 100 * np . array ( radius1 ) , E1_th , ’ orange ’)
plt . plot ( 100 * np . array ( radius1 ) ,E1 , ’x ’)
plt . axis ( [ 50 , 250 , - 5 .8 , - 5 . 5 ] )
plt . ylabel ( ’ Energy ( MJ / mol ) ’)
plt . xlabel ( ’ Atomic separation R ( pm ) ’)
plt . legend ( [ ’ Theoretical eigenvalues ’ , ’ Eigenvalues computed with Perceval ’
])
plt . show ()
min_value = min ( E1 )
min_index = E1 . index ( min_value )
print ( ’ The minimum energy is E_g ( ’+ str ( radius1 [ min_index ] ) + ’) = ’+ str ( E1 [
min_index ] ) + ’ MJ / mol and is attained
for R_min = ’+ str ( radius1 [ min_index ] ) +
’ pm ’)

Code 11: Example code - 4.5 Variational Quantum Eigensolver

B.6 Quantum Machine Learning - Differential Equation Solving
import perceval as pcvl
import numpy as np
from math import comb
from scipy . optimize import minimize
import time
import matplotlib . pyplot as plt
import matplotlib as mpl
import tqdm as tqdm
nphotons = 4
# Differential equation parameters
lambd = 8
kappa = 0 . 1
def F ( u_prime , u , x ) :
# DE , works with numpy arrays
return u_prime + lambd * u * ( kappa + np . tan ( lambd * x ) )
# Boundary condition ( f ( x_0 ) = f_0 )
x_0 = 0
f_0 = 1
# Modeling parameters
n_grid = 50
# number of grid points of the discretized differential
equation
range_min = 0 # minimum of the interval on which we wish to approximate
our function
range_max = 1 # maximum of the interval on which we wish to approximate
our function
X = np . linspace ( range_min , range_max - range_min , n_grid ) # Optimisation
grid
# Differential equation ’s exact solution - for comparison
Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

49

## PDF page 50

def u ( x ) :
return np . exp ( - kappa * lambd * x ) * np . cos ( lambd * x )
# Parameters of the quantum machine learning procedure
N = nphotons
# Number of photons
m = nphotons
# Number of modes
eta = 5
# weight granted to the initial condition
a = 200
# Approximate boundaries of the interval that the
image of the trial function can
cover
fock_dim = comb ( N + m - 1 , N )
# lambda coefficients for all the possible outputs
lambda_random = 2 * a * np . random . rand ( fock_dim ) - a
# dx serves for the numerical differentiation of f
dx = ( range_max - range_min ) / ( n_grid - 1 )
# Input state with N photons and m modes
input_state = pcvl . BasicState ( [ 1 ] * N + [ 0 ] * ( m - N ) )
" Haar unitary parameters "
# number of parameters used for the two universal interferometers ( 2 * m ** 2
per interferometer )
parameters = np . random . normal ( size = 4 * m ** 2 )
px = pcvl . P ( " px " )
c = pcvl . Unitary ( pcvl . Matrix . random_unitary (m , parameters [ : 2 * m ** 2 ] ) ,
name = " W1 " ) \
// (0 , pcvl . PS ( px ) ) \
// pcvl . Unitary ( pcvl . Matrix . random_unitary (m , parameters [ 2 * m ** 2 : ] )
, name = " W2 " )
simu lator_backend = pcvl . BackendFactory () . get_backend ( " SLOS " )
s1 = si mulator_backend ( pcvl . Matrix . random_unitary ( m ) )
s1 . compile ( input_state )
pcvl . pdisplay ( c )
def computation ( params ) :
global current_loss
global computation_count
" compute the loss function of a given differential equation in order
for it to be optimized "
com putation_count + = 1
f_theta_0 = 0 # boundary condition
coefs = lambda_random # coefficients of the M observable
# initial condition with the two universal interferometers and the
phase shift in the middle
U_1 = pcvl . Matrix . random_unitary (m , params [ : 2 * m ** 2 ] )
U_2 = pcvl . Matrix . random_unitary (m , params [ 2 * m ** 2 : ] )
px = pcvl . P ( " x " )
c = pcvl . Unitary ( U_2 ) // (0 , pcvl . PS ( px ) ) // pcvl . Unitary ( U_1 )
px . set_value ( np . pi * x_0 )
U = c . compute_unitary ( use_symbolic = False )
s1 . U = U
f_theta_0 = np . sum ( np . multiply ( s1 . all_prob ( input_state ) , coefs ) )
# boundary condition given a weight eta
loss = eta * ( f_theta_0 - f_0 ) ** 2 * len ( X )

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

50

## PDF page 51

# Y [ 0 ] is before the domain we are interested in ( used for
differentiation ) , x_0 is at Y [ 1 ]
Y = np . zeros ( n_grid + 2 )
# x_0 is at the beginning of the domain , already calculated
Y [ 1 ] = f_theta_0
px . set_value ( np . pi * ( range_min - dx ) )
s1 . U = c . compute_unitary ( use_symbolic = False )
Y [ 0 ] = np . sum ( np . multiply ( s1 . all_prob ( input_state ) , coefs ) )

for i in range (1 , n_grid ) :
x = X[i]
px . set_value ( np . pi * x )
s1 . U = c . compute_unitary ( use_symbolic = False )
Y [ i + 1 ] = np . sum ( np . multiply ( s1 . all_prob ( input_state ) , coefs ) )
px . set_value ( np . pi * ( range_max + dx ) )
s1 . U = c . compute_unitary ( use_symbolic = False )
Y [ n_grid + 1 ] = np . sum ( np . multiply ( s1 . all_prob ( input_state ) , coefs ) )
# Differentiation
Y_prime = ( Y [ 2 : ] - Y [ : - 2 ] ) / ( 2 * dx )
loss + = np . sum (( F ( Y_prime , Y [ 1 : - 1 ] , X ) ) ** 2 )
current_loss = loss / len ( X )
return current_loss
def callbackF ( parameters ) :
""" callback function called by scipy . optimize . minimize allowing to
monitor progress """
global current_loss
global computation_count
global loss_evolution
global start_time
now = time . time ()
pbar . set_description ( " M = % d Loss : % 0 . 5f # computations : % d elapsed : % 0 .
5f " %
(m , current_loss , computation_count , now start_time ) )
pbar . update ( 1 )
loss_evolution . append (( current_loss , now - start_time ) )
com putation_count = 0
start_time = now
comp utation_count = 0
current_loss = 0
start_time = time . time ()
loss_evolution = [ ]
pbar = tqdm . tqdm ()
res = minimize ( computation , parameters , callback = callbackF , method = ’ BFGS ’ ,
options = { ’ gtol ’: 1E - 2 } )
print ( " Unitary parameters " , res . x )
def plot_solution (m , N , X , optim_params , lambda_random ) :
Y = []
U_1 = pcvl . Matrix . random_unitary (m , optim_params [ : 2 * m ** 2 ] )
U_2 = pcvl . Matrix . random_unitary (m , optim_params [ 2 * m ** 2 : ] )

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

51

## PDF page 52

px = pcvl . P ( " x " )
c = pcvl . Unitary ( U_2 ) // (0 , pcvl . PS ( px ) ) // pcvl . Unitary ( U_1 )
for x in X :
px . set_value ( np . pi * x )
U = c . compute_unitary ( use_symbolic = False )
s1 . U = U
f_theta = np . sum ( np . multiply ( s1 . all_prob ( input_state ) ,
lambda_random ) )
Y . append ( f_theta )
exact = u ( X )
plt . plot (X , Y , label = " Approximation with { } photons " . format ( N ) )
X = np . linspace ( range_min , range_max , 200 )
# Change the plot size
default_figsize = mpl . rcParamsDefault [ ’ figure . figsize ’]
mpl . rcParams [ ’ figure . figsize ’] = [ 2 * value for value in default_figsize ]
plot_solution (m , N , X , res .x , lambda_random )
plt . plot (X , u ( X ) , ’r ’ , label = ’ Analytical solution ’)
plt . legend ()
plt . show ()
plt . plot ( [ v [ 0 ] for v in loss_evolution ] )
plt . yscale ( " log " )
plt . xlabel ( " Number of epochs " )
plt . ylabel ( " Loss function value " )

Code 12: Example code - 4.6 Quantum Machine Learning

Accepted in Quantum 2023-02-07, click title to verify. Published under CC-BY 4.0.

52
