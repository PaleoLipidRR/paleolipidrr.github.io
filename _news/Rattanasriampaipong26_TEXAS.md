---
layout: post
title: A better thermometer for Earth's hottest climates
date: 2026-12-11
inline: false
related_posts: true
---

TEXAS, our proxy system model for TEX<sub>86</sub> paleothermometry, is published in [_Paleoceanography and Paleoclimatology_](https://doi.org/10.1029/2026PA005459)! Here is what it does, in plain language.

Tiny single-celled organisms called archaea live throughout the world's oceans. Like all cells, they are wrapped in a membrane, and the fat molecules (lipids) in that membrane change with the temperature of the surrounding water. When the archaea die, some of these lipids settle to the seafloor and can survive in sediments for millions of years. That makes them a natural thermometer for the past.

For more than two decades, scientists have read this thermometer with an index called TEX<sub>86</sub>, which compares the amounts of a few lipid types. To turn TEX<sub>86</sub> into a temperature, researchers match the lipids in modern seafloor mud to the temperature of the water above it. Today's ocean surface tops out at about 30°C, yet many of the climates scientists most want to understand, such as the greenhouse worlds of the distant past, were warmer than that. Reconstructing them means stretching a calibration past the conditions it was built on, where different curves give quite different answers. Temperature is also not the only influence: which kinds of archaea are present, and how many nutrients are in the water, shift the lipid signal too.

Our new model, TEXAS (TetraEther indeX of Ammonia oxidizerS), takes on both problems. TEXAS is a sensor model: it describes how archaeal lipids respond to the water around them, and it sits inside TEXAS-PSM, a wider proxy system model framework that follows an environmental signal to the lipid record in sediments. Three ideas sit at its core:

- **Lab experiments extend the range.** Archaea grown in cultures and in seawater tanks show how their lipids respond at temperatures warmer than today's ocean.
- **An S-shaped curve.** The lipid index has natural lower and upper limits, so TEXAS uses a curve that levels off at both ends. This keeps estimates within sensible bounds and shows how uncertainty grows at the cold and hot extremes.
- **Accounting for more than temperature.** Thousands of seafloor samples worldwide refine the curve and add two extra factors: a lipid ratio that tracks whether shallow or deep-water archaea contributed the signal, and the nitrate level of the upper ocean. Because past nitrate is rarely known, reconstructions that use it are run as sensitivity tests.

Built in a Bayesian framework, TEXAS gives every reconstructed temperature a full range of likely values. We applied TEXAS to past warm periods, including the Paleocene-Eocene Thermal Maximum about 56 million years ago, where it shows clearly how far the lipid thermometer can be trusted in climates with no modern counterpart.

You can try it yourself. The paper includes a step-by-step guide to running TEXAS on your own data, and the [texas-psm](https://paleolipidrr.github.io/TEXAS/) Python package (install with `pip install texas-psm`) turns lipid measurements into temperature estimates with uncertainties.
