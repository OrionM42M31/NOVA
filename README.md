# NOVA

Official implementation of the AAAI-27 paper:

> **NOVA: Neural Observation for Informative–Redundant View Auditing in Learning with Noisy Labels**
> Ruiyi Su, Yuanzhuo Xu, Pengfei Sun, Liwei Jing, Kejiang Xiao, Steve Drew, Xiaoguang Niu
> *Proceedings of the 41st AAAI Conference on Artificial Intelligence (AAAI-27), 2027*

📄 **Paper (extended version with technical appendix)**: [arXiv:2612.14176](https://arxiv.org/abs/2612.14176)

---

## Overview

Learning with noisy labels (LNL) largely relies on the early-learning effect, i.e., deep networks
fit clean and simple patterns before gradually memorizing noise. Existing methods exploit this
effect mainly at the classifier output (small-loss / high-confidence selection) or at the feature
representation layer (feature-based LNL), leaving the rest of the network unaudited.

NOVA turns this into a **neuron-/channel-level audit**:

1. **NNIP (Noisy-label Neuron Importance Propagation)** — extends neuron importance score
   propagation to noisy supervision, together with a conditional upper bound on the approximation
   error induced by noisy-label importance estimation under fixed layer-wise neuron budgets.
2. **Hierarchical monotone dynamic programming** — allocates layer-wise selection quotas so that
   neuron subsets are comparable across layers.
3. **Dual-view sample filtering** — an *informative-neuron* view and a *redundant-neuron* view are
   constructed alternately and used to separate clean from noisy samples.

## News

- **2026-12**: Extended version (with full proofs and pseudocode) is on [arXiv:2612.14176](https://arxiv.org/abs/2612.14176).
- **2026-12**: Accepted to AAAI-27 (Main Technical Track).

## Code release status

The paper is available; the code is being cleaned up and will be released here shortly.

- [x] Paper / technical appendix — [arXiv:2612.14176](https://arxiv.org/abs/2612.14176)
- [ ] Training & evaluation code
- [ ] Configs for CIFAR-10/100, WebVision, ILSVRC2012, Animal-10N, Clothing1M
- [ ] Pretrained checkpoints (if any)

## Installation

```bash
git clone https://github.com/OrionM42M31/NOVA.git
cd NOVA
pip install -r requirements.txt
```

> Placeholder — will be filled in together with the code release.

## Usage

> Placeholder — training / evaluation commands will be added with the code release.

## Citation

```bibtex
@inproceedings{su2027nova,
  title     = {NOVA: Neural Observation for Informative--Redundant View Auditing in Learning with Noisy Labels},
  author    = {Su, Ruiyi and Xu, Yuanzhuo and Sun, Pengfei and Jing, Liwei and Xiao, Kejiang and Drew, Steve and Niu, Xiaoguang},
  booktitle = {Proceedings of the 41st AAAI Conference on Artificial Intelligence (AAAI-27)},
  year      = {2027},
  eprint    = {2612.14176},
  archivePrefix = {arXiv}
}
```

## Contact

- Ruiyi Su — ruiyisu@whu.edu.cn
- Xiaoguang Niu (corresponding) — xgniu@whu.edu.cn

School of Computer Science, Wuhan University

## License

This project is released under the [MIT License](LICENSE).
