Source: https://doi.org/10.1088/1538-3873/abc761
PDF sha256: 1b575d021d991599fa886965c260aeb9e28a15a38e0882082e3d54c76a253f6b
License: CC-BY-3.0
Language: eng
Fidelity: machine-gated

# Transcription of woods_2021_asteroid_observations_transiting_exoplanet_survey.pdf

Transcription of `woods_2021_asteroid_observations_transiting_exoplanet_survey.pdf` in this directory, 16 pages; each `## PDF page` heading marks a page of the PDF.

Method: no page was sent to OCR; pages 1-16 from the PDF's own text layer (pdftotext version 26.11.0 with the TeX glyph-name table sha256 964f0780f6b9, one page at a time). No page was compared against its rendered image; OCR errors remain where a scan is unclear, so the PDF is the authority for every quotation.

## PDF page 1

Publications of the Astronomical Society of the Paciﬁc, 133:014503 (16pp), 2021 January

https://doi.org/10.1088/1538-3873/abc761

© 2021. The Author(s). Published by IOP Publishing Ltd on behalf of the Astronomical Society of the Paciﬁc (ASP). All rights reserved 

Asteroid Observations from the Transiting Exoplanet Survey Satellite:
Detection Processing Pipeline and Results from Primary Mission Data
Deborah F. Woods1 , Jessica D. Ruprecht1 , Michael C. Kotson1 , Erin L. Main1 , Elizabeth W. Evans1 ,
Jacob D. Varey1 , John E. Vaillancourt1 , Herbert E. M. Viggh1 , Joshua J. Brown2, and András Pál3,4,5,6
1

3

MIT Lincoln Laboratory, Space Systems and Technology, Lexington, MA 02421, USA; deborah.woods@ll.mit.edu
2
MIT Lincoln Laboratory, Optical Engineering, Lexington, MA 02421, USA
Konkoly Observatory, Research Centre for Astronomy and Earth Sciences, Konkoly-Thege Miklós út 15-17, 1121 Budapest, Hungary
4
Eötvös Loránd University, Department of Astronomy, Pázmány Péter sétány 1/A, 1117 Budapest, Hungary
5
ELTE Eötvös Loránd University, Institute of Physics, Pázmány Péter sétány 1/A, 1117 Budapest, Hungary
6
MIT Kavli Institute for Astrophysics and Space Research, 70 Vassar Street, Cambridge, MA 02109, USA
Received 2020 July 21; accepted 2020 November 4; published 2021 January 25

Abstract
The Transiting Exoplanet Survey Satellite (TESS) is a NASA Explorer-class mission designed for ﬁnding
exoplanets around nearby stars. TESS image data can also serve as a valuable resource for asteroid and comet
detection, including near-Earth objects (NEOs). In order to exploit the TESS image data for moving object
detection and potential object discovery, our team has developed an image processing pipeline as part of the
Lincoln Near-Earth Asteroid Research (LINEAR) program, sponsored by the NASA NEO Observations
Program. The LINEAR-TESS pipeline is currently in operation and reporting asteroid observations to the Minor
Planet Center. In this paper we discuss the algorithms and methodology utilized to push the limits of the
astrometric accuracy and photometric sensitivity of the TESS instrument for asteroid detection without a priori
information on the ephemerides of the objects, and report on observation statistics from the ﬁrst two years of
TESS mission data.
Key words: Solar system astronomy – Astronomy data analysis – Asteroids – Near-Earth objects – Astrometry –
Astronomy software

1. Introduction

identiﬁed as a resource for solar system science. Research by Pál
et al. (2018) explores the utility of TESS data for solar system
science and asteroid light curve measurements. Wong (2019)
analyzes light curves of solar system objects in the TESS image
data and demonstrates the value of TESS data for asteroid light
curve characterization. TESS observations of comet 46P/
Wirtanen provide detailed temporal characterization of a comet
outburst in a study by Farnham et al. (2019). Holman et al.
(2019) and Payne et al. (2019) discuss “shift-and-stack”
techniques to apply to slower moving targets for the detection
of faint outer solar system objects. Pál et al. (2020) create a
catalog of lightcurves of solar system objects in TESS data,
providing fundamental rotation characteristics for 9912 objects.
TESS image data can also serve as a valuable resource for
the discovery of new asteroids and comets, and for near-Earth
objects (NEOs) moving at angular rates up to a few deg day−1.
Asteroid discovery requires a completely different approach
than analyzing known objects whose locations within the TESS
images can be predicted from their ephemeris. In order to
exploit the TESS image data for moving object detection
and potential object discovery, our team has developed an
image processing pipeline as part of the Lincoln Near-Earth
Asteroid Research (LINEAR) program, sponsored by the

The Transiting Exoplanet Survey Satellite (TESS) is a NASA
Explorer-class mission led by the MIT Kavli Institute for
Astrophysics and Space Research (MKI) in partnership with
MIT Lincoln Laboratory, NASA’s Goddard Spaceﬂight Center,
Orbital ATK, NASA’s Ames Research Center, the HarvardSmithsonian Center for Astrophysics, the Aerospace Corporation,
and the Space Telescope Science Institute. Since launching in 2018
April, TESS has proven extremely successful in its mission to ﬁnd
exoplanets orbiting nearby stars (e.g., Huang et al. 2018; Dragomir
et al. 2019; Ricker 2019; Vanderspek et al. 2019; Wang et al.
2019). TESS data has also proven valuable for a range of science
applications including supernova detection (Vallely et al. 2019),
solar ﬂare observations (Günther et al. 2019), and astroseismology
(Handler et al. 2019).
Although the TESS instrument was not designed for an
asteroid search mission, TESS observes many asteroids in its
ﬁeld of view, particularly near the ecliptic plane, and has been
Original content from this work may be used under the terms
of the Creative Commons Attribution 3.0 licence. Any further
distribution of this work must maintain attribution to the author(s) and the title
of the work, journal citation and DOI.

1

## PDF page 2

Publications of the Astronomical Society of the Paciﬁc, 133:014503 (16pp), 2021 January
NASA Near-Earth Object Observations (NEOO) Program. The
software is substantially adapted from the existing LINEAR
processing pipeline, which was developed to detect asteroids in
data from the 3.5 m Space Surveillance Telescope (Viggh et al.
2015; Ruprecht et al. 2018). The LINEAR-TESS pipeline is
currently in operation and reporting asteroid observations
derived from TESS images to the Minor Planet Center (MPC7).
The MPC is supported by the NASA Planetary Defense
Coordination Ofﬁce and serves under the auspices of the
International Astronomical Union (IAU) as the central body
responsible for maintaining orbits on all minor planets,
including main-belt asteroids and near-Earth objects (NEOs).
In this paper we discuss the algorithms and methodology
utilized to push the limits of the astrometric accuracy and
photometric sensitivity of the TESS instrument for new object
discovery and measurements of known objects without
reference to their ephemerides. Generating the most accurate
and complete set of single-frame detections in the TESS full
frame images requires overcoming a number of challenges
inherent in a wide ﬁeld-of-view, space-based system. These
challenges include effects from differential velocity aberration
(DVA) that result from spacecraft motion relative to the optical
axis, signiﬁcant ﬁeld distortion due to the wide ﬁeld-of-view
optics, and an undersampled point-spread function (PSF)
designed for precision photometry. In the sections that follow
we discuss these challenges and methodologies for working
with the available data to maximize the return on moving object
detection. Section 2 provides background and context for the
TESS asteroid search program, and Section 3 gives an
overview of the TESS observatory. We describe details of
the detection processing pipeline in Section 4, including the
astrometric calibration in Section 4.3 and the image conditioning in Section 4.4. Section 5 contains the results of the data
processing, and Section 6 provides a brief summary.

934 NEOs and the number of objects larger in diameter than
140 m to be ∼25,000. Using those estimates and the latest
statistics on the number of known objects from JPL’s Center
for Near-Earth Object Studies (CNEOS8) this suggests that as
of 2020 February, survey completeness is ∼96% for objects 1
km or larger and ∼36% for objects >140 m in size. Hence, the
number of undiscovered large NEOs is substantial and the
effort to catalog them would beneﬁt from the processing of
suitable data for object detection wherever possible.
NASA’s NEOO Program within the Planetary Defense
Coordination Ofﬁce supports a range of asteroid search programs.
These programs include large ground-based optical telescopes for
efﬁcient search in deep, wide area surveys such as the Catalina Sky
Survey (Drake et al. 2009) and Pan-STARRS (Chambers et al.
2016), as well as smaller ground-based optical telescopes for short
forecast alerts such as the Asteroid Terrestrial-impact Last Alert
System (ATLAS; Tonry et al. 2018). The NEOO Program also
funds space-based asteroid detection at IR wavelengths under the
NEOWISE mission (Mainzer et al. 2014). The most productive
NEO discovery systems in the last three years have been PanSTARRS, Catalina, ATLAS, and NEOWISE (Figure 1). Of these
systems, only NEOWISE presently has access to the full southern
hemisphere and although future ground-based systems in the
southern hemisphere are planned, none of those systems are
currently operational.9
Although TESS does not reach the limiting magnitude or
survey efﬁciency of large ground-based systems like PanSTARRS or Catalina, the TESS mission provides a source of
publicly available data that can help to ﬁll the gap in coverage in
the southern hemisphere that cannot be observed by more
sensitive ground-based surveys. The TESS mission is a nearly allsky survey, covering the southern hemisphere in year 1 and the
northern hemisphere in year 2. The extended mission will observe
the southern hemisphere in year 3, and is expected to include
some coverage in the ecliptic plane in year 4 as well as partial
coverage of the northern hemisphere. The wide area coverage and
persistent monitoring of the TESS observing campaign are well
matched with the needs of an asteroid survey. Furthermore, TESS
maintains anti-solar pointing to reduce solar contamination and
maintain stable viewing conditions during science data collection
in its High Altitude Science Operations (HASO) mode, which
results in optimal viewing conditions for observing near-Earth
objects at opposition.

2. TESS Asteroid Search Role in Context
The motivation to utilize TESS data for asteroid detection
derives from the global concern for the potential threat of an
asteroid impact on Earth. In 1998, NASA committed before
Congress to detect and catalog 90% of Near-Earth Objects
(NEOs) larger than 1 km, with the recognition that an impact
from an object of that size would likely have worldwide effects,
including the possibility of extinction of the human race. A
2005 Congressional mandate extended the search target to
catalog 90% of objects of diameter 140 m or greater. The 2017
Science Deﬁnition Team (SDT; Stokes et al. 2017) report
quantiﬁes the ﬁnancial risks of an asteroid impact and ﬁnds that
the beneﬁts of funding nearly all asteroid search systems
signiﬁcantly outweigh the associated costs. The SDT report
assessed the expected number of objects larger than 1 km to be

3. Application of the TESS Observatory for Asteroid
Detection
Utilizing the TESS data for asteroid detection requires
careful consideration of the unique features inherent in a spacebased optical system. The TESS asteroid detection pipeline
8

7

Woods et al.

9

https://www.minorplanetcenter.net/

2

https://cneos.jpl.nasa.gov/
https://www.nature.com/articles/d41586-018-05969-2

## PDF page 3

Publications of the Astronomical Society of the Paciﬁc, 133:014503 (16pp), 2021 January

Woods et al.

Figure 1. Near-Earth Asteroid (>140 m) Discovery Statistics from JPL’s Center for Near-Earth Object Studies (CNEOS2). Reproduced with permission from CNEOS.

(Section 4) applies a moving object detection strategy which
relies on the “difference image” method. The difference image
in its basic form is the subtraction of a static sky image from
each individual image, which in the ideal case removes all nonmoving and non-varying sources such as most stars and
galaxies, while leaving the moving objects in the images. Any
effects that lead to non-static conditions create artifacts in the
subtracted image and negatively impact the sensitivity of the
moving object detection. Fortunately, the TESS mission was
designed to maintain observing conditions that are as stable as
possible to support the mission goals of sensitivity to planetary
transits. An overview of the observing strategy and the TESS
camera are discussed in Sections 3.1 and 3.2. We explore the
limits of image stability in a space-based optical system and
their impact on the asteroid pipeline in Sections 3.3 and 4.

to mitigate stray light performance. Figure 2 illustrates the sky
coverage in ecliptic latitude and longitude during years 1 and 2.
The four cameras are arranged along a line with camera 1
pointing closest to the ecliptic, then cameras 2, 3, and 4, such
that camera 4 covers the pole.
TESS full-frame images are made available to the public via
the Mikulski Archive for Space Telescopes (MAST10) at the
Space Telescope Science Institute (STScI) one sector at a time,
along with data release notes, supplemental engineering data,
and other science data products. Full-frame images are
collected continuously during each 27 days observing period;
this continuous stream of image data represents an advantageous feature that was not available from the Kepler mission.

3.1. Observing Strategy

The TESS optical design simultaneously maintains wide
ﬁeld-of-view (FOV, 24×24 square degrees) and colorcorrected images over a large bandpass (600–1000 nm). The
optics, and therefore the PSF, are tuned for optimal sensitivity
to exoplanets transiting F5 through M5 spectral type stars. The
TESS camera, by design, favors exoplanet detection around
cooler M-type stars. Sensitivity to longer wavelengths is
supported by the TESS devices, which are 100 μm thick, fully
depleted back-illuminated CCDs developed by MIT Lincoln
Laboratory (Suntharalingam et al. 2015). The camera focus
balances spatial variations across the wide ﬁeld-of-view and
chromatic effects across the broad wavelength coverage to
mitigate variation in the realized PSF across the full ﬁeld.

3.2. The TESS Camera

The observing strategy takes advantage of the sensor’s
efﬁcient sky coverage made possible by the optical design. The
system covers 24×24 square degrees in each of four cameras
for an impressively large, 96×24 square degree instrument
ﬁeld of view. The instrument pointing is maintained continuously for 27 days, which correspond to two Earth-orbits of
the satellite. In year 1 of the TESS mission, the TESS sky
coverage for each sector spans 96 deg in ecliptic latitude,
ranging from −6 deg ecliptic latitude to wrap over the pole by
12 deg. The ecliptic longitude coverage for each sector spans
24 deg, centered on solar opposition for the middle date of each
sector. During year 2 the coverage is in the northern
hemisphere with some sectors offset away from the ecliptic

10

3

https://archive.stsci.edu/

## PDF page 4

Publications of the Astronomical Society of the Paciﬁc, 133:014503 (16pp), 2021 January

Woods et al.

Figure 2. TESS sky coverage in ecliptic latitude and longitude, from https://tess.mit.edu/observations/. Each sector spans a width of 24 deg in projected longitude
and 96 deg in latitude. In year 1, the sky coverage extends from 6 deg below the ecliptic plane to 12 deg over the pole. Camera 1 points closest to the ecliptic plane
(red outline), followed by camera 2 (purple outline), camera 3 (blue outline), and camera 4 covers the pole (green outline). Data from year 2 covers the northern
hemisphere and is offset to higher ecliptic latitude in some sectors to mitigate stray light.

Figure 3. TESS point-spread function (PSF) retrieved from the pixel response function model (prf_model) provided as a part of the mission engineering data. The PSF
images in the top row are shown on a linear scale, and the bottom row has the same images on a log10 scale to bring out faint features. The PSF images are for the case
of camera 3, CCD 3 at ﬁeld angles 0.5, 4.5, 8.5, 12.5, and 16.5 deg on the diagonal from near-center to corner. The PSF varies minimally from camera to camera, and
is similar for each CCD with appropriate rotation about the optical axis. Differences in the PSF between cameras or CCDs may exist as a result of slight variations in
the optical alignment, but are not signiﬁcant compared to the variation across the ﬁeld.

The photometric precision required for the detection of
exoplanet transits, as well as the desire for wide area coverage,
led to an optical design that favors a PSF that is compact
compared to the pixel size and a plate scale that ﬁts a
considerable amount of sky onto a single pixel. The 21″ pixel−1
plate scale is advantageous for exoplanet science, where
photometric noise is reduced by concentrating a substantial
fraction of the total ﬂux in the brightest pixel (Gilliland et al.
2011). However, the compact PSF is not ideal for asteroid
detection, which has more stringent requirements for astrometric precision than for photometric precision. The fraction of
ensquared energy in the brightest pixel varies from 0.40 at the
center to 0.25 at the corners. The four CCDs in each camera are
arranged in a 2×2 layout centered on the optical axis.

Figure 3 illustrates the TESS PSF for the example case of
camera 3, CCD 3 in both linear and log10 scaling to bring out
faint features. The ﬁeld angles are 0.5, 4.5, 8.5, 12.5, and
16.5 deg on the diagonal from near-center to corner. At large
ﬁeld angles the PSF becomes asymmetric, which makes the
centroiding method an important consideration for astrometric
accuracy (Section 4.3). The variation in the PSF from one CCD
to another as a result of alignment or manufacture tolerances is
minimal compared to the variation across the ﬁeld of view.

3.3. Pointing Stability and Jitter
Pointing stability and jitter performance play an important
role in the asteroid detection pipeline performance because they

4

## PDF page 5

Publications of the Astronomical Society of the Paciﬁc, 133:014503 (16pp), 2021 January

Figure 4. Angular displacement measured from the camera error quaternions
averaged in 30 minutes bins to match the cadence of the full frame images, for
the example observations corresponding to the ﬁrst orbit in sector 10. Relative
TJD=0 corresponds to the start time of the ﬁrst full frame image in sector 10.
The blue points are the measured average value in the bin; the red line is the ﬁt
which is later subtracted to remove long term trends. The x-offset and y-offset
values reveal the pointing stability in the directions corresponding to the x-axis
and y-axis of the cameras, respectively, and the z-offset is the perpendicular
direction.

Woods et al.

Figure 5. RSS total of the x- and y-pointing offsets in 30 minutes bins, as
observed during the ﬁrst orbit in sector 10, after subtracting the long term
trends. Relative TJD=0 corresponds to the start time of the ﬁrst full frame
image in sector 10. The pointing offsets shown here are computed from the
sector 10 camera 1 error quaternions for the angles corresponding to the camera
x-axis and y-axis.

quaternions. The RSS of the x-offset and y-offset values
reveals the pointing stability in the directions corresponding to
the x-axis and y-axis of the cameras, respectively, and the
z-offset is in the perpendicular direction. Figure 5 shows the
combined x-offset and y-offset after subtracting the long-term
trends in the camera error quaternions. The typical offset is
<0.01 pixel, which accounts for 98.7% of the time bins
corresponding to the integration of the full frame images during
the example case of the ﬁrst orbit of sector 10. There are
occasional excursions to ∼0.05 or ∼0.25 pixels, which are
expected during times of momentum wheel dumps. Full frame
images with large excursions in pointing are excluded from the
asteroid detection pipeline.

strongly inﬂuence the success of static source removal when
producing a difference image. Predicted ﬁne-pointing and
spacecraft jitter performance are described in detail in Nguyen
et al. (2018), where the expected 3σ jitter performance on a
30 minutes timescale is reported to be 0 026 (for the root-sumsquare (RSS) of the x-axis and y-axis components). Krishnamurthy (2020) evaluates the jitter proﬁle of the realized system,
and shows that jitter dominates the systematic noise for stars
with a TESS-band magnitude (T) brighter than 6.0 and with
11.0<T<15.0.
In this analysis we assess the time history of the jitter
performance on a frame-to-frame basis, which is relevant for
the image subtraction step of our pipeline. Our approach is to
evaluate the average camera delta-quaternions, which are
camera orientation parameters, provided in the MAST Archive
in bins of 30 minutes to understand the time history of the
pointing jitter. The observed pointing offset is evaluated as the
average of the delta-quaternions within each time bin. We take
the mean of all four cameras to reduce the measurement noise
and partially cancel the effects of DVA (see Section 3.4).
Figure 4 shows the average delta-quaternions during the ﬁrst
orbit of sector 10. The time, given in TESS Julian Days (TJD)
is shown relative to the start of the exposure of the ﬁrst full
frame image in the sector. The mean in each bin is shown with
blue points; the red lines are ﬁts to the data indicating long term
trends, mainly due to residual DVA.
The frame-to-frame pointing offset can be computed from
the angular displacements measured by the camera error

3.4. Differential Velocity Aberration
DVA is a consequence of the ﬁnite travel time of photons
and the relative motion of the spacecraft against an inertial
reference frame. DVA produces a slight shift in the apparent
angle of a photon’s arrival by an amount that depends on the
angle between the line of sight and the velocity vector of the
spacecraft. The relative effect varies as the spacecraft velocity
changes, reaching a maximum when the spacecraft is at
perigee. Although the ﬁne pointing system partially accounts
for the velocity aberration, the magnitude and direction of
velocity aberration varies across the cameras, and there is
unavoidable residual, uncorrected apparent motion of the stars
in the centered frame. Nguyen et al. (2018) describe the effects
of velocity aberration on the spacecraft pointing via the
apparent drift of guide stars across the ﬁeld.

5

## PDF page 6

Publications of the Astronomical Society of the Paciﬁc, 133:014503 (16pp), 2021 January
For the purpose of image subtraction, what matters is the
change in DVA at a given focal plane position as a function of
time. Following the prescription in Lockwood (2013), we
compute the time derivative of the DVA from the change in the
velocity vector of the spacecraft in the heliocentric J2000 ecliptic
reference frame and the Cartesian representation of the position
angle of a star in the J2000 ecliptic frame. The technical details of
these calculations are provided in a forthcoming paper. In
summary, from the mid-point of the ﬁrst image to the mid-point of
the last image, in which the time difference within 17 frames
spans 8.0 hr, for the case of camera 1, CCD 3, the star centroids
will shift by a few milli-pixel/hour during data collection in
HASO, resulting in >20 milli-pixels of total shift during the 8.0 hr
in a frameset. Creating a difference image from frames with a
timespan of 8 hr results in residual ﬂux from stars left behind as a
result of the change in DVA over time, which are clearly visible in
the difference images, with a magnitude that can be predicted
from the spacecraft position and pointing geometry. While the
magnitude and direction of DVA across the focal plane can be
predicted with high precision, the resulting shift in ﬂux from one
pixel to the next is more challenging to compute due to the
undersampled PSF whose realization is dependent on the subpixel
registration. As a result of the excellent image stability, we ﬁnd it
is more accurate not to re-register and re-sample the PSF when
differencing images, and instead keep the median combined
frames to a timespan of 8.0 hr. Our ﬁndings are consistent with
the work of Pál et al. (2020), who report that the magnitude of
DVA can reach 0.1 pixel throughout a sector, and that DVA is
most prominent farther away from the spacecraft boresite. Their
processing handles the variations in PSF and effects of DVA by
applying an image convolution step to the median differential
background reference image (derived for an entire sector) and the
background subtracted images, while our pipeline selects shorter
timespans over which we apply image subtraction to avoid the
necessity of the image convolution.
The implications for residual uncorrected ﬂux for stars
whose apparent shift on the focal plane result in artifacts during
image subtraction for time periods of larger change in DVA as
the spacecraft approaches perigee, as seen in the cutouts of full
frame images shown in the upper panels of Figure 6. The lower
panels show the same region of sky in the subtracted images
collected while the spacecraft is closer to apogee when the
change in DVA is smaller.

Woods et al.

Figure 6. The residual uncorrected ﬂux from stars is apparent in the upper left
and upper right panels for the cutouts of subtracted images collected at the end
of sector 5, when the spacecraft was approaching perigee. The stars experience
an apparent shift in position on the focal plane, which results in a shifting
pattern of residual ﬂux when subtracting a median image. The bottom left and
right panels are cut outs of subtracted images collected a later time during
sector 5 when the DVA was more stable. All four panels show a zoomed-in
view of the same region of sky at the center of camera 1, CCD 3.

of the image data at the starting point, Section 4.2 describes the
photometric zero-point calculation, Section 4.3 gives details of the
astrometric calibration, Section 4.4 contains an overview of the
image conditioning, Section 4.5 describes the tracker, and
Section 4.8 describes the strategy and timelines for processing
with the Lincoln Laboratory Supercomputing Center.

4.1. Calibrated Full Frame Images
The pipeline utilizes the calibrated full frame images (FFIs)
from the MAST archive. The observing cadence of the full
frame images is 30 minutes. The native integration time for the
TESS image frame is 2 s. When combining images to make the
postage stamp data and the full frame image data, the on-board
processing incorporates a cosmic ray mitigation algorithm
which discards the highest and lowest per pixel values in a set
of 10 frames and sums the values from the middle 8 frames.
This results in an effective exposure time of 24 minutes for the
full frame image data (reduced from 30 minutes). The
calibrated FFIs have been corrected for bias, ﬂat-ﬁelding, pixel
response non-uniformity, nonlinearity, overshoot and undershoot, and gain correction (Jenkins et al. 2016). An initial
astrometric solution is provided in the FITS images in the
World Coordinate System (WCS) framework. Cosmic rays are
removed in onboard processing prior to the generation of the
calibrated FFIs. Cosmic ray mitigation will remove anything
that looks like a single-point outlier in the 2 s readout of image
frames; objects moving faster than 21″ in 2 s will be affected.

4. The Detection Processing Pipeline
Successfully detecting asteroids in the TESS image data
requires the development of image processing algorithms
optimized for the detection of dim, moving objects. The TESS
asteroid detection pipeline begins with photometric and astrometric calibration, and then proceeds to image conditioning and
moving object detection. The pipeline is outlined in Figure 7,
which reveals the overall data ﬂow. Section 4.1 gives an overview

6

## PDF page 7

Publications of the Astronomical Society of the Paciﬁc, 133:014503 (16pp), 2021 January

Woods et al.

Figure 7. The moving objection detection pipeline. All frames of each CCD are processed through one step before moving to the next. The ﬁnal step generates the xml
ﬁles that are submitted to the Minor Planet Center.

Even fast-moving NEOs will not be removed by the cosmic ray
algorithm.

solar-type stars yields the approximate conversions from TESS
(T): T=G − 0.486, T=V − 0.671, V=G+0.185. Given the
typical T-band zero-point12 reported as 20.6 mag, this translates to
(20.6 + 0.486)=21.09 in G, consistent with our typical G-band
zero-point of ∼21.0 mag.

4.2. Photometric Zero-point
The photometric calibration of the detected objects in the
TESS ﬁeld is straightforward thanks to having the calibrated
FFIs as the starting point, leaving only the calculation of the
photometric zero-point. To compute the zero-point, we start
with the detection of bright, unsaturated, uncrowded stars
detected in the FFIs. We compute the zero-point for each CCD
of each frame independently. The open source software Source
Extractor (Bertin & Arnouts 1996) is used for object detection
and produces a local-background subtracted instrument magnitude (MAG_AUTO). We use the python astropy interpretation
of the WCS solution from the image header to convert from the
measured pixel position (XWIN_IMAGE, YWIN_IMAGE) of
the stars to right ascension and declination (RA, Dec), which is
sufﬁciently accurate for matching to catalog stars.
Our photometric reference stars are derived from a subset of the
Gaia DR2 catalog (GAIA Collaboration 2018), which have been
selected for calibration by removing known extended and variable
sources. The photometric zero-point is then computed for the
matched reference stars in the Gaia G-band. The conversion from
instrument magnitude to G-band photometry yields a typical value
of the zero-point of ∼21.0 mag. For comparison of TESS
observations translated to magnitudes in other photometric
systems, we estimate the approximate color conversion between
G-band and other systems by computing colors for a set of 25,243
solar-type stars from the Candidate Target List (CTL)-8 (CTL:
Stassun et al. 2019 11). The average color terms for this set of

High-quality astrometric calibration is important for the
asteroid detection pipeline in order to provide accurate orbit
determination. The astrometric calibration depends on the
measurement of the pixel centroid of the detected object and on
the conversion from pixels to (RA, Dec). The MPC requires
astrometric residuals less than 2 5 for acceptance in their
database. Dedicated asteroid search systems such as the
Catalina Sky Survey and Pan-STARRS employ cameras with
smaller pixel sizes than the TESS cameras and routinely
produce superior astrometric performance with residuals well
below 1″ (Vereš et al. 2017). Achieving <2 5 using the TESS
camera with a pixel size of 21″ and substantial optical
distortion is feasible with the appropriate calculations.
In order to accurately characterize the optical distortions of
the TESS cameras, the pipeline employs a three-step model to
generate the astrometric plate solutions for the individual fullframe images. The plate model relies on transforming a set of
Gaia DR2 catalog stars in the ﬁeld of view from their catalog
coordinates to their approximate pixel locations for matching
with observed standard stars from the images. Once the catalog
stars and observed standard stars are matched, the transformation is fully speciﬁed in the direction of sky to pixel
coordinates. Applying the reverse transformation to the star

11

12

4.3. Astrometric Calibration

Accessed at https://ﬁltergraph.com/4701718.

7

Reported in the software tool tasoc.dk/code.

## PDF page 8

Publications of the Astronomical Society of the Paciﬁc, 133:014503 (16pp), 2021 January
or asteroid detections provides the resultant sky coordinates.
The steps of the astrometric plate solution are as follows:

optical axis is at the center of the images(and of course, much
smaller ﬁeld-of-views) which means that the WCS keywords in
the astrometric solution provided with the full-frame images are
not ideally suited to capturing the astrometric solution of the
image. Large-scaleaccuracy is more likely to be guaranteed if we
account for the optical distortions with reference to the axis of
symmetry, and we ﬁnd that this astrometric procedure yields more
accurate results on the whole image due to the application of the
Brown–Conrady model.

1. Gnomonic (tangential) projection, centered at the nominal
pointings of the optical axes of each of the four TESS
cameras.
2. Optical distortion correction using a Brown–Conrady
model.
3. Fifth order polynomial ﬁt to the remaining uncorrected
distortion.
This methodology for the astrometric model has also been
successfully implemented in theanalysis of Pál et al. (2020) in
order to extract precise ﬂux values forknown asteroids in the
TESS image data.

4.3.3. Polynomial Fit to the Astrometric Solution
We generate the astrometric solutions using the implementation provided by the FITSH package (Pál 2012). For the ﬁnal
step we employ a cross-match of up to 2500 stars in the Gaia
DR2 catalog with Gaia G-band between 8.0 and 12.0 mag
covering the footprint of the CCD. The Gaia DR2 catalog stars
have had the gnomonic projection applied and the optical
distortion map applied, as described in the previous two
sections. The catalog star selection is ﬁltered to avoid reference
stars that are saturated or blended in the large TESS pixels.
This automatic process yields a success rate of 98%–99%, with
a so-called convex hull ratio around 99.8% This latter quantity,
deﬁned as the fraction of the areas for the convex hulls of the
matched and extracted star positions, therefore conﬁrms that
the cross-match succeeds even at the very corners of the images
where the optical distortions are largest. We allow up to a ﬁfth
order polynomial for the plate model ﬁt, which takes care of
any uncorrected optical distortion, uncorrected differential
velocity aberration, and pointing offsets.
The appropriate (R.A., decl.) values in the J2000 system for
any (x, y) pixel coordinate is then computed by applying the
three steps of the transformation in reverse order. This kind of
astrometry was previously applied during the simulations and
extractions of light curves of known asteroids on TESS images
(see Pál et al. 2018, 2020).

4.3.1. Gnomonic Projections
In the ﬁrst step, we apply gnomonic (tangential) projections
to a set of Gaia DR2 catalog stars in the camera ﬁeld of view.
The projections are centered at the nominal pointings of the
optical axes of each of the four TESS cameras. These attitude
numbers are based on the appropriate FITS header keywords
for the spacecraft pointing (see RA_NOM, DEC_NOM and
ROLL_NOM) while for the individual cameras these are
computed by applying the appropriate spatial rotations by ±12°
and ±36° with respect to the spacecraft frame.
4.3.2. Optical Distortion Model
The optical distortion at each ﬁeld corner is as large as 47
pixels in displacement, which must be compensated for in order
to achieve an accurate plate model. In this next step, we apply a
third-order radial Brown–Conrady model with the constants of
Ki (i = 1, 2, 3) to describe the optical distortion:
3
xd
xu
⎡ x u - x 0 ⎤ ⎛ K r 2i ⎞
=
+
i
å
yd
yu
y0 ⎦
⎣ yu
⎝i = 1
⎠

( ) () () ()

⎜

Woods et al.

⎟

4.3.4. Characterizing the Astrometric Residuals

where (xd, yd), (xu, yu), and (x0, y0) are the distorted, undistorted
and optical axis coordinates, respectively, and r2=(xu − x0)2 +
(yu – y0)2. We derived the radial components experimentally for
the TESS cameras using data from the post-launch period and
have kept the resulting coefﬁcients constant throughout all
subsequent analysis of TESS astrometry. The values we compute
for the TESS camera are: K1=0.2855, K2=−0.5389 and
K3=8.4151. The coefﬁcients do not need to be perfect because
small variations in the apparent optical distortion which vary
frame to frame are derived for each frame individually in the ﬁnal
step, as described in the next section. The more signiﬁcant
consideration in choosing our approach is that the optical axis of
the TESS camera is off the corner of the CCD. This means that
the pixel coordinates corresponding to the (x0, y0) position of the
optical axis are out of the effective full frame image areas.
Traditional WCS formalism isoptimized for solutions where the

The method for the measurement of the PSF centroid can
signiﬁcantly affect the astrometric errors in TESS images due to
the undersampled PSF, which is asymmetric at large ﬁeld angles.
Our analysis shows that a 2D Gaussian ﬁt yields the most precise
and consistent measurement of the object positions, compared
to ﬂux weighted centroids (Source Extractor: X_IMAGE,
Y_IMAGE) or windowed centroids (Source Extractor: XWIN_
IMAGE, YWIN_IMAGE). The centroiding method was selected
based on comparison of the measured residuals resulting from
generating the astrometric solution for a given set of reference
stars using the same FITSH implementation (using stars detected
with each of the different centroiding methods). We then
evaluated the accuracy of the different centroid methods by
applying the computed astrometric solution to a larger set of
stars and comparing their measured (R.A., decl.) position with

8

## PDF page 9

Publications of the Astronomical Society of the Paciﬁc, 133:014503 (16pp), 2021 January

Woods et al.

Figure 8. The centroiding errors resulting from different centroiding techniques
(two ﬂux-weighted centroiding methods included in Source Extractor and a 2DGaussian ﬁt) are compared. The Gaussian ﬁt is found to provide better centroiding
accuracy than the ﬂux-weighted techniques.

the Gaia DR2 catalog positions. Figure 8 shows the cumulative
distribution of astrometric errors using each of the three
centroiding methods. It is necessary to solve for the astrometric
solution separately for each set of centroids to avoid introducing
a bias that would otherwise arise if the centroiding method used
to determine the object position is not identical to the method
used to generate the astrometric solution. The bias increases at
large ﬁeld angles where the PSF is more asymmetric. Therefore,
we advise caution when applying an astrometric solution
provided in an image header, as optimal accuracy can only be
achieved when using the same centroiding method that was
implemented for generating the astrometric solution.
For comparison, recent work by Bouma et al. (2019)
includes the application of the astrometric solution to observed
stars compared to Gaia DR2 catalog stars using the WCS and
SIP polynomial provided in the TESS image headers, and using
a Gaussian centroid ﬁt to their detections. They report a mean
residual of 0.118 pixel (2 48) and a 90th percentile of 0.213
pixel (4 47). Using the Gaussian ﬁt method for measured
catalog stars shown in Figure 8, we measure the 90th percentile
of the astrometric residuals at about 1 25. The stars in our
comparison set are selected to be bright and unsaturated to
understand the limitations of the expected performance.
Asteroids that are streaking or are detected closer to the
sensitivity limit will necessarily have worse performance than
the stars due to the lower signal to noise ratio of the detection.
We assess astrometric residuals of submitted asteroid observations, which includes both errors in centroiding and errors in the
astrometric solution. Figure 9 shows the astrometric residuals for a
set of 857,535 asteroid observations for which the Minor Planet
Center provided evaluation of the quality of the astrometry
compared to the expected positions from their propagation of the
catalog of known objects. The astrometric residuals are plotted as
a function of distance from the optical axis (ﬁeld angle) in the top
panel, and as a function of TESS magnitude in the bottom panel.

Figure 9. Astrometric residuals for a set of 857,535 individual observations of
asteroids, as determined by the Minor Planet Center by comparison to their
match to known objects. The box-and-whiskers plot shows the quartile ranges
within the box [25th, 75th], the red line is the median, and the whiskers show
the extent of the 5th and 95th percentiles. The top panel shows the residuals as
a function of ﬁeld angle, and the bottom panel shows the residuals as a function
of magnitude.

The absence of a strong trend as a function of distance from the
optical axis suggests that the astrometric solution performs well
across the full ﬁeld, while the trend with magnitude suggests that
at low signal levels, noisy centroid measurements dominate the
astrometric residual. Therefore, we conclude that errors in
astrometry are dominated by centroiding errors of faint objects
and that the astrometric solution is valid across the full ﬁeld.

4.4. Image Conditioning and Moving Object Detection
The pipeline generates a clean set of difference images in
which to detect moving objects by ﬁrst applying a series of
checks to remove frames with high jitter (see Section 3.3), and
removing frames with signiﬁcant stray light variation or DVA
variation (see Section 3.4) that would otherwise lead to artifacts
in the subtracted image. Generating difference images with
minimal artifacts is critical to pushing the sensitivity limit of
the moving object detection, at the expense of losing data in the
excluded frames. Each difference image is created by
subtracting a per-pixel median frame and dividing by a perpixel clipped standard deviation. Dividing by the per-pixel

9

## PDF page 10

Publications of the Astronomical Society of the Paciﬁc, 133:014503 (16pp), 2021 January

Woods et al.

Figure 10. Left panel: original image; Middle panel: (original—median) image, Right panel: (original—median)/ clipped standard deviation. Careful selection of the
median window and the clipped standard deviation window bring out faint features and suppresses star artifacts. The residual ﬂux from imperfectly subtracted stars is
visible in the middle panel. In the right panel, residual ﬂux is reduced when dividing by the standard deviation resulting in a cleaner difference image for object
detection. The bright spot in the center of the right panel is an asteroid, which is not removed by the subtraction of a static image.

Potential asteroid detections are generated in the difference
images using Source Extractor. We use an extremely low detection
threshold at this stage to maximize the probability of detecting
fainter objects, and rely on the tracker to exclude false detections
caused by artifacts. Any frames that are overwhelmed with artifacts
in the post-detection stage are not included in processing. The
Source Extractor parameters used at this stage of the processing
are: DETECT_MINAREA=1, DETECT_THRESH=1.75,
ANALYSIS_THRESH=1.75, DEBLEND_NTHRESH=32,
DEBLEND_MINCONT=0.005, CLEAN=Y, CLEAN_
PARAM=1.0, FILTER=Y. The ﬁlter is a 3×3 convolution
mask of a Gaussian PSF with FWHM=1.5 pixels.

standard deviation reduces the shot noise from the brighter
sources, which would otherwise cause false alarms after the
median of the star is subtracted. This enables us to operate with
lower thresholds for detection to improve probability of
detection of fainter objects for a given false alarm rate. The
median frame is built from a moving window of 17 frames,
which corresponds to 8 hr from the mid-points of the ﬁrst and
last frames in the set. We select the number of frames
combined in the median as a balance between a longer
timespan for better statistics and accommodation of slowmoving objects with minimal per-pixel motion, and a shorter
timespan to reduce variations from DVA and stray light. To
compute the per-pixel standard deviation in a computationally
efﬁcient manner, we bin all of the frames in the sector into sets
of 100 frames per frameset. We compute the per-pixel standard
deviation within each frameset, and apply it to all of the frames
in the frameset.
Each of the difference images is run through a ﬁeld ﬂattening
algorithm to reduce low-frequency features due to stray light
variation on the timescale of the 100-frame frameset. The effects
of the image conditioning steps are illustrated in Figure 10. The
ﬁeld ﬂattening algorithm bins the image into regions of size
64×64 pixels. For each region, the algorithm estimates a mean
and median count level using iterative sigma-clipping. Once we
have estimated the background level in each bin, we apply a
median ﬁlter across the image. This helps to reduce the effect of
bright star artifacts or moving objects present in the difference
image, which can signiﬁcantly bias the local statistics in a single
64×64 pixel region. The default median ﬁlter size is 3×3,
meaning the background level for a given bin is the median of it
and its immediate neighbors in all directions, including
diagonally. The algorithm then interpolates between those values
to the position of every pixel in order to generate a smooth
estimate of the background level across the frame.

4.5. Tracker: Moving Object Detection
The purpose of the tracker is to take a set of detections and
determine which belong to objects moving with piece-wise
linear motion through the ﬁeld of view. The approach used in
the TESS pipeline is similar to that presented by Kubica et al.
(2007) for the intra-night linking of detections. The algorithm
starts by creating a three-dimensional kd-tree of detections.
Then, for each detection, the kd-tree is searched for a second
detection that could correspond to the same object. This search
is limited by a user-speciﬁed maximum velocity and the time
difference between the frames.
Given two detections which could belong to a moving
object, the linear trajectory of such an object is projected to the
times of the other images. The kd-tree is again queried for
detections along the projected trajectory. If a sufﬁcient number
of supporting detections are found in the data then the track is
saved. While the tracker assumes linear motion to within a 1.2
pixel limit, asteroids in the FOV do not generally maintain
linear motion for the entire period they are observable by
TESS. For this reason, the tracker is run on short blocks of 54
frames of data for which the linear assumption is valid, which

10

## PDF page 11

Publications of the Astronomical Society of the Paciﬁc, 133:014503 (16pp), 2021 January

Woods et al.

Figure 11. Number of observations per track (left panel), and timespan of tracks from the ﬁrst to last detection (right panel).

results in a set of piecewise-linear tracks. A 54-frame stack
corresponds to 24 hr of data plus 3 frames (1.5 hr) padding on
each end.
Because this algorithm is inherently multi-hypothesis, it is
possible for multiple tracks to be created which include the
same observations, especially in the regions at the edges of the
24hr bins where overlap is intentionally created. This problem
is easily handled by deduplicating and merging any tracks that
contain identical detections. The resulting piecewise-linear
tracks are then associated using multi-day linking to form
longer, nonlinear tracks. Track association is performed by
projecting each pair of tracks to the same time and comparing
their angular positions and velocities, resulting in a Mahalanobis distance metric for every pair. Pairs of tracks that are
sufﬁciently similar are stitched together into a single track. The
threshold for how similar two tracks need to be in order to be
linked was determined empirically by analyzing the distance
metric for known true and false linkages. This method works
well for TESS because objects are generally observed for long,
continuous arcs without interruption. Large gap times in the
observations would require more sophisticated track linking
algorithms. The distribution of the number of detections per
track is shown in Figure 11 (left panel), and the timespan of the
track from ﬁrst to last detection is shown in Figure 11 (right
panel) for asteroids detected in the year 1 data.

median. The moving window is necessary to accommodate
asteroids experiencing a magnitude trend as the solar phase
angle changes over time, as well as to accommodate sources
that may have a rotational light curve.
In each of these tests, tuning the values of the parameters for
each check is important because stricter criteria will reduce the
number of false positives at the cost of ﬁltering out more true
detections. Our false alarm rejection algorithms favor tracks
with larger numbers of detections and those belonging to faster
moving objects. The maximum distance for a point from the ﬁt
to MJD versus R.A., or MJD versus decl. varies with the track
length and velocity, ranging from 6 5 for slow moving
detections with velocity <0.9 deg day−1 to 19 5 for objects
with velocity >4.0 deg day−1. We remove potentially stationary objects moving slower than 0.055 deg day−1. Our analysis
of the resulting tracks shows that ∼0.2% of the tracks that pass
false alarm ﬁltering are likely false alarms due to artifacts
(Section 5).

4.7. Submission to the Minor Planet Center
The tracks that pass the false alarm ﬁltering step are assigned
a unique track ID and output to conform with the MPC’s
Astrometry Data Exchange Standard (ADES 2018).13 The
geocentric Cartesian position (x, y, z) of the TESS satellite must
be reported to the MPC along with the asteroid observations at
each point in time. We generate the spacecraft position based
on the JPL Horizons ephemeris service with the Geocenter as
the reference point. Note that the JPL Horizons ephemeris
service requires Terrestrial Time (TT), while the TESS image
headers provide a timestamp in UTC which includes a
barycentric correction term, and the MPC format requires
UTC time without a barycentric correction. Therefore, we
apply a series of time system conversions to pull the correct
TESS ephemeris from the JPL Horizons service and report

4.6. False Alarm Filtering
The pipeline includes a strong false alarm ﬁltering algorithm
for the tracker to reject artifacts and other false positives. The
algorithm implements the following checks to remove false
tracks: (1) reject linked points that remain nearly stationary
from frame to frame; (2) reject linked points that deviate from a
piecewise 2nd order polynomial curve ﬁt to R.A. versus MJD,
or from decl. versus MJD, where a 2nd order polynomial is
necessary because the tracks can appear curved on the
timescale of 24 hr; (3) reject tracks along CCD columns; (4)
reject points with magnitudes outside of a moving window

13

https://github.com/IAU-ADES/ADES-Master/blob/master/ADES_
Description.pdf

11

## PDF page 12

Publications of the Astronomical Society of the Paciﬁc, 133:014503 (16pp), 2021 January

Woods et al.

Figure 12. A plot of all moving object tracks produced by the TESS pipeline from the year 1 and year 2 data. Tracks are plotted in ecliptic latitude and longitude. The
spatial density plot (left panel) has color scale of log10(N) per bin, at a bin resolution of approximately 0.84 square degrees. The right panel shows the histogram of
values for all asteroid observations as a function of ecliptic latitude during years 1 and 2, plotted on a log10 scale. Asteroid observations include the measurements of
each asteroid at every detection time.

observations to the MPC. The observations are reported to the
MPC in UTC time at the midpoint of the integration.

LINEAR-TESS team recorded over 10 million observations of
approximately 42,000 unique objects passing through TESS
images in years 1 and 2. A plot of all moving object detections
derived from the LINEAR-TESS pipeline in the years 1 and 2
data can be seen in Figure 12. The variation in asteroid search
productivity from sector to sector which can been seen in
Figure 12 is a result of changing stray light conditions. In
sectors where the Earth spends signiﬁcant time within about
40° of the TESS camera boresight, detection sensitivity is
reduced and asteroid detection productivity decreases as a
result. Sensitivity is also reduced if the Moon is in or near the
FOV of any of the TESS imagers. Asteroid detection is
particularly reduced when scattered light from the Earth or
Moon is signiﬁcant in camera 1, as this is the camera closest to
the ecliptic where the density of asteroids on the sky is highest.
Examples and data related to stray light in the TESS images are
documented on the TESS website.14 Detailed information
about the stray light conditions in each camera as a function of
time can be found in the data release notes for each sector.15
We developed a software toolset for matching the moving
objects detected by the LINEAR-TESS pipeline to the
propagated positions of all asteroids in the MPC catalog in
order to understand the characterize the pipeline performance.
This analysis involved matching all numbered objects from the
MPC catalog that were in the FOV of each sector to the TESS
detections and measuring the fraction of catalog objects in a
given magnitude or angular rate bin that were detected by the
processing pipeline. The results of this analysis on the year 1

4.8. Processing Time using the Lincoln Laboratory
Supercomputing Center
The LINEAR-TESS pipeline is designed for parallel
processing using the Lincoln Laboratory Supercomputing
Center (LLSC), a shared-use supercomputing facility that is
available to Lincoln Laboratory research staff for program
development and execution (Reuther et al. 2018). Once the
frames are uploaded to the LLSC servers, the time to process
all of the ∼1200 frames in one sector belonging to one CCD
through all the steps of the pipeline is 1.5–2 hr. We typically
process two CCDs at once in separate threads, resulting in a
total processing time of 12–16 hr to generate formatted asteroid
tracks for an entire sector of data. In recent trials, downloading
the images from the MAST to the LLSC typically takes 1.5–2
hr for all full frame images of one CCD in one sector. By
coordinating the data download and the pipeline processing,
asteroid tracks from the ﬁrst CCD can be submitted to the MPC
as soon as 4 hr from data release, and asteroid tracks from the
last CCD can be submitted about 36 hr after the initial data
release.

5. Asteroid Detection Performance Results
The LINEAR-TESS pipeline has processed all publicly
available full frame images to date. Here we report on the
performance of the pipeline using the data from the ﬁrst 13
sectors, i.e., the full set of observations from mission year 1,
and a more limited set of statistics from the year 2 data. The

14
15

12

https://tess.mit.edu/observations/scattered-light/
https://archive.stsci.edu/tess/tess_drn.html

## PDF page 13

Publications of the Astronomical Society of the Paciﬁc, 133:014503 (16pp), 2021 January

Woods et al.

Figure 13. TESS pipeline completeness as a function of V-band magnitude (left) and object angular rate (right) for the year 1 data set. The TESS asteroid search is
approximately 90% complete down to a V-band magnitude of 19.0 during sectors with dark sky—less stray light. During sectors with more persistent stray light, the
completeness at the faintest magnitudes is reduced. The TESS pipeline is found to reliably detect objects moving up to 1.5 deg day−1 and is found to be able to detect
some objects moving as fast as 4.5 deg day−1.

data are shown in Figure 13 (left panel) and demonstrate that
the TESS asteroid search is >90% complete at V-band
magnitudes brighter than 19.0 under dark sky conditions, with
the completeness rapidly falling off at magnitudes fainter than
19.25 mag in V-band. In previous work, the sensitivity of the
TESS full-frame images for observing solar system bodies with
good photometry was estimated by Pál et al. (2018) to be 19th
magnitude in V-band and more recent work using TESS FFIs to
extract lightcurve data on known asteroids has demonstrated
sensitivity to magnitude ∼18.6 in the TESS Ic band,
corresponding to about magnitude 19.3 in V band (Pál et al.
2020).
In order to separate the sensitivity due to object angular rate
from the detection sensitivity of the pipeline, the set of objects
used for comparison in understanding the sensitivity of the
pipeline to angular rate was further limited to objects brighter
than 18.5 mag in V-band, where the TESS pipeline performance is not dominated by the object brightness. The right
panel of Figure 13 shows that the TESS pipeline can reliably
detect objects moving 1–1.5deg day−1 and is able to detect
some objects moving as fast as 4.5 deg day−1. Unfortunately,
the number of catalog objects predicted to be moving quickly
through the TESS FOV in each sector is small, which makes
the data on the fast end sparse.
The injection of synthetic detections into the TESS image
data prior to point source detection and moving object linkage
could provide a more complete estimate of the TESS pipeline
sensitivity to moving objects as a function of brightness and
velocity, particularly for fast moving objects where there are
relatively few objects in the catalog to compare against. We

have opted not to pursue this option for assessing the
completeness of the LINEAR-TESS pipeline because of the
technical difﬁculty of reliably injecting accurate targets into the
TESS imagery. The TESS PSF is highly irregular and varies
signiﬁcantly as a function of ﬁeld angle. Therefore, the problem
of accurately inserting synthetic detections is non-trivial and to
do so carefully would be a signiﬁcant development effort that
would yield only modest improvements in our understanding of
pipeline performance. In estimating the limiting magnitude of
the TESS survey, the known asteroid catalog provides a highquality source of truth detections well beyond the limiting
magnitude of the TESS system and allows us to make
reasonable estimates of the true detection performance of the
system.
In Figure 14 we inspect the velocity distribution of
detections from all tracks generated by the pipeline, including
those that do not correlate to the known catalog. The number of
objects observed peaks at apparent velocities between 0.2 and
0.3 deg day−1, consistent with the main belt population. The
fastest objects from our pipeline reach up to 5 deg day−1, which
corresponds to a streak length of 18 pixels in the 30 minutes
frame. Our validation of the fast-moving objects through visual
inspection of track frames and stacked images indicates that
most of the fast-moving tracks represent real detections.
A summary of the LINEAR-TESS pipeline detection
statistics from year 1 data is provided in Table 1. The table
shows the number of calibrated image frames available from
the MAST, as well as the number of frames included in track
processing after removing frames affected by pointing jitter,
signiﬁcant DVA, or stray light. The number of frames removed

13

## PDF page 14

Publications of the Astronomical Society of the Paciﬁc, 133:014503 (16pp), 2021 January

Woods et al.

Figure 14. The number of detected objects peaks between 0.2 and 0.3 deg day−1, for the year 1 data consistent with observations of the main belt population. A few
tracks are generated with motions of up to 5 deg day−1. The left and right panels show the same data set with different range of velocities for visibility of the faster
moving population.

Table 1
LINEAR-TESS Year 1 Observing Statistics
# Frames in
Initial Seta

# Frames Used in
Track Detectiona

# Observations Submitted
to MPC

# Tracks Submitted to
the MPCb

# Estimated Unique
Catalog Objectsc

# Unmatched
Tracksd

1

1267

1248

565,317

4914

1527

88

2

1228

1219

840,782

6369

1865

173

3

1204

1178

795,407

6391

2175

200

4

1045

1025

825,838

8449

3022

45

5

1188

1149

773,033

7423

2466

162

6

975

925

374,588

5159

1877

82

7

1086

1072

388,645

4950

1896

114

8

963

931

356,488

4180

1921

32

9

1141

1123

458,455

4448

1927

32

10

1177

1150

380,925

4102

1916

43

11

1279

1249

383,932

4184

1796

73

12

1241

1195

211,261

3027

1180

29

13

1308

1281

306,402

4054

1363

45

ALL

15,102

14,745

6,661,073

67,650

24,836

1118

Sector

Notes.
a
On average for all of the CCDs.
b
Not necessarily unique objects. In some cases, multi-day linking misses the connection, and multiple tracks observed on different days will correlate to the same
object. On average we report 2.7 sections of tracks for each unique object.
c
Objects reported in each sector are unique to the sector. Total number of objects for all sectors is unique across all sectors, and only once counts the 95 objects seen
in multiple sectors.
d
This number includes tracks that pass our visual veriﬁcation step and are not matched to the catalog of known objects.

14

## PDF page 15

Publications of the Astronomical Society of the Paciﬁc, 133:014503 (16pp), 2021 January

scaling from the year 1 data of approximately 2.7 tracks per
unique object, we estimate that these tracks represent 17,844
unique objects. Note that the relatively small numbers of tracks
in sectors 14–16 and 24–26 is a result of the TESS sky
coverage shifting far from the ecliptic plane (see Figure 2).

Table 2
Statistics of Asteroid Detections in Year 2
# Frames
in
Initial Seta

# Frames
Used in Track
Detectiona

14

1237

1204

6013

136

15

1190

1124

8958

180

6. Summary

16

1118

1098

14,827

373

17

1126

1060

445,221

5581

18

1103

1004

486,820

6167

19

1150

1132

468,210

6929

20

1183

1155

629,004

8706

21

1262

1215

758,250

8109

22

1246

1213

640,981

6175

23

1235

946

490,888

5212

24

1224

1209

15,543

234

25
26

1167
1146

1146
1054

18,097
13,323

208
170

ALL

15,387

14,562

3,996,135

48,180

We have developed the software capability, based on the
LINEAR pipeline built by our team for asteroid detection with
the 3.5 m Space Surveillance Telescope, for the detection of
asteroids in the TESS mission data. The TESS mission
observed in the Southern hemisphere during the ﬁrst year and
in the Northern hemisphere during the second year of
operations. Asteroid observations generated from the TESS
data include more than 10million observations of an estimated
42,000 unique objects. The completeness for the single frame
detection of asteroids from the year 1 data is >90% complete at
V-band magnitude brighter than 19.0 under dark sky conditions, with the completeness rapidly falling off at magnitudes
fainter than 19.25 mag in V-band. Asteroids are detected out to
an apparent velocity of 5 deg day−1, corresponding to a streak
length of 18 pixels in a 30 minutes frame.
The observations have been submitted to the Minor Planet
Center for inclusion in their catalog. We will continue to run
the LINEAR-TESS pipeline on all TESS data as it becomes
available, and will make the asteroid observations available
through the Minor Planet Center. Future improvements to the
pipeline include new methods for multi-frame processing for
faint streak detection and improved treatment of stray light in
the images. As additional modes of observation are generated
during the extended mission, we will adapt the pipeline to take
advantage of new opportunities for detections on different
timescales.

Sector

# Observations
Submitted
to MPC

Woods et al.

# Tracks
Submitted to
the MPCb

Notes.
a
On average for all of the CCDs.
b
Not necessarily unique objects. In some cases, multi-day linking misses the
connection, and multiple tracks observed on different days will correlate to the
same object. On average we report 2.7 sections of tracks for each unique object.

varies by CCD; the average over all of the CCDs for the given
sector is reported in the table. The number of observations
submitted to the MPC counts each position measurement, i.e.,
each asteroid at each point in time. We estimate the number of
unique catalog objects using our match to the propagated
catalog. Designations are in the process of being formally
assigned by the MPC, and the MPC will provide the ofﬁcial
results once that process is complete. Our analysis shows we
detect 24,836 unique objects out of the 67,650 tracks reported
to the MPC in the year 1 data. Multiple sections of tracks from
different days will correlate to the same object at a rate of
approximately 2.7 tracks per unique object. Of the 67,650 total
tracks, 1260 do not match to known objects. Visual review of
the imagery associated with each unmatched track by multiple
members of our team suggests that approximately 1118 of the
unmatched tracks are true detections, and the remaining 142 are
caused by artifacts and the rest are likely true detections. The
fraction of spurious tracks compared to all tracks submitted to
the MPC in the year 1 data is therefore ∼0.2% (142/67,650).
We present a more limited set of statistics from the year 2
data in Table 2, in which we submitted 4.0 million observations
in 48,180 tracks to the Minor Planet Center. Based on the

The authors gratefully acknowledge the contributions of
RaulRios, Jacob Harburg, and Kaylee deSoto at MIT Lincoln
Laboratory. The authors wish to thank Michael Fausnaugh,
Roland Vanderspek, Natalia Guerrero, Joel Villasenor, Tam
Nguyen, Gabor Furesz, and Matt Holman for the helpful
discussions on TESS data and calibration. This project
beneﬁted from the computational resources and user support
from the MIT Lincoln Laboratory Supercomputing Center.
This material is based upon work supported by the National
Aeronautics and Space Administration under Air Force
Contract No. FA8702-15-D-0001. Any opinions, ﬁndings,
conclusions or recommendations expressed in this material are
those of the author(s) and do not necessarily reﬂect the views of
the National Aeronautics and Space Administration. This
project has been supported by the Hungarian National
Research, Development and Innovation Ofﬁce (NKFIH) grant
K-125015. Partial support is received via the grant KEP-7/
2018 of the Hungarian Academy of Sciences.

15

## PDF page 16

Publications of the Astronomical Society of the Paciﬁc, 133:014503 (16pp), 2021 January

ORCID iDs

Woods et al.

Jenkins, J. M., Twicken, J. D., McCauliff, M., et al. 2016, Proc. SPIE, 9913,
99133E
Krishnamurthy, A. 2020, Thesis, MIT
Kubica, J., Denneau, L., Grav, T., et al. 2007, Icar, 189, 1
Lockwood, R. 2013, Differential Velocity Aberration. Unpublished Technical
Memorandum for the TESS Program
Mainzer, A., Bauer, J., Cutri, R. M., et al. 2014, ApJ, 792, 1
Nguyen, T., Morgan, E., Vanderspek, R., et al. 2018, JATIS, 4, 047001
Pál, A. 2012, MNRAS, 421, 3
Pál, A., Molnár, L., & Kiss, C. 2018, PASP, 130, 114503
Pál, A., Szakáts, R., Kiss, C., et al. 2020, ApJS, 247, 26
Payne, M. J., Holman, M. J., & Pál, A. 2019, RNAAS, 3, 172
Reuther, A., Kepner, J., Byun, C., et al. 2018, in IEEE High Performance
extreme Computing Conference (HPEC) (Waltham, MA: IEEE), pp. 1-6
Ricker, G. 2019, BAAS, 51, 6
Ruprecht, J. D., Viggh, H. E. M., Varey, J., & Cornell, M. E. 2018, in IEEE
Aerospace Conference (Big Sky, MT), pp. 1-8
Stassun, K., Oelkers, R. J., Paegert, M., et al. 2019, AJ, 158, 138
Stokes, G., Barbee, B. W., Bottke Jr., W. F., et al. 2017, Update to Determine
the Feasibility of Enhancing the Search and Characterization of NEOs,
Report of the Near-Earth Object Science Deﬁnition Team, Prepared at the
Request of the National Aeronautics and Space Administration, Science
Mission Directorate, Planetary Science Division
Suntharalingam, V., Prigozhin, I., Young, D. J., et al. 2015, in Proc.
International Image Sensor Workshop (Vaals, Netherlands), https://
imagesensors.org/2015-paper/
Tonry, J. L., Denneau, L., Heinze, A. N., et al. 2018, PASP, 130, 988
Vallely, P. J., Fausnaugh, M., Jha, S. W., et al. 2019, MNRAS, 487, 2
Vanderspek, R., Huang, C. X., Vanderburg, A., et al. 2019, ApJL, 871, L24
Vereš, P., Farnocchiaa, D., Chesleya, S. R., & Chamberlin, A. B. 2017, Icar,
296, 139
Viggh, H. E. M., Ushomirsky, G., Stokes, G., et al. 2015, in IEEE Aerospace
Conf. (Big Sky, MT) (Piscataway, NJ: IEEE), pp. 1-10
Wang, S., Jones, M., Shporer, A., et al. 2019, AJ, 157, 51
Wong, I. 2019, in EPSC-DPS Joint Meeting 2019, held 15-20 September
(Geneva, Switzerland), EPSC-DPS2019-1763

Deborah F. Woods https://orcid.org/0000-0002-5873-1864
Jessica D. Ruprecht https://orcid.org/0000-0001-6692-4183
Michael C. Kotson https://orcid.org/0000-0003-1058-4313
Erin L. Main https://orcid.org/0000-0002-2123-6771
Elizabeth W. Evans https://orcid.org/0000-0003-0475-5585
Jacob D. Varey https://orcid.org/0000-0002-5458-297X
John E. Vaillancourt https://orcid.org/0000-00018916-1828
Herbert E. M. Viggh https://orcid.org/0000-00033917-5011
András Pál https://orcid.org/0000-0001-5449-2467

References
Bertin, E., & Arnouts, S. 1996, A&AS, 117, 393
Bouma, L. G., Hartman, J. D., Bhatti, W., Winn, J. N., & Bakos, G. Á. 2019,
ApJS, 245, 13
Chambers, K. C., Magnier, E. A., Metcalfe, N., et al. 2016, arXiv:1612.05560
Dragomir, D., Teske, J., Günther, M. N., et al. 2019, ApJL, 875, L7
Drake, A. J., Djorgovski, S. G., Mahabal, A., et al. 2009, ApJ, 696, 870
Farnham, T. L., Kelley, M. S. P., Knight, M. M., & Feaga, L. M. 2019, ApJL,
886, 2
GAIA Collaboration 2018, A&A, 616, A1
Gilliland, R. L., Chaplin, W. J., Dunham, E. W., et al. 2011, ApJS, 1976, 6
Günther, M. N., Zhan, Z., Seager, S., et al. 2019, AJ, 159, 2
Handler, G., Pigulski, A., Daszyńska-Daszkiewicz, J., et al. 2019, ApJL,
873, L4
Holman, M. J., Payne, M. J., & Pál, A. 2019, RNAAS, 3, 160
Huang, C. X., Burt, J., Vanderburg, A., et al. 2018, ApJL, 868, L39

16
