# Atomic Force Microscopy (AFM): Tip–Sample Force Detection and Nanoscale Surface Imaging (Binnig–Quate–Gerber)

- Date: 2026-12-09 00:10 (Asia/Shanghai)
- Field: Physics
- Status: Open — formal statement, NOT proved

## Background

The scanning tunneling microscope (STM) forms images from the tunneling current between tip and sample and can therefore measure only conductive samples. The Atomic Force Microscope (AFM) combines the principles of the STM and the stylus profilometer, replacing the tunneling current with the mechanical force between tip and sample, so that conductors, insulators, and even soft matter and biological samples can be characterized at atomic-to-nanometer scale. AFM has become a general-purpose platform for multimodal characterization of morphology, mechanical, electrical and magnetic properties in modern nanoscience.

**Milestone paper**: G. Binnig, C. F. Quate, Ch. Gerber, "Atomic Force Microscope", *Physical Review Letters* 56(9):930–933, published 3 March 1986, DOI 10.1103/PhysRevLett.56.930. The paper proposed using the STM approach to measure forces as small as 10⁻¹⁸ N, and on this basis introduced a new microscope capable of investigating insulator surfaces at atomic scale; the probe does not damage the sample; preliminary results in air gave a lateral resolution of about 30 Å and a vertical resolution below 1 Å. The paper has been cited more than 15,000 times.

**Key researchers**:

- **Christoph Gerber**: born 15 May 1942 in Basel, Switzerland; titular professor em. in the Department of Physics, University of Basel. He was a founding member and Director for Scientific Communication of the NCCR Nanoscale Science, and served for more than 15 years as Vice-Director on the board of the Swiss Nanoscience Institute (SNI) at the University of Basel; from 1966 to 2004 he was a research staff member at the IBM Research Laboratory in Zurich/Rueschlikon. He is a co-inventor of both the STM and the AFM, and a co-inventor of biochemical sensors based on AFM technology; he has authored more than 180 peer-reviewed papers, cited more than 51,000 times in the Web of Science; he is a Fellow of the APS, the World Technology Network and the IOP.
- **Gerd Binnig**: IBM Zurich Research Laboratory; he shared the 1986 Nobel Prize in Physics with Heinrich Rohrer for the STM (already awarded; not listed as a candidate here).
- **Calvin F. Quate**: Stanford University (also Xerox PARC).

**Principle and operating modes**: A sharp tip (early diamond tips) is mounted at the end of a microcantilever; as the tip approaches the sample, van der Waals, contact, non-contact or tapping forces between tip and sample deflect the cantilever, typically detected and amplified by the optical-lever beam-deflection method. The system can operate under ultrahigh vacuum, in air, and in physiological liquids; beyond topography it gives rise to conductive AFM, magnetic force microscopy, nanomechanical/peak-force quantitative imaging, and AFM-based biochemical sensors.

**Major honors**: In 2016 Gerber shared the Kavli Prize in Nanoscience with Binnig and Quate for the AFM; Gerber received a *Nature* Lifetime Achievement Award in February 2012 and the World Cultural Council Albert Einstein Award for Science in 2023; in 2024 he was named a Clarivate Citation Laureate "for invention and application of atomic force microscopy."

As of this survey, the AFM instrument direction itself has not yet received the Nobel Prize in Physics.

## Proposition

The open goal recorded here is not to restate established AFM engineering conclusions, but to formalize the calibration and inversion relations along the force-detection-to-imaging chain as propositions to be checked later:

1. **Force–deflection–displacement calibration**: given cantilever stiffness k and a tip–sample force spectrum, how is the mapping between cantilever deflection and normal force characterized; the open question that can be formalized is under which conditions force calibration holds under thermal noise, mechanical drift and contact/non-contact/tapping modes, and what the resulting vertical and lateral resolution boundaries are.
2. **Multimodal signal inversion**: beyond topography, through the observable channels by which AFM extracts mechanical, electrical and magnetic properties, what quantitative inversion relations hold between the signals and the local material properties; the open question that can be formalized is the well-posedness, uncertainty and distinguishability boundaries of inversion for each channel.

The Topic.lean file records these propositions only as a stub; the proof goal is marked sorry and is not proved.

## Expected Contribution

- Theoretical level: reducing tip–sample interaction, cantilever mechanics and signal detection to an analyzable force–deflection–signal mapping provides a formal basis for the resolution and sensitivity limits of scanning probe microscopy.
- Applied level: the AFM platform is used in semiconductor metrology, material surface morphology and defect analysis, imaging of biomolecules and living cells, soft-matter mechanical characterization, and biochemical sensing; its multimodal channels support device development and quality control.
- Formalization level: if a later Lean 4 / Mathlib treatment gives a rigorous statement and proof of the calibration conditions for the force–deflection mapping, or of the well-posedness and uncertainty of multichannel signal inversion, it can serve as a demonstration case for formalizing propositions in scanning probe measurement and nanoscale characterization.

## Limitations and Risks

- Selection nature: "likely to be awarded" is a judgment based on public research visibility, citation impact and established milestones (2016 Kavli Prize in Nanoscience, 2024 Clarivate Citation Laureate, 2012 *Nature* Lifetime Achievement Award, 2023 Einstein Award, etc.); it is not a prize prediction and does not claim original research for this repository.
- Age and award conventions: the AFM was invented in 1986, four decades ago; the Nobel Physics Prize has historically been cautious about retro-awarding derivative instruments, and Binnig was already honored for the STM. AFM reached atomic resolution later than the STM (about 8 years later, according to the Nature Nanotechnology retrospective). Honors such as the Kavli Prize and Citation Laureate status are not equivalent to a Nobel Prize.
- Evidence boundary: AFM resolution and force sensitivity depend heavily on operating mode, environmental medium, tip condition and calibration procedure; this topic records a research line and open propositions, not an empirical claim about the resolution, sensitivity or imaging performance of any specific instrument.
- Overlap and avoidance: 1986 Binnig/Rohrer (STM) and Ruska (electron microscope) are already awarded; 2024 Hopfield/Hinton (machine learning with neural networks), 2023 attosecond pulses, 2022 entangled photons, and 2021 Parisi (disorder and fluctuations) are already awarded and are not listed as candidates; this topic focuses on AFM tip–sample force-detection microscopy and is distinguished in physical principle from the covered repositories on optical coherence tomography (OCT) and XFEL serial femtosecond crystallography.
- Toolchain boundary: the cloud runtime has no Lean toolchain or Mathlib cache installed; passing lake build is not guaranteed, and the sorry in Topic.lean does not mean a completed proof.

## References

1. American Physical Society: Binnig, G.; Quate, C. F.; Gerber, Ch., "Atomic Force Microscope", *Phys. Rev. Lett.* 56, 930–933 (1986), DOI 10.1103/PhysRevLett.56.930 (combines STM and stylus profilometer principles; forces as small as 10⁻¹⁸ N; atomic-scale insulator surfaces; lateral about 30 Å, vertical below 1 Å). — https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.56.930
2. Christoph Gerber curriculum vitae, University of Basel (titular professor em.; IBM 1966–2004; STM/AFM co-inventor; 180+ papers; 2016 Kavli; 2023 Einstein Award; 2024 Citation Laureate; APS/WTN/IOP Fellow). — https://cantileversensors.unibas.ch/ChGerber/CV.html
3. Clarivate: Citation Laureates 2024 — Physics, Christoph Gerber, University of Basel, "for invention and application of atomic force microscopy". — https://ir.clarivate.com/news-events/press-releases/news-details/2024/Clarivate-Reveals-Citation-Laureates-2024/default.aspx
4. The Kavli Prize: Christoph Gerber autobiography (joined IBM research lab in 1966; collaboration with Rohrer; STM and AFM experience). — https://www.kavliprize.org/christoph-gerber-autobiography
5. University of Basel, Swiss Nanoscience Institute: "Christoph Gerber — a life devoted to the nanosciences" (shared the 2016 Kavli Prize in Nanoscience with Binnig and Quate; 2012 *Nature* Lifetime Achievement Award). — https://nanoscience.unibas.ch/en/news/details/christoph-gerber-ein-leben-fuer-die-nanowissenschaften/
6. Nature Nanotechnology editorial retrospective (2016): the AFM was introduced by Binnig, Quate and Gerber in March 1986; the STM came five years earlier; AFM atomic resolution took about 8 more years. — https://www.nature.com/articles/nnano.2016.64
7. Gerber et al. review: "Atomic force microscopy from nanoscale imaging to holistic exploration" (cantilever force detection; environments from ultrahigh vacuum to physiological liquids; semiconductor metrology and multimodal characterization). — https://www.cantileversensors.unibas.ch/ChGerber/Publications_files/s42254-026-00956-3.pdf

## Repository Structure

- README.md: Chinese summary (this file's counterpart).
- README.en.md: English summary, section-aligned with the Chinese version.
- Topic.lean: Lean 4 open-problem stub (namespace NobelDaily; candidateStatement and theorem candidate, sorry as the open goal).
- lakefile.toml: Lake project configuration, with defaultTargets and lean_lib named NobelDaily.
- lean-toolchain: pinned toolchain version leanprover/lean4:v4.37.0-rc1.
- .gitignore: ignores the .lake build directory, olean/ilean intermediate files and lake-manifest.json.
- CHANGELOG.md: version changelog (bilingual).

## License

The code and documentation in this repository are licensed under Apache-2.0; copyright of the books and papers listed in References remains with their authors and publishers.
