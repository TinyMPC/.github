# TinyMPC - Accelerated and Compressed Model-Predictive Control

TinyMPC is an optimization solver designed for convex model-predictive control, 
offering high speed and a minimal memory footprint. 
Implemented in pure C/C++, it carries the MIT license and can be compiled into an embedded solver,
making it particularly well-suited for control and robotics applications. 
Additionally, TinyMPC provides interactive interfaces for seamless integration with high-level languages such as Python, Julia, and Matlab.

[Documentation](https://tinympc.org/) · [Get started](https://tinympc.org/get-started/installation/) · [Discussions](https://github.com/orgs/TinyMPC/discussions)

## Repositories

| Component | Repository |
| --- | --- |
| Core solver | [TinyMPC (C++)](https://github.com/TinyMPC/TinyMPC) |
| Language interfaces | [Python](https://github.com/TinyMPC/tinympc-python) · [MATLAB](https://github.com/TinyMPC/tinympc-matlab) · [Julia](https://github.com/TinyMPC/tinympc-julia) |
| Hardware | [TinyMPC on Crazyflie](https://github.com/TinyMPC/tinympc-crazyflie) |
| Simulation | [MuJoCo](https://github.com/TinyMPC/tinympc-mujoco) |
| Benchmarks | [Microcontroller solver benchmarks](https://github.com/RoboticExplorationLab/mcu-solver-benchmarks) |

## Citing TinyMPC

If you use TinyMPC in an academic work, please cite the relevant papers:

```
@inproceedings{tinympc,
      title={TinyMPC: Model-Predictive Control on Resource-Constrained Microcontrollers}, 
      author={Khai Nguyen and Sam Schoedel and Anoushka Alavilli and Brian Plancher and Zachary Manchester},
      booktitle={IEEE International Conference on Robotics and Automation (ICRA)},
      year={2024},
}
```
```
@inproceedings{tinympc-adaptive,
      title={Robust and Efficient Embedded Convex Optimization through First-Order Adaptive Caching}, 
      author={Ishaan Mahajan and Brian Plancher},
      booktitle={IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)},
      year={2025},
}
```
```
@inproceedings{conic-tinympc,
      title={Code Generation and Conic Constraints for Model-Predictive Control on Microcontrollers with Conic-TinyMPC}, 
      author={Ishaan Mahajan and Khai Nguyen and Sam Schoedel and Elakhya Nedumaran and Moises Mata and Brian Plancher and Zachary Manchester},
      booktitle={IEEE International Conference on Robotics and Automation (ICRA)},
      year={2026},
}
```

This project was conducted within the [Robotic Exploration Lab](https://roboticexplorationlab.org/), at Carnegie Mellon University.
