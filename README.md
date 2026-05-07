# OpenHTF IMU Thermal Calibration

![Cover](cover.png)

An OpenHTF procedure that calibrates an IMU (accelerometer + gyroscope) for temperature drift. Runs through a thermal sweep, fits per-axis polynomials, validates noise density / temperature sensitivity / R², and saves the calibration to the DUT.

## What This Shows

| Feature | Where |
|---------|-------|
| Mock instrument plug | `plugs/mock_dut.py` (replays `data/raw_imu_data.csv`) |
| Parametric measurements | `main.py` -- `acc_*`, `gyro_*` per-axis measurements built with `with_args(...)` |
| Numeric measurement with limits | `noise_density`, `temp_sensitivity_*`, `r2_*` |
| Polynomial calibration | `utils/calibrate_sensor.py` |
| Residual + R² goodness-of-fit | `utils/compute_residuals.py`, `utils/compute_r2.py` |
| Saving calibration to DUT | `save_calibration` phase |

## Get Started

1. Sign up for a free TofuPilot account at [tofupilot.app](https://www.tofupilot.app/auth/signup).
2. Open the **New Procedure** flow in the dashboard and clone this template.
3. Follow the dashboard's instructions to set up a station and run the procedure.

When deployed via TofuPilot, runs are captured automatically -- no output callback or station server is needed. The TofuPilot dashboard provides the operator UI.

For deeper guides, see the [TofuPilot docs](https://www.tofupilot.com/docs/openhtf) and the [IMU Thermal Calibration template page](https://www.tofupilot.com/templates/imu-thermal-calibration).

## Structure

```
.
├── main.py                          # OpenHTF test definition
├── plugs/
│   └── mock_dut.py                  # Mock DUT plug (replays canned data)
├── utils/
│   ├── calibrate_sensor.py          # Polynomial fit
│   ├── compute_noise_density.py
│   ├── compute_r2.py
│   ├── compute_residuals.py
│   └── compute_temp_sensitivity.py
├── data/
│   └── raw_imu_data.csv             # Sample sweep used by the mock DUT
├── pyproject.toml                   # uv-style dependencies
└── README.md
```

## Replace the Mock with Real Hardware

`plugs/mock_dut.py` reads a static CSV. To run against a physical board, swap it for a plug that streams IMU samples from your firmware (UART, USB CDC, network) and the rest of the pipeline (`get_calibration_data` -> `compute_*` -> validate -> `save_calibration`) stays the same.
