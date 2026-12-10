# Beyond the Wiring
Open machine learning for mapping what brain cells hold

> Status: planning. Code and models will be added as they are cleared for release.

## Why
AI tools can now trace how every neuron in a piece of brain connects to
every other. But a wiring diagram doesn't show what's inside each cell: its
nucleus, mitochondria or synaptic vesicles. There are few open tools that
label these structures across whole datasets, and this project aims to
build them.

## What this project will do
- Detect organelles in large public electron microscopy volumes:
  nuclei, cell bodies, mitochondria, synaptic vesicle clouds
- Later: further structures chosen by what students and labs need, such
  as endoplasmic reticulum and Golgi, lysosomes, multivesicular bodies,
  dense-core vesicles and myelin
- Build per-cell organelle profiles and test whether they reveal cell types
- Report measured error rates for every label
- Help quantify the accuracy of AI-built connectomes: for example, a cell
  with two nuclei points to a merge error, and synapses with no vesicles
  nearby point to false detections

## Datasets
Only public datasets are used: H01 human cortex first, then the MICrONS
mouse volume and others. See [DATASETS.md](DATASETS.md) for licenses and
citations.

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
Every label is checked against ground truth I label by hand. Test regions
are held out from training and never used to tune the models. Detections
are judged in blind review, where the reviewer doesn't know which model
made them, and an optional second reviewer checks a sample. Each release
reports its measured error rates.

## Roadmap
- [ ] Hand-label H01 ground truth across cortical layers
- [ ] First release: code, weights and labels for four organelles
- [ ] Adapt to a public mouse volume, with its own test
- [ ] Add a new structure chosen by research demand: the one most
      requested by collaborating students and labs
- [ ] Per-cell organelle profiles, tutorial, review tool

## For students and labs
Use the labels and code freely under their licenses. To ask for a new
structure, or to work together on labelling one that matters to your
research, open an issue (see [CONTRIBUTING.md](CONTRIBUTING.md)). The
most-requested structure is added next.

## About
Christopher Ordish has worked in connectomics for over 15 years, building
and validating the Drosophila hemibrain and male nerve cord connectomes and
the ground truth used to train machine learning models.
[LinkedIn](https://www.linkedin.com/in/christopher-ordish-86514030)

## License
Code is released under the Apache License 2.0 (see [LICENSE](LICENSE)).
Labels and models will be released under CC BY 4.0, crediting each source
dataset (see [DATASETS.md](DATASETS.md)).
