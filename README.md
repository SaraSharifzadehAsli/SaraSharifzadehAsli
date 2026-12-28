# Sara Sharifzadeh

Software engineer working on machine learning and software testing. Three and a half years as a front-end engineer at Snappfood; BSc in Industrial Engineering, Sharif University of Technology (2022). Applying for a research master's, Fall 2027.

Each project below asks one question, compares against simple baselines, and reports its limits.

## Machine learning

| Project | Question | Main result |
|---|---|---|
| [retina-check](https://github.com/SaraSharifzadehAsli/retina-check) | Does a fine-tuned CNN beat simple baselines on retinal photographs, and do its Grad-CAM maps show what it uses? | ResNet-18 (PyTorch): quadratic weighted kappa 0.72, against 0.57 for a small CNN, in 5 of 5 seeds. The maps passed a weight-randomization check; a deletion check depended on the control. |
| [monotone-forecast-check](https://github.com/SaraSharifzadehAsli/monotone-forecast-check) | What does a decline constraint cost a small neural forecaster on 1,356 gas wells? | Mean squared error rose 17.5% on average, and the whole cost came from the tenth of wells whose production rose most later on. |
| [simulation-surrogate-check](https://github.com/SaraSharifzadehAsli/simulation-surrogate-check) | Can a cheap emulator pick the plans worth a full run in a workshop simulation? | Trained on 200 plans, a quadratic emulator's top 10 always held a near-best plan, with 1,500 runs instead of 100,000. |
| [road-crack-check](https://github.com/SaraSharifzadehAsli/road-crack-check) | How many labelled pavement patches does a crack classifier need, and do wall images transfer? | ResNet-18 (PyTorch): with 97 labelled patches and augmentation, balanced accuracy 0.97, against 0.99 with 9,680. A wall-trained model scored 0.98 on pavement, below a pavement model in every seed. |
| [midi-gpt-control-check](https://github.com/SaraSharifzadehAsli/midi-gpt-control-check) | Does MIDI-GPT give the polyphony you ask for? | Requests for 1 to 4 voices were met in 88% of pieces, for 5 or 6 voices in 30%. |
| [cis-trans-check](https://github.com/SaraSharifzadehAsli/cis-trans-check) | The same 200 bp DNA element in three cell types: how much of the change is the cell, and how much can a sequence model read? | On 53,988 ENCODE lentiMPRA elements, the same sequence agrees across cell types at r = 0.47 to 0.61, while replicates agree at 0.95 to 0.98. A k-mer ridge read the HepG2 minus K562 difference at r = 0.49, and 0.295 inside one source library. |

## Software testing and language models

| Project | Question | Main result |
|---|---|---|
| [two-readings](https://github.com/SaraSharifzadehAsli/two-readings) | When a doc comment can be read in two ways, which reading do model-written tests check? | 43 of 48 test files checked what the code did. In 25 files the model's notes named the other reading, yet in 19 of them the tests still checked the code. |
| [spec-lab](https://github.com/SaraSharifzadehAsli/spec-lab) | Do examples and property-based tests miss different bugs? | On 21 generated mutants, both suites caught 20, but not the same 20. |

Earlier front-end projects: [chart-lab](https://github.com/SaraSharifzadehAsli/chart-lab), [pagepulse](https://github.com/SaraSharifzadehAsli/pagepulse), [roomforge](https://github.com/SaraSharifzadehAsli/roomforge).

[LinkedIn](https://www.linkedin.com/in/sara-sharifzadeh/)
