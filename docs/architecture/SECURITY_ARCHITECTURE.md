# Security architecture

> Derived from this repository by static inspection on 2026-12-24. Heuristic, needs human triage. Nothing here is a certification, audit result or measured value; unknowns say NOT DOCUMENTED / NOT ASSESSED.

## Static findings

| Control | Finding |
|---|---|
| Authentication/session code present | False |
| Route guard middleware | False |
| Role/permission terms in code | True |
| Parameterised SQL seen ($1) | False |
| SQL built from template strings | False |
| Input validation library | True |
| Security headers configured | False |
| eval/dangerouslySetInnerHTML | True |
| Possible hardcoded secret | True |
| Personal-data columns in migrations | none seen |

## OWASP Top 10 (2021) coverage

All ten categories: NOT TESTED (no DAST/pen test run). Rows above are code heuristics only.

## Secrets

Environment variable names: ASSETS_DIR, CI, CUDA_VISIBLE_DEVICES, DISPLAY, GITHUB_ACTIONS, GITHUB_RUN_ID, GITHUB_SHA, GROOT_N17_OSS_PARITY_FIXTURE_DIR, GROOT_N17_PARITY_CHECKPOINT, GROOT_N1_7_LIBERO_CKPT, GROOT_N1_7_PARITY_DIR, GROOT_PARITY_ATOL, GROOT_PARITY_DEVICE, GROOT_PARITY_RTOL, HF_ACCESS_TOKEN, HF_LEROBOT_HOME, HF_TOKEN, LEROBOT_CLOUDXR_SKIP_AUTOLAUNCH, LEROBOT_G05_CHECKPOINT, LEROBOT_OPENAI_SEND_MM_KWARGS, LEROBOT_SIM_REQUIRE_NUMPY, LEROBOT_TEST_DEVICE, LEROBOT_TEST_DYNAMIXEL_PORT, LEROBOT_TEST_FEETECH_PORT, LEROBOT_TEST_INTELREALSENSE_SERIAL_NUMBER, LEROBOT_TEST_OPENCV_CAMERA_INDEX, LEROBOT_VIDEO_DECODER_CACHE_SIZE, LEROBOT_ZENOHD, LIBERO_CONFIG_PATH, LOCAL_RANK, MASTER_ADDR, MASTER_PORT, OPENCV_VIDEOIO_MSMF_ENABLE_HW_TRANSFORMS, PROFILE_CPU_THREADS, PROFILE_RUN_URL, PYGAME_HIDE_SUPPORT_PROMPT, RANK, RERUN_FLUSH_NUM_BYTES, SKIP_CUDA_DOCTEST, SKIP_HARDWARE_DOCTEST, TRACKIO_SERVER_URL, TRACKIO_SPACE_ID, VLA_JEPA_EXTENDED, WAYLAND_DISPLAY, WORLD_SIZE, XDG_SESSION_TYPE. Values must never be committed.

## Open security work

- No security headers in next.config
- No auth/session code found
- No middleware route guard found
- Possible hardcoded secret (triage)
