# Verification & Audit Check Log (`CHECKS.md`)

All checks below were executed directly against the repository prior to submission. Hardware/track benchmarks on the physical Raspberry Pi 4 remain marked **TO BE MEASURED ON PI 4**.

---

## 1. Python Quality, Typing & Security (`ruff`, `mypy`, `bandit`, `pip-audit`)

- **`ruff check pi tests`**: `All checks passed!` (exit `0`)
- **`mypy pi` (`strict = true`)**: `Success: no issues found in 8 source files` (exit `0`)
- **`bandit -r pi -c pyproject.toml`**: `1,030` lines scanned, **`No issues identified`** (`0` High / `0` Medium / `0` Low, exit `0`)
- **`pip-audit -r pi/requirements.txt --strict`**: **`No known vulnerabilities found`** (enforced across Python 3.10, 3.11, and 3.12 in CI)

---

## 2. Automated Unit & Property-Fuzz Tests (`pytest` + `hypothesis`)

```text
pytest --cov=pi/robot --cov-report=term-missing --cov-fail-under=90
22 passed in 1.63s
TOTAL: 801 statements, 61 missed -> 92.38% coverage (Required >= 90% reached)
```

---

## 3. Arduino C++ Firmware Static Analysis & Unit Tests (`cppcheck` + `g++`)

```text
cppcheck --enable=warning,performance,portability --error-exitcode=1 --language=c++ arduino/robot_slave/robot_slave.ino arduino/motor_test/motor_test.ino
-> 0 warnings, 0 errors

g++ -std=c++17 -Wall -Wextra -Werror tests/test_arduino_firmware.cpp -o /tmp/fw_test && /tmp/fw_test
-> ARDUINO_FIRMWARE_CPP_TESTS_PASS (7/7 scenarios)
```

---

## 4. Serial Protocol Integration Test (Linux PTY + HTTP MJPEG)

```text
2026-12-05 00:22:03,664 [INFO] robot.main: NO GREEN - STOPPED  dist=85cm
2026-12-05 00:22:03,675 [INFO] robot.main: ON TAPE - FORWARD error=+0  dist=85cm
2026-12-05 00:22:03,712 [INFO] robot.main: OFF CENTRE error=+80 - STOP  dist=85cm
2026-12-05 00:22:03,754 [INFO] robot.main: NUDGE error=+80 right  dist=85cm
2026-12-05 00:22:04,226 [INFO] robot.main: CENTRED error=+0 - RESUMING  dist=85cm
2026-12-05 00:22:04,238 [INFO] robot.main: ON TAPE - FORWARD error=+0  dist=85cm
2026-12-05 00:22:04,345 [INFO] robot.main: ARDUINO FAULT_OBSTACLE - LATCHED STOP  dist=12cm
2026-12-05 00:22:04,471 [INFO] robot.main: NO GREEN - STOPPED  dist=85cm
CMD_COUNTS: {'P': 1, 'D': 8, 'S': 25, 'M_forward': 2, 'M_nudge': 1, 'M_all': ['M,130,130,200', 'M,130,-130,99', 'M,150,0,200', 'M,150,130,200', 'M,150,150,200']}
HUD_HTML_OK: True | HUD_JPG_OK: True | HUD_JSON_OK: True | E2E_PTY_PASS
```

---

## 5. Synthetic Compute Benchmark vs. Physical Pi 4 Hardware

```text
SYNTHETIC_COMPUTE_BENCHMARK (iterations=400, host=Linux x86-64, Python 3.12.3, opencv 5.0.0)
VISION_ROI_MS: p50=0.152 | p95=0.183 | p99=0.236 | mean=0.157
HUD_JPEG_MS:   p50=0.399 | p95=0.457 | p99=0.539 | mean=0.479
CONTROL_PATH_BUDGET_SHARE_AT_30FPS: 0.47% -> 99.53% headroom
DEPLOYED_BUDGET_SHARE_AT_30FPS (vision + HUD<= 10 Hz): 0.95% -> 99.05% headroom
WORST_CASE_BUDGET_SHARE_AT_30FPS (vision + HUD every frame): 1.91% -> 98.09% headroom
OFFSET_SWEEP: detected=True | modes_exact=True | max_centroid_err=0.50 px
```

- **Pi 4 Measured Hardware Metrics (`./scripts/bench_pi.sh`)**: **TO BE MEASURED ON PI 4** (actual USB webcam capture FPS, capture-to-serial latency, stopping distance, and battery endurance).
- **Web Validation**: `node --check web/app.js` exited `0`; `15` HTML asset refs & all Markdown refs verified (`LINKS_AND_ASSETS_OK`); zero inline `style=` attributes (`0`); strict CSP (`style-src 'self'`, `script-src 'self'`, `form-action 'none'`), HSTS, COOP, CORP, `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, and `Permissions-Policy: camera=(self)` verified live.
