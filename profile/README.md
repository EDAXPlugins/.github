# EDAXPlugins

Official plugin ecosystem for **[EDAXAI](https://github.com/EDAXAI)** (`EDAX-PCBX`, `EDAX-ANALOGX`, `EDAX-CADX`).

`EDAXPlugins` decouples domain solvers, circuit simulator runners, and external tool integrations from the core SDKs (`spt-*`, `industrial-common`, `eda-engine`, `eda-core`, `industrial-ui`) and product repositories.

---

## Plugin Catalog

### Circuit Simulation Runners
Static runner plugins registering with `SimulatorRunnerFactory`:

| Repository | Local Dir | CMake Target | Description |
| --- | --- | --- | --- |
| `edax-plugin-ngspice` | `plugins/ngspice` | `edax_plugin_ngspice` | Ngspice SPICE simulator runner |
| `edax-plugin-xyce` | `plugins/xyce` | `edax_plugin_xyce` | Xyce parallel circuit simulator runner |
| `edax-plugin-hspice` | `plugins/hspice` | `edax_plugin_hspice` | HSPICE-compatible simulator runner |

### Placement & Routing Solvers
Standalone solver executables invoked by `EDAX-PCBX` and `EDAX-ANALOGX`:

| Repository | Local Dir | CMake Target | Description |
| --- | --- | --- | --- |
| `edax-plugin-schematic-placement` | `plugins/schematic_placement` | `edax_schematic_auto_placement` | Schematic auto-placement solver |
| `edax-plugin-schematic-routing` | `plugins/schematic_routing` | `edax_schematic_auto_routing` | Schematic orthogonal auto-routing solver |
| `edax-plugin-pcb-placement` | `plugins/pcb_placement` | `edax_pcb_auto_placement` | PCB auto-placement solver |
| `edax-plugin-pcb-routing` | `plugins/pcb_routing` | `edax_pcb_auto_routing` | PCB auto-routing solver |

### Waveform & Visualization

| Repository | Local Dir | Description |
| --- | --- | --- |
| `edax-plugin-gtkview` | `plugins/gtkview` | Waveform viewer integration |

---

## Workspace & Build Integration

In a standard `EDAXAI` workspace, all accessible `EDAXPlugins/edax-plugin-*` repositories are synced into a single shared `plugins/` directory via `./sync_repos.sh`:

```text
EDAXAI/
├── EDAX-ANALOGX/
├── EDAX-PCBX/
├── EDAX-CADX/
├── plugins/
│   ├── hspice/
│   ├── ngspice/
│   ├── pcb_placement/
│   ├── pcb_routing/
│   ├── schematic_placement/
│   ├── schematic_routing/
│   ├── xyce/
│   └── gtkview/
└── sync_repos.sh
```

Product repositories resolve plugins through `dependencies/plugin-overrides.cmake` (`_edax_plugin_dep`) in priority order:
1. `${EDAX_LOCAL_PLUGIN_ROOT}/<plugin_name>`
2. `${CMAKE_CURRENT_SOURCE_DIR}/plugins/<plugin_name>`
3. `${CMAKE_CURRENT_SOURCE_DIR}/../plugins/<plugin_name>`

---

## Plugin Development Conventions

- **Unidirectional Dependency**: Plugins consume stable SDK interfaces (`spt-release`, `industrial-common-release`, `eda-core-release`, `industrial-ui-release`) and never modify `eda-core` or product repositories in reverse.
- **Self-Contained Packaging**: Each plugin includes a `manifest.json`, CMake build definition, resources, and standalone tests.
