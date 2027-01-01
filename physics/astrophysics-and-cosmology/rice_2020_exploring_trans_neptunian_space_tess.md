Source: https://doi.org/10.3847/PSJ/abc42c
PDF sha256: 42ad6e679bb468cdd6b70dc8cca279b9597a4a2de37a277218b2aadc193b2c7d
License: CC-BY-4.0
Language: eng
Fidelity: machine (failed: text-layer)

# Transcription of rice_2020_exploring_trans_neptunian_space_tess.pdf

Transcription of `rice_2020_exploring_trans_neptunian_space_tess.pdf` in this directory, 18 pages; each `## PDF page` heading marks a page of the PDF.

Method: pages 13-14 by Surya OCR 0.17.0 with Tesseract page orientation at 200 dpi (layout-ordered text, formulas as LaTeX between `<math>` tags), read from the page-image OCR pass of the documents repositories; pages 1-12, 15-18 from the PDF's own text layer (pdftotext version 26.11.0 with the TeX glyph-name table sha256 964f0780f6b9, one page at a time). No page was compared against its rendered image; OCR errors remain where a scan is unclear, so the PDF is the authority for every quotation.

## PDF page 1

The Planetary Science Journal, 1:81 (18pp), 2020 December

https://doi.org/10.3847/PSJ/abc42c

© 2020. The Author(s). Published by the American Astronomical Society.

Exploring Trans-Neptunian Space with TESS: A Targeted Shift-stacking Search for
Planet Nine and Distant TNOs in the Galactic Plane
Malena Rice1

and Gregory Laughlin

Department of Astronomy, Yale University, New Haven, CT 06511, USA; malena.rice@yale.edu
Received 2020 July 7; revised 2020 October 2; accepted 2020 October 15; published 2020 December 22

Abstract
We present results from a new pipeline custom-designed to search for faint, undiscovered solar system bodies
using full-frame image data from the NASA Transiting Exoplanet Survey Satellite (TESS) mission. This pipeline
removes the baseline ﬂux of each pixel before aligning and coadding frames along plausible orbital paths of
interest. We ﬁrst demonstrate the performance of the pipeline by recovering the signals of three trans-Neptunian
objects—90377 Sedna (V=20.64), 2015 BP519 (V=21.81), and 2007 TG422 (V=22.32)—both through shiftstacking along their known sky-projected paths and through a blind recovery. We then apply this blind-search
procedure in a proof-of-concept survey of TESS Sectors 18 and 19, which extend through a portion of the Galactic
plane in the Northern Hemisphere. We search for dim objects at geocentric distances d=70–800 au in a targeted
search for Planet Nine and any previously unknown detached Kuiper Belt objects that may shed light on the Planet
Nine hypothesis. With no input orbital information, our present pipeline can reliably recover the signals of distant
solar system bodies in the Galactic plane with V<21 and current distances d150 au, and we elaborate on paths
forward to push these limits in future optimizations. The methods described in this paper will serve as a foundation
for an all-sky shift-stacking survey of the distant solar system with TESS.
Uniﬁed Astronomy Thesaurus concepts: Trans-Neptunian objects (1705); Detached objects (376); Minor planets
(1065); Small solar system bodies (1469); Solar system (1528); Planetary science (1255); Planetary theory (1258);
Sky surveys (1464); Natural satellites (Solar system) (1089); Solar system planets (1260); Solar system astronomy
(1529); Surveys (1671)
Supporting material: animation
found by Batygin et al. (2019), with a=500 au and aphelion
distance Q=625 au, corresponds to magnitude V=19.0–22.2,
where the exact value is determined by the planet’s location along
the orbit and its inferred albedo.
Several recent and ongoing searches have placed observational
constraints on the properties of Planet Nine. Meisner et al. (2018)
applied data from the Wide-Field Infrared Survey Explorer
(WISE; Wright et al. 2010) to search for the proposed planet at
high Galactic latitudes, ruling out a bright planet (W1<16.7,
where the W1 bandpass is centered at 3.4 μm) at 90%
completeness over 3πradians on the sky. The Backyard Worlds:
Planet 9 citizen science project described in Kuchner et al. (2017)
has also used the WISE data set in a more extended Planet Nine
search, employing W1 along with an additional wavelength band
(W2, centered at 4.6 μm) and resulting in the discovery of the
brown dwarf WISEA J110125.95+540052.8. While it is not
speciﬁcally designed to search for Planet-Nine-like signals, the
Dark Energy Survey (DES; Dark Energy Survey Collaboration 2005) covers 5000 square degrees in the southern sky and is
sensitive to dim Planet Nine-like signals at optical and nearinfrared wavelengths. From the survey’s ﬁrst four years on-sky,
the DES collaboration reported the discovery of hundreds of
TNOs, including some relevant to the Planet Nine hypothesis
(Becker et al. 2018; Bernardinelli et al. 2020). Indirect
gravitational searches have also been pursued (Fienga et al.
2016; Holman & Payne 2016a, 2016b), but these searches require
a long time baseline of precise positional measurements across
many gravitational probes to distinguish the effects of Planet
Nine from those induced by the Kuiper Belt (Rice &
Laughlin 2019a).

1. Introduction
The outer reaches of the solar system, at distances
d 70 au, remain largely unexplored. Individual objects with
orbits exterior to Neptune’s—known as trans-Neptunian
objects, or TNOs—are challenging to detect; owing to the
steep, F∝1/r4 diminution of reﬂected ﬂux, only the brightest
such objects have been discovered. Indeed, at the time of
writing, fewer than 100 detached Kuiper Belt objects (KBOs),
with perihelia q40 au and no direct interactions with the
known solar system planets, have been discovered.
These objects, however, are of exceptional interest due to the
unique window that they provide into the dynamical evolution of
the outer solar system. The observed apsidal and nodal alignment
of detached KBOs, combined with the unexpectedly high
inclinations and eccentricities of several outer solar system small
body populations, has led to the proposition that a ninth, superEarth sized planet, commonly known as “Planet Nine,” may
reside in the distant solar system (Trujillo & Sheppard 2014;
Batygin & Brown 2016; Malhotra et al. 2016). Dynamical
simulations reveal that in order to account for this observed
alignment among KBOs, Planet Nine would likely possess a
large semimajor axis (a=400–800 au), a high inclination
(i=15°–25°), and a substantial eccentricity (e=0.2–0.5;
Batygin et al. 2019). The best-ﬁt orbital solution for Planet Nine
1

NSF Graduate Research Fellow.

Original content from this work may be used under the terms
of the Creative Commons Attribution 4.0 licence. Any further
distribution of this work must maintain attribution to the author(s) and the title
of the work, journal citation and DOI.

1

## PDF page 2

The Planetary Science Journal, 1:81 (18pp), 2020 December

Rice & Laughlin

Planet Nine remains elusive. If it exists, the most promising
places to look might now be the regions of the sky with the
highest stellar density, where a slowly moving point source is
particularly difﬁcult to pinpoint and isolate. A bright and
compelling signal lost in the noise of the Galactic plane would
not be unprecedented; for example, the binary brown dwarf
system Luhman 16, only 2 pc from the Sun, remained
undiscovered until 2013 as a consequence of its proximity to
the Galactic plane (Luhman 2013).
We present results from a systematic search for objects in the
outer solar system (a=70–800 au) using a custom shiftstacking pipeline designed for use with full-frame images
(FFIs) from the Transiting Exoplanet Survey Satellite (TESS;
Ricker et al. 2015). The basic idea of the underlying shiftstacking technique—also called “digital tracking,” “deorbiting,” or “pencil-beam surveys” in the literature—has been
implemented in several preceding works to search for new solar
system satellites (Holman et al. 2004; Kavelaars et al. 2004;
Burkhart et al. 2016) and TNOs (Gladman et al. 1998, 2001;
Bernstein et al. 2004), and a version of it was recently proposed
for application to TESS by Holman et al. (2019). Our
implementation includes a number of reﬁnements that are
speciﬁc to ﬁnding particularly distant solar system objects in
the TESS data set.
For the purposes of this study, we focus on Sectors 18 and
19, which lie directly along the Galactic plane. Our focus on
this region is motivated by two factors. First, based on the most
recent parameter updates provided by Batygin et al. (2019), the
most likely remaining parameter space for Planet Nine—and,
speciﬁcally, the parameter space that is most poorly constrained
by other surveys such as Pan-STARRS (Kaiser et al. 2002)—
lies in the vicinity of the Galactic plane (see Figure 25 of
Batygin et al. 2019). If Planet Nine exists in the Galactic plane,
this would help to explain why it has not yet been discovered,
as stellar contamination severely limits optical searches in this
region of the sky. Thus, by focusing on Sectors 18 and 19,
which encompass much of the Galactic plane in the northern
sky, we complete a targeted search aimed at the region in which
Planet Nine is most likely to lie.
Second, a survey of Sectors 18 and 19 allows us to quantify
the performance of our pipeline in a noisy region of the sky that
has previously been difﬁcult to study with single-frame
exposures. We demonstrate that shift-stacking is a promising
method to search for dim outer solar system objects using allsky surveys, strengthened by its ability to recover sources that
would otherwise be lost in the noise due to stellar crowding in
single-frame exposures. While previous studies have employed
the TESS data set for solar system science applications (Pál
et al. 2018, 2020; McNeill et al. 2019), we present results from
the ﬁrst survey designed to detect undiscovered solar system
objects in the TESS data set.

ideally suited to search for high-inclination solar system
objects. Due to the TESS camera’s point-spread function
(PSF), 50% of the ﬂux from an object falls within 1 pix2 of the
object’s peak ﬂux location, while 90% falls within 4 pix2.2
TESS observations are organized into sectors, each of which
corresponds to a single spacecraft pointing. Each hemisphere is
spanned by 13 observing sectors, and TESS spends 27
consecutive days collecting data for each sector. These
observations include 30-minute cadence full-frame images
over the full ﬁeld of view, as well as 2-minute cadence
“postage-stamp” images of individual bright stars.
We take advantage of TESS’s extensive sky coverage by
searching for dim, slow-moving objects in the calibrated Sector
18 and Sector 19 FFIs. The locations of these sectors in the sky
relative to the ecliptic plane, the Galactic plane, and the range
of expected Planet Nine orbits are displayed in Figure 1. The
sampled Planet Nine orbital elements were randomly selected
from the ranges 400 au < a<800 au, 15°i25°, and
0.2e0.5 with randomly oriented orbital angles. We then
used the PyEphem software package to translate the selected
orbital elements into projected sky locations and to plot those
locations over a span of 10,000 yr (the limiting time span
covered by PyEphem).
To quantify the performance of our pipeline, we also recover
previously known objects using calibrated FFIs from Sector 5.
The difference in ﬂux density based on proximity to the
Galactic plane is apparent: the average pixel ﬂux in Camera 1
of Sector 19, which lies along the Galactic plane, is a factor of
∼1.5 higher than in Camera 1 of Sector 5, which is at a ∼30°
separation from the Galactic plane. We download all frames,
which have been corrected for instrument and detector artifacts,
directly from the Mikulski Archive for Space Telescopes
(MAST).3
3. Methods
To search for TNOs in the TESS data set, we developed a
linear shift-stacking pipeline that checks a pre-deﬁned set of
potential orbit paths for objects of interest. This pipeline
includes three primary components: (1) an algorithm that
subtracts the ﬂux baseline on a per-pixel basis, (2) a shiftstacking algorithm that coadds all baseline-subtracted images
along potential TNO paths in search of strong local maxima,
and (3) an automated algorithm for extracting candidates. By
summing many small deviations from the ﬂux baseline over a
large number of exposures, we recover dim objects far below
the detection limit of an individual frame.
We divided each TESS CCD into 256×256 pixel cutout
regions in a grid that overlaps itself by 128 pixels in either
direction. With this partition, each region of the sky interior to
the edge of the CCD is present in four different shift-stacking
frames. This degeneracy improves the likelihood that any given
frame will enclose the full path of an outer solar system object.
It also decreases the likelihood that we will miss any given
object during our vetting procedure.
We ran our pipeline on the Grace cluster at the Yale Center
for Research Computing, using one compute node and one
CPU per 256×256 pixel cutout region. The full pipeline
described in this section takes 1–3 hr (wall time) to run with the

2. Data Overview
The TESS spacecraft includes four cameras each comprised
of four CCDs with 2048×2048 pixels per CCD. Each pixel
spans 21″×21″ for a combined total ﬁeld of view 24°×96°,
extending from the ecliptic pole toward the ecliptic plane at
each spacecraft pointing. The survey’s observing strategy
covers most of the sky away from the ecliptic plane, extending
down to ecliptic latitude b 6° and spending the most time
observing the ecliptic poles (the “continuous viewing zone”
that retains coverage as the pointings change). TESS is thus

2

https://heasarc.gsfc.nasa.gov/docs/tess/the-tess-space-telescope.html
http://archive.stsci.edu/tess/bulk_downloads/bulk_downloads_fﬁ-tp-lcdv.html
3

2

## PDF page 3

The Planetary Science Journal, 1:81 (18pp), 2020 December

Rice & Laughlin

Figure 1. Mollweide projection of the TESS ﬁeld of view in celestial coordinates, with the ecliptic plane shown in navy and the Galactic plane in purple. A purple star
denotes the location of the Galactic center. The regions of the sky observed in Sectors 18 and 19 are delineated in red and gray, respectively. We sample and plot 150
random Planet Nine orbits in light blue to show the overlap between the possible Planet Nine orbits and the region observed by TESS. We target the region of space in
which the Galactic plane intersects with possible Planet Nine orbits. The candidate outer solar system objects presented in this study are included in green for
reference.

consistently well-performing ﬁt to each of the two light-curve
segments. We examine the residuals of our polynomial ﬁts in
search of asymmetries and alter our masks accordingly.
After this ﬁrst pass at removing discontinuities, we also
remove the 10% of time-series frames in which the median ﬂux
gradient across all pixels has the largest magnitude. In this way,
we discard systematics corresponding to rapid ﬂux changes
affecting the full cutout region, which introduce additional
scatter and degrade the quality of our ﬁts. This allows us
to more accurately determine the baseline background ﬂux
present in all pixels.
We then determine the maximum ﬂux of each remaining
pixel time series and mask out the 10% of pixels that reach the
highest ﬂux values. Removal of the brightest pixels eliminates
sequences with the highest Poisson noise. A retained pixel will
strengthen a detected signal only if the ﬂux observed from the
solar system object of interest is greater than the Poisson shot
noise from the ﬂux counts within that pixel.
The bright eliminated pixels are typically associated with
stars and bright asteroids in the frame that would reduce the
signal-to-noise ratio (S/N) of any detections. If an object
passes over one of these masked pixels, the pixel makes no
contribution to the signal determined across the full shift-stack.
As a result, if a TNO lies directly on top of masked pixels
during the majority of a TESS sector, it will likely not be
detected by our algorithm. To be detectable, a TNO must cross
over masked pixels for a sufﬁciently small fraction of a TESS
sector—deﬁned such that the total summed ﬂux over the
unmasked frames produces a 5σ signal above zero ﬂux in our
aggregate frame.

polynomial baseline subtraction, while this time is increased to
7–8 hr with the principal component analysis (PCA) baseline
subtraction. We processed each cutout frame independently; as
a result, we were able to run a full sector at a time, processing
all cutout regions in parallel.
3.1. Baseline-subtraction Algorithms
Our baseline-subtraction procedure includes both a preprocessing pixel-masking stage (Section 3.1.1) and two independent methods for removing the ﬂux baseline, where both
methods ﬁt the baseline on a pixel-by-pixel basis. We use
the polynomial baseline-subtraction method described in
Section 3.1.2 to return our key results, and we use the PCA
baseline-subtraction method described in Section 3.1.3 as a
consistency check. By probing parameter space with two
independent data-processing procedures, we ensure that only
the most robust candidates remain in our ﬁnal search results.
3.1.1. Preﬁt Pixel Masking

We ﬁrst use a predetermined mask, set individually for each
sector during a preliminary testing phase, to remove a fraction
of frames displaying large systematic signals from the full time
series. These masks eliminate ﬂux discontinuities in the pixel
time series that generally occur at the beginning, middle, and/
or end of each TESS sector. In Sectors 18 and 19, the removal
of discontinuities at the center of each time series leaves two
roughly equal-length ∼6- to 7-day light curves for each pixel,
separated by a ∼5- to 10-day gap.
The two time-series masks—one for Sector 18 and another
for Sector 19—were selected using an iterative trial-and-error
process with our polynomial baseline-subtraction method
(Section 3.1.2). For each sector, we obtain a mask that removes
the fewest possible time frames while still providing a

3.1.2. Polynomial Baseline Subtraction

Our ﬁrst baseline-subtraction method uses a low-order
polynomial to ﬁt and subsequently subtract the baseline of
3

## PDF page 4

The Planetary Science Journal, 1:81 (18pp), 2020 December

Rice & Laughlin

for pixels with substantial variability—for example, those
containing a transient source with strong ﬂux variability over a
timescale of hours to days.
3.1.3. PCA Baseline Subtraction

In our second baseline-subtraction method, we use the
RegressionCorrector class4 of the lightkurve Python
package to estimate the baseline ﬂux proﬁle of each pixel. This
method reduces the properties of N regressors, or surrounding
pixels, into their constituent components using PCA. Reduction
to these principal components removes long-term variability
and stochastic noise from the estimated baseline. The PCA
components are then combined with the RegressionCorrector to determine the best-ﬁtting baseline correction using
linear regression.
For each pixel subtraction, we use the 2000 nearest pixels as
regressors. We exclude from this analysis all pixels that lie
within 5 pixels of the pixel for which the baseline is being
determined. In this way, we ensure that light from an object of
interest is not incorporated into its baseline subtraction,
reducing the risk of self-subtraction. We use three PCA
components; from initial testing, we ﬁnd that additional
components add to the algorithm computation time without a
substantial improvement in performance.
The PCA method described here determines the baseline ﬂux
of a pixel based on its neighbors in the frame, meaning that
residual long-term signals that remain after our initial masking
are not removed by this baseline subtraction. While this
reduces the likelihood of self-subtraction for slowly moving
objects such as Planet Nine, it also increases the rate of false
positives due to an incomplete subtraction of stellar signals. For
this reason, we require that all candidates are ﬁrst detected
using the polynomial baseline-subtraction method before
verifying their recoverability with the PCA method.

Figure 2. Sample polynomial ﬁts to the light curve of a representative Sector
19 pixel. The top panel shows the full ﬂux range covered by the pixel’s time
series, while the bottom panel zooms in to the regions that we ﬁt after
discarding the sloping systematics dominant at the middle and end of the time
series. The gray shaded regions are excluded from our analysis, and times
included in the baseline ﬁt and subsequent shift-stack are shown in purple.
After masking, 540 frames are retained. Each light-curve component is ﬁt
separately with a polynomial shown in red.

each pixel, with ﬂux as a function of time F(t) given by
F (t ) = k 0 + k1t + k 2 t 2+ ... + k n t n.

(1 )

Here, kn are constants with values determined in the ﬁtting
process. We ﬁt the two halves of the light curve separately and
consider polynomials with degree np=1–5 for each, calculating the reduced χ2 value,
c2 =

i= nt ⎛

)2 ⎞

(Fobs, i - Ffiti
1
⎟,
å⎜
(n t - n p ) i = 1 ⎝
s 2i
⎠

3.2. Shift-stacking
3.2.1. Description of the Algorithm

After completing the baseline-subtraction process, we input
the reduced images into our shift-stacking algorithm to recover
TNO candidates of interest. Our pipeline operates in two
modes: one designed to recover known objects along a known
path, and another designed to implement a blind search for
unknown objects.
When we have prior knowledge of a TNO’s path, it is
possible to recover the object’s signal by simply coadding all
baseline-subtracted frames along the known path using the
process outlined in steps 1–3 of Figure 3. In this mode of
operation, our pipeline collects and sums the small systematic
ﬂux increase from the TNO over the full time series, resulting
in a point-like signal. By contrast, ﬂuctuations in the
surrounding pixel values are produced by Poisson noise; they
should, as a result, sum to values centered on zero that adhere
to N statistics. We demonstrate in Section 4.2 the results of
this method as applied to several known objects in the TESS
data set.
The discovery of objects with unknown locations and orbital
parameters is a more challenging task. To ﬁnd new candidate
objects in TNOs, we shift and stack our baseline-subtracted

(2 )

for each ﬁt. The total number of frames in the time series is
given by nt, whereas Fobs,i and Fﬁt,i are the observed and
polynomial ﬁt ﬂux values, respectively, at frame i, and σi is the
uncertainty reported for the ﬁtted pixel at frame i in the fullframe image FITS ﬁle. We iterate over np values for each pixel,
keeping only the ﬁt that results in the lowest χ2 value from
Equation (2). We independently apply this ﬁtting procedure to
both light-curve segments associated with each pixel. An
example ﬁt for a Sector 19 light curve is shown in Figure 2.
This baseline-subtraction procedure makes no attempt to
preserve information regarding the baseline ﬂux of each pixel
relative to its neighbors. As a result, if any pixels in the frame
still include substantial stellar ﬂux after the removal of bright
pixels described in Section 3.1.1, the baseline ﬂux of the star(s)
in the pixel should also be removed by this process. This helps
to prevent spurious “signals” that appear from stacking frames
along paths that cross over the locations of stars that have not
been fully masked. The polynomial baseline-subtraction
method assumes a smooth ﬂux proﬁle that can be well
captured by a polynomial function, so it performs more poorly

4
See https://docs.lightkurve.org/api/lightkurve.correctors.RegressionCorrector.
html for documentation.

4

## PDF page 5

The Planetary Science Journal, 1:81 (18pp), 2020 December

Rice & Laughlin

be especially useful near the edges of our current detection
limits.
Without interpolation, the shift-stacking component of our
pipeline consists of only quick array operations set up in a grid,
with (nx + 1) · (n y + 1) operations for nx x -shifts and n y y -shifts.
For example, for 4 < Dx < 47 pixel shifts in the x-direction and
-8 < Dy < 8 pixel shifts in the y-direction, used in our blind
Sector 18 search, nx=43 and ny=16 for a total of 748 array
operations.
The range of orbits considered in a given search determines
the number of shifts necessary to include in this grid. In the
parameter space explored by this work, where Earth’s motion
dominates the objects’ motion along the detector, the range of
distances spanned by the population of interest at the observing
epoch is the primary determining factor for appropriate values
of nx and ny. This distance, together with the projected
magnitude of an object, is also our primary observable for the
distant solar system objects studied in this survey, which
subtend short orbital arcs spanning consecutive nights (see,
e.g., Bernstein & Khushalani 2000). We refer to Section 4.8 for
a description of the relationship between an object’s orbital
elements and its projected path on the TESS detector, which
can be used to deduce the x- and y-shifts of interest.

Figure 3. Overview of the shift-stacking algorithms included within our
pipeline. The top row (steps 1–3) describes the general process of shift-stacking
and can be applied to recover known objects along their projected orbits. The
bottom row (steps 4–6) illustrates the additional steps implemented to create
the “best-ever” frames used in our blind search.

images across all plausible orbital trajectories to create an
aggregate “best-ever” frame using the process described in
steps 4–6 of Figure 3. These best-ever frames collate the results
from all shift-stack paths of interest in a region of the sky into a
single information-dense aggregate frame.
We initiate the creation of a best-ever frame by placing the
ﬁrst baseline-subtracted image of our time series in the center
of an empty image—a 2D array of zeros. As illustrated in
Figure 3, we then shift and coadd all images in the time series
along a path of interest. Because our baseline-subtracted
images record only deviations from the ﬂux baseline, each
constituent pixel stack, in the absence of strong systematic
signals or objects in the frame, sums to a small number close
to zero.
We then compare our post-shift-stacking image to the
previous image and save only the highest ﬂux value attained by
each pixel (step 5 in Figure 3). For the ﬁrst shift-stack path, all
positive values are saved because our original image consists of
only zeros. We repeat this process along all possible paths;
after many iterations, the zeros of the original image are
replaced with positive values. The emergent best-ever frame
tracks systematic positive deviations from the baseline ﬂux
along a path. We stress that these frames are not sky images,
but rather a graphic assessment of all the shift-stack paths under
consideration within a single patch of sky.
We make some simplifying assumptions to minimize the
computational expense of this search. First, we assume a
constant speed across the frame for each TNO and do not
incorporate deviations from a linear path between the start and
end pixel. This approximation should hold for all bound TNOs
of interest because their orbital motion generates only relatively
small deviations from a primary projected path determined by
Earth’s parallax. We also consider only integer total pixel
shifts, and we shift and stack frames only at integer pixel
intervals. While our pipeline includes the option to interpolate
to subpixel shifts, we found that this alteration signiﬁcantly
slows down the pipeline without substantially changing the
results. Subpixel shifts may be useful in future iterations of this
work to maximize the recovered ﬂux from a source; this could

3.2.2. Distinguishing between Systematic and True Signals

The excess ﬂux from an astronomical object is maximized
by summing along the closest possible path to that of the
object’s true orbit. Similar paths that only partially align with
the correct orbit produce an excess in ﬂux, but that excess is
weaker than that from the shift-stack that most closely ﬁts the
object’s track. Thus, a properly recovered object should appear
in our best-ever frames as a point source with a surrounding
“cloud” of radially decreasing brightness, where the central
pixel has the peak ﬂux and the cloud corresponds to similar
orbit paths that overlap with, but are slightly misaligned with,
the true path.
Imperfections in the baseline-subtraction method can also
lead to artiﬁcial ﬂux excesses. If the determined baseline for a
given pixel does not closely follow that pixel’s true proﬁle, a
bias is introduced such that the baseline-subtracted light curve
no longer follows Poisson statistics about a baseline of zero.
The bias is then propagated forward such that the associated
pixel stacks no longer sum to values centered around zero,
producing systematic features in our best-ever frames.
Bright asteroids outside of our search limits serve as a major
source of systematics in the shift-stacked frames. Asteroids
moving across the frame can produce strong spikes in
individual pixel light curves, leading to a peaked ﬂux proﬁle
that is captured by neither a polynomial ﬁt nor a PCA ﬁt using
the surrounding pixels. Our initial pixel-masking process
removes only gradients that are uniformly present across the
entire frame, rather than those attained by individual pixels.
Fortunately, these systematics typically manifest as extended
structures in the best-ever frames, without the tapering cloudlike effect of the true objects (see Section 4.2 for speciﬁc
examples). Thus, differentiating between systematics and true
objects becomes a challenging task only for very dim objects or
very slow-moving objects (see Section 4.7). We apply both
baseline-subtraction methods, which each produce different
systematic patterns, to mitigate this problem.
5

## PDF page 6

The Planetary Science Journal, 1:81 (18pp), 2020 December

Rice & Laughlin

3.3. Automated Candidate Extraction

4.1. Search Limits

After creating our best-ever frames (steps 4–6 in Figure 3),
we then identify all local maxima in these frames with summed
ﬂux 3σ above zero, where the standard deviation is computed
across the entire frame. We accomplish this by ﬁrst applying a
maximum and minimum ﬁlter to the best-ever image, each with
a neighborhood size of 5 pixels. We then ﬁnd locations where
the difference between the maximum and minimum ﬁltered
images is at least 3σ. To quickly identify the strongest signals,
we distinguish between sources recovered at 3–5σ and at
signiﬁcance higher than 5σ. Finally, we calculate the weighted
center of ﬂux of each identiﬁed local maximum to more
precisely pinpoint each candidate location in the frame.
By applying this procedure to the best-ever frames, rather
than to each individual shift-stacked frame, we simultaneously
extract all of the strongest signals in a given frame. Our
signiﬁcance thresholds are set relative to zero, meaning that
they are more representative of an object’s signiﬁcance in a
single shift-stack frame (obtained from steps 1–3 in Figure 3)
than its signiﬁcance relative to other shift-stacking combinations of neighboring pixels. However, we note that the standard
deviation of the best-ever frames may substantially differ from
that of an individual shift-stack frame.
In its current form, our automated source-extraction algorithm does not distinguish between point-like sources and more
extended sources. As a result, all sources must be further
examined to verify whether they resemble compact signals
rather than elongated systematics. Regardless, the automated
algorithm serves as a useful tool to quickly identify possible
sources of interest and to guide the eye. Future developments of
this pipeline will replace this module with an alternative
computer-vision algorithm to efﬁciently distinguish between
systematics and true signals in a more fully automated manner.

Because outer solar system bodies have slow orbital
velocities relative to that of Earth, their movement across the
TESS CCDs is dominated by Earth’s parallactic motion. All of
the TESS cameras are aligned with the ecliptic plane in which
Earth orbits, meaning that over a 27-day observing sector,
slowly orbiting outer solar system objects primarily move in
one direction—horizontally across the TESS frame (in the xdirection)—with little vertical (y-direction) motion. As a result,
we set the x-pixel shift limits of our searches based on the
expected parallactic movement of an object on a circular orbit
at the distance of interest (see Section 4.8). We also allow for
shifts of up to±8 pixels (±168″) in the y-direction across the
masked temporal baseline to account for orbital motion on
high-inclination orbits.
The TESS spacecraft itself is not stationary relative to the
Earth: it follows a highly eccentric geocentric orbit—
characterized by perigee and apogee at 17R⊕ and 59R⊕,
respectively—with a 13.7-day period in a 2:1 resonance with
the Earth’s moon (Ricker et al. 2015). For an object at
d=35 au, the difference between perigee and apogee can
induce a positional shift of up to 19″ (<1 pixel) on the TESS
detector across a single observing sector. While this subpixel
shift is too small to affect the results presented here, which
focus on the distant solar system (d 35 au), the TESS
spacecraft orbit should be taken into account in studies
focusing on more nearby solar system populations—particularly objects interior to d=32 au, where the TESS spacecraft
motion can induce a shift exceeding one pixel.
4.2. Recovery of Known Objects
We begin by testing the pipeline’s ability to blindly recover
the known outer solar system objects listed in Table 1. We
show that distant TNOs with magnitudes down to V∼22 are
readily recoverable and distinguishable from systematic effects
in our Sector 5 best-ever frames, and we provide three
examples of known TNOs—90377 Sedna (Brown et al. 2004),
2015 BP519 (Becker et al. 2018), and 2007 TG422—run
through our pipeline using its two modes of operation: with
input orbital information, and with our blind-search method. To
encompass the orbits of each of these objects, our blind
searches in this section span pixel shifts corresponding to
circular orbits at distances between 35 and 800 au. Our results
are summarized in Figure 4, and we describe each individual
recovery below.

3.4. Full Pipeline Workﬂow—Blind Candidate Search
Combining our three pipeline components, we iteratively run
the full pipeline on each frame cutout across each camera and
CCD of a sector. After initial pixel masking—both in the
temporal and spatial dimensions—we apply our polynomial
baseline subtraction to individual cutout regions. We shift-stack
the reduced images, then use the results to select promising
sources with our automated candidate-extraction algorithm. We
vet these candidates by eye and select only those that resemble
point-like signals. Then, we re-reduce the cutout regions with
identiﬁed promising sources using the more computationally
expensive PCA baseline subtraction. We repeat the shift-stack
process and the automated candidate extraction, then crossmatch to ﬁnd which candidates were re-recovered.

4.2.1. 90377 Sedna

One particularly interesting test case is that of Sedna, a
detached Kuiper Belt object described in the ﬁrst row of
Table 1. Sedna has a high eccentricity (e=0.86) and large
semimajor axis (a = 484 au), and its current proximity to
perihelion in its orbit (q=76.1 au) makes it one of the
brightest detached KBOs, at magnitude V=20.64 during the
time of the TESS Sector 5 observations. Sedna’s location in its
orbit at the time of observation is shown in the top right panel
of Figure 4, with the ecliptic and Galactic planes included for
reference. Sedna is a prime test object for our algorithm
because it is a distant object with a correspondingly short path
length across the TESS cameras (42 pixels over the 22-day
baseline of Sector 5 data kept after initial masking) that lies
below the TESS single-frame detection limit.

4. Results
After developing our pipeline, we demonstrated its performance by recovering the signals of three known outer solar
system objects. We then applied the same framework to blindly
search for new candidate objects in TESS Sectors 18 and 19,
using injection tests to verify the performance of our pipeline.
Finally, we developed a formalism to interpret the orbits of
objects recovered in the TESS frames with shift-stacking.
6

## PDF page 7

The Planetary Science Journal, 1:81 (18pp), 2020 December

Rice & Laughlin

Table 1
Blind Recovery Results for the Three Known Objects Shown in Figure 4
Name
90377 Sedna

2015 BP519

2007 TG422

(Sector,
Cam, CCD)

Cutout
Origin

(5, 1, 4)

(1450,
1024)

(5, 3, 2)

(5, 1, 3)

(900, 70)

(1367,
1260)

Type

R.A. (deg)

Decl. (deg)

(Dx, Dy )

V

d (au)

r (km)

Nframes

Signiﬁcance

nominal

56.8960

7.6094

L

20.64

86.2

500

L

L

PCA,
known
poly, blind
PCA, blind

L

L

L

L

L

L

733

15.3σ

57.1268
57.1268

7.6637
7.6637

(40, −2)
(40, −2)

20.81
20.43

93.3
93.3

539
644

733
733

11.6σ
8.7σ

nominal
PCA,
known
poly, blind
PCA, blind

66.8552
L

−33.6904
L

L
L

21.81
L

54.4
L

299
L

L
733

L
14.3σ

67.3436
67.1341

−33.3435
−33.6660

(68, 6)
(65, −3)

22.25
21.55

54.8
57.5

95.9
146

733
733

3.2σ
5.5σ

nominal

69.9593

8.7433

L

22.32

36.8

168

L

L

PCA,
known

L

L

L

L

L

L

736

5.8σ

Note. Values are reported at the last unmasked time in Sector 5, at t=2458461.19 JD (2018 December 8) for all three frames. Nominal values were extracted from
JPL Horizons at the same epoch, and radii were computed using pV=0.32, 0.08, and 0.04 for Sedna, 2015 BP519, and 2007 TG422, respectively. We do not include
nominal shift-stack paths for these objects because while the projected path of each object is known, nonlinearities in these paths imply that the “best” recovery may
not be a straight line from the start to end location of the object during this time series. The cutout origin is reported in pixels, referenced from the ﬁrst data pixel of the
FFI. 2015 BP519 also crosses Sector 4, Camera 3, CCD 1; for a direct comparison with the other two objects, we elect to include only its Sector 5 track in our analysis.
Because 2007 TG422 was not recovered in the corresponding best-ever frame, we include only its nominal and known-path recovery values here for reference.

We illustrate our known-path recovery of Sedna in the top
left frame of Figure 4, where we recovered Sedna’s signal at
15.3σ. We deﬁne the signiﬁcance of the known-path recoveries
relative to the standard deviation of the full frame after masking
out the 8×8 pixel region surrounding the recovered object.
This recovery was obtained by summing 733 PCA baselinesubtracted FFIs along Sedna’s known path. Because we complete
the shift-stacking process without accounting for Sedna’s subpixel
location, the primary ﬂux peak is shared among a few neighboring
pixels. This is expected because a moving object spends the most
time toward the edges of a pixel, resulting in substantial ﬂux
spillover into neighboring pixels. Furthermore, because of the
TESS PSF, only 50% of the ﬂux from an object falls within 1 pix2
of the object’s peak ﬂux location.
The second and third columns of Figure 4 show our pipeline’s
blind recovery results obtained using the polynomial and PCA
baseline subtractions, respectively. We emphasize that these two
frames are both best-ever images obtained with no prior
information related to Sedna’s location or expected properties.
Despite the absence of this input information, we recover Sedna at
high signiﬁcance in both images: at 11.6σ in the polynomial
recovery, and at 8.7σ in the PCA recovery. In the best-ever images,
the standard deviation used to set the recovery signiﬁcance is
determined after masking out the 20×20 pixel region surrounding the recovered object because the recovered signals are
substantially more extended than in the known-path recoveries.

Figure 4. Each of the stacked 2015 BP519 frames in Figure 4
aggregates the signals of 733 TESS FFIs after initial masking.
2015 BP519 is readily recoverable through shift-stacking due to
its current location near perihelion and its relatively large radius,
although its fainter magnitude results in a weaker recovery than
that of Sedna. The recovery of 2015 BP519 along its known path
is only marginally weaker than the corresponding recovery for
Sedna, with a 14.3σ peak. The best-ever frames, on the other
hand, show substantially weaker detections than those of Sedna,
likely owing to the dimmer magnitude of 2015 BP519. While
2015 BP519 still produces a clear signal recovered at high
signiﬁcance, its weaker recoveries suggest that it is approaching
the magnitude limit of our blind search.
4.2.3. 2007 TG422

2007 TG422 is the dimmest of the three sample TNOs that we
recover, and it clearly demonstrates the power of shift-stacking to
recover even very dim (V∼22.3) signals with conﬁdence.
Although it is the nearest of the three objects detailed in Table 1,
at a distance d=36.8 au, 2007 TG422 is also signiﬁcantly smaller
than Sedna and 2015 BP519, with a radius r=168 km assuming
pV=0.04—appropriate for a neutral-colored TNO such as 2007
TG422 (Stansberry et al. 2008). With eccentricity e=0.931,
semimajor axis a=512 au, and perihelion q=35.6 au, 2007
TG422 is currently observable due to its proximity to perihelion, as
shown in the bottom right panel of Figure 4.
Our 5.8σ known-path recovery of 2007 TG422, aggregated over
736 frames, corresponds to a contributed ﬂux of only 0.0645 e s−1,
well below the single-frame detection limit of TESS. As a result,
the known-path recovery of 2007 TG422 produces a point-source
signal just marginally brighter than the background. In both of the
two best-ever frames, no local maximum is found at the expected
location of 2007 TG422. This indicates that the TNO’s signal is
not strong enough to be recovered by our blind search, linear shiftstacking placing a clear bound on our magnitude limit.

4.2.2. 2015 BP519

2015 BP519 is a high-eccentricity (e=0.923) extreme TNO
with semimajor axis a=454 au and perihelion q=35.2 au. For
an assumed albedo pV=0.08 corresponding to a typical red TNO
(Stansberry et al. 2008), 2015 BP519 has a radius r=299 km.
The object’s known-path recovery, best-ever recoveries, and
location along its orbit are portrayed in the second row of
7

## PDF page 8

The Planetary Science Journal, 1:81 (18pp), 2020 December

Rice & Laughlin

Figure 4. Dim solar system objects Sedna (V=20.64), 2015 BP519 (V=21.81), and 2007 TG422 (V=22.32) recovered through our shift-stacking pipeline. The
ﬁrst column displays the PCA baseline-subtracted recovery of each object along its known projected path on the sky, with varying image dimensions set by the path
length covered by the object. The second and third columns show best-ever frames of the same objects, which compile the results of a blind search for any objects with
x-pixel shifts corresponding to d=35–800 au and with y-pixel shifts −8<Δy<+8 across the single-sector baseline of TESS in a 128×128 pixel frame
encompassing the known objects. No prior orbital information about the objects is incorporated in these blind recoveries. The fourth column shows the location of
each object in its orbit at the time of recovery, with the ecliptic plane shaded in red and the Galactic plane shaded in blue for reference.

Figure 5. Animation of all 733 polynomial baseline-subtracted frames used to recover Sedna in Figure 4. The left panel displays a time series of the baselinesubtracted frames, while the right panel shows the sequential sum of the frames as they appear on the left, shifted and stacked along Sedna’s path. Sedna appears as a
bright point source toward the upper central region of the right panel. The paths of two bright asteroids passing through the frame from 2018 November 18 to 21 and
from 2018 December 1 to 4 produce diagonal systematics in the corresponding Sedna best-ever frame.
(An animation of this ﬁgure is available.)

4.2.4. Systematics and Uncertainties

Each recovery of Sedna in Figure 4 includes a long, diagonal
streak toward the top of the frame. Figure 5 provides intuition
for the origin of this systematic feature, which directly
corresponds to a bright asteroid passing over the frame (see
the animation frames spanning 2018 November 18 to 21).
Although the central pixels along the asteroid path were

In addition to the signals of interest, each of the frames in
Figure 4 also includes systematic features. Systematics persist
due to imperfections in the baseline-subtraction process,
leading to residual effects that are asymmetric about the ﬂux
baseline.
8

## PDF page 9

The Planetary Science Journal, 1:81 (18pp), 2020 December

Rice & Laughlin

masked due to their high maximum ﬂux, the surrounding
regions remain unmasked. This results in a high transient ﬂux
within pixels coincident with the asteroid path, leading to a
high summed ﬂux when those pixels are included in a shiftstack.
The path of a second bright asteroid (see 2018 December 1 to 4
in Figure 5) is also evident as a diagonal streak in the lower region
of Sedna’s known path recovery, while the corresponding feature
is more diffuse in the best-ever frames. The diffusion of the
second asteroid’s signal is likely due to the larger y-component of
its movement, meaning that the blind shift-stack range of interest
does not capture movement directly along the asteroid orbit.
Systematics produced by foreground asteroids should be most
common close to the ecliptic plane of the solar system,
corresponding to TESS Camera 1 (where Sedna is located).
While we made no direct effort to discard these signals in this
work, the automated removal of such signals can be accomplished
through cross-matching with existing asteroid catalogs to further
clean the TESS data set prior to larger-scale surveys.
In the PCA best-ever frame, numerous block-like systematics are present to the right of Sedna, while these systematics
are absent in the polynomial subtraction frame. These features
likely result from an incomplete removal of residual stellar
ﬂuxes in the PCA baseline subtraction, which does not
incorporate the ﬂux baseline of the pixel at hand. We ﬁnd
from this example and others in our blind search that the PCA
best-ever frames tend to be noisier and thus more prone to
false-positive signals than the polynomial-subtracted frames.
However, as we describe in Section 4.7, the PCA frames are
also more sensitive to dim, slow-moving signals and thus
contribute great value to the Planet Nine search.
Horizontally extended systematic signals are present in the
2015 BP519 and 2007 TG422 best-ever frames as well. These
systematics are not directly attributable to asteroids, and they
appear with higher frequency near the Galactic plane. This
suggests that they may be associated with stars that have not
been fully masked from the frame.
The maximum ﬂuxes attained in each of the PCA best-ever
images are notably higher than those of their polynomial bestever counterparts. This is likely because the polynomial
subtraction method is more prone to self-subtraction: the
baseline proﬁle of each pixel is determined solely from that
pixel’s time-series ﬂux, rather than surrounding “background”
pixels in the frame. The known-path-recovery frame peaks at a
higher ﬂux than the polynomial best-ever frame, meaning that
the path determined from our best-ever frame is similar to but
not quite the same as Sedna’s actual path. Deviations between
these two maximum ﬂuxes stem from nonlinearities in the
object’s real path across the TESS frame, which are ignored in
the best-ever image creation.
While our PCA best-ever frames can be used to circumvent
the issue of self-subtraction, uncertainties related to the extent
of these path nonlinearities are inherent to our linear search
method. As a result, our magnitude estimates are systematically
lower than the real object magnitudes, and this effect is more
apparent for more nearby objects with stronger nonlinearities.
The path uncertainty and thus dilution of signal reduces the
range of magnitudes recoverable with this method; however, it
also suggests that recovered objects should be more amenable
to follow-up observations because their actual magnitudes may
be slightly elevated over those suggested by our best-ever
frames.

4.3. New Candidates from a Blind Search
4.3.1. Candidate Extraction

After verifying our ability to recover known objects, we then
conducted a blind search for previously unknown outer solar
system objects. We completed this search using all FFIs from
Sectors 18 and 19. Due to the presence of the bright star Polaris
(I=1.22; Ducati 2002) in Camera 3, CCD 3 of Sector 19, a
column of pixels across the CCD was saturated, leading to an
overestimated smear correction affecting multiple columns of
pixels.5 These columns produced strong systematics in our
pipeline; as a result, we discarded the affected 256×256
frames, which constitute a small fraction of our total sample.
We searched all paths with x-shift bounds set to match
a = 70–800 au for circular orbits: around 4  Dx < 47 pixels
after the initial masking step has reduced the full temporal
baseline to ∼19 days in Sector 18, and around 5Δx<58
pixels for the ∼23-day baseline in Sector 19. As in Section 4.2,
we also allowed for y-shifts of up to ±8 pixels across the
masked baseline to account for small path deviations from
solely parallax-dominated motion. After initial masking, our
ﬁnal image stacks included 574 frames in our Sector 18
analysis and 540 frames in our Sector 19 analysis. This is
roughly 25% fewer frames than were used in the Sector 5
recoveries described in Section 4.2, meaning that our
magnitude limit will accordingly be about 0.3 mag higher
before accounting for the increased stellar density in the
Galactic plane.
Our automated extraction process returned a large number of
3σ local maxima (typically between a few and a few dozen
per 256 × 256 frame) from the polynomial baseline-subtracted
best-ever frames. However, upon visual inspection, we found
that most of these local maxima could be quickly discarded as
systematics. We carefully inspected all frames, taking note of
those containing potentially promising candidate sources, and
re-ran the promising frames using the more computationally
intensive PCA baseline-subtraction method.
We cross-compared frames to determine whether the pointlike features present in the polynomial-subtracted best-ever
frames were recovered with the PCA subtraction. In many
cases, the second baseline subtraction revealed that these
features more closely resembled systematics when processed in
a different manner. By comparing our results from both
reductions, we narrowed down our set of candidates to those
listed in Table 2.
4.3.2. Physical Property Estimates

For each candidate, we estimated several physical properties:
sky coordinates, distance, radius, and magnitude. We extracted
each property using both baseline-subtraction methods, resulting in two separate estimates of each parameter in Table 2. The
discrepancy between results from each reduction method
provides a sense of the parameter uncertainty for individual
candidates. Below, we detail our methods for determining each
of these properties.
Sky coordinates. We directly extracted the coordinates of
candidates at each time based on their pixel locations in the
TESS frames. Because we did not implement our shift-stacking
method with subpixel precision, an uncertainty ﬂoor is set by
5
https://archive.stsci.edu/missions/tess/doc/tess_drn/tess_sector_19_
drn26_v02.pdf

9

## PDF page 10

The Planetary Science Journal, 1:81 (18pp), 2020 December

Rice & Laughlin

Table 2
Candidates Recovered in Best-ever Frames Obtained with Both Baseline-subtraction Algorithms
(S, Cam, CCD)

Cutout
Origin

1

(18, 2, 1)

2

Type

R.A. (deg)

Decl. (deg)

(Dx, Dy )

V

d (au)

r (km)

Nframes

Epoch (JD)

Signiﬁcance

(256, 384)

poly
PCA

43.9497
43.9497

69.3189
69.3189

(18, 1)
(18, 1)

21.11
21.15

167.7
167.7

1517
1487

573
573

2458810.25
2458810.25

9.29σ
3.98σ

(18, 2, 3)

(0, 1664)

poly
PCA

16.6250
16.6250

49.8912
49.8912

(24, 4)
(24, 4)

20.80
20.56

123.5
123.5

948
1060

573
573

2458810.25
2458810.25

6.69σ
4.31σ

3

(18, 3, 3)

(1280, 1664)

poly
PCA

344.4852
344.5048

78.6428
78.6538

(36, −3)
(34, −3)

21.32
20.92

83.8
88.7

343
462

574
574

2458810.25
2458810.25

6.09σ
5.70σ

4

(18, 4, 2)

(1664, 1664)

poly
PCA
poly
PCA

244.9781
244.9781
244.9781
244.9781

73.4310
73.4310
73.4310
73.4310

(32, 3)
(32, 3)
(32, 3)
(32, 3)

22.05
21.70
22.04
21.69

95.6
95.6
95.5
95.5

320
375
321
376

574
574
574
574

2458810.25
2458810.25
2458810.25
2458810.25

6.96σ
5.24σ
7.20σ
5.21σ

poly
PCA
poly
PCA

260.9884
260.9884
260.9884
260.9884

70.8163
70.8163
70.8163
70.8163

(32, 0)
(32, 0)
(32, 0)
(32, 0)

22.16
21.43
22.16
21.74

96.3
96.3
96.3
96.3

309
375
310
431

574
574
574
574

2458810.25
2458810.25
2458810.25
2458810.25

5.21σ
3.91σ
5.81σ
3.44σ

Ncand

(1664, 1536)
5

(18, 4, 2)

(768, 1664)
(768, 1792)

6

(18, 4, 3)

(1152, 1280)

poly
PCA

252.6156
252.7973

65.2268
65.2182

(38, 4)
(37, 3)

22.06
21.4

80.7
83.1

227
319

574
574

2458810.25
2458810.25

6.03σ
3.91σ

7

(19, 2, 3)

(896, 1664)

poly
PCA

57.8788
57.8788

61.6236
61.6236

(36, 3)
(36, 3)

20.74
20.20

106.7
106.7

727
933

539
539

2458838.92
2458838.92

5.73σ
3.95σ

8

(19, 3, 2)

(1664, 1024)

poly
PCA

122.2438
122.2698

81.4212
81.4253

(36, 0)
(36, 3)

22.02
21.66

107.1
106.7

407
477

539
539

2458838.92
2458838.92

5.16σ
4.55σ

9

(19, 3, 2)

(896, 1536)

poly
PCA

105.0573
105.1514

86.9216
86.9321

(19, −2)
(19, 0)

21.77
21.62

201.7
202.8

1616
1758

539
539

2458838.92
2458838.92

7.07σ
5.66σ

10

(19, 3, 2)

(1024, 1024)

poly
PCA

98.0576
98.0063

83.7762
83.7598

(42, 3)
(42, 0)

21.89
21.48

91.5
91.8

316
384

539
539

2458838.92
2458838.92

5.74σ
5.02σ

11

(19, 3, 2)

(896, 1024)

poly
PCA

99.9219
99.9219

83.7321
83.7321

(23, 6)
(23, 6)

21.92
21.59

162.1
162.1

976
1137

539
539

2458838.92
2458838.92

5.76σ
3.34σ

12

(19, 3, 2)

(1664, 1408)

poly
PCA

132.6612
132.6612

82.2802
82.2802

(30, 6)
(30, 6)

21.85
21.65

126.0
126.0

608
667

539
539

2458838.92
2458838.92

6.06σ
4.53σ

13

(19, 3, 2)

(1408, 1664)

poly
PCA

140.7700
140.7700

85.2651
85.2651

(39, 5)
(39, 5)

21.96
21.71

98.0
98.0

350
393

540
540

2458838.92
2458838.92

5.80σ
3.14σ

14

(19, 3, 3)

(640, 1280)

poly
PCA

206.4893
206.3024

85.7287
85.7390

(47, −3)
(47, 0)

22.23
21.81

81.8
82.0

216
263

539
539

2458838.92
2458838.92

5.46σ
5.45σ

15

(19, 4, 1)

(1152, 1792)

poly
PCA

283.4931
283.4931

66.3750
66.3750

(32, 3)
(32, 3)

21.91
21.40

119.9
119.9

538
679

540
540

2458838.92
2458838.92

5.19σ
3.33σ

16

(19, 4, 2)

(1408, 896)

poly
PCA

242,2779
242,2779

73.2150
73.2150

(42, 1)
(42, 1)

22.04
21.62

91.7
91.7

295
359

539
539

2458838.92
2458838.92

6.17σ
5.22σ

17

(19, 4, 3)

(896, 1024)

poly
PCA

253.6466
253.6466

60.7441
60.7441

(45, −2)
(45, −2)

22.20
21.85

85.6
85.6

240
282

539
539

2458838.92
2458838.92

5.33σ
3.04σ

Note. We report values recovered from both subtraction methods. Coordinates are reported at the last unmasked time in the sector, and the reported distances (d) refer
to the predicted distance between the candidate object and the TESS spacecraft at the epoch of detection. For objects recovered in two separate stacks, four entries are
included in the table, with results from the second stack provided as the third and fourth rows. Signiﬁcances are reported as the deviation above zero ﬂux recovered in
our automated candidate extraction, where the standard deviation is calculated across the full best-ever frame.

the size of the pixels (21″×21″). Our true uncertainty is
higher—on the order of a few pixels—because only most but
not necessarily all of the true object path is required to match
the simpliﬁed shift-stacked path for our algorithm to return a
recovery.
Distance. The distance to each object was determined from
the shift-stack path length covered by the object over the TESS
observing baseline, where we assumed that the movement of an

object across the sky was dominated by Earth’s parallactic
motion. Thus, we inferred the distance to an object using its
extracted pixel shift together with Earth’s known orbital
velocity (see Section 4.8 for further details of this calculation).
We approximated that contributions to the pixel shift from the
object’s orbital motion were negligible.
Radius. To calculate estimated radii r, we used the scaling
relation F∝d−4 for reﬂected light, where F is the ﬂux at the
10

## PDF page 11

The Planetary Science Journal, 1:81 (18pp), 2020 December

Rice & Laughlin

ﬂux contribution of each object, dividing the peak summed ﬂux
by the total number of frames contributing to the sum. This
extrapolation leads to an overestimated magnitude for 2015
BP519 and 2007 TG422 given their recovered ﬂuxes,
suggesting that real recovered objects may be slightly brighter
than our algorithm reports.
4.4. Cross-check against Known Objects
After identifying our candidates, we checked all known
distant solar system objects to verify whether any should have
been observable in our survey. The utility of this exercise is
twofold. First, it allows us to determine whether our candidates
coincide with previously discovered objects and to verify
whether our candidates are truly “new” potential objects.
Second, it provides information regarding whether our
algorithm failed to recover any known objects that should
have been detectable.
We considered all objects in the distant_extended.
dat ﬁle downloaded from the International Astronomical
Union Minor Planet Center6 on 2020 February 8. This ﬁle
includes all known TNOs, Centaurs, and scattered-disk objects
in the Minor Planet Center catalog. We ﬁrst extracted the sky
position of each object as viewed by the TESS spacecraft
during the midpoints of Sectors 18 and 19 using the
jplhorizons module of astroquery (Ginsburg et al.
2019). Afterward, we applied the TESSCut module of
astroquery to determine whether those coordinates fell
within the TESS ﬁeld of view during Sector 18 and/or 19.
After we identiﬁed a list of objects within the ﬁeld of view,
we then determined whether any were consistent with the limits
of our shift-stack search. Our search includes objects moving at
a sky-plane projected speed consistent with that of a body on a
circular orbit between d=70–800 au. More speciﬁcally, this
means that we searched for objects whose projected speed
corresponds to a certain range of pixel shifts: for Sector 18,
4Δx47 pixels over a ∼19-day temporal baseline, and for
Sector 19, 5Δx56 pixels over a ∼23-day baseline. In
each case, we also allowed for −8Δy8 pixels of
movement in the y-direction over the full baseline. The number
of pixels traversed by an object at known orbital velocity and
distance is described in Section 4.8. We determined the total
Δx and Δy shifts expected for each object and conﬁrmed that
no known objects lie within our search parameter space;
instead, they all produce larger x-shifts corresponding to
smaller geocentric distances than are covered by our search.

Figure 6. Flux calibration used to estimate the magnitude of all recovered
signals through scaling with Sedna. The recovered ﬂuxes of 2015 BP519 and
2007 TG422 are included for reference. The elevated ﬂux per frame of these
two objects over the predicted values suggests that true objects may be slightly
brighter than our algorithm reports.

TESS CCD and d is the distance to the object from Earth. Then,
the number of counts Nc collected in a pixel is related to the
distance d and radius r of an outer solar system object using
Equation (3),
r2
.
(3 )
d4
Combining this scaling relation with Sedna’s known
properties and recovered ﬂux, we estimated the radii of all
recovered and candidate objects in our pipeline. We used the
peak ﬂux obtained for Sedna in its PCA known-path recovery
for this scaling, noting that the uncertainty in our radius
estimate is directly tied to the uncertainty in an object’s true
contributed ﬂux. Uncertainties in this contributed ﬂux are
introduced by self-subtraction and discrepancies between the
object’s recovered linear path and its true path on the sky. By
using this scaling, we implicitly adopt the geometric albedo of
Sedna, pV=0.32 (Pál et al. 2012).
Flux calibration. We scaled all extracted signals with the
ﬂux of Sedna in order to deduce the magnitude of each object.
The applied standard scaling relation is given by Equation (4),
Nc µ

F1
= 10(V2- V1) 2.5.
F2

(4 )

We assume that the visual (V ) magnitude scaling is roughly
equivalent to that of the TESS passband, which most closely
resembles the I band in the Johnson-Cousins UBVRI system.
This assumption would hold in the case of a perfectly spherical
Lambertian surface; however, deviations from sphericity and
variations in albedo across objects introduce additional
uncertainties to our scaling, and as a result, to our extracted
magnitude estimates. By scaling with Sedna, we again
implicitly assume that the albedos of candidate objects are
similar to that of Sedna (pV=0.32). For objects with a true
albedo lower than that of Sedna, this means that our predicted
sizes may be underestimated.
The results of this scaling are shown in Figure 6, with the
known magnitudes and extracted ﬂux values of 2015 BP519
and 2007 TG422 included for reference. We use the PCAsubtracted known-path recoveries to determine the per-frame

4.5. Time Constraints for Follow-up
For the distant solar system objects that we focus on in this
work, with short orbital arcs across a single TESS sector, we
are sensitive to only the distance and magnitude of recovered
objects during the time of the TESS observations. We gain
insufﬁcient information from the shift-stacks to place meaningful constraints on the orbital elements of candidates. As a
result, candidates must be followed up relatively quickly after
the TESS observing sector from which they were extracted.
The sky-plane position of an object on a circular orbit at
d=80 au, the distance of our most nearby candidate, would
change by up to 30¢ from orbital motion over the span of one
year. The most distant candidate at d=200 au would shift in
6

11

https://www.minorplanetcenter.net/data

## PDF page 12

The Planetary Science Journal, 1:81 (18pp), 2020 December

Rice & Laughlin

position by up to 8′. The primary direction of motion can be
approximated using the assumption that these objects are on
prograde orbits; however, without more detailed orbital
information, the candidates would be rapidly lost in the
absence of follow-up observations. It may be possible to
connect orbital arcs from the current TESS observations with
data from the upcoming TESS extended mission, which would
allow for a more reﬁned orbit and an extended time available
for follow-up observations.

described by
⎛
( y - y0 )2 ⎞
(x - x 0 ) 2
⎟⎟
-⎜⎜
+
2
s
2
2s 2y ⎠ .
g (x , y) = Ae ⎝ x

(5 )

We select σ, which determines the width of the Gaussian, to
match the PSF of TESS, where 50% of the light from a point
source falls within 1 pix2. We use a symmetric PSF for which
σ=σx=σy. The amplitude of the Gaussian injection, A, is
scaled to match the ﬂux peak expected for an object of a given
magnitude based on the extrapolation in Figure 6, multiplied by
a factor of 3.5 to account for the fact that the peak recovered
ﬂux is shared by roughly 3.5 neighboring pixels. We veriﬁed
that this scaling provides correctly calibrated injections by
reproducing roughly the expected peak ﬂuxes of the three
TNOs described in Section 4.2.
In our injection tests, we added these signals into the data
frames prior to all data preprocessing, then ran our full pipeline
with the injected objects included. Afterward, we applied the
same automated source extraction algorithm that we had used
in our images with no injections for a direct comparison
showing whether these sources, if present in each frame, would
have been detected.

4.6. Expected Yield
In total, there are three known distant TNOs—Sedna, Eris,
and Gonggong—with 70 aud100 au and V  22 au.
When we assume that these objects are evenly distributed
across all TESS sectors, and that any objects in this parameter
space lying outside of the Galactic plane would have already
been detected, we expect that there is a roughly 33% chance
that one of our candidates in that range is real. This
approximation comes from the prior that we have searched 2
of 8 sectors crossing through the Galactic plane at relatively
low inclinations, while roughly 18 sectors lie outside of the
Galactic plane.
An exact false-positive rate is difﬁcult to estimate with this
method because our candidate list comprises signals that are
not only outliers in ﬂux, but that also appear as point sources in
the results from both baseline-subtraction methods. While our
automated candidate extraction rapidly selects local maxima, it
does not distinguish between point sources and more extended
ﬂux maxima corresponding to systematics. This ﬁnal step is
conducted through a visual assessment in which the vast
majority of ﬂux maxima are dismissed as likely systematics.
Many if not most of the high signal signiﬁcances reported in
Table 2 are likely the result of unmodeled systematic errors.
Most best-ever frames have several sources detected at 5σ
signiﬁcance due to systematic noise. This is because our
signiﬁcance is deﬁned as the deviation above zero attained for a
given shift-stack, rather than the deviation above all sources
across all possible shift-stacks. In this way, we avoid discarding
candidates due to the presence of a strong systematic signal
elsewhere in the frame. Despite the large number of ﬂux
maxima that are initially recovered, only a small number of
these sources pass our visual examination test.
Even with this ﬁnal vetting step, we anticipate a high falsepositive rate due to the expected rarity of true objects in this
parameter space. For the relatively small sample of objects
presented in this work, we propose that the best method to
verify the false-positive rate would be to follow up the
candidates directly with observations.
Future work will extend this search to a more optimized allsky survey that incorporates neural networks to rapidly and
accurately identify true signals (M. Rice et al. 2020, in
preparation). By using these neural networks to fully automate
the candidate identiﬁcation process, it will be possible to more
rigorously constrain the expected false-positive rate for largerscale surveys.

4.7.1. Injection Completeness Tests

To quantify our recovery rates, we injected grids of 24
identical signals into one 256×256 pixel cutout frame from
each TESS camera. Signals may be more or less recoverable in
different regions of a given best-ever frame due to spatially
nonuniform systematics. As a result, we injected many signals
into each frame and used the fraction of recovered sources in
each frame as an indicator of our recovery rates.
We injected the signal grids into the cutout region with
origin (1024, 1024) toward the center of CCD 1 from each
camera. Because the on-sky stellar density varies with
proximity to the Galactic plane, we report results for each
camera separately.
We varied the magnitudes and path lengths of our injected
signals, then determined whether each was recovered by our
automated candidate-extraction algorithm in the corresponding
best-ever frames. For simplicity, all injections in this section
move only in the x-direction, with zero y-shift. We conducted
these injection tests across the parameter space of signals
explored in this work, testing both the polynomial and PCA
recovery methods for comparison. Results from both baselinesubtraction methods are provided in Figure 7. To better
understand our survey’s sensitivity to Planet Nine, we also
conducted injection tests using a ﬁner grid of path lengths
spanning the Planet Nine parameter space, with results in
Figure 8.
In a small number of cases, a local maximum had already
existed at the location of the injection. In these ambiguous
cases, our algorithm accepts the signal as a recovery; this
occurs at most once or twice in a given camera and therefore
cannot artiﬁcially inﬂate our fractional recovery by over 10%.
Similarly, lower magnitudes and higher x-shifts do not
unilaterally lead to higher recovery fractions because at certain
magnitude ranges, the injected signals blend with systematics
in the frame and shift the locations of recovered local maxima.
Figure 7 demonstrates that we reliably recover objects with
V<21 and x-shift > 30 pixels (d150 au). At shorter path
lengths (larger distances) and dimmer ﬂuxes, injected signals
are recovered with decreasing consistency. The Galactic plane

4.7. Injection Recovery
We also developed an injection recovery algorithm to study
the recoverability of objects with varying magnitudes and path
lengths across frames with differing systematics. Each injection
consists of a 13×13 pixel two-dimensional Gaussian,
12

## PDF page 13

THE PLANETARY SCIENCE JOURNAL, 1:81 (18pp), 2020 December
Rice & Laughlin
Sector 18, Cam 4, CCD 1
Sector 19, Cam 4, CCD 1
8.0
1.0
1.0
50
45
0.8
40
0.6<br>8.0<br>9.0<br>9.0<br>9.0<br>9.0<br>9.0<br>9.0<br>9.0<br>9.0<br>9.0<br>9
shift (pixels)
35
0.6
30
25
0.4
20
×
×
15
0.2
0.2
10
0.8
5
Sector 18, Cam 3, CCD 1
Sector 19, Cam 3, CCD 1
8.0
1.0
50
45
0.8
40
0.0<br>8.0<br>9.0<br>9.0<br>9.0<br>9.0
shift (pixels)
35
0.6
30
25
0.<br>9.<br>Fraction of sources recovered
0.4
0.6
20
×
×
15
0.2
0.2
10
5
Sector 19, Cam 2, CCD 1
Sector 18, Cam 2, CCD 1
8.0
1.0
50
45
0.8
40
0.6 (//qax)
(pixels)
35
0.6
30
× shift (0.4
25
x shift
0.4
20
15
0.2
0.2
10
5
Sector 18, Cam 1, CCD 1
Sector 19, Cam 1, CCD 1
0.8
1.0
50
- 0.2
45
0.8
40
0.6<br>× shift (//day)
shift (pixels)
35
0.6
30
25
0.4
20
×
15
0.2
0.2
10
5
0.0
18
19
20
22
19
22
21
18
20
21
17
17
Magnitude
Magnitude
Figure 7. Injection recovery completeness as a function of path length and magnitude for the parameter space explored by our blind search. At each grid point, the left
half of the diamond provides the recovery fraction using the polynomial baseline subtraction, while the right half provides the recovery fraction using the PCA
baseline subtraction. Each pixel shift directly corresponds to an angular movement provided as an alternative y-axis on the right. For reference, 0'.1 day<sup>-1</sup> corresponds
to an object at <math>d = 550</math> au, and 1' day<sup>-1</sup> corresponds to <math>d = 50</math> au. This angular movement is primarily due to the Earth's parallactic motion, rather than the objects'
movement within their own orbits.
13

## PDF page 14

The Planetary Science Journal, 1:81 (18pp), 2020 December
Rice & Laughlin
Sector 18, Cam 4, CCD 1
Sector 19, Cam 4, CCD 1
1.0
15
0.225
14
0.25
0.200
13
x shift (pixels)
12
0.175 (kg/)<br>- 0.150 <u>岩</u>
11
0.20
10
9
0.125 🕏
8
0.15
7
0.100
6
0.10
0.8
5
0.075
Sector 18, Cam 3, CCD 1
Sector 19, Cam 3, CCD 1
15
0.225
14
0.25
0.200
13
x shift (pixels)
12
0.175 (kg/)<br>0.150 <u>共</u>
11
0.20
10
9
0.125
o.<br>9.<br>Fraction of sources recovered
- 0.6
8
0.15
7
0.100
6
0.10
5
0.075
Sector 18, Cam 2, CCD 1
Sector 19, Cam 2, CCD 1
0.30
15
0.225
14
13
0.200
0.25
(pixels)
12
0.175 ep
11
0.20
10
· 0.150 ±ius ×
x shift
9
8
0.15
7
0.100
6
0.10
5
0.075
Sector 18, Cam 1, CCD 1
Sector 19, Cam 1, CCD 1
0.30
15
- 0.2
0.225
14
0.200
13
0.25
x shift (pixels)
12
0.175 0.150 x shift (//day)
11
0.20
10
9
8
0.15
7
0.100
6
0.10
5
0.075
0.0
19
20
21
22
19
21
22
18
18
20
17
17
Magnitude
Magnitude
Figure 8. Injection recovery completeness as a function of path length and magnitude for Planet Nine-like orbits. At each grid point, the left half of the diamond
provides the recovery fraction using the polynomial baseline subtraction, while the right half provides the recovery fraction using the PCA baseline subtraction. The
PCA method is substantially more sensitive to distant, slow-moving objects.
14

## PDF page 15

The Planetary Science Journal, 1:81 (18pp), 2020 December

Rice & Laughlin

crosses through Camera 1 of Sector 19 and Camera 2 of Sector
18, contributing to a reduced fraction of recoveries in those
regions.
The more ﬁnely gridded Figure 8 shows that while our shiftstacking search grid covers much of the parameter space
spanned by plausible Planet Nine orbits, the survey presented
here cannot rule out the majority of Planet Nine parameter
space. This is in large part because we require that any accepted
candidates are recovered by both baseline-subtraction methods.
Figure 8 demonstrates that the PCA baseline-subtraction
method consistently produces more reliable recoveries for
objects with d>190 au—corresponding to Δx15 pixels in
Sector 18, or Δx19 pixels in Sector 19—and that it is
capable of reliably recovering distant (d800 au) objects
down to V∼20 with a single sector of data alone.
Distant objects remain in the same pixel for a large fraction
of the full time series such that they easily blend into the
baseline ﬂux. By including only surrounding pixels well
outside the central pixel’s PSF in the PCA subtraction, we
circumvent the polynomial baseline subtraction’s tendency to
shift the full baseline ﬁt slightly upward in the presence of a
very slow-moving object. The PCA method shows great
promise to narrow down the parameter space for even objects
out to ∼800 au (Δx∼5 pixels) in future optimizations of this
technique.

demonstrates how a set of orbital elements can be translated
into x- and y-TESS pixel shifts by determining the angular skyplane path associated with the orbit. Our translation into pixel
shifts is TESS-speciﬁc; however, we note that Bernstein &
Khushalani (2000) also outlined a general framework to
approximate orbital properties in the short-arc limit, and we
refer the interested reader to this study for details.
We use standard coordinate transformations to translate the
orbital elements into Cartesian space. We complete two
transformations: ﬁrst, a transformation into the heliocentric
ecliptic reference frame, and then into a barycentric frame that
aligns with the TESS FFIs to facilitate interpretation. The ﬁrst
of these transformations is given by Equation (6), where we
deviate from the standard labels for each direction in order to
maintain consistency with the 2D xy directions that we use to
describe locations in the TESS FFIs. Throughout this section,
we use the capitalized XYZ notation to describe Cartesian
distances, while we continue to refer to TESS pixel shifts using
the lower-case xy notation.
⎛ cos W cos (w + f ) - sin W sin (w + f ) cos i ⎞
⎛ Zh ⎞
⎜ X ⎟ = r ⎜sin W cos (w + f ) + cos W sin (w + f ) cos i ⎟.
⎜⎜
⎟⎟
⎜ h⎟
⎝Yh ⎠
⎝sin (w + f ) sin i
⎠

(6 )

In this heliocentric ecliptic reference frame, Zh is deﬁned to
be perpendicular to the ecliptic plane, while Xh points in the
direction of the vernal equinox, and Yh is mutually perpendicular. We then switch to a custom geocentric frame with
Equation (7) using a translational transformation to Earth’s
location, as well as one ﬁnal rotational transformation about the
Yh-axis using the angle f between the vernal equinox and the
Sun–Earth vector at the central time of a sector.

4.7.2. Uncertainty Characterization

We also characterized our uncertainties in the properties of
recovered objects using the gridded injection tests. At each
magnitude and x-shift, we calculated the mean offset of all 24
gridded injections relative to the known values. Then, we
determined the standard deviation across the full parameter
space displayed in Figure 7.
We found that the magnitude uncertainties retrieved with the
polynomial and PCA baseline-subtraction methods were
sV = 0.7 and sV = 1.1, respectively. The path length uncertainties were characterized by σΔx=13 pixels and σΔy=2
pixels for the polynomial subtraction, and sDx = 8 pixels and
sDy = 1 pixels for the PCA subtraction. These large path length
uncertainties, particularly in the x-direction of motion, preclude
meaningful recoveries of orbital information from our candidates, and they propagate to correspondingly large fractional
uncertainties of up to ∼70% in our estimated candidate
distances and radii. The PCA subtraction recovers notably
more accurate candidate properties than the polynomial method
due to its lack of self-subtraction.

⎛ Z ⎞ ⎛ Zh cos f - Xh sin f ⎞ ⎛ dES cos f ⎞
⎜ X ⎟ = ⎜ Zh sin f + Xh cos f ⎟ + ⎜ dES sin f ⎟.
⎜ ⎟ ⎜
⎟ ⎜
⎟
⎝Y ⎠ ⎝Yh
⎠
⎠ ⎝0

(7 )

Here, dES is the length of the Sun–Earth vector. While this
coordinate system is centered on the Earth rather than the TESS
spacecraft itself, the difference between the two is negligible
for our purposes. In this ﬁnal coordinate frame, Z points in the
radial direction perpendicular to the TESS FFI frames. The X
and Y directions are aligned with the TESS CCDs, where X is
parallel to the ecliptic plane in the projected frames (consistent
with our notation for the x-pixel shift direction), while Y is
perpendicular to the ecliptic plane (in the y-shift direction).
Using these steps, we can obtain the Cartesian distances
traveled by each object in 3D space along a speciﬁc orbital arc.
Then, we can translate those distances into a projected skyplane track as observed from Earth. For a known orbit, this tells
us exactly where an object is in the TESS frame at each time.
The y-component of a TNO’s track across the detector
should include no contribution from Earth’s parallax because
the TESS frames are aligned with the ecliptic plane (by
deﬁnition, the plane of Earth’s orbit). Thus, any observed yshift of a TNO in the TESS CCDs is due to orbital motion.
Large y-shifts must correspond to objects on orbits with high
inclination and with locations on their orbits that bring them
relatively close to Earth—either through a high-eccentricity
orbit where the detected object is near periastron, or through a
small semimajor axis.
The projected angular movement of an object in the ydirection across the TESS CCDs is provided by qY , which is

4.8. Interpretation of Orbits
After we extracted candidates from our best-ever frames, we
considered the orbital constraints that can be placed on these
objects. In our current framework, these constraints are limited
by a few factors—to keep computation times manageable, our
shift-stacking algorithm does not consider subpixel shifts, and
we assume a straight-line path for the distant solar system
objects of interest. For such distant objects, a simpliﬁed orbital
arc spanning just a few weeks at best does not yield meaningful
constraints on the true orbits of the TNOs.
Nevertheless, we can set up the formalism to understand
what types of projected tracks correspond to plausible orbits
and which instead correspond to either physically impossible or
highly implausible tracks. The formalism described here
15

## PDF page 16

The Planetary Science Journal, 1:81 (18pp), 2020 December

Rice & Laughlin

yield estimates in Payne et al. (2019) may be optimistic
because they are based upon these three objects that are located
in particularly “clean” regions of the sky. However, our
algorithm recovers both Sedna and 2015 BP519 at signiﬁcantly
higher S/N than the recoveries presented in Holman et al.
(2019), suggesting that the magnitude limits in these “clean”
regions may be even lower than previously estimated. An allsky shift-stacking search using the TESS FFIs should have
varying sensitivity as a function of proximity to the Galactic
plane.
We stress that even within Sectors 18 and 19, our search is not
exhaustive. As demonstrated by our detection recovery grids in
Section 4.7, the two baseline-subtraction methods applied
throughout this work are not equally sensitive to distant TNOs.
We ultimately ﬁnd that the PCA baseline-subtraction method,
because of its robustness against self-subtraction, is more capable
of narrowing down the Planet Nine parameter space and
discovering new distant TNOs than the polynomial baselinesubtraction method. While we required in this work that our
candidates were recovered by both methods, this may not be
necessary in future work. Extensions of this project may instead
consider using only one baseline-subtraction method, incorporating
data from the ongoing TESS extended mission that is in progress
at the time of publication for an additional check.
Hardware limitations also place some minor limits on the
completeness of our search. A gap is left between each TESS
camera, and the four CCDs in each camera are separated by 2
mm each. As described in Section 4.3, some frames in CCD 3
of Camera 3 also show substantial systematic effects due to
saturation from the bright star Polaris, dramatically reducing
our sensitivity in the small subset of our frames containing that
column. However, while these regions of negligible sensitivity
exist within our search, the likelihood is slim that a rare object
within our magnitude limit falls within these regions.

described by
DY
.
(8 )
Z
Here, Z is the mean line-of-sight distance between the start and
end of the orbital arc. This radial distance should be much smaller
than the radial movement ΔZ of the object across the TESS singlesector time baseline (Z  DZ; Dt = t2 - t1 ~ 27 days for one
sector). The movement of the object over Δt in the Y-direction,
deﬁned as perpendicular to the ecliptic plane, is given by ΔY.
We assume that DY  Z such that tan qY ~ sin qY ~ qY . The
resulting θY from Equation (8) provides the object’s vertical
projected movement in units of radians.
Given that the TESS pixels span 21″×21″, we directly
convert these angular sky movements into projected pixel shifts
on the TESS detector using Equation (9),
qY =

206265
1 pix
´
.
(9 )
1 rad
21
The projected horizontal angular movement of an object
across the detector, θX, can also be extracted from the object’s
known orbit. In this direction, parallax contributes directly to
the path length spanned by an object. Earth moves in its orbit at
v⊕=29.78 km s−1, and its velocity in the ecliptic plane
relative to that of a candidate object vc contributes to the
candidate’s θX path length. For simplicity, we approximate that
the velocity vectors of Earth and the observed object are
roughly parallel at the time of observation, meaning that the net
horizontal angular shift θX from both parallax and orbital
motion is
N=q ´

DX + (vÅ - vc) Dt
(10)
.
Z
Then, we can again apply Equation (9) to convert this
angular shift into a pixel shift in the TESS frames, providing
the x-pixel shift for a given orbital arc.
This translation between orbital elements and pixel shifts
will be useful to forward-model orbit bundles consistent with a
given orbital track. While we do not have strong enough
constraints on the outer solar system objects in this study to
warrant such an analysis, this type of forward-modeling will be
applicable to extensions of this survey tracking shorter-period
orbits, where a larger fraction of the orbit is spanned by the
TESS observations. In the shorter-period regime, shift-stacking
may serve as a useful tool to reﬁne the orbits of known objects.
qX =

5.2. Future Directions
The analysis presented here focuses on only two TESS sectors
—a small fraction of the vast sky coverage of the full TESS data
set. This work can be naturally extended to a larger-scale survey by
incorporating convolutional neural networks (CNNs) into the
existing pipeline to streamline the process of extracting promising
candidates from the preprocessed best-ever images. These CNNs
can be trained on injected Gaussian signals corresponding to dim
objects at a known magnitude and distance, which will
simultaneously provide a rigorous test of our algorithm’s
performance in various regions of the sky. Automating the
candidate vetting process allows for a similar search on a much
larger scale, incorporating the full TESS FFI data set to survey
almost the entire sky. Future work will explore this in greater detail
(M. Rice et al. 2020, in preparation).
Beyond its originally planned 2 yr survey, TESS has been
approved for an extended mission that will again survey nearly
the full sky, but with a 10-minute cadence rather than a 30minute cadence. When combined with the original survey, the
longer temporal baseline provided by the extended mission can
be leveraged to more efﬁciently search for slow-moving objects
in the very distant solar system. While enabling detections with
higher S/N and accordingly lower magnitude limits for all
TNOs, these additional data will be especially useful in
searches for objects as distant as the predicted Planet Nine.
Objects located hundreds of au from the Earth are
particularly prone to self-subtraction because they remain in

5. Discussion
5.1. Expected Yield of an All-sky Survey
There is a marked difference between the systematics present
in, for example, Camera 1 of Sector 19—located directly along
the Galactic plane—and Camera 4 of Sector 19, at the northern
ecliptic pole with 30°separation from the Galactic plane. As
expected, we ﬁnd that our algorithm returns a much cleaner
baseline subtraction for frames far from the Galactic plane than
those pointed toward the plane and neighboring regions. This is
due to stellar crowding in the vicinity of the Galactic plane,
which has stymied previous optical searches in this region.
Roughly 30% of all TESS frames lie either directly along or
adjacent to the Galactic plane.
The three objects presented in Holman et al. (2019)—Sedna,
2015 BP519, and 2015 BM518—each also have 30°
separation from the Galactic plane. This suggests that the
16

## PDF page 17

The Planetary Science Journal, 1:81 (18pp), 2020 December

Rice & Laughlin

an individual pixel for a large fraction of the full time series and
therefore easily blend into the baseline ﬂux. The longer
temporal baseline afforded by the TESS extended mission will
help to push the detection limits of very distant TNOs by
increasing their total path lengths in the TESS data set.
Furthermore, the two independent sets of observations may be
analyzed separately, and the combined results can be used to
reject false-positive signals. This would make it possible to use
only the PCA baseline-subtraction method, which is sensitive
to a wider range of objects than the polynomial method,
throughout the analysis rather than requiring two separate
methods.

Each of our pipeline components has been designed with
ﬂexibility and interchangeability in mind, meaning that our
algorithm can be adapted for application to different data sets
with relative ease. The Kepler data set (Borucki et al. 2010)
may be a particularly powerful probe of ISO occurrence rates
given its extended temporal baseline and its pointing toward
the Galactic apex—the direction from which interstellar objects
are most likely to approach the solar system. Although the
initial treatment of systematics would differ for the Kepler data
set, the remainder of our pipeline could be easily applied to this
new set of images given an adjusted Kepler-speciﬁc baselinesubtraction module.
Beyond a statistical study of ISOs, a shift-stacking survey
with TESS FFIs may also be capable of ﬁnding individual ISOs
for further follow-up. While TESS data are not publicly
released until months after observing, it may be possible to
discover individual objects that have been observed by TESS
on their way toward perihelion. Because individual ISOs are
typically observable only for a short span of time, this survey
would require a rapid turnaround time for follow-up observations after candidates have been identiﬁed. This may be
possible with a fully automated pipeline that incorporates CNNs.

5.3. Additional Applications
5.3.1. Small Bodies Interior to 70 au

While this work focuses speciﬁcally on the distant solar
system, the same algorithm can also be applied to study solar
system objects interior to 70 au. Payne et al. (2019) identiﬁed
Centaurs, as well as high-inclination Kuiper Belt objects
(including those interior to 70 au) as some of the most
promising objects to search for with TESS shift-stacking. Other
high-inclination objects interior to the Kuiper Belt would be
possible to study as well; however, for more nearby objects,
orbital motion comprises a larger component of the total skyplane motion of the targets. This means that the approximation
that Earth’s parallax dominates the motion of the objects no
longer holds. As a result, surveys looking for objects interior to
our current search limit will require additional planning to
search along speciﬁed orbits, rather than along straight paths
across the detector.
Examining the full range of possible nonlinear orbits is more
computationally expensive than a linear path search. Nevertheless, the problem is still tractable. Burkhart et al. (2016)
found that using the methods outlined in Parker & Kavelaars
(2010), only ∼35 total paths were required to conduct an
exhaustive search for satellites of Haumea lying 10,000–
350,000 km from the primary. This is because only sufﬁciently
distinct sky tracks need to be searched in order to recover
sources along all possible orbits within a set error tolerance.
Beyond this threshold, similar tracks with substantial overlap
provide diminishing returns.

5.3.3. Directly Imaged Planets

Males et al. (2013) have demonstrated that orbital motion
will be signiﬁcant over the integration times needed to directly
image habitable-zone planets in extrasolar systems, suggesting
that “deorbiting” prospective planets over many trial orbits,
while leading to an increase in false alarms, will also be
necessary for survey completeness. By shift-stacking along
theoretical orbits, it is possible to recover an object’s signal at
its nominal value without leakage from orbital motion. Thus,
particularly in the era of large telescopes, shift-stacking may
also provide an important tool to fully utilize the information
content of direct-imaging surveys.
6. Conclusions
We have developed a novel pipeline that is custom-designed
to search for outer solar system objects by shift-stacking FFIs
from the TESS spacecraft. In this paper, we highlighted the
performance of this pipeline by recovering three known TNOs
down to V∼ 22. We then applied the pipeline to two sectors of
TESS data—Sectors 18 and 19—located along the northern
Galactic plane in a targeted search for Planet Nine and other
extreme TNOs. From this search, we extracted a list of
promising candidates that can be easily checked with optical
follow-up observations using meter-class telescopes.
This work serves as a proof-of-concept that develops the
foundation for larger-scale applications of a similar technique.
The existing framework applied in this work can reliably
blindly recover the signals of distant solar system bodies in the
Galactic plane with V<21 and current distances d150 au.
These limits are currently set by the methodology applied—that
is, the requirement that candidates are recovered using two
separate methods, one of which is less sensitive than the other
—rather than the data set itself, indicating that the physical
boundaries of our detection limits have not yet been met. The
sensitivity of our survey also improves with distance from the
Galactic plane. Future optimizations of this framework,
including the incorporation of neural networks and of

5.3.2. Interstellar Objects

Given that the TESS ﬁeld of view probes the highinclination solar system, shift-stacking with TESS FFIs may
be a powerful tool to search for interstellar objects (ISOs) and
place limits on their occurrence rate. The two ISOs conﬁrmed
so far—1I/’Oumuamua and 2I/Borisov—peaked in ﬂux at
V∼20 and V∼15, respectively, both comfortably within our
magnitude limits for a single-sector shift-stack search (Meech
et al. 2017; Guzik et al. 2020). When the TESS continuous
viewing zones at the ecliptic poles are used, these magnitude
limits could be pushed even lower. With 13 sectors of data
included in a single analysis, our magnitude limit would be
extended to V∼24–25 for an object remaining in the ﬁeld for
the full duration of these observations. The discovery of both
1I/’Oumuamua and 2I/Borisov in relatively rapid succession
suggests an abundance of ISOs passing through the solar
neighborhood (Rice & Laughlin 2019b), and a deep study with
TESS could place stringent constraints on the occurrence rate
and size distribution of these rare objects.
17

## PDF page 18

The Planetary Science Journal, 1:81 (18pp), 2020 December

Rice & Laughlin

additional data from the TESS extended mission, will further
push the boundaries of these detection limits and the range of
solar system bodies that can be discovered and studied
with TESS.

Bernstein, G., & Khushalani, B. 2000, AJ, 120, 3323
Bernstein, G. M., Trilling, D. E., Allen, R., et al. 2004, AJ, 128, 1364
Borucki, W. J., Koch, D., Basri, G., et al. 2010, Sci, 327, 977
Brown, M. E., Trujillo, C., & Rabinowitz, D. 2004, ApJ, 617, 645
Burkhart, L. D., Ragozzine, D., & Brown, M. E. 2016, AJ, 151, 162
Dark Energy Survey Collaboration 2005, IJMPA, 20, 3121
Ducati, J. 2002, yCat, 2237, 0
Fienga, A., Laskar, J., Manche, H., & Gastineau, M. 2016, A&A, 587, L8
Ginsburg, A., Sipőcz, B. M., Brasseur, C., et al. 2019, AJ, 157, 98
Gladman, B., Kavelaars, J., Nicholson, P. D., Loredo, T. J., & Burns, J. A.
1998, AJ, 116, 2042
Gladman, B., Kavelaars, J., Petit, J.-M., et al. 2001, AJ, 122, 1051
Guzik, P., Drahus, M., Rusek, K., et al. 2020, NatAs, 4, 53
Harris, C. R., Millman, K. J., van der Walt, S. J., et al. 2020, Natur, 585, 357
Holman, M. J., Kavelaars, J., Grav, T., et al. 2004, Natur, 430, 865
Holman, M. J., & Payne, M. J. 2016a, AJ, 152, 94
Holman, M. J., & Payne, M. J. 2016b, AJ, 152, 80
Holman, M. J., Payne, M. J., & Pál, A. 2019, RNAAS, 3, 160
Hunter, J. D. 2007, CSE, 9, 90
Kaiser, N., Aussel, H., Burke, B. E., et al. 2002, Proc. SPIE, 4836, 154
Kavelaars, J., Holman, M., Grav, T., et al. 2004, Icar, 169, 474
Kuchner, M. J., Faherty, J. K., Schneider, A. C., et al. 2017, ApJL, 841, L19
Lightkurve Collaboration, Cardoso, J. V. d. M., Hedges, C., et al. 2018,
Lightkurve: Kepler and TESS time series analysis in Python, Astrophysics
Source Code Library, ascl:1812.013
Luhman, K. 2013, ApJL, 767, L1
Males, J. R., Skemer, A. J., & Close, L. M. 2013, ApJ, 771, 10
Malhotra, R., Volk, K., & Wang, X. 2016, ApJL, 824, L22
McNeill, A., Mommert, M., Trilling, D., Llama, J., & Skiff, B. 2019, ApJS,
245, 29
Meech, K. J., Weryk, R., Micheli, M., et al. 2017, Natur, 552, 378
Meisner, A., Bromley, B., Kenyon, S., & Anderson, T. 2018, AJ, 155, 166
Oliphant, T. E. 2006, A Guide to NumPy, Vol. 1 (USA: Trelgol Publishing)
Pál, A., Kiss, C., Müller, T. G., et al. 2012, A&A, 541, L6
Pál, A., Molnár, L., & Kiss, C. 2018, PASP, 130, 114503
Pál, A., Szakáts, R., Kiss, C., et al. 2020, ApJS, 247, 26
Parker, A. H., & Kavelaars, J. 2010, PASP, 122, 549
Payne, M. J., Holman, M. J., & Pál, A. 2019, RNAAS, 3, 172
Price-Whelan, A. M., Sipőcz, B. M., Günther, H. M., et al. 2018, AJ, 156, 123
Rhodes, B. C. 2011, PyEphem: Astronomical Ephemeris for Python,
Astrophysics Source Code Library, ascl:1112.014
Rice, M., & Laughlin, G. 2019a, AJ, 158, 19
Rice, M., & Laughlin, G. 2019b, ApJL, 884, L22
Ricker, G. R., Winn, J. N., Vanderspek, R., et al. 2015, JATIS, 1, 014003
Stansberry, J., Grundy, W., Brown, M., et al. 2008, in The Solar System
Beyond Neptue, ed. M. A. Barucci et al. (Tucson, AZ: Univ. Arizona
Press), 161
Trujillo, C. A., & Sheppard, S. S. 2014, Natur, 507, 471
Virtanen, P., Gommers, R., Oliphant, T. E., et al. 2020, Nature Methods,
17, 261
Walt, S. v. d., Colbert, S. C., & Varoquaux, G. 2011, CSE, 13, 22
Wright, E. L., Eisenhardt, P. R., Mainzer, A. K., et al. 2010, AJ, 140, 1868

We thank Matt Payne and Darin Ragozzine for discussions
that have helped to reﬁne the ideas explored in this work. We
also thank the anonymous referees for thoughtful comments
and suggestions that substantially improved this manuscript. M.
R. is supported by the National Science Foundation Graduate
Research Fellowship Program under grant No. DGE-1752134.
This material is based upon work supported by the National
Aeronautics and Space Administration through the NASA
Astrobiology Institute under Cooperative Agreement Notice
NNH13ZDA017C issued through the Science Mission Directorate. We acknowledge support from the NASA Astrobiology
Institute through a cooperative agreement between NASA
Ames Research Center and Yale University. This research has
made use of data and/or services provided by the International
Astronomical Union’s Minor Planet Center. We thank the Yale
Center for Research Computing for use of the research
computing infrastructure. This project was developed in part
at the Expanding the Science of TESS meeting, which took
place in 2020 February at the University of Sydney.
Software:numpy (Oliphant 2006; Walt 2011; Harris et al.
2020), matplotlib (Hunter 2007), lightkurve (Lightkurve Collaboration et al. 2018), astroquery (Ginsburg
et al. 2019), PyEphem (Rhodes 2011), astropy (Astropy
Collaboration et al 2013; Price-Whelan et al. 2018), scipy
(Virtanen et al. 2020).
ORCID iDs
Malena Rice https://orcid.org/0000-0002-7670-670X
Gregory Laughlin https://orcid.org/0000-0002-3253-2621
References
Astropy Collaboration, Robitaille, T. P., Tollerud, E. J., et al. 2013, A&A,
558, A33
Batygin, K., & Brown, M. E. 2016, AJ, 151, 22
Batygin, K., Adams, F. C., Brown, M. E., & Becker, J. C. 2019, PhR, 805, 1
Becker, J., Khain, T., Hamilton, S., et al. 2018, AJ, 156, 81
Bernardinelli, P. H., Bernstein, G. M., Sako, M., et al. 2020, ApJS, 247, 32

18
