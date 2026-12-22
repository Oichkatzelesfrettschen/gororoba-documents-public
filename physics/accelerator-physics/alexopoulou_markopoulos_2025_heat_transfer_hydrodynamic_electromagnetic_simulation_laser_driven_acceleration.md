Source: https://doi.org/10.21203/rs.3.rs-7562653/v1
PDF sha256: 50081a31b61da5dd00c3e398b8d281e0184a480897fcaa92dc6926600e2d46e8
License: CC-BY-4.0

# Transcription of alexopoulou_markopoulos_2025_heat_transfer_hydrodynamic_electromagnetic_simulation_laser_driven_acceleration.pdf

Transcription of `alexopoulou_markopoulos_2025_heat_transfer_hydrodynamic_electromagnetic_simulation_laser_driven_acceleration.pdf` in this directory, 27 pages; each `## PDF page` heading marks a page of the PDF.

Method: Marker 1.10.2 (surya-ocr 0.17.1 on CUDA) over the whole PDF; formulas are LaTeX between `$` signs. Display equations are machine output, so the PDF is the authority for every quotation. The earlier transcription is in this file's history.

Second engine: Marker with pdftotext lines read pages 4, 9, 13, 16, 22-23, replacing a first OCR reading that looped, came back empty or read a turned page as rendered. These pages are machine output and were not compared against their page images.

## PDF page 1

# Highly-accurate, fully-coupled heat transferhydrodynamic-electromagnetic simulation for modeling and optimizing laser-driven particle acceleration for laboratory astrophysics

Vasiliki Alexopoulou

National Technical University of Athens <https://orcid.org/0000-0003-4068-9810>

Angelos Markopoulos

National Technical University of Athens

Article

Keywords:

Posted Date: October 1st, 2025

DOI: <https://doi.org/10.21203/rs.3.rs-7562653/v1>

License: This work is licensed under a Creative Commons Attribution 4.0 International License.

[Read Full License](https://creativecommons.org/licenses/by/4.0/)

Additional Declarations: There is NO Competing Interest.

## PDF page 2

# Highly-accurate, fully-coupled heat transfer-hydrodynamicelectromagnetic simulation for modeling and optimizing laser-driven particle acceleration for laboratory astrophysics

- 4 Vasiliki E. Alexopoulou<sup>1, \*</sup>, Angelos P. Markopoulos<sup>1</sup>
- 5 <sup>1</sup>Laboratory of Manufacturing Technology, School of Mechanical Engineering, National
- 6 Technical University of Athens, Heroon Polytechniou 9, 15780 Athens, Greece
- 7 \*Corresponding author: valexopoulou@mail.ntua.gr (V.E. Alexopoulou)

#### Abstract

1

2

3

8

Extreme astrophysical environments – such as those near black holes and neutron stars 9 - are governed by intense electromagnetic fields and relativistic plasmas. Reproducing 10 these conditions in laboratory is now possible by using high-energy-density lasers. 11 However, the lack of accurate, comprehensive models limits our ability to understand, 12 13 control and optimize these complex processes. To address this, here we present a unified simulation framework that self-consistently couples heat transfer, hydrodynamic and 14 electromagnetic field dynamics, capturing all key physical mechanisms involved in 15 laser-driven particle acceleration via Target Normal Sheath Acceleration (TNSA) and 16 nonlinear Breit-Wheeler (NBW) processes. The model is experimentally validated, 17 achieving predictive accuracy exceeding 95% across multiple benchmark laser 18 facilities. A model-based sensitivity analysis identifies preplasma as the dominant 19 factor influencing particle acceleration, guiding the development of a dual-laser 20 21 preplasma optimization strategy. To support the experimental 22 implementation of this strategy, the model yields scaling laws that correlate laser parameters to preplasma characteristics. Controlled preplasma conditions are shown to 23 enhance number of positrons by up to four orders of magnitude in TNSA regimes and 24 reduce NBW thresholds to levels accessible with current petawatt lasers, thereby 25 enabling the exploration of relativistic plasma physics relevant to astrophysical 26 environments in the laboratory. 27

#### Introduction

28

- Some of the most extreme and energetic phenomena in the universe such as black holes<sup>1</sup>, gamma-ray bursts<sup>2</sup>, pulsar wind nebulae<sup>3</sup>, active galactic nuclei<sup>4</sup> and magnetar environments<sup>5</sup> are governed by intense electromagnetic fields, relativistic particle flows and radiation-dominated plasmas. These astrophysical systems give rise to complex particle acceleration mechanisms and matter–antimatter pair production. However, the inaccessibility<sup>6–8</sup> and observational limitations<sup>9</sup> of such environments make direct experimental study impossible.
- In recent years, high-power laser systems have opened a new window into the study of 36 relativistic astrophysical plasmas under controlled laboratory conditions<sup>10</sup>. In 37 particular, laser-driven particle accelerators offer the potential to recreate key elements 38 of these phenomena – such as high-energy particle beams, shock-accelerated plasmas 39 and pair production – on Earth<sup>11</sup>. Among the many mechanisms of laser-driven 40 acceleration, two stand out as especially relevant for laboratory astrophysics: Target 41 Normal Sheath Acceleration<sup>12</sup> (TNSA), which is widely used in current experiments for 42 ion and positron acceleration and the nonlinear Breit-Wheeler<sup>12</sup> (NBW)-based 43 electron-positron pair production mechanism, which is expected to become accessible 44 45 with the next generation petawatt (PW) lasers.

## PDF page 3

Nevertheless, both mechanisms still face major modeling challenges. TNSA, though widely studied, remains poorly understood, as evidenced by persistent discrepancies between simulations and experiments. Chen et al.<sup>13</sup> compared an analytical and an EGS-based model to TITAN laser experimental data and found highly inconsistent accuracy across foil thicknesses: the EGS model's accuracy ranged from 31% at 1 mm to 92% at 2 mm, then dropped to 78% at 3 mm; the analytical model ranged from 81% at 1 mm, peaked at 100% for 1.5 mm, but fell sharply to just 16% at 3 mm. Both also showed large errors (up to 67%) in predicting peak positron energy. These low accuracies and inconsistencies stem from the models' omission of key physical mechanisms, such as preplasma effect, radiation yield and sheath field acceleration, which play a crucial role in positron generation and acceleration. The EGS model also neglects Trident pair production, further reducing its accuracy. Similarly, the GEANT4 based model, developed by Liang et al.<sup>14</sup> , compared to experiments from the TPW laser showed low accuracy – only 9% at 0.35 mm foil thickness, 100% at 2 mm and fluctuating between 84 – 92% at thicker foils – due to the neglect of electron attenuation and the use of oversimplified, empirical and inaccurate preplasma assumptions as initial conditions to the model. As for the NBW mechanism, it remains experimentally unobserved because current PW lasers are not yet capable of reaching the required conditions. Existing NBW models15,16 are entirely theoretical, unvalidated even at the current high-energy-density (HED) laser regimes, and rely on idealized initial conditions unrelated to current or near-future laser systems. Thus, they are inadequate for unveiling NBW physics or guiding PW laser development.

 To overcome the limitations of existing models, here we introduce two major novelties: first, the unification of heat transfer, hydrodynamic and electromagnetic field dynamics into a single, self-consistent simulation framework; and second, the incorporation of all key physical mechanisms – namely preplasma effect, radiation yield, electron attenuation and change of direction, reflux, Bethe-Heitler and Trident pair production and sheath field acceleration – within the electromagnetic model. This approach enables each physical process to be treated using its appropriate governing equations while ensuring that all models are coupled through accurate, self-consistent initial conditions derived from one another. As a result, our simulation framework achieves excellent agreement with experimental data, with predictive accuracy exceeding 95% across multiple benchmark HED laser facilities. Then, by building on this validated foundation, we propose a practical methodology for optimizing the TNSA mechanism through controlled preplasma generation, in which a moderate-energy-density (MED) laser shapes the preplasma before the arrival of the high-intensity laser. This control enhances positron yield by up to four orders of magnitude compared to uncontrolled setups. To leverage the practical implementation of this methodology, we derive scaling laws that directly correlate laser parameters to preplasma conditions, providing a useful guide for experimental design. Finally, we extend both our validated model and the controlled preplasma methodology to the PW regime, demonstrating that this approach can significantly lower the threshold for NBW-based pair production. This methodological approach – beginning with the development and validation of the unified model and the controlled preplasma methodology in the HED regime, and then extending their application to the PW domain – enables more reliable predictions for next-generation PW lasers and NBW-based pair production.

## PDF page 4

The workflow followed in this paper for developing the simulation framework, validating it and proposing optimization methodologies is summarized in Fig.1.

Fig.1 | Workflow of the unified simulation and optimization framework for laser-driven particle acceleration. This figure illustrates the integrated approach developed to model and optimize lasermatter interactions relevant to laboratory astrophysics. The process begins with (a) the irradiation and thermalization of a metallic target by a MED prepulse of pedestal, followed by (b) the explosive ablation and ionization of the material, which leads to preplasma formation and expansion and (c) the development of electron, positron and ion beams that emerge the rear side of the target. These stages are captured by a fully coupled (d) simulation framework that combines three core models: (d1) a heat transfer model that estimates electron and lattice temperatures, (d2) a hydrodynamic model that calculates preplasma temperatures, scale lengths and ionization states and (d3) an electromagnetic model that includes all critical mechanisms - such as superponderomotive effect, electron scattering, pair production, electron reflux and sheath field acceleration - to simulate the full particle acceleration process. The model takes laser parameters as input and outputs detailed ion, electron and positron beam characteristics. The predictive capability of the unified model is validated (e) against experimental data from four major laser facilities: TITAN, TPW, OMEGA EP and ORION. After validation, the model is used as a tool for optimization (f), according the following methodology. First, a sensitivity analysis (f1) identifies preplasma as the dominant factor affecting number of positrons. This insight leads to the development of a controlled preplasma methodology (f2) using a dual-laser configuration. To support the practical implementation of this methodology, useful scaling laws (13) are also developed. Applied to current HED laser systems, this strategy enhances positron yield by up to four orders of magnitude (f4). When extended to next-generation PW lasers (f5), it reduces the threshold for NBW pair production, enabling more accessible experimental realization of extreme astrophysical phenomena.

### Results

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

106 107

108

109

110

111

112

113

114

115

116

Background on the physical mechanism of TNSA

<!-- lines of the running head, figures and margins, from the PDF text layer -->

prepulse/ pedestal  
Laser  
parameters  
Heat transfer  
model  
Electron & lattice  
Hydrodynamic  
model  
Preplasma scale length,  
Electromagnetic  
model  
Ion, positron, electron  
beams  
Unified  
model  
Validation  
with experimental data form TITAN, TPW, OMEGA EP, ORION  
Controlled preplasma application  
in the current HED lasers  
Controlled preplasma methodology  
development  
Sensitivity analysis  
Controlled preplasma application  
in the next-generation of PW  
lasers  
Preplasma scaling laws  
development  
Optimization

## PDF page 5

- TNSA is a prominent mechanism for laser-driven particle acceleration, particularly
- effective when a HED laser irradiates a high-Z (high atomic number) metallic foil. The
- process unfolds in three distinct phases phase 1: thermalization and ablation induced
- by laser prepulses and pedestals, phase 2: formation and expansion of preplasma and
- phase 3: arrival of the main pulse and particle acceleration.
- *Phase 1: thermalization and ablation induced by laser prepulses and pedestals*
- When a HED, ultrashort laser irradiates a high-Z, millimeter-thick metallic foil, the
- interaction begins with the arrival of laser prepulses or pedestals. These preliminary
- pulses are of moderate-energy-density and they are sufficient to heat the metallic
- surface and initiate ablation (Fig.1a). Due to the short and ultrashort duration of the
- prepulses and pedestals, thermal equilibrium between the electrons and the lattice is not
- achieved. Instead, a two-temperature regime develops, in which electrons and lattice
- ions are described by separate temperatures. The resulting non-equilibrium heat transfer
- leads to material ablation through, also, non-equilibrium mechanisms such as
- spallation, explosive boiling and fragmentation<sup>17</sup> .
- *Phase 2: formation and expansion of preplasma*
- All three ablation mechanisms share a common characteristic: they are explosive in
- nature. The rapid pressure build-up at the surface initiates a shock wave, which is
- followed by a rarefaction wave that drives material ejection. The energy delivered by
- the prepulses and pedestals is, though, enough not only to ablates the surface but also
- to ionize the ejected material, generating a preplasma. In this preplasma, electrons
- absorb energy from the laser, gain kinetic energy and escape the target region. This
- creates an electric field between the departing hot electrons and the residual positive
- ions. However, the field produced by MED prepulses and pedestals is weak and quickly
- collapses as some hot electrons return and ions redistribute (ambipolar diffusion). The
- result is a quasi-neutral preplasma cold and overdense near the surface, and hot and
- underdense further away commonly referred to as coronal plasma<sup>18</sup> (Fig.1b).
- *Phase 3: arrival of the main pulse and particle acceleration*
- Following a temporal delay Δt, the main laser pulse characterized by high energy
- density arrives and interacts with the preformed coronal preplasma. This pulse exerts
- a strong ponderomotive force on the electrons, propelling them into the target with
- relativistic velocities. As these electrons traverse the target, they undergo scattering
- with atomic nuclei, so they change direction and attenuate (lose kinetic energy). Some
- of the lost energy of electrons is converted into Bremsstrahlung photons. In some cases,
- these photons interact with nuclei to produce electron–positron pairs via the Bethe–
- Heitler pair production process<sup>19</sup> .
- When the relativistic electrons reach the rear surface of the target, they exit into
- vacuum, leaving behind their associated positive ions. This charge separation
- establishes a robust quasi-static electric field known as target normal sheath field.
- Within this sheath, positively charged particles such as ions and positrons are
- accelerated outwards, while negatively charged electrons are decelerated. Some
- electrons, possessing sufficiently high initial kinetic energies, escape the sheath field,
- but most return back into the target. These electrons become trapped between the sheath
- field at the rear surface and the inflow of newly generated relativistic electrons created
- by the laser, resulting in a recirculating electron population within the foil, which is
- called electron reflux<sup>20</sup> (Fig.1c).

## PDF page 6

- Through this multistage process, intense beams of accelerated ions and positrons can 163
- be produced. These beams are of great interest for laboratory-based studies of 164
- astrophysical phenomena, enabling the investigation of processes that occur in extreme 165
- environments such as black holes, supernovae and gamma-ray bursts. 166
- Built-up of the simulation framework 167
- Each phase of the TNSA mechanism, described above, is governed by different physics. 168
- Phase 1, which includes the thermalization and ablation induced by laser prepulses and 169
- pedestals, is governed by heat transfer. Phase 2, which involves the formation and 170
- expansion of preplasma, is governed by hydrodynamics. Phase 3, which includes the 171
- particle acceleration due to the arrival of the main pulse, is governed by 172
- 173 electromagnetism.
- Thus, in order to accurately simulate with this simulation framework, the full 174
- mechanism of laser-driven particle acceleration, three models have been developed a 175
- heat transfer model (Fig.1d1), a hydrodynamic model (Fig.1d2) and an electromagnetic 176
- model (Fig.1d3), which are then unified into one undivided highly accurate model 177
- (Fig.1d). 178
- Heat transfer model 179
- In order to simulate the thermalization and ablation induced by laser prepulses and 180
- pedestals, which are of moderate-energy-density, a heat transfer model has been 181
- developed. As in this case thermalization occurs under non-equilibrium conditions 182
- between the electron and the lattice system, heat transfer is based on a two-temperature 183
- model that considers two different Fourier equations (one for estimating electron 184
- temperature and one for estimating lattice temperature). These two equations are then 185
- coupled together by an electron-lattice coupling factor G that shows how much energy 186
- is transferred from the electron to the lattice system<sup>21</sup>: 187

$$\begin{cases}
C_e \partial T_e / \partial t = -\nabla (-k_e \nabla T_e) - G(T_e - T_i) + S_{laser} \\
C_i \partial T_i / \partial t = -\nabla (-k_i \nabla T_i) + G(T_e - T_i)
\end{cases} \tag{1}$$

- where Te and Ti are the electron and lattice temperatures, Ce and Ci are the electron and 189
- lattice heat capacities, ke and ki are the electron and lattice thermal conductivities and 190
- S<sub>laser</sub> is the laser source. 191
- 192 Hydrodynamic model

197

- 193 In order to estimate material properties behind the shock wave, induced during phase 2
- (formation and expansion of preplasma), hydrodynamic equations of mass, momentum 194
- and energy conservation are solved<sup>18</sup>: 195

196 
$$\frac{\partial \rho}{\partial t} + \nabla \cdot (\rho \mathbf{u}) = 0 \tag{2}$$

 $\frac{\partial(\rho \mathbf{u})}{\partial t} + \nabla \cdot (\rho \mathbf{u} \mathbf{u}) + \nabla \cdot \mathbf{P} = \rho \mathbf{F}$ 198 (3)

199 
$$\frac{\partial \left(\frac{\rho \mathbf{u}^2}{2} + \rho e_{internal}\right)}{\partial t} + \nabla \cdot \left[ \left(\frac{\rho \mathbf{u}^2}{2} + \rho e_{internal} + \mathbf{p}\right) \mathbf{u} \right] = \rho \mathbf{F} \cdot \mathbf{u} \tag{4}$$

where  $\rho$  is the material's density,  $e_{internal}$  is the internal energy of the material,  $\mathbf{u}$  is the 200

201 particle velocity, **P** is the pressure and **F** symbolizes external forces.

## PDF page 7

- To solve the system of eq.(2)-(4), an equation of states is required. Here, such an
- equation of states is interpolated from SESAME database<sup>22</sup> (for Au, #2700) from Los
- 204 Alamos National Laboratory.
- 205 When the rarefaction wave initiates, plasma initially expands according to an isentropic
- 206 curve. However, later ambipolar diffusion becomes governing. The evolution of the
- 207 coronal plasma density (n) due to ambipolar diffusion is governed by the nonlinear
- 208 diffusion equation $^{20}$ :

209 
$$\frac{\partial n}{\partial t} = \nabla \cdot (D(n, T_e) \nabla n) \tag{5}$$

- where the ambipolar diffusion coefficient D reflects the coupled electron-ion transport.
- To gain analytical insight, we employ a self-similar solution of the form n(x,t) =
- $n_0 f(x \cdot c_s^{-1} \cdot t^{-1})$ , where  $c_s$  is the ion sound speed. This reduces the partial differential
- equation to an ordinary differential equation and enables scaling analysis of the plasma
- 214 expansion dynamics.
- 215 Electromagnetic model
- For modeling particle acceleration that follows after the arrival of the main pulse (3<sup>rd</sup>
- phase), in this simulation we have introduced all the major phenomena that take place
- both inside the material target and at its rear side. These phenomena are preplasma
- 219 superponderomotive effect, electron scattering (change of electrons' direction and
- electron attenuation), radiation yield (shows the ratio of the total electron energy that is
- converted to Bremsstrahlung photon energy), Bethe-Heitler ( $\gamma + Z \rightarrow e^- + e^+ + Z$ ) and
- Trident ( $e^- + Z \rightarrow e^- + e^+ + e^- + Z$ ) pair production, electron reflux and sheath field
- acceleration. In contrast to existing models in literature <sup>13,14</sup>, which do not consider
- many of the above major phenomena and achieve lower accuracies, here the inclusion
- of all those major phenomena in the model is foundational for achieving the very high
- accuracy of above 95%.
- 227 Especially for simulating acceleration in the sheath field, the following mathematical
- description is followed. The formation of the sheath electric field at the plasma-vacuum
- boundary is governed fundamentally by Maxwell's equations and charge conservation.
- 230 In the electrostatic regime relevant to the laser-irradiated plasma edge, the field satisfies
- 231 Gauss's  $law^{20}$ :

232 
$$\frac{\partial E_{\text{field}}}{\partial x} = \frac{e_{\text{charge}}}{\epsilon_0} (n_e - n_i) \tag{6}$$

- where E<sub>field</sub> is the electric field, e<sub>charge</sub> is the elementary charge, ε<sub>0</sub> is the vacuum
- permittivity and n<sub>e</sub> and n<sub>i</sub> are the electron and ion number densities. The evolution of
- these densities is constrained by charge conservation:

$$\frac{\partial \rho_{\text{electric}}}{\partial t} + \frac{\partial J}{\partial x} = 0 \tag{7}$$

- where  $\rho_{density}$  is the electric charge density and J is the electric current density.
- Then, the resulting electric field accelerates ions according to the momentum equation:

$$m_{i} = \frac{dv_{i}}{dt} = e_{charge} E_{field} \tag{8}$$

- where  $m_i$  is the ion mass and  $v_i$  is the ion velocity.
- These coupled equations describe how the displacement of fast electrons into vacuum
- leads to a charge separation, resulting in the buildup of a quasi-static sheath field that
- 243 governs ion and positron acceleration.

## PDF page 8

- *Unification of heat transfer model, hydrodynamic model and electromagnetic model*
- Although each of the aforementioned individual models can be executed independently,
- the primary advantage of this simulation framework lies in the unified implementation
- of all three models heat transfer, hydrodynamic and electromagnetic which are
- solved in succession and in mutual dependence. This integrated approach significantly
- enhances the overall predictive accuracy of the simulation, as each model provides
- physically consistent and dynamically informed initial conditions to the next.
- Specifically, the simulation (Fig.1d) begins with the solution of the heat transfer model,
- which yields precise estimates of the electron and lattice temperatures under non-
- equilibrium conditions. These temperature profiles are then used as inputs to the
- hydrodynamic model, which accurately characterizes the preplasma predicting both
- the hot and cold electron temperature distributions, scale lengths and ionization states.
- Subsequently, the electromagnetic model is supplied with these well-resolved
- preplasma parameters, allowing for high-fidelity predictions of the properties of the
- accelerated ion, positron and electron beams, including their energy spectra and particle
- yields.
- In contrast to conventional single-physics models found in the literature13,14 which
- often rely on empirical or assumed initial conditions, thereby compromising predictive
- reliability this approach, solved with physics only (without the need of any empirical
- initial conditions), captures the full chain of physical processes governing laser-driven
- particle acceleration. Each model operates on rigorously derived inputs from the
- preceding stage, ensuring a physically consistent and highly accurate simulation of the
- entire interaction.
- Validation
- To demonstrate the predictive capability of our model over a broad spectrum of laser
- systems and parameters, we validate (Fig.1e) it using experimental data obtained from
- four independent HED laser facilities: TITAN13,23 (Jupiter Laser Facility, Lawrence
- Livermore National Laboratory), TPW<sup>14</sup> (Texas Petawatt Laser Facility, University of
- Texas at Austin), OMEGA EP24–27 (Laboratory for Laser Energetics, University of
- Rochester), and ORION24,28 (Atomic Weapons Establishment AWE, UK Ministry of
- Defense). These facilities span a broad range of laser parameters (see Methods),
- enabling robust and diverse validation.
- Our model (3rd column in Fig.2a,b and red circles in Fig.2c-e) successfully reproduces
- experimental results (2nd column in Fig.2a,b and black lines in Fig.2c-e) for key
- observables, including preplasma scale length (Fig.2a), relativistic electron temperature
- (Fig.1b), peak positron energy at the spectrometer (Fig.1c) and positron yield (Fig. 2d,e)
- for various foil thicknesses. Across all comparisons, our model consistently achieves
- accuracy above 95%, significantly outperforming existing models in the literature, such
- as an EGS-based model<sup>13</sup> (Fig.2d, blue diamonds), an analytic model<sup>13</sup> (Fig.2d, grey
- line) and a GEANT4-based model<sup>14</sup> (Fig.2e, blue diamonds). These earlier models
- neglect important mechanisms such as preplasma expansion, radiation yield, electron
- attenuation and sheath acceleration resulting in errors as high as 91% in some cases.
- These discrepancies are particularly pronounced at lower foil thicknesses (below ~1
- mm), where preplasma and radiation yield effects dominate, and at higher thicknesses
- (above ~3 mm), where electron attenuation and sheath dynamics become increasingly
- critical to the particle acceleration process.

## PDF page 9

Fig.2 | Validation of our model against experimental data and comparison with existing models across multiple laser systems. In this figure, we validate our model regarding preplasma scale length (a) against experiments carried out in TITAN (operating with 0.7 ps pulse duration) and OMEGA EP, regarding peak relativistic electron temperatures (b) against experiments in TITAN (operating with both 0.7 and 2 ps pulse durations) and TPW, regarding peak positron energy for various foil thicknesses against experiments (black lines in c) in TPW and regarding positron yield for various foil thicknesses against experiments (black lines in d, e) in TITAN (d) and TPW (e). Especially, regarding positron yield, we also compare our model (red circles) with existing literature models, such as an EGS model (blue diamonds in d), an analytical model (grey line in d) and a GEANT4 model (blue diamonds in e). Across all validations, our model's accuracy exceeds 95%. This highlights the effectiveness of integrating heat transfer, hydrodynamic and electromagnetic physics into a unified, fully coupled simulation framework. By ensuring that each module dynamically informs the others and by incorporating all key mechanisms within the electromagnetic model, our approach addresses the major limitations of previous simulation methodologies (EGS, analytical model, GEANT4) that present significant errors (even up to 91%) especially for low (≲1 mm) or very high (≳3 mm) foil thicknesses, as they omit critical physical effect of incorporate empirical inputs.

The excellent agreement between our model and experimental data demonstrates that unifying the three physical models (heat transfer, hydrodynamic, and electromagnetic) into a single, fully coupled simulation framework, where each model feeds its outputs into the others, and incorporating all major phenomena within the electromagnetic module, allows us to overcome the limitations of existing simulation approaches. This unified treatment not only delivers unprecedented accuracy, but also offers deep insight into the underlying mechanisms, enabling the use of the model to develop reliable optimization strategies for enhancing the quality of the produced particle beams. Building on this foundation, the next sections of this paper present the development of an optimization strategy that leverages the predictive power of our model to enhance the number of produced positrons.

#### Development of a model-based optimization strategy

To design an effective optimization strategy (Fig.1f) for laser-driven particle acceleration, we follow a three-step methodology based on our unified simulation model. First, we conduct a model-driven sensitivity analysis (Fig.1f1) to identify which of the incorporated physical mechanisms most strongly influence the acceleration process. This step enables us to determine which phenomena are the most impactful, and thus the most meaningful, to manipulate for performance enhancement.

Second, based on the sensitivity analysis results, we propose a practical method for controlling the dominant phenomenon (Fig.1f2). To support this control, we develop

<!-- lines of the running head, figures and margins, from the PDF text layer -->

Experiments  
Our model  
TITAN-0.7 ps  
OMEGA EP  
(cold preplasma)  
(hot preplasma)  
(cold preplasma)  
(hot preplasma)  
TITAN-2 ps  
TITAN-0.7 ps  
Our model  
Experiments  
TITAN-0.7 ps  
Peak relativistic electron temperatures  
Positron yield (%)  
Positron yield (%)  
Peak positron energy (MeV)  
Preplasma scale lengths

## PDF page 10

- four predictive scaling laws (Fig.1f3) that directly relate the behavior of the
- phenomenon to the laser's initial parameters. These laws provide high practical value:
- they enable rapid and accurate estimation and control of the phenomenon and allow its
- incorporation into future models without requiring full re-solution of the heat transfer
- and hydrodynamic equations.
- Third, we apply the proposed optimization strategy first to the current generation of
- HED laser systems (Fig.1f4) and then to the next-generation of PW-class lasers
- (Fig.1f5). This allows us to assess its potential to support current and future laser system
- development and to quantify expected improvements in particle beam quality.
- *Sensitivity analysis*
- To evaluate the relative importance of each physical mechanism in laser-driven particle
- acceleration, we conduct a targeted sensitivity analysis using our unified simulation
- model. Specifically, we compare the results of the full model with those obtained when
- individual phenomena are selectively excluded. This approach quantifies the impact of
- each mechanism on key observables such as number of produced electrons and
- positrons, positron energy and electron temperature (Fig.3a). The analysis ranks the
- mechanisms, from least to most impactful, as follows: radiation yield, electron
- attenuation, sheath field, reflux and preplasma effect (Fig.3b).
- Although radiation yield and electron attenuation are the least influential mechanisms,
- omitting them from the simulation still introduces non-negligible errors ranging from
- 9% to 40% − indicating that all mechanisms must be included for accurate modeling.
- However, from an optimization standpoint, manipulating these two phenomena offers
- limited benefit: changes in particle number and energy are relatively modest, with
- increases averaging a factor of 3 times for radiation yield and 5 times for electron
- attenuation.
- The sheath field has a more pronounced effect on the energy of the accelerated positrons
- but does not significantly scale up their number. Therefore, while controlling the sheath
- field may be beneficial in specific use cases, it is not an efficient strategy for increasing
- overall positron yield.
- Reflux, on the other hand, plays a central role in positron number. Reducing electron
- reflux can enhance the number of effective positrons by up to 10³. However, achieving
- this typically requires a reduction in the sheath field strength, which in turn decreases
- positron energy ultimately limiting the effectiveness of the process in producing high-
- energy particle beams. Thus, although impactful, reflux control presents a trade-off
- between quantity and energy.
- Finally, the preplasma effect emerges as the most critical phenomenon. Controlling
- preplasma conditions leads to substantial improvements across all performance metrics:
- positron number increases up to 1.3∙10⁴ times, positron energy up to 5.32 times and
- relativistic electron temperature up to 3.57 times (Fig.3a). These results highlight the
- critical role of preplasma dynamics in the acceleration process and motivate the
- development of a dedicated optimization strategy, which is presented in the following
- section.

## PDF page 11

a Sensitivity analysis

|                                   |                | тіт                | 'AN               | TPW        | OMEGA EP          |                   |                   |                   | ORION             |            |            |            |            |            |
|-----------------------------------|----------------|--------------------|-------------------|------------|-------------------|-------------------|-------------------|-------------------|-------------------|------------|------------|------------|------------|------------|
|                                   |                | 0.7 ps             | 2 ps              |            | 550 J             | 850 J             | 1000 J            | 1250 J            | 1450 J            | 100 J      | 200 J      | 300 J      | 400 J      | 500 J      |
| Preplasma effect                  | T <sub>e</sub> | 3.57<br>U          | 2.82<br>U         | 1.00       | 3.10<br>U         | 3.17<br>U         | 3.20<br>U         | 3.25<br>U         | 3.28<br>U         | 2.99<br>U  | 3.03<br>U  | 3.05<br>U  | 3.08<br>U  | 3.09<br>U  |
|                                   | N <sub>e</sub> | 3.49<br>O          | 2.85<br>O         | 1.00       | 3.13<br>O         | 3.14<br>O         | 3.16<br>O         | 3.18<br>O         | 3.20<br>O         | 2.91<br>O  | 2.95<br>O  | 2.99<br>O  | 3.04<br>O  | 3.07<br>O  |
|                                   | N <sub>p</sub> | 13,000<br>U<br>TPP | 3,000<br>U<br>TPP | 1.00       | 5,300<br>U<br>TPP | 6,000<br>U<br>TPP | 6,400<br>U<br>TPP | 6,800<br>U<br>TPP | 7,100<br>U<br>TPP | 1,400<br>U | 180<br>U   | 81.0<br>U  | 65.1<br>U  | 64.0<br>U  |
|                                   | E <sub>p</sub> | 2.88<br>U<br>TPP   | 3.16<br>U<br>TPP  | 1.00       | 2.77<br>U<br>TPP  | 3.58<br>U<br>TPP  | 3.89<br>U<br>TPP  | 4.26<br>U<br>TPP  | 4.45<br>U<br>TPP  | 3.35<br>U  | 3.83<br>U  | 4.40<br>U  | 4.97<br>U  | 5.32<br>U  |
| Radiation<br>yield<br>effect      | N <sub>p</sub> | 2.39<br>O          | 16.40<br>O        | 2.29<br>O  | 12.08<br>O        | 5.80<br>O         | 4.75<br>O         | 3.72<br>O         | 3.44<br>O         | 2.34<br>O  | 1.77<br>O  | 1.61<br>O  | 1.50<br>O  | 1.45<br>O  |
|                                   | E <sub>p</sub> | 1.29<br>O          | 1.40<br>O         | 1.29<br>O  | 1.23<br>O         | 1.15<br>O         | 1.13<br>O         | 1.10<br>O         | 1.09<br>O         | 1.30<br>O  | 1.23<br>O  | 1.18<br>O  | 1.14<br>O  | 1.12<br>O  |
| Electron<br>attenuation<br>effect | T <sub>e</sub> | 1.91<br>O          | 2.27<br>O         | 1.90<br>O  | 2.22<br>O         | 2.10<br>O         | 2.05<br>O         | 2.00<br>O         | 1.96<br>O         | 1.90<br>O  | 1.78<br>O  | 1.72<br>O  | 1.67<br>O  | 1.64<br>O  |
|                                   | N <sub>e</sub> | 6.75<br>O          | 5.72<br>O         | 18.82<br>O | 5.15<br>O         | 5.67<br>O         | 7.16<br>O         | 6.25<br>O         | 7.72<br>O         | 8.66<br>O  | 9.70<br>O  | 9.64<br>O  | 9.93<br>O  | 10.68<br>O |
| Reflux<br>effect                  | $N_p$ , $N_e$  | 250<br>O           | 26.3<br>O         | 1,000<br>O | 26.3<br>O         | 59.4<br>O         | 110<br>O          | 210<br>O          | 240<br>O          | 350<br>O   | 1,000<br>O | 1,000<br>O | 1,000<br>O | 1,000<br>O |
| Sheath<br>field<br>effect         | E <sub>p</sub> | 5.23<br>U          | 6.67<br>U         | 5.06<br>U  | 10.6<br>U         | 13.6<br>U         | 14.9<br>U         | 16.9<br>U         | 17.8<br>U         | 5.00<br>U  | 5.22<br>U  | 5.82<br>U  | 6.59<br>U  | 7.19<br>U  |

radiation yield | electron attenuation | sheath field | reflux | preplasma

371372

373

374375

376

377

378 379

380 381

382

383

384

385

386

387

388 389

390

391

392

393 394

395

396

397

Fig. 3 | Sensitivity analysis. To assess the relative importance of each physical mechanism, we perform a sensitivity analysis by systematically excluding individual phenomena from our full model and comparing the resulting deviations. Panel (a) presents the resulting overestimations ("O") or underestimations ("U") in the number of electrons (Ne) and positrons (Np), as well as in their corresponding energies (Te, Ep), when specific mechanisms - preplasma, radiation yield, electron attenuation, reflux, and sheath field - are omitted. We then compute the average impact of each exclusion across all variables and rank the mechanisms from least to most influential: radiation yield, electron attenuation, sheath field, reflux, and preplasma (b). Even the least impactful mechanisms, such as radiation yield and electron attenuation, introduce non-negligible errors - ranging from 9% to 40% demonstrating that accurate modeling requires all relevant physics to be included. However, from an optimization standpoint, targeting the most impactful phenomenon offers the greatest potential for performance enhancement. Preplasma emerges as the dominant driver of acceleration efficiency: controlling it yields dramatic improvements in key outputs, with positron number increasing by up to 1.3·10<sup>4</sup>, positron energy by up to 5.32 times and relativistic electron temperature by up to 3.57 times. Notably, in the absence of preplasma – as simulated for TITAN and OMEGA EP laser parameters – the relativistic electron temperatures are insufficient to reach the threshold for BH pair production, limiting it to the less efficient Trident process (denoted as "TPP" in panel a). These findings highlight the central role of preplasma in enabling efficient particle acceleration and motivate us to develop an optimization strategy dedicated to the control of preplasma.

#### Controlled preplasma optimization methodology

In this section, we demonstrate how the predictive capabilities of our unified simulation model can be employed to optimize laser-driven positron production. Specifically, we present a methodology based on our model's key finding that controlled preplasma formation leads to a substantial enhancement in number of positrons.

Preplasma typically forms due to the interaction of the target foil with the prepulses or intensity pedestals that precede the main laser pulse (Fig.1a-c). However, current high-

## PDF page 12

- energy laser systems often exhibit shot-to-shot fluctuations in prepulse intensity,
- duration and temporal separation from the main pulse, even within the same
- experimental setup<sup>26</sup> . These inconsistencies make it extremely difficult to reliably
- control or optimize preplasma characteristics via prepulse manipulation alone.
- Moreover, prepulse durations are usually comparable to those of the main pulse,
- offering limited tunability.
- To overcome these limitations, we propose a novel and practical approach that allows
- full control over the preplasma conditions, including scale length and electron
- temperature. The methodology involves the use of two temporally separated,
- independently tunable laser systems (Fig.4a). The first laser is a MED laser, operating
- in the range of 10<sup>12</sup>–10<sup>15</sup> W/cm<sup>2</sup> , which is used to pre-condition the target by generating
- a controlled preplasma (Fig.4b). By adjusting the irradiance, pulse duration and the
- delay between this MED pulse and the subsequent HED pulse, we can precisely tailor
- the preplasma properties.
- Following the controlled preplasma formation, the main interaction is initiated by a
- second HED laser system (Fig.4c) with peak irradiance in the range of 10<sup>19</sup> –
- <sup>22</sup> W/cm<sup>2</sup> . To ensure that the controlled preplasma is not disrupted by unwanted
- prepulses from the HED laser, prepulse suppression techniques should be applied, such
- as frequency doubling to utilize the second harmonic, which naturally reduces prepulse
- levels.
- This methodology enables reproducible and optimized preplasma conditions, offering
- a practical pathway to significantly enhance the efficiency of positron generation in
- laser-plasma interactions.
- *Extraction of practical scaling laws from the model*
- Precise control of preplasma conditions necessitates a quantitative understanding of
- how the parameters of the MED laser influence the resulting preplasma characteristics.
- To this end, we employ our unified simulation model to derive practical scaling laws
- that directly correlate the laser irradiance, wavelength and where applicable the
- preplasma expansion time with critical plasma properties, such as cold and hot
- preplasma electron temperatures, average ionization state and cold and hot preplasma
- scale lengths.
- These scaling laws serve two critical purposes. First, they offer experimentalists a fast
- and accurate tool for tailoring preplasma conditions without needing to run complex
- heat transfer and hydrodynamic simulations. Second, they provide a reliable method
- for setting initial conditions in particle interaction codes such as EGS and GEANT4,
- which currently suffer from significant uncertainty in the preplasma-related initial
- conditions inserted to them. By incorporating these scaling laws, such codes can bypass
- the need for full preplasma modeling and instead start from physically consistent and
- experimentally validated conditions.
- To construct these scaling laws, we follow the methodology introduced by Simpson et
- al.<sup>29</sup> , which integrates both experimental and model-based data. Specifically, we fit
- curves to a combined dataset comprising experimentally validated points (denoted by
- circular markers in Fig.4d-g), derived from laser parameters corresponding to the four
- leading lasers TITAN, TPW, OMEGA EP and ORION as well as an extended dataset
- generated by our model under conditions slightly above and below those specifications
- (denoted by triangular markers in Fig.4d-g). This combined approach ensures
- comprehensive sampling of the parameter space defined by the effective irradiance-

## PDF page 13

Fig. 4 | Implementation of the controlled preplasma methodology for current HED laser systems. Panels  $\mathbf{a} - \mathbf{c}$  illustrate our proposed approach for optimizing particle acceleration via controlled preplasma formation using current HED lasers. The method employs two temporally separated and independently tunable lasers (a): a MED laser to pre-condition the target by generating a well-defined preplasma (b), followed by a HED laser that accelerates particles at relativistic energies (c). To preserve preplasma integrity, the HED laser operates at its second harmonic, minimizing the influence of unwanted prepulses. To support implementation, we derive practical scaling laws (d-g) using our model, correlating laser parameters – irradiance, wavelength and preplasma expansion time – to key preplasma properties: cold electron temperature (d), ionization state (e) and scale lengths of both cold (f) and hot (g) preplasma. Circular and triangular markers denote operation and extrapolated conditions, respectively, for TITAN-0.7ps/2ps (orange/yellow), TPW (green), OMEGA EP (blue), ORION (brown) and extrapolated prepulse/pedestal cases (light blue/red). Finally, we assess the method's effectiveness across experimental conditions from four major HED lasers. For each, we simulate positron production under three scenarios: no preplasma, a 15 µm controlled preplasma and a 30 µm controlled preplasma. Results reveal significant enhancements in positron yield with controlled preplasma, particularly for sub-PW systems like TITAN and OMEGA EP. In contrast, lasers closer to the PW regime (TPW, ORION) show modest improvements. This suggests that while controlled preplasma benefits all setups, its greatest impact occurs in systems where BH mechanism dominates. For PW-class systems, this approach is better suited if integrated to setups favorable for NBW pair production.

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

<!-- lines of the running head, figures and margins, from the PDF text layer -->

2 harmonic  
HED laser  
laser  
2 harmonic  
HED laser  
Controlled preplasma  
Te,cold = 18൫I14,prepulse λμm  
Cold preplasma scale  
Te,cold = 10൫I14,prepulse λμm ൯  
I14,prepulse λμm ≤ 0.03  
(1 − R)I14,prepulse λ2μm  
Zpreplasma = 10൫I14,prepulse λ2μm ൯  
(1 − R)I14,prepulse λμm  
I14,prepulse λμm \\> 0.03  
Zpreplasma = 8൫I14,prepulse λ2μm ൯  
I14,prepulse λμm ≤ 0.03  
Hot preplasma scale  
Cold preplasma electron  
temperature (eV)  
Ionization state  
I14,prepulse λμm \\> 0.03  
(1 − R)I14,prepulse λμm  
(1 − R)I14,prepulse λ2μm  
OMEGA EP-1450J  
TITAN-2ps  
TITAN-0.7ps  
ORION-100J  
ORION-500J  
No preplasma  
15 μm controlled  
preplasma  
30 μm controlled  
preplasma  
Laser configurations  
Preplasma conditions

## PDF page 14

wavelength product  $(1 - R) \cdot I_{14} \cdot \lambda_{\mu m}^2$  and the preplasma expansion time  $\Delta t$ , allowing for robust and generalizable scaling relationships.

The resulting laws are presented in two forms: analytical expressions [eq.(9)-(11) and 466 Fig.4d, e] or contour maps (Fig.4f, g). Cold (Fig.4d) and hot preplasma electron 467 temperature T<sub>e,cold</sub> and T<sub>e,hot</sub> and average ionization state Z\* (Fig.4e) are determined at 468 the moment of preplasma formation and remain unaffected by subsequent expansion. 469 Thus, they are only affected by  $(1 - R) \cdot I_{14} \cdot \lambda_{\mu m}^2$  and not  $\Delta t$ . In contrast, the cold (Fig.4f) 470 and hot (Fig.4g) preplasma scale lengths describe the spatial extent of plasma expansion 471 and therefore depend strongly on both  $(1 - R) \cdot I_{14} \cdot \lambda_{\mu m}^2$  and  $\Delta t$ . To reflect this, the scale 472 length scaling laws are provided as contour maps across  $\Delta t$  values (Fig.4f, g), enabling 473 474 accurate estimation for a wide range of experimental timing conditions.

$$T_{e,cold}(eV) = \begin{cases} 10[(1-R)I_{14}\lambda_{\mu m}^2]^{1/6}, & (1-R)I_{14}\lambda_{\mu m}^2 \le 0.03\\ 18[(1-R)I_{14}\lambda_{\mu m}^2]^{1/3}, & (1-R)I_{14}\lambda_{\mu m}^2 > 0.03 \end{cases}$$

476  $Z^* = \begin{cases} 8[(1-R)I_{14}\lambda_{\mu m}^2]^{0.04}, & (1-R)I_{14}\lambda_{\mu m}^2 \le 0.03\\ 10[(1-R)I_{14}\lambda_{\mu m}^2]^{0.1}, & (1-R)I_{14}\lambda_{\mu m}^2 > 0.03 \end{cases}$ (10)

where  $I_{14}$  is the laser irradiance in  $10^{14}\,Wcm^{-2}$ ,  $\lambda_{\mu m}$  is the laser wavelength in  $\mu m$  and R is the material reflectivity.

Note that the scaling law for the hot preplasma electron temperature T<sub>e,hot</sub> is not developed in this paper, as a widely accepted expression already exists in literature. For completeness, this equation is presented below:

483 
$$T_{e,hot}(keV) = 1.7[(1-R)I_{14}\lambda_{\mu m}^2]^{2/3} \tag{11}$$

These scaling laws (analytical expressions or contour maps) allow to estimate preplasma conditions by simply inputting laser parameters (irradiance, wavelength and – if applicable – plasma expansion time), either by solving the formulas or by reading the appropriate values from the iso-Δt contour maps. In the cases of contour maps, if Δt falls between two iso-lines, intermediate values can be estimated by interpolation between adjacent iso-Δt curves.

In summary, these scaling laws provide an efficient and reliable way to estimate preplasma properties in both experimental and simulation contexts, enabling improved preplasma control and more accurate modeling of laser–plasma interactions—without the need to resolve the full thermal and hydrodynamic evolution.

494 Application of the controlled preplasma methodology to current HED laser systems

495

496

497

498 499 To assess the effectiveness of the proposed controlled preplasma methodology, we applied our simulation model to a series of representative experimental setups from the four HED lasers: TITAN, TPW, OMEGA EP and ORION. For each laser, we simulated the number of positrons produced under three distinct preplasma conditions: (i) no preplasma, (ii) a 15 μm controlled preplasma and (iii) a 30 μm controlled preplasma.

The results (Fig.4h) indicate a dramatic enhancement in positron yield when applying the controlled preplasma technique, particularly for systems operating below the PW regime. For instance, in TITAN-0.7ps the number of positrons increases by a factor of  $13,000\times$  (or by a factor of 4.11 in  $\log_{10}$  scale) with the 15 µm controlled preplasma and

## PDF page 15

by a factor of 28,900× (or by a factor of 4.46 in log10 scale) with the 30 μm controlled preplasma, compared to the case with no preplasma. For TITAN-2 ps the enhancements are even more pronounced, as the number of positrons increases by a factor of 48,500× (or by a factor of 4.69 in log10 scale) with the 15 μm controlled preplasma and by a factor of 128,000× (or by a factor of 5.11 in log10 scale) with the 30 μm controlled preplasma, compared to the case with no preplasma. A similar trend is observed for OMEGA EP. For example, when it operates at 1450 J, the enhancements are 155,000× (or 5.19 in log10 scale) with the 15 μm controlled preplasma and 314,000× (or 5.50 in log10 scale) with the 30 μm controlled preplasma.

 Interestingly, systems operating closer to the PW regime demonstrate a more limited increase in positron numbers. For instance, ORION operating at 100 J, despite being lower in energy, shows considerable enhancement by a factor of 1,950× (or by a factor of 3.29 in log10 scale) with the 15 μm controlled preplasma and by a factor of 4,270× (or by a factor of 3.63 in log10 scale) with the 30 μm controlled preplasma, compared to the case with no preplasma. However, when ORION operates at 500 J, closer to the PW regime (~0.5 PW), the improvements are significantly lower. The number of positrons improves only by a factor of 77× (or by a factor of 1.89 in log10 scale) with the 15 μm controlled preplasma and by a factor of 155× (or by a factor of 2.19 in log<sup>10</sup> scale) with the 30 μm controlled preplasma. A similar observation holds for TPW, which also has a power of 0.5 PW. In TPW, the enhancement is only by a factor of 42.3× (or by a factor of 1.63 in log10 scale) with the 15 μm controlled preplasma and by a factor of 83.3× (or by a factor of 1.92 in log10 scale) with the 30 μm controlled preplasma.

 These results reveal that although PW-class lasers deliver substantially more energy and generate higher-energy photons, this increase does not lead to a proportional rise in positron production via the Bethe–Heitler mechanism. This limitation stems from the flattening of the Bethe-Heitler cross-section curve at high photon energies<sup>30</sup> , indicating a saturation of the process. In contrast, PW-class lasers are more suitable for exploiting alternative mechanisms, such as nonlinear Breit-Wheeler (NBW) pair production, in which positrons emerge solely through photon–photon interactions. Therefore, from an optimization perspective, continuing to use and optimize traditional experimental setups tailored for BH pair production in the PW regime offers diminishing returns. Instead, focus should shift toward experimental configurations designed to support NBW production. In the following section, we employ our model to explore how the controlled preplasma methodology can be applied to optimize such a NBW-suitable setup within the PW regime.

*Extending the controlled preplasma methodology to PW-class lasers*

PW-class lasers10,31 are expected to enable access to strong-field quantum electrodynamic processes, including NBW pair production (γ + nγ → e⁻ + e⁺), which are not feasible with current sub-PW systems. To make use of these capabilities, we apply our controlled preplasma methodology to PW-class systems and demonstrate its impact on reducing the required laser power of the PW pulses for initiating positron generation via the NBW mechanism.

 One of the most practical experimental setups for NBW is the probe-pulse configuration15,16 , where two "counter-propagating" PW-class pulses are used. A "seed" pulse interacts with a target to generate high-energy electrons and photons. A second "probe" pulse then interacts with the photon population, initiating the NBW pair production (Fig.5a).

## PDF page 16

We propose modifying this setup by inserting a MED pulse before the seed pulse (Fig.5b). This additional pulse creates a controlled preplasma in front of the target, which leads to a higher relativistic electron temperature during the main interaction and therefore higher photon energies (Fig.5c). This directly reduces the PW-laser power required for NBW pair production (Fig.5d).

**Fig.5** | **Implementation of the controlled preplasma methodology for next-generation PW laser systems.** Panel **a** illustrates the conventional probe-pulse configuration typically used in NBW pair production experiments. In this scheme, a first "seed" pulse generates high-energy electrons and photons upon interacting with a target, while a second "probe" pulse interacts with the resulting photon population to trigger NBW pair production. However, this setup demands laser powers well beyond the reach of current PW-class systems to initiate or dominate the NBW process. To address this limitation, we propose a modified approach incorporating a controlled preplasma. Specifically, a MED laser (**b**) is employed prior to the main "seed" PW laser pulse to generate a tailored preplasma (**c**). This controlled preplasma enhances the relativistic electron temperature during the main interaction, resulting in significantly higher photon energies (**d**). As a result, the threshold laser power required for efficient NBW pair production is substantially reduced, making the process accessible with existing PW laser technology.

To quantify this effect, we use our model with the parameters of the 10 PW (2 × 5 PW) L4f ATON laser from ELI Beamlines (ELI ERIC). At the classical probe-pulse configuration, which does not involve any preplasma, NBW onset (~50 MeV photon energy<sup>30</sup>) requires 4.0 PW, while full NBW dominance (~160 MeV photon energy<sup>30</sup>) requires 26.7 PW. At the modified setup, with a 15 μm controlled preplasma, these thresholds are reduced to 0.7 PW and 3.6 PW, respectively. With a 30 μm preplasma, the required powers are further reduced to 0.6 PW and 2.4 PW. These power levels are achievable with current PW laser infrastructure. In contrast, using the standard probepulse setup without a controlled preplasma, the required powers to trigger or dominate the NBW mechanism far exceed the capabilities of today's PW-class lasers, making such experiments currently unfeasible. Therefore, the incorporation of a controlled preplasma is not only beneficial but essential for enabling NBW pair production within the existing technological limits.

### **Discussion**

Here we present a comprehensive modeling and optimization framework for laser-driven particle acceleration, focusing on the TNSA and NBW mechanisms. We begin by addressing the limitations of existing models: in the case of TNSA, current approaches show inconsistent predictive accuracy and neglect critical physical effects such as preplasma effect, radiation yield, electron attenuation, Trident pair production

<!-- lines of the running head, figures and margins, from the PDF text layer -->

Standard setup  
“Probe” PW  
laser  
“Seed” PW  
laser  
Controlled preplasma setup  
“Seed” PW  
laser  
laser  
“Seed” PW  
laser  
Controlled preplasma  
“Probe” PW  
laser  
“Probe” PW  
laser  
“Probe” PW  
laser  
“Seed” PW

## PDF page 17

- and sheath field acceleration; for NBW, available models remain entirely theoretical and unvalidated, relying on speculative initial conditions disconnected from current or near-future experimental capabilities. To overcome these limitations, we developed a unified simulation framework that fully couples heat transfer, hydrodynamic and electromagnetic field dynamics into a single, self-consistent model. Importantly, our electromagnetic module incorporates all major physical processes relevant to high- energy-density laser-matter interactions, enabling accurate and realistic modeling of the full particle acceleration mechanism.
- This unified model is validated against experimental data from four leading HED laser facilities – TITAN, TPW, OMEGA EP and ORION – achieving predictive accuracy above 95%. Building on this foundation, we introduce a new optimization strategy based on controlled preplasma formation. A sensitivity analysis identifies preplasma as the dominant factor influencing particle acceleration, prompting the development of a dual-laser approach: a MED laser shapes the controlled preplasma, followed by a HED laser that drives the main acceleration. To support experimental implementation, we derive a set of practical scaling laws that correlate laser parameters to final preplasma properties, providing a rapid and reliable design tool. We then demonstrate that controlled preplasma profiles can enhance the number of produced positrons by up to four orders of magnitude in TNSA-dominated regimes of current HED systems. Finally, we extend both the validated model and the optimization strategy to the PW regime, showing that controlled preplasma significantly reduces the threshold for NBW pair production. This suggests that pre-conditioned targets can enable NBW pair production using existing PW laser infrastructure, offering a realistic and physically grounded pathway toward experimental realization of NBW processes.
- These results open new possibilities for replicating and investigating relativistic plasma phenomena previously thought to occur only in extreme astrophysical environments. As the field moves toward PW capabilities, this approach offers not just a tool, but a tested strategy for advancing laboratory astrophysics and illuminating the mechanisms that drive some of the universe's most energetic environments.

# **References**

- 1. Genzel, R. Nobel lecture: A forty-year journey. *Reviews of Modern Physics* **94**, 020501 (2022).
- 2. Chirenti, C., Dichiara, S., Lien, A., Miller, M. C. & Preece, R. Kilohertz quasiperiodic oscillations in short gamma-ray bursts. *Nature* **613**, 253–256 (2023).
- 3. Xie, F. *et al.* Vela pulsar wind nebula X-rays are polarized to near the synchrotron limit. *Nature* **612**, 658–660 (2022).
- 4. Liu, J.-R. *et al.* Fermi detection of gamma-ray emission from the hot coronae of radio-quiet active galactic nuclei. *Nature Astronomy* **9**, 1086–1097 (2025).
- 5. Lower, M. E. *et al.* Linear to circular conversion in the polarized radio emission of a magnetar. *Nature Astronomy* **8**, 606–616 (2024).
- 6. Hawking, S. W. Particle creation by black holes. *Communications in Mathematical Physics* **43**, 199–220 (1975).
- 7. Gieles, M., Erkal, D., Antonini, F., Balbinot, E. & Peñarrubia, J. A supra- massive population of stellar-mass black holes in the globular cluster Palomar 5. *Nature Astronomy* **5**, 957–966 (2021).

## PDF page 18

- 8. Bavera, S. S. *et al.* The formation of merging black holes with masses beyond 30 M⊙ at solar metallicity. *Nature Astronomy* **7**, 1090–1097 (2023).
- 9. Serjeant, S. Observational Cosmology. *Cambridge University Press* (2010).
- 10. Mourou, G. Nobel lecture: Extreme light physics and application. *Reviews of Modern Physics* **91**, 030501 (2019).
- 11. Remington, B. A., Arnett, D., Paul, R., Drake & Takabe, H. Modeling astrophysical phenomena in the laboratory with intense lasers. *Science* **284**, 1488–1493 (1999).
- 12. Lobet, M., Davoine, X., D'Humières, E. & Gremillet, L. Generation of high- energy electron-positron pairs in the collision of a laser-accelerated electron beam with a multipetawatt laser. *Physical Review Accelerators and Beams* **20**, 043401 (2017).
- 13. Chen, H. *et al.* Relativistic positron creation using ultraintense short pulse lasers. *Physical Review Letters* **102**, 105001 (2009).
- 14. Liang, E. *et al.* High e+/e- ratio dense pair creation with 1021 W.cm-2 laser irradiating solid targets. *Scientific Reports* **5**, 13968 (2015).
- 15. Jirka, M., Klimo, O., Vranic, M., Weber, S. & Korn, G. QED cascade with 10 PW-class lasers. *Scientific Reports* **7**, 1–7 (2017).
- 16. Luo, W. *et al.* QED cascade saturation in extreme high fields. *Scientific Reports* **8**, 8400 (2018).
- 17. Alexopoulou, V. E. & Markopoulos, A. P. A critical assessment regarding two- temperature models: An investigation of the different forms of two-temperature models, the various ultrashort pulsed laser models and computational methods. *Archives of Computational Methods in Engineering* **31**, 93–123 (2023).
- 18. Shapiro, A. H. The dynamics and thermodynamics of compressible fluid flow. *John Wiley & Sons* (1953).
- 19. Takabe, H. The physics of laser plasmas and applications Volume 2: Fluid models and atomic physics of plasmas. *Springer* (2004).
- 20. Drake, R. High-energy-density physics: Fundementals, inertial fusion and experimental astrophysics. *Springer-Verlag Berlin Heidelberg* (2005).
- 21. Alexopoulou, V. E. & Markopoulos, A. P. An advanced methodology for the development of highly accurate two temperature models (TTMs) to describe the material irradiation by an ultrashort laser. *Optics and Laser Technology* **177**, 111062 (2024).
- 22. Lyon, S. & Johnson, J. Sesame: the Los Alamos National Laboratory equation of state database. *LA-UR-92-3407 (Los Alamos National Laboratory, 1992); SESAME 2700*.
- 23. Sawada, H. *et al.* Investigation of fast-electron-induced K α x rays in laser- produced blow-off plasma. *Physical Review E - Statistical, Nonlinear, and Soft Matter Physics* **89**, 033105 (2014).
- 24. Chen, H. *et al.* Scaling the yield of laser-driven electron-positron jets to laboratory astrophysical applications. *Physical Review Letters* **114**, 215001 (2015).

## PDF page 19

- Waxer, L. J. et al. High-Energy Petawatt Capability for the Omega Laser.
   Optics and Photonics News 16, 30 (2005).
- Dorrer, C. Temporal contrast diagnostics deployed on OMEGA EP. University
   of Rochester, Laboratory for Laser Energetics, Omega Laser Facility Users'
   Group Workshop, 28-30 April 2010.
- 581 27. Jiang, S. *et al.* Enhancing positron production using front surface target structures. *Applied Physics Letters* **118**, 094101 (2021).
- Hopps, N. *et al.* Overview of laser systems for the Orion facility at the AWE. *Applied Optics* **52**, 3597–3607 (2013).
- Simpson, R. A. *et al.* Scaling of laser-driven electron and proton acceleration as a function of laser pulse duration, energy, and intensity in the multi-picosecond regime. *Physics of Plasmas* **28**, 013108 (2021).
- 688 30. Chen, H. & Fiuza, F. Perspectives on relativistic electron-positron pair plasma 689 experiments of astrophysical relevance using high-power lasers. *Physics of Plasmas* **30**, 020601 (2023).
- Danson, C. N. et al. Petawatt and exawatt class lasers worldwide. High Power
   Laser Science and Engineering 7, e54 (2019).

## Methods

693

694

- The full simulation framework presented here has been developed in MATLAB
- 696 R2021a. This simulation framework involves three unified models a heat transfer
- 697 model, a hydrodynamic model and an electromagnetic model. The fundamental
- 698 equations used in each of these models are given in the main part of this paper in
- 699 eq.(1)-(8). Here, some more details on solving eq.(1)-(8) are given.
- 700 Heat transfer model
- 701 To solve the two-temperature model described in eq.(1), both electron and lattice
- thermophysical properties must be specified. The lattice heat capacity C<sub>i</sub> and thermal
- 703 conductivity k<sub>i</sub> are well-characterized in the literature and are interpolated from
- temperature-dependent tabulated data<sup>32</sup>. On the other hand, the electron-lattice coupling
- 705 factor G, the electron heat capacity C<sub>e</sub> and electron thermal conductivity k<sub>e</sub> can be
- estimated for Au using the following expressions, respectively<sup>21</sup>:

707 
$$G = G_{rt}[(A_e/B_t)(T_e + T_i) + 1] \tag{12}$$

708 
$$C_e = B_e T_e \tag{13}$$

709 
$$k_e = \frac{k_i (\theta_e^2 + 0.16)^{1.25} (\theta_e + 0.44) \theta_e}{(\theta_e^2 + 0.092)^{0.5} (\theta_e^2 + \beta \theta_i)} \tag{14}$$

- 710 where G<sub>rt</sub> is the electron-lattice coupling factor, estimated at room temperature
- conditions,  $A_c$  and  $B_l$  are material constants related to electron relaxation time,  $B_c$  is the
- 712 coefficient of electron heat capacity,  $\beta$  is the electron thermal conductivity material
- constant and  $\theta_e$  and  $\theta_i$  are dimensionless electron and lattice temperatures defined as  $\theta_e$
- 714 =  $T_e/T_F$  and  $\theta_i = T_i/T_F$ , with  $T_F$  the Fermi temperature. For Au, the specific values used
- 715 are:  $G_{rt} = 2.6 \cdot 10^{16} \text{ Wm}^{-3} \text{K}^{-1}$ ,  $A_e = 1.22 \cdot 10^7 \text{ K}^{-2} \text{s}^{-1}$ ,  $B_l = 1.23 \cdot 10^{11} \text{ K}^{-1} \text{s}^{-1}$ ,  $B_e = 70$
- 716 Jm<sup>-3</sup>K<sup>-2</sup>,  $\beta = 0.16$  and T<sub>F</sub> = 6.42 · 10<sup>4</sup> K.

## PDF page 20

- 717 Hydrodynamic model
- 718 Material ablation
- 719 Material ablation in the form of spallation, explosive boiling and fragmentation arises
- 720 from non-equilibrium heating induced by intense laser irradiation. The ablation depth
- 721 is estimated as <sup>19</sup>:

722 
$$d_{ablation} = \int_0^\infty u_2(t) dt \tag{15}$$

- where  $u_2$  is the particle velocity corresponding to the post-shock state ( $\rho_2$ ,  $T_2$ ,  $P_2$ ,
- 724 e<sub>internal,2</sub>). This state is determined by the intersection of the Rayleigh line with the
- 725 Rankine–Hugoniot curve<sup>18</sup>.
- The Rayleigh line represents the actual shock path for a given physical system and is
- 727 defined as 19:

728 
$$P_2 - P_1 = u_s^2 \left( \rho_1 - \frac{\rho_1^2}{\rho_2} \right) \tag{16}$$

- 729 where  $u_s$  is the shock wave velocity.
- 730 The Rankine-Hugoniot curve<sup>33,34</sup> provides the set of all thermodynamic states
- accessible via shock compression and is derived by solving eq.(2)-(4), closed with the
- 732 SESAME EOS. To construct this curve numerically, the following procedure is
- employed<sup>35</sup>: starting from known initial conditions ( $\rho_1$ ,  $T_1$ ,  $P_1$ , e<sub>internal</sub>,  $u_1$ ), density and
- temperature pairs from the SESAME EOS table are used to extract the Helmholtz free
- energy. From this, the corresponding internal energy and pressure are calculated. A
- 736 given state  $(\rho_2,T_2)$  lies on the Rankine-Hugoniot curve if it satisfies the energy
- 737 conservation relation:

738 
$$e_{\text{internal},2} - e_{\text{internal},1} = \frac{1}{2} (P_2 + P_1) \left( \frac{1}{\rho_1} - \frac{1}{\rho_2} \right) \tag{17}$$

- 739 within a defined numerical tolerance. Once validated, the corresponding particle
- velocity is computed from the conservation equations. Repeating this process across
- 741 the EOS table allows construction of the Rankine–Hugoniot curve in forms such as
- 742 pressure-density and pressure-particle velocity plots, enabling intersection analysis
- with the Rayleigh line and evaluation of shock-induced ablation characteristics.
- 744 Preplasma expansion
- After shock formation, a rarefaction wave emerges within the target, decompressing the
- material<sup>36</sup>. This wave follows an approximately isentropic path<sup>18</sup> and propagates faster
- than the initial shock, eventually overtaking and dissipating it. This decompresses the
- surface layer, setting the stage for preplasma formation<sup>20</sup>. Simultaneously, laser heating
- 749 ionizes this surface layer, creating preplasma characterized by strong electron-ion
- 750 nonequilibrium.
- 751 The expansion of the preplasma into vacuum<sup>37</sup> is governed by ambipolar diffusion: fast,
- quasi-isothermal electrons escape first, establishing an electric field that drags ions to
- 753 maintain quasi-neutrality<sup>38</sup>. In plasmas with distinct hot and cold electron populations,
- 754 the ambipolar field evolves dynamically: cold electrons dominate early ion
- acceleration, while hot electrons shape the expansion at later times <sup>19</sup>.
- 756 Together, the rarefaction wave (defining the decompressed mass) and ambipolar
- 757 diffusion (governing expansion distance) determine the spatial and thermal
- 758 characteristics of both hot and cold preplasmas.

## PDF page 21

The preplasma expansion range is calculated for each population (hot or cold) via<sup>20</sup>: 759

$$760 L_{\text{preplasma}} = \int_{\omega_i^{-1}}^{\Delta t} v_i(t) dt (18)$$

where  $\omega_i$  is the ion plasma frequency: 761

$$762 \qquad \omega_{i} = \sqrt{Z^{*} \frac{e_{charge}^{2} n_{i,0}}{\varepsilon_{0} m_{i}}} \tag{19}$$

and  $v_i(t)$  is the ion velocity obtained from a self-similar solution<sup>37</sup> of the hydrodynamic 763

equations [eq.(2)-(4)]: 764

$$v_i = 2c_s \ln(\omega_i t) \tag{20}$$

- Temperatures (T<sub>e,preplasma</sub>) are calculated differently for the hot and cold preplasma. For 766
- hot preplasma, temperature is estimated by a standard scaling law, given in eq.(11), 767
- from which we are then able to estimate the sound speed of hot preplasma by its 768
- definition<sup>20</sup>: 769

$$770 c_s = \sqrt{Z^* \frac{T_{e,preplasma}}{m_i}} (21)$$

- On the other hand, for cold preplasma electron temperature we first calculate its sound speed, according to the MacQueen relationship<sup>39,40</sup>, given in eq.(22) and then we use 771
- 772
- this sound speed to calculate cold preplasma electron temperature by its definition in 773
- 774

775 
$$c_s(km/s) = c_{s,0}^{-1/2} [c_{s,0} + (S - 1)u_2] \sqrt{c_{s,0} + 2Su_2 - \frac{\gamma_G Su_2^2}{c_{s,0} + Su_2}} \tag{22}$$

- where  $c_{s,0}$  is the sound speed at the solid material, S is a material-related dimensionless 776
- shock parameter (for Au, S = 1.521) and  $\gamma_G$  is the Grüneisen parameter. 777
- Finally, the ionization state Z\* of the preplasma is estimated by the Coronal Equilibrium 778
- Model (CEM)<sup>41</sup>, as a function of the cold preplasma electron temperature. 779
- 780 Electromagnetic model
- Superponderomotive effect 781
- When the main HED laser pulse arrives, it interacts with the preplasma and accelerates 782
- its electrons to relativistic energies via the superponderomotive effect. The resulting 783
- relativistic electron temperature is estimated by 42: 784

785 
$$T_{e,relativistic}(MeV) = 0.34 (I_{18} \lambda_{\mu m}^2)^{0.55} \tau_{ps}^{0.27} L_{cold,\mu m}^{0.32} \tag{23}$$

- where  $I_{18}$  is the main pulse irradiance in units of  $10^{18}$  Wcm<sup>-2</sup>,  $\tau_{ps}$  is the main pulse 786
- duration in picoseconds and  $L_{cold,\mu m}$  is the cold preplasma scale length in microns. 787
- Electron scattering 788
- During propagation through the target, relativistic electrons undergo multiple Coulomb 789
- scattering with atoms and other electrons, leading to angular divergence and energy 790
- loss. The angular distribution depends on foil thickness: for thin targets 791
- $(d \le (1/3)d_e^{CSDA length})$ , scattering follows a Gaussian-like profile<sup>43</sup> (Bethe-Molière 792
- theory), while for thicker foils, a cosine distribution<sup>44,45</sup> applies. The general form is: 793

## PDF page 22

794 
$$f(\theta) = \begin{cases} (2e^{-\theta^2/\chi_c^2}B)\sqrt{\theta/\sin\theta}, & d \le (1/3)d_e^{CSDA\ length} \\ 0.23(0.717 + \cos\theta)\cos\theta, & d > (1/3)d_e^{CSDA\ length} \end{cases} \tag{24}$$

where  $d_e^{CSDA length} = d_e^{CSDA range}/\rho$  is the Continuous Slowing Down Approximation<sup>46</sup>

796 (CSDA) range d<sub>e</sub><sup>CSDA range</sup>(g cm<sup>-2</sup>) of electrons, converted in length units and:

$$9 = \frac{\theta}{\chi_{c}\sqrt{B}} \tag{25}$$

798 B-lnB = 
$$\ln(\chi^2/\chi^2_{1}) \tag{26}$$

799 
$$\chi_{a'}^2 = 1.167 (1.13 + 3.76a_1^2) \lambda_{\text{Broglie}}^2 / a_2^2 \tag{27}$$

$$\lambda_{\text{Broglie}} = \hbar/p_{\text{e}} \text{ (de Broglie wavelength)} \tag{28}$$

801 
$$a_1 = Ze^2/(4\pi\epsilon_0\hbar\beta c) \tag{29}$$

802 
$$\beta = v_{driff}/c \tag{30}$$

803 
$$a_2 = 0.885 a_B Z^{-1/3} \tag{31}$$

- where a<sub>B</sub> is the Bohr radius, Z is material's atomic number, p<sub>e</sub> is the electron
- momentum, v<sub>drift</sub> is the electron drift velocity, c is the speed of light and ħ is the reduced
- 806 Planck constant.
- 807 Electron energy losses due to collisions are described by:

808 
$$dT_{e,relativistic}/dz = -\rho P_{e,stopping}^{total} (T_{e,relativistic}) \tag{32}$$

- where P<sup>total</sup><sub>e,stopping</sub> is the total stopping power and includes both collisional and radiative
- 810 losses.
- 811 Pair production
- These relativistic electrons can generate electron-positron pairs primarily via the Bethe-
- Heitler (BH) process and, to a lesser extent, the Trident process. The total number of
- positrons escaping the target is estimated by<sup>47</sup>:

815 
$$N_{p,escape} = (1 - C_R)N_{e,front} \left[\frac{d_p}{d_p + d}\right] \left(w_e + \frac{w_{\gamma}d}{d_{\gamma}}\right) \tag{33}$$

- where N<sub>e,front</sub> is the total number of relativistic electrons accelerated by the laser, C<sub>R</sub> is
- 817 the reflux coefficient and  $d_p$  and  $d_y$  are average positron and photon path lengths,
- respectively. Photon attenuation length  $d_{\gamma}$  is<sup>20</sup>:

819 
$$d_{\gamma} = 1/\rho \sigma_{atot}(E_{\gamma}) \tag{34}$$

where  $\sigma_{atot}$  (cm<sup>2</sup>/g) is the photon total attenuation cross-section, which depends on

821 photon energy  $E_{\gamma}$ , given by:

822 
$$E_v = Y_R T_e \tag{35}$$

- 823 in which  $Y_R$  is the radiation yield.
- Positron path length d<sub>p</sub> is approximated by the CSDA range, assuming low-energy
- 825 positron annihilation<sup>48,49</sup>.
- Pair production probabilities by a photon  $(w_{\gamma})$  and by an electron  $(w_{e})$  are  $^{47}$ :

827 
$$w_{\gamma} = w_{\gamma}^{\infty} \left( 1 - e^{\sigma_{\text{atot}} n_{i} d} \right)$$

<!-- lines of the running head, figures and margins, from the PDF text layer -->

(2e−ϑ /χ2c B)√θ/sinθ, d ≤ (1/3)dCSDA  
0.23(0.717 + cosθ)cosθ, d \\> (1/3)dCSDA  
= dCSDA  
dγ = 1/ρσatot ൫Eγ ൯  
σatot ni d

## PDF page 23

828 
$$w_{e} = \int_{2m_{e}c^{2}}^{T_{e}} (\sigma_{e^{-} \rightarrow 2e^{-}e^{+}}) n_{i} [-\rho P_{e,\text{stopping}}^{\text{collisional}}(T_{e})] dT_{e} \tag{37}$$

- where  $w_{\gamma}^{\infty}$  is the probability of pair production by a photon at infinity thickness foil,
- P<sub>e,stopping</sub> is the collisional-only electron stopping power and  $\sigma_{e^- \to 2e^-e^+}$  is the Trident
- 831 cross-section:

832 
$$\sigma_{e^- \to 2e^-e^+} = \frac{28\pi Z^2 r_e^2 a^2}{27} \ln^3 \left(\frac{T_e}{m_e c^2}\right) \tag{38}$$

- where  $r_e$  is the classical electron radius and a = 1/137 is the fine structure constant.
- Parameters  $\sigma_{atot}$  and  $w_{\gamma}^{\infty}$  are interpolated from XCOM database<sup>50</sup> (for Au), whereas
- Ptotal e,stopping, Pe,stopping and CSDA ranges are interpolated from ESTAR database (for Au)
- from National Institute of Standards and Technology (NIST).
- 837 Sheath electric field
- When electrons exit the rear side of the foil, charge separation creates a sheath electric
- field. Most electrons are decelerated and reflux, while positrons are accelerated. The
- sheath field decays exponentially, so positron energy gain is greatest near the ion front.
- 841 According to Mora's model<sup>52</sup>:

842 
$$E_{front} = \sqrt{\frac{2n_{e,rear}k_BT_{e,rear}}{e\epsilon_0(1 + \tau_{norm}^2)}} \tag{39}$$

$$z_{\text{front}} = 2\sqrt{2e} \lambda_{\text{D,rear}} \left[\tau_{\text{norm}} \ln \left(\tau_{\text{norm}} + \sqrt{1 + \tau_{\text{norm}}^2}\right) - \sqrt{1 + \tau_{\text{norm}}^2} + 1\right] \tag{40}$$

- where  $\lambda_{D,rear} = \sqrt{\epsilon_0 k_B T_{e,rear}/(e_{charge}^2 n_{e,rear})}$  rear-side Debye length. The normalized
- 845 acceleration time is $^{53}$ :

846 
$$\tau_{\text{norm}} = \frac{\omega_{i,\text{rear}}\tau}{2e}, \text{ with } \tau_{\text{acc}} = \sqrt{t_p^2 + \tau_{\text{expansion}}^2 + \left(\frac{r_{\text{beam}}}{v_{\text{drift}}}\right)^2} \tag{41}$$

- where  $\omega_{pi,rear}$  is the rear-side plasma ion frequency, estimated similarly to eq.(4) and  $\tau$
- is the time counter, which starts when sheath field initiates, thus  $0 \le \tau \le \tau_{acc}$ , with:

849 
$$\tau_{acc} = \sqrt{t_p^2 + \tau_{expansion}^2 + (r_{beam}/v_{drift})^2} \tag{42}$$

- where  $\tau_{expansion} = 6/\omega_{i \, rear}$  is the plasma expansion time and  $\omega_{i,rear}$  is the ion plasma
- 851 frequency at the rear side.
- 852 Validation procedure
- 853 To evaluate the predictive accuracy of our simulation framework, we compare our
- 854 model's results against published experimental data from four lasers. The laser
- parameters, from those four lasers, used for the validation of our model are summarized
- in the Table 1 for reference.
- In Fig.2c-e, black bars denote the experimentally measured ranges, red circles represent
- 858 the results of our unified model and blue diamonds correspond to predictions from
- previously published models.
- A prediction is considered totally accurate (0% error) if it falls within the experimental
- uncertainty range (i.e., within the upper and lower bounds of the black bars). If the
- model result lies outside this range, the relative error is computed with respect to the

<!-- lines of the running head, figures and margins, from the PDF text layer -->

we = ∫2me c2 (σe-→2e-e+ )ni [−ρPcollisional  
collisional  
τnorm =

## PDF page 24

nearest bound (upper or lower) of the experimental interval. This method reflects a conservative and physically justified approach to assessing model performance, particularly in HED systems where experimental uncertainties are often significant. This error estimation strategy allows for a clear and fair comparison of our model's predictive capability against both experimental results and alternative models.

**Table 1 | Laser parameters.**

|                     | TITAN13,23         | TPW14    | OMEGA EP24–27                                                  | ORION24,28                                                     |
|---------------------|--------------------|----------|----------------------------------------------------------------|----------------------------------------------------------------|
| Wavelength (nm)     | 1054               | 1057     | 1053                                                           | 1054                                                           |
| Beam diameter (μm)  | 8                  | 5        | 8                                                              | 7                                                              |
| Pulse duration (ps) | 0.7, 2             | 0.14     | 10                                                             | 0.5                                                            |
| Energy (J)          | 126                | 140      | 550, 850, 1000, 1250,<br>1450                                  | 100, 200, 300, 400,<br>500                                     |
| Irradiance (Wcm−2)  | 1.8∙1020, 6.3∙1019 | 1.8∙1020 | 6.2∙1019, 9.6∙1019<br>,<br>1.1∙1020, 1.4∙1020<br>,<br>1.6∙1020 | 2.6∙1020, 5.1∙1020<br>,<br>7.6∙1020, 1.1∙1021<br>,<br>1.3∙1021 |
| Power (TW)          | 90.5, 31.5         | 500      | 27.5, 42.5, 50, 62.5,<br>72.5                                  | 100, 200, 300, 400,<br>500                                     |
| Contrast            | 10−5               | 5∙10−7   | 2∙10−6                                                         | 10−8                                                           |
| Δt (ns)             | 1.7, 0.2           | 0.027    | 0.1                                                            | 3                                                              |

# Reflux coefficient calibration

 Our model is initially validated against experimental data without requiring prior knowledge of the reflux coefficient. Key validation metrics – including preplasma scale length, relativistic electron temperature, positron energy and positron yield – are unaffected by reflux. This is because none of these quantities are directly influenced by reflux: preplasma expansion completes before electron reflux begins, and the energy of escaping electrons and positrons remains largely unchanged during reflux cycles, as shown in previous studies<sup>54</sup> . Moreover, the formulation used to calculate positron yield (rate of positrons to electrons that escape the target) simplifies the role of the reflux coefficient [see eq.(33)], enabling reliable comparison with experimental results even without specifying its exact value.

 Building on this foundation, we introduce fine-tuning of the reflux coefficient to extend the model's capabilities to estimate additional quantities – specifically, the number of electrons and positrons escaping the rear side of the target. Electron reflux occurs when electrons lack sufficient energy to overcome the sheath electric field and are reflected back into the target. This reduces the number of electrons escaping, while also influencing the number of positrons detected. Although positrons themselves are not reflected, they are only effectively produced when generated near the rear side of the target, where the sheath field can separate them from their parent electrons. In contrast, positrons created deeper in the foil are likely to be annihilated before escaping due to lack of separation. Thus, while reflux directly impacts escaping electrons, it also indirectly affects positron escape54–56 .

 Because positron data are more widely reported in the literature – owing to the experimental ease of detecting positrons with minimum background noise48,57,58 – we fine-tune the reflux coefficient using positron measurements<sup>24</sup> . From this fine-tuning, we derive a practical scaling law that relates the reflux coefficient to the laser irradiance, enabling its estimation in future studies without further calibration. The resulting irradiance-dependent formula is presented below:

## PDF page 25

898 
$$C_{R} = \begin{cases} 0.980 (I_{20} \lambda_{\mu m}^{2})^{0.05}, & I_{20} \lambda_{\mu m}^{2} \le 0.65 \\ 0.994 (I_{20} \lambda_{\mu m}^{2})^{0.003}, & 0.65 < I_{20} \lambda_{\mu m}^{2} \le 5 \\ 0.999, & I_{20} \lambda_{\mu m}^{2} > 5 \end{cases} \tag{43}$$

where  $I_{20}$  is the main pulse irradiance in units of  $10^{20}$  Wcm<sup>-2</sup>. 899

900

#### Data availability 901

- All the raw data that support the plots and the other findings of this study are available 902 903 from the corresponding author upon reasonable request.
- **Code availability** 904
- 905 MATLAB-code developed in this manuscript is available in code ocean
- 906 (https://codeocean.com/capsule/9024370/tree) under the version 3 of GNU General
- Public License (GNU GPLv3). Currently, it is under private mode and it will become 907
- publicly available during acceptance of the manuscript. 908

909

910

# **References (Methods)**

- 32. 911 Mills, K. C. Recommended Values of Thermophysical Properties for Selected Commercial Alloys. Woodhead Publishing (2002). 912
- 33. Rankine, W. J. M. On the thermodynamic theory of waves of finite longitudinal 913 disturbance. Philosophical Transactions of the Royal Society of London 160. 914

915 277-288 (1870).

- 34. Hugoniot, H. Mémoire sur la propagation des mouvements dans les corps et 916 917 spécialement dans les gaz parfaits (première partie). Journal de l'École Polytechnique 57, 3–97 (1887). 918
- 919 35. Pimentel, D. A. EOSPAC user's manual: Version 6.5. LA-UR-21-21243 (Los Alamos National Laboratory, 2022). 920
- 921 36. Landau, L. & Lifshitz, E. Fluid mechanics. Pergamon Press (1987).
- 37. Samir, U., Wright, K. H. & Stone, N. H. The expansion of a plasma into a 922
- 923 vacuum: Basic phenomena and processes and applications to space plasma physics. *Reviews of Geophysics* **21**, 1631–1646 (1983).
- 924
- 38. Denavit, J. Collisionless plasma expansion into a vacuum. *Physics of Fluids* 22. 925 1384-1392 (1979). 926
- 39. McQueen, R. G., Marsh, S. P. & Fritz, J. N. Hugoniot equation of state of 927 twelve rocks. Journal of Geophysical Research 72, 4999–5036 (1967). 928
- 40. Cottet, F. & Romain, J. P. Formation and decay of laser-generated shock 929 waves. Physical Review A 25, 576–579 (1982). 930
- 41. Peterson, R. R., Haynes, D. A., Golovkin, I. E. & Moses, G. A. Inertial fusion 931 energy target output and chamber response: Calculations and experiments. 932
- Physics of Plasmas 9, 2287–2292 (2002). 933
- Rusby, D. R. et al. Review and meta-analysis of electron temperatures from 934 42. high-intensity laser-solid interactions. *Physics of Plasmas* **31**, 040503 (2024). 935

## PDF page 26

- 43. Roth, M. & Schollmeier, M. Ion acceleration Target normal sheath
- acceleration (CERN Yellow Reports). *Proceedings of the CAS-CERN*
- *Accelerator School: Plasma Wake Acceleration, Geneva, Switzerland* (2016).
- 44. Bethe, Η. Α., Rose, M. E. & Smith, L. P. The multiple scattering of electrons. *American Philosophical Society* **78**, 573–585 (1938).
- 45. Shreve, D. C. & Lonergan, J. A. Electron transport and space shielding (NASA CR-SAI 71-559-LJ). *NASA Technical Reports* (1971).
- 46. ICRU. Stopping powers for electrons and positrons (ICRU Report 37). *International Commission on Radiation Units and Measurements* (1984).
- 47. Gryaznykh, D. A., Kandiev, Y. Z. & Lykov, V. A. Estimates of electron- positron pair production in the interaction of high-power laser radiation with high-Z-targets. *JETP Letters* **67**, 239–244 (1998).
- 48. Anderson, C. D. The Apparent Existence of Easily Deflectable Positives. *Science* **76**, 238–239 (1932).
- 49. Mitroy, J. & Ivanov, I. A. Semiempirical model of positron scattering and annihilation. *Physical Review A - Atomic, Molecular, and Optical Physics* **65**, 15 (2002).
- 50. Berger, M. J. *et al.* XCOM: Photon Cross Section Database (version 1.5) (2010). *National Institute of Standards and Technology, Gaithersburg, MD. [Online] Available: http://physics.nist.gov/xcom [2024, October 14].*
- 51. Berger, M. J., Coursey, J. S., Zucker, D. S. & Chang, J. ESTAR, PSTAR, and ASTAR: Computer Programs for Calculating Stopping-Power and Range Tables for Electrons, Protons, and Helium Ions (version 2.0.1) (2017). *National Institute of Standards and Technology, Gaithersburg, MD. [Online] Available: http://physics.nist.gov/Star [2024, October 14].*
- 52. Mora, P. Plasma expansion into a vacuum. *Physical Review Letters* **90**, 185002 (2003).
- 53. Brenner, C. M., McKenna, P. & Neely, D. Modelling the effect of laser focal spot size on sheath- accelerated protons in intense laser-foil interactions. *Plasma Physics and Controlled Fusion* **56**, 084003 (2014).
- 54. Rusby, D. R. *et al.* Effect of rear surface fields on hot, refluxing and escaping electron populations via numerical simulations. *High Power Laser Science and Engineering* **7**, e45 (2019).
- 55. Myatt, J. *et al.* High-intensity laser interactions with mass-limited solid targets and implications for fast-ignition experiments on OMEGA EP. *Physics of Plasmas* **14**, 056301 (2007).
- 56. Green, J. S. *et al.* Time-resolved measurements of fast electron recirculation for relativistically intense femtosecond scale laser-plasma interactions. *Scientific Reports* **8**, 4525 (2018).
- 57. Dirac, P. A. M. Nobel Lecture: Theory of electrons and positrons. *From Nobel Lectures, Physics 1922-1941, Elsevier Publishing Company, Amsterdam,* 320– 325 (1965).

## PDF page 27

*Amsterdam,* 366–376 (1965). **Author information** Contributions V. E. Alexopoulou developed the model, the MATLAB-code and the scaling laws, analysed results, conceived and developed the controlled-preplasma methodology, wrote the manuscript. A. P. Markopoulos had the general supervision of the project. Corresponding author Please address all correspondence concerning this manuscript to V. E. Alexopoulou at valexopoulou@mail.ntua.gr **Ethics declarations** Competing interests None of the authors have any conflicts of interest to disclose concerning this study. 

 58. Anderson, C. D. Nobel Lecture: The production and properties of positrons. *From Nobel Lectures, Physics 1922-1941, Elsevier Publishing Company,*
