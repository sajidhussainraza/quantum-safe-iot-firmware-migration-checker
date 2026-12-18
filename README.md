<p align="center">
  <img src="assets/banner.svg" alt="Quantum Safe IoT Firmware Migration Checker banner" width="1280">
</p>

<h1 align="center">Quantum Safe IoT Firmware Migration Checker</h1>

<p align="center"><strong>Assess declared IoT firmware estates for post-quantum migration: secure-boot signatures, update-channel crypto, device key storage and fleet lifecycle planning. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

IoT devices live for decades. Their signatures must too. This tool turns a declared iot fleet posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: quantum cryptography.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 quantum_safe_iot_firmware_migration_checker.py examples/sample-hardened.json
python3 quantum_safe_iot_firmware_migration_checker.py examples/sample-exposed.json --format json
python3 quantum_safe_iot_firmware_migration_checker.py examples/sample-critical.json --format csv --output report.csv
python3 quantum_safe_iot_firmware_migration_checker.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "iot_fleets": [
    {"id": "iot-fleet-1", "criticality": "critical",
     "secure_boot_algorithms_inventoried": true, "update_channel_pqc_planned": false}
  ]
}
```

Each iot fleet declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `secure_boot_algorithms_inventoried` | critical | 20 | Secure-boot algorithms not inventoried |
| `update_channel_pqc_planned` | critical | 18 | Update channel PQC not planned |
| `device_key_storage_reviewed` | high | 14 | Device key storage not reviewed |
| `fleet_lifetime_mapped` | high | 12 | Fleet lifetime not mapped |
| `dual_signing_supported` | high | 12 | Dual signing not supported |
| `rollback_protection_checked` | medium | 10 | Rollback protection not checked |
| `vendor_roadmap_confirmed` | medium | 8 | Vendor roadmap not confirmed |
| `migration_timeline_documented` | low | 6 | Migration timeline not documented |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
