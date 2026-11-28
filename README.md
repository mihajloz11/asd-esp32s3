# Acoustic anomaly detection on ESP32-S3

Master thesis project (MSc Embedded Systems and Algorithms).
An ESP32-S3 with a single INMP441 microphone listens to a fan and raises an alarm when
its sound changes. The board computes 96 spectral features per window and a squared
Mahalanobis distance. The global model is learned from normal DCASE recordings, and the
local center and thresholds are learned on the device from normal operation of the
actual setup.

The notes, logs and per-experiment READMEs under `results/` are in Serbian.

## Results

| Check | Result and scope |
|---|---|
| Development benchmark, fan | AUC 0.8556 ± 0.0240, ten calibration windows, 20 splits |
| Separate PC reference | AUC 0.8666 ± 0.0270, twenty windows, 100 splits, different protocol |
| Physical test, paper strip in the fan | calibration accepted; GUIDED25 **FAIL**: 1 of 3 blocks detected and the alarm carried over into recovery |
| Physical test, 1 kHz tone | alarm and `ANOMALY_SUSTAINED`; delay from tone start and final recovery not measured |
| Feature analysis after the tests | paper and tone detected by the shape of the spectrum; the tone kept playing for 36 windows after the end mark ([details](results/trial_features/2026-09-25/README.md)) |
| Automated checks | 478 tests pass on a machine with the DCASE data; schema check passes |

Both final tests are marked `valid_physical_result`. That means a usable measurement
record, not a passed experiment. No sample loss was reported in either. One fan, one room
and artificial excitations do not confirm fault diagnosis or long-term reliability, and
the development results are not an independent test of the final model choice.

The map of all results is in [results/README.md](results/README.md); raw serial logs,
condition labels and reports of the physical runs are in
[results/physical_fan](results/physical_fan/).

## Hardware

- ESP32-S3 N32R16V board (classic ESP32 DevKit also supported)
- INMP441 I2S microphone
- INA226 current/power monitor on I2C, used for the power measurement
- green status LED, red alarm LED and a button that starts on-device learning

Pin assignments for both targets are in [pins.h](firmware/esp32s3_asd/main/pins.h).

## Layout

| Path | Contents |
|---|---|
| [firmware/esp32s3_asd](firmware/esp32s3_asd/) | ESP-IDF firmware; final mode `ASD_PSD_LIVE` |
| [pc/asd](pc/asd/) | feature extraction, evaluation, protocol and host tools |
| [pc/tools](pc/tools/README.md) | running the fan tests, analysis and model export |
| [pc/tests](pc/tests/) | host tests and comparison with the C implementation |
| [pc/config](pc/config/) | locked policies derived from normal data |
| [models](models/) | model metadata; large models and caches are not in git |
| [results](results/README.md) | results, raw logs and the evidence map |

## PC checks

Needs Python 3.11 and GCC. TensorFlow is not needed for the host tests.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r pc/requirements-ci.txt
$env:PYTHONPATH = "$(Get-Location);$(Join-Path (Get-Location) 'pc')"
.\.venv\Scripts\python.exe -m pytest pc/tests -q
.\.venv\Scripts\python.exe pc/tools/check_schema_consistency.py
```

Tests that need DCASE recordings are skipped in a fresh clone. Training and the earlier
autoencoder use the full dependencies in [pc/requirements.txt](pc/requirements.txt).
The DCASE data is downloaded separately from the
[dataset record](https://zenodo.org/records/19336329) into
`data/dcase2026_dev/<machine>/{train,test}`, under the dataset's license terms.

## Firmware

Built with ESP-IDF 5.5.5 and the flags `ASD_PSD_LIVE=1` and `ASD_RESEARCH_TELEMETRY=1`.
The same 354 784 B image was used in both final tests:

```text
9ac2caca2c5010747547d4bb942aae96f700221588a4a6863b5c01948d967813
```

A build with other component versions will not necessarily give an identical binary.
In an ESP-IDF PowerShell environment:

```powershell
Set-Location firmware/esp32s3_asd
$env:ASD_PSD_LIVE = '1'
$env:ASD_RESEARCH_TELEMETRY = '1'
idf.py -B build -DIDF_TARGET=esp32s3 reconfigure build
```

Run `reconfigure` after every change of these variables. The other modes
(`ASD_MIC_TEST`, `ASD_INA_TEST`, `ASD_PSD_VERIFY` and the TFLM path) are for single
checks or earlier experiments.
