# Beyond the Wiring
Open machine learning for mapping what brain cells hold

> Status: planning. Code and models will be added as they are cleared for release.

## Why
[2–3 sentences in your words: AI now maps how neurons connect,
but there are few open tools for what's inside each cell.]

## What this project will do
- Detect organelles in large public electron microscopy volumes:
  nuclei, cell bodies, mitochondria, synaptic vesicle clouds
- Later: [the further structures you want, e.g. ER/Golgi, lysosomes,
  dense-core vesicles, myelin]
- Build per-cell organelle profiles and test whether they reveal cell types
- Report measured error rates for every label
- Help quantify the accuracy of AI-built connectomes: for example, a cell
  with two nuclei points to a merge error, and synapses with no vesicles
  nearby point to false detections

## Datasets
| Dataset | Species | License | Link |
|---|---|---|---|
| H01 | Human cortex | CC BY 4.0 | https://h01-release.storage.googleapis.com/data.html |
| MICrONS cubic mm | Mouse visual cortex | CC BY 4.0 | https://www.microns-explorer.org/cortical-mm3 |
| Hemibrain | Fly | CC BY 4.0 | https://www.janelia.org/project-team/flyem/hemibrain |
| MANC | Fly nerve cord | CC BY 4.0 | https://www.janelia.org/manc-connectome |
| Male CNS | Fly | CC BY 4.0 | https://male-cns.janelia.org/ |
| FlyWire | Fly brain | CC BY-NC 4.0 | https://flywire.ai/ |

Cite each dataset as its owners ask. [Add Fish1 once its license is confirmed.]

## Planned tools
Written fresh for this project and released as they are built. None are
posted yet.

| Tool | What it will do |
|---|---|
| Labelling tool | Paint ground truth for each organelle in Neuroglancer |
| Training scripts | Train U-Net detectors with an object-boundary output |
| Decoding scripts | Turn model output into separate objects, tuned on held-out data |
| Evaluation scripts | Score detectors on held-out regions, with a multi-seed noise floor |
| Blind review page | Let reviewers judge random samples without knowing the source |
| Export scripts | Write results as Neuroglancer layers and per-cell tables |

## How results will be tested
[Your words: hand-labelled ground truth, held-out regions,
blind review, an optional second reviewer checking a sample.]

## Roadmap
- [ ] Hand-label H01 ground truth across cortical layers
- [ ] First release: code, weights and labels for four organelles
- [ ] Adapt to a public mouse volume, with its own test
- [ ] Add a new structure chosen by research demand: the one most
      requested by collaborating students and labs
- [ ] Per-cell organelle profiles, tutorial, review tool

## For students and labs
[How people can use it, ask for a new organelle type,
or contribute labels.]

## About
Christopher Ordish, connectomics researcher with 15+ years of
experience in EM reconstruction and ground truth for machine learning.
[One line on your background, and LinkedIn.]

## License
Code is released under the Apache License 2.0 (see [LICENSE](LICENSE)).
Labels and models will be released under CC BY 4.0, crediting each source
dataset (see [DATASETS.md](DATASETS.md)).
