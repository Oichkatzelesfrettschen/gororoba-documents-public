Source: https://doi.org/10.1007/s11831-023-09974-1
PDF sha256: ecdb7e244ab8e1c174e164a8b652b2dad3c88e4d1a509149efc5bbcfe4c77139
License: CC-BY-4.0

# Transcription of alexopoulou_markopoulos_2024_critical_assessment_two_temperature_models.pdf

Transcription of `alexopoulou_markopoulos_2024_critical_assessment_two_temperature_models.pdf` in this directory, 31 pages; each `## PDF page` heading marks a page of the PDF.

Method: Marker 1.10.2 (surya-ocr 0.17.1 on CUDA) over the whole PDF; formulas are LaTeX between `$` signs. Display equations are machine output, so the PDF is the authority for every quotation. The earlier transcription is in this file's history.

Second engine: Marker with pdftotext lines read pages 4, 6, 8, 12-14, 16, 18-19, 25, 27, 29-31, replacing a first OCR reading that looped, came back empty or read a turned page as rendered. These pages are machine output and were not compared against their page images.

## PDF page 1

#### **REVIEW ARTICLE**

# **A Critical Assessment Regarding Two‑Temperature Models: An Investigation of the Diferent Forms of Two‑Temperature Models, the Various Ultrashort Pulsed Laser Models and Computational Methods**

**Vasiliki E. Alexopoulou1 · Angelos P. Markopoulos[1](http://orcid.org/0000-0002-3754-5202)**

Received: 29 November 2022 / Accepted: 2 July 2023 / Published online: 31 August 2023 © The Author(s) 2023

#### **Abstract**

Nowadays, lasers are used in a wide variety of manufacturing processes, such as cutting, sintering and welding. The evolution of laser technologies has led to the creation of ultrashort pulsed lasers, with a pulse duration below 10 ps, which have the ability, on the contrary with the conventional lasers, to stimulate separately the electrons and the lattice. Thus, two different temperatures, the electron temperature and the lattice temperature appear. This cannot be described by the classical Fourier heat equations and thus the Two-Temperature Model (TTM) has been proposed. In the TTM, a heat equation that describes the electron temperature is conjugated with a heat equation that describes the lattice temperature. Except from the correct implementation of the heat equations, other factors that should be taken into consideration during the development of the TTM simulation are the correct and accurate modelling of the ultrashort pulsed laser and the appropriate selection of the computational method regarding the targets of each specifc study. The aim of this review paper is not only to present the current literature regarding the diferent TTMs, ultrashort pulsed laser models and computational methods, but also to create mind maps that will help the researcher to choose the most appropriate TTM and computational method regarding the targets of each specifc study. Moreover, in this review paper, recommendations for future work are given, regarding the more accurate and realistic modelling of the laser source.

# **1 Introduction**

Laser Beam Machining (LBM) is a hot topic, nowadays, into the Mechanical Engineering world, as it includes many advanced manufacturing processes, such as laser cutting, laser drilling, laser marking, laser welding, laser sintering and laser heat treatment. The implementation of lasers into manufacturing processes is crucial, as strict design requirements and complex shapes can be achieved for a wide variety of materials, which is not so easily achievable with conventional machining [[1\]](#page-27-0). A laser, which is the acronym for "Light Amplifcation by Stimulated Emission of Radiation", is a device in which stimulated emission of electromagnetic radiation takes place, which leads to optical amplifcation

The laser beam formation is based on the stimulated emission phenomenon. Specifcally, the energy pumping source supplies the gain medium with energy. This energy is absorbed by the gain medium particles and thus they jump from their ground state to an excited state, which is in a higher energy level. During the return of each particle into its ground state, a photon is emitted, which then stimulates another particle. Gradually, by this process, the number of particles at excited state becomes bigger than the number

and eventually to the emission of light. Lasers' most important property is their ability to emit spatially and temporally coherent light. Spatial coherence allows laser beams to stay focused to a tight spot, whereas temporal coherence allows lasers to stay narrow over great distances [[2](#page-27-1)]. Lasers are complex devices which consist of many diferent parts, such as the energy pumping source, the gain medium, which is included into the optical cavity, the optical cavity, which includes two mirrors in between of which the photons are refected till they achieve the desired intensity and the output coupler (Fig. [1\)](#page-1-0).

<sup>\*</sup> Angelos P. Markopoulos amark@mail.ntua.gr

<sup>1</sup> School of Mechanical Engineering, Section of Manufacturing Technology, National Technical University of Athens, Heroon Polytechniou 9, 15780 Athens, Greece

## PDF page 2

**Fig. 1** A basic laser device

of particles at ground state and thus population inversion is achieved. With population inversion, when the laser beam penetrates the gain medium, it has a much higher possibility to lead to stimulated photons emission than to stimulated photons absorption and thus beam amplifcation is achieved. When the laser beam comes out of the output coupler to the environment, its light intensity has a Gaussian distribution, which is perpendicular to the direction of the laser beam [\[3](#page-28-0)].

Lasers are operating in either continuous or pulsed mode. In Continuous-Wave (CW) lasers, their beam output power is constant over time, whereas in pulsed lasers, the output power appears as pulses of some duration that are repeated periodically. Pulse durations may range from some milliseconds (conventional pulsed lasers) to some nanoseconds (short pulsed lasers) down to some picoseconds or femtoseconds (ultrashort pulsed lasers) [[4](#page-28-1)]. From all these laser types, the current review paper focuses on the modeling of the ultrashort laser irradiation on metallic surfaces. In order to understand the importance of ultrashort lasers, they are compared to the conventional and short pulsed lasers. In conventional and short pulsed lasers, laser pulse duration is higher than both the electron and the lattice relaxation times, so both electrons and the lattice are stimulated together by each laser pulse. On the other hand, at ultrashort lasers pulse duration is higher than the electron relaxation time, but lower than the lattice relaxation time. Thus, in ultrashort lasers, only electrons are stimulated by the laser pulse and increase their temperature. After a temporal delay and due to the interactions of the stimulated electrons with the lattice, the lattice particles are also stimulated and start to increase their temperature. For this reason, in ultrashort laser irradiation, two diferent temperatures are appeared, the electron temperature and the lattice temperature [[5\]](#page-28-2). For this reason, the classical Fourier heat transfer models are not appropriate to simulate the irradiation of ultrashort lasers. So, in order to simulate the irradiation of the ultrashort lasers, the Two-Temperature Models (TTMs) have been proposed in the literature. According to the simplest form of TTM (parabolic TTM), two diferent Fourier heat equations are used. The one describes the electron temperature and the other describes the lattice temperature. These two equations are conjugated by an electron–phonon coupling factor [[6](#page-28-3)]. However, more complex, but also more accurate TTMS have been proposed that include the electron relaxation time (hyperbolic TTM), the lattice relaxation time (dual hyperbolic TTM), the electron drift velocity (Semiclassical TTM) and only macroscopical parameters (dual-phase lag model) [\[7\]](#page-28-4).

Furthermore, a very important factor that should be taken into consideration when building the TTM simulations is the modeling of the ultrashort pulsed laser source. Pulsed lasers are described mathematically via spatial and temporal distributions. The laser spot is, usually, described by a Gaussian distribution regarding the x and y-axis and by a uniform distribution that follows the Beer-Lambert law regarding the z-axis. On the other hand, for the temporal description of the laser irradiation, a variety of distributions have been proposed, such as the rectangular distribution, the Gaussian distribution, the hyperbolic secant distribution and the Lorentzian distribution [[8](#page-28-5)].

Finally, a signifcant parameter for all the simulations is the computational method used. In literature, analytical methods, Finite Diference Method (FDM), Finite Element Method (FEM), Finite Volume Method (FVM), Meshless Methods (MM), Molecular Dynamics (MD) and Artifcial Neural Networks (ANN) have been used to solve the TTM equations and estimate the electron and lattice temperatures [[9\]](#page-28-6). All these computational methods have their advantages and disadvantages regarding the targets of each study.

The aims of the current review paper are the following:

- Presentation, analysis and comparison of all the basic TTMs appeared in the literature (parabolic TTM, hyperbolic TTM, dual hyperbolic TTM, semiclassical TTM, dual-phase lag model) that describe the irradiation of metallic surfaces by ultrashort pulsed lasers.
- Presentation, analysis and comparison of a variety of ultrashort pulsed laser models (rectangular distribution, Gaussian distribution, hyperbolic secant distribution,

## PDF page 3

Lorentzian distribution) that have been appeared into both the Engineering and Physics literature.

 Presentation, analysis and comparison of a variety of computational methods (analytical methods, FDM, FEM, FVM, MM, MD, ANN) that have been used in the literature to solve the TTM equations.

However, the aims of this review paper are not limited only to a simple presentation of the models (TTMs and laser sources models) and the computational methods, used to solve the TTM equations, but they are also extended to the novel paths of a critical assessment. Specifically, the novel aims of this review paper are the following:

- Creation of a mind map that will help the researcher choose which TTM is more appropriate regarding the parameters of the TTM problem and the targets of each specific study.
- Recommendations for future work regarding the modeling of the ultrashort pulsed lasers.
- Creation of a mind map that will help the researcher choose the most appropriate computational method regarding the targets of each specific study.

# 2 Theory of Ultrashort Pulsed Laser Irradiation of Metallic Surfaces

#### 2.1 Parabolic One Step Model (POS)

In classical heat transfer theory, Fourier law is a fundamental equation, which describes the heat conduction flow [10]:

$$q = -k\nabla T \tag{1}$$

where q is the heat flux vector, k is the thermal conductivity and T is the temperature.

If this equation is combined with the heat source input *S* and the general form of the energy equation:

$$q = -\rho C_p \frac{\partial T}{\partial t} \tag{2}$$

where  $\rho and C_p$  are the material density and heat capacity, respectively, then the classical Fourier heat conduction equation (parabolic one step model- POS) accrues:

$$\rho C_p \frac{\partial T}{\partial t} = k \nabla^2 T + S \tag{3}$$

In laser machining, this equation is widely used for describing heat transfer into the irradiated material. In this case, *S* stands for power per volume induced to the material due to the absorption of the laser irradiation. However, for reasons that will be analyzed into the next paragraphs, the

classical Fourier heat conduction equation can only describe accurately the irradiation of conventional and short pulsed lasers (for example millisecond and nanosecond pulsed lasers). For ultrashort lasers, more advanced equations are needed.

Lasers are considered as ultrashort when their pulse duration is shorter than all the metal's lattice relaxation processes, such as the electron-to-lattice energy exchange, the hydrodynamic motion and the heat diffusion. Thus, during the laser pulse and after that till the electron-lattice interaction time is reached, the atomic structure of the metal remains undisturbed [11]. As a practical rule, in bibliography [6], it is considered that lasers with a pulse duration shorter than 10 ps are ultrashort. On the other hand, the electron relaxation time is much shorter than the laser pulse duration, so when the ultrashort laser irradiates matter, the electrons are excited. For this reason, the temperature of the electrons increases drastically, whereas the lattice remains cold. This huge difference between the electrons and the lattice temperatures leads to non-equilibrium phase change conditions, that cannot be described accurately by the conventional Fourier law for heat conduction [6, 11].

To sum up, when a metal is irradiated by an ultrashort laser, three main physical processes take place [12]:

- (a) Firstly, free electrons, within the optical penetration depth, are excited due to the absorption of the laser energy. Electron heat capacity is very low, thus the electron temperature follows the shape of the laser pulse without delay [13]. Afterwards, two competing processes take place: a) the ballistic motion of the excited electrons deeper into the sample, with near to Fermi velocities and b) collisions between the excited electrons and the electrons around the Fermi level. The s/p-band metals seem to be affected more by the ballistic motion, whereas d-band metals seem to be affected more by the electron collisions [14]. Thus, this first step is determined by the electrons relaxation time, which is the average time between two consecutive electron collisions [15]. For this reason, the electrons temperature increases drastically, whereas the lattice remains cold.
- (b) Secondly, energy is diffused to the lattice, because of the electron–phonon collisions. As mentioned previously, the lattice is not heated at the same time with the electrons. The ion mass is much bigger than the electron mass, so the electron–ion collisions cannot transfer much energy to the lattice [13]. Due to electrons` very low mass, the electron Fermi velocity is greater than the phase velocity of light in the lattice. This is a Cherenkov radiation case. Specifically, as it is well known from classical physics, accelerating excited particles (in this case, electrons) emit electromagnetic waves, which form spherical wavefronts, propagated with the phase

## PDF page 4

velocity of the medium, according to the Huygens principle. Thus, when any excited particle passes through a medium, it polarizes the medium's particles (in this case, ions) around it. Thus, the medium's particles get excited. When they return to their ground state, they remit the "excitation" energy as photons. These photons are responsible for the formation of the spherical wavefronts [16]. The ions' vibrations, due to the medium's particles excitation, are treated as phonons, according to the Debye theory. Thus, the lattice heat capacity depends on temperature [17]. This stage is determined by the electron-lattice interaction time, which is the average time between two consecutive polarizations of an ion from the electrons.

(c) Finally, phonon-phonon heat transfer leads to energy diffusion in the lattice. Here, the heat transfer occurs due to the ion-ion collisions. In this stage, a very important parameter is the thermalization time, which is the time when thermal equilibrium between the electrons and the lattice is reached.

### 2.2 Parabolic Two Step Model (PTS)

In order to describe mathematically the above phenomena, firstly Anisimov and Rethfeld [13] introduced the Two-Temperature Model (TTM). The kinetics of electron-lattice relaxation, given by the equations [18, 19]:

$$c_i \frac{\partial T_i}{\partial t} = -c_e \frac{\partial T_e}{\partial t} = G(T_e - T_i) \tag{4}$$

(where c and G are the specific heats and the electron–phonon coupling factor and e and i stand for the electron and lattice subsystems respectively), were combined with the classical Fourier heat conduction Eq. (3). Thus, the following two coupled equations accrue:

$$\begin{split} c_e \frac{\partial T_e}{\partial t} &= -\nabla q_e - G(T_e - T_i) + S \\ q_e &= -k_e \nabla T_e \\ c_i \frac{\partial T_i}{\partial t} &= G(T_e - T_i) \end{split} \tag{5}$$

where *S*, now is induced, due to the absorption of the laser irradiation, only to the electrons and not to the whole material.

Based on estimations, Anisimov and Rethfeld excluded the phonon heat conduction from (5), as its contribution could be considered negligible for most of the cases. Moreover, because (5) is a system of parabolic equations, this model is called Parabolic Two Step Model (PTS).

For (5), it is assumed that the electron and phonon heat transfer can be described by the Fourier law. This is valid only when the characteristic space and time scales of the temperature field are much greater compared to the

### 2.3 Hyperbolic One Step Model (HOS)

In order to include the phenomena above, non-Fourier equations should be used. The first trial came from Maurer [22] who applied the Cattaneo-Vernotte equations [23, 24] to the heat conduction of metals. Practically, Mauer generalized the Fourier law by introducing the relaxation time at the heat flux-temperature gradient dependency [25]:

$$\mathbf{q}(x, t + \tau_e) = -k_{eq}(T)\nabla T(x, t) \tag{6}$$

which can be written, according to the Taylor series expansion [26] as:

$$q(x,t) + \tau_e \frac{\partial q(x,t)}{\partial t} = -k_{eq}(T)\nabla T(x,t) \tag{7}$$

Thus, Maurer's model (hyperbolic one step model- HOS) is the following:

$$c\frac{\partial T}{\partial t} = -\nabla q + S$$

$$\mathbf{q} + \tau_e \frac{\partial \mathbf{q}}{\partial t} = -k_{eq} \nabla T \tag{8}$$

where  $\tau_e$  is the electron relaxation time and  $k_{eq}$  is the thermal conductivity, assuming that phonons are in equilibrium with themselves all the time. This hyperbolic one step heat conduction model is based on two assumptions: (a) Interactions between free electrons-electrons are negligible compared

<!-- lines of the running head, figures and margins, from the PDF text layer -->

V. E. Alexopoulou, A. P. Markopoulos  
by the electron-lattice interaction time, which is the  
diffusion in the lattice. Here, the heat transfer occurs  
due to the ion-ion collisions. In this stage, a very  
relaxation, given by the equations [18, 19]:  
lattice subsystems respectively), were combined with the  
laser irradiation, only to the electrons and not to the whole  
respectively [13]. This implies that the electron and lattice subsystems are in local equilibrium with themselves  
and the energy in each subsystem is transported only diffusively. However, for much shorter laser pulses, these equations are not applicable, mainly for two reasons. Firstly,  
according to (5) energy is transported with infinity speed,  
which is not true according to Joseph and Preziosi [20],  
who mentioned a finite speed of energy propagation. Secondly, it is observed that the energy in each one of the  
electron and lattice subsystems is transported not only diffusively but also ballistically [21]. When a metal is irradiated by an ultrashort laser, the free electrons (which are  
the excited electrons that left their corresponding atoms  
and lie close to the Fermi surface) move with very high  
speed, close to their Fermi velocity and propagate through  
the metal without experiencing any scattering. This collisionless heat transport between the electrons is called ballistic phenomenon. On the other hand, the rest electrons  
are close to their corresponding atom) move with much less  
speed, so the heat transfer between these electrons occurs  
diffusive phenomenon [11].

## PDF page 5

to free electron-phonon interactions and (b) The phonons are always in thermal equilibrium with themselves, thus their distribution functions are unaffected by the free electron-phonon interactions.

### 2.4 Hyperbolic Two Step Model (HTS)

Because Maurer's model does not consider the energy exchange between the electrons and the lattice, it cannot be used to describe the ultrashort pulse laser heating of metals. In order to include electron–phonon interactions, Qiu and Tien [15] derived the following hyperbolic two step model (HTS) based on the Boltzmann transport equation for electrons:

$$\begin{aligned} c_e \frac{\partial T_e}{\partial t} &= -\nabla \mathbf{q}_e - G(T_e - T_i) + S \\ \mathbf{q}_e &+ \tau_e \frac{\partial q_e}{\partial t} &= -k_e \nabla T_e \\ c_i \frac{\partial T_i}{\partial t} &= G(T_e - T_i) \end{aligned} \tag{9}$$

Although this model can accurately describe the electron temperature throughout the process, it is not valid to describe and the lattice temperature. Specifically, it can only predict correctly the lattice temperature at the starting stages, but lacks validity as the process progresses, because the lattice heat conduction is excluded from the model.

#### 2.5 Dual Hyperbolic Two Step Model (DHTS)

To solve the limitation of the HTS model, Chen and Beraun [27] generalized the previous model in order to include and the lattice heat conduction, as follows:

$$\begin{split} c_{e} \frac{\partial T_{e}}{\partial t} &= -\nabla \boldsymbol{q}_{e} - G(T_{e} - T_{i}) + S \\ \boldsymbol{q}_{e} + \tau_{e} \frac{\partial \boldsymbol{q}_{e}}{\partial t} &= -k_{e} \nabla T_{e} \\ c_{i} \frac{\partial T_{i}}{\partial t} &= -\nabla \boldsymbol{q}_{i} + G(T_{e} - T_{i}) \\ \boldsymbol{q}_{i} + \tau_{i} \frac{\partial \boldsymbol{q}_{i}}{\partial t} &= -k_{i} \nabla T_{i} \end{split} \tag{9}$$

This model is known as Dual Hyperbolic Two Step Model (DHTS).

#### 2.6 Semiclassical Two Step Model (STS)

However, Chen et al. [28] observed that for very highintensity and short-pulse lasers, the contribution of electron drift velocity to thermal transport is comparable with the contribution of the diffusion. The electron drift velocity is the result of the electric field and the hot-electron kinetic pressure. In order to include the electron drift velocity, the following Semiclassical Two Temperature Model is introduced:

$$\begin{split} m_{e} \frac{\partial v_{e}}{\partial t} + m_{e} v_{e} \nabla v_{e} + \left[ k_{B} \left( 1 + \frac{T_{e} \partial c_{e}}{c_{e} \partial T_{e}} \right) - e \beta \right] \nabla T_{e} &= \frac{-e T_{e} v_{e}}{\mu_{0} T_{i}} \\ c_{e} \left( \frac{\partial T_{e}}{\partial t} + v_{e} \nabla T_{e} + \frac{2}{3} T_{e} \nabla v_{e} \right) &= -\nabla q_{e} - G \left( T_{e} - T_{i} \right) + S \\ q_{e} + \tau_{e} \frac{\partial q_{e}}{\partial t} &= -k_{e} \nabla T_{e} \\ c_{i} \frac{\partial T_{i}}{\partial t} &= -\nabla q_{i} + G \left( T_{e} - T_{i} \right) \\ q_{i} + \tau_{i} \frac{\partial q_{i}}{\partial t} &= -k_{i} \nabla T_{i} \end{split}$$

$$(11)$$

where *m* is the mass,  $\nu$  is the drift velocity, *e* is the charge of an electron,  $\mu_0$  is the mobility of electrons at room temperature and  $\beta$  is the thermopower, which equals to [29]:

$$\beta = -1.42 \cdot 10^{-4} \frac{T_e}{T_E} \left[ \frac{V}{K} \right] \tag{12}$$

where  $T_F$  is the Fermi temperature.

# 2.7 Estimation of the Electron Properties and the Optical Properties

In order to implement all the above equations, firstly the temperature dependent properties of the electrons and the optical properties should be calculated. Specifically, the electron-lattice coupling factor G is given by [30]:

$$G = \frac{\pi^2 m_e n_e c_s^2}{6\tau_e T_e} \tag{13}$$

where  $n_e$  is the free electron density and  $c_s$  is the bulk material speed of sound estimated by:

$$c_s = \sqrt{\frac{B}{\rho_m}} \tag{14}$$

where B represents the bulk modulus and  $\rho_m$  the bulk material density.

Electron heat capacity is given by [31]:

$$c_e = n_e \left(\frac{\partial \langle \varepsilon \rangle}{\partial T_e}\right)_V \tag{15}$$

where V represents the volume and  $\langle \varepsilon \rangle$  is the average kinetic energy per electron, which is estimated by:

$$\langle \varepsilon \rangle = \frac{\int_{0}^{\infty} \frac{1}{e^{(\varepsilon - \mu)/(k_B T_e)} + 1} \rho_s \varepsilon de}{\int_{0}^{\infty} \frac{1}{e^{(\varepsilon - \mu)/(k_B T_e)} + 1} \rho_s de} \tag{16}$$

where  $\varepsilon$  shows a free electron kinetic energy,  $k_B$  is the Boltzmann constant,  $\rho_s$  is the states density, which is calculated by:

$$\rho_s = \frac{8\sqrt{2\pi}m_e^{\frac{3}{2}}}{h^3}\sqrt{\epsilon} \tag{17}$$

where h stands for the Planck constant.

## PDF page 6

Moreover, the chemical potential  $\mu$  is given by [29]:

$$\mu = e_F \left[ 1 - \frac{\pi^2}{12} \left( \frac{k_B T_e}{e_F} \right)^2 + \frac{\pi^2}{12} \left( \frac{k_B T_e}{e_F} \right)^2 \right] \tag{18}$$

where  $e_F$  is the Fermi energy and is estimated by:

$$e_F = \left(\frac{h^2}{8m_e}\right) \left(\frac{3}{\pi}\right)^{\frac{2}{3}} n_e^{\frac{2}{3}} \tag{19}$$

If  $0 < T_e < 0.1T_F$ ,  $c_e$  equation is simplified to [31]:

$$c_e = \frac{\pi^2 n_e k_B^2}{2e_F} T_e \equiv \gamma T_e \tag{20}$$

where  $\gamma$  is the electron heat capacity constant.

Furthermore, free electron heat conductivity is calculated according to the Drude theory [29]:

$$k_e = \frac{1}{3} v_e^2 \tau_e c_e \tag{21}$$

where  $v^2$  shows the mean square speed.

Moreover, electron relaxation time  $\tau_e$  is calculated by [32, 33]:

$$\tau_e = \frac{3\sqrt{m_e} (k_B T_e)^{\frac{3}{2}}}{2\sqrt{2}\pi (Z^*)^2 n_e e^4 \ln \Lambda} \left(1 + e^{\frac{-\mu}{k_B T_e}}\right) F_{1/2} \tag{22}$$

where  $Z^*$  represents the ionization state, e shows the electron charge,  $F_{1/2}$  is the Fermi integral and  $\ln \Lambda$  is the Coulomb logarithm given by [34]:

$$\ln \Lambda = \frac{1}{2} \ln \left[ 1 + \left( \frac{b_{max}}{b_{min}} \right)^2 \right] \tag{23}$$

where the maximum collision parameter  $b_{max}$  is calculated by:

$$b_{max} = \frac{\left(\frac{k_B T_e}{m_e}\right)^{\frac{1}{2}}}{\max\left(\omega, \omega_p\right)} \tag{24}$$

and the minimum collision parameter b<sub>min</sub> is given by:

$$b_{min} = \max\left(\frac{Z^* e^2}{k_B T_e}, \frac{h}{2\pi (m_e k_B T_e)^{\frac{1}{2}}}\right) \tag{25}$$

where  $\omega$  is the laser angular frequency and  $\omega_p^{}$  is the plasma angular frequency estimated by:

$$\omega_p = \sqrt{\frac{n_e e^2}{m_e \varepsilon_0}} \tag{26}$$

### 2.8 Dual Phase Lag Model (DPL)

As it can be observed, all the TTMs (HTS (9), DHTS (10), STS (11)), except from the PTS (5), are based on the single-phase lag model, introduced by Tzou [35]. The general single-phase lag equation is the following:

$$q(x, t + \tau) = -k(T)\nabla T(x, t) \tag{27}$$

where  $\tau$  is the heat flux lag period due to thermal inertia.

Although all the variations of single-phase lag model solve the problem of infinity speed of energy propagation of the PTS, still they have some drawbacks or abnormalities. Bai and Lavine [36] showed that hyperbolic models may give temperatures below absolute zero for some conditions, whereas Zhang's [37] hyperbolic models predicted the generation of negative entropy. Moreover, in order to solve each single-phase lag model, it is necessary to estimate the values of (13)-(26). To calculate these values, knowledge of the microscopic properties of the electrons and the lattice atoms is needed. These microscopic properties are sometimes very difficult to be calculated and they also maybe out of the interest of the engineers. So, there is the need to correlate these microscopic properties with the macroscopic heat transfer properties.

In order to cope with all the above abnormalities and drawbacks, Tzou [38] proposed the Dual Phase Lag model (DPL). In this model, in order to disappear the abnormalities, a second lagging period is introduced, as it is shown into the following general equation, which represents the lagging behavior:

$$\mathbf{q}(x, t + \tau_a) = -k\nabla T(x, t + \tau_T) \tag{28}$$

where  $\tau_q$  shows the heat flux phase lag due to thermal inertia (spatial effect of heat transfer) and  $\tau_T$  shows the temperature gradient phase lag due to the electron-lattice interaction (temporal heat transfer).

A Taylor expansion of the above equation gives:

$$\mathbf{q}(x,t) + \tau_q \frac{\partial \mathbf{q}(x,t)}{\partial t} = -k \left\{ \nabla T(x,t) + \tau_T \frac{\partial [\nabla T(x,t)]}{\partial t} \right\} \tag{29}$$

If this equation is combined with the general form of the energy Eq. (2) and the heat flux vector is eliminated, then the temperature representation of the dual-phase lag model is given:

<!-- lines of the running head, figures and margins, from the PDF text layer -->

V. E. Alexopoulou, A. P. Markopoulos  
where 𝜀0 is the free space electrical permittivity.

## PDF page 7

$$\begin{aligned} &\tau_{q}\rho C_{p}\frac{\partial^{2}T}{\partial t^{2}}+\rho C_{p}\frac{\partial T}{\partial t}\\ &=k\nabla^{2}T+\tau_{T}\frac{\partial\left(k\nabla^{2}T\right)}{\partial t}+S(x,t)+\tau_{q}\frac{\partial S(x,T)}{\partial t} \end{aligned} \tag{30}$$

or in terms of thermal diffusivity a:

$$\tau_{q} \frac{\partial^{2} T}{\partial t^{2}} + \frac{\partial T}{\partial t} = a \nabla^{2} T + \tau_{T} \frac{\partial \left(\nabla^{2} T\right)}{\partial t} + \frac{1}{\rho C_{p}} S(x, t) + \frac{\tau_{q}}{\rho C_{p}} \frac{\partial S(x, T)}{\partial t}$$

$$(31)$$

As it is observed, with DPL models all the heat transfer phenomena can be described by only a one-temperature formulation, the material temperature. Furthermore, now the micro-scaling thermal diffusivity, electron–phonon interaction and phonon scattering models can be described by the macro-scaling  $\tau_T$  and  $\tau_q$  [39]. Moreover, according to the thermal wave theory, which is the basis of all the phase lag models, relaxation behavior is the fundamental mechanism that bridges thermal diffusivity (micro-scale property) to thermal wave speed (macro-scale property), regarding to [35]:

$$\tau = \frac{a}{C^2} \tag{32}$$

where *C* is the material thermal wave speed.

Other derivations from the thermal wave theory are the following [20]:

$$a = \frac{k}{c_e + c_i} \tag{33}$$

$$C = \sqrt{\frac{kG}{c_e c_i}} \tag{34}$$

So, by combining (32), (33) and (34), the relations that combine the macroscopic  $\tau_T$  and  $\tau_q$  with the microscopic properties can also obtained:

$$\tau_T = \frac{c_i}{G} \tag{35}$$

$$\tau_q = \frac{1}{G} \left[ \frac{1}{c_e} + \frac{1}{c_i} \right]^{-1} \tag{36}$$

# 3 Modeling of the Ultrashort Pulsed Laser Heat Source

Pulsed lasers can be described mathematically via spatial and temporal distributions.

# 3.1 Spatial Distribution of the Laser Spot According to x and y-Axis

Laser spot can be described by a Gaussian distribution according to x and y axis. The intensity of this distribution according x-axis,  $I_{xspatial}^{gaussian}$  is given by [40, 41]:

$$I_{x \, spatial}^{gaussian}(x) = e^{-\frac{x^2}{r_o^2}} \tag{37}$$

where  $r_o$  is the laser beam radius, assuming that it is estimated at position 1/e.

The probability density  $S_{x \, spatial}^{gaussian}$  of the above equation is of the following form:

$$S_{x \text{ spatial}}^{\text{gaussian}}(x) = A_{x \text{ spatial}}^{\text{gaussian}} e^{-\frac{x^2}{r_o^2}} \tag{38}$$

where  $A_{x \, spatial}^{gaussian}$  is the coefficient used to normalize  $S_{x \, spatial}^{gaussian}$  to 1 and is calculated by:

$$\int_{-\infty}^{+\infty} S_{x \, spatial}^{gaussian}(x) dx = \int_{-\infty}^{+\infty} A_{x \, spatial}^{gaussian} e^{-\frac{x^2}{r_o^2}}$$

$$-\infty \qquad dx = 1 \Rightarrow A_{x \, spatial}^{gaussian} = \frac{1}{r_o \sqrt{\pi}} \tag{39}$$

So.

$$S_{x \, spatial}^{gaussian}(x) = \frac{1}{r_o \sqrt{\pi}} e^{-\frac{x^2}{r_o^2}} \tag{40}$$

According the y-axis, the same procedure is followed and eventually the probability density according y-axis  $S_{y \, spatial}^{gaussian} \left[ \frac{1}{m} \right]$  is:


$$S_{y \, spatial}^{gaussian}(y) = \frac{1}{r_o \sqrt{\pi}} e^{-\frac{y^2}{r_o^2}} \tag{41}$$

Combining x and y-axis, the probability density according x and y-axis,  $S_{x,y \, spatial}^{gaussian}$  is [42, 43]:

$$S_{x,y \, spatial}^{gaussian}(x,y) = \frac{1}{\pi r_o^2} e^{-\frac{x^2 + y^2}{r_o^2}} \tag{42}$$

# 3.2 Spatial Distribution of Laser Irradiation According to z-Axis

Spatial irradiation according to z-axis follows the Beer-Lambert law and the ballistic range. Given that the absorbed laser energy is spread deeper into the sample due to both the ballistic motion and the hot electron diffusion, Hohlfeld et al. [14] suggested to incorporate the ballistic range  $\delta_b$  together with the optical penetration depth  $\delta_s$ .

## PDF page 8

Usually, the spatial irradiation according to z-axis is described by a uniform distribution, with intensity  $I_{z,spatial}^{uniform}$  [12]:

$$I_{z,spatial}^{uniform}(z) = e^{-\frac{z}{\delta_s + \delta_b}} \tag{43}$$

where  $\delta_s$  is the optical penetration depth and  $\delta_b$  is the ballistic range of electrons.

The probability density  $S_{z,spatial}^{uniform}$  of the above equation is of the following form:

$$S_{z,spatial}^{uniform}(z) = A_{z,spatial}^{uniform} e^{-\frac{z}{\delta_s + \delta_b}} \tag{44}$$

where  $A_{z,spatial}^{uniform} \left[ \frac{1}{m} \right]$  is calculated by:

$$\int_{0}^{L} S_{z \, spatial}^{uniform}(z) dz = \int_{0}^{L} A_{z \, spatial}^{uniform} e^{-\frac{z}{\delta_{s} + \delta_{b}}}$$

$$dz = 1 \Rightarrow A_{z \, spatial}^{uniform} = \frac{1}{\left(\delta_{s} + \delta_{b}\right) \left(1 - e^{-\frac{L}{\delta_{s} + \delta_{b}}}\right)}$$

$$(45)$$

where L is the film thickness.

So [27],

$$S_{z,spatial}^{uniform}(z) = \frac{1}{\left(\delta_s + \delta_b\right) \left(1 - e^{-\frac{L}{\delta_s + \delta_b}}\right)} e^{-\frac{z}{\delta_s + \delta_b}} \tag{46}$$

#### 3.3 Temporal Distribution of Laser Irradiation

Temporal distribution of laser irradiation, usually has a mean value of  $2t_p$  and a temporal period of  $4t_p$ , so for the 1<sup>st</sup> period [44]:

$$\left| \frac{t - 2t_p}{t_p} \right| \le 2 \Longrightarrow 0 \le t \le 4t_p \tag{47}$$

where  $t_p$  is the laser pulse duration, given as the full width at half maximum laser pulse intensity.

A variety of distributions have been proposed to describe the temporal irradiation of a laser. The most common distributions are the rectangular distribution, the Gaussian distribution, the hyperbolic secant distribution and the Lorentzian distribution.

#### 3.3.1 Rectangular Distribution

The intensity of a temporal rectangular distribution  $I_{temporal}^{rectangular}$  is [44]:

$$I_{temporal}^{rectangular}(t) = 1 (48)$$

The probability density  $S_{temporal}^{rectangular}$  of the above equation is of the following form:

$$S_{temporal}^{rectangular}(t) = A_{temporal}^{rectangular} \tag{49}$$

where  $A_{temporal}^{rectangular}$  is calculated by:

(44) 
$$\int_{0}^{4t_{p}} S_{temporal}^{rectangular}(t)dt = \int_{0}^{4t_{p}} A_{temporal}^{rectangular}$$

$$dt = 1 => A_{temporal}^{rectangular} = \frac{1}{4t_{p}} \tag{50}$$

Thus

$$S_{temporal}^{rectangular}(t) = \frac{1}{4t_p} \tag{51}$$

#### 3.3.2 Gaussian Distribution

The intensity of a temporal gaussian distribution  $I_{temporal}^{gaussian}$  is [41]:

$$I_{temporal}^{gaussian}(t) = e^{-4\ln(2)\left(\frac{t-2t_p}{t_p}\right)^2} \tag{52}$$

The probability density  $S_{temporal}^{gaussian}$  of the above equation is of the following form [45]:

$$S_{temporal}^{gaussian}(t) = A_{temporal}^{gaussian} e^{-4ln(2) \left(\frac{t-2t_p}{t_p}\right)^2} \tag{53}$$

where  $A_{temporal}^{gaussian}$  is calculated by [46]:

$$\int_{-\infty}^{+\infty} S_{temporal}^{gaussian}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{gaussian} e^{-4ln(2)\left(\frac{t-2t_p}{t_p}\right)^2} dt = 1 =>$$

$$=> A_{temporal}^{gaussian} = \sqrt{\frac{4\ln(2)}{\pi}} \frac{1}{t_p} \tag{54}$$

So,

$$S_{temporal}^{gaussian}(t) = \sqrt{\frac{4ln(2)}{\pi}} \frac{1}{t_p} e^{-4ln(2)\left(\frac{t-2t_p}{t_p}\right)^2} \tag{55}$$

However, the Gaussian distribution is  $\propto e^{-t^2}$ , so the wings of the distribution are falling quickly, thus this distribution is not always appropriate to describe real experiments [44].

<!-- lines of the running head, figures and margins, from the PDF text layer -->

V. E. Alexopoulou, A. P. Markopoulos

## PDF page 9

#### 3.3.3 Hyperbolic Secant Distribution

The intensity of a temporal hyperbolic secant distribution  $I_{temporal}^{sech^2}$  is [44]:

$$I_{temporal}^{sech^2}(t) = \operatorname{sech}^2 \left[ 2\ln\left(1 + \sqrt{2}\right) \frac{t - 2t_p}{t_p} \right] \tag{56}$$

The probability density  $S_{temporal}^{sech^2}$  of the above equation is of the following form:

$$S_{temporal}^{sech^{2}}(t) = A_{temporal}^{sech^{2}} sech^{2} \left[ 2ln \left( 1 + \sqrt{2} \right) \frac{t - 2t_{p}}{t_{p}} \right] \tag{57}$$

where  $A_{temporal}^{sech^2}$  is calculated by [47]:

$$\int_{-\infty}^{+\infty} S_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}$$

$$\int_{-\infty}^{sech^{2}} S_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}$$

$$\int_{-\infty}^{sech^{2}} S_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}$$

$$\int_{-\infty}^{sech^{2}} S_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}$$

$$\int_{-\infty}^{sech^{2}} S_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}$$

$$\int_{-\infty}^{sech^{2}} S_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}$$

$$\int_{-\infty}^{sech^{2}} S_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}$$

$$\int_{-\infty}^{sech^{2}} S_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{sech^{2}}(t)dt = \int_{-\infty}^$$

Assuming that  $k = \frac{2ln(1+\sqrt{2})}{t_p}$  and  $u = k(t-2t_p)$ :

$$\int_{-\infty}^{+\infty} A_{temporal}^{sech^2} sech^2 \left[ 2ln \left( 1 + \sqrt{2} \right) \frac{t - 2t_p}{t_p} \right]$$

$$dt = \frac{A_{temporal}^{sech^2}}{k} \int_{-\infty}^{+\infty} sech^2(ku) \tag{59}$$

$$du = \frac{A_{temporal}^{sech^2}}{k} [tanhu]_{-\infty}^{+\infty} = 2 \frac{A_{temporal}^{sech^2}}{k}$$

Because,

$$\lim_{u \to +\infty} \tanh u = \lim_{u \to +\infty} \frac{e^{u} - e^{-u}}{e^{u} + e^{-u}}$$

$$= \lim_{u \to +\infty} \frac{e^{u} - e^{-u}}{e^{u} + e^{-u}} \frac{e^{-u}}{e^{-u}}$$

$$= \lim_{u \to +\infty} \frac{1 - e^{-2u}}{1 + e^{-2u}} = 1 \tag{60}$$

and

$$\lim_{u \to -\infty} \tanh u = \lim_{u \to -\infty} \frac{e^{u} - e^{-u}}{e^{u} + e^{-u}}$$

$$= \lim_{u \to -\infty} \frac{e^{u} - e^{-u}}{e^{u} + e^{-u}} \frac{e^{u}}{e^{u}}$$

$$= \lim_{u \to +\infty} \frac{e^{2u} - 1}{e^{2u} + 1} = -1 \tag{61}$$

Eventually,

$$A_{temporal}^{sech^2} = \frac{ln(1+\sqrt{2})}{t_n} \tag{62}$$

So.

$$S_{temporal}^{sech^{2}}(t) = \frac{ln(1+\sqrt{2})}{t_{p}} sech^{2} \left[ 2ln(1+\sqrt{2}) \frac{t-2t_{p}}{t_{p}} \right] \tag{63}$$

The hyperbolic secant distribution is  $\propto e^{-t}$ , so the wings of the distribution are falling slowly, thus this distribution is often more appropriate to describe real experiments accurately.

#### 3.3.4 Lorentzian Distribution

The intensity of a temporal Lorentzian distribution  $I_{temporal}^{lorentzian}$  is [44]:

$$I_{temporal}^{lorentzian}(t) = \left[1 + \frac{4}{1 + \sqrt{2}} \left(\frac{t - 2t_p}{t_p}\right)^2\right]^{-2} \tag{64}$$

The probability density  $S_{temporal}^{lorentzian}$  of the above equation is of the following form:

$$S_{temporal}^{lorentzian}(t) = A_{temporal}^{lorentzian} \left[ 1 + \frac{4}{1 + \sqrt{2}} \left( \frac{t - 2t_p}{t_p} \right)^2 \right]^{-2} \tag{65}$$

where  $A_{temporal}^{lorentzian}$  is calculated by [8]:

$$\int_{-\infty}^{+\infty} S_{temporal}^{lorentzian}(t)dt = \int_{-\infty}^{+\infty} A_{temporal}^{lorentzian}$$

$$\left[1 + \frac{4}{1 + \sqrt{2}} \left(\frac{t - 2t_p}{t_p}\right)^2\right]^{-2} dt = 1 = >$$

$$=>A_{temporal}^{lorentzian} = \frac{4\sqrt{\sqrt{2}-1}}{\pi t_p} \tag{66}$$

So.

$$S_{temporal}^{lorentzian}(t) = \frac{4\sqrt{\sqrt{2} - 1}}{\pi t_p} \left[ 1 + \frac{4}{1 + \sqrt{2}} \left( \frac{t - 2t_p}{t_p} \right)^2 \right]^{-2}$$

$$(67)$$

The Lorentzian distribution is  $\propto \frac{1}{t}$ , so the wings of the distribution are very large, thus this distribution may also be useful to describe real experiments.

## PDF page 10

#### 3.4 Full Spatial and Temporal Modeling of the Ultrashort Pulsed Laser

In order to estimate the full distribution over space and time, the x,y,z-spatial and temporal distributions above, should be combined. The combination of the above distributions, leads to four different cases:

#### 3.4.1 Case 1: Rectangular temporal distribution

The probability density of the distribution with Gaussian x and y-spatial, uniform z-spatial and rectangular-temporal sub-distributions  $S_{x,y,z,spatial}^{rectangular\ temporal}$  is:

$$S_{x,y,z,spatial}^{rectangular temporal}(x,y,z,t) = \frac{1}{4t_{p}\pi r_{o}^{2} \left(\delta_{s} + \delta_{b}\right) \left(1 - e^{-\frac{L}{\delta_{s} + \delta_{b}}}\right)} e^{-\frac{x^{2} + y^{2}}{r_{o}^{2}} - \frac{z}{\delta_{s} + \delta_{b}}} \tag{68}$$

#### 3.4.2 Case 2: Gaussian temporal distribution

The probability density of the distribution with Gaussian x and y-spatial, uniform z-spatial and Gaussian-temporal sub-distributions  $S_{x,y,z\,spatial}^{gaussian\,temporal}$  is:

$$S_{x,y,z \text{ spatial}}^{\text{gaussian temporal}}(x, y, z, t)$$

$$= \sqrt{\frac{4\ln(2)}{\pi}} \frac{1}{t_p \pi r_o^2 \left(\delta_s + \delta_b\right) \left(1 - e^{-\frac{L}{\delta_s + \delta_b}}\right)} e^{-\frac{x^2 + y^2}{r_o^2} - \frac{z}{\delta_s + \delta_b} - 4\ln(2)\left(\frac{t - 2t_p}{t_p}\right)^2} \tag{69}$$

#### 3.4.3 Case 3: Hyperbolic secant temporal distribution

The probability density of the distribution with Gaussian x and y-spatial, uniform z-spatial and hyperbolic secant-temporal sub-distributions  $S_{x,y,z,spatial}^{hyperbolic secant temporal}$  is:

$$S_{x,y,z \text{ spatial}}^{hyperbolic \text{ secant temporal}}(x, y, z, t)$$

$$= \frac{ln(1+\sqrt{2})}{t_p\pi r_o^2(\delta_s+\delta_b)(1-e^{-\frac{L}{\delta_s+\delta_b}})}e^{-\frac{x^2+y^2}{c^2}-\frac{z}{\delta_s+\delta_b}}$$

$$sech^2\left[2ln(1+\sqrt{2})\frac{t-2t_p}{t_p}\right] \tag{70}$$

## 3.4.4 Case 4: Lorentzian temporal distribution

The probability density of the distribution with Gaussian x and y-spatial, uniform z-spatial and Lorentzian-temporal sub-distributions  $S_{x,y,z,spatial}^{lorentzial temporal}$  is:

$$S_{x,y,z,spatial}^{lorentzial temporal}(x, y, z, t)$$

$$= \frac{4\sqrt{\sqrt{2} - 1}}{t_p \pi^2 r_o^2 \left(\delta_s + \delta_b\right) \left(1 - e^{-\frac{t}{\delta_s + \delta_b}}\right)} e^{-\frac{x^2 + y^2}{r_o^2} - \frac{z}{\delta_s + \delta_b}}$$

$$\left[1 + \frac{4}{1 + \sqrt{2}} \left(\frac{t - 2t_p}{t_p}\right)^2\right]^{-2} \tag{71}$$

As it is observed, all the above distributions are normalized to 1. However, in order to model the heat source irradiation, it is necessary to normalize these distributions to the laser energy absorbed by the metal (1 - R)E, where E is the total laser energy and R is the reflectivity of the metal. Thus, in order to normalize to (1 - R)E, each one of the four above cases should be multiplied with (1 - R)E. Moreover, it is observed [48] that  $\frac{E}{\pi r_o^2}$  equals the laser beam fluence F, so  $F = \frac{E}{\pi r_o^2}$ . Eventually, the four above cases are given as follows:

#### 3.4.5 Case 1: Rectangular temporal distribution (normalized)

The probability density of the distribution with Gaussian x and y-spatial, uniform z-spatial and rectangular-temporal sub-distributions  $S_{x,y,z \, spatial, normalized}^{rectangular \, temporal}$ , which is normalized to (1 - R)E, is:

$$S_{x,y,z}^{rectangular temporal}(x, y, z, t) = \frac{(1 - R)F}{4t_p(\delta_s + \delta_b)\left(1 - e^{-\frac{L}{\delta_s + \delta_b}}\right)} e^{-\frac{x^2 + y^2}{c_o^2} - \frac{z}{\delta_s + \delta_b}} \tag{72}$$

#### 3.4.6 Case 2: Gaussian temporal distribution (normalized)

The probability density of the distribution with Gaussian x and y-spatial, uniform z-spatial and Gaussian-temporal subdistributions  $S_{x,y,z \, spatial, normalized}^{gaussian \, temporal}$ , which is normalized to (1 - R)E, is:

$$S_{x,y,z,spatial,normalized}^{gaussian temporal}(x,y,z,t) = \sqrt{\frac{4ln(2)}{\pi}} \frac{(1-R)F}{t_p(\delta_s + \delta_b)\left(1 - e^{-\frac{L}{\delta_s + \delta_b}}\right)} e^{-\frac{x^2 + y^2}{l_o^2} - \frac{z}{\delta_s + \delta_b} - 4ln(2)\left(\frac{t - 2t_p}{l_p}\right)^2}$$

$$(73)$$

# 3.4.7 Case 3: Hyperbolic secant temporal distribution (normalized)

The probability density of the distribution with Gaussian x and y-spatial, uniform z-spatial and hyperbolic

## PDF page 11

secant-temporal sub-distributions  $S_{x,y,z,spatial,normalized}^{hyperbolic secant temporal}$  which is normalized to (1 - R)E, is:

$$S_{x,y,z}^{hyperbolic secant temporal}(x, y, z, t)$$

$$= \frac{ln(1 + \sqrt{2})(1 - R)F}{t_p(\delta_s + \delta_b)(1 - e^{-\frac{L}{\delta_s + \delta_b}})} e^{-\frac{x^2 + y^2}{r_o^2} - \frac{z}{\delta_s + \delta_b}}$$

$$sech^2 \left[ 2ln(1 + \sqrt{2}) \frac{t - 2t_p}{t_p} \right] \tag{74}$$

#### 3.4.8 Case 4: Lorentzian temporal distribution (normalized)

The probability density of the distribution with Gaussian x and y-spatial, uniform z-spatial and Lorentzian-temporal sub-distributions  $S_{x,y,z \, spatial, normalized}^{lorentzial \, temporal} \left[ \frac{w}{m^3} \right]$ , which is normalized to (1 - R)E, is:

$$S_{x,y,z,spatial,normalized}^{lorentzial temporal}(x,y,z,t)$$

$$= \frac{4(1-R)F\sqrt{\sqrt{2}-1}}{t_p\pi(\delta_s+\delta_b)\left(1-e^{-\frac{L}{\delta_s+\delta_b}}\right)}e^{-\frac{x^2+y^2}{t_o^2}-\frac{z}{\delta_s+\delta_b}}$$

$$\left[1+\frac{4}{1+\sqrt{2}}\left(\frac{t-2t_p}{t_p}\right)^2\right]^{-2} \tag{75}$$

 $S_{x,y,z}^{rectangular temporal}$ ,  $S_{x,y,z}^{gaussian temporal}$ ,  $S_{x,y,z}^{hyperbolic secant temporal}$  and  $S_{x,y,z}^{lorentzial temporal}$  can be used in the Two-Temperature equations, in place of S, as they show power per volume induced to the electrons due to the absorption of the laser irradiation.

# 4 State-of-the-Art Regarding the TTMs

Researchers have tried to solve all the above TTM types (PTS, HOS, HTS, DHTS, STS, DPL). In order to solve them, various computational methods (Analytical Methods, Finite Difference Method-FDM-, Finite Element Method-FEM-, Finite Volume Method-FVM-, Meshless Methods-MM-, Molecular Dynamics-MD- and Artificial Neural Networks-ANN-) have been used.

# 4.1 Parabolic One Step Model (POS)

Ho et al. [49] created a simulation to study the temperature distribution, evaporation rate and melting and ablation depth of Al, Cu and Au irradiated by a nanosecond laser. The model was solved numerically with Eulerian equations for

mass, momentum, energy and isentropic gas equation and the results showed that surface temperature and the melting depth increase linearly proportionally as the laser fluence increases, whereas the ablation depth increases exponentially with laser fluence. Yilbas and Shuja [50] investigated the temperature distribution on three materials' surfaces (Ni, Ta and steel) irradiated by a pulsed laser with pulse duration of 1.2, 1.3 and 1.4  $\mu s$ , by creating a classical Fourier heat conduction model and solving it analytically. The estimated results were in a good agreement with the experimental data. Oane et al. [51] investigated analytically, with Zhukovsky formalism and Integral Transform Technique (ITT), the irradiation of Au by a nanosecond laser. The authors concluded that their method can be extended and to other laser processes and in laser additive manufacturing.

## 4.2 Parabolic Two Step Model (PTS)

In bibliography, many PTS models are solved with FDM. Koba and Dai [52] developed a stable FDM simulation to solve the PTS heat transfer equations regarding a microsphere irradiated by an ultrashort pulsed laser. However, because in FDM it is rather complicated to find a general exact solution, only some specific numerical examples have been analyzed in order to check the validity of the developed FDM. In these numerical examples, the electron and lattice temperature distributions on the sphere have been calculated for the following times: 0.2 ps, 0.25 ps, 0.5 ps, 1 ps and 2 ps. Zhai et al. [53] created a stable FDM, coupled with Knudsen number and Robin's boundary condition, which is expressed by a coefficient, which shows the coincidence of the heat conduction model with the Boltzmann transport equation. This model was used to solve a PTS model of a metallic film irradiated by an ultrashort pulsed laser. To test the accuracy of the model, three numerical experiments were given, in which the electron and lattice temperatures were calculated for discrete times and for different values of Knudsen number and coefficient of coincidence. Furthermore, Shen et al. [54] developed a stable FDM to solve the PTS heat transfer model of a porous metallic film, irradiated by an ultrashort pulsed laser. Knudsen number, fractionalorder time-derivative and the  $L_1$  approximation have been introduced to the PTS model, in order to lead to a tridiagonal linear solution system, which could be easily solved by the Thomas algorithm. Lastly, two numerical examples were given in order to test the accuracy of the FDM.

FEM is also widely used into solving the PTS model. Balasubramni et al. [55] studied with FEM the ablation of an Au film irradiated by a femtosecond laser. To study the ablation, firstly, electron and lattice temperatures were calculated via a PTS model, where thermophysical and optical properties were considered temperature-dependent. With this simulation, Au damage thresholds were estimated for different

## PDF page 12

film thicknesses. The simulation results were then validated by experimental data. Fang et al. [56] created a PTS model with temperature dependent electron heat capacity, electron thermal conductivity, absorptivity and electron-phonon coupling factor. This temperature dependency was based on the electron Density of States (DOS) and the structure of the energy bands for Au and for temperatures over 10<sup>4</sup> K. The agreement of this simulation with experiments shows that DOS should be taken into consideration for temperatures over 10<sup>4</sup> K. Saghebfar et al. [40] developed a PTS model, which considered the ballistic range of the electrons, in order to study the effect of a femtosecond laser on a double-layer metallic film (Au/Cr). Because the electro-phonon coupling coefficient of Cr is higher than that of Au, the lattice temperature increased very fast at the interface between Au and Cr. On the other hand, Kapitza resistance between Au and Cr operated as a limiting factor that did not allow the overheating of the interface. The opposing mechanisms of electron-phonon coupling and Kapitza resistance led, eventually, to the interface equilibrium. Liu et al. [57] used a picosecond laser to print conductive Ag lines with the Laser Induced Forward Transfer (LIFT) method. To analyze the temperature distribution on the surface of the silver plate, a PTS model with a Gaussian source was created. The results of the simulation were in a good agreement with the experimental data. Schmidt et al. in [58] studied the ablation of Ag-, Al-, Fe- and Ni-surfaces irradiated by two sub-threshold pulses. The studies were numerical (PTS) and experimental. To estimate the ablation experimentally, a mass spectrometer was used. The results showed that there was a good agreement between simulation and experiments and that the electron thermal conductivity majorly affected the lattice temperature. Naldo et al. [59] proposed a combined experimental and numerical method, in order to estimate the electron-phonon coefficient G. Specifically, they used the experimental method of Time Domain Thermoreflectance (TDTR) in order to estimate the Reflectance vs Time curve of Au irradiated by a laser. Then, they created a PTS model and finetuned the G parameter till the Reflectance-Time curve of the simulation results best fitted to the experimental Reflection-Time curve, according to the method of least squares fitting.

Other computational methods have also been used to solve the PTS model. Yamashita et al. [60] coupled MD with PTS model in order to investigate the dominant heat transport mechanism, due to femtosecond laser irradiation, for various time intervals. To couple MD with PTS model, the kinetic energy of the atom at the specific position studied in MD, defined the lattice temperature of PTS model, according to:

$$T_l = \frac{1}{3k_B} m_i v_i^2 \tag{76}$$

formalism, which inserted unitless parameters with direct

physical meaning, leading to a model that could easily be

#### 4.3 Hyperbolic One Step Model (HOS)

extended to other materials.

According to Cattaneo-Vernotte equation, Fourier law is less accurate in describing heat transfer due to ultrashort laser irradiation and thus electron relaxation time should be introduced in the equation. For this reason, Mochnacki and Paruch [25] developed a HOS heat transfer model to estimate the temperature profile of an Au film irradiated by an ultrashort laser. The simulation was solved with FDM. In this paper,  $\tau_e$  was estimated experimentally. However, because these experiments were not easy, the authors, also, proposed an evolutionary algorithm that predicted  $\tau_e$ .

#### 4.4 Hyperbolic Two Step Model (HTS)

Qiu and Tien [15] used the Mac Cormack scheme of FVM with an uniform grid system in order to solve the HTS model. The results were in a good agreement with experimental data. Liu [62] developed a numerical method, which was based on Laplace transformation and Gaussian elimination algorithm, in order to solve the HTS heat transfer equations for multi-layer films irradiated by ultrashort lasers. To check the accuracy of the numerical model, the analytical equations for two-layer and three-layer films were, also, estimated. Tunc et al. [63] created an HTS model in order to study numerically the irradiation of two-layer films by an ultrashort laser. The two-layer films were Au/Si, Au/Ni, Au/W, Au/Al and Au/Pb. The results showed that the electron temperatures on the Au-surface were rather low, due to the high value of gold's G. Moreover, it was found that as the

<!-- lines of the running head, figures and margins, from the PDF text layer -->

V. E. Alexopoulou, A. P. Markopoulos  
between simulation and experiments and that the electron  
transport mechanism, due to femtosecond laser irradiation,  
The simulation showed that at the early stages of laser  
irradiation, electron heat conduction was the dominant heat  
transfer mechanism, whereas after some picoseconds, also  
the thermal shock wave mechanism started to appear. After  
electron-lattice equilibrium, both mechanisms were involved  
in an equal rate. Bora et al. [61] proposed a promising ANN  
to solve the PTS heat transfer equations for double-layer  
films irradiated by ultrashort pulsed lasers. The network was  
then tested for an Au/Cr double-layer film. Anisimov and  
Rethfeld [13] estimated the analytical solution of a PTS  
model for four limiting cases: a)t ≪ 𝜏e , b)𝜏e ≪ 𝜏p ≪ 𝜏i ,  
c)for a laser beam distribution of Q(t) = Qo 𝜏t , where Qo  
is an initial theoretical laser heat flux and d)for Ti − Tm ≪ Tm .  
Nicarel et al. [12] proposed a mathematical model to solve  
the PTS model for metallic films, such as Au, irradiated by  
an ultrashort laser. This model implemented the Zhukovsky

## PDF page 13

laser intensity increased and the pulse duration decreased, the electron temperature increased. Furthermore, the thermal damage threshold was higher, when the substrate layer was a material of high G.

## **4.5 Dual Hyperbolic Two Step Model (DHTS)**

Chen et al. [[64\]](#page-29-18) created a FDM simulation to solve the DHTS equations for Au films. The model was coupled with material removal equations, which described the thermal (melting and evaporation) and non-thermal (hot electron blast) mechanisms. Dai and Niu [[65\]](#page-29-19) developed a FDM to solve the DHTS heat transfer equations for a double-layer (Au/ Cr) flm irradiated by an ultrashort pulsed laser. The results showed that for very small interfacial contact between Au and Cr, the temperature jump was very high.

## **4.6 Semiclassical Two Step Model (STS)**

Ren et al. [\[66](#page-29-20)] created a STS model to study the irradiation of Au films by an ultrashort laser. The equations of the STS model were solved with FDM. The results showed that the STS model predicted lower values of electron and lattice temperatures, which were more accurate than the results of parabolic and hyperbolic TTMs, especially for high laser fluence and pulse duration.

## **4.7 Dual Phase Lag Model (DPL)**

Tzou [\[38](#page-28-35)] proposed the DPL model. This universal model could examine the physical responses of heat conduction both into the micro- and macro-scale. In order to prove the validity of the model, the author solved a one-dimensional example by developing a numerical algorithm, which was based on the Laplace inversion integral, the Fourier integral and the Riemann sum approximation. Yang [[67](#page-29-21)] used the inverse DPL model to estimate the strength of an ultrashort pulsed laser with Gaussian temporal profile which irradiated a medium with constant thermal properties. The inverse DPL problem was solved with Finite Element Differential Method (FEDM), which is a combination of FEM and FDM. Dutta et al. [[68\]](#page-29-22) investigated the analytical solution of a DPL model, which described the irradiation of A6061 and Cu3Zn2 nanofilms by an ultrashort pulsed laser. The laser source was Gaussian and took into consideration the absorptivity and reflectivity of the films. The analytical model was based on the Duhamel's theorem and the finite integral transform approach. The limitation of this study was that the numerical results for Al and Cu films were compared with the experimental results for gold, because experiments on Al and Cu could not be found.

## **4.8 Summary of the State‑of‑the‑Art of All the TTMs**

All the above papers are summed up into Table [1](#page-13-0).

# **5 State‑of‑the‑Art: Comparative Studies Between Two or More TTMs**

Qiu and Tien [[30\]](#page-28-27) studied the irradiation of metallic films according to the classical heat conductivity (POS) and the PTS model. The models of the irradiation of an Au-surface by a nanosecond and a picosecond pulsed laser were solved numerically with FDM by the Crank–Nicholson method. The results showed that in the case of the picosecond laser POS model overpredicted the lattice temperature and underpredicted the heat-affected zone, whereas for the nanosecond laser no difference between the two models was observed. To validate the models, experiments were carried out. Specifically, the authors tried to estimate Te by measuring with a probe laser beam the reflectivity change of the metal's surface. However, according to the authors the calculation of the optical properties involved high uncertainty, so the results may have low validity. Nevertheless, by comparing the picosecond laser simulations with the experiment, they observed that the PTS model gives a solution which is much closer to the experimental results. Qiu et al. [[69](#page-29-23)] created a POS and a PTS model in order to investigate the thermical and mechanical responses of an Au-flm irradiated by a nanosecond laser. The models were solved numerically with FDM by the Crank–Nicholson scheme and the results showed that for nanosecond pulse durations, POS was equally accurate as the PTS model. Hector Jr. et al. [[70\]](#page-29-24) created a PTS and an HTS model to examine the irradiation of a metallic flm by a mode locked Nd:YAG laser, which had a very small pulse duration. The models were solved analytically and the results showed that for extremely short pulse durations, the PTS model severely underestimated the surface temperatures. On the other hand, the results of the HTS model were much more realistic. However, as the pulse frequency decreased, the differences between the PTS and HTS models also decreased. Majchrzak [[26](#page-28-23)] developed a PTS and an HTS model to study the irradiation of a metallic flm by a pulsed laser of 100 ps pulse duration. The results showed that for bigger values of laser pulse duration (in this case for 100 ps), there were some differences between the PTS and HTS models, regarding the electron and lattice temperatures, but these differences were not so severe as in the case of 0.1 ps for example. Liu et al. [[71](#page-29-25)] solved with FDM two TTMs. The one model was a PTS and the other was an HTS. Then, they compared the simulation solutions with experimental data from literature. The results showed that both models gave abruptly the same Te. On the other hand, the damage threshold predicted by the HTS model

<!-- lines of the running head, figures and margins, from the PDF text layer -->

A Critical Assessment Regarding Two‑Temperature Models: An Investigation of the Different…

## PDF page 14

**Table 1** Summary of the State-of-the-Art of All the TTMs

| Authors                         | Phenomena studied                                                                                      | Laser parameters/material                                                         | Computational method                                                        |
|---------------------------------|--------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| Parabolic one step model (POS)  |                                                                                                        |                                                                                   |                                                                             |
| Ho et al. [49]                  | Temperature distribution, evapora<br>tion rate, melting and ablation<br>depth                          | Al, Cu, Au<br>Pulse duration: 26 ns<br>Laser intensity: 1–2.25 J/cm2              | Numerical (Eulerian equations and<br>isentropic gas equation)               |
| Yilbas and Shuja [50]           | Temperature distribution                                                                               | Ni, Ta, Steel<br>Pulse duration: 1.2–1.4 μs<br>Laser fluence: 1010W/m2             | Analytical                                                                  |
| Oane et al. [51]                | Temperature distribution                                                                               | Au<br>Pulse duration: 20 ns<br>Laser intensity: 0.2 J/cm2                         | Analytical (Zhukovsky formalism<br>and integral transform technique<br>ITT) |
| Parabolic two step model (PTS)  |                                                                                                        |                                                                                   |                                                                             |
| Koba and Dai [52]               | Heat transport in a 3D-microsphere                                                                     | Au<br>Pulse duration: 0.1 ps<br>Laser intensity: 13.4 J/m2                        | FDM                                                                         |
| Zhai et al. [53]                | Heat conduction coupled with<br>Knudsen number in 1D and 2D<br>films                                    | Au<br>Pulse duration: 0.1 ps<br>Laser intensity: 13.4 J/m2                        | FDM                                                                         |
| Shen et al. [54]                | Heat conduction coupled with<br>Knudsen number                                                         | Au<br>Pulse duration: 0.1 ps<br>Laser intensity: 13.4 J/m2                        | FDM                                                                         |
| Balasubramni et al. [55]        | Thermionic electron emission dur<br>ing femtosecond laser ablation<br>of flm                           | Au<br>Pulse duration: 0.2 ps<br>Laser fluence: 1012 W/cm2                          | FEM                                                                         |
| Fang et al. [56]                | Dependency of Te and Ce from G<br>and electron density of states,<br>respectively                      | Au<br>Pulse duration: 0.1 ps<br>Laser intensity: 0.2–0.7 J/cm2                    | FEM                                                                         |
| Saghebfar et al. [40]           | Single-shot laser pulse irradiation<br>of two-layer flm, with and with<br>out the ballistic phenomenon | Au/Cr<br>Pulse duration: 0.03 ps<br>Laser intensity: 0.2 J/cm2                    | FEM                                                                         |
| Liu et al. [57]                 | Temperature distribution during<br>laser sintering                                                     | Silver paste-Glass substrate<br>Pulse duration: 10 ps<br>Laser energy: 0.4–2.2 μJ | FEM                                                                         |
| Schmidt et al. [58]             | Laser ablation                                                                                         | Ag, Al, Fe, Ni<br>Pulse duration: 0.03 ps<br>Laser fluence: 1011–1013 J/cm2        | FEM                                                                         |
| Naldo et al. [59]               | Definition of G                                                                                         | Au<br>Pulse duration: not given<br>Laser intensity: not given                     | FEM                                                                         |
| Yamashita et al. [60]           | Thermal shock wave propagation<br>(kinetic energy of atoms)                                            | Al<br>Pulse duration: 0.1 ps<br>Laser fluence: 1012 W/cm2                          | MD and FDM                                                                  |
| Bora et al. [61]                | Heat conduction in two-layer films<br>and predictions for different laser<br>parameters                  | Au/Cr<br>Pulse duration: 0.1 ps<br>Laser intensity: 13.4 and 500 J/m2             | ANN                                                                         |
| Anisimov and Rethfeld [13]      | Temperature distribution                                                                               | Au<br>Pulse duration: 1 ps<br>Laser fluence: 1010 W/cm2                            | Analytical                                                                  |
| Nicarel et al. [12]             | Spatial and temporal distribution<br>of Te                                                             | Au<br>Pulse duration: 0.1 ps<br>Laser fluence: 1015 W/cm2                          | Analytical (Zhukovsky formalism)                                            |
| Hyperbolic one step model (HOS) |                                                                                                        |                                                                                   |                                                                             |
| Mochnacki and Paruch [25]       | Temperature distribution                                                                               | Au<br>Pulse duration: 0.1 ps<br>Laser intensity: 13.7 J/m2                        | FDM                                                                         |

<!-- lines of the running head, figures and margins, from the PDF text layer -->

V. E. Alexopoulou, A. P. Markopoulos

## PDF page 15

| Tab | le 1( | (continued) |
|-----|-------|-------------|
|     |       |             |

| Authors                  | Phenomena studied                                          | Laser parameters/material                                                                                                       | Computational method                          |
|--------------------------|------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|
| Hyperbolic two step mod  | lel (HTS)                                                  |                                                                                                                                 |                                               |
| Qiu and Tien [15]        | Heat transfer                                              | Au<br>Pulse duration: 0.096 ps<br>Laser intensity: 10 J/m <sup>2</sup>                                                          | FVM                                           |
| Liu [62]                 | Heat transfer in two-layer films                           | Au/Cr and Cr/Au Pulse duration: Dirac delta function (theoretical) Laser fluence: not given (theoretical value)                 | Numerical (Laplace transformation)            |
| Tunc et al. [63]         | Heat transfer in two-layer films                           | Au/(Si or Ni or W or Al or Pb) Pulse duration: 0.1 ps Laser intensity: 500 J/m <sup>2</sup>                                     | FEM                                           |
| Dual hyperbolic two step | model (DHTS)                                               |                                                                                                                                 |                                               |
| Chen et al. [64]         | Ablation of metallic films                                 | Au<br>Pulse duration: 0.1 ps<br>Laser intensity: 7790 J/m <sup>2</sup>                                                          | FDM                                           |
| Dai and Niu [65]         | Heat transfer in two-layer films                           | Au/Cr<br>Pulse duration: 0.1 ps<br>Laser intensity: 13.4 J/m <sup>2</sup>                                                       | FDM                                           |
| Semiclassical two step m | nodel (STS)                                                |                                                                                                                                 |                                               |
| Ren et al. [66]          | Heat transfer and phase changes                            | Au<br>Pulse duration: 0.1 ps, 10 ps<br>Laser intensity: 0.15 J/cm <sup>2</sup> , 0.3 J/cm <sup>2</sup> , 0.68 J/cm <sup>2</sup> | FDM                                           |
| Dual phase lag model (D  | PPL)                                                       |                                                                                                                                 |                                               |
| Tzou [38]                | Heat transfer                                              | Ag, Au, Cu, Pb<br>Pulse: Dirac delta function                                                                                   | Numerical (based on Laplace inverse integral) |
| Yang [67]                | Estimation of heat source function with inverse DPL method | Au<br>Pulse duration: 0.1 ps<br>Laser intensity: 13.4 J/m <sup>2</sup>                                                          | FEDM                                          |
| Dutta et al. [68]        | Heat transfer                                              | A6061, Cu <sub>3</sub> Zn <sub>2</sub><br>Pulse duration: 0.1 ps<br>Laser intensity: 100 J/m <sup>2</sup>                       | Analytical (based on Duhamel's theorem)       |

was much closer to the experimental results, compared to the PTS model. Chen and Beraun [27] developed an DHTS model to investigate the irradiation of Au-films by an ultrashort laser. This model, also, included ballistic phenomena and temperature dependent thermophysical properties. Furthermore, the DHTS model was compared with the HTS and the PTS models and also with experimental data from other researchers. The results showed that the DHTS model was more accurate into predicting the thermal behavior and that the ballistic phenomena improved the prediction of the melting threshold fluence. Niu and Dai [72] solved with FDM a PTS and an DHTS model in order to study the ablation of a two-layer film irradiated by an ultrashort pulsed laser. It was observed that the PTS model estimated higher electron temperatures, lower ablation depths and higher normal stresses compared to the PTS model. Shen and Zhang [73] studied the irradiation of a 2D finite slab by a moving annular laser heat source. This phenomenon was studied with the POS, HOS and DPL models, which were solved analytically by utilizing the Green's function approach and the method of superposition. The results showed that the DPL model gave much more accurate solutions to the problem compared to the POS and HOS models. Xu et al. [74] used FEDM coupled with the Chebyshev spectral element and the element mapping technique to solve and compare the HOS with the DPL heat conduction models of a plate irradiated by an ultrashort Gaussian laser. The results showed that the wave overlaps of the HOS model may lead to abnormalities (local temperatures below 0 K), whereas the DPL model led to much more realistic and accurate solutions.

## PDF page 16

**Table 2** Summary of the State-of-the-Art regarding the comparative studies between two or more TTMs

| Authors                 | TTMs compared                                               | Phenomena studied                                                  | Laser parameters/material                                                      | Computational method                                             | Conclusions                                                                                                                                                                                                               |
|-------------------------|-------------------------------------------------------------|--------------------------------------------------------------------|--------------------------------------------------------------------------------|------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Qiu and Tien [30]       | Comparative studies between two or more TTMs<br>POS and PTS | Heat transfer                                                      | Laser intensity: 10 and 20 mJ/cm2<br>Pulse duration: 1 ns and 10 ps<br>Au      | FDM                                                              | For 10 ps, PTS was more accurate<br>for 1 ns there was no significant<br>than the POS model, whereas<br>difference                                                                                                          |
| Qiu et al. [69]         | POS and PTS                                                 | responses of a laser irradiated<br>Thermical and mechanical<br>flm | Laser intensity: 250, 650 and<br>Pulse duration: 30 ns<br>104 J/m2<br>Au       | FDM                                                              | POS model described equally accu<br>rately the phenomena as the PTS                                                                                                                                                       |
| Hector Jr. et al. [70]  | PTS and HTS                                                 | Tempera-ture distribution on mate<br>rial's surface                | Pulse duration: 100 ps                                                         | Analytical                                                       | the differences between the two<br>As the pulse duration increased,<br>models got smaller                                                                                                                                  |
| Maj-chrzak [26]         | PTS and HTS                                                 | Heat transfer                                                      | Pulse duration: 0.1 and 100 ps<br>Laser intensity: 4182 J/m2<br>Au             | FDM                                                              | Slight differences for 0.1 ps and no<br>differences for 100 ps                                                                                                                                                              |
| Liu et al. [71]         | PTS and HTS                                                 | Heat transfer                                                      | Pulse duration: 0.096 ps<br>Laser intensity: 10 J/m2<br>Au                     | FDM                                                              | Some not so big differences between<br>the two models                                                                                                                                                                      |
| Chen and Beraun<br>[27] | DHTS and HTS and PTS                                        | Heat transfer and damage threshold                                 | Laser intensity: 10 J/m2<br>Pulse duration: 0.1 ps<br>Au                       | Meshless method                                                  | PTS severely underesti-mated the<br>more accurate, with DHTS being<br>damage threshold, whereas HTS<br>Minor differences in temperature<br>predictions. On the other hand,<br>and DHTS models were much<br>slightly better |
| Niu and Dai [72]        | PTS and DHTS                                                | Heat transfer and ablation of two<br>layer flm                     | Laser intensity: 500, 1000 and<br>Pulse duration: 0.1 ps<br>2000 J/m2<br>Au/Cr | FDM                                                              | Significant differences in both tem<br>perature and ablation predictions                                                                                                                                                    |
| Shen and Zhang<br>[73]  | POS and HOS and DPL                                         | Tempera-ture distribution                                          | Laser intensity: 1012 J/m2<br>Pulse duration: 10 ps                            | Analytical (Green's function<br>and method of superposi<br>tion) | DPL was signifi-cantly more accu<br>rate than the other two models                                                                                                                                                         |
| Xu et al. [74]          | HOS and DPL                                                 | Heat transfer                                                      | Theoretical study (no values)                                                  | FEDM                                                             | DPL gave realistic results, whereas<br>HOS gave unrealistic tempera<br>tures below 0 K                                                                                                                                    |

<!-- lines of the running head, figures and margins, from the PDF text layer -->

film  
V. E. Alexopoulou, A. P. Markopoulos

## PDF page 17

**Fig. 2** Mind Map for the Selection of the Most Appropriate TTM

# **5.1 Summary of the State‑of‑the‑Art Regarding the Comparative Studies Between Two or More TTMs**

All these studies that compare two or more TTM models are summarized below (Table [2](#page-15-0)).

# **6 Mind Map for the Selection of the Most Appropriate TTM**

As observed from the literature above, many different TTMs exist and each one of them has its advantages and disadvantages. In order to help researchers to decide which one of these models is most appropriate regarding the parameters of each specific study, the following mind map is created (Fig. [2\)](#page-16-0):

The mind map above (Fig. [2\)](#page-16-0) is a general guidance, which accrues from the comparison of the results of the existing bibliography. The categorization of pulse durations and felds of research and their connection with the diferent TTMs is based on what is considered as more acceptable from the majority of the existing bibliography. So, because the above mind map is only a general guidance, it does not mean that not following it, will necessarily lead to wrong results. However, this mind map can save valuable time from researchers, as they will be able to choose the most appropriate model according to what they study, so they will not need to do extended trials with diferent TTMs.

# **7 State‑of‑the‑Art Regarding the Modeling of Ultrashort Pulsed Lasers and Recommendations**

All the simulations above are modeling the laser sources with Gaussian temporal distributions. However, the experimental studies advocate those pulses generated from ultrashort lasers are not always Gaussian. Specifcally, chirping, mode-locking and narrow linewidth techniques, used to produce ultrashort lasers can give diferent shapes, such as hyperbolic secant and Lorentzian [\[75](#page-29-29)]. Jain et al. [[76](#page-29-30)] compared the efect of Gaussian, hyperbolic secant and Lorentzian temporal-profles of a laser pulse on the transference of laser energy into the

## PDF page 18

energy of the ions under strong radiation pressure regime. They found out that the Lorentzian pulse describes more accurately the energy transference to the ions. Terzic et al. [77] investigated the Compton scattering, which is observed at high laser intensities that are produced with a combination of chirping and higher order harmonics techniques. These incident laser pulses were modeled with Gaussian, Lorentzian and hyperbolic secant distributions.

Other researchers modelled laser sources with only hyperbolic secant temporal distributions. Halford [78] modelled the picosecond solid-state laser pulses with a hyperbolic secant equation, in order to study the effect of non-resonant dispersion in a propagation medium. Mollenauer et al. [79] modelled the single-mode picosecond Nd:YAG laser with hyperbolic secant distribution, in order to examine the narrowing of pulses close to the soliton period. In [80], Chen et al. used a hyperbolic secant equation to describe a sub-picosecond semiconductor monolithic passive Colliding Pulse Mode-locking (CPM) laser, which is widely involved in metal dying. Moreover, Piovella [81] showed that the irradiation emitted by a free electron laser was best approximated by a hyperbolic secant equation. Melinger et al. [82] studied the excitation of molecules at high vibration states by using an ultrashort pulsed laser, modelled with a hyperbolic secant distribution. Chan and Liu [83] investigated the effect of Raman scattering and third order dispersion on the optimum compression ratio and the compressed pulse width of a femtosecond mode-locked Nd:YAG laser. In order to model the laser, a hyperbolic secant equation was used. Kablukov et al. [84] developed a hyperbolic secant model to describe a Yb-doped fiber laser. The hyperbolic secant spectrum of the laser was then validated by spectral experiments with a cladding-pumped Yb-fiber laser. Shixing et al. [85] studied the transmission characteristics of a mode-locked laser. In this paper, the pulses were assumed to be hyperbolic secant. Singh et al. [75] applied optical rectification, which is widely used in Nd: YAG lasers, to pulses with hyperbolic secant shapes.

Some fewer researchers have modeled the laser sources with Lorentzian temporal distributions. Laser Induced Plasma (LIP) is widely used in microfabrication. LIP can be produced by Nd:YAG lasers [86]. According to Rosas-Roman et al. [87], lasers that produce LIP are best approximated by Lorentzian or combination of Gaussian and Lorentzian (also known as Voigt) equations. Petrovic and Miladinovic [88] compared the effect of Gaussian and Lorentzian laser beam profiles on the distribution of energy of ionized photoelectrons. The results were validated by experiments with a CO<sub>2</sub> laser and the main conclusion of this study was that the spatial and temporal distribution of laser beams strongly affected the energy distribution.

# 8 Theory Regarding the Implementation of Computational Methods on Heat Transfer Equations and the TTM

In all the above studies, in order to solve the Partial Deferential Equations (PDEs) that describe the TTM, various computational methods have been used. Some researchers solved the PDEs analytically, whereas others solved them numerically. The numerical methods used are: Finite Difference Method (FDM), Finite Element Method (FEM), Finite Volume Method (FVM), Meshless Methods (MM), Molecular Dynamics (MD) and Artificial Neural Networks (ANNs).

All the above methods have their advantages and disadvantages. In order to choose which one method is the most appropriate for each different TTM problem, it is firstly necessary to understand how each method works. For this reason, the classical Fourier heat conduction Eq. (2) is solved below with all these different methods. For reasons of simplification, it will be assumed that  $\rho$ ,  $C_p$ , k and S are constant.

#### 8.1 Analytical Methods

As an example of how to solve a heat equation analytically, the below simplest possible form of this problem is solved:

$$\rho C_p \frac{\partial T}{\partial t} = k \frac{\partial^2 T}{\partial x^2} \tag{77}$$

with initial conditions: T(x, 0) = f(x) and boundary conditions: T(0, t) = T(L, t) = 0.

As it is observed above, this is a very simple heat equation of a 1D rod without any heat sources (S = 0). To solve this problem, the method of separation of variables [89] is used, so it is assumed that:

<!-- lines of the running head, figures and margins, from the PDF text layer -->

incident laser pulses were modeled with Gaussian, Lorentzian and hyperbolic secant distributions.  
hyperbolic secant temporal distributions. Halford [78]  
with Lorentzian temporal distributions. Laser Induced  
can be produced by Nd:YAG lasers [86]. According to  
and Lorentzian laser beam profiles on the distribution  
V. E. Alexopoulou, A. P. Markopoulos  
As it is observed by the papers above, till now, hyperbolic secant and Lorentzian temporal laser beam models  
have, mainly, been used to study the lasers’ optical characteristics and properties. On the other hand, according to  
the authors’ best knowledge, no hyperbolic secant or Lorentzian temporal laser beam models were found to be used  
in laser-matter interaction simulations. Furthermore, no  
TTMs that use hyperbolic secant or Lorentzian temporal  
distributions for the laser sources were found. However,  
to accurately describe experimental situations. Thus, as  
modelling of the ultrashort pulsed laser sources of TTMs  
and compare the accuracy of the results with those of the

## PDF page 19

$$T(x,t) = X(x)\overline{T}(t) \tag{78}$$

Thus, from the boundary conditions, it is calculated that:

$$T(0,t) = 0 \Longrightarrow X(0)\overline{T}(t) = 0, \forall t \Longrightarrow X(0) = 0 \tag{79}$$

$$T(L,t) = 0 \Longrightarrow X(L)\overline{T}(t) = 0, \forall t \Longrightarrow X(L) = 0 \tag{80}$$

Moreover.

$$\frac{\partial T}{\partial t} = X\bar{T}' \text{ and } \frac{\partial^2 T}{\partial x^2} = X'' \bar{T} \tag{81}$$

So, by rewriting the heat equation with the separated variables:

$$X\bar{T}' = \frac{k}{\rho C_p} X'' \bar{T} = \sum \frac{\rho C_p}{k} \frac{\bar{T}'}{T} = \frac{X''}{X}$$

$$= const. = \sum \begin{cases} \bar{T}' = \frac{k}{\rho C_p} \cdot const. \cdot T \\ X'' = const. \cdot X \end{cases} \tag{82}$$

To solve the  $X'' = const. \cdot X$ , three cases are taken into consideration.

## 8.1.1 Case 1: *const.* = $\lambda^2 > 0$ , $\lambda > 0$

$$X'' - \lambda^2 X = 0 => X(x) = Ae^{\lambda x} + Be^{-\lambda x} \tag{83}$$

And from the boundary conditions:

$$X(0) = 0 \Longrightarrow A + B = 0 \Longrightarrow A = -B$$

$$X(L) = 0 \Longrightarrow Ae^{\lambda L} - Ae^{-\lambda L}$$
$$= 0 \Longrightarrow A(e^{2\lambda L} - 1)$$
$$= 0, \lambda > 0, L > 0 \Longrightarrow A = B$$
$$= 0(trivial solution)$$

#### 8.1.2 Case 2: const. = 0

$$X'' = 0 \Longrightarrow X' = A \Longrightarrow X = Ax + B \tag{84}$$

and from the boundary conditions:

$$X(0) = 0 => B = 0$$

$$X(L) = 0 => AL = 0, L > 0 => A = 0$$
(trivial solution)

# 8.1.3 Case3: *const.* = $-\lambda^2 < 0$ , $\lambda > 0$

$$X'' + \lambda^2 X = 0 \Longrightarrow X(x) = A\cos(\lambda x) + B\sin(\lambda x) \tag{85}$$

and from the boundary conditions:

$$X(0) = 0 \Longrightarrow A = 0$$

$$X(0) = 0 \Longrightarrow A = 0$$

$$X(L) = 0 \Longrightarrow Bsin(\lambda L) = 0 \Longrightarrow sin$$

$$(\lambda L) = 0 \text{ and for non trivial solution:}$$

$$\lambda L = n\pi, \ n = 1, 2, \dots \Longrightarrow \lambda = \frac{n\pi}{L} \text{ with } n = 1, 2, \dots$$

So.

$$X(x) = B_n \sin\left(\frac{n\pi}{L}x\right) \tag{86}$$

Moreover,

$$\bar{T}' = \frac{k}{\rho C_p} \cdot const. \cdot T = -\frac{k}{\rho C_p} \left(\frac{n\pi}{L}\right)^2$$

$$T => \bar{T} = C_n e^{-\frac{k}{\rho C_p} \left(\frac{n\pi}{L}\right)^2 t} \tag{87}$$

Given that  $T(x, t) = X(x)\overline{T}(t)$  and assuming that  $A_n = B_n C_n$  then:

$$T(x,t) = \sum_{n=1}^{\infty} A_n \sin(\frac{n\pi}{L}x) e^{-\frac{k}{\rho C_p} \left(\frac{n\pi}{L}\right)^2 t} \tag{88}$$

From the initial conditions:

$$T(x,0) = \sum_{n=1}^{\infty} A_n sin\left(\frac{n\pi}{L}x\right)$$

$$= f(x) multipling with sin\left(\frac{n\pi}{L}x\right) and integrating from 0 to L$$

$$\int_0^L f(x) sin\left(\frac{n\pi}{L}x\right) dx$$

$$= \int_0^L \sum_{n=1}^{\infty} A_n sin\left(\frac{n\pi}{L}x\right) sin\left(\frac{n\pi}{L}x\right) dx$$

$$= \sum_{n=1}^{\infty} \int_0^L A_n sin\left(\frac{n\pi}{L}x\right) sin\left(\frac{n\pi}{L}x\right) dx$$

$$= \sum_{n=1}^{\infty} \int_0^L A_n sin\left(\frac{n\pi}{L}x\right) sin\left(\frac{n\pi}{L}x\right) dx \tag{89}$$

It is known from mathematics that:

$$\int_{0}^{L} \sin\left(\frac{n\pi}{L}x\right) \sin\left(\frac{n\pi}{L}x\right) dx = \begin{cases} 0, n \neq m \\ \frac{L}{2}, n = m \end{cases} \tag{90}$$

So,

<!-- lines of the running head, figures and margins, from the PDF text layer -->

A Critical Assessment Regarding Two‑Temperature Models: An Investigation of the Different…  
X(L) = 0 =\\> Bsin(𝜆L) = 0 =\\> sin  
X(L) = 0 =\\> Ae𝜆L − Ae−𝜆L

## PDF page 20

Fig. 3 Grid of discretized points of an FDM model


$$\int_{0}^{L} f(x) sin\left(\frac{n\pi}{L}x\right)$$

$$dx = \sum_{n=1}^{\infty} \int_{0}^{L} A_{n} sin\left(\frac{n\pi}{L}x\right) sin\left(\frac{n\pi}{L}x\right)$$
forthecase of  $n = m \to \frac{L}{2}$  for all the other cases  $\to 0$ 

$$dx \Rightarrow \qquad \Rightarrow \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad$$

By substituting (91) to (88), eventually the analytical solution is:

$$T(x,t) = \sum_{n=1}^{\infty} \frac{2}{L} \left( \int_{0}^{L} f(x) \sin\left(\frac{n\pi}{L}x\right) dx \right) \sin\left(\frac{n\pi}{L}x\right) e^{-\frac{k}{\rho C_{p}} \left(\frac{n\pi}{L}\right)^{2} t} \tag{92}$$

As it is observed, even for the simplest form of heat Eq. (1D, zero heat sources and boundary conditions), the calculations are rather complicated. Now, given that TTM problems involve the combination of various phenomena (convection, radiation, heat sources, ablation, conjunction of  $T_e$  and  $T_i$ , etc.), the complexity increases drastically and only some highly simplified versions of these problems can be solved analytically. Furthermore, these analytical calculations require deep mathematical knowledge, which sometimes is out of the interests of an engineer. On the contrary, in the engineering and industrial world, lasers are used in very complex manufacturing processes (with complex geometries and combination of various phenomena), which makes the calculations of the TTMs with only analytical methods

impossible. For this reason, various numerical methods have been used to solve the TTM problems.

#### 8.2 Numerical Methods

#### 8.2.1 Finite Difference Method (FDM)

The basic idea behind FDM is to discretize the control volume/surface of the problem with a grid of a finite number of points. As an example, the following 2D grid (Fig. 3) is given:

In this example, the space of the control surface has been discretized by (I+1) points (with a distance of  $\Delta x$  in between them) according the x-axis and (J+1) points (with a distance of  $\Delta y$ ) according the y-axis. Each of these points has its own temperature. For the random point (i,j), its temperature is symbolized as  $T_{i,j}$ .

For reasons of better visual understanding, the above example gives a 2D grid. However, the grid and the symbol of temperature can be generalized in order to include and the discretization according the z-axis. If it is assumed that the control volume is discretized with (K+1) points according the z-axis, then the temperature at the random point (i,j,k) is symbolized as  $T_{i,j,k}$ .

Now, if the temperature of each point changes with time, then it is necessary to, also, add a time discretization to the problem. Usually, in the simulation the time discretization is implemented as an appropriate time step that has been set by the researcher. If it is assumed that the duration of the phenomenon is from 0 to L, then the temperature at the random point (i,j,k) at the random time l is symbolized as  $T_{i,i,k,l}$ .

In order to understand how the FDM solves a problem, the following 3D heat equation with a constant heat source is given as an example:

$$\rho C_p \frac{\partial T}{\partial t} = k \left[ \frac{\partial^2 T}{\partial x^2} + \frac{\partial^2 T}{\partial y^2} + \frac{\partial^2 T}{\partial z^2} \right] + S \tag{93}$$

To solve this equation with FDM [90], the following Taylor expansions (explicit method) are needed:


$$\frac{\partial T}{\partial t} = \frac{T_{i,j,k,l+1} - T_{i,j,k,l}}{\Delta t} \tag{94}$$


$$\frac{\partial^2 T}{\partial x^2} = \frac{T_{i-1,j,k,l} - 2T_{i,j,k,l} + T_{i+1,j,k,l}}{\Delta x^2} \tag{95}$$

$$\frac{\partial^2 T}{\partial v^2} = \frac{T_{i,j-1,k,l} - 2T_{i,j,k,l} + T_{i,j+1,k,l}}{\Delta v^2} \tag{96}$$

$$\frac{\partial^2 T}{\partial z^2} = \frac{T_{i,j,k-1,l} - 2T_{i,j,k,l} + T_{i,j,k+1,l}}{\Delta z^2} \tag{97}$$

## PDF page 21

The above Taylor expansion is based on the explicit method. If it is desired to use the implicit method then the only difference is that the "l" should be substituted by "l+1" in the Taylor expansions of  $\frac{\partial^2 T}{\partial x^2}$ ,  $\frac{\partial^2 T}{\partial y^2}$  and  $\frac{\partial^2 T}{\partial x^2}$ . Except from the explicit and implicit methods, also other methods have been developed, such as Crank–Nicholson [91], which lead to more accurate results, but are more complicated.

By discretizing the 3D heat equation with the explicit Taylor expansions, then:

$$\begin{split} &\rho C_{p} \frac{T_{i,j,k,l+1} - T_{i,j,k,l}}{\Delta t} \\ &= k \left[ \frac{T_{i-1,j,k,l} - 2T_{i,j,k,l} + T_{i+1,j,k,l}}{\Delta x^{2}} \right. \\ &\quad + \frac{T_{i,j-1,k,l} - 2T_{i,j,k,l} + T_{i,j+1,k,l}}{\Delta y^{2}} + \frac{T_{i,j,k-1,l} - 2T_{i,j,k,l} + T_{i,j,k+1,l}}{\Delta z^{2}} \right] \\ &\quad + S = > T_{i,j,k,l+1} = (\Delta t/\rho C_{p}) \left( S + \rho C_{p} \frac{T_{i,j,k,l}}{\Delta t} \right. \\ &\quad + k \left[ \frac{T_{i-1,j,k,l} - 2T_{i,j,k,l} + T_{i+1,j,k,l}}{\Delta x^{2}} + \frac{T_{i,j-1,k,l} - 2T_{i,j,k,l} + T_{i,j+1,k,l}}{\Delta y^{2}} \right. \\ &\quad + \frac{T_{i,j,k-1,l} - 2T_{i,j,k,l} + T_{i,j,k+1,l}}{\Delta z^{2}} \right] \right) \end{split}$$

Some of the temperatures of the above discretized equation are known (initial and boundary conditions), whereas some other temperatures are unknown, so they need to be predicted as a first step and then with iterations to be corrected. These iterations will continue till the correct temperature is found for each point and for each time step.

As it is observed in the process above, in FDM, the control volume is discretized by a set of nodes. The results (temperatures) are calculated only for these nodes. An advantage of this method is that it requires generally less computational power than that of other numerical methods. On the other hand, the non-continuity of the heat flux due to the points-discretization is a severe disadvantage, which makes the solution less realistic. Finally, although the FDM grid is pretty accurate at discretizing rectangular geometries and very-large-scale simulations, it cannot easily handle curved boundaries. Thus, it is difficult to accurately simulate ablation with FDM.

#### 8.2.2 Finite Element Method (FEM)

In order to understand how FEM works, the same heat Eq. (93), as with FDM, will be solved now with FEM. This equation can be equally written as:

$$\rho C_{p} \frac{\partial T}{\partial t} - k \left[ \frac{\partial^{2} T}{\partial x^{2}} + \frac{\partial^{2} T}{\partial y^{2}} + \frac{\partial^{2} T}{\partial z^{2}} \right]$$

$$= S = > \rho C_{p} \frac{\partial T}{\partial t} + \nabla (-k) \nabla T$$

$$= S = > \rho C_{p} \frac{\partial T}{\partial t} + \nabla \cdot \mathbf{q} = S \text{ in } \Omega \tag{99}$$

To apply the FEM, the above equation is implemented and weighted with a test function  $\varphi$  [91]:

$$\int_{\Omega} \rho C_p \frac{\partial T}{\partial t} \varphi dV + \int_{\Omega} (\nabla \cdot \mathbf{q}) \varphi dV = \int_{\Omega} S \varphi dV \tag{100}$$

According to the divergence theorem [92], applied to  $q\varphi$ :

$$\int_{\Omega} \nabla \cdot (\boldsymbol{q}\varphi) dV = \int_{\partial\Omega} (\boldsymbol{q}\varphi) \cdot \boldsymbol{n} dA \tag{101}$$

However,

$$\int_{\Omega} \nabla \cdot (\boldsymbol{q}\varphi) dV = \int_{\Omega} (\nabla \cdot \boldsymbol{q}) \varphi dV + \int_{\Omega} \boldsymbol{q} \cdot \nabla \varphi dV \tag{102}$$

So.


$$\int_{\Omega} (\nabla \cdot \mathbf{q}) \varphi dV + \int_{\Omega} \mathbf{q} \cdot \nabla \varphi dV$$

$$= \int_{\partial \Omega} (\mathbf{q} \varphi) \cdot \mathbf{n} dA \Rightarrow \int_{\Omega} (\nabla \cdot \mathbf{q}) \varphi dV$$

$$= -\int_{\Omega} \mathbf{q} \cdot \nabla \varphi dV + \int_{\partial \Omega} (\mathbf{q} \varphi) \cdot \mathbf{n} dA \tag{103}$$

By substituting  $\int (\nabla \cdot \boldsymbol{q}) \varphi dV$  to (100):

$$\int_{\Omega} \rho C_{p} \frac{\partial T}{\partial t} \varphi dV - \int_{\Omega} \mathbf{q} \cdot \nabla \varphi dV 
+ \int_{\partial \Omega} (\mathbf{q} \varphi) \cdot \mathbf{n} dA 
= \int_{\Omega} S \varphi dV (weak formulation) \tag{104}$$

The test function  $\varphi$  most commonly is a polynomial. However, it can also be another function or have a constant value

In order to solve a problem with FEM, firstly the control surface (2D FEM) or the control volume (3D FEM) should be discretized by mesh elements. In order to calculate the temperature of each node, the above Eq. (104) should be solved for each mesh element *h*, as shown in Fig. 4.

The Fig. 4 above shows an example of a 2D triangular mesh elements discretization. To calculate the temperature at an internal node (for example the red node), the following equation is used [93]:

## PDF page 22

Fig. 4 Triangular FEM mesh

$$\int_{\Omega} \rho_h C_{p,h} \frac{\partial \mathbf{T}_h}{\partial t} \varphi_h dV - \int_{\Omega} \mathbf{q}_h \cdot \nabla \varphi_h dV = \int_{\Omega} S_h \varphi_h dV \tag{105}$$

In this case,  $\varphi$  is zero for all the elements, except from the surrounding "pink" elements. So, only these elements support the "red" node and only for these nodes the equation above is calculated.

On the other hand, to calculate the temperature at a boundary node (for example the green node), the following equation is used [94]:

$$\int_{\Omega} \rho_{h} C_{p,h} \frac{\partial T_{h}}{\partial t} \varphi_{h} dV - \int_{\Omega} \mathbf{q}_{h} \cdot \nabla \varphi_{h}$$

$$dV + \int_{\partial \Omega} (\mathbf{q}_{h} \varphi_{h}) \cdot \mathbf{n} dA = \int_{\Omega} S_{h} \varphi_{h} dV \tag{106}$$

Fig. 5 Triangular FVM cells

In this case,  $\varphi$  is zero for all the elements, except from those with an edge (in 2D) or a face (in 3D) on the boundary. So, for example the green node is supported only by the green elements and not by the blue.

As it is observed above, FEM is a very symmetric method and the flux boundary conditions can directly and naturally be imposed, so there is no need for any computationally expensive reconstruction methods, in contrast with FVM (as it will be analyzed below). This is a major advantage of this method. On the other hand, the main disadvantage of the method is that the global statement for FEM (over the whole domain) guarantees only global conservation, but not local conservation. This means that the net flux is in balance only over the domain boundaries and not over the boundaries of each element. In some cases, this may lead to unrealistic results (for example temperatures below 0 K) [95].

#### 8.2.3 Finite Volume Method (FVM)

In order to understand how FVM works, the same as previously heat Eq. (93) is solved. To find out the equations that will be used by the FVM, the same process is followed as with FEM (Eq. (100)-(104)). The only difference to these

Fig. 6 Schematic representation of MMs data centers

## PDF page 23

equations is that in FVM, the weak formulation is a special case of the Eq. (104) of FEM. Specifically, in FVM,  $\varphi = 1$ , so the FVM weak formulation is [96]:

$$\int_{\Omega} \rho_{h} C_{p,h} \frac{\partial \mathbf{T}_{h}}{\partial t} \varphi_{h} dV - \int_{\Omega} \mathbf{q}_{h} \cdot \nabla \varphi_{h}$$

$$dV + \int_{\partial \Omega} (\mathbf{q}_{h} \varphi_{h}) \cdot \mathbf{n}$$

$$dA = \int_{\Omega} S_{h} \varphi_{h} dV \tag{107}$$

To apply the FVM, firstly, the control surface or the control volume should be discretized into cells. In the example below, the cells are triangular (Fig. 5). Moreover, in contrast with FEM, in FVM each cell is assumed to be an individual domain  $\Omega_h$ . So, in FVM, the temperature calculated by the Eq. (107) is estimated in a "theoretical" point in the middle of the cell.

As it is observed, in FVM heat flux is estimated by the same equation for both internal and boundary cells. However, because the temperature is estimated only for the center point of each cell, the boundaries of each cell are not well defined. To solve this problem, FVM needs to be completed by a reconstruction method, which typically is a local interpolation between the neighboring cells. The disadvantage of the reconstruction method is that increases the computational complexity and time of the simulation, which is the main drawback of the FVM. On the other hand, the advantage of FVM is that it solves the heat equation for each cell (local statement), which leads to local conservation, as the net flux in each cell is always in balance.

#### 8.2.4 Meshless Methods (MMs)

In order to understand how MMs work, it is important, firstly, to introduce what the Radial-Basis Function Interpolation (RBF) [97] is. Temperature *T* (as any other field variable) can be expanded by a finite number of functions:

$$T(x, y, z, t) = \sum_{j=1}^{N} a_j X_j(x, y, z, t) \tag{108}$$

where *a* is the expansion coefficient, which is defined by least squares method or direct collocation of the temperature at the data centers and *X* is an expansion function.

Commonly, in MMs, RBF are used as expansion functions. Many different types of RBF exist (polyharmonics splines, Gaussian, multiquadrics), however in this MM example, the inverse Muliquadrics RBF is used:

$$X_{j}(x, y, z, t) = \left[r_{j}^{2}(x, y, z, t) + c^{2}\right]^{-\frac{1}{2}} \tag{109}$$

where c is a curve shape parameter, which is defined ad-hoc and  $r_j$  is the Euclidean distance of a field point from the data center and is estimated for a given t as:

$$r_j(x, y, z, t) = \sqrt{(x - x_j)^2 + (y - y_j)^2 + (z - z_j)^2} \tag{110}$$

where  $x_i$ ,  $y_i$ ,  $z_i$  are the data center coordinates.

In order to understand how MMs work, the same heat Eq. (93), as previously, is solved. Firstly, a finite number of NB and NI data centers [98] are assumed on the boundary and inside the domain, respectively (Fig. 6):

According to (108), temperature T can be written for NB + NI data centers as:

$$T(x, y, z, t) = \sum_{j=1}^{NB+NI} a_j X_j(x, y, z, t) \tag{111}$$

So, by substituting the above function (111) to the heat Eq. (93):

$$\rho C_p \frac{\partial T}{\partial t} - k \left[ \frac{\partial^2 T}{\partial x^2} + \frac{\partial^2 T}{\partial y^2} + \frac{\partial^2 T}{\partial z^2} \right] = \rho C_p \frac{\partial T}{\partial t} - k \nabla^2 T$$

$$=\sum_{j=1}^{NB+NI}a_{j}[\rho C_{p}\frac{\partial X_{j}(x,y,z,t)}{\partial t}-k\nabla^{2}X_{j}(x,y,z,t)]=S=>$$

$$\begin{split} X_{j}(x,y,z,t) &= \left[r_{j}^{2}(x,y,z,t) + c^{2}\right]^{-\frac{1}{2}} = > \nabla^{2}X_{j}(x,y,z,t) = \frac{1}{c^{2}} \left[\frac{r_{j}^{2}}{c^{2}} - 2\right] \left[\frac{r_{j}^{2}}{c^{2}} + 1\right]^{-\frac{5}{2}} \\ \Rightarrow \end{split}$$

$$\sum_{j=1}^{NB+NI} a_j \left\{ \rho C_p \frac{\partial \left[ r_j^2(x,y,z,t) + c^2 \right]^{-\frac{1}{2}}}{\partial t} - \frac{k}{c^2} \left[ \frac{r_j^2}{c^2} - 2 \right] \left[ \frac{r_j^2}{c^2} + 1 \right]^{-\frac{5}{2}} \right\} = S = > 0$$

$$\varphi_{j}(x,y,z,t) = \rho C_{p} \frac{\partial \left[r_{j}^{2}(x,y,z,t) + c^{2}\right]^{-\frac{1}{2}}}{\partial t} - \sum_{j=1}^{NB+NI} a_{j} \left\{ \rho C_{p} \frac{\partial X_{j}(x,y,z,t)}{\partial t} - \frac{k}{c^{2}} \left[\frac{r_{j}^{2}}{c^{2}} - 2\right] \left[\frac{r_{j}^{2}}{c^{2}} + 1\right]^{-\frac{5}{2}} \right\}$$

$$\Rightarrow \Rightarrow$$

Fig. 7 Schematic representation of the combination of MD with FEM

## PDF page 24

$$= \sum_{j=1}^{NB+NI} a_j \varphi_j(x, y, z, t) = S \tag{112}$$

Then, the same substitutions should be applied and to the boundary conditions. Afterwards, these relations should be solved with iterations regarding the chosen time step, in order to calculate the temperature of each data center for all the time intervals.

In MMs, a type of connection (mesh, grid) between the nodes is not required, thus all the extensive properties (for example mass and kinetic energy) are applied into single nodes and not into mesh elements. This may lead to ill-conditioned equations, so it is necessary to choose appropriate interpolation functions, such as RBF. However, these expansion functions increase drastically the computational time, which is the main disadvantage of the method. On the other hand, the absence of mesh makes it easier to solve Lagrangian equations, where the nodes can move around regarding the velocity field. This is a huge advantage for the solution of fluid dynamics and large-deformations problems, such as the movement of the melting pool and the simulation of the ablation, respectively.

Fig. 8 Algorithm followed for the calculations of the combined MD/FEM model



#### 8.2.5 Molecular Dynamics (MD)

For the microscopic solution of the heat transfer Eq. (93), usually MD are combined with a macroscopical method (FEM, FDM, FVM) described previously. As an example, in this review paper, MD are combined with FEM [99] (Fig. 7).

In Fig. 7, MD particles (controlled only be the MD system) are shown as black dots, whereas the open circles (controlled only by the FEM system) represent the nodes of the elements (each blue triangle is one element) and the black nodes into open circles represent the combined node-particle (controlled by both FEM and MD systems).

In FEM, the researcher sets a time step  $\Delta t_{FEM}$  and the solver estimates the T through the heat Eq. (93) for each node of each element and for each  $\Delta t_{FEM}$ . Then, for the node-particles, the temperature calculated for each node and for each  $\Delta t_{FEM}$ , is transformed into MD-particle velocity through the equation [98]:

$$T = \frac{1}{3k_B} m_p v_p \cdot v_p \tag{113}$$

where  $k_B$  is the Boltzmann constant,  $m_p$  is the MD-particle mass and  $v_p$  is the MD-particle velocity.

For the MD simulation, researcher should set another time step  $\Delta t_{MD}$ , which is usually smaller than  $\Delta t_{FEM}$ , so that it can estimate the MD-particle motion. Then, in order to estimate the movement of the neighbor MD-particles (black dots without open circles), a potential function that takes as reference point the node-particle is used. Usually, in TTM the potential function is an electric potential that combines the position of the desired MD-particle with the position of the neighbor particle-node. Then, the movement for both MD-particles and node-particles is estimated for each  $\Delta t_{MD}$  regarding the Newton motion equation, which is integrated according to the Verlet integration method (which is explained later). When all the  $\Delta t_{MD}$  that are included in one  $\Delta t_{FFM}$  are estimated, then the new temperature for each node is calculated with FEM and the same process as previously is repeated for the calculation of the particles' movement for the new  $\Delta t_{FFM}$  interval (Fig. 8).

To better understand how MD work, the basic theory of MD computations is given below. Specifically, to deeper understand the mechanism of heat transfer, knowledge of the microscopical phenomena is also necessary. However, extending the macroscopic analysis to microscopic spatial and temporal conditions is an inefficient method. Thus, in order to investigate the microscopic phenomena, it is necessary to introduce the Molecular Dynamics (MD) simulations.

In MD, the Newton's equation of motion is solved for each molecule/atom/particle:

## PDF page 25

$$m_p \frac{d^2 \mathbf{r_p}}{dt^2} = \mathbf{F_p} = -\frac{\partial \Phi}{\partial \mathbf{r_p}} \tag{114}$$

where r, F are the position vector and the force vector, respectively and the index p refers to the p-th particle. $\Phi$  is the potential energy of the system, which can be estimated by:

$$\Phi = \sum_{p} \sum_{q \ge 1} \varphi(r_{pq}) \tag{115}$$

where  $\varphi$  is the effective pair potential and  $r_{pq}$  is the distance between the p-th and q-th particles.

The simplest way to estimate the pair potential is with the Lennard–Jones potential function:

$$\varphi(r_{pq}) = 4\varepsilon \left[ \left( \frac{\sigma}{r_{pq}} \right)^{12} - \left( \frac{\sigma}{r_{pq}} \right)^{6}$$
 (116)

where  $\sigma$  and  $\varepsilon$  are length and energy scales, respectively.

This function is appropriate to express the potentials of monoatomic molecules (Ne, Ar, Kr, Xe). However, this function is not so accurate into expressing the potentials of metallic molecules. Although, estimation of system potential through pair-potentials is the simplest method, its validity is questionable. Thus, it is necessary to move to many-body potentials for the estimation of the heat transfer system potential. The most appropriate system potential for metals, which is calculated via many-body potentials is the Embedded Atom Method (EAM) [100]:

$$\Phi = \sum_{p} H_p \left( \sum_{q \neq p} \rho_q^a (r_{pq}) \right) + \frac{1}{2} \sum_{p, q(q \neq 1)} \varphi(r_{pq}) \tag{117}$$

where H is the embedded function and it represents the energy needed to move particle p into the electron cloud,  $\rho^a$  is the spherically averaged atomic electron density and  $\varphi$  is the electrostatic pair-potential, which can be estimated regarding the Coulomb potentials:

$$\varphi(r_{pq}) = \frac{1}{4\pi\varepsilon_o} \sum_{p} \frac{Z_p}{|r_q - r_p|} \tag{118}$$

where  $\varepsilon_o$  is the vacuum permittivity and Z is the electron charge.

Thus, from (117) and (118)  $\Phi$  can be written as:

$$\Phi = \sum_{p} H_{p} \left( \sum_{q \neq p} \rho_{q}^{a} (r_{pq}) \right) + \frac{1}{8\pi\varepsilon_{o}} \sum_{q(q \neq 1)} \sum_{p} \frac{Z_{p}}{|r_{q} - r_{p}|}$$

$$\tag{119}$$

So, from (114) and (119) Newton equation of motion is written:

(114) 
$$m_{p} \frac{d^{2} \mathbf{r}_{p}}{dt^{2}} = F_{p}$$

$$= -\frac{\partial}{\partial \mathbf{r}_{p}} \left[ \sum_{p} H_{p} \left( \sum_{q \neq p} \rho_{q}^{a}(r_{pq}) \right) \right]$$

$$e.\Phi \text{ is}$$

$$= \frac{1}{8\pi\epsilon_{o}} \sum_{q(q \neq 1)} \sum_{p} \frac{Z_{p}}{\left| r_{q} - r_{p} \right|}$$

$$(120)$$

Then (120) is solved numerically with Verlet integration. The Verlet integration uses the following algorithm [101]:

$$\mathbf{r}_{p}\left(t + \Delta t_{MD}\right) = \mathbf{r}_{p}(t) + \left.\frac{d\mathbf{r}_{p}}{dt}\right|_{t} \Delta t_{MD} + \frac{1}{2} \left.\frac{d^{2}\mathbf{r}_{p}}{dt^{2}}\right|_{t} \Delta t_{MD}^{2} \tag{121}$$

$$\frac{d\mathbf{r_p}}{dt}\bigg|_{t+\Delta t_{MD}} = \frac{d\mathbf{r_p}}{dt}\bigg|_{t} + \frac{\frac{d^2\mathbf{r_p}}{dt^2}\bigg|_{t} + \frac{d^2\mathbf{r_p}}{dt^2}\bigg|_{t+\Delta t_{MD}}}{2} \Delta t_{MD} \tag{122}$$

The implementation scheme of this algorithm uses the following steps:

(1) (1) Calculation of

$$\frac{d\mathbf{r}_{p}}{dt}\bigg|_{t=\frac{1}{2}\Delta t_{MD}} = \frac{d\mathbf{r}_{p}}{dt}\bigg|_{t} + \frac{1}{2}\frac{d^{2}\mathbf{r}_{p}}{dt^{2}}\bigg|_{t}\Delta t_{MD} \tag{123}$$

(2) (2) Calculation of

$$\mathbf{r}_{p}\left(t + \Delta t_{MD}\right) = \mathbf{r}_{p}(t) + \left.\frac{d\mathbf{r}_{p}}{dt}\right|_{t + \frac{1}{2}\Delta t_{MD}} \Delta t_{MD} \tag{124}$$

(3) (3) Derivation of

$$\frac{(d^2r_p)}{(dt^2)}\Big|_{(t+\Delta t_{MD})}$$
 from  $\phi$  using  $r_p(t+\Delta t_{MD})$ 

(4) Calculation

$$\left. \frac{d\mathbf{r_p}}{dt} \right|_{t+\Delta t_{MD}} = \left. \frac{d\mathbf{r_p}}{dt} \right|_{t+\frac{1}{2}\Delta t_{MD}} + \frac{1}{2} \left. \frac{d^2 \mathbf{r_p}}{dt^2} \right|_{t+\Delta t_{MD}} \Delta t_{MD} \tag{125}$$

The major advantage of MD simulations is that they increase the microscopic understanding of heat transfer phenomena, such as the three-phase interface (solid surface, liquid melting pool and evaporation), nucleation theory, shock wave propagation, etc. that cannot be studied with any macroscopic methods, discussed previously. The main limitation of MD is that it requires a great amount of time, in order to give results, as very short time steps are taken (in order to

<!-- lines of the running head, figures and margins, from the PDF text layer -->

A Critical Assessment Regarding Two‑Temperature Models: An Investigation of the Different…  
rp t + ΔtMD = rp (t) +  
\\| ΔtMD +  
\\|t+ΔtMD  
ΔtMD  
rp t + ΔtMD = rp (t) +  
ΔtMD  
ΔtMD

## PDF page 26

**Fig. 9** Schematic representation of an ANN

Fig. 10 Schematic representation of NN training process

be able to describe phenomena with duration of some fs) and a very large number of MD-particles are needed [102].

#### 8.2.6 Artificial Neural Network (ANN)

Many different ANNs have been developed. To solve the heat transfer partial differential equation, the most well-known ANN method is the Physics Informed Neural Nets (PINNs). In this example, PINNs will be used to solve the heat Eq. (93). ANNs learn better when the equations are dimensionless, so the following variables are introduced [103]:

$$T^* = \frac{T - T_o}{T_o} \tag{126}$$

$$x^* = \frac{x}{x_L} \text{ and } y^* = \frac{y}{y_L} \text{ and } z^* = \frac{z}{z_L} \tag{127}$$

$$t^* = \frac{t}{t_L} \tag{128}$$

where  $T_o$ ,  $(x_L, y_L, z_L)$  and  $t_L$  are reference temperature, lengths and time, respectively.

By replacing these variables to (93) the following dimensionless equation is acquired:

$$\rho C_p \frac{\partial T^*}{\partial t^*} = k \left[ \frac{\partial^2 T^*}{\partial x^{*2}} + \frac{\partial^2 T^*}{\partial y^{*2}} + \frac{\partial^2 T^*}{\partial z^{*2}} \right] + S \tag{129}$$

However, for computational simplicity in this example, from now on  $x^*$  will be the generalized length that will symbolize all the lengths regarding the x, y and z-axis. Moreover, in this example,  $T^*$  is the only unknown, thus only one ANN is needed, called NN. Also, it is assumed that the inputs of NN are  $x^*$  and  $t^*$  and the output is  $u^*$ , which represents the temperature. A simple NN, which consists of only 3 hidden layers and 2 hidden units per hidden layer is given in Fig. 9.

In this NN diagram (Fig. 9),  $z_i^j$  is the output of the i-th hidden unit of the j-th hidden layer,  $W_{k,i}^j$  symbolizes the weight with which the output  $z_k^{j-1}$  is multiplied and the result of this multiplication is, then, added to the sum of the i-th hidden unit of the j-th hidden layer,  $b_i^j$  is the bias, which is added to the i-th hidden unit of the j-th hidden layer,  $\Sigma$  is the sum symbol and  $\sigma$  is the activation function, which is applied to the sum of the node's inputs. Activation function can be linear, sigmoid, hyperbolic tangent, etc. However, usually in heat transfer problems the hyperbolic tangent function is used:

## PDF page 27

$$\sigma(y) = \frac{e^{y} - e^{-y}}{e^{y} + e^{-y}} \tag{130}$$

where y is the sum of the node's inputs.

This NN can be generalized for L hidden layers and M hidden units in each hidden layer. Moreover, in order to symbolize the inputs and the outputs, it is assumed that the  $x^*$  input is the  $1^{st}$  unit of the  $0^{th}$  layer,  $t^*$  input is the  $2^{nd}$  unit of the  $0^{th}$  layer and  $u^*$  is the  $1^{st}$  unit of the (L+1) layer. Thus,  $u^*$  can be expressed as:

$$u^* = \sum_{k=1}^{M} (W_{k,1}^{L+1} z_k^L) + b_1^{L+1} \tag{131}$$

where

$$z_i^1 = \sigma(W_{1,i}^1 x^* + W_{2,i}^1 t^* + b_i^1) \tag{132}$$

$$z_{i}^{j} = \sigma \left[ \sum_{k=1}^{M} \left( W_{k,i}^{j} z_{k}^{j-1} + b_{i}^{j} \right) \right] \tag{133}$$

where:

$$j = 2, ..., L$$

$$i = 1, \dots, M$$

$$k = 1, \dots, M$$

During the training of the ANN, each pair of  $x^*$  and  $t^*$  inputs give a  $u^*$  output. This  $u^*(x^*, t^*)$  output is compared to the value of  $T^*(x^*, t^*)$ . This comparison is carried out through a loss function. This process is given schematically in Fig. 10. In this example, loss function  $J_{LOSS}$  is calculated as:

$$J_{LOSS} = \frac{1}{N} \sum_{i=1}^{N} \left| u^* \left( x_i^*, t_{des}^* \right) - T^* \left( x_i^*, t_{des}^* \right) \right|^2 \tag{134}$$

where N is the number of training points selected and  $t_{des}^*$  is the desired time for which the loss function is calculated.

 $J_{LOSS}$  is estimated for each  $t^*$  of the training set. Then, an optimization method, such as Adam optimization [104] or L-BFGS [105], is used to optimize the weights and biases. The analysis of these optimization methods is out of the targets of the current review paper and thus the reader is referred to the corresponding citations. The ANN is executed again and again with the newest weights and biases in each repetition till the loss function goes below the set error threshold. Moreover, via trial-and-error tests by the researcher, the optimum number of hidden layers and hidden units should be determined.

The main advantages of the usage of ANN to solve the heat transfer equation or the TTM problems are the ability of ANN to work with incomplete knowledge and produce data to complete the missing information and their ability for machine learning, as ANN are trained to make decisions on their own for similar events. On the other hand,

Fig. 11 Mind map for the selection of the most appropriate computational method for solving TTMs

<!-- lines of the running head, figures and margins, from the PDF text layer -->

A Critical Assessment Regarding Two‑Temperature Models: An Investigation of the Different…

## PDF page 28

the limitation of ANN is the requirement for many training points, which may not be available or they may need very expensive experiments in order to be acquired. Furthermore, the accuracy of ANN in TTM problems is questionable, as Te cannot be acquired experimentally and thus the training set is based only on simulation results acquired with FDM, FVM, FEM, etc. However, all numerical methods contain errors on their own, so the combination of the numerical errors with the ANN-errors leads to highly inaccurate results. Thus, it is suggested to use ANN only for some very general predictions and then to move on to a numerical method for more details [\[106](#page-30-28)].

# **8.3 Mind Map for the Selection of the Most Appropriate Computational Method for Solving TTMs**

As observed, many diferent computational methods to solve TTMs exist and each one of them has its advantages and disadvantages. So, to help researchers decide which one of these methods is more appropriate regarding the targets of each specifc study, a mind map (Fig. [11](#page-26-0)) is created.

However, it should be noted that this mind map (Fig. [11\)](#page-26-0) is only a general guidance, which accrues from the comparison of the results of the existing bibliography. The categorization of the computational targets and their connection with the diferent computational methods that solve TTMs is based on what is considered as more acceptable from the majority of the existing bibliography. So, because this mind map is a general guidance, it does not mean that not following it will, necessarily, lead to wrong results. However, this mind map can save valuable time from researchers, as they will be able to choose the most appropriate computational method according to their computational targets, so they will not need to do extended trials with diferent computational methods.

# **9 Conclusions**

The current work is a review paper, which presents, analyzes and compares all the basic TTMs, the ultrashort pulsed lasers models and the computational method, used to solve the TTM equations, appeared into the literature.

• From the comparison of the diferent TTMs it is concludes that PTS is more appropriate for 10*ps* ≤ *tp* ≤ 1*ns*, whereas all the PTS, HTS, DHTS, STS and DPL can be used for *tp* ≤ 10*ps*. However, for *tp* ≤ 10*ps* the accuracy of the results increases as moving from PTS to HTS and to DHTS. Furthermore, models, such as STS and DPL

- can also study the electron drift velocity and macroscopical parameters, respectively.
- From the analysis of the diferent ultrashort pulsed laser sources it is shown that the laser spot can be described spatially with a Gaussian distribution regarding the x and y-axis, an uniform distribution that follows the Beer-Lambert law regarding the z-axis and temporally with either rectangular, Gaussian, hyperbolic secant or Lorentzian distributions.
- From the comparison of all the diferent computational methods, it is shown that analytical methods can be used for oversimplifed TTMs, ANNs are appropriate only for rough temperature predictions, FDM is suitable for fast computations, FEM and FVM give highly accurate and realistic results, MM are used when large deformations and/or fuid dynamics are included and MD are appropriate for microscopical studies, such as the movement of the particles.

The novelty of the current review paper is that it organizes and visualizes all these conclusions regarding the diferent TTMs and laser source models into mind maps that can be easily used by researchers to help them choose the most appropriate TTM and laser source model for their specifc case study parameters. Furthermore, another novelty of the current review paper is that it makes recommendations for future work regarding the more accurate and realistic modelling of the ultrashort pulsed laser sources.

**Funding** Open access funding provided by HEAL-Link Greece.

# **Declarations**

**Conflict of Interest** On behalf of all authors, the corresponding author states that there is no confict of interest.

**Open Access** This article is licensed under a Creative Commons Attribution 4.0 International License, which permits use, sharing, adaptation, distribution and reproduction in any medium or format, as long as you give appropriate credit to the original author(s) and the source, provide a link to the Creative Commons licence, and indicate if changes were made. The images or other third party material in this article are included in the article's Creative Commons licence, unless indicated otherwise in a credit line to the material. If material is not included in the article's Creative Commons licence and your intended use is not permitted by statutory regulation or exceeds the permitted use, you will need to obtain permission directly from the copyright holder. To view a copy of this licence, visit<http://creativecommons.org/licenses/by/4.0/>.

# **References**

- 1. Dubey AK, Yadava V (2008) Laser beam machining-A review. Int J Mach Tools Manuf 48(6):609–628. [https://doi.org/10.](https://doi.org/10.1016/j.ijmachtools.2007.10.017) [1016/j.ijmachtools.2007.10.017](https://doi.org/10.1016/j.ijmachtools.2007.10.017)
- 2. Wise S (2013) Laser Fundamentals. GIS Fundamental. CRC Press, Boca Raton

## PDF page 29

- 3. Eichhorn M (1989) *Laser Physics, From Principles to Practical Work in the Lab. Springer, Switzerland*
- 4. Svelto O (1999) Principles of lasers. Sens Rev 19(4):325–326
- 5. Nolte S, Schrempel F, Dausinger F (2016) Ultrashort Pulse Laser Technology. Springer, Amsterdam
- 6. Kiran Kumar K, Samuel GL, Shunmugam MS (2019) Theoretical and experimental investigations of ultra-short pulse laser interaction on Ti6Al4V alloy. J Mater Process Technol 263:266–275. <https://doi.org/10.1016/j.jmatprotec.2018.08.028>
- 7. Sobolev SL (2016) Nonlocal two-temperature model: application to heat transport in metals irradiated by ultrashort laser pulses. Int J Heat Mass Transf 94:138–144. [https://doi.org/10.1016/j.](https://doi.org/10.1016/j.ijheatmasstransfer.2015.11.075) [ijheatmasstransfer.2015.11.075](https://doi.org/10.1016/j.ijheatmasstransfer.2015.11.075)
- 8. Caceres CA (1976) New technology demands teamwork. Hospitals (Lond) 50(7):103–107
- 9. Ayars E (2006) An introduction to computer simulation methods: applications to physical systems (third edition). Am J Phys 74(7):652–653. <https://doi.org/10.1119/1.2219401>
- 10. Holman V (1999) *Heat Transfer (10th edition). McGraw-Hill, New York*
- 11. Gamaly EG, Rode AV (2013) Physics of ultra-short laser interaction with matter: from phonon excitation to ultimate transformations. Prog Quantum Electron 37(5):215–323. [https://doi.org/10.](https://doi.org/10.1016/j.pquantelec.2013.05.001) [1016/j.pquantelec.2013.05.001](https://doi.org/10.1016/j.pquantelec.2013.05.001)
- 12. Nicarel A, Oane M, Mihailescu IN, Ristoscu C (2021) Fourier two-temperature model to describe ultrafast laser pulses interaction with metals: A novel mathematical technique. Phys Lett A 392:127155. <https://doi.org/10.1016/j.physleta.2021.127155>
- 13. Anisimov S, Rethfeld B (1997) On the theory of ultrashort laser pulse interaction with a metal. Nonres Laser-Matter Interact 3093(1):192–203
- 14. Hohlfeld J, Wellershoff SS, Güdde J, Conrad U, Jähnke V, Matthias E (2000) Electron and lattice dynamics following optical excitation of metals. Chem Phys 251(1–3):237–258. [https://](https://doi.org/10.1016/S0301-0104(99)00330-4) [doi.org/10.1016/S0301-0104\(99\)00330-4](https://doi.org/10.1016/S0301-0104(99)00330-4)
- 15. Qiu TQ, Tien CL (1993) Heat transfer mechanisms during short-pulse laser heating of metals. J Heat Transfer 115(4):835–841. <https://doi.org/10.1115/1.2911377>
- 16. L'Annunziata MF (2016) Cherenkov. Radioactivity. Elsevier, Amsterdam
- 17. Singh N (2004) Relaxation between electrons and surface phonons of a homogeneously photoexcited metal flm. Pramana - J Phys 63(5):1083–1087. <https://doi.org/10.1007/BF02704347>
- 18. Kaganov M, Lifshitz I, Tanatarov L (1957) Relaxation between Electrons and the Crystalline Lattice, J. Exptl. Theoret. Phys., 4(2):232–237
- 19. Allen PB (1987) Theory of thermal relaxation of electrons in metals. Phys Rev Lett 59(13):1460–1463. [https://doi.org/10.](https://doi.org/10.1103/PhysRevLett.59.1460) [1103/PhysRevLett.59.1460](https://doi.org/10.1103/PhysRevLett.59.1460)
- 20. Joseph DD, Preziosi L (1989) Heat waves. Rev Mod Phys 61(1):41–73. <https://doi.org/10.1103/RevModPhys.61.41>
- 21. Brorson SD, Fujimoto JG, Ippen EP (1987) Dynamics in thin gold films. Phys Rev Lett 59(17):1962–1965
- 22. Maurer MJ (1969) Relaxation model for heat conduction in metals. J Appl Phys 40(13):5123–5130. [https://doi.org/10.](https://doi.org/10.1063/1.1657362) [1063/1.1657362](https://doi.org/10.1063/1.1657362)
- 23. Cattaneo C (1958) A form of heat conduction equation which eliminates the paradox of instantaneous propagation. Compte Rendus 247:431–433
- 24. Vernotte P (1958) Les paradoxes de la theorie continue de l'equation de la chaleur. Compte Rendus 246:3154–3155
- 25. Mochnacki B, Paruch M (2013) Cattaneo-Vernotte equation identification of relaxation time using evolutionary algorithms. J Appl Math Comput Mech 12(4):97–102. [https://doi.org/10.](https://doi.org/10.17512/jamcm.2013.4.12) [17512/jamcm.2013.4.12](https://doi.org/10.17512/jamcm.2013.4.12)

- 26. Majchrzak E (2012) Parabolic and hyperbolic two-temperature models of microscopic heat transfer: Comparison of numerical solutions. Mater Sci Forum 706–709:1454–1459
- 27. Chen JK, Beraun JE (2001) Numerical study of ultrashort laser pulse interactions with metal films. Numer Heat Transf Part A Appl 40(1):1–20. [https://doi.org/10.1080/104077801300348](https://doi.org/10.1080/104077801300348842) [842](https://doi.org/10.1080/104077801300348842)
- 28. Chen JK, Tzou DY, Beraun JE (2006) A semiclassical two-temperature model for ultrafast laser heating. Int J Heat Mass Transf 49(1–2):307–316. [https://doi.org/10.1016/j.ijheatmasstransfer.](https://doi.org/10.1016/j.ijheatmasstransfer.2005.06.022) [2005.06.022](https://doi.org/10.1016/j.ijheatmasstransfer.2005.06.022)
- 29. Ashcroft N, Mermin I (1976) *Solid State Physics*. Harcourt, Orlando
- 30. Qiu TQ, Tien CL (1992) Short-pulse laser heating on metals. Int J Heat Mass Transf 35(3):719–726. [https://doi.org/10.1016/](https://doi.org/10.1016/0017-9310(92)90131-B) [0017-9310\(92\)90131-B](https://doi.org/10.1016/0017-9310(92)90131-B)
- 31. Jiang L, Tsai HL (2005) Improved two-temperature model and its application in ultrashort laser heating of metal films. J Heat Transfer 127(10):1167–1173.<https://doi.org/10.1115/1.2035113>
- 32. Liboff R (2003) *Kinetic Theory Classical, Quantum, and Relativistic Descriptions*. Springer, New York
- 33. Jiang L, Tsai HL (2004) Prediction of crater shape in femtosecond laser ablation of dielectrics. J Phys D Appl Phys 37(10):1492–1496.<https://doi.org/10.1088/0022-3727/37/10/012>
- 34. Jiang L, Tsai HL (2005) Energy transport and material removal in wide bandgap materials by a femtosecond laser pulse. Int J Heat Mass Transf 48(3–4):487–499. [https://doi.org/10.1016/j.](https://doi.org/10.1016/j.ijheatmasstransfer.2004.09.016) [ijheatmasstransfer.2004.09.016](https://doi.org/10.1016/j.ijheatmasstransfer.2004.09.016)
- 35. Yu Tzou D (1993) An engineering assessment to the relaxation time in thermal wave propagation. Int J Heat Mass Transf 36(7):1845–1851. [https://doi.org/10.1016/S0017-9310\(05\)](https://doi.org/10.1016/S0017-9310(05)80171-1) [80171-1](https://doi.org/10.1016/S0017-9310(05)80171-1)
- 36. Bai C, Lavine AS (1995) On hyperbolic heat conduction and the second law of thermodynamics. J Heat Transfer 117(2):256–263. <https://doi.org/10.1115/1.2822514>
- 37. Zhang Z (2020) *Nano and Microscale Heat Transfer. Springer, Switzerland*
- 38. Tzou DY (1995) A unified field approach for heat conduction from macro- to micro-scales. J Heat Transfer 117(1):8–16. <https://doi.org/10.1115/1.2822329>
- 39. Wang L, Zhou X, Wei X (2007) Heat conduction: mathematical models and analytical solutions. Springer, Berlin
- 40. Saghebfar M, Tehrani MK, Darbani SMR, Majd AE (2017) Femtosecond pulse laser irradiation of gold/chromium double-layer metal flm: The role of interface boundary resistance in twotemperature model simulations. Thin Solid Films 636:464–473. <https://doi.org/10.1016/j.tsf.2017.06.032>
- 41. Masina BN, Bodkin R, Mwakikunga B, Forbes A (2011) Laser beam shaping for studying thermally induced damage. Laser Beam Shap XII 8130:81300H.<https://doi.org/10.1117/12.898514>
- 42. Chien SK, Tsai KT, Li YH, Wu YT, Chen WL (2020) A simple and accurate 3d numerical model for laser cladding. J Glob Hist 36:39–60.<https://doi.org/10.1017/jmech.2019.30>
- 43. Caiazzo F, Alfieri V (2018) Simulation of laser heating of aluminum and model validation via two-color pyrometer and shape assessment. Materials (Basel) 11(9):1506. [https://doi.org/10.](https://doi.org/10.3390/ma11091506) [3390/ma11091506](https://doi.org/10.3390/ma11091506)
- 44. Shchatsinin I (2009) Free Clusters and Free Molecules in Strong Shaped Laser Fields. Dissertation, Freie Universität Berlin
- 45. Advanced kinetics, "Mathematical description of ultrashort laser pulses," pp. 1–8, 2016, [Online]. [https://www.ethz.ch/content/](https://www.ethz.ch/content/dam/ethz/special-interest/chab/physical-chemistry/ultrafast-spectroscopy-dam/documents/lectures/advancedkineticsFS16/Exdef/advkin_exercise10.pdf) [dam/ethz/special-interest/chab/physical-chemistry/ultrafast-spect](https://www.ethz.ch/content/dam/ethz/special-interest/chab/physical-chemistry/ultrafast-spectroscopy-dam/documents/lectures/advancedkineticsFS16/Exdef/advkin_exercise10.pdf) [roscopy-dam/documents/lectures/advancedkineticsFS16/Exdef/](https://www.ethz.ch/content/dam/ethz/special-interest/chab/physical-chemistry/ultrafast-spectroscopy-dam/documents/lectures/advancedkineticsFS16/Exdef/advkin_exercise10.pdf) [advkin\\_exercise10.pdf](https://www.ethz.ch/content/dam/ethz/special-interest/chab/physical-chemistry/ultrafast-spectroscopy-dam/documents/lectures/advancedkineticsFS16/Exdef/advkin_exercise10.pdf).

<!-- lines of the running head, figures and margins, from the PDF text layer -->

A Critical Assessment Regarding Two‑Temperature Models: An Investigation of the Different…

## PDF page 30

- 46. Zinn-Justin J (2004) Gaussian Integrals. In: Zinn-Justin J (ed) Path Integr Quantum Mech. Oxford University Press
- 47. Boreman J (2013) On behalf of the fsh. Fisheries 38(8):343. <https://doi.org/10.1080/03632415.2013.813484>
- 48. Sharif A, Farid N, Wang M, Choy KL, O'Connor GM (2022) The role of fluence in determining the response of thin molybdenum films to ultrashort laser irradiation; from laser-induced crystallization to ablation via photomechanical ablation and nanostructure formation. Appl Surf Sci 592:153315. [https://doi.](https://doi.org/10.1016/j.apsusc.2022.153315) [org/10.1016/j.apsusc.2022.153315](https://doi.org/10.1016/j.apsusc.2022.153315)
- 49. Ho JR, Grigoropoulos CP, Humphrey JAC (1995) Computational study of heat transfer and gas dynamics in the pulsed laser evaporation of metals. J Appl Phys 78(7):4696–4709. [https://doi.org/](https://doi.org/10.1063/1.359817) [10.1063/1.359817](https://doi.org/10.1063/1.359817)
- 50. Yilbas BS, Shuja SZ (1997) Heat transfer analysis of laser heated surfaces—conduction limited case. Appl Surf Sci 108(1):167– 175. [https://doi.org/10.1016/S0169-4332\(96\)00570-3](https://doi.org/10.1016/S0169-4332(96)00570-3)
- 51. Oane M, Mihailescu IN, Sava B (2019) The linearized fourier thermal model applied to Au nanoparticles 1D and 2D lattices under intense nanoseconds laser irradiation pulses. J Mater Sci Eng 08(01):1–6. <https://doi.org/10.4172/2169-0022.1000513>
- 52. Kaba IK, Dai W (2005) A stable three-level finite difference scheme for solving the parabolic two-step model in a 3D microsphere heated by ultrashort-pulsed lasers. J Comput Appl Math 181(1):125–147.<https://doi.org/10.1016/j.cam.2004.11.024>
- 53. Zhai S, Huang L, Weng Z, Dai W (2020) Parabolic two-step model and accurate numerical scheme for nanoscale heat conduction induced by ultrashort-pulsed laser heating. J Comput Appl Math 369:112591.<https://doi.org/10.1016/j.cam.2019.112591>
- 54. Shen S, Dai W, Cheng J (2020) Fractional parabolic two-step model and its accurate numerical scheme for nanoscale heat conduction/. J Comput Appl Math 375:112812. [https://doi.org/10.](https://doi.org/10.1016/j.cam.2020.112812) [1016/j.cam.2020.112812](https://doi.org/10.1016/j.cam.2020.112812)
- 55. Balasubramni T, Kim SH, Jeong SH (2009) Enhanced two temperature modeling of ultrashort laser ablation for the investigation of thermionic emission characteristics. Appl Surf Sci 255(24):9601–9604. [https://doi.org/10.1016/j.apsusc.2009.04.](https://doi.org/10.1016/j.apsusc.2009.04.080) [080](https://doi.org/10.1016/j.apsusc.2009.04.080)
- 56. Fang R, Wei H, Li Z, Zhang D (2012) Improved two-temperature model including electron density of states effects for Au during femtosecond laser pulses. Solid State Commun 152(2):108–111. <https://doi.org/10.1016/j.ssc.2011.10.031>
- 57. Liu Q, Xu B, Zhang Y, Wang X, Mei X, Wang X (2021) Picosecond laser sintering of silver paste printed by laser induced forward transfer. Opt Laser Technol 135:106712. [https://doi.org/](https://doi.org/10.1016/j.optlastec.2020.106712) [10.1016/j.optlastec.2020.106712](https://doi.org/10.1016/j.optlastec.2020.106712)
- 58. Schmidt V, Husinsky W, Betz G (2002) Ultrashort laser ablation of metals: pump-probe experiments, the role of ballistic electrons and the two-temperature model. Appl Surf Sci 197(198):145– 155. [https://doi.org/10.1016/S0169-4332\(02\)00318-5](https://doi.org/10.1016/S0169-4332(02)00318-5)
- 59. Naldo SB, Bernotas AV, Donovan BF (2020) Understanding the sensitivity of the two-temperature model for electron-phonon coupling measurements. J Appl Phys 128(8):085102. [https://](https://doi.org/10.1063/5.0019719) [doi.org/10.1063/5.0019719](https://doi.org/10.1063/5.0019719)
- 60. Yamashita Y, Yokomine T, Ebara S, Shimizu A (2006) Heat transport analysis for femtosecond laser ablation with molecular dynamics-two temperature model method. Fusion Eng Des 81(8):1695–1700. [https://doi.org/10.1016/j.fusengdes.2005.09.](https://doi.org/10.1016/j.fusengdes.2005.09.011) [011](https://doi.org/10.1016/j.fusengdes.2005.09.011)
- 61. Bora A, Dai W, Wilson JP, Boyt JC (2021) Neural network method for solving parabolic two-temperature microscale heat conduction in double-layered thin films exposed to ultrashortpulsed lasers. Int J Heat Mass Transf 178:121616. [https://doi.](https://doi.org/10.1016/j.ijheatmasstransfer.2021.121616) [org/10.1016/j.ijheatmasstransfer.2021.121616](https://doi.org/10.1016/j.ijheatmasstransfer.2021.121616)

- 62. Liu KC (2007) Analysis of thermal behavior in multi-layer metal thin films based on hyperbolic two-step model. Int J Heat Mass Transf 50(7–8):1397–1407. [https://doi.org/10.1016/j.ijheatmass](https://doi.org/10.1016/j.ijheatmasstransfer.2006.09.018) [transfer.2006.09.018](https://doi.org/10.1016/j.ijheatmasstransfer.2006.09.018)
- 63. Tunç KMM, Günay ME, Bayata F (2020) "Analysis of the thermalization dynamics of two-layer thin films irradiated by femtosecond laser. Optik (Stuttg) 208(164137):2020. [https://doi.org/](https://doi.org/10.1016/j.ijleo.2019.164137) [10.1016/j.ijleo.2019.164137](https://doi.org/10.1016/j.ijleo.2019.164137)
- 64. Chen JK, Beraun JE, Grimes LE, Tzou DY (2002) Modeling of femtosecond laser-induced non-equilibrium deformation in metal films. Int J Solids Struct 39(12):3199–3216. [https://doi.org/10.](https://doi.org/10.1016/S0020-7683(02)00242-1) [1016/S0020-7683\(02\)00242-1](https://doi.org/10.1016/S0020-7683(02)00242-1)
- 65. Dai W, Niu T (2008) A finite difference scheme for solving a nonlinear hyperbolic two-step model in a double-layered thin flm exposed to ultrashort-pulsed lasers with nonlinear interfacial conditions. Nonlinear Anal Hybrid Syst 2(1):121–143. [https://](https://doi.org/10.1016/j.nahs.2007.07.001) [doi.org/10.1016/j.nahs.2007.07.001](https://doi.org/10.1016/j.nahs.2007.07.001)
- 66. Ren Y, Chen JK, Zhang Y (2012) Modeling of ultrafast phase changes in metal films induced by an ultrashort laser pulse using a semi-classical two-temperature model. Int J Heat Mass Transf 55(5–6):1620–1627. [https://doi.org/10.1016/j.ijheatmasstransfer.](https://doi.org/10.1016/j.ijheatmasstransfer.2011.11.018) [2011.11.018](https://doi.org/10.1016/j.ijheatmasstransfer.2011.11.018)
- 67. Yang CY (2014) Estimation of the heat source of laser pulses by a dual-phase-lag model. Int J Heat Mass Transf 73:358–364. <https://doi.org/10.1016/j.ijheatmasstransfer.2014.01.054>
- 68. Dutta J, Biswas R, Kundu B (2020) Analytical solution of dualphase-lag based heat transfer model in ultrashort pulse laser heating of A6061 and Cu3Zn2 nano flm. Opt Laser Technol 128:106207.<https://doi.org/10.1016/j.optlastec.2020.106207>
- 69. Qiu T, Tien C, Shannon M, Russo R (1994) Gold Films During Nanosecond Laser Pulse. J Experimental Heat Transfer, 7:175–188
- 70. Hector LG, Kim WS, Ozisik MN (1992) Hyperbolic heat conduction due to a mode locked laser pulse train. Int J Eng Sci 30(12):1731–1744. [https://doi.org/10.1016/0020-7225\(92\)](https://doi.org/10.1016/0020-7225(92)90091-T) [90091-T](https://doi.org/10.1016/0020-7225(92)90091-T)
- 71. Liu Y, Li L, Lou Q (2019) A hyperbolic lattice Boltzmann method for simulating non-Fourier heat conduction. Int J Heat Mass Transf 131:772–780. [https://doi.org/10.1016/j.ijheatmass](https://doi.org/10.1016/j.ijheatmasstransfer.2018.11.110) [transfer.2018.11.110](https://doi.org/10.1016/j.ijheatmasstransfer.2018.11.110)
- 72. Niu T, Dai W (2009) A hyperbolic two-step model based finite difference scheme for studying thermal deformation in a doublelayered thin flm exposed to ultrashort-pulsed lasers. Int J Therm Sci 48(1):34–49. [https://doi.org/10.1016/j.ijthermalsci.2008.02.](https://doi.org/10.1016/j.ijthermalsci.2008.02.001) [001](https://doi.org/10.1016/j.ijthermalsci.2008.02.001)
- 73. Shen J, Zhang X (2022) Analysis of dual-phase-lag heat conduction in a two-dimensional slab heated by a moving annular laser pulse. Appl Math Model 105:160–178. [https://doi.org/10.1016/j.](https://doi.org/10.1016/j.apm.2021.12.024) [apm.2021.12.024](https://doi.org/10.1016/j.apm.2021.12.024)
- 74. Xu BB, Gao XW, Cui M (2021) High precision simulation and analysis of non-Fourier heat transfer during laser processing". Int J Heat Mass Transf 178:121574. [https://doi.org/10.1016/j.ijhea](https://doi.org/10.1016/j.ijheatmasstransfer.2021.121574) [tmasstransfer.2021.121574](https://doi.org/10.1016/j.ijheatmasstransfer.2021.121574)
- 75. Singh RK, Singh M, Rajouria SK, Sharma RP (2017) High power terahertz radiation generation by optical rectification of a shaped pulse laser in axially magnetized plasma. Phys Plasmas 24(10):103103.<https://doi.org/10.1063/1.4994296>
- 76. Jain V, Soni KK, Maheshwari KP, Malav H, Jaiman NK (2015) Effect of laser-pulse-shape on the transference of laser energy into the energy of fast ions in radiation pressure dominant regime. Indian J Pure Appl Phys 53(12):785–789
- 77. Terzić B, Reeves C, Krafft GA (2016) Combining harmonic generation and laser chirping to achieve high spectral density in Compton sources. Phys Rev Accel Beams 19(4):1–8. [https://doi.](https://doi.org/10.1103/PhysRevAccelBeams.19.044403) [org/10.1103/PhysRevAccelBeams.19.044403](https://doi.org/10.1103/PhysRevAccelBeams.19.044403)

<!-- lines of the running head, figures and margins, from the PDF text layer -->

V. E. Alexopoulou, A. P. Markopoulos

## PDF page 31

- 78. Halford C (1971) The effect of non-resonant dispersion on short hyperbolic secant laser pulses. Physics Letters, 35A(5):357–358
- 79. Mollenauer LF, Tomlinson WJ, Stolen RH, Gordon JP (1983) Extreme Picosecond Pulse Narrowing Via the Soliton Effect in Single-Mode Optical Fibers. Optics Letters, 8(5): 204. [https://](https://doi.org/10.1364/cleo.1983.thq4) [doi.org/10.1364/cleo.1983.thq4.](https://doi.org/10.1364/cleo.1983.thq4)
- 80. Chen YK, Wu MC, Tanbun-Ek T, Logan RA, Chin MA (1991) Subpicosecond monolithic colliding-pulse mode-locked multiple quantum well lasers. Appl Phys Lett 58(12):1253–1255. [https://](https://doi.org/10.1063/1.104327) [doi.org/10.1063/1.104327](https://doi.org/10.1063/1.104327)
- 81. Piovella N (1991) A hyperbolic secant solution for the superradiance in free electron lasers. Opt Commun 83(1–2):92–96. [https://](https://doi.org/10.1016/0030-4018(91)90528-L) [doi.org/10.1016/0030-4018\(91\)90528-L](https://doi.org/10.1016/0030-4018(91)90528-L)
- 82. Melinger JS (1995) Selective excitation of vibrational overtones in an anharmonic ladder with frequency- and amplitude- modulated laser pulses. Choice Rev Online 33(9):33–1251
- 83. Chan KC, Liu HF (1995) Short pulse generation by higher order soliton-effect compression: effects of optical fiber characteristics. IEEE J Quantum Electron 31(12):2226–2235. [https://doi.org/10.](https://doi.org/10.1109/3.477751) [1109/3.477751](https://doi.org/10.1109/3.477751)
- 84. Kablukov SI, Zlobina EA, Podivilov EV, Babin SA (2012) Output spectrum of Yb-doped fiber lasers. Opt Lett 37(13):2508. <https://doi.org/10.1364/ol.37.002508>
- 85. Shixing T, Liling Y, Xincai Z, Teng H, Jianzhang L, Qixian P (2013) Nonlinear effects of hyperbolic secant pulse transmission in fiber. Infrared and Laser Engineering, 42(10): 9–11
- 86. Zakuskin AS, Labutin TA (2022) Spectrochimica Acta Part B : atomic spectroscopy processing of thomson scattering spectra for diagnostics of laser-induced plasma. Spectrochim Acta Part B At Spectrosc 190:106394. [https://doi.org/10.1016/j.sab.2022.](https://doi.org/10.1016/j.sab.2022.106394) [106394](https://doi.org/10.1016/j.sab.2022.106394)
- 87. Maldonado JL (2017) Spectrochimica Acta part B simultaneous height adjust fitting : An alternative automated fitting procedure for laser-induced plasma spectra composed by multiple Lorentzian profiles. Spectrochim Acta Part B At Spectrosc 134:1–5. <https://doi.org/10.1016/j.sab.2017.05.004>
- 88. Petrović VM, Miladinović TB (2014) Influence of the spatial and temporal distribution of an incident laser beam profile on the energy distribution of ionized photoelectrons. J Exp Theor Phys 119(4):651–656.<https://doi.org/10.1134/S1063776114100082>
- 89. Wanxie Z, Xiangxiang Z (1993) Method of separation of variables and Hamiltonian system. Numer Methods Partial Differ Equ 9(1):63–75. <https://doi.org/10.1002/num.1690090107>
- 90. Wicaksana A (2016) Conservative finite-difference methods on general grids. CRC Press, Boca Raton
- 91. Jin B, Li B, Zhou Z (2018) An analysis of the crank-nicolson method for subdiffusion. IMA J Numer Anal 38(1):518–541. <https://doi.org/10.1093/imanum/drx019>
- 92. Markvorsen S (2006) The direct Flow parametric Proof of Gauss ' Divergence Theorem revisited. pp. 1–24, [Online]. [https://](https://orbit.dtu.dk/en/publications/the-direct-flow-parametric-proof-of-gauss-divergence-theorem-revisited(197c67b5-6a5e-4d9d-866e-1ad50052fafb).html) [orbit.dtu.dk/en/publications/the-direct-fow-parametric-proof](https://orbit.dtu.dk/en/publications/the-direct-flow-parametric-proof-of-gauss-divergence-theorem-revisited(197c67b5-6a5e-4d9d-866e-1ad50052fafb).html)[of-gauss-divergence-theorem-revisited\(197c67b5-6a5e-4d9d-](https://orbit.dtu.dk/en/publications/the-direct-flow-parametric-proof-of-gauss-divergence-theorem-revisited(197c67b5-6a5e-4d9d-866e-1ad50052fafb).html)[866e-1ad50052fafb\).html](https://orbit.dtu.dk/en/publications/the-direct-flow-parametric-proof-of-gauss-divergence-theorem-revisited(197c67b5-6a5e-4d9d-866e-1ad50052fafb).html).

- 93. Zienkiewicz O, Taylor R, Zhu J (2005) "Finite Element Method for Solid and Structural Mechanics. Elseiver, Amsterdam
- 94. Bunting CF (2008) Introduction to the finite element method". IEEE Int Symp Electromagn Compat. [https://doi.org/10.1109/](https://doi.org/10.1109/ISEMC.2008.4652216) [ISEMC.2008.4652216](https://doi.org/10.1109/ISEMC.2008.4652216)
- 95. Pentenrieder B (2005) Finite Element Solutions of Heat Conduction Problems in Complicated 3D Geometries Using the Multigrid Method. Diploma Thesis, Technische Universitat Munchen
- 96. Eymard R, Gallouet T, Herbin R (2000) Finite Volume Methods. In: Ciarlet P, Lions J, Handbook of Numerical Analysis, 7th edn, Elsevier, Amsterdam, pp. 713–1018
- 97. Wright G (2003) Radial Basis Function Interpolation: Numerical and Analytical Developments. Dissertation, University of Colorado
- 98. Patel VG, Rachchh NV (2019) Meshless method—Review on recent developments. Mater Today Proc 26:1598–1603. [https://](https://doi.org/10.1016/j.matpr.2020.02.328) [doi.org/10.1016/j.matpr.2020.02.328](https://doi.org/10.1016/j.matpr.2020.02.328)
- 99. Smirnova JA, Zhigilei LV, Garrison BJ (1999) Combined molecular dynamics and finite element method technique applied to laser induced pressure wave propagation. Comput Phys Commun 118(1):11–16. [https://doi.org/10.1016/S0010-4655\(98\)00175-1](https://doi.org/10.1016/S0010-4655(98)00175-1)
- 100. Daw MS, Foiles SM, Baskes MI (1993) The embedded-atom method : a review of theory and applications. Mater Sci Rep. 9:251–310
- 101. Vorob'ev IN (2011) Molecular dynamics method for proteins with ionization-conformation coupling and equilibrium titration. Mol Biol (Mosk) 45(2):346–355
- 102. Li Q, Liu C (2012) Molecular dynamics simulation of heat transfer with effects of fluid-lattice interactions. Int J Heat Mass Transf 55(25–26):8088–8092. [https://doi.org/10.1016/j.ijhea](https://doi.org/10.1016/j.ijheatmasstransfer.2012.08.045) [tmasstransfer.2012.08.045](https://doi.org/10.1016/j.ijheatmasstransfer.2012.08.045)
- 103. Jain AK, Mao J, Mohiuddin KM (1996) Artificial neural networks: a tutorial. Computer 29(3):31–44. [https://doi.org/10.](https://doi.org/10.1109/2.485891) [1109/2.485891](https://doi.org/10.1109/2.485891)
- 104. Kingma DP, Ba JL, (2015) "Adam: A method for stochastic optimization," 3rd Int. Conf. Learn. Represent. ICLR 2015—Conf. Track Proc., pp. 1–15
- 105. Liu T, Li D (2007) Convergence of the BFGS-SQP method for degenerate problems. Numer Funct Anal Optim 28(7–8):927– 944. <https://doi.org/10.1080/01630560701405002>
- 106. Mijwil MM (2018) Artificial Neural Networks Advantages and Disadvantages. LinkedIn, no. March, pp. 1–2, [Online]. [https://](https://www.linkedin.com/pulse/artificial-neural-networks-advantages-disadvantages-maad-m-mijwel/) [www.linkedin.com/pulse/artificial-neural-networks-advantages](https://www.linkedin.com/pulse/artificial-neural-networks-advantages-disadvantages-maad-m-mijwel/)[disadvantages-maad-m-mijwel/](https://www.linkedin.com/pulse/artificial-neural-networks-advantages-disadvantages-maad-m-mijwel/).

**Publisher's Note** Springer Nature remains neutral with regard to jurisdictional claims in published maps and institutional affiliations.

<!-- lines of the running head, figures and margins, from the PDF text layer -->

A Critical Assessment Regarding Two‑Temperature Models: An Investigation of the Different…

