# NAES-T1 on a laptop NPU: 5,499 of 5,499 decisions match

This folder records one full run of the NAES-T1 demo page with every WebNN
context placed on the neural processing unit (NPU) of a laptop. The page
replays 5,499 decisions and compares each one with the sealed final run.

## Result

- `5,499 of 5,499 decisions match the final run`.
- Final digest: `4d2d98f711a1209eace8f3841952e39d4d75870d48079c3175b361bba9746396`,
  equal to the expected digest of the sealed run.
- Answers by device: NPU 5,499, CPU 0, GPU 0.
- Mismatch lines on the page: `0 mismatches` and `5,499 answers, 0 mismatches.`
- Run finished 2026-12-19T23:38:27Z, after 15,860 s of wall time. The machine
  ran other work at the same time, so this run makes no speed claim.

## Hardware and software

- Laptop with an Intel Core Ultra 9 185H and its integrated NPU,
  NPU driver 32.0.100.5540.
- Windows 11 Pro 10.0.26300, on AC power.
- Chrome 159.0.8154.108, headless, with the WebNN flags
  `experimental-web-machine-learning-neural-network` and
  `web-machine-learning-neural-network` turned on.

## Method

- A page start script (Chrome DevTools Protocol,
  `Page.addScriptToEvaluateOnNewDocument`) replaces every
  `navigator.ml.createContext(options)` call with
  `createContext({deviceType: "npu"})` and logs each requested option.
  The page asked for 7 contexts (`cpu`, `default`, `npu`, `gpu`, `cpu`,
  `low-power`, `high-performance`), and each one ran on the NPU.
- A driver selects the NPU lane, starts the replay and reads the page every
  10 s. Each read is one `BEAT` line in the log.
- Device check: Chrome's own WebNN histograms, read about 4 minutes into the run,
  show `WebNN.DeviceType` with 8 samples, all in bucket 2 (NPU), and
  `WebNN.ORT.FirstSelectedDevice` with 8 samples, all in bucket 2. An earlier
  run of the same page without the start script (Chrome 158) recorded buckets
  0, 1 and 2, so the histogram can see other devices.
- Engine counter: a 60 s sample of the Windows GPU engine counters late in the
  run, at about 4,800 of 5,499 decisions, shows the neural engine at a mean of
  5.3 % (sum 316.2 over 60 samples) and the 3D engine at a mean of 0 % (sum 1.3).
- Negative control: a copy of the site with one byte of the decision plan
  changed. The NPU lane refuses it ("build sha256 does not match the
  manifest") and gives 0 answers, so the check can fail.

## Files

| File | What it holds |
|---|---|
| `evidence/forced_npu_run.log` | The driver log of the full run: start, context requests, one line per 10 s read, the final read and the page text at the end. |
| `evidence/webnn_histograms.txt` | Chrome's WebNN histograms, read about 4 minutes into the run. |
| `evidence/npu_engine_counter.txt` | The 60 s engine counter sample late in the run. |
| `evidence/negative_control.out` | The page read of the negative control. |
| `SHA256SUMS` | SHA-256 of each file above. |

The log in this folder is the full driver log of the run, byte for byte, with
no line removed.

Author: STARGA Inc.
