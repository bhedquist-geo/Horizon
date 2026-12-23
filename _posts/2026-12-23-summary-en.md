---
layout: default
title: "Horizon Summary: 2026-12-23 (EN)"
date: 2026-12-23
lang: en
---

> From 468 items, 20 important content pieces were selected

---

**GeoAI and Geospatial Data Science**
1. [ScaleEarth: GSD-Conditioned Adaptation for Remote Sensing VLMs](#item-geoai-1) ⭐️ 10.0/10
2. [Mapping Canopy Height Change Directly from Sentinel Time Series with SERA-D](#item-geoai-2) ⭐️ 9.0/10
3. [Evaluating Geographic Robustness of Earth-Observation Foundation Models in Agriculture](#item-geoai-3) ⭐️ 9.0/10
4. [FROST: Token Decisions for Few-Shot Segmentation of Overhead Imagery](#item-geoai-4) ⭐️ 9.0/10
5. [SeaRaV: Maritime Radar-Vision Benchmark and Vessel Detection Framework](#item-geoai-5) ⭐️ 9.0/10
6. [SynUrbanSAT: Controllable Satellite Data Synthesis for Urban Semantic 3D Reconstruction](#item-geoai-6) ⭐️ 8.0/10

**Climate, Geoscience, Teaching and Funding**
1. [Climate Networks Reveal Abrupt Phase Transitions in Indian Monsoon Onset](#item-geo-science-edu-1) ⭐️ 9.0/10
2. [Samudra 2: Scaling Neural Ocean Emulators Across Resolutions](#item-geo-science-edu-2) ⭐️ 9.0/10
3. [Slow Earthquakes Reshape Seismic Hazard Anticipation](#item-geo-science-edu-3) ⭐️ 9.0/10
4. [Moist Shallow Water Model Explains Spontaneous Convective Organization](#item-geo-science-edu-4) ⭐️ 8.0/10
5. [Shortwave Adjustments Drive Earth&\#x27;s Energy Imbalance Increase](#item-geo-science-edu-5) ⭐️ 8.0/10
6. [Seasonal and Spatial Modeling of Plastic Debris Dispersal in Lake Ontario](#item-geo-science-edu-6) ⭐️ 8.0/10
7. [Trawling&\#x27;s Complex Effects on Marine Carbon](#item-geo-science-edu-7) ⭐️ 8.0/10
8. [Slow Earthquakes Shift Seismology Toward Spatial Anticipation](#item-geo-science-edu-8) ⭐️ 8.0/10
9. [NSF S-STEM 2027 Funding Announced for US Institutions](#item-geo-science-edu-9) ⭐️ 8.0/10
10. [Fatal Rainfall-Triggered Landslide Strikes San Gabán, Peru](#item-geo-science-edu-10) ⭐️ 7.0/10
11. [El Niño Drought Deepens in Pacific Islands](#item-geo-science-edu-11) ⭐️ 7.0/10
12. [WMO Warns Exceptional El Niño Will Prolong Ethiopia Climate Risks Into 2027](#item-geo-science-edu-12) ⭐️ 7.0/10
13. [Drought-Tolerant Genetic Variants Discovered in Amazonian Cacao Trees](#item-geo-science-edu-13) ⭐️ 6.0/10
14. [Idaho Farmers Face Third Consecutive Year of Drought and Debt](#item-geo-science-edu-14) ⭐️ 6.0/10

---

## GeoAI and Geospatial Data Science

<a id="item-geoai-1"></a>
### [ScaleEarth: GSD-Conditioned Adaptation for Remote Sensing VLMs](https://arxiv.org/abs/2605.07562) ⭐️ 10.0/10

The authors introduce ScaleEarth, a GSD-conditioned hierarchical low-rank adaptation method for remote sensing vision-language models that handles imagery ranging from centimeters to tens of meters. Its core CS-HLoRA module conditions low-rank adaptation on the continuous scalar log10\(GSD\) using gated rank dimensions, while an SSE-U heteroscedastic head estimates GSD with calibrated uncertainty when metadata is absent. Trained on the new 1.5M-sample GeoScale-VQA dataset using an 8B backbone, ScaleEarth achieves an average score of 59.4 on XLRS-Bench and 40.71 on OmniEarth-Bench, outperforming prior open-source baselines.

rss · arXiv cs.CV · Dec 23, 05:00

**「Context」** Existing remote sensing vision-language models typically ignore ground sampling distance \(GSD\) or encode it simply as a text token, applying scale-agnostic parameters across diverse physical scales. ScaleEarth addresses this limitation by exploiting decodable GSD from frozen visual features to enable scale-dependent model adaptation.

**「Application」** Geospatial researchers and instructors can use the open-source code, model checkpoints, and the GeoScale-VQA dataset to study multi-scale remote sensing tasks or test the 4-bit model variant on a single 40 GB GPU.

**Tags**: `#GeoAI`, `#vision-language models`, `#remote sensing`, `#dataset`, `#model adaptation`

---

<a id="item-geoai-2"></a>
### [Mapping Canopy Height Change Directly from Sentinel Time Series with SERA-D](https://arxiv.org/abs/2612.37275) ⭐️ 9.0/10

The authors introduce SERA-D, a deep learning super-resolution model that directly maps canopy height differences and forest disturbances at 1 m resolution using Sentinel-1 and Sentinel-2 time series. Trained on denoised airborne laser scanning \(ALS\) acquisitions in France and leveraging a pretrained canopy height encoder, SERA-D achieves an aggregated correlation of r = 0.64 with ALS reference data in the Bauges test zone, outperforming existing free-data growth products. For disturbance detection, it detects 52% of medium-sized disturbances \(100 to 400 m2\) and 92% of larger events with 86% precision, approaching the performance of models based on commercial high-resolution imagery.

rss · arXiv cs.CV · Dec 23, 05:00

**「Context」** Traditional satellite-based forest monitoring typically relies on binary tree cover loss at coarser 10 to 30 m resolutions or noisy comparisons of independent single-date height maps, which struggle to capture vertical growth and smaller disturbances. SERA-D addresses this by learning height changes directly from dense radar and optical time series.

**「Application」** Geospatial instructors and researchers can use SERA-D as an open-source deep learning method to study fine-scale forest dynamics, carbon accounting, and disturbance monitoring using freely available European Space Agency satellite data.

**Tags**: `#GeoAI`, `#Remote Sensing`, `#Canopy Height`, `#Sentinel-1`, `#Sentinel-2`, `#Forest Monitoring`

---

<a id="item-geoai-3"></a>
### [Evaluating Geographic Robustness of Earth-Observation Foundation Models in Agriculture](https://arxiv.org/abs/2612.35743) ⭐️ 9.0/10

The authors introduce ARVA, an open evaluation protocol, benchmark dataset, and harness designed to assess geographic robustness and adaptation strategies for Earth-observation foundation models in agriculture. Testing across multiple label scenarios and split definitions, the evaluation reveals that standard in-distribution to out-of-distribution performance gaps miss key operational details, that mixing target labels into a fixed budget yields notable performance gains, and that learned representations do not consistently outperform raw satellite inputs. The research releases open benchmark splits, cached embeddings, and an evaluation harness.

rss · arXiv cs.CV · Dec 23, 05:00

**「Context」** Earth-observation foundation models \(EOFMs\) are typically evaluated using lightweight probes over frozen representations to summarize geographic generalization through a single in-distribution to out-of-distribution gap. The authors demonstrate that this standard metric fails to guide deployers on how to recover from transfer failures or account for how split definitions and hidden regional performance variations affect model reliability.

**「Application」** Geospatial instructors and researchers can immediately adopt ARVA&\#x27;s open-source evaluation harness, benchmark splits, and cached embeddings as a practical tool for GeoAI coursework or to rigorously test transfer learning strategies in agricultural remote sensing.

**Tags**: `#Earth observation`, `#foundation models`, `#geospatial robustness`, `#GeoAI`, `#agriculture`

---

<a id="item-geoai-4"></a>
### [FROST: Token Decisions for Few-Shot Segmentation of Overhead Imagery](https://arxiv.org/abs/2606.31136) ⭐️ 9.0/10

FROST is a training-free few-shot segmentation method for overhead imagery that relies on frozen self-supervised DINOv3 encoders. By projecting positional components out of tokens, applying heavily shrunk whitening to support feature geometry, and committing labels at the individual token level via a density ratio scored by Bayes rule, the method operates without dataset-specific tuning. Evaluated across seventeen remote-sensing benchmarks, FROST outperforms both training-free and learning-based baselines, leading by 5.5 mIoU with a single annotated example.

rss · arXiv cs.CV · Dec 23, 05:00

**「Context」** This work addresses the severe shortage of annotated labels in remote sensing, where overhead imagery differs significantly from the everyday photographs used to pretrain standard vision backbones. It builds on a growing family of training-free methods that extract predictions directly from frozen self-supervised encoders, demonstrating that spatial decision granularity and feature geometry refinement are critical to segmentation accuracy.

**「Application」** Geospatial researchers and instructors can use FROST as a robust training-free tool for few-shot segmentation tasks or as a methodological benchmark for teaching advanced GeoAI courses dealing with data scarcity in remote sensing.

**Tags**: `#GeoAI`, `#Few-Shot Segmentation`, `#Remote Sensing`, `#Self-Supervised Learning`, `#Overhead Imagery`

---

<a id="item-geoai-5"></a>
### [SeaRaV: Maritime Radar-Vision Benchmark and Vessel Detection Framework](https://arxiv.org/abs/2612.28132) ⭐️ 9.0/10

The source reports the release of SeaRaV, a maritime radar-vision benchmark and geometry-guided fusion framework designed for vessel detection. SeaRaV provides 22,744 synchronized samples from simulation and real-world scenes, along with 151,854 object-level radar-vision correspondences across diverse maritime conditions. The framework initializes shared queries from radar observations, integrates visual features using radar-camera geometry, and applies paired annotations to jointly supervise vessel box predictions in both modalities.

rss · arXiv cs.CV · Dec 23, 05:00

**「Context」** This work addresses the historical scarcity of large-scale datasets featuring explicit object-level correspondences between marine navigation radar and visual cameras. It builds on multi-modal Earth-observation techniques to improve joint vessel detection and association across heterogeneous modalities and viewpoints.

**「Application」** Geospatial instructors and researchers can use the open-source dataset, model weights, and code to teach or test advanced multi-sensor data fusion and object detection workflows in maritime environments.

**Tags**: `#GeoAI`, `#remote sensing`, `#object detection`, `#multi-modal fusion`, `#dataset`

---

<a id="item-geoai-6"></a>
### [SynUrbanSAT: Controllable Satellite Data Synthesis for Urban Semantic 3D Reconstruction](https://arxiv.org/abs/2612.36188) ⭐️ 8.0/10

The authors introduce SynUrbanSAT, a controllable data-synthesis pipeline combining OpenStreetMap 3D layouts with diffusion generation to produce realistic satellite imagery for urban semantic 3D reconstruction. Using a heterogeneous dual-condition adapter \(HDCA\) to integrate categorical semantics and metric heights, the method supports controllable augmentations across viewpoints, building heights, and appearances. Alongside the pipeline, the authors release SynUrbanSAT-20, a dataset containing 20,097 samples across 20 cities with synthetic RGB images and aligned semantic labels, height maps, point clouds, and 3D meshes. Experiments show that the approach outperforms existing synthetic sources in urban reconstruction and achieves accurate height and semantic control.

rss · arXiv cs.CV · Dec 23, 05:00

**「Context」** Predicting per-pixel semantics and above-ground heights from monocular satellite imagery typically requires costly, geographically diverse annotations with aligned supervision. SynUrbanSAT addresses this bottleneck by pairing layout data from OpenStreetMap \(OSM\)—a crowdsourced mapping project—with diffusion models, which are machine learning systems trained to generate detailed images from noise based on conditioning inputs.

**「Application」** Geospatial instructors and researchers can utilize the SynUrbanSAT-20 dataset for training and benchmarking urban perception models. Practitioners can also adapt the pipeline for local data augmentation by training dedicated generators on target-city imagery.

**Tags**: `#satellite imagery`, `#3D reconstruction`, `#synthetic data`, `#urban remote sensing`, `#diffusion models`

---

## Climate, Geoscience, Teaching and Funding

<a id="item-geo-science-edu-1"></a>
### [Climate Networks Reveal Abrupt Phase Transitions in Indian Monsoon Onset](https://arxiv.org/abs/2503.15148) ⭐️ 9.0/10

Researchers use climate network analysis to demonstrate that the Indian monsoon begins with abrupt phase transitions originating in Northeast India rather than the southern peninsula. By analyzing rainfall data, the study shows that small-scale local rainfall clusters coalesce through two abrupt climatic phase transitions over Northeast India and the Indian peninsula, improving large-scale monsoon detection and overcoming limitations of local weather observations.

rss · arXiv physics.ao-ph · Dec 23, 05:00

**「Context」** This research builds on the planetary-scale convectively coupled system arising from the seasonal migration of the Intertropical Convergence Zone. Traditional definitions rely on local weather observations, which often result in bogus onsets, and the study notes a current lack of a universal definition for the large-scale season and progress of the Indian monsoon.

**「Relevance」** This methodological approach can be integrated into advanced climatology and earth science courses teaching network theory in climate dynamics. It also provides researchers with a robust framework to study precipitation patterns, atmospheric teleconnections, and large-scale climate tipping points.

**Tags**: `#climate networks`, `#Indian monsoon`, `#Intertropical Convergence Zone`, `#climate dynamics`, `#precipitation`

---

<a id="item-geo-science-edu-2"></a>
### [Samudra 2: Scaling Neural Ocean Emulators Across Resolutions](https://arxiv.org/abs/2606.02610) ⭐️ 9.0/10

Researchers introduce Samudra 2, a neural ocean emulator designed for stable, multi-resolution autoregressive rollouts that overcome previous variance collapse and deep-ocean imprinting artifacts. Using a modified U-Net backbone and a dynamic loss function, the model scales from a 1-degree resolution—where upper-ocean global-mean temperature $R^2$ increases from 0.56 to 0.87—down to 1/2-degree and 1/4-degree grids. The emulator achieves orders-of-magnitude speedups, enabling a 1,000-year rollout in about one hour on a single GPU.

rss · arXiv physics.ao-ph · Dec 23, 05:00

**「Context」** Traditional ocean general circulation models are computationally expensive, which heavily restricts ensemble sizes and scenario testing. While earlier neural emulators accelerated simulations, they struggled to combine fine spatial resolutions with stable multi-year autoregressive forecasting. The authors note that while Samudra 2 remains stable over 1,000-year rollouts under repeated forcing, it currently exhibits limitations in accurately capturing forced trends.

**「Relevance」** Faculty can incorporate the publicly available code, checkpoints, and documentation into advanced climate modeling coursework or graduate research involving high-performance computational oceanography. The significant speedups and stability make the emulator suitable for generating large ensemble runs to study long-term climate variability.

**Tags**: `#climate modeling`, `#oceanography`, `#machine learning`, `#remote sensing`, `#computational geoscience`

---

<a id="item-geo-science-edu-3"></a>
### [Slow Earthquakes Reshape Seismic Hazard Anticipation](https://eos.org/articles/slow-earthquakes-are-reshaping-how-we-pinpoint-where-the-big-ones-will-happen) ⭐️ 9.0/10

The source reports how seismologists use slow earthquakes and advanced field instrumentation along subduction zones in Costa Rica, Mexico, and Chile to map tectonic stress accumulation and anticipate major earthquakes. The article highlights that rather than predicting exact disaster dates, researchers track continuous crustal movements, such as 19-to-24-month slow slip cycles in Nicoya and offshore slab-pull surges, to identify where locked faults are reaching their rupture limits.

rss · Eos \(AGU\) · Dec 23, 14:12

**「Context」** This work builds on decades of high-precision GPS and seafloor sensor deployments that revealed how slow earthquakes silently release stress over days or months while loading adjacent locked fault patches. Unfamiliar methods include hydrostatic pressure gauges and seabed inclinometers that measure millimeter-scale seafloor deformation. Important limitations remain, such as the Atacama gap in Chile where slow earthquakes generate no detectable microvibrations or tremors, leaving large knowledge gaps.

**「Relevance」** This article serves as an exceptional resource for introductory earth science, geomorphology, or GIS and remote sensing courses to illustrate modern tectonic monitoring, geodetic data collection, and natural hazard assessment.

**Tags**: `#seismology`, `#tectonics`, `#geophysics`, `#natural hazards`, `#earth science education`

---

<a id="item-geo-science-edu-4"></a>
### [Moist Shallow Water Model Explains Spontaneous Convective Organization](https://arxiv.org/abs/2612.35762) ⭐️ 8.0/10

The source reports a theoretical and numerical study using a moist shallow-water model of the lower troposphere to investigate how tropical convection aggregates spontaneously over uniform sea surface temperatures. The model demonstrates that convection with a 10 km footprint organizes from random noise into large circulations spanning about 1,000 km. Linear analysis reveals a single growing mode driven by negative gross moist stability, where the convective footprint establishes the short-wave cutoff and gravity-wave adjustment sets the long-wave cutoff.

rss · arXiv physics.ao-ph · Dec 23, 05:00

**「Context」** This work builds on cloud-resolving simulations showing that convection can spontaneously aggregate into circulations hundreds to thousands of kilometers across. The study provides a minimal theoretical framework to explain both the causes of aggregation and the specific scale selection observed in tropical meteorology. The source notes that convection is parameterized as a mass sink depending on layer thickness and relative humidity.

**「Relevance」** This study can be utilized in advanced climate dynamics research to explore convective aggregation mechanisms without heavy computational costs, and in graduate-level atmospheric science courses teaching tropical meteorology and scale selection.

**Tags**: `#climate dynamics`, `#convective organization`, `#atmospheric modeling`, `#meteorology`

---

<a id="item-geo-science-edu-5"></a>
### [Shortwave Adjustments Drive Earth&\#x27;s Energy Imbalance Increase](https://arxiv.org/abs/2612.36256) ⭐️ 8.0/10

The study reports that between 2001 and 2025, Earth&\#x27;s absorbed sunlight increased by 0.88 Watts per square meter per decade, driven primarily by shortwave adjustments rather than longwave changes. Using a neural network trained on climate models combined with satellite fluxes, the authors find that shortwave adjustments account for 0.70 Watts per square meter per decade of this absorbed sunlight growth. While coupled and atmosphere-only models span the global radiative response trends over 2001-2019, they generally underestimate the shortwave forcing trend, especially in the Southern Hemisphere.

rss · arXiv physics.ao-ph · Dec 23, 05:00

**「Context」** This research builds on satellite observations and climate model simulations to untangle instantaneous radiative forcing from forcing adjustments and surface temperature responses. Effective radiative forcing refers to the net radiation change after accounting for rapid atmospheric adjustments. The authors note limitations in fully constraining the magnitude of these forcing adjustments, which remain critical for predicting how long the growing energy imbalance will persist.

**「Relevance」** This study is valuable for advanced earth science and climate courses to illustrate satellite remote sensing data and Earth&\#x27;s energy budget dynamics. In research, it provides quantitative constraints on model discrepancies in shortwave forcing trends that can guide future climate simulation improvements.

**Tags**: `#climate change`, `#radiative forcing`, `#earth energy imbalance`, `#remote sensing`, `#climate modeling`

---

<a id="item-geo-science-edu-6"></a>
### [Seasonal and Spatial Modeling of Plastic Debris Dispersal in Lake Ontario](https://arxiv.org/abs/2612.36071) ⭐️ 8.0/10

This study models the spatial and seasonal dispersal of microplastics and larger plastic debris in Lake Ontario across two seasonal cycles from December 2024 to November 2026. By combining hydrodynamic analysis with Lagrangian particle tracking, the authors simulate releases from fourteen sites weighted by population and visitation. The findings show that summer exhibits broader offshore spreading and higher surface kinetic energy, whereas winter features greater mean-square displacement driven by persistent eastward currents that promote long-distance transport along the southern shoreline.

rss · arXiv physics.ao-ph · Dec 23, 05:00

**「Context」** The research builds on hydrodynamic modeling to demonstrate how seasonal circulation patterns govern the transport, spreading, and accumulation of pollutants in large freshwater lakes. Stokes numbers were used to assign distinct physical characteristics to particles from different source groups, and preliminary observational support was established through positive correlations with NOAA Nurdle Patrol data. The authors note limitations regarding simulated nearshore occupancy, offering it as a preliminary comparison rather than exhaustive validation.

**「Relevance」** Faculty can incorporate these findings into undergraduate courses in environmental geoscience, water resources, or GIS to teach particle tracking and hydrological modeling techniques. The study also provides a robust framework for freshwater research focused on microplastic pollution pathways and accumulation zones.

**Tags**: `#microplastics`, `#hydrodynamics`, `#Lake Ontario`, `#Lagrangian particle tracking`, `#water resources`

---

<a id="item-geo-science-edu-7"></a>
### [Trawling&\#x27;s Complex Effects on Marine Carbon](https://eos.org/research-spotlights/trawling-has-complex-consequences-for-the-carbon-cycle) ⭐️ 8.0/10

A recent study in Earth&\#x27;s Future by Tiwari et al. reveals that bottom trawling has context-dependent impacts on the marine carbon cycle. Using integrated hydrodynamic, carbonate, and ecosystem models applied to the North Sea, the researchers found that trawling releases carbon in shallow, well-mixed waters but can stimulate microbial carbon capture in deeper regions, altering overall oceanic carbon uptake by an estimated 1%.

rss · Eos \(AGU\) · Dec 23, 14:14

**「Context」** This research builds on understanding marine sediment as a massive organic carbon pool disturbed by fishing gear. The models focus on short-term vertical sediment dynamics while omitting horizontal spread and long-term processes, highlighting that protecting shallow areas could provide rapid, measurable improvements in carbon storage.

**「Relevance」** This study can be used in teaching and research to illustrate anthropogenic impacts on biogeochemical cycles, marine sediment dynamics, and the complexities of ocean carbon sequestration.

**Tags**: `#carbon cycle`, `#marine sediment`, `#oceanography`, `#biogeochemistry`, `#anthropogenic impacts`

---

<a id="item-geo-science-edu-8"></a>
### [Slow Earthquakes Shift Seismology Toward Spatial Anticipation](https://eos.org/articles/slow-earthquakes-are-reshaping-how-we-pinpoint-where-the-big-ones-will-happen-spanish) ⭐️ 8.0/10

Geoscientists studying subduction zones in Costa Rica, Mexico, and Chile are using slow earthquakes and advanced onshore-offshore sensor networks to map locked tectonic patches and anticipate major megathrust earthquakes. Unlike conventional earthquakes, slow earthquakes release tectonic stress silently over days or months, acting as precursors that transfer stress to locked fault segments. For instance, researchers successfully utilized these patterns to pinpoint the 2012 magnitude 7.6 Nicoya earthquake in Costa Rica and are monitoring ongoing stress accumulation in regions like Chile&\#x27;s Atacama gap and Mexico&\#x27;s Guerrero seismic gap.

rss · Eos \(AGU\) · Dec 23, 14:10

**「Context」** This research builds on decades of high-precision GPS and offshore instrumentation development, transitioning seismology from the elusive goal of exact short-term prediction to spatial anticipation. Unfamiliar phenomena include nonvolcanic tremors—weak, long-duration seismic signals often accompanying slow slip—and slab-pull surges, which are sudden accelerations of descending oceanic plates that can trigger slow earthquakes. However, significant uncertainties remain, as some subduction zones like Atacama experience silent slips without generating detectable tremors.

**「Relevance」** This reporting offers valuable conceptual material and real-world case studies for undergraduate earth science, geophysics, and regional geography courses focusing on natural hazards and tectonic plate boundaries. Instructors can use these examples to illustrate how modern geodetic monitoring and machine learning are revolutionizing seismic risk assessment and fault-mechanics modeling.

**Tags**: `#seismology`, `#tectonics`, `#geohazards`, `#subduction zones`, `#remote sensing`

---

<a id="item-geo-science-edu-9"></a>
### [NSF S-STEM 2027 Funding Announced for US Institutions](https://news.google.com/rss/articles/CBMiZ0FVX3lxTE10alhyWUhjeXNRMEFieEdueENHTzdJUDBjVU5WXzN4amJOcFljQkNjdGM3amNJQUJFNGdrT3ZuRzYyU3B2eG00VHM3bXZoM2tPYUxYYUFZNmhfTGw0SG9ZM3lLendkNU0?oc=5) ⭐️ 8.0/10

The source reports the availability of the National Science Foundation Scholarships in Science, Technology, Engineering, and Mathematics \(S-STEM\) Programme for 2027. The announcement provides funding opportunities aimed at US higher education institutions to support STEM students.

rss · Google News: research funding · Dec 22, 19:53

**「Context」** This programme builds on ongoing federal efforts to support institutional capacity and student success in STEM fields. The source provides limited specific details regarding exact award amounts, deadlines, or eligibility criteria.

**「Relevance」** US faculty can use this opportunity to plan grant proposals supporting undergraduate or graduate students in geoscience and related STEM disciplines, though specific deadline and funding limits must be verified directly through the NSF solicitation.

**Tags**: `#funding`, `#higher education`, `#NSF`, `#STEM education`

---

<a id="item-geo-science-edu-10"></a>
### [Fatal Rainfall-Triggered Landslide Strikes San Gabán, Peru](https://eos.org/thelandslideblog/san-gaban-1) ⭐️ 7.0/10

The source reports that a heavy rainfall-triggered landslide struck the Interoceanic Highway in the Tiuni area near Chacaneque, San Gabán, Puno, Peru, at approximately 11:00 pm local time on 22 December 2026. According to the account, the debris flow trapped about ten vehicles, including two buses, resulting in 34 fatalities and 55 injuries. Dave Petley notes that initial media reporting was complicated by misleading artificial intelligence imagery.

rss · Eos \(AGU\) · Dec 23, 15:35

**「Context」** This disaster follows another significant landslide event at Potocchi, Peru, on 16 December 2026. The source attributes these regional slope failures and concurrent severe flooding in Ecuador to El Niño-related intense rainfall patterns. Limitations include initial confusion and unverified imagery surrounding the event details.

**「Relevance」** This event provides a timely case study for earth science and regional geography courses focusing on natural hazards, extreme weather impacts, and the use of satellite imagery like Planet Labs for assessing landscape changes.

**Tags**: `#landslides`, `#natural hazards`, `#Peru`, `#remote sensing`, `#climate impacts`

---

<a id="item-geo-science-edu-11"></a>
### [El Niño Drought Deepens in Pacific Islands](https://news.google.com/rss/articles/CBMixgFBVV95cUxQYXBPYUR1bW5OQ1BkQlV5dUNXRUg2VzJkTzMxWmVSdTBXSmpRTFo1a19FRHJUVVA1MVlFenN3dm9YWVA0YjBPd3RtOEdZakx4OE8zaVJmSEtvTUwySFpQdERUSk5Odm5Ya0dVTnZObXY2b0tGLVF3Yy00OVJKa1VweVhzRTZlVkJxbmZJblRrOXNHaENNOWlrSTlVeDNFLWx1anZsVkx6OFJiQmZBbkljRGNBRV9oMXl0TVRtTEd4YWdSQ0ZIeFE?oc=5) ⭐️ 7.0/10

An intensifying El Niño-induced drought is severely impacting Pacific island communities, threatening local economies and water resources. In response to the crisis, governments in Australia and New Zealand have deployed international aid to support the affected populations.

rss · Google News: climate and water · Dec 23, 06:33

**「Context」** The current emergency builds upon recurring climate-driven weather anomalies associated with the El Niño cycle, which frequently induces severe drying across the Pacific region. The source reports on the unfolding humanitarian and economic threats without detailing specific precipitation metrics or long-term hydro-meteorological models.

**「Relevance」** This event offers a timely, real-world case study for geography and earth science courses examining ocean-atmosphere oscillations, regional climate vulnerabilities, and international disaster response.

**Tags**: `#El Niño`, `#drought`, `#climate impacts`, `#water resources`, `#Pacific islands`

---

<a id="item-geo-science-edu-12"></a>
### [WMO Warns Exceptional El Niño Will Prolong Ethiopia Climate Risks Into 2027](https://news.google.com/rss/articles/CBMiqwFBVV95cUxObU12T21TMTM3TGVwaW5aanlxU3FPUU5PTUgwT3hqeHFYVkE0R0JsS3VWcmVFLW4zT3B6YWJPYUtYblo2UDdTQjJkYWV2S2lFaFBtMkR4QTdxYVdSdjZTVVUxTnNEcFJNLU52R2p4OFlFMGNqai1FLXNZZE16cUZMTm1hTXFCNkRYVkJlSUttVThUOFVPZWFyU09jem50QVA1U1NGSWZGRm12NHM?oc=5) ⭐️ 7.0/10

The World Meteorological Organization \(WMO\) reports that an exceptional El Niño event will extend severe drought and flood risks in Ethiopia stretching into 2027. This projection highlights compounding climate hazards affecting vulnerable regions across the country over an extended multi-year timeframe.

rss · Google News: climate and water · Dec 23, 12:14

**「Context」** The warning builds on ongoing regional climate vulnerability assessments driven by persistent weather extremes. El Niño events typically disrupt normal precipitation patterns, though long-term forecasting carry inherent uncertainties regarding local-scale impacts and exact duration.

**「Relevance」** Faculty can use this event in undergraduate and graduate courses focusing on hydro-climatic hazards, African geography, and disaster risk reduction to illustrate teleconnection impacts. It also offers a timely case study for research proposals investigating multi-year climate anomalies and community resilience in East Africa.

**Tags**: `#El Niño`, `#climate change`, `#drought`, `#floods`, `#Ethiopia`

---

<a id="item-geo-science-edu-13"></a>
### [Drought-Tolerant Genetic Variants Discovered in Amazonian Cacao Trees](https://news.google.com/rss/articles/CBMiggFBVV95cUxQNEg3My04UXhUQnB5Zl9kUnRJSGJpYU9RYkdIbDFNc2xuai1Kenc4SVZIaVNPQ2pEbEdnd1VqOUpEa0JjMkkwMF9KQkp6VjZRN3NpMXZkQTNFU1g3bnlEd1pCcTFoUU5qcHYyNWN2Y3BxZHhxUk1tNXplbFZmYVlqaVFB?oc=5) ⭐️ 6.0/10

Researchers have discovered drought-tolerant genetic variants within Amazonian cacao trees, according to a recent report by Phys.org. The finding highlights specific physiological resilience traits in these regional tree populations amidst ongoing climatic shifts.

rss · Google News: climate and water · Dec 23, 16:40

**「Context」** This discovery builds on ongoing efforts to understand how tropical forest species cope with increasing water stress and climate change in the Amazon basin. The source text provides limited methodological details or quantitative thresholds regarding the observed tolerance levels.

**「Relevance」** This study can be utilized in biogeography and ecology courses to discuss plant adaptations to climate change, or incorporated into research proposals investigating tropical forest resilience and agricultural crop security in the Amazon.

**Tags**: `#drought`, `#Amazon`, `#climate change`, `#geoscience`, `#ecology`

---

<a id="item-geo-science-edu-14"></a>
### [Idaho Farmers Face Third Consecutive Year of Drought and Debt](https://news.google.com/rss/articles/CBMimAJBVV95cUxPelVTTWRycGZxSVpfeDNUVWxvVFJEdlNveE1WUGtIMklZdGZmY2pIXzlQd3M1TlV1UEVOZWNRLWt4T1lFUkQ3MEt4RHFPZEFWSHZMc3Y4djlQeGs3Ui0ySEpEbWE0d2hnaHl0ZWl6YV9CXzhQT3NFS2YzRkN6cVh6YnNKaWV4alg4NXNyTHJCemhLNVpMMHlabzVHcTFTekt0LXpobEhjU0dScnlXaTRJRUlNaGRMUmU2OXhvdkdVYll2bEw3czMwb00xdDF4OWR0UldsV1M4am50cHROcG1tZ2M5SkJRdnNiMG9RR1Ftd256Ym9BUzd6M2stLU9LekoxRFNMUmRsR0YwNGs2SVQydHNHdFNzYm9U?oc=5) ⭐️ 6.0/10

Idaho crop farmers are enduring a third consecutive challenging year driven by persistent drought, the loss of agricultural land, and rising debt. The Idaho State Journal reports that these compounding pressures are leaving local producers with little immediate financial relief.

rss · Google News: climate and water · Dec 23, 09:30

**「Context」** This situation highlights the ongoing vulnerability of regional agriculture to severe water shortages and structural land-use changes. The source indicates that prolonged economic strains are threatening the viability of farming operations across the state.

**「Relevance」** This case study can be utilized in geography and agricultural economics courses to examine the real-world impacts of drought and land conversion on rural livelihoods.

**Tags**: `#drought`, `#water resources`, `#regional geography`, `#agriculture`

---