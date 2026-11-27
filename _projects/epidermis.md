---
title: Multiscale agent-based modelling of the epidermis (PhD)
card_title: Multiscale modelling of the epidermis (PhD)
image: resources/epidermis_image.png
image_alt: ""
order: 4
status: completed
---

Thesis title: *Understanding the regulation of epidermal tissue structure by molecular and cellular processes using multi-scale models*.

Supervisors: Dr James Osborne and Prof. Edmund Crampin.

[Link to thesis](http://hdl.handle.net/11343/241286)

Mechanistic mathematical models allow us to investigate aspects of biological tissues and diseases that can be expensive, difficult, or impossible to investigate in vitro or in vivo. Multiscale models specifically can lead to a better understanding of how the interactions of processes at different spatial and temporal scales interact and influence tissue structure and dynamics. This was a key focus of my PhD: I investigated how mechanisms acting at cellular and subcellular scales regulated the thickness of the epidermis (the outermost layer of the skin). The developed multiscale model used an overlapping spheres multicellular tissue model, including a novel cellular mechanism to control division direction during proliferation, and a novel enzyme kinetics model for the subcellular interactions controlling desquamation, which is the degradation of adhesion between cells that results in loss of the cells from the top of the tissue. Balancing these processes of cell proliferation and loss produced a tissue model that was able to self-regulate its thickness.

Agent-based models, as opposed to continuum models, model each cell individually. The disadvantage of these models is their high computational requirement; however, the advantage is that different cells can be in different states, allowing investigations into heterogeneities in the system. The overlapping spheres approach models cells as spheres that interact both with each other and external stimuli, with the purpose of understanding their collective behaviour. The novel cellular model I developed during my PhD was a rotational force model, motivated by the experimentally observed regulation of division orientation in the skin. This model solved a modelling issue of erroneous loss of proliferative cells from the stem cell niche, which in the epidermis is the bottom-most layer of cells. Further details on this mechanism can be found in [this paper](https://www.sciencedirect.com/science/article/pii/S0022519321002265).

Subcellular models model processes occurring at subcellular spatial scales, such as protein interactions. I developed an enzyme kinetics model to model protein interactions for the degradation of the adhesion proteins between cells, which causes desquamation of the cells from the top of the tissue through external environmental forces. This model was based on interactions hypothesised in the experimental literature and was parameterised using in vitro data from the literature. Integrating this model into the multicellular model allowed me to investigate hypotheses on diseases related to excessive desquamation and analyse the effect of heterogeneity in protein levels released by the cells. The implementation and results of the subcellular and multiscale model can be found in [this paper](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1010368).

My model is built using the Chaste libraries. For more details I refer you to [https://www.cs.ox.ac.uk/chaste/](https://www.cs.ox.ac.uk/chaste/).
