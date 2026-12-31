### Ben Micallef

I build small cybernetic machines that adapt to their environments with cheap current hardware. Here that means embedded Rust and C++ firmware for robots that have to keep working without GPS or a network link. Most of the projects below run live in the browser.

**[umwelt-engine](https://github.com/bamicallef35-netizen/umwelt-engine)**: a `no_std` Rust runtime with zero `unsafe` that cross-compiles to Cortex-M4F. It turns raw sensor streams into compact typed signs and shares them between robots over a mesh that needs no GPS or base station. It sits under a robot's control policy as its representation layer. It runs [in the browser](https://bamicallef35-netizen.github.io/umwelt-engine/) and has a logged run [on a NUCLEO-F446RE board](https://bamicallef35-netizen.github.io/umwelt-engine/hardware/).

**[robot-localization](https://github.com/bamicallef35-netizen/robot-localization)**: EKF and UKF pose estimation for a differential-drive robot without GPS, in `no_std` Rust, with a NEES consistency test over 50 seeded runs.

**[motion-planning](https://github.com/bamicallef35-netizen/motion-planning)**: A\*, Hybrid-A\* for a kinematic bicycle and RRT\* on one bit-packed occupancy grid, compiled to WebAssembly for a [live page](https://bamicallef35-netizen.github.io/motion-planning/) where you paint the map.

**[motion-control](https://github.com/bamicallef35-netizen/motion-control)**: PID, LQR, a box-constrained MPC and pure pursuit on a cart-pole and a unicycle, [balancing live in the browser](https://bamicallef35-netizen.github.io/motion-control/).

**[grey-walter-tortoise](https://github.com/bamicallef35-netizen/grey-walter-tortoise)**: W. Grey Walter's 1949 tortoise as heap-free C++ firmware, with a [browser simulation](https://bamicallef35-netizen.github.io/grey-walter-tortoise/) kept identical to the firmware by a parity test.

Smaller projects:

- [viab](https://github.com/bamicallef35-netizen/viab): stigmergic construction after the TERMES robots and R&Sie(n)
- [colloquy](https://github.com/bamicallef35-netizen/colloquy): Gordon Pask's conversational machines, in the browser
- [viable-system-model](https://github.com/bamicallef35-netizen/viable-system-model): Stafford Beer's VSM as a typed, tested Python library
- [offline-edge-node](https://github.com/bamicallef35-netizen/offline-edge-node): local chat, retrieval and vision with network access blocked at runtime
- [random-mode](https://github.com/bamicallef35-netizen/random-mode) and [humours](https://github.com/bamicallef35-netizen/humours): generative architecture after François Roche, exported as drawing sheets
- [responsive-devices](https://github.com/bamicallef35-netizen/responsive-devices): six speculative devices and eight keyring sensors, each with a parts list
- [programmed-wall](https://github.com/bamicallef35-netizen/programmed-wall) and [form-finding](https://github.com/bamicallef35-netizen/form-finding): a brick wall as a procedure a robot can execute, after Gramazio Kohler, and a hanging net relaxed to equilibrium then inverted to a vault
- [protocole-cad](https://github.com/bamicallef35-netizen/protocole-cad): a [browser CAD](https://protocole-cad.vercel.app) for speculative architectural objects that can be built, after François Roche
- [cybernetic-meadow](https://github.com/bamicallef35-netizen/cybernetic-meadow): a [construction and ecology game](https://bamicallef35-netizen.github.io/cybernetic-meadow/) where machines and living things adjust to each other

I'm a DPhil candidate at Oxford, writing on cybernetics and avant-garde language, after an MRes in architecture and digital theory at the Bartlett and a BA in philosophy and comparative literature at Berkeley.

[benmicallef-site.vercel.app](https://benmicallef-site.vercel.app) · bamicallef35@gmail.com
