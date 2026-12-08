# ClockMesh

A lightweight Python library for mapping independent device clocks onto a common timeline.

ClockMesh estimates the relationship between independent clock domains using pairs of timestamp observations. It enables applications to align timestamped data from multiple devices without requiring those devices to share a hardware clock or directly synchronise with one another.

ClockMesh is independent of communication protocols, hardware platforms, sensors and data acquisition frameworks.

## Installation

```bash
pip install clock-mesh
```

Requirements:

- Python 3.10 or later.
- No external runtime dependencies.

## The problem

Devices operating independently typically have their own clocks. These clocks may differ in their origin, resolution and rate.

Even when devices nominally operate at the same clock frequency, their timestamps can gradually diverge due to differences in clock rate.

ClockMesh learns an affine relationship between a source clock and a reference clock:

```
reference_time = a * source_time + b
```

Where:

- `a` represents the relative clock scale.
- `b` represents the clock offset.

Repeated timestamp observations allow the relationship to be estimated and updated during operation.

## Key capabilities

- Alignment of independent clock domains.
- Support for known and unknown source clock scales.
- Support for sources with different observation rates.
- Initial calibration and continuous tracking.
- Explicit acceptance of updated clock mappings.
- Continuity-preserving clock-rate adjustments.
- Bounded observation and prediction-error storage.
- Model-state and prediction-error diagnostics.
- Preservation of original source timestamps.
- No external runtime dependencies.

## Quick start

```python
from clock_mesh import AffineClockModel

model = AffineClockModel()

# Simulated source timestamps in microseconds.
# Reference timestamps in nanoseconds.
for i in range(31):
    source_time = i * 100_000
    reference_time_ns = 5_000_000_000 + source_time * 1_000

    model.observe(source_time, reference_time_ns)

mapped_time_ns = model.map(3_000_000)

print(model.state)
print(model.estimated_scale_ns_per_source_unit)
print(mapped_time_ns)
```

In a real application, timestamp pairs would be obtained from the devices or communication infrastructure being observed.

Each model represents one continuous relationship between a source clock and a reference clock. Multiple independent sources can be aligned by maintaining separate models against a shared reference clock.

## Model lifecycle

ClockMesh distinguishes between five model maturity states:

| State | Description |
|---|---|
| `UNOBSERVED` | No timestamp observations have been received. |
| `ANCHORED` | An initial timestamp correspondence has been established. |
| `RATE_ESTIMATING` | Observations are accumulating and the clock rate is being estimated. |
| `ALIGNED` | An initial learned mapping has been applied. |
| `TRACKING` | Subsequent observations evaluate the applied mapping and produce updated candidates. |

Model maturity does not independently establish mapping quality or synchronisation accuracy.

## Candidate estimation and acceptance

After initial alignment, ClockMesh continues to estimate the relationship between the source and reference clocks.

Candidate estimation is separated from candidate acceptance, allowing the consuming application to control when and how the applied mapping changes.

### Candidate eligibility

```python
model.candidate_is_eligible(source_time)
```

Eligibility considers the model state, retained observation count, reference-time span, candidate scale and supplied source pivot.

### Full candidate acceptance

```python
model.accept_full_candidate(source_time)
```

Applies both the candidate scale and offset.

This may change mapped time at the acceptance point and is therefore suitable for explicit application phase boundaries, such as the transition from calibration to measurement.

### Continuous candidate acceptance

```python
model.accept_candidate(source_time)
```

Applies the candidate scale while preserving the currently mapped time at the acceptance pivot.

This allows the application to track changes in relative clock rate without introducing a discontinuity at the update point.

## Continuous calibration history

ClockMesh can optionally retain the initial calibration observations as part of the tracking candidate history.

```python
from clock_mesh import AffineClockModel, ClockAlignmentConfig

config = ClockAlignmentConfig(
    target_calibration_span_ns=1_000_000_000,
    min_tracking_acceptance_span_ns=5_000_000_000,
    reuse_calibration_history=True,
)

model = AffineClockModel(config)
```

This configuration allows provisional alignment after one second of sufficient observations, followed by candidate eligibility after a retained reference span of at least five seconds.

Calibration observations are transferred into the bounded tracking window without being observed or counted twice.

The application remains responsible for deciding when to accept the candidate.

## Diagnostics

ClockMesh exposes diagnostic information including:

- Model maturity state.
- Mapping availability.
- Estimated and candidate clock scales.
- Total observation count.
- Retained calibration and tracking observation counts.
- Retained tracking reference span.
- Latest prediction error.
- Mean prediction error.
- Prediction-error standard deviation.

These diagnostics allow consuming applications to implement their own timing-quality assessment and operational policies.

## Scope and limitations

ClockMesh estimates relationships from supplied timestamp observations. The quality of those observations directly influences the resulting mapping.

ClockMesh does not currently:

- Establish an independent absolute time reference.
- Synchronise physical device clocks.
- Automatically compensate for communication or scheduling delays.
- Automatically reject outliers.
- Automatically detect or resolve timestamp rollover, clock resets or discontinuities.
- Enforce application-level calibration deadlines.
- Guarantee a particular level of synchronisation accuracy.

The consuming application is responsible for timestamp provenance, observation validity, clock epochs, discontinuity handling, candidate acceptance and timing-quality assessment.

## Practical validation and reference integration

ClockMesh has been exercised through experimental multi-sensor Bluetooth Low Energy (BLE) data acquisition as part of the Nexus N3 project.

The integration includes:

- Alignment of multiple independently clocked motion sensors.
- Alignment of motion and physiological sensor streams onto a common timeline.
- Initial calibration and coordinated transition to measurement.
- Full candidate acceptance and continuity-preserving clock-rate updates.
- Analysis of prediction errors and BLE notification timing.
- Recorded observation replay and timing diagnostics.

These experiments have informed the development of ClockMesh and demonstrate how the library can be integrated into a real-world data acquisition application.

The [Nexus N3 BLE Tooling](https://github.com/Nexus-N3/nexus-n3-ble-tooling) repository provides a practical reference implementation, with dedicated [ClockMesh integration examples and documentation](https://github.com/Nexus-N3/nexus-n3-ble-tooling/tree/main/ClockMeshTest).

ClockMesh remains an independent, general-purpose library with no dependency on Nexus N3, BLE or any specific hardware platform.

## Developer documentation

The repository includes a more detailed [developer tutorial](https://github.com/mcrooks83/ClockMesh/blob/main/ClockMesh_Tutorial.pdf) covering the library's design and operation.

## Development

Clone the repository:

```bash
git clone https://github.com/mcrooks83/ClockMesh.git
cd ClockMesh
```

Create a virtual environment and install the development dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"
```

Run the test suite:

```bash
python -m pytest
```

## Release status

ClockMesh is currently in early development.

The initial public release provides the affine clock-alignment implementation, including calibration, continuous tracking and explicit candidate acceptance.

The public API may evolve as further integration and validation are undertaken.

## License

ClockMesh is released under the MIT License.

Copyright (c) 2026 Mike Crooks.