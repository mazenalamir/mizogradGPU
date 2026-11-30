# implementing mizoGrad stochastic optimization problem's solver in GPU on a use case

This repository contains a jupyter notebook that implements a google-cola GPU-compatible version of `mizoGrad`. The serial version of `mizoGrad` is available via `pip install mizograd`. 

The original serial `mizograd` is described in details in the project [home page](https://www.mazenalamir.fr/mizoGrad/)

The way the parallel version is derived from the serial original version is described in the [pdf file](mizograd_stoch_gpu.pdf). 

## Citation 

If you use this work, please cite it as follows.

### Serial original version 

```bibtex
@inproceedings{AlamirPorto2026,
  author    = {Alamir, M.},
  title     = {A unified efficient gradient-based heuristic for box-constrained expectation-related and risk-averse stochastic optimization},
  booktitle = {Proceedings of IEEE Interntional Conference on Systems and Control},
  year      = {2026},
}
```

### Parallel modified version 

```bibtex
@unpublished{AlamirHalStochasticMizoGrad,
  author = {M. Alamir},
  title  = {Parallel implementation of a unified stochastic optimization algorithm},
  year   = {2026},
  note   = {HAL preprint, hal-05888641},
  url    = {https://hal.science/hal-hal-05888641}
}
```

