Source: https://doi.org/10.21203/rs.3.rs-7562653/v1
PDF sha256: 50081a31b61da5dd00c3e398b8d281e0184a480897fcaa92dc6926600e2d46e8
License: CC-BY-4.0

# Transcription of alexopoulou_markopoulos_2025_heat_transfer_hydrodynamic_electromagnetic_simulation_laser_driven_acceleration.pdf

Transcription of `alexopoulou_markopoulos_2025_heat_transfer_hydrodynamic_electromagnetic_simulation_laser_driven_acceleration.pdf` in this directory, 27 pages; each `## PDF page` heading marks a page of the PDF.

Method: no page was sent to OCR; pages 1-27 from the PDF's own text layer (pdftotext version 26.12.0 with the TeX glyph-name table sha256 964f0780f6b9, one page at a time). No page was compared against its rendered image; OCR errors remain where a scan is unclear, so the PDF is the authority for every quotation.

## PDF page 1

Highly-accurate, fully-coupled heat transferhydrodynamic-electromagnetic simulation for
modeling and optimizing laser-driven particle
acceleration for laboratory astrophysics
Vasiliki Alexopoulou

National Technical University of Athens https://orcid.org/0000-0003-4068-9810
Angelos Markopoulos
National Technical University of Athens

Article
Keywords:
Posted Date: October 1st, 2025
DOI: https://doi.org/10.21203/rs.3.rs-7562653/v1
License:   This work is licensed under a Creative Commons Attribution 4.0 International License.
Read Full License
Additional Declarations: There is NO Competing Interest.

## PDF page 2

1
2
3

Highly-accurate, fully-coupled heat transfer-hydrodynamicelectromagnetic simulation for modeling and optimizing laser-driven
particle acceleration for laboratory astrophysics

4

Vasiliki E. Alexopoulou1, *, Angelos P. Markopoulos1

5
6

Laboratory of Manufacturing Technology, School of Mechanical Engineering, Na onal
Technical University of Athens, Heroon Polytechniou 9, 15780 Athens, Greece
1

Corresponding author: valexopoulou@mail.ntua.gr (V.E. Alexopoulou)

7

*

8

Abstract

9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27

Extreme astrophysical environments – such as those near black holes and neutron stars
– are governed by intense electromagnetic fields and relativistic plasmas. Reproducing
these conditions in laboratory is now possible by using high-energy-density lasers.
However, the lack of accurate, comprehensive models limits our ability to understand,
control and optimize these complex processes. To address this, here we present a unified
simulation framework that self-consistently couples heat transfer, hydrodynamic and
electromagnetic field dynamics, capturing all key physical mechanisms involved in
laser-driven particle acceleration via Target Normal Sheath Acceleration (TNSA) and
nonlinear Breit–Wheeler (NBW) processes. The model is experimentally validated,
achieving predictive accuracy exceeding 95% across multiple benchmark laser
facilities. A model-based sensitivity analysis identifies preplasma as the dominant
factor influencing particle acceleration, guiding the development of a dual-laser
controlled preplasma optimization strategy. To support the experimental
implementation of this strategy, the model yields scaling laws that correlate laser
parameters to preplasma characteristics. Controlled preplasma conditions are shown to
enhance number of positrons by up to four orders of magnitude in TNSA regimes and
reduce NBW thresholds to levels accessible with current petawatt lasers, thereby
enabling the exploration of relativistic plasma physics relevant to astrophysical
environments in the laboratory.

28

Introduction

29
30
31
32
33
34
35

Some of the most extreme and energetic phenomena in the universe – such as black
holes1, gamma-ray bursts2, pulsar wind nebulae3, active galactic nuclei4 and magnetar
environments5 – are governed by intense electromagnetic fields, relativistic particle
flows and radiation-dominated plasmas. These astrophysical systems give rise to
complex particle acceleration mechanisms and matter–antimatter pair production.
However, the inaccessibility6–8 and observational limitations9 of such environments
make direct experimental study impossible.

36
37
38
39
40
41
42
43
44
45

In recent years, high-power laser systems have opened a new window into the study of
relativistic astrophysical plasmas under controlled laboratory conditions10. In
particular, laser-driven particle accelerators offer the potential to recreate key elements
of these phenomena – such as high-energy particle beams, shock-accelerated plasmas
and pair production – on Earth11. Among the many mechanisms of laser-driven
acceleration, two stand out as especially relevant for laboratory astrophysics: Target
Normal Sheath Acceleration12 (TNSA), which is widely used in current experiments for
ion and positron acceleration and the nonlinear Breit-Wheeler12 (NBW)-based
electron–positron pair production mechanism, which is expected to become accessible
with the next generation petawatt (PW) lasers.

## PDF page 3

46
47
48
49
50
51
52
53
54
55
56
57
58
59
60
61
62
63
64
65
66
67

Nevertheless, both mechanisms still face major modeling challenges. TNSA, though
widely studied, remains poorly understood, as evidenced by persistent discrepancies
between simulations and experiments. Chen et al.13 compared an analytical and an
EGS-based model to TITAN laser experimental data and found highly inconsistent
accuracy across foil thicknesses: the EGS model’s accuracy ranged from 31% at 1 mm
to 92% at 2 mm, then dropped to 78% at 3 mm; the analytical model ranged from 81%
at 1 mm, peaked at 100% for 1.5 mm, but fell sharply to just 16% at 3 mm. Both also
showed large errors (up to 67%) in predicting peak positron energy. These low
accuracies and inconsistencies stem from the models’ omission of key physical
mechanisms, such as preplasma effect, radiation yield and sheath field acceleration,
which play a crucial role in positron generation and acceleration. The EGS model also
neglects Trident pair production, further reducing its accuracy. Similarly, the GEANT4based model, developed by Liang et al.14, compared to experiments from the TPW laser
showed low accuracy – only 9% at 0.35 mm foil thickness, 100% at 2 mm and
fluctuating between 84 – 92% at thicker foils – due to the neglect of electron attenuation
and the use of oversimplified, empirical and inaccurate preplasma assumptions as initial
conditions to the model. As for the NBW mechanism, it remains experimentally
unobserved because current PW lasers are not yet capable of reaching the required
conditions. Existing NBW models15,16 are entirely theoretical, unvalidated even at the
current high-energy-density (HED) laser regimes, and rely on idealized initial
conditions unrelated to current or near-future laser systems. Thus, they are inadequate
for unveiling NBW physics or guiding PW laser development.

68
69
70
71
72
73
74
75
76
77
78
79
80
81
82
83
84
85
86
87
88
89
90
91

To overcome the limitations of existing models, here we introduce two major novelties:
first, the unification of heat transfer, hydrodynamic and electromagnetic field dynamics
into a single, self-consistent simulation framework; and second, the incorporation of all
key physical mechanisms – namely preplasma effect, radiation yield, electron
attenuation and change of direction, reflux, Bethe-Heitler and Trident pair production
and sheath field acceleration – within the electromagnetic model. This approach enables
each physical process to be treated using its appropriate governing equations while
ensuring that all models are coupled through accurate, self-consistent initial conditions
derived from one another. As a result, our simulation framework achieves excellent
agreement with experimental data, with predictive accuracy exceeding 95% across
multiple benchmark HED laser facilities. Then, by building on this validated
foundation, we propose a practical methodology for optimizing the TNSA mechanism
through controlled preplasma generation, in which a moderate-energy-density (MED)
laser shapes the preplasma before the arrival of the high-intensity laser. This control
enhances positron yield by up to four orders of magnitude compared to uncontrolled
setups. To leverage the practical implementation of this methodology, we derive scaling
laws that directly correlate laser parameters to preplasma conditions, providing a useful
guide for experimental design. Finally, we extend both our validated model and the
controlled preplasma methodology to the PW regime, demonstrating that this approach
can significantly lower the threshold for NBW-based pair production. This
methodological approach – beginning with the development and validation of the
unified model and the controlled preplasma methodology in the HED regime, and then
extending their application to the PW domain – enables more reliable predictions for
next-generation PW lasers and NBW-based pair production.

## PDF page 4

The workflow followed in this paper for developing the simulation framework,
validating it and proposing optimization methodologies is summarized in Fig.1.
MED
prepulse/ pedestal

c

− −
− − −
− +
−
−
+
− −
−
−
− − +
− − − −
− −

− −
− −

HED
main pulse

−

−

−

+ −

−

− −

− +
− −
− − +
− − − −

>

b

−
>

−
>

>

a

>

92
93

−
>

+
+
+
+
+
+
+

+

−

+

−
−

+
+
+

−
−

d
d1

11

Laser
parameters

Heat transfer
model

Electron & lattice
temperature

d3

d2
Hydrodynamic
model

Preplasma scale length,
temperature, ionization state

Electromagnetic
model

11

Ion, positron, electron
beams

Unified
model

e
Validation
with experimental data form TITAN, TPW, OMEGA EP, ORION

f
f1

f4

f2

Controlled preplasma application
in the current HED lasers
Controlled preplasma methodology
development

Sensitivity analysis

f5
Controlled preplasma application
in the next-generation of PW
lasers

f3
Preplasma scaling laws
development

Optimization

94
95
96
97
98
99
100
101
102
103
104
105
106
107
108
109
110
111
112
113
114

Fig.1 | Workflow of the unified simulation and optimization framework for laser-driven particle
acceleration. This figure illustrates the integrated approach developed to model and optimize lasermatter interactions relevant to laboratory astrophysics. The process begins with (a) the irradiation and
thermalization of a metallic target by a MED prepulse of pedestal, followed by (b) the explosive ablation
and ionization of the material, which leads to preplasma formation and expansion and (c) the
development of electron, positron and ion beams that emerge the rear side of the target. These stages are
captured by a fully coupled (d) simulation framework that combines three core models: (d1) a heat
transfer model that estimates electron and lattice temperatures, (d2) a hydrodynamic model that
calculates preplasma temperatures, scale lengths and ionization states and (d3) an electromagnetic model
that includes all critical mechanisms – such as superponderomotive effect, electron scattering, pair
production, electron reflux and sheath field acceleration – to simulate the full particle acceleration
process. The model takes laser parameters as input and outputs detailed ion, electron and positron beam
characteristics. The predictive capability of the unified model is validated (e) against experimental data
from four major laser facilities: TITAN, TPW, OMEGA EP and ORION. After validation, the model is
used as a tool for optimization (f), according the following methodology. First, a sensitivity analysis (f1)
identifies preplasma as the dominant factor affecting number of positrons. This insight leads to the
development of a controlled preplasma methodology (f2) using a dual-laser configuration. To support
the practical implementation of this methodology, useful scaling laws (f3) are also developed. Applied
to current HED laser systems, this strategy enhances positron yield by up to four orders of magnitude
(f4). When extended to next-generation PW lasers (f5), it reduces the threshold for NBW pair production,
enabling more accessible experimental realization of extreme astrophysical phenomena.

115

Results

116

Background on the physical mechanism of TNSA

## PDF page 5

117
118
119
120
121

TNSA is a prominent mechanism for laser-driven particle acceleration, particularly
effective when a HED laser irradiates a high-Z (high atomic number) metallic foil. The
process unfolds in three distinct phases - phase 1: thermalization and ablation induced
by laser prepulses and pedestals, phase 2: formation and expansion of preplasma and
phase 3: arrival of the main pulse and particle acceleration.

122

Phase 1: thermalization and ablation induced by laser prepulses and pedestals

123
124
125
126
127
128
129
130
131

When a HED, ultrashort laser irradiates a high-Z, millimeter-thick metallic foil, the
interaction begins with the arrival of laser prepulses or pedestals. These preliminary
pulses are of moderate-energy-density and they are sufficient to heat the metallic
surface and initiate ablation (Fig.1a). Due to the short and ultrashort duration of the
prepulses and pedestals, thermal equilibrium between the electrons and the lattice is not
achieved. Instead, a two-temperature regime develops, in which electrons and lattice
ions are described by separate temperatures. The resulting non-equilibrium heat transfer
leads to material ablation through, also, non-equilibrium mechanisms such as
spallation, explosive boiling and fragmentation17.

132

Phase 2: formation and expansion of preplasma

133
134
135
136
137
138
139
140
141
142
143

All three ablation mechanisms share a common characteristic: they are explosive in
nature. The rapid pressure build-up at the surface initiates a shock wave, which is
followed by a rarefaction wave that drives material ejection. The energy delivered by
the prepulses and pedestals is, though, enough not only to ablates the surface but also
to ionize the ejected material, generating a preplasma. In this preplasma, electrons
absorb energy from the laser, gain kinetic energy and escape the target region. This
creates an electric field between the departing hot electrons and the residual positive
ions. However, the field produced by MED prepulses and pedestals is weak and quickly
collapses as some hot electrons return and ions redistribute (ambipolar diffusion). The
result is a quasi-neutral preplasma – cold and overdense near the surface, and hot and
underdense further away – commonly referred to as coronal plasma18 (Fig.1b).

144

Phase 3: arrival of the main pulse and particle acceleration

145
146
147
148
149
150
151
152

Following a temporal delay Δt, the main laser pulse – characterized by high energy
density – arrives and interacts with the preformed coronal preplasma. This pulse exerts
a strong ponderomotive force on the electrons, propelling them into the target with
relativistic velocities. As these electrons traverse the target, they undergo scattering
with atomic nuclei, so they change direction and attenuate (lose kinetic energy). Some
of the lost energy of electrons is converted into Bremsstrahlung photons. In some cases,
these photons interact with nuclei to produce electron–positron pairs via the Bethe–
Heitler pair production process19.

153
154
155
156
157
158
159
160
161
162

When the relativistic electrons reach the rear surface of the target, they exit into
vacuum, leaving behind their associated positive ions. This charge separation
establishes a robust quasi-static electric field known as target normal sheath field.
Within this sheath, positively charged particles – such as ions and positrons – are
accelerated outwards, while negatively charged electrons are decelerated. Some
electrons, possessing sufficiently high initial kinetic energies, escape the sheath field,
but most return back into the target. These electrons become trapped between the sheath
field at the rear surface and the inflow of newly generated relativistic electrons created
by the laser, resulting in a recirculating electron population within the foil, which is
called electron reflux20 (Fig.1c).

## PDF page 6

163
164
165
166

Through this multistage process, intense beams of accelerated ions and positrons can
be produced. These beams are of great interest for laboratory-based studies of
astrophysical phenomena, enabling the investigation of processes that occur in extreme
environments such as black holes, supernovae and gamma-ray bursts.

167

Built-up of the simulation framework

168
169
170
171
172
173

Each phase of the TNSA mechanism, described above, is governed by different physics.
Phase 1, which includes the thermalization and ablation induced by laser prepulses and
pedestals, is governed by heat transfer. Phase 2, which involves the formation and
expansion of preplasma, is governed by hydrodynamics. Phase 3, which includes the
particle acceleration due to the arrival of the main pulse, is governed by
electromagnetism.

174
175
176
177
178

Thus, in order to accurately simulate with this simulation framework, the full
mechanism of laser-driven particle acceleration, three models have been developed – a
heat transfer model (Fig.1d1), a hydrodynamic model (Fig.1d2) and an electromagnetic
model (Fig.1d3), which are then unified into one undivided highly accurate model
(Fig.1d).

179

Heat transfer model

180
181
182
183
184
185
186
187

In order to simulate the thermalization and ablation induced by laser prepulses and
pedestals, which are of moderate-energy-density, a heat transfer model has been
developed. As in this case thermalization occurs under non-equilibrium conditions
between the electron and the lattice system, heat transfer is based on a two-temperature
model that considers two different Fourier equations (one for estimating electron
temperature and one for estimating lattice temperature). These two equations are then
coupled together by an electron-lattice coupling factor G that shows how much energy
is transferred from the electron to the lattice system21:

188
189
190
191

C ∂T ⁄∂t = − ∇( − ke ∇Te ) − G(Te − Ti ) + Slaser
}
{ e e
Ci ∂Ti ⁄∂t = − ∇( − ki ∇Ti ) + G(Te − Ti )

(1)

where Te and Ti are the electron and lattice temperatures, Ce and Ci are the electron and
lattice heat capacities, ke and ki are the electron and lattice thermal conductivities and
Slaser is the laser source.

192

Hydrodynamic model

193
194
195

In order to estimate material properties behind the shock wave, induced during phase 2
(formation and expansion of preplasma), hydrodynamic equations of mass, momentum
and energy conservation are solved18:

196

∂ρ
∂t

197
198

∂(ρu)
∂t

200
201

(2)

+ ∇∙(ρuu) + ∇∙P = ρF

ρu2
+ ρeinternal )
2

∂(

199

+ ∇∙(ρu) = 0

∂t

ρu2

+ ∇∙ [( 2 + ρeinternal + p) u] = ρF∙u

(3)
(4)

where ρ is the material’s density, einternal is the internal energy of the material, u is the
particle velocity, P is the pressure and F symbolizes external forces.

## PDF page 7

202
203
204

To solve the system of eq.(2)-(4), an equation of states is required. Here, such an
equation of states is interpolated from SESAME database22 (for Au, #2700) from Los
Alamos National Laboratory.

205
206
207
208

When the rarefaction wave initiates, plasma initially expands according to an isentropic
curve. However, later ambipolar diffusion becomes governing. The evolution of the
coronal plasma density (n) due to ambipolar diffusion is governed by the nonlinear
diffusion equation20:

209

∂n
∂t

= ∇∙(D(n,Te )∇n)

(5)

210
211
212
213
214

where the ambipolar diffusion coefficient D reflects the coupled electron-ion transport.
To gain analytical insight, we employ a self-similar solution of the form n(x,t) =
n0f(x∙cs−1∙t−1), where cs is the ion sound speed. This reduces the partial differential
equation to an ordinary differential equation and enables scaling analysis of the plasma
expansion dynamics.

215

Electromagnetic model

216
217
218
219
220
221
222
223
224
225
226

For modeling particle acceleration that follows after the arrival of the main pulse (3rd
phase), in this simulation we have introduced all the major phenomena that take place
both inside the material target and at its rear side. These phenomena are preplasma
superponderomotive effect, electron scattering (change of electrons’ direction and
electron attenuation), radiation yield (shows the ratio of the total electron energy that is
converted to Bremsstrahlung photon energy), Bethe-Heitler (γ + Z → e− + e+ + Z) and
Trident (e− + Z → e− + e+ + e− + Z) pair production, electron reflux and sheath field
acceleration. In contrast to existing models in literature13,14, which do not consider
many of the above major phenomena and achieve lower accuracies, here the inclusion
of all those major phenomena in the model is foundational for achieving the very high
accuracy of above 95%.

227
228
229
230
231

Especially for simulating acceleration in the sheath field, the following mathematical
description is followed. The formation of the sheath electric field at the plasma-vacuum
boundary is governed fundamentally by Maxwell’s equations and charge conservation.
In the electrostatic regime relevant to the laser-irradiated plasma edge, the field satisfies
Gauss’s law20:

232

∂Efield
∂x

=

echarge
ε0

(ne − ni )

(6)

=0

(7)

233
234
235

where Efield is the electric field, echarge is the elementary charge, ε0 is the vacuum
permittivity and ne and ni are the electron and ion number densities. The evolution of
these densities is constrained by charge conservation:

236

∂ρelectric
∂t

+

∂J

∂x

237

where ρdensity is the electric charge density and J is the electric current density.

238

Then, the resulting electric field accelerates ions according to the momentum equation:

239

mi =

240
241
242
243

dvi
dt

= echarge Efield

(8)

where mi is the ion mass and vi is the ion velocity.
These coupled equations describe how the displacement of fast electrons into vacuum
leads to a charge separation, resulting in the buildup of a quasi-static sheath field that
governs ion and positron acceleration.

## PDF page 8

244

Unification of heat transfer model, hydrodynamic model and electromagnetic model

245
246
247
248
249
250

Although each of the aforementioned individual models can be executed independently,
the primary advantage of this simulation framework lies in the unified implementation
of all three models – heat transfer, hydrodynamic and electromagnetic – which are
solved in succession and in mutual dependence. This integrated approach significantly
enhances the overall predictive accuracy of the simulation, as each model provides
physically consistent and dynamically informed initial conditions to the next.

251
252
253
254
255
256
257
258
259

Specifically, the simulation (Fig.1d) begins with the solution of the heat transfer model,
which yields precise estimates of the electron and lattice temperatures under nonequilibrium conditions. These temperature profiles are then used as inputs to the
hydrodynamic model, which accurately characterizes the preplasma – predicting both
the hot and cold electron temperature distributions, scale lengths and ionization states.
Subsequently, the electromagnetic model is supplied with these well-resolved
preplasma parameters, allowing for high-fidelity predictions of the properties of the
accelerated ion, positron and electron beams, including their energy spectra and particle
yields.

260
261
262
263
264
265
266

In contrast to conventional single-physics models found in the literature13,14 – which
often rely on empirical or assumed initial conditions, thereby compromising predictive
reliability – this approach, solved with physics only (without the need of any empirical
initial conditions), captures the full chain of physical processes governing laser-driven
particle acceleration. Each model operates on rigorously derived inputs from the
preceding stage, ensuring a physically consistent and highly accurate simulation of the
entire interaction.

267

Validation

268
269
270
271
272
273
274
275

To demonstrate the predictive capability of our model over a broad spectrum of laser
systems and parameters, we validate (Fig.1e) it using experimental data obtained from
four independent HED laser facilities: TITAN13,23 (Jupiter Laser Facility, Lawrence
Livermore National Laboratory), TPW14 (Texas Petawatt Laser Facility, University of
Texas at Austin), OMEGA EP24–27 (Laboratory for Laser Energetics, University of
Rochester), and ORION24,28 (Atomic Weapons Establishment – AWE, UK Ministry of
Defense). These facilities span a broad range of laser parameters (see Methods),
enabling robust and diverse validation.

276
277
278
279
280
281
282
283
284
285
286
287
288
289

Our model (3rd column in Fig.2a,b and red circles in Fig.2c-e) successfully reproduces
experimental results (2nd column in Fig.2a,b and black lines in Fig.2c-e) for key
observables, including preplasma scale length (Fig.2a), relativistic electron temperature
(Fig.1b), peak positron energy at the spectrometer (Fig.1c) and positron yield (Fig. 2d,e)
for various foil thicknesses. Across all comparisons, our model consistently achieves
accuracy above 95%, significantly outperforming existing models in the literature, such
as an EGS-based model13 (Fig.2d, blue diamonds), an analytic model13 (Fig.2d, grey
line) and a GEANT4-based model14 (Fig.2e, blue diamonds). These earlier models
neglect important mechanisms – such as preplasma expansion, radiation yield, electron
attenuation and sheath acceleration – resulting in errors as high as 91% in some cases.
These discrepancies are particularly pronounced at lower foil thicknesses (below ~1
mm), where preplasma and radiation yield effects dominate, and at higher thicknesses
(above ~3 mm), where electron attenuation and sheath dynamics become increasingly
critical to the particle acceleration process.

## PDF page 9

a

Experiments

Our model

TITAN-0.7 ps

5−15 μm

14.8 μm

OMEGA EP

1.3 μm
(cold preplasma)
10 μm
(hot preplasma)

1.35 μm
(cold preplasma)
9.8 μm
(hot preplasma)

d

25
20
15
10

4

Foil thickness (mm)

5

6

11−14 MeV

13.5 MeV

TITAN-2 ps

6.2 MeV

6 MeV

TPW

10−16 MeV

14.1 MeV

e

4

0
3

TITAN-0.7 ps

6

2

2

Our model

8

0
1

Experiments

TITAN-0.7 ps

10

5
0

Peak relativistic electron temperatures

Positron yield (%)

a
TPW

30

Positron yield (%)

Peak positron energy (MeV)

c

b

Preplasma scale lengths

TPW

20
16
12
8
4
0

0.5

1

1.5

2

2.5

3

3.5

Foil thickness (mm)

0

1

2

3

4

5

6

Foil thickness (mm)

290
291
292
293
294
295
296
297
298
299
300
301
302
303
304
305

Fig.2 | Validation of our model against experimental data and comparison with existing models
across multiple laser systems. In this figure, we validate our model regarding preplasma scale length
(a) against experiments carried out in TITAN (operating with 0.7 ps pulse duration) and OMEGA EP,
regarding peak relativistic electron temperatures (b) against experiments in TITAN (operating with both
0.7 and 2 ps pulse durations) and TPW, regarding peak positron energy for various foil thicknesses
against experiments (black lines in c) in TPW and regarding positron yield for various foil thicknesses
against experiments (black lines in d, e) in TITAN (d) and TPW (e). Especially, regarding positron yield,
we also compare our model (red circles) with existing literature models, such as an EGS model (blue
diamonds in d), an analytical model (grey line in d) and a GEANT4 model (blue diamonds in e). Across
all validations, our model’s accuracy exceeds 95%. This highlights the effectiveness of integrating heat
transfer, hydrodynamic and electromagnetic physics into a unified, fully coupled simulation framework.
By ensuring that each module dynamically informs the others and by incorporating all key mechanisms
within the electromagnetic model, our approach addresses the major limitations of previous simulation
methodologies (EGS, analytical model, GEANT4) that present significant errors (even up to 91%)
especially for low (≲1 mm) or very high (≳3 mm) foil thicknesses, as they omit critical physical effect
of incorporate empirical inputs.

306
307
308
309
310
311
312
313
314
315
316

The excellent agreement between our model and experimental data demonstrates that
unifying the three physical models (heat transfer, hydrodynamic, and electromagnetic)
into a single, fully coupled simulation framework, where each model feeds its outputs
into the others, and incorporating all major phenomena within the electromagnetic
module, allows us to overcome the limitations of existing simulation approaches. This
unified treatment not only delivers unprecedented accuracy, but also offers deep insight
into the underlying mechanisms, enabling the use of the model to develop reliable
optimization strategies for enhancing the quality of the produced particle beams.
Building on this foundation, the next sections of this paper present the development of
an optimization strategy that leverages the predictive power of our model to enhance
the number of produced positrons.

317

Development of a model-based optimization strategy

318
319
320
321
322
323

To design an effective optimization strategy (Fig.1f) for laser-driven particle
acceleration, we follow a three-step methodology based on our unified simulation
model. First, we conduct a model-driven sensitivity analysis (Fig.1f1) to identify which
of the incorporated physical mechanisms most strongly influence the acceleration
process. This step enables us to determine which phenomena are the most impactful,
and thus the most meaningful, to manipulate for performance enhancement.

324
325

Second, based on the sensitivity analysis results, we propose a practical method for
controlling the dominant phenomenon (Fig.1f2). To support this control, we develop

## PDF page 10

326
327
328
329
330

four predictive scaling laws (Fig.1f3) that directly relate the behavior of the
phenomenon to the laser’s initial parameters. These laws provide high practical value:
they enable rapid and accurate estimation and control of the phenomenon and allow its
incorporation into future models without requiring full re-solution of the heat transfer
and hydrodynamic equations.

331
332
333
334

Third, we apply the proposed optimization strategy first to the current generation of
HED laser systems (Fig.1f4) and then to the next-generation of PW-class lasers
(Fig.1f5). This allows us to assess its potential to support current and future laser system
development and to quantify expected improvements in particle beam quality.

335

Sensitivity analysis

336
337
338
339
340
341
342
343

To evaluate the relative importance of each physical mechanism in laser-driven particle
acceleration, we conduct a targeted sensitivity analysis using our unified simulation
model. Specifically, we compare the results of the full model with those obtained when
individual phenomena are selectively excluded. This approach quantifies the impact of
each mechanism on key observables such as number of produced electrons and
positrons, positron energy and electron temperature (Fig.3a). The analysis ranks the
mechanisms, from least to most impactful, as follows: radiation yield, electron
attenuation, sheath field, reflux and preplasma effect (Fig.3b).

344
345
346
347
348
349
350

Although radiation yield and electron attenuation are the least influential mechanisms,
omitting them from the simulation still introduces non-negligible errors – ranging from
9% to 40% − indicating that all mechanisms must be included for accurate modeling.
However, from an optimization standpoint, manipulating these two phenomena offers
limited benefit: changes in particle number and energy are relatively modest, with
increases averaging a factor of 3 times for radiation yield and 5 times for electron
attenuation.

351
352
353
354

The sheath field has a more pronounced effect on the energy of the accelerated positrons
but does not significantly scale up their number. Therefore, while controlling the sheath
field may be beneficial in specific use cases, it is not an efficient strategy for increasing
overall positron yield.

355
356
357
358
359
360

Reflux, on the other hand, plays a central role in positron number. Reducing electron
reflux can enhance the number of effective positrons by up to 10³. However, achieving
this typically requires a reduction in the sheath field strength, which in turn decreases
positron energy – ultimately limiting the effectiveness of the process in producing highenergy particle beams. Thus, although impactful, reflux control presents a trade-off
between quantity and energy.

361
362
363
364
365
366
367

Finally, the preplasma effect emerges as the most critical phenomenon. Controlling
preplasma conditions leads to substantial improvements across all performance metrics:
positron number increases up to 1.3∙10⁴ times, positron energy up to 5.32 times and
relativistic electron temperature up to 3.57 times (Fig.3a). These results highlight the
critical role of preplasma dynamics in the acceleration process and motivate the
development of a dedicated optimization strategy, which is presented in the following
section.

368
369
370

## PDF page 11

a

Sensitivity analysis

TITAN

OMEGA EP

ORION

2 ps

550 J

850 J

1000 J

1250 J

1450 J

100 J

200 J

300 J

400 J

500 J

Te

3.57
U

2.82
U

1.00

3.10
U

3.17
U

3.20
U

3.25
U

3.28
U

2.99
U

3.03
U

3.05
U

3.08
U

3.09
U

Ne

3.49
O

2.85
O

1.00

3.13
O

3.14
O

3.16
O

3.18
O

3.20
O

2.91
O

2.95
O

2.99
O

3.04
O

3.07
O

Np

13,000
U
TPP

3,000
U
TPP

1.00

5,300
U
TPP

6,000
U
TPP

6,400
U
TPP

6,800
U
TPP

7,100
U
TPP

1,400
U

180
U

81.0
U

65.1
U

64.0
U

Ep

2.88
U
TPP

3.16
U
TPP

1.00

2.77
U
TPP

3.58
U
TPP

3.89
U
TPP

4.26
U
TPP

4.45
U
TPP

3.35
U

3.83
U

4.40
U

4.97
U

5.32
U

Radiation
yield
effect

Np

2.39
O

16.40
O

2.29
O

12.08
O

5.80
O

4.75
O

3.72
O

3.44
O

2.34
O

1.77
O

1.61
O

1.50
O

1.45
O

Ep

1.29
O

1.40
O

1.29
O

1.23
O

1.15
O

1.13
O

1.10
O

1.09
O

1.30
O

1.23
O

1.18
O

1.14
O

1.12
O

Electron
attenuation
effect

Te

1.91
O

2.27
O

1.90
O

2.22
O

2.10
O

2.05
O

2.00
O

1.96
O

1.90
O

1.78
O

1.72
O

1.67
O

1.64
O

Ne

6.75
O

5.72
O

18.82
O

5.15
O

5.67
O

7.16
O

6.25
O

7.72
O

8.66
O

9.70
O

9.64
O

9.93
O

10.68
O

Reflux
effect

Np, Ne

250
O

26.3
O

1,000
O

26.3
O

59.4
O

110
O

210
O

240
O

350
O

1,000
O

1,000
O

1,000
O

1,000
O

Ep

5.23
U

6.67
U

5.06
U

10.6
U

13.6
U

14.9
U

16.9
U

17.8
U

5.00
U

5.22
U

5.82
U

6.59
U

7.19
U

Preplasma effect

0.7 ps

Sheath
field
effect

TPW

b
radiation yield | electron attenuation | sheath field | reflux | preplasma

371
372
373
374
375
376
377
378
379
380
381
382
383
384
385
386
387
388
389
390

Fig.3 | Sensitivity analysis. To assess the relative importance of each physical mechanism, we perform
a sensitivity analysis by systematically excluding individual phenomena from our full model and
comparing the resulting deviations. Panel (a) presents the resulting overestimations (“O”) or
underestimations (“U”) in the number of electrons (N e) and positrons (Np), as well as in their
corresponding energies (Te, Ep), when specific mechanisms – preplasma, radiation yield, electron
attenuation, reflux, and sheath field – are omitted. We then compute the average impact of each exclusion
across all variables and rank the mechanisms from least to most influential: radiation yield, electron
attenuation, sheath field, reflux, and preplasma (b). Even the least impactful mechanisms, such as
radiation yield and electron attenuation, introduce non-negligible errors – ranging from 9% to 40% –
demonstrating that accurate modeling requires all relevant physics to be included. However, from an
optimization standpoint, targeting the most impactful phenomenon offers the greatest potential for
performance enhancement. Preplasma emerges as the dominant driver of acceleration efficiency:
controlling it yields dramatic improvements in key outputs, with positron number increasing by up to
1.3∙10⁴, positron energy by up to 5.32 times and relativistic electron temperature by up to 3.57 times.
Notably, in the absence of preplasma – as simulated for TITAN and OMEGA EP laser parameters – the
relativistic electron temperatures are insufficient to reach the threshold for BH pair production, limiting
it to the less efficient Trident process (denoted as “TPP” in panel a). These findings highlight the central
role of preplasma in enabling efficient particle acceleration and motivate us to develop an optimization
strategy dedicated to the control of preplasma.

391

Controlled preplasma optimization methodology

392
393
394
395

In this section, we demonstrate how the predictive capabilities of our unified simulation
model can be employed to optimize laser-driven positron production. Specifically, we
present a methodology based on our model’s key finding that controlled preplasma
formation leads to a substantial enhancement in number of positrons.

396
397

Preplasma typically forms due to the interaction of the target foil with the prepulses or
intensity pedestals that precede the main laser pulse (Fig.1a-c). However, current high-

## PDF page 12

398
399
400
401
402
403

energy laser systems often exhibit shot-to-shot fluctuations in prepulse intensity,
duration and temporal separation from the main pulse, even within the same
experimental setup26. These inconsistencies make it extremely difficult to reliably
control or optimize preplasma characteristics via prepulse manipulation alone.
Moreover, prepulse durations are usually comparable to those of the main pulse,
offering limited tunability.

404
405
406
407
408
409
410
411

To overcome these limitations, we propose a novel and practical approach that allows
full control over the preplasma conditions, including scale length and electron
temperature. The methodology involves the use of two temporally separated,
independently tunable laser systems (Fig.4a). The first laser is a MED laser, operating
in the range of 1012–1015 W/cm2, which is used to pre-condition the target by generating
a controlled preplasma (Fig.4b). By adjusting the irradiance, pulse duration and the
delay between this MED pulse and the subsequent HED pulse, we can precisely tailor
the preplasma properties.

412
413
414
415
416
417

Following the controlled preplasma formation, the main interaction is initiated by a
second HED laser system (Fig.4c) with peak irradiance in the range of 1019–
1022 W/cm2. To ensure that the controlled preplasma is not disrupted by unwanted
prepulses from the HED laser, prepulse suppression techniques should be applied, such
as frequency doubling to utilize the second harmonic, which naturally reduces prepulse
levels.

418
419
420

This methodology enables reproducible and optimized preplasma conditions, offering
a practical pathway to significantly enhance the efficiency of positron generation in
laser-plasma interactions.

421

Extraction of practical scaling laws from the model

422
423
424
425
426
427
428

Precise control of preplasma conditions necessitates a quantitative understanding of
how the parameters of the MED laser influence the resulting preplasma characteristics.
To this end, we employ our unified simulation model to derive practical scaling laws
that directly correlate the laser irradiance, wavelength and – where applicable – the
preplasma expansion time with critical plasma properties, such as cold and hot
preplasma electron temperatures, average ionization state and cold and hot preplasma
scale lengths.

429
430
431
432
433
434
435
436

These scaling laws serve two critical purposes. First, they offer experimentalists a fast
and accurate tool for tailoring preplasma conditions without needing to run complex
heat transfer and hydrodynamic simulations. Second, they provide a reliable method
for setting initial conditions in particle interaction codes such as EGS and GEANT4,
which currently suffer from significant uncertainty in the preplasma-related initial
conditions inserted to them. By incorporating these scaling laws, such codes can bypass
the need for full preplasma modeling and instead start from physically consistent and
experimentally validated conditions.

437
438
439
440
441
442
443
444

To construct these scaling laws, we follow the methodology introduced by Simpson et
al.29, which integrates both experimental and model-based data. Specifically, we fit
curves to a combined dataset comprising experimentally validated points (denoted by
circular markers in Fig.4d-g), derived from laser parameters corresponding to the four
leading lasers – TITAN, TPW, OMEGA EP and ORION – as well as an extended dataset
generated by our model under conditions slightly above and below those specifications
(denoted by triangular markers in Fig.4d-g). This combined approach ensures
comprehensive sampling of the parameter space defined by the effective irradiance-

## PDF page 13

c

Set Δt

− − −

+ −

− −

− +
− −
− − +
−
− −
− −
− −

−
>

nd

−

2 harmonic
HED laser

nd

MED
laser

2 harmonic
HED laser

− − −
− +
−
−
+ − −
−
−
− − +
− − − −
− −

>

−

− −

−
>

>

b

>

a

−
>

+
+ +
+
+
+
+

+ +
+ +
+ +
+

+

+ +

−

−

Controlled preplasma

d

2
൯
Te,cold = 18൫I14,prepulse λμm

f
100

Cold preplasma scale
length (μm)

25
20
15
2

Te,cold = 10൫I14,prepulse λμm ൯

10

2

I14,prepulse λμm ≤ 0.03

5
0.001

0.01
0.1
(1 − R)I14,prepulse λ2μm

e
13
12
11
10
9
8
7
6
5
4
0.0001

1

1/6

,

10

Δt = 3 ns
Δt = 1.5 ns
Δt = 0.85 ns
Δt = 0.5 ns
Δt = 0.2 ns
Δt = 0.1 ns

1

Δt = 0.03 ns

0.1
0.0001

10

Zpreplasma = 10൫I14,prepulse λ2μm ൯

0.1

0.001

g

,

0.01
0.1
2
(1 − R)I14,prepulse λμm

1

2

I14,prepulse λμm > 0.03

Zpreplasma = 8൫I14,prepulse λ2μm ൯

0.04

,

2

I14,prepulse λμm ≤ 0.03

0.001

0.01

0.1

1

100
10

Δt = 0.03 ns

1
0.1
0.0001

10

10

Δt = 3 ns
Δt = 1.5 ns
Δt = 0.85 ns
Δt = 0.5 ns
Δt = 0.2 ns
Δt = 0.1 ns

1000

Hot preplasma scale
length (μm)

Cold preplasma electron
temperature (eV)

,

30

0
0.0001

Ionization state

1/3

2
I14,prepulse λμm > 0.03

35

0.001

2
(1 − R)I14,prepulse λμm

h

0.01
0.1
(1 − R)I14,prepulse λ2μm

1

10

6
OMEGA EP-1450J

0.00

5.19

5.50

TITAN-2ps

0.00

4.69

5.11

TITAN-0.7ps

0.00

4.11

4.46

ORION-100J

0.00

3.29

3.63

ORION-500J

0.00

1.89

2.19

TPW

0.00

1.63

1.92

No preplasma

15 μm controlled
preplasma

30 μm controlled
preplasma

4
3
2

log10(Enhancement factor)

Laser configurations

5

1
0

Preplasma conditions

445
446
447
448
449
450
451
452
453
454
455
456
457
458
459
460
461
462
463

Fig.4 | Implementation of the controlled preplasma methodology for current HED laser systems.
Panels a – c illustrate our proposed approach for optimizing particle acceleration via controlled
preplasma formation using current HED lasers. The method employs two temporally separated and
independently tunable lasers (a): a MED laser to pre-condition the target by generating a well-defined
preplasma (b), followed by a HED laser that accelerates particles at relativistic energies (c). To preserve
preplasma integrity, the HED laser operates at its second harmonic, minimizing the influence of
unwanted prepulses. To support implementation, we derive practical scaling laws (d – g) using our model,
correlating laser parameters – irradiance, wavelength and preplasma expansion time – to key preplasma
properties: cold electron temperature (d), ionization state (e) and scale lengths of both cold (f) and hot
(g) preplasma. Circular and triangular markers denote operation and extrapolated conditions,
respectively, for TITAN-0.7ps/2ps (orange/yellow), TPW (green), OMEGA EP (blue), ORION (brown)
and extrapolated prepulse/pedestal cases (light blue/red). Finally, we assess the method’s effectiveness
across experimental conditions from four major HED lasers. For each, we simulate positron production
under three scenarios: no preplasma, a 15 μm controlled preplasma and a 30 μm controlled preplasma.
Results reveal significant enhancements in positron yield with controlled preplasma, particularly for subPW systems like TITAN and OMEGA EP. In contrast, lasers closer to the PW regime (TPW, ORION)
show modest improvements. This suggests that while controlled preplasma benefits all setups, its greatest
impact occurs in systems where BH mechanism dominates. For PW-class systems, this approach is better
suited if integrated to setups favorable for NBW pair production.

−
−
−

## PDF page 14

464
465

wavelength product (1 − R)·I14·λμm2 and the preplasma expansion time Δt, allowing for
robust and generalizable scaling relationships.

466
467
468
469
470
471
472
473
474

The resulting laws are presented in two forms: analytical expressions [eq.(9)-(11) and
Fig.4d, e] or contour maps (Fig.4f, g). Cold (Fig.4d) and hot preplasma electron
temperature Te,cold and Te,hot and average ionization state Z* (Fig.4e) are determined at
the moment of preplasma formation and remain unaffected by subsequent expansion.
Thus, they are only affected by (1 − R)·I14·λμm2 and not Δt. In contrast, the cold (Fig.4f)
and hot (Fig.4g) preplasma scale lengths describe the spatial extent of plasma expansion
and therefore depend strongly on both (1 − R)·I14·λμm2 and Δt. To reflect this, the scale
length scaling laws are provided as contour maps across Δt values (Fig.4f, g), enabling
accurate estimation for a wide range of experimental timing conditions.
1/6

475

476

10[(1 − R)I14 λ2μm ] , (1 − R)I14 λ2μm ≤ 0.03
Te,cold (eV) = {
1/3
18[(1 − R)I14 λ2μm ] , (1 − R)I14 λ2μm > 0.03
0.04

477

478
479
480
481
482
483
484
485
486
487
488
489

Z* = {

8[(1 − R)I14 λ2μm ]

,

0.1

2
(1 − R)I14 λμm
≤ 0.03

2
10[(1 − R)I14 λμm
] , (1 − R)I14 λ2μm > 0.03

(9)

(10)

where I14 is the laser irradiance in 1014 Wcm−2, λμm is the laser wavelength in μm and R
is the material reflectivity.
Note that the scaling law for the hot preplasma electron temperature Te,hot is not
developed in this paper, as a widely accepted expression already exists in literature. For
completeness, this equation is presented below:
Te,hot (keV) = 1.7[(1 − R)I14 λ2μm ]

2/3

(11)

These scaling laws (analytical expressions or contour maps) allow to estimate
preplasma conditions by simply inputting laser parameters (irradiance, wavelength and
– if applicable – plasma expansion time), either by solving the formulas or by reading
the appropriate values from the iso-Δt contour maps. In the cases of contour maps, if
Δt falls between two iso-lines, intermediate values can be estimated by interpolation
between adjacent iso-Δt curves.

490
491
492
493

In summary, these scaling laws provide an efficient and reliable way to estimate
preplasma properties in both experimental and simulation contexts, enabling improved
preplasma control and more accurate modeling of laser–plasma interactions—without
the need to resolve the full thermal and hydrodynamic evolution.

494

Application of the controlled preplasma methodology to current HED laser systems

495
496
497
498
499

To assess the effectiveness of the proposed controlled preplasma methodology, we
applied our simulation model to a series of representative experimental setups from the
four HED lasers: TITAN, TPW, OMEGA EP and ORION. For each laser, we simulated
the number of positrons produced under three distinct preplasma conditions: (i) no
preplasma, (ii) a 15 μm controlled preplasma and (iii) a 30 μm controlled preplasma.

500
501
502
503

The results (Fig.4h) indicate a dramatic enhancement in positron yield when applying
the controlled preplasma technique, particularly for systems operating below the PW
regime. For instance, in TITAN-0.7ps the number of positrons increases by a factor of
13,000× (or by a factor of 4.11 in log10 scale) with the 15 μm controlled preplasma and

## PDF page 15

504
505
506
507
508
509
510
511
512

by a factor of 28,900× (or by a factor of 4.46 in log10 scale) with the 30 μm controlled
preplasma, compared to the case with no preplasma. For TITAN-2 ps the enhancements
are even more pronounced, as the number of positrons increases by a factor of 48,500×
(or by a factor of 4.69 in log10 scale) with the 15 μm controlled preplasma and by a
factor of 128,000× (or by a factor of 5.11 in log10 scale) with the 30 μm controlled
preplasma, compared to the case with no preplasma. A similar trend is observed for
OMEGA EP. For example, when it operates at 1450 J, the enhancements are 155,000×
(or 5.19 in log10 scale) with the 15 μm controlled preplasma and 314,000× (or 5.50 in
log10 scale) with the 30 μm controlled preplasma.

513
514
515
516
517
518
519
520
521
522
523
524
525
526

Interestingly, systems operating closer to the PW regime demonstrate a more limited
increase in positron numbers. For instance, ORION operating at 100 J, despite being
lower in energy, shows considerable enhancement by a factor of 1,950× (or by a factor
of 3.29 in log10 scale) with the 15 μm controlled preplasma and by a factor of 4,270×
(or by a factor of 3.63 in log10 scale) with the 30 μm controlled preplasma, compared
to the case with no preplasma. However, when ORION operates at 500 J, closer to the
PW regime (~0.5 PW), the improvements are significantly lower. The number of
positrons improves only by a factor of 77× (or by a factor of 1.89 in log10 scale) with
the 15 μm controlled preplasma and by a factor of 155× (or by a factor of 2.19 in log10
scale) with the 30 μm controlled preplasma. A similar observation holds for TPW,
which also has a power of 0.5 PW. In TPW, the enhancement is only by a factor of
42.3× (or by a factor of 1.63 in log10 scale) with the 15 μm controlled preplasma and by
a factor of 83.3× (or by a factor of 1.92 in log10 scale) with the 30 μm controlled
preplasma.

527
528
529
530
531
532
533
534
535
536
537
538
539

These results reveal that although PW-class lasers deliver substantially more energy
and generate higher-energy photons, this increase does not lead to a proportional rise in
positron production via the Bethe–Heitler mechanism. This limitation stems from the
flattening of the Bethe-Heitler cross-section curve at high photon energies30, indicating
a saturation of the process. In contrast, PW-class lasers are more suitable for exploiting
alternative mechanisms, such as nonlinear Breit-Wheeler (NBW) pair production, in
which positrons emerge solely through photon–photon interactions. Therefore, from an
optimization perspective, continuing to use and optimize traditional experimental
setups tailored for BH pair production in the PW regime offers diminishing returns.
Instead, focus should shift toward experimental configurations designed to support
NBW production. In the following section, we employ our model to explore how the
controlled preplasma methodology can be applied to optimize such a NBW-suitable
setup within the PW regime.

540

Extending the controlled preplasma methodology to PW-class lasers

541
542
543
544
545
546

PW-class lasers10,31 are expected to enable access to strong-field quantum
electrodynamic processes, including NBW pair production (γ + nγ → e⁻ + e⁺), which
are not feasible with current sub-PW systems. To make use of these capabilities, we
apply our controlled preplasma methodology to PW-class systems and demonstrate its
impact on reducing the required laser power of the PW pulses for initiating positron
generation via the NBW mechanism.

547
548
549
550
551

One of the most practical experimental setups for NBW is the probe-pulse
configuration15,16, where two “counter-propagating” PW-class pulses are used. A “seed”
pulse interacts with a target to generate high-energy electrons and photons. A second
“probe” pulse then interacts with the photon population, initiating the NBW pair
production (Fig.5a).

## PDF page 16

552
553
554
555
556

We propose modifying this setup by inserting a MED pulse before the seed pulse
(Fig.5b). This additional pulse creates a controlled preplasma in front of the target,
which leads to a higher relativistic electron temperature during the main interaction and
therefore higher photon energies (Fig.5c). This directly reduces the PW-laser power
required for NBW pair production (Fig.5d).
Standard setup

“Probe” PW
laser

“Seed” PW
laser

a

Controlled preplasma setup

− − − −
−

“Seed” PW
laser

MED
laser

“Seed” PW
laser

d

−

− −

+ −

− −

− +
− −
−
−
+
− −− −

Controlled preplasma

557
558
559
560
561
562
563
564
565
566
567

Fig.5 | Implementation of the controlled preplasma methodology for next-generation PW laser
systems. Panel a illustrates the conventional probe-pulse configuration typically used in NBW pair
production experiments. In this scheme, a first “seed” pulse generates high-energy electrons and photons
upon interacting with a target, while a second “probe” pulse interacts with the resulting photon population
to trigger NBW pair production. However, this setup demands laser powers well beyond the reach of
current PW-class systems to initiate or dominate the NBW process. To address this limitation, we propose
a modified approach incorporating a controlled preplasma. Specifically, a MED laser (b) is employed
prior to the main “seed” PW laser pulse to generate a tailored preplasma (c). This controlled preplasma
enhances the relativistic electron temperature during the main interaction, resulting in significantly
higher photon energies (d). As a result, the threshold laser power required for efficient NBW pair
production is substantially reduced, making the process accessible with existing PW laser technology.

568
569
570
571
572
573
574
575
576
577
578
579
580

To quantify this effect, we use our model with the parameters of the 10 PW (2 × 5 PW)
L4f ATON laser from ELI Beamlines (ELI ERIC). At the classical probe-pulse
configuration, which does not involve any preplasma, NBW onset (~50 MeV photon
energy30) requires 4.0 PW, while full NBW dominance (~160 MeV photon energy30)
requires 26.7 PW. At the modified setup, with a 15 μm controlled preplasma, these
thresholds are reduced to 0.7 PW and 3.6 PW, respectively. With a 30 μm preplasma,
the required powers are further reduced to 0.6 PW and 2.4 PW. These power levels are
achievable with current PW laser infrastructure. In contrast, using the standard probepulse setup without a controlled preplasma, the required powers to trigger or dominate
the NBW mechanism far exceed the capabilities of today’s PW-class lasers, making
such experiments currently unfeasible. Therefore, the incorporation of a controlled
preplasma is not only beneficial but essential for enabling NBW pair production within
the existing technological limits.

581

Discussion

582
583
584
585
586

Here we present a comprehensive modeling and optimization framework for laserdriven particle acceleration, focusing on the TNSA and NBW mechanisms. We begin
by addressing the limitations of existing models: in the case of TNSA, current
approaches show inconsistent predictive accuracy and neglect critical physical effects
such as preplasma effect, radiation yield, electron attenuation, Trident pair production

“Probe” PW
laser

− −
− − −
− +
−
−
+ − −
−
−
− − +
− − − −
− −

“Probe” PW
laser

“Probe” PW
laser

Set Δt

“Seed” PW
laser

c

b

## PDF page 17

587
588
589
590
591
592
593
594

and sheath field acceleration; for NBW, available models remain entirely theoretical
and unvalidated, relying on speculative initial conditions disconnected from current or
near-future experimental capabilities. To overcome these limitations, we developed a
unified simulation framework that fully couples heat transfer, hydrodynamic and
electromagnetic field dynamics into a single, self-consistent model. Importantly, our
electromagnetic module incorporates all major physical processes relevant to highenergy-density laser-matter interactions, enabling accurate and realistic modeling of the
full particle acceleration mechanism.

595
596
597
598
599
600
601
602
603
604
605
606
607
608
609
610

This unified model is validated against experimental data from four leading HED laser
facilities – TITAN, TPW, OMEGA EP and ORION – achieving predictive accuracy
above 95%. Building on this foundation, we introduce a new optimization strategy
based on controlled preplasma formation. A sensitivity analysis identifies preplasma as
the dominant factor influencing particle acceleration, prompting the development of a
dual-laser approach: a MED laser shapes the controlled preplasma, followed by a HED
laser that drives the main acceleration. To support experimental implementation, we
derive a set of practical scaling laws that correlate laser parameters to final preplasma
properties, providing a rapid and reliable design tool. We then demonstrate that
controlled preplasma profiles can enhance the number of produced positrons by up to
four orders of magnitude in TNSA-dominated regimes of current HED systems. Finally,
we extend both the validated model and the optimization strategy to the PW regime,
showing that controlled preplasma significantly reduces the threshold for NBW pair
production. This suggests that pre-conditioned targets can enable NBW pair production
using existing PW laser infrastructure, offering a realistic and physically grounded
pathway toward experimental realization of NBW processes.

611
612
613
614
615

These results open new possibilities for replicating and investigating relativistic plasma
phenomena previously thought to occur only in extreme astrophysical environments.
As the field moves toward PW capabilities, this approach offers not just a tool, but a
tested strategy for advancing laboratory astrophysics and illuminating the mechanisms
that drive some of the universe’s most energetic environments.

616

References

617
618

1.

Genzel, R. Nobel lecture: A forty-year journey. Reviews of Modern Physics 94,
020501 (2022).

619
620
621

2.

Chirenti, C., Dichiara, S., Lien, A., Miller, M. C. & Preece, R. Kilohertz
quasiperiodic oscillations in short gamma-ray bursts. Nature 613, 253–256
(2023).

622
623

3.

Xie, F. et al. Vela pulsar wind nebula X-rays are polarized to near the
synchrotron limit. Nature 612, 658–660 (2022).

624
625

4.

Liu, J.-R. et al. Fermi detection of gamma-ray emission from the hot coronae
of radio-quiet active galactic nuclei. Nature Astronomy 9, 1086–1097 (2025).

626
627

5.

Lower, M. E. et al. Linear to circular conversion in the polarized radio
emission of a magnetar. Nature Astronomy 8, 606–616 (2024).

628
629

6.

Hawking, S. W. Particle creation by black holes. Communications in
Mathematical Physics 43, 199–220 (1975).

630
631
632

7.

Gieles, M., Erkal, D., Antonini, F., Balbinot, E. & Peñarrubia, J. A supramassive population of stellar-mass black holes in the globular cluster Palomar
5. Nature Astronomy 5, 957–966 (2021).

## PDF page 18

633
634

8.

Bavera, S. S. et al. The formation of merging black holes with masses beyond
30 M⊙ at solar metallicity. Nature Astronomy 7, 1090–1097 (2023).

635

9.

Serjeant, S. Observational Cosmology. Cambridge University Press (2010).

636
637

10.

Mourou, G. Nobel lecture: Extreme light physics and application. Reviews of
Modern Physics 91, 030501 (2019).

638
639
640

11.

Remington, B. A., Arnett, D., Paul, R., Drake & Takabe, H. Modeling
astrophysical phenomena in the laboratory with intense lasers. Science 284,
1488–1493 (1999).

641
642
643
644

12.

Lobet, M., Davoine, X., D’Humières, E. & Gremillet, L. Generation of highenergy electron-positron pairs in the collision of a laser-accelerated electron
beam with a multipetawatt laser. Physical Review Accelerators and Beams 20,
043401 (2017).

645
646

13.

Chen, H. et al. Relativistic positron creation using ultraintense short pulse
lasers. Physical Review Letters 102, 105001 (2009).

647
648

14.

Liang, E. et al. High e+/e- ratio dense pair creation with 1021 W.cm-2 laser
irradiating solid targets. Scientific Reports 5, 13968 (2015).

649
650

15.

Jirka, M., Klimo, O., Vranic, M., Weber, S. & Korn, G. QED cascade with 10
PW-class lasers. Scientific Reports 7, 1–7 (2017).

651
652

16.

Luo, W. et al. QED cascade saturation in extreme high fields. Scientific
Reports 8, 8400 (2018).

653
654
655
656

17.

Alexopoulou, V. E. & Markopoulos, A. P. A critical assessment regarding twotemperature models: An investigation of the different forms of two-temperature
models, the various ultrashort pulsed laser models and computational methods.
Archives of Computational Methods in Engineering 31, 93–123 (2023).

657
658

18.

Shapiro, A. H. The dynamics and thermodynamics of compressible fluid flow.
John Wiley & Sons (1953).

659
660

19.

Takabe, H. The physics of laser plasmas and applications - Volume 2: Fluid
models and atomic physics of plasmas. Springer (2004).

661
662

20.

Drake, R. High-energy-density physics: Fundementals, inertial fusion and
experimental astrophysics. Springer-Verlag Berlin Heidelberg (2005).

663
664
665
666

21.

Alexopoulou, V. E. & Markopoulos, A. P. An advanced methodology for the
development of highly accurate two temperature models (TTMs) to describe
the material irradiation by an ultrashort laser. Optics and Laser Technology
177, 111062 (2024).

667
668
669

22.

Lyon, S. & Johnson, J. Sesame: the Los Alamos National Laboratory equation
of state database. LA-UR-92-3407 (Los Alamos National Laboratory, 1992);
SESAME 2700.

670
671
672

23.

Sawada, H. et al. Investigation of fast-electron-induced K α x rays in laserproduced blow-off plasma. Physical Review E - Statistical, Nonlinear, and Soft
Matter Physics 89, 033105 (2014).

673
674
675

24.

Chen, H. et al. Scaling the yield of laser-driven electron-positron jets to
laboratory astrophysical applications. Physical Review Letters 114, 215001
(2015).

## PDF page 19

676
677

25.

Waxer, L. J. et al. High-Energy Petawatt Capability for the Omega Laser.
Optics and Photonics News 16, 30 (2005).

678
679
680

26.

Dorrer, C. Temporal contrast diagnostics deployed on OMEGA EP. University
of Rochester, Laboratory for Laser Energetics, Omega Laser Facility Users’
Group Workshop, 28-30 April 2010.

681
682

27.

Jiang, S. et al. Enhancing positron production using front surface target
structures. Applied Physics Letters 118, 094101 (2021).

683
684

28.

Hopps, N. et al. Overview of laser systems for the Orion facility at the AWE.
Applied Optics 52, 3597–3607 (2013).

685
686
687

29.

Simpson, R. A. et al. Scaling of laser-driven electron and proton acceleration as
a function of laser pulse duration, energy, and intensity in the multi-picosecond
regime. Physics of Plasmas 28, 013108 (2021).

688
689
690

30.

Chen, H. & Fiuza, F. Perspectives on relativistic electron-positron pair plasma
experiments of astrophysical relevance using high-power lasers. Physics of
Plasmas 30, 020601 (2023).

691
692

31.

Danson, C. N. et al. Petawatt and exawatt class lasers worldwide. High Power
Laser Science and Engineering 7, e54 (2019).

693
694

Methods

695
696
697
698
699

The full simulation framework presented here has been developed in MATLAB
R2021a. This simulation framework involves three unified models – a heat transfer
model, a hydrodynamic model and an electromagnetic model. The fundamental
equations used in each of these models are given in the main part of this paper – in
eq.(1)-(8). Here, some more details on solving eq.(1)-(8) are given.

700

Heat transfer model

701
702
703
704
705
706

To solve the two-temperature model described in eq.(1), both electron and lattice
thermophysical properties must be specified. The lattice heat capacity Ci and thermal
conductivity ki are well-characterized in the literature and are interpolated from
temperature-dependent tabulated data32. On the other hand, the electron-lattice coupling
factor G, the electron heat capacity Ce and electron thermal conductivity ke can be
estimated for Au using the following expressions, respectively21:

707

G = Grt [(Ae ⁄Bl )(Te + Ti ) + 1]

708

Ce = Be Te

ki (θ2e + 0.16)

1.25

(θe + 0.44)θe

(12)
(13)

709

ke =

710
711
712
713
714
715
716

where Grt is the electron-lattice coupling factor, estimated at room temperature
conditions, Ae and Bl are material constants related to electron relaxation time, Be is the
coefficient of electron heat capacity, β is the electron thermal conductivity material
constant and θe and θi are dimensionless electron and lattice temperatures defined as θe
= Te/TF and θi = Ti/TF, with TF the Fermi temperature. For Au, the specific values used
are: Grt = 2.6 ∙ 1016 Wm−3K−1, Ae = 1.22 ∙ 107 K−2s−1, Bl = 1.23 ∙ 1011 K−1s−1, Be = 70
Jm−3K−2, β = 0.16 and TF = 6.42 ∙ 104 K.

(θ2e + 0.092)

0.5

(θ2e + βθi )

(14)

## PDF page 20

717

Hydrodynamic model

718

Material ablation

719
720
721

Material ablation in the form of spallation, explosive boiling and fragmentation arises
from non-equilibrium heating induced by intense laser irradiation. The ablation depth
is estimated as19:

722

dablation = ∫0 u2 (t) dt

723
724
725
726
727

∞

(15)

where u2 is the particle velocity corresponding to the post-shock state (ρ2, Τ2, P2,
einternal,2). This state is determined by the intersection of the Rayleigh line with the
Rankine–Hugoniot curve18.
The Rayleigh line represents the actual shock path for a given physical system and is
defined as19:
ρ2

729

P2 − P1 = u2s (ρ1 − 1 )

730
731
732
733
734
735
736
737

The Rankine–Hugoniot curve33,34 provides the set of all thermodynamic states
accessible via shock compression and is derived by solving eq.(2)-(4), closed with the
SESAME EOS. To construct this curve numerically, the following procedure is
employed35: starting from known initial conditions (ρ1, T1, P1, einternal, u1), density and
temperature pairs from the SESAME EOS table are used to extract the Helmholtz free
energy. From this, the corresponding internal energy and pressure are calculated. A
given state (ρ2,T2) lies on the Rankine–Hugoniot curve if it satisfies the energy
conservation relation:

728

738
739
740
741
742
743

(16)

ρ2

where us is the shock wave velocity.

1

1

1

1

2

einternal,2 − einternal,1 = 2 (P2 + P1 ) (ρ − ρ )

(17)

within a defined numerical tolerance. Once validated, the corresponding particle
velocity is computed from the conservation equations. Repeating this process across
the EOS table allows construction of the Rankine–Hugoniot curve in forms such as
pressure–density and pressure–particle velocity plots, enabling intersection analysis
with the Rayleigh line and evaluation of shock-induced ablation characteristics.

744

Preplasma expansion

745
746
747
748
749
750

After shock formation, a rarefaction wave emerges within the target, decompressing the
material36. This wave follows an approximately isentropic path18 and propagates faster
than the initial shock, eventually overtaking and dissipating it. This decompresses the
surface layer, setting the stage for preplasma formation20. Simultaneously, laser heating
ionizes this surface layer, creating preplasma characterized by strong electron-ion
nonequilibrium.

751
752
753
754
755

The expansion of the preplasma into vacuum37 is governed by ambipolar diffusion: fast,
quasi-isothermal electrons escape first, establishing an electric field that drags ions to
maintain quasi-neutrality38. In plasmas with distinct hot and cold electron populations,
the ambipolar field evolves dynamically: cold electrons dominate early ion
acceleration, while hot electrons shape the expansion at later times19.

756
757
758

Together, the rarefaction wave (defining the decompressed mass) and ambipolar
diffusion (governing expansion distance) determine the spatial and thermal
characteristics of both hot and cold preplasmas.

## PDF page 21

759
760

The preplasma expansion range is calculated for each population (hot or cold) via20:
Δt

Lpreplasma = ∫ω-1 vi (t)dt

(18)

i

761
762
763
764

where ωi is the ion plasma frequency:
e2

ωi = √Z* charge

ni,0

(19)

ε0 mi

and vi(t) is the ion velocity obtained from a self-similar solution37 of the hydrodynamic
equations [eq.(2)-(4)]:

765

vi = 2cs ln(ωi t)

766
767
768
769

Temperatures (Te,preplasma) are calculated differently for the hot and cold preplasma. For
hot preplasma, temperature is estimated by a standard scaling law, given in eq.(11),
from which we are then able to estimate the sound speed of hot preplasma by its
definition20:

770
771
772
773
774
775
776
777
778
779

cs = √Z*

(20)

Te,preplasma

(21)

mi

On the other hand, for cold preplasma electron temperature we first calculate its sound
speed, according to the MacQueen relationship39,40, given in eq.(22) and then we use
this sound speed to calculate cold preplasma electron temperature by its definition in
eq.(21).
cs (km/s) = c−1/2
s,0 [cs,0 + (S − 1)u2 ]√cs,0 + 2Su2 −

γG Su22

cs,0 + Su2

(22)

where cs,0 is the sound speed at the solid material, S is a material-related dimensionless
shock parameter (for Au, S = 1.521) and γG is the Grüneisen parameter.

Finally, the ionization state Z* of the preplasma is estimated by the Coronal Equilibrium
Model (CEM)41, as a function of the cold preplasma electron temperature.

780

Electromagnetic model

781

Superponderomotive effect

782
783
784

When the main HED laser pulse arrives, it interacts with the preplasma and accelerates
its electrons to relativistic energies via the superponderomotive effect. The resulting
relativistic electron temperature is estimated by42:

785
786
787

Te,relativistic (MeV) = 0.34൫I18 λ2μm ൯

0.55

0.32
τ0.27
ps Lcold,μm

(23)

where I18 is the main pulse irradiance in units of 1018 Wcm−2, τps is the main pulse
duration in picoseconds and Lcold,μm is the cold preplasma scale length in microns.

788

Electron scattering

789
790
791
792
793

During propagation through the target, relativistic electrons undergo multiple Coulomb
scattering with atoms and other electrons, leading to angular divergence and energy
loss. The angular distribution depends on foil thickness: for thin targets
length
(d ≤ (1/3)dCSDA
), scattering follows a Gaussian-like profile43 (Bethe-Molière
e
theory), while for thicker foils, a cosine distribution44,45 applies. The general form is:

## PDF page 22

2

794
795
796
797

f(θ) = {

length
(2e−ϑ /χ2c B)√θ/sinθ, d ≤ (1/3)dCSDA
e

length
0.23(0.717 + cosθ)cosθ, d > (1/3)dCSDA
e

(24)

length
range
where dCSDA
= dCSDA
/ρ is the Continuous Slowing Down Approximation46
e
e
CSDA range
(CSDA) range de
(g cm-2 ) of electrons, converted in length units and:

ϑ=

θ

(25)

χc √B

B-lnB = ln൫χ2c /χ2a′ ൯

(26)

χ2a′ = 1.167൫1.13+3.76a21 ൯λ2Broglie /a22

λBroglie = ħ/pe (de Broglie wavelength)

(28)

801

a1 = Ze2 /(4πε0 ħβc)

(29)

802

β = vdrift /c

(30)

803

a2 = 0.885aB Z−1/3

(31)

798
799
800

804
805
806
807
808
809
810

(27)

where aB is the Bohr radius, Z is material’s atomic number, pe is the electron
momentum, vdrift is the electron drift velocity, c is the speed of light and ħ is the reduced
Planck constant.
Electron energy losses due to collisions are described by:
dTe,relativistic /dz = − ρPtotal
e,stopping ൫Te,relativistic ൯

(32)

where Ptotal
e,stopping is the total stopping power and includes both collisional and radiative
losses.

811

Pair production

812
813
814

These relativistic electrons can generate electron-positron pairs primarily via the BetheHeitler (BH) process and, to a lesser extent, the Trident process. The total number of
positrons escaping the target is estimated by47:

815

Np,escape = (1 − CR )Ne,front [d + d] (we + d )

(33)

(34)

820
821

dγ = 1/ρσatot ൫Eγ ൯

where σatot (cm2/g) is the photon total attenuation cross-section, which depends on
photon energy Eγ, given by:

822

Eγ = YRTe

(35)

823

in which YR is the radiation yield.

824
825

Positron path length dp is approximated by the CSDA range, assuming low-energy
positron annihilation48,49.

826

Pair production probabilities by a photon (wγ) and by an electron (we) are47:

816
817
818
819

827

dp

wγ d

p

γ

where Ne,front is the total number of relativistic electrons accelerated by the laser, CR is
the reflux coefficient and dp and dγ are average positron and photon path lengths,
respectively. Photon attenuation length dγ is20:

σatot ni d
wγ = w∞
൯
γ ൫1 − e

(36)

## PDF page 23

828

T

we = ∫2me c2 (σe-→2e-e+ )ni [−ρPcollisional
e,stopping (Te )]dTe

(37)

e

830
831

where w∞
γ is the probability of pair production by a photon at infinity thickness foil,
collisional
Pe,stopping is the collisional-only electron stopping power and σe-→2e-e+ is the Trident
cross-section:

832

σe-→2e-e+ =

829

833

28πZ2 r2e a2
27

T

ln3 (m ec2 )

(38)

e

where re is the classical electron radius and a = 1/137 is the fine structure constant.

835
836

50
Parameters σatot and w∞
(for Au), whereas
γ are interpolated from XCOM database
total
collisional
Pe,stopping , Pe,stopping and CSDA ranges are interpolated from ESTAR database51 (for Au)
from National Institute of Standards and Technology (NIST).

837

Sheath electric field

838
839
840
841

When electrons exit the rear side of the foil, charge separation creates a sheath electric
field. Most electrons are decelerated and reflux, while positrons are accelerated. The
sheath field decays exponentially, so positron energy gain is greatest near the ion front.
According to Mora’s model52:

834

842

2n

k T

B e,rear
Efront = √ eεe,rear
൫1 + τ2 ൯
0

(39)

norm

844

zfront = 2√2e λD,rear [τnorm ln (τnorm + √1 + τ2norm ) − √1 + τ2norm +1]

845

acceleration time is53:

843

846
847
848

(40)

where λD,rear = √ε0 kB Te,rear /(e2charge ne,rear ) rear-side Debye length. The normalized
τnorm =

ωi,rear τ
2e

r

, with τacc = √t2p + τ2expansion + ( vbeam )
drift

2

(41)

where ωpi,rear is the rear-side plasma ion frequency, estimated similarly to eq.(4) and τ
is the time counter, which starts when sheath field initiates, thus 0 ≤ τ ≤ τacc, with:

850

τacc = √t2p +τ2expansion +(rbeam /vdrift )2

851

frequency at the rear side.

852

Validation procedure

853
854
855
856

To evaluate the predictive accuracy of our simulation framework, we compare our
model’s results against published experimental data from four lasers. The laser
parameters, from those four lasers, used for the validation of our model are summarized
in the Table 1 for reference.

857
858
859

In Fig.2c-e, black bars denote the experimentally measured ranges, red circles represent
the results of our unified model and blue diamonds correspond to predictions from
previously published models.

860
861
862

A prediction is considered totally accurate (0% error) if it falls within the experimental
uncertainty range (i.e., within the upper and lower bounds of the black bars). If the
model result lies outside this range, the relative error is computed with respect to the

849

where τexpansion = 6/ω

i,rear

(42)

is the plasma expansion time and ωi,rear is the ion plasma

## PDF page 24

863
864
865
866
867

nearest bound (upper or lower) of the experimental interval. This method reflects a
conservative and physically justified approach to assessing model performance,
particularly in HED systems where experimental uncertainties are often significant.
This error estimation strategy allows for a clear and fair comparison of our model’s
predictive capability against both experimental results and alternative models.

868

Table 1 | Laser parameters.
TITAN13,23

TPW14

OMEGA EP24–27

ORION24,28

Wavelength (nm)

1054

1057

1053

1054

Beam diameter (μm)

8

5

8

7

Pulse duration (ps)

0.7, 2

0.14

10

0.5
100, 200, 300, 400,
500

Energy (J)

126

140

550, 850, 1000, 1250,
1450

Irradiance (Wcm−2)

1.8∙1020, 6.3∙1019

1.8∙1020

6.2∙1019, 9.6∙1019,
1.1∙1020, 1.4∙1020,
1.6∙1020

2.6∙1020, 5.1∙1020,
7.6∙1020, 1.1∙1021,
1.3∙1021

Power (TW)

90.5, 31.5

500

27.5, 42.5, 50, 62.5,
72.5

100, 200, 300, 400,
500

Contrast

10−5

5∙10−7

2∙10−6

10−8

Δt (ns)

1.7, 0.2

0.027

0.1

3

869
870

Reflux coefficient calibration

871
872
873
874
875
876
877
878
879
880

Our model is initially validated against experimental data without requiring prior
knowledge of the reflux coefficient. Key validation metrics – including preplasma scale
length, relativistic electron temperature, positron energy and positron yield – are
unaffected by reflux. This is because none of these quantities are directly influenced by
reflux: preplasma expansion completes before electron reflux begins, and the energy of
escaping electrons and positrons remains largely unchanged during reflux cycles, as
shown in previous studies54. Moreover, the formulation used to calculate positron yield
(rate of positrons to electrons that escape the target) simplifies the role of the reflux
coefficient [see eq.(33)], enabling reliable comparison with experimental results even
without specifying its exact value.

881
882
883
884
885
886
887
888
889
890
891

Building on this foundation, we introduce fine-tuning of the reflux coefficient to extend
the model’s capabilities to estimate additional quantities – specifically, the number of
electrons and positrons escaping the rear side of the target. Electron reflux occurs when
electrons lack sufficient energy to overcome the sheath electric field and are reflected
back into the target. This reduces the number of electrons escaping, while also
influencing the number of positrons detected. Although positrons themselves are not
reflected, they are only effectively produced when generated near the rear side of the
target, where the sheath field can separate them from their parent electrons. In contrast,
positrons created deeper in the foil are likely to be annihilated before escaping due to
lack of separation. Thus, while reflux directly impacts escaping electrons, it also
indirectly affects positron escape54–56.

892
893
894
895
896
897

Because positron data are more widely reported in the literature – owing to the
experimental ease of detecting positrons with minimum background noise48,57,58 – we
fine-tune the reflux coefficient using positron measurements24. From this fine-tuning,
we derive a practical scaling law that relates the reflux coefficient to the laser irradiance,
enabling its estimation in future studies without further calibration. The resulting
irradiance-dependent formula is presented below:

## PDF page 25

898

899

0.980൫I20 λ2μm ൯

0.05

, I20 λ2μm ≤ 0.65

CR = 0.994൫I20 λ2μm ൯0.003 , 0.65 < I20 λ2μm ≤ 5

(43)

0.999, I20 λ2μm > 5
{
where I20 is the main pulse irradiance in units of 1020 Wcm−2.

900
901

Data availability

902
903

All the raw data that support the plots and the other findings of this study are available
from the corresponding author upon reasonable request.

904

Code availability

905
906
907
908

MATLAB-code developed in this manuscript is available in code ocean
(https://codeocean.com/capsule/9024370/tree) under the version 3 of GNU General
Public License (GNU GPLv3). Currently, it is under private mode and it will become
publicly available during acceptance of the manuscript.

909
910

References (Methods)

911
912

32.

Mills, K. C. Recommended Values of Thermophysical Properties for Selected
Commercial Alloys. Woodhead Publishing (2002).

913
914
915

33.

Rankine, W. J. M. On the thermodynamic theory of waves of finite longitudinal
disturbance. Philosophical Transactions of the Royal Society of London 160,
277–288 (1870).

916
917
918

34.

Hugoniot, H. Mémoire sur la propagation des mouvements dans les corps et
spécialement dans les gaz parfaits (première partie). Journal de l’École
Polytechnique 57, 3–97 (1887).

919
920

35.

Pimentel, D. A. EOSPAC user’s manual: Version 6.5. LA-UR-21-21243 (Los
Alamos National Laboratory, 2022).

921

36.

Landau, L. & Lifshitz, E. Fluid mechanics. Pergamon Press (1987).

922
923
924

37.

Samir, U., Wright, K. H. & Stone, N. H. The expansion of a plasma into a
vacuum: Basic phenomena and processes and applications to space plasma
physics. Reviews of Geophysics 21, 1631–1646 (1983).

925
926

38.

Denavit, J. Collisionless plasma expansion into a vacuum. Physics of Fluids 22,
1384–1392 (1979).

927
928

39.

McQueen, R. G., Marsh, S. P. & Fritz, J. N. Hugoniot equation of state of
twelve rocks. Journal of Geophysical Research 72, 4999–5036 (1967).

929
930

40.

Cottet, F. & Romain, J. P. Formation and decay of laser-generated shock
waves. Physical Review A 25, 576–579 (1982).

931
932
933

41.

Peterson, R. R., Haynes, D. A., Golovkin, I. E. & Moses, G. A. Inertial fusion
energy target output and chamber response: Calculations and experiments.
Physics of Plasmas 9, 2287–2292 (2002).

934
935

42.

Rusby, D. R. et al. Review and meta-analysis of electron temperatures from
high-intensity laser-solid interactions. Physics of Plasmas 31, 040503 (2024).

## PDF page 26

936
937
938

43.

Roth, M. & Schollmeier, M. Ion acceleration - Target normal sheath
acceleration (CERN Yellow Reports). Proceedings of the CAS-CERN
Accelerator School: Plasma Wake Acceleration, Geneva, Switzerland (2016).

939
940

44.

Bethe, Η. Α., Rose, M. E. & Smith, L. P. The multiple scattering of electrons.
American Philosophical Society 78, 573–585 (1938).

941
942

45.

Shreve, D. C. & Lonergan, J. A. Electron transport and space shielding (NASA
CR-SAI 71-559-LJ). NASA Technical Reports (1971).

943
944

46.

ICRU. Stopping powers for electrons and positrons (ICRU Report 37).
International Commission on Radiation Units and Measurements (1984).

945
946
947

47.

Gryaznykh, D. A., Kandiev, Y. Z. & Lykov, V. A. Estimates of electronpositron pair production in the interaction of high-power laser radiation with
high-Z-targets. JETP Letters 67, 239–244 (1998).

948
949

48.

Anderson, C. D. The Apparent Existence of Easily Deflectable Positives.
Science 76, 238–239 (1932).

950
951
952

49.

Mitroy, J. & Ivanov, I. A. Semiempirical model of positron scattering and
annihilation. Physical Review A - Atomic, Molecular, and Optical Physics 65,
15 (2002).

953
954
955

50.

Berger, M. J. et al. XCOM: Photon Cross Section Database (version 1.5)
(2010). National Institute of Standards and Technology, Gaithersburg, MD.
[Online] Available: http://physics.nist.gov/xcom [2024, October 14].

956
957
958
959
960

51.

Berger, M. J., Coursey, J. S., Zucker, D. S. & Chang, J. ESTAR, PSTAR, and
ASTAR: Computer Programs for Calculating Stopping-Power and Range
Tables for Electrons, Protons, and Helium Ions (version 2.0.1) (2017). National
Institute of Standards and Technology, Gaithersburg, MD. [Online] Available:
http://physics.nist.gov/Star [2024, October 14].

961
962

52.

Mora, P. Plasma expansion into a vacuum. Physical Review Letters 90, 185002
(2003).

963
964
965

53.

Brenner, C. M., McKenna, P. & Neely, D. Modelling the effect of laser focal
spot size on sheath- accelerated protons in intense laser-foil interactions.
Plasma Physics and Controlled Fusion 56, 084003 (2014).

966
967
968

54.

Rusby, D. R. et al. Effect of rear surface fields on hot, refluxing and escaping
electron populations via numerical simulations. High Power Laser Science and
Engineering 7, e45 (2019).

969
970
971

55.

Myatt, J. et al. High-intensity laser interactions with mass-limited solid targets
and implications for fast-ignition experiments on OMEGA EP. Physics of
Plasmas 14, 056301 (2007).

972
973
974

56.

Green, J. S. et al. Time-resolved measurements of fast electron recirculation for
relativistically intense femtosecond scale laser-plasma interactions. Scientific
Reports 8, 4525 (2018).

975
976
977

57.

Dirac, P. A. M. Nobel Lecture: Theory of electrons and positrons. From Nobel
Lectures, Physics 1922-1941, Elsevier Publishing Company, Amsterdam, 320–
325 (1965).

## PDF page 27

978
979
980

58.

Anderson, C. D. Nobel Lecture: The production and properties of positrons.
From Nobel Lectures, Physics 1922-1941, Elsevier Publishing Company,
Amsterdam, 366–376 (1965).

981

Author information

982

Contributions

983
984
985

V. E. Alexopoulou developed the model, the MATLAB-code and the scaling laws,
analysed results, conceived and developed the controlled-preplasma methodology,
wrote the manuscript. A. P. Markopoulos had the general supervision of the project.

986

Corresponding author

987
988

Please address all correspondence concerning this manuscript to V. E. Alexopoulou at
valexopoulou@mail.ntua.gr

989

Ethics declarations

990

Competing interests

991

None of the authors have any conflicts of interest to disclose concerning this study.

992
993
