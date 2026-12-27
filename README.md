# OpenMotor

We designed OpenMotor for the [OpenFrame 3F](https://github.com/OpenDrone-hw/OpenFrame-3F) and [5F](https://github.com/OpenDrone-hw/OpenFrame-5F). Each size comes in a 4S and a 6S winding.

[![Status](https://img.shields.io/endpoint?url=https://opendrone.be/api/status/OpenMotor.json)](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md#the-life-of-a-project)

## Fit and windings

| Stator | 1604 | 2306 |
|---|---|---|
| Propeller | 3″ | 5″ |
| 4S winding | 3800 KV | 2550 KV |
| 6S winding | 2850 KV | 1950 KV |
| KV tolerance | ±5% | ±5% |
| Motor mount | 4 × M2 | 4 × M3 |
| Bolt circle | 9 mm | 16 mm |
| Prop mount | T-mount, 2 × M2 | M5 locknut |
| Prop shaft | 1.5 mm | M5 |
| Exposed shaft | 2.9 mm | 12 mm |
| Body diameter | 21.2 ± 0.05 mm | 29.1 ± 0.1 mm |
| Body height | 12.5 ± 0.05 mm | 17.7 ± 0.1 mm |

Measure the bolt circle from the centre of one mounting hole to the centre of the opposite hole.

[Specifications and box contents](https://opendrone.be/products/openmotor)

## Design files

The motors are in the public OpenDrone document on Onshape, in the same assemblies as the frames. Anyone can open it.

| Motor | Assembly |
|---|---|
| 1604 | [OpenDrone-3](https://cad.onshape.com/documents/78e093d02798373a79bc68d0/w/0fcddf153f58a0417231386c/e/fce8fc1bdf426e13532126f3) |
| 2306 | [OpenDrone-5](https://cad.onshape.com/documents/78e093d02798373a79bc68d0/w/c0ca752de47c1227bb727503/e/fce8fc1bdf426e13532126f3) |

## What this repository holds

| Folder | Content |
|---|---|
| [`test/`](test/README.md) | Bench results per variant and serial, and the file format |
| [`qc/`](qc/README.md) | Incoming inspection procedure and record sheet |

## Licence

The [CERN-OHL-S-2.0 licence](LICENSE) covers the files in this repository. See [Contributing](CONTRIBUTING.md).
