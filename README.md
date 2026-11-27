# AGV Mining Ontology

OWL ontology for the management of Automated Guided Vehicles (AGVs) in underground mines. Built with Protégé.

| | |
|---|---|
| **Degree** | MSc Robotics Engineering |
| **Course** | Artificial Intelligence, Università degli Studi di Genova (DIBRIS) |
| **Authors** | Joel Topulli, Stefania Germena |
| **Academic year** | 2025/2026 |

## Overview

The ontology models the domain knowledge that is necessary to manage AGVs in an underground mine. It defines the relations between vehicles, sites, zones, loads, tasks and infrastructure. A Description Logic (DL) reasoner uses these relations to classify AGVs and to find logical errors.

**Tools:** Protégé, OWL 2, HermiT or Pellet reasoner.

## Repository contents

| File | Content |
|---|---|
| `AGV_Ontology.rdf` | The ontology in RDF/XML format. Open it in Protégé. |
| `report.pdf` | Project report with the design rationale. |

## Ontology design

### Top-level classes

The ontology has 9 top-level classes. The 9 classes are disjoint: an individual cannot be a member of two of them.

| Class | Content |
|---|---|
| `AGV` | The vehicles. Size classes: Large, Medium, Small. |
| `Site` | Mine, Excavation Site, Metal Extraction Site, Disposal Site. |
| `Zone` | Loading, Dumping, Charging, Waiting, Restricted. |
| `Load` | Ore, Waste, Elements, Empty. |
| `Task` | Loading, Unloading, Transit, Reversing, Stopping, Charging. |
| `Infrastructure` | Tunnel, Level, Intersection, Steepness Gradient. |
| `Electronic_Components` | Camera, Sensors, MicroController, Lights, Speakers. |
| `AGV_Specifications` | Physical data of the AGV, for example wheel type. |
| `Load_Specifications` | Data of the load, for example weight from the onboard sensors. |

### Automatic size classification

The reasoner puts each AGV in a size class. It uses the payload, maximum speed and width of the AGV. You do not assign the size class manually.

| Class | Payload (kg) | Max. speed (m/s) | Width (m) |
|---|---|---|---|
| Large | 10,000 – 70,000 | 0.1 – 0.5 | ≥ 3.0 |
| Medium | 1,000 – 5,000 | ≤ 1.7 | ≤ 1.2 |
| Small | 200 – 500 | 0.5 – 1.0 | ≤ 1.0 |

### Property constraints

- **Functional:** `hasLoad`, `doingTask`, `in_Site`, `in_Zone`, `AGV_specif`. At a given time, an AGV has one load type, one task, one site and one zone.
- **Non-functional:** `hasCamera`, `hasSensor` and similar. An AGV can have more than one component of a type, for example a front camera and a rear camera.
- **Asymmetric and irreflexive:** all major object properties. If an AGV is `in_Site` a mine, the reasoner cannot infer that the mine is `in_Site` the AGV.

## Validation

Three test individuals:

| Individual | Class | Payload | Site | Task |
|---|---|---|---|---|
| BelAZ | Large | 20,000 kg | Excavation Site | Waiting |
| Komatsu | Medium | 4,000 kg | Mine | Loading (iron ore) |
| CAT | Small | 300 kg | Disposal Site | Dumping (waste) |

### DL query

This query finds all AGVs that carry ore with a known weight:

```
AGV and carriesLoad some (Ore and load_specif some (load_weight and weight_value some xsd:decimal))
```

Result: `Komatsu`. The query follows a property chain through several class hierarchies.

### Consistency check

Assign `hasElements` and `hasWaste` to the same individual. The reasoner reports an inconsistency. This shows that the disjoint `Load` subclasses operate correctly.

## How to open

1. Install [Protégé](https://protege.stanford.edu/).
2. Select **File → Open** and open `AGV_Ontology.rdf`.
3. Select **Reasoner → HermiT** (or **Pellet**, which is a plugin). Then select **Reasoner → Start reasoner**.
4. Look at the inferred class hierarchy to see the size classification.
5. To run queries, use the **DL Query** tab.

## Design decisions

- **No limit between load weight and payload capacity.** In OWL, a comparison such as `load_weight ≤ hasPayLoadCapacity` needs SWRL rules. These rules add much complexity. In a real mine, a weighbridge system does this check.
- **No `State` class.** The state of an AGV comes from the combination of its `Task`, `Load` and `Zone`. A `State` class would need a large number of subclasses.
- **Limited scope.** Sensor fusion, battery management, maintenance scheduling and HMI design are not included. The ontology is about coordination and task assignment.

## References

- Noy, N. F. & McGuinness, D. L. *Ontology Development 101: A Guide to Creating Your First Ontology*. Stanford KSL Technical Report, 2001.
- Sun, Y. et al. *Autonomous Driving of Trackless Transport Vehicles: A Case Study in Underground Mines*. Sensors 25(10), 2025.
