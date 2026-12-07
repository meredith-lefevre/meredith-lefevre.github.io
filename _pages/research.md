---
permalink: /research/
title: "Research"
author_profile: true
---

{% include toc toc_levels="2" %}
{% include base_path %}

<div style="height:140px;"></div>


## Red Supergiants in M31: Investigating Binary Candidates in Cluster and Field Environments

As part of the [CIERA REU Program](https://sites.northwestern.edu/cierareu/2026-student-cohort/) at Northwestern University, I studied red supergiants (RSGs) in the Andromeda Galaxy (M31) using data from the Panchromatic Hubble Andromeda Treasury (PHAT) survey and the Andromeda Project cluster catalog. Under the mentorship of [Dr. L. Clifton Johnson](https://sites.northwestern.edu/lcjohnson/), I developed age-dependent selection criteria to identify RSG candidates, examined their cluster environments, and searched for possible binary companions using ultraviolet excess. This work explores how stellar environments influence massive-star evolution.

<p>
    <strong>Research Materials:</strong>
    <a href="{{ base_path }}/files/CIERAREUPoster_LeFevre.pdf" target="_blank">View Poster</a>
    &nbsp;&nbsp;|&nbsp;&nbsp;
    <a href="{{ base_path }}/files/CIERA_REU_Research_Summary_Draft.pdf" target="_blank">View Research Notes</a>
</p>

<h4 style="font-size:1.2em; margin-bottom:10px;">Introduction</h4>

Massive stars influence galaxy evolution through radiation, stellar winds, and supernovae. Red supergiants (RSGs), an evolved stage of massive-star evolution, provide insight into stellar evolution, mass loss, and Type II supernova progenitors. Binary interactions can further influence their evolution and observable properties. Using PHAT photometry and the Andromeda Project cluster catalog, I identified helium-burning (HeB) stars and RSGs in M31 clusters. I compared cluster and field RSG populations, examined their relationship with cluster properties, and searched for possible binary companions through ultraviolet (UV) excess.

<h4 style="font-size:1.2em; margin-bottom:10px;">Cluster HeB Star Selection</h4>

I identified cluster members by matching PHAT stars to cluster apertures in the Andromeda Project catalog. Photometric quality cuts were applied to the optical bands while preserving completeness in crowded cluster environments. HeB candidates were selected using their position in the optical color-magnitude diagram (F475W−F814W vs. F814W) relative to age-matched Padova isochrones. Selection boundaries identified stars brighter than the main-sequence turn-off (MSTO) while separating them from the red giant branch (RGB). Age restrictions helped reduce contamination from older stellar populations.

<figure style="margin:0;">
    <img src="{{ base_path }}/images/CIERA_CMDs.png"
         alt="Optical CMD of AP Clusters showing the HeB selection region and age-matched Padova isochrones."
         style="width:100%; height:auto; border-radius:0; display:block; margin:auto;">

    <figcaption style="font-size:0.75em; color:#666; text-align:center; margin:5px auto 0; width:85%;">
        Optical CMD of AP Cluster 980 showing the HeB selection region (pink), luminosity cut (purple), color cut (red), and age-matched Padova isochrones.
    </figcaption>
</figure>

<h4 style="font-size:1.2em; margin-bottom:10px;">Results</h4>
<h4 style="font-size:1em; margin-bottom:10px;">Cluster RSG Sample</h4>

I identified 424 HeB stars across 237 clusters, including 252 RSGs and 170 BSGs. The populations were separated using F110W−F160W color, with RSGs defined by F110W−F160W ≥ 0.78. Some contamination from yellow supergiants may remain. RSG-hosting clusters span log(age/yr) = 6.60–8.00, with approximately 58% of RSGs in the oldest age bin (7.75–8.00). I also calculated RSG production efficiency as a function of cluster mass.

<div style="display:grid; grid-template-columns:repeat(3,1fr); gap:10px;">
<figure style="margin:0;">
    <img src="{{ base_path }}/images/CIERA_DereddenedOPTCMD.png"
         alt="Dereddened optical CMD of cluster-selected HeB stars."
         style="width:90%; height:auto; border-radius:0; display:block; margin:auto;">
    <figcaption style="font-size:0.75em; color:#666; text-align:center; margin:5px auto 0; width:85%;">
        Dereddened optical CMD showing RSGs in red and BSGs in blue, with Padova isochrones for reference.
    </figcaption>
</figure>
<figure style="margin:0;">
    <img src="{{ base_path }}/images/CIERA_IRCMD.png"
         alt="Infrared CMD of PHAT stars and selected HeB stars."
         style="width:90%; height:auto; border-radius:0; display:block; margin:auto;">
    <figcaption style="font-size:0.75em; color:#666; text-align:center; margin:5px auto 0; width:85%;">
        Infrared CMD showing selected RSGs and BSGs alongside the RSG selection criteria from Dai et al. (2025).
    </figcaption>
</figure>
<figure style="margin:0;">
    <img src="{{ base_path }}/images/CIERA_CCD.png"
         alt="Color-color diagram of PHAT stars and selected HeB stars."
         style="width:90%; height:auto; border-radius:0; display:block; margin:auto;">
    <figcaption style="font-size:0.75em; color:#666; text-align:center; margin:5px auto 0; width:85%;">
        Color-color diagram showing the separation of main-sequence stars, foreground stars, BSGs, and RSGs.
    </figcaption>
</figure>
</div>

<h4 style="font-size:1em; margin-bottom:10px;">PHAT-wide RSG Sample</h4>

I developed a PHAT-wide RSG selection using near-infrared color-magnitude criteria and an optical–NIR cut to reduce asymptotic giant branch (AGB) contamination. The selection was based partly on the criteria of Dai et al. (2025), with photometric cuts designed to preserve completeness. The selection identified 5,188 RSGs across PHAT, including 99 cluster-associated stars. For comparison, Dai et al. (2025) identified 2,612 RSGs, including 81 cluster-associated stars. Differences reflect variations in selection criteria and photometric quality cuts.

<div style="display:grid; grid-template-columns:repeat(2, minmax(0, 1fr)); gap:20px; align-items:start;">

    <figure style="margin:0; min-width:0;">
        <img src="{{ base_path }}/images/CIERA_RSGagebinsplots.png"
             alt="RSG population properties as a function of cluster age."
             style="width:100%; height:auto; display:block;">

        <figcaption style="font-size:0.75em; color:#666; text-align:center; margin:5px auto 0; width:85%;">
            RSG counts (top) and production efficiency per unit cluster mass (bottom) across cluster age bins. Points show mean ages with Poisson uncertainties; gray bars indicate bin widths.
        </figcaption>
    </figure>

    <figure style="margin:0; min-width:0;">
        <img src="{{ base_path }}/images/CIERA_RSGStatsTable.png"
             alt="RSG and associated cluster counts for each sample."
             style="width:100%; height:auto; display:block;">

        <figcaption style="font-size:0.75em; color:#666; text-align:center; margin:5px auto 0; width:85%;">
            RSG and cluster counts for the cluster CMD selection, PHAT-wide selection, and Dai et al. (2025) catalog.
        </figcaption>
    </figure>

</div>

<h4 style="font-size:1.2em; margin-bottom:10px;">Binary Candidates</h4>

I searched for possible binary companions using UV excess, which can reveal hot companions to cool RSGs. Candidates were identified using an F336W−F814W vs. F814W−F160W color-color criterion inspired by Dai et al. (2025). An F336W signal-to-noise ratio greater than 4 ensured reliable UV detections, while F275W was excluded due to its shallower depth. The observed UV excess is consistent with main-sequence companions of approximately 3–5 M⊙ or greater. The candidate binary fraction was 2.18 times higher among cluster-associated RSGs than field RSGs (25.3% vs. 11.6%).

<div style="display:grid; grid-template-columns:repeat(2, minmax(0, 1fr)); gap:20px; align-items:start;">

    <figure style="margin:0; min-width:0;">
        <img src="{{ base_path }}/images/CIERA_UVExcess.png"
             alt="Color-color diagram showing UV-excess binary candidates among RSGs."
             style="width:90%; height:auto; display:block; margin:0 auto;">

        <figcaption style="font-size:0.75em; color:#666; text-align:center; margin:5px auto 0; width:85%;">
            Color-color diagram showing single RSGs (red) and UV-excess binary candidates (purple), with the PHAT-wide sample in gray. The dashed line marks the candidate selection boundary.
        </figcaption>
    </figure>

    <figure style="margin:0; min-width:0;">
        <img src="{{ base_path }}/images/CIERA_BinaryTable.png"
             alt="Binary candidate fractions for cluster-associated and field RSGs."
             style="width:100%; height:auto; display:block; margin:0 auto;">

        <figcaption style="font-size:0.75em; color:#666; text-align:center; margin:5px auto 0; width:85%;">
            Candidate binary fractions for cluster-associated and field RSG populations.
        </figcaption>
    </figure>

</div>

<h4 style="font-size:1.2em; margin-bottom:10px;">Ongoing Work</h4>

Future work will compare the observed RSG populations with single-star and binary evolution models. I will also examine how candidate binary fractions vary with cluster age and investigate completeness trends to assess the influence of observational biases, particularly among older populations.

<h4 style="font-size:1.2em; margin-bottom:10px;">Acknowledgements</h4>

I gratefully acknowledge the CIERA Research Experiences for Undergraduates (REU) program at Northwestern University. This material is based upon work supported by the U.S. National Science Foundation under Award No. AST-2446392. Any opinions, findings, and conclusions or recommendations expressed in this material are those of the author(s) and do not necessarily reflect the views of the NSF.

-----
<div style="height:50px;"></div>


## Classifying Galactic Center Sources Through X-ray Time-Domain Analysis

I am currently investigating X-ray point sources near the Galactic Center using data from the [Chandra X-ray Observatory](https://science.nasa.gov/mission/chandra/) under the guidance of [Dr. Dustin Swarm](https://physics.uiowa.edu/people/dustin-swarm). The Galactic Center contains thousands of X-ray point sources with spectra consistent with cataclysmic variables (CVs), close binary systems in which a white dwarf (WD) accretes material from a companion star. As material falls toward the WD, it heats to extreme temperatures and produces X-ray emission. However, dust absorption makes these sources difficult to study at lower X-ray energies.

Analysis of the combined spectra suggests that Galactic Center CVs have unusually low average WD masses compared to other CV populations. This discrepancy may result from combining spectra across multiple CV subtypes with different accretion geometries and temperatures, rather than accurately representing the underlying WD mass distribution. Understanding the composition of this population is therefore important for improving WD mass estimates and investigating current models of stellar and Galactic evolution. WD masses can be estimated from the temperature of the accreted gas, which is related to the WD's gravitational potential. However, this relationship depends on the accretion geometry and assumes that no energy is lost through other cooling processes, such as those associated with an accretion disk. Iron emission lines provide additional information about plasma conditions and accretion geometry, but they are not always sufficient to conclusively distinguish CV subtypes.

CVs are broadly classified according to the strength of the WD's magnetic field, which determines how material accretes onto the WD. **Polars** have strong magnetic fields that prevent accretion disk formation and channel material directly onto the magnetic poles. Their strong fields also produce cyclotron cooling, providing an additional mechanism for removing energy from the accreted gas. The WD spin is synchronized with the binary orbit, producing variability at the orbital period. **Intermediate polars (IPs)** have moderately strong magnetic fields that partially disrupt the accretion disk, channeling some material onto the magnetic poles. Their WD spin and orbital periods are distinct, potentially producing variability at both periods. **Dwarf novae (DNe)** have weak magnetic fields that allow a full accretion disk to form around the WD, with variability potentially occurring at the orbital period. IPs and DNe can exhibit similar X-ray spectral characteristics, making them difficult to distinguish through spectroscopy alone.

<figure style="margin:0;">
    <img src="{{ base_path }}/images/CV_Types.png" 
         alt="Schematic diagrams of the three main types of cataclysmic variables, arranged by magnetic field strength: dwarf nova (left), intermediate polar (middle), and polar (right.)"
         style="width:95%; height:auto; border-radius:0; display:block; margin:auto;">
    <figcaption style="font-size:0.75em; color:#666; text-align:center; margin:5px auto 0; width:85%;">
        Schematic diagrams of the three main types of cataclysmic variables, arranged by magnetic field strength: dwarf nova (left), intermediate polar (middle), and polar (right).
    </figcaption>
</figure>

<div style="height:20px;"></div>

To address these classification challenges, I am performing time-domain analysis of X-ray light curves for approximately 34 Galactic Center sources. X-ray light curves track changes in source brightness over time, revealing periodic signals associated with physical processes within each binary system. By searching for variability associated with WD spin and orbital periods, I aim to identify signatures of different CV subtypes and better constrain their accretion geometries.

My work involves incorporating periodicity search algorithms into a software pipeline for processing and analyzing Chandra light curves. Current efforts focus on identifying candidate periodic signals, characterizing X-ray variability, and evaluating potential classifications for each source. Ultimately, distinguishing between magnetic and non-magnetic CVs will help refine WD mass estimates, investigate the unusually low masses inferred for the Galactic Center population, and improve our understanding of accreting compact binary systems.

<p>
    <strong>Research Materials:</strong>
    <a href="{{ base_path }}/files/UIowa_Poster.pdf" target="_blank">View Poster</a>
</p>

