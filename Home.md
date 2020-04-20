# Introduction

Welcome to the 'dorem' R-Package wiki! This wiki will house some of the long-form content including underlying theory, rationale and description of methods used within the construction of the 'dorem' (**DO**se-**RE**sponse **M**odelling) R package. This package is for practitioner and researchers in the sport science and associated fields (strength and conditioning, physiotherapy, kinesiology, physiology).

# Background

There is little use of mathematical Fitness-Fatigue Models in real world practical sport science environments. This lack of uptake is primarily due to:

1. Narrow visibility of FFM research (e.g. highly technical work published in computing/mathematical journals)
2. No rigorous evaluation of model validity due to the limited volume and quality of empirical data that has been used to test existing models (i.e. no wide-case validation)
3. A lack of simple-to-use tools and software for practitioners and researchers to pilot, implement and test existing models using **their own data**.

Initially, the idea for an R package to assist with fitting and evaluating Fitness-Fatigue models was conceived during conversations between Mladen Jovanovic, Ben Stephens-Hemingway and Paul Swinton. Ben had been looking for a way to put together various FFM implementations in a simple to use tool that would allow practitioners to evaluate the utility of these models using their own data (and thus address point 2 above). Mladen quickly suggested the hard-hat package framework would be perfect for this, and that it would also allow us to create a more general modelling framework for sport scientists. Shortly the idea came very quickly to life and the package was in early development, with Mladen spearheading the code for the package framework and Ben providing contribution through supplementary code for extensions (more complex models) and experience in optimisation/analysis methods. The current thinking is that the package should have a number of 'qualities', including (but not limited to):

* Expandable - When new models arise and old models fall
* Timeless - Doesn't lose utility if a single model or implementation needs to be thrown away
* Simple to use - Single line methods to fit even complex models, intuitive control structures
* Open-Source - Researchers and practitioners can contribute to the project and provide their own models for rapid validation and testing


Researchers need to meet practitioners half way, particularly when practitioner data may offer significant chances for rapid and community validation of new and existing models, in turn clearing out the 'junk' and making room for the 'potentially useful'. This is fundamentally what this package aims to achieve.