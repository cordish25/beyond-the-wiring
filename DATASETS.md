# Datasets

This project uses only publicly released electron microscopy (EM) data.
Licenses were checked on 6 December 2026. Always confirm the current terms
on each owner's page before using a dataset, and cite it as its owners ask.

| Dataset | Species and region | License | Derived labels and models allowed? |
|---|---|---|---|
| H01 | Human cortex | CC BY 4.0 | Yes, with credit |
| MICrONS cubic millimeter | Mouse visual cortex | CC BY 4.0 | Yes, with credit |
| Hemibrain | Fly central brain | CC BY 4.0 | Yes, with credit |
| MANC | Fly ventral nerve cord | CC BY 4.0 | Yes, with credit |
| Male CNS | Fly central nervous system | CC BY 4.0 | Yes, with credit |
| FlyWire (FAFB) | Fly brain | CC BY-NC 4.0 | Yes, non-commercial only |
| Fish1 | Larval zebrafish brain | Not stated | Not used until a license is confirmed |

## How to cite each dataset

Check each owner's page for the exact citation they request.

### H01 (human cortex)
- Data and license: https://h01-release.storage.googleapis.com/data.html
- Paper: Shapson-Coe et al., "A petavoxel fragment of human cerebral cortex
  reconstructed at nanoscale resolution," Science 384(6696): eadk4858 (2024).
  https://doi.org/10.1126/science.adk4858

### MICrONS cubic millimeter (mouse visual cortex)
- Data: https://www.microns-explorer.org/cortical-mm3
- Terms: https://www.microns-explorer.org/terms-and-conditions
- Citation policy: https://www.microns-explorer.org/citation-policy
- Paper: The MICrONS Consortium et al., "Functional connectomics spanning
  multiple areas of mouse visual cortex," Nature 640(8058): 435–447 (2025).
  https://doi.org/10.1038/s41586-025-08790-w
- Any website that uses the data must link to www.microns-explorer.org.

### Hemibrain (fly central brain)
- Data and license: https://www.janelia.org/project-team/flyem/hemibrain
- Paper: Scheffer et al., "A connectome and analysis of the adult Drosophila
  central brain," eLife 9: e57443 (2020).
  https://doi.org/10.7554/eLife.57443

### MANC (fly ventral nerve cord)
- Data and license: https://www.janelia.org/manc-connectome
- Main paper: Takemura et al., "A connectome of the male Drosophila ventral
  nerve cord," eLife (2024). https://elifesciences.org/reviewed-preprints/97769
- Companion papers listed on the MANC page:
  - Marin et al., "Systematic annotation of a complete adult male
    Drosophila nerve cord connectome reveals principles of functional
    organisation," eLife (2024).
    https://elifesciences.org/reviewed-preprints/97766
  - Cheong et al., "Organization of circuits linking descending input to
    motor output in the Drosophila Male Adult Nerve Cord connectome," eLife.
    https://elifesciences.org/articles/96084
    (Earlier preprint title: "Transforming descending input into behavior.")

### Male CNS (fly central nervous system)
- Data and license: https://male-cns.janelia.org/download/
- Paper: Berg et al., "Sexual dimorphism in the complete connectome of the
  Drosophila male central nervous system," Cell 189(18) (2026).
  https://doi.org/10.1016/j.cell.2026.08.015

### FlyWire (fly brain, FAFB)
- Principles and license: https://edit.flywire.ai/principles
- Citation guidelines: https://flywire.ai/guidelines
- Paper: Dorkenwald et al., "Neuronal wiring diagram of an adult brain,"
  Nature 634: 124–138 (2024). https://doi.org/10.1038/s41586-024-07558-y
- Companion paper, which FlyWire asks to be cited alongside: Schlegel et
  al., "Whole-brain annotation and multi-connectome cell typing of
  Drosophila," Nature 634: 139–152 (2024).
  https://doi.org/10.1038/s41586-024-07686-5
- Using FlyWire's cell-type annotations also means citing the papers listed
  in https://github.com/flyconnectome/flywire_annotations
- The underlying FAFB images: Zheng et al., "A complete electron microscopy
  volume of the brain of adult Drosophila melanogaster," Cell 174(3):
  730–743 (2018). https://doi.org/10.1016/j.cell.2018.06.019
  Also CC BY-NC 4.0.
- Anything derived from FlyWire data inherits the non-commercial restriction.

### Fish1 (larval zebrafish)
- Release page: https://fish1-release.storage.googleapis.com/paper.html
- No license is stated. This project will not use Fish1 until the authors
  confirm its terms.

## What this project releases

Labels and models derived from CC BY 4.0 data will be released under
CC BY 4.0, crediting the source dataset. Anything derived from FlyWire will
carry its non-commercial terms.

## Adding a new dataset

Before a new public dataset is added here:
1. Find its license or terms of use on the owner's own page.
2. Confirm it allows training models and releasing derived labels.
3. Record the license, link and required citation in this file.
