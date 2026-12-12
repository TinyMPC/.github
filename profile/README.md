# TinyMPC - Accelerated and Compressed Model-Predictive Control

TinyMPC is an optimization solver designed for convex model-predictive control, 
offering high speed and a minimal memory footprint. 
Implemented in pure C/C++, it carries the MIT license and can be compiled into an embedded solver,
making it particularly well-suited for control and robotics applications. 
Additionally, TinyMPC provides interactive interfaces for seamless integration with high-level languages such as Python, Julia, and Matlab.

[Documentation](https://tinympc.org/) · [Get started](https://tinympc.org/get-started/installation/) · [Discussions](https://github.com/orgs/TinyMPC/discussions)

<p align="center">
  <a href="https://tinympc.org/#dynamic-obstacle-avoidance">
    <img src="media/dynamic-obstacle-avoidance.gif" width="648" alt="A Crazyflie avoiding a moving obstacle with TinyMPC, in free flight and constrained to the yz-plane" />
  </a><br>
  <em>Dynamic obstacle avoidance on a Crazyflie</em> · <a href="https://tinympc.org/#dynamic-obstacle-avoidance">Watch the full demo</a>
</p>

## Repositories

| Component | Repository |
| --- | --- |
| Core solver | [TinyMPC (C++)](https://github.com/TinyMPC/TinyMPC) |
| Language interfaces | [Python](https://github.com/TinyMPC/tinympc-python) · [MATLAB](https://github.com/TinyMPC/tinympc-matlab) · [Julia](https://github.com/TinyMPC/tinympc-julia) |
| Hardware | [TinyMPC on Crazyflie](https://github.com/TinyMPC/tinympc-crazyflie) |
| Simulation | [MuJoCo](https://github.com/TinyMPC/tinympc-mujoco) |
| Benchmarks | [Microcontroller solver benchmarks](https://github.com/RoboticExplorationLab/mcu-solver-benchmarks) |

## Citing TinyMPC

If you use TinyMPC in your research, please cite the relevant papers.

### TinyMPC (ICRA 2024)

```bibtex
@inproceedings{tinympc,
      title={TinyMPC: Model-Predictive Control on Resource-Constrained Microcontrollers}, 
      author={Khai Nguyen and Sam Schoedel and Anoushka Alavilli and Brian Plancher and Zachary Manchester},
      booktitle={IEEE International Conference on Robotics and Automation (ICRA)},
      year={2024},
}
```

### Adaptive caching (IROS 2025)

```bibtex
@inproceedings{tinympc-adaptive,
      title={Robust and Efficient Embedded Convex Optimization through First-Order Adaptive Caching}, 
      author={Ishaan Mahajan and Brian Plancher},
      booktitle={IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)},
      year={2025},
}
```

### Conic-TinyMPC (ICRA 2026)

```bibtex
@inproceedings{conic-tinympc,
      title={Code Generation and Conic Constraints for Model-Predictive Control on Microcontrollers with Conic-TinyMPC}, 
      author={Ishaan Mahajan and Khai Nguyen and Sam Schoedel and Elakhya Nedumaran and Moises Mata and Brian Plancher and Zachary Manchester},
      booktitle={IEEE International Conference on Robotics and Automation (ICRA)},
      year={2026},
}
```

### TinySDP (RSS 2026)

```bibtex
@inproceedings{tinysdp,
      title={{TinySDP}: Real Time Semidefinite Optimization for Certifiable and Agile Edge Robotics},
      author={Ishaan Mahajan and Jon Arrizabalaga and Andrea Grillo and Fausto Vega and James Anderson and Zachary Manchester and Brian Plancher},
      booktitle={Robotics: Science and Systems (RSS)},
      year={2026},
}
```

---

TinyMPC was originally developed at the [Robotic Exploration Lab (REx Lab)](https://roboticexplorationlab.org/). The [Accessible and Accelerated Robotics Lab (A²R Lab)](https://a2r-lab.org/) at Dartmouth College now maintains and develops the project.
