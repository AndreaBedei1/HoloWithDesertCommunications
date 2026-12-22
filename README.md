# HoloOcean–DESERT

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25526109.svg)](https://doi.org/10.5281/zenodo.25526109)
[![Tests](https://github.com/AndreaBedei1/HoloWithDesertCommunications/actions/workflows/tests.yml/badge.svg?branch=master)](https://github.com/AndreaBedei1/HoloWithDesertCommunications/actions/workflows/tests.yml)
![Python](https://img.shields.io/badge/python-3.10%E2%80%933.12-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![DESERT](https://img.shields.io/badge/DESERT%20Underwater-4.0-informational)
![HoloOcean](https://img.shields.io/badge/HoloOcean-2.3-informational)

**Simulate how underwater vehicles talk to each other while they move.**

HoloOcean–DESERT connects two established simulators:
[HoloOcean](https://byu-holoocean.github.io/holoocean-docs/), which moves the
vehicles in a realistic underwater world, and
[DESERT Underwater](https://desert-underwater.dei.unipd.it/), which simulates
the underwater network: acoustic, optical and electromagnetic links,
interference, access protocols and routing. The two run on one shared clock, so
every message travels between the vehicles' real positions at the moment it is
sent and received.

You can use it from Python, attach it to a HoloOcean program you already have,
or explore it through a web laboratory in your browser.

![Simulation view](docs/images/dashboard-simulation.png)

## What you can do

- **Exchange messages between vehicles** and see which ones arrive, when, and
  why the others were lost.
- **Compare network set-ups**: access protocols (ALOHA, CSMA, TDMA and others),
  routing (static, flooding, SUN, position-based), acoustic, optical or
  electromagnetic links, and vehicles with several interfaces.
- **Measure distances between vehicles** with the ranging protocols of DESERT.
- **Keep control of your vehicles**: the library only adds communication to
  your HoloOcean mission; it never drives the vehicles for you.
- **Run without vehicles** when you only need the network, with fixed node
  positions.
- **Repeat and share results**: every run records its configuration, the exact
  engine used and every network event, and can be exported as a ZIP file.

All network behaviour comes from DESERT itself; nothing is re-implemented or
approximated in Python.

## How it works

```
 your program  or  web laboratory
          │
          ▼
   holo_desert (Python)  ── one clock, messages, results
     │                               │
     ▼                               ▼
 HoloOcean 2.3                 DESERT Underwater 4.0
 vehicles and physics          network simulation (in Docker)
```

At each simulation step the vehicles' positions are passed to DESERT, the
messages waiting to be sent are handed over, and DESERT advances to the same
moment in time. Messages that arrive are returned to your program with the time
at which they were received.

## Installation

### Requirements

- Python 3.10, 3.11 or 3.12.
- [Docker](https://www.docker.com/) (Docker Desktop on Windows, Docker Engine on
  Linux). DESERT runs inside a container, so it does not need to be installed
  separately. The first build downloads about 1.4 GB.
- For simulations with vehicles: HoloOcean 2.3.0 with its Ocean world and a GPU
  that can run it. Simulations with vehicles have been tested on Windows 11;
  on Ubuntu 24.04 installation and tests are verified, rendering is not.

### Install

```bash
git clone https://github.com/AndreaBedei1/HoloWithDesertCommunications.git
cd HoloWithDesertCommunications
python -m venv .venv
```

Then, on Windows (PowerShell):

```powershell
.venv\Scripts\pip install -e ".[dashboard]"
.venv\Scripts\holo-desert engine up      # builds and starts the DESERT engine
.venv\Scripts\holo-desert doctor         # checks that everything is in place
```

or on Linux:

```bash
.venv/bin/pip install -e ".[dashboard]"
.venv/bin/holo-desert engine up
.venv/bin/holo-desert doctor
```

`[dashboard]` adds the web laboratory; leave it out if you only need the Python
library. To install HoloOcean as well, use the guided set-up scripts
`scripts/setup.ps1` (Windows) or `scripts/setup.sh` (Ubuntu).

To use the library from another project:

```bash
pip install "holoocean-desert @ git+https://github.com/AndreaBedei1/HoloWithDesertCommunications.git@v1.2.0"
```

Details, ports and fixes for common problems: [installation](docs/installation.md)
and [troubleshooting](docs/troubleshooting.md).

## First steps

### Try a ready-made scenario

```bash
holo-desert examples            # lists the bundled scenarios
holo-desert run e01_chat        # runs one of them
holo-desert dashboard           # opens the web laboratory at http://127.0.0.1:8000
```

### Send a message between two nodes

```python
from holo_desert import NetworkSession, Scenario, NodeConfig, Network

scenario = Scenario(
    name="hello", description="two nodes, TDMA",
    nodes=[NodeConfig(id="auv_01", position=(0, 0, -20)),
           NodeConfig(id="auv_02", position=(40, 0, -20))],
    network=Network.model_validate({"mac": {"protocol": "tdma"}}))

with NetworkSession(scenario) as net:
    net.node("auv_02").on_receive(lambda d: print(d.network_time, d.message.json()))
    net.node("auv_01").send_json("auv_02", {"cmd": "surface"})
    net.run_until(10)               # seconds of simulated time
```

### Add communication to your HoloOcean mission

```python
link = HoloOceanLink(net, {"leader": "auv_01", "follower": "auv_02"}, ticks_per_sec=30)
link.attach(env.reset())
while mission_running:
    env.act("leader", command)      # you keep control of the vehicles
    link.sync(env.tick())           # the network advances with the same step
```

More complete programs are in [`examples/`](examples), and the
[API guide](docs/api.md) explains every class and option.

## Web laboratory

The laboratory lets you choose a scenario, watch vehicles and messages on a
map live or replay them afterwards at the speed you choose, follow the life of
each message hop by hop, and compare runs. Its Network
Designer configures the network from menus, with an explanation for every
parameter. See the [dashboard guide](docs/dashboard.md).

| | |
|---|---|
| ![Scenarios](docs/images/dashboard-scenarios.png) | ![Message inspector](docs/images/dashboard-messages.png) |
| ![Analysis](docs/images/dashboard-analysis.png) | ![Network Designer](docs/images/network-designer.png) |

## Bundled scenarios

| ID | What it shows |
|---|---|
| `e01_chat` | request and reply between two vehicles |
| `e02_multi_node` | four vehicles sharing one channel |
| `e03_mobility` | messages lost and recovered as vehicles move apart and back |
| `e04_congestion` | queues and interference under heavy traffic |
| `e05_multihop` | a relay that forwards messages the direct link cannot carry |
| `e06_coordination` | vehicles that wait or proceed according to received heartbeats |
| `e07_ranging_tokenbus` | distance estimates between three vehicles |
| `e08_woss` | sound propagation computed with Bellhop |
| `e09_sun_convergecast` | automatic route discovery towards a sink |

You can also write your own scenarios in YAML or edit them in the laboratory:
see [scenarios](docs/scenarios.md) and the
[configuration reference](docs/stack-configuration.md).

## Documentation

| Guide | Content |
|---|---|
| [Installation](docs/installation.md) | requirements, Windows and Linux set-up, engine image |
| [API](docs/api.md) | Python classes, timing model, callbacks |
| [Scenarios](docs/scenarios.md) · [Configuration](docs/stack-configuration.md) | scenario files and network options |
| [Dashboard](docs/dashboard.md) | the web laboratory |
| [Capabilities](docs/capabilities.md) · [Limitations](docs/limitations.md) | what is supported and what is not modelled |
| [Results and reproducibility](docs/telemetry-and-reproducibility.md) · [Reproducing runs](docs/reproducibility.md) | what each run records and how to repeat it |
| [Developer guide](docs/developer-guide.md) · [Troubleshooting](docs/troubleshooting.md) | internals, tests, common problems |

## Limitations

The models are those of DESERT and are not calibrated against a specific modem
or sea trial. HoloOcean obstacles and seabed do not affect sound propagation,
application messages are sent to one recipient at a time, and the optical and
electromagnetic links are experimental. The full list is in
[limitations](docs/limitations.md).

## Citation

If you use this software, please cite it using the metadata in
[`CITATION.cff`](CITATION.cff) (GitHub shows them under "Cite this
repository"); release 1.2.0 is archived at Zenodo,
[doi:10.5281/zenodo.25526110](https://doi.org/10.5281/zenodo.25526110), together with HoloOcean (Potokar et al., ICRA 2022) and DESERT
Underwater (Campagnaro et al., UComms 2016).

## Licence

HoloOcean–DESERT is released under the [MIT licence](LICENSE).
HoloOcean, DESERT Underwater, NS-MIRACLE and WOSS are separate projects with
their own licences; they are installed separately and not redistributed here.

## Author

Andrea Bedei, University of Bologna
([ORCID 0009-0006-0359-2269](https://orcid.org/0009-0006-0359-2269)).
