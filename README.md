<a href="https://bamicallef35-netizen.github.io/heterarchy/"><img src="media/circle.svg" width="100%" alt="A over B. B over C. C over A. Three relays in a circle, each switched off by the one before it, lighting in turn."></a>

### Ben Micallef

I build things that steer themselves: robot firmware, buildings, games. Each feeds what it has just done back into what it does next, the loop Norbert Wiener found in animals and machines alike. For robots that means embedded Rust and C++ on cheap current hardware, running without GPS or a network link.

The circle above is a real circuit. Three relays, each switched off by the one before it, have no setting that suits them all, so they chase each other without end. It turned up in the control system of my own house design, where one change of wiring settles it. Most of what follows runs live in your browser. Press a picture.

## A house with nothing on top

<a href="https://bamicallef35-netizen.github.io/heterarchy/"><img src="media/heterarchy.jpg" width="100%" alt="The court of the circle house at dusk"></a>

**[heterarchy](https://github.com/bamicallef35-netizen/heterarchy)**: three desert houses, their furniture and their grounds, built on Warren McCulloch's circle of 1945. Three beams each end on the side of the next. Three batteries share power by voltage alone. Three relay loops each override one other. [Pull the levers](https://bamicallef35-netizen.github.io/heterarchy/) and the houses move. Blender models, 232 pages of drawings and specification, and all the renders are in the repository.

<img src="media/heterarchy-houses.jpg" width="100%" alt="The circle house, the rectangle-triangle house and the tent house">

## Machines that correct themselves

| <a href="https://bamicallef35-netizen.github.io/motion-control/"><img src="media/motion-control.webp" alt="A cart recovering a leaning pole"></a> | <a href="https://bamicallef35-netizen.github.io/motion-planning/"><img src="media/motion-planning.webp" alt="Three planners crossing five random maps"></a> |
|---|---|
| **[motion-control](https://github.com/bamicallef35-netizen/motion-control)**: PID, LQR, a box-constrained MPC and pure pursuit in `no_std` Rust. [Push the pole](https://bamicallef35-netizen.github.io/motion-control/) | **[motion-planning](https://github.com/bamicallef35-netizen/motion-planning)**: A\*, Hybrid-A\* and RRT\* on one bit-packed grid, in `no_std` Rust. [Paint a map](https://bamicallef35-netizen.github.io/motion-planning/) |

**[robot-localization](https://github.com/bamicallef35-netizen/robot-localization)** tells a robot where it is without GPS: EKF and UKF in `no_std` Rust, with a consistency test over 50 seeded runs. [See it track](https://bamicallef35-netizen.github.io/robot-localization/)

## Machines with a world of their own

| <a href="https://bamicallef35-netizen.github.io/umwelt-engine/"><img src="media/umwelt-engine.webp" alt="Four sensor channels turning into signs"></a> | <a href="https://bamicallef35-netizen.github.io/grey-walter-tortoise/"><img src="media/grey-walter-tortoise.webp" alt="Two tortoises finding each other by their lamps"></a> |
|---|---|
| **[umwelt-engine](https://github.com/bamicallef35-netizen/umwelt-engine)**: a `no_std` Rust runtime with zero `unsafe` that turns raw sensor streams into compact typed signs and shares them between robots over a mesh. [Live](https://bamicallef35-netizen.github.io/umwelt-engine/), and [logged on a NUCLEO-F446RE board](https://bamicallef35-netizen.github.io/umwelt-engine/hardware/) | **[grey-walter-tortoise](https://github.com/bamicallef35-netizen/grey-walter-tortoise)**: W. Grey Walter's 1949 tortoise as heap-free C++ firmware, kept identical to its simulation by a parity test. [Let two of them meet](https://bamicallef35-netizen.github.io/grey-walter-tortoise/) |

**[responsive-devices](https://github.com/bamicallef35-netizen/responsive-devices)** proposes six speculative machines and eight keyring senses, each with a parts list. **[offline-edge-node](https://github.com/bamicallef35-netizen/offline-edge-node)** runs chat, retrieval and vision with the network blocked.

## Order with no one in charge

| <a href="https://bamicallef35-netizen.github.io/viab/"><img src="media/viab.webp" alt="Agents building a mass around voids, one block at a time"></a> | <a href="https://bamicallef35-netizen.github.io/colloquy/"><img src="media/colloquy.webp" alt="Five agents exchanging signals in a ring"></a> |
|---|---|
| **[viab](https://github.com/bamicallef35-netizen/viab)**: agents build by reading only the marks others leave, after the TERMES robots and R&Sie(n). [Watch it grow](https://bamicallef35-netizen.github.io/viab/) | **[colloquy](https://github.com/bamicallef35-netizen/colloquy)**: Gordon Pask's conversational machines. Repeat yourself and they get bored. [Say something](https://bamicallef35-netizen.github.io/colloquy/) |

**[viable-system-model](https://github.com/bamicallef35-netizen/viable-system-model)** is Stafford Beer's model of an organisation as a typed, tested Python library.

## Buildings and worlds that follow a procedure

| <a href="https://bamicallef35-netizen.github.io/cybernetic-meadow/"><img src="media/cybernetic-meadow.jpg" alt="The title screen of Cybernetic Meadow"></a> | <a href="https://protocole-cad.vercel.app"><img src="media/protocole-cad.jpg" alt="Protocole, a CAD tool in the browser"></a> |
|---|---|
| **[cybernetic-meadow](https://github.com/bamicallef35-netizen/cybernetic-meadow)**: a construction and ecology game where machines and living things adjust to each other. [Play](https://bamicallef35-netizen.github.io/cybernetic-meadow/) | **[protocole-cad](https://github.com/bamicallef35-netizen/protocole-cad)**: CAD for speculative objects that can still be built, after François Roche. [Open it](https://protocole-cad.vercel.app) |

**[programmed-wall](https://github.com/bamicallef35-netizen/programmed-wall)** lays bricks as a robot would, after Gramazio Kohler. **[form-finding](https://github.com/bamicallef35-netizen/form-finding)** hangs a net and turns it over into a vault. **[random-mode](https://github.com/bamicallef35-netizen/random-mode)** and **[humours](https://github.com/bamicallef35-netizen/humours)** generate architecture and draw their own sheets.

---

I'm a DPhil candidate at Oxford, writing on cybernetics and avant-garde language, after an MRes in architecture and digital theory at the Bartlett and a BA in philosophy and comparative literature at Berkeley.

[benmicallef-site.vercel.app](https://benmicallef-site.vercel.app) · bamicallef35@gmail.com
