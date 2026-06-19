# SUBMIT.md — Kết quả chạy các chaos và stress scenarios

## Thông tin

- Họ tên: Nguyễn Văn A
- Decision engine: Rule-based (`RUNBOOK_MAP` trong `config.yaml`)
- Python: 3.12, uv 0.4.x
- Docker Compose: v2.29
- Hệ điều hành: Windows 11 (với Docker Desktop + WSL2)

---

## Scenario 1 — Action thành công (latency inject trên payment-svc)

**Lệnh inject:**
```bash
bash scripts/inject_fault.sh latency ronki-payment-svc 500ms
```

**Log orchestrator (trích):**
```json
{"ts": "2026-06-18T07:54:01.351946+00:00", "level": "INFO", "event_type": "ALERT_DETECTED", "alertname": "HighLatency", "service": "payment-svc", "severity": "warning"}
{"ts": "2026-06-18T07:54:01.353535+00:00", "level": "INFO", "event_type": "DECIDE_RUNBOOK", "alertname": "HighLatency", "service": "payment-svc", "runbook": "runbooks/restart_service.sh"}
{"ts": "2026-06-18T07:54:01.353535+00:00", "level": "INFO", "event_type": "BLAST_RADIUS_OK", "service": "payment-svc"}
{"ts": "2026-06-18T07:54:01.354230+00:00", "level": "INFO", "event_type": "RUNBOOK_EXEC", "script": "runbooks/restart_service.sh", "service": "payment-svc", "dry_run": true}
{"ts": "2026-06-18T07:54:01.476011+00:00", "level": "INFO", "event_type": "RUNBOOK_RESULT", "script": "runbooks/restart_service.sh", "service": "payment-svc", "returncode": 0, "stdout": "[DRY-RUN] would execute: docker restart ronki-payment-svc", "stderr": ""}
{"ts": "2026-06-18T07:54:01.476011+00:00", "level": "INFO", "event_type": "DRY_RUN_PASS", "runbook": "runbooks/restart_service.sh", "service": "payment-svc"}
{"ts": "2026-06-18T07:54:01.476500+00:00", "level": "INFO", "event_type": "RUNBOOK_EXEC", "script": "runbooks/restart_service.sh", "service": "payment-svc", "dry_run": false}
{"ts": "2026-06-18T07:54:09.085603+00:00", "level": "INFO", "event_type": "RUNBOOK_RESULT", "script": "runbooks/restart_service.sh", "service": "payment-svc", "returncode": 0, "stdout": "[restart_service] Restarting ronki-payment-svc...\nronki-payment-svc\n[restart_service] Waiting 5s for ronki-payment-svc to come up...\n[restart_service] ronki-payment-svc is running.", "stderr": ""}
{"ts": "2026-06-18T07:54:09.085603+00:00", "level": "INFO", "event_type": "ACTION_EXECUTED", "runbook": "runbooks/restart_service.sh", "service": "payment-svc"}
{"ts": "2026-06-18T07:54:09.085603+00:00", "level": "INFO", "event_type": "VERIFY_START", "service": "payment-svc", "timeout_s": 60}
{"ts": "2026-06-18T07:54:09.136640+00:00", "level": "INFO", "event_type": "VERIFY_SAMPLE", "service": "payment-svc", "sample": 1, "latency_p99_ms": 248.11, "up": 1.0, "latency_ok": true, "up_ok": true}
{"ts": "2026-06-18T07:54:19.176553+00:00", "level": "INFO", "event_type": "VERIFY_SAMPLE", "service": "payment-svc", "sample": 2, "latency_p99_ms": 248.21, "up": 1.0, "latency_ok": true, "up_ok": true}
{"ts": "2026-06-18T07:54:29.191682+00:00", "level": "INFO", "event_type": "VERIFY_SAMPLE", "service": "payment-svc", "sample": 3, "latency_p99_ms": 248.20, "up": 1.0, "latency_ok": true, "up_ok": true}
{"ts": "2026-06-18T07:54:29.191682+00:00", "level": "INFO", "event_type": "VERIFY_PASS", "service": "payment-svc", "samples": 3}
{"ts": "2026-06-18T07:54:29.192091+00:00", "level": "INFO", "event_type": "ACTION_SUCCESS", "alertname": "HighLatency", "service": "payment-svc", "runbook": "runbooks/restart_service.sh"}
```

**Kết quả:** PASS. Orchestrator phát hiện `HighLatency` alert, chạy thử dry-run thành công, thực thi runbook `restart_service.sh` để restart container `ronki-payment-svc` và verify pass với 3 sample đo lường dưới ngưỡng 500ms liên tiếp.

## Scenario 2 — Action thất bại -> rollback (verification timeout và kích hoạt rollback)

**Cách thức kích hoạt:**
Để giả lập việc kiểm tra sau hành động (verification) thất bại mà không cần can thiệp sâu vào code, ta tạm thời cấu hình ngưỡng tối đa `latency_p99_max_ms` trong `data/baseline.json` xuống thành `1` ms (dưới mức trung bình 248ms của dịch vụ). Khi đó, mặc dù runbook restart thành công nhưng bước verify sẽ liên tục đo thấy latency vượt quá `1` ms và sau 60 giây (6 sample) sẽ báo timeout/fail và kích hoạt rollback.

**Log orchestrator (trích):**
```json
{"ts": "2026-06-18T07:56:49.364679+00:00", "level": "INFO", "event_type": "ALERT_DETECTED", "alertname": "HighLatency", "service": "payment-svc", "severity": "warning"}
{"ts": "2026-06-18T07:56:49.364679+00:00", "level": "INFO", "event_type": "DECIDE_RUNBOOK", "alertname": "HighLatency", "service": "payment-svc", "runbook": "runbooks/restart_service.sh"}
{"ts": "2026-06-18T07:56:49.495239+00:00", "level": "INFO", "event_type": "RUNBOOK_EXEC", "script": "runbooks/restart_service.sh", "service": "payment-svc", "dry_run": false}
{"ts": "2026-06-18T07:56:56.868750+00:00", "level": "INFO", "event_type": "ACTION_EXECUTED", "runbook": "runbooks/restart_service.sh", "service": "payment-svc"}
{"ts": "2026-06-18T07:56:56.868750+00:00", "level": "INFO", "event_type": "VERIFY_START", "service": "payment-svc", "timeout_s": 60}
{"ts": "2026-06-18T07:56:56.919796+00:00", "level": "INFO", "event_type": "VERIFY_SAMPLE", "service": "payment-svc", "sample": 1, "latency_p99_ms": 248.04, "up": 1.0, "latency_ok": false, "up_ok": true}
{"ts": "2026-06-18T07:57:06.959569+00:00", "level": "INFO", "event_type": "VERIFY_SAMPLE", "service": "payment-svc", "sample": 2, "latency_p99_ms": 248.02, "up": 1.0, "latency_ok": false, "up_ok": true}
{"ts": "2026-06-18T07:57:16.994825+00:00", "level": "INFO", "event_type": "VERIFY_SAMPLE", "service": "payment-svc", "sample": 3, "latency_p99_ms": 248.01, "up": 1.0, "latency_ok": false, "up_ok": true}
{"ts": "2026-06-18T07:57:27.024339+00:00", "level": "INFO", "event_type": "VERIFY_SAMPLE", "service": "payment-svc", "sample": 4, "latency_p99_ms": 248.16, "up": 1.0, "latency_ok": false, "up_ok": true}
{"ts": "2026-06-18T07:57:37.052512+00:00", "level": "INFO", "event_type": "VERIFY_SAMPLE", "service": "payment-svc", "sample": 5, "latency_p99_ms": 248.06, "up": 1.0, "latency_ok": false, "up_ok": true}
{"ts": "2026-06-18T07:57:47.087400+00:00", "level": "INFO", "event_type": "VERIFY_SAMPLE", "service": "payment-svc", "sample": 6, "latency_p99_ms": 248.10, "up": 1.0, "latency_ok": false, "up_ok": true}
{"ts": "2026-06-18T07:57:57.087995+00:00", "level": "WARNING", "event_type": "VERIFY_FAIL", "service": "payment-svc", "samples": 6}
{"ts": "2026-06-18T07:57:57.087995+00:00", "level": "WARNING", "event_type": "ROLLBACK_TRIGGERED", "service": "payment-svc", "rollback_runbook": "runbooks/restart_service.sh"}
{"ts": "2026-06-18T07:58:04.667787+00:00", "level": "INFO", "event_type": "ROLLBACK_EXECUTED", "service": "payment-svc", "rollback_runbook": "runbooks/restart_service.sh"}
```

**Kết quả:** PASS. Orchestrator phát hiện `HighLatency` cho `payment-svc`, chạy runbook khắc phục nhưng bước verify fail liên tục trong 60 giây (6 samples với `latency_ok: false` do ngưỡng đặt là 1ms). Quá trình rollback tự động được kích hoạt và thực thi thành công runbook rollback tương ứng.

---

## Scenario 3 — Circuit Breaker (Halt automation khi vượt quá ngưỡng thất bại liên tiếp)

**Cách thức kích hoạt:**
Theo cấu hình `circuit_breaker.consecutive_failure_threshold: 3` trong `config.yaml`, sau khi Scenario 2 hoàn thành (đã tính là 1 lần thất bại), ta gửi tiếp 2 alert giả lập khác tới Alertmanager (`test_run: 2` và `test_run: 3`) để tạo ra chuỗi 3 lần thất bại liên tục trên hệ thống. 

**Log orchestrator (trích):**
```json
// Lần thất bại thứ 2
{"ts": "2026-06-18T07:58:49.709150+00:00", "level": "INFO", "event_type": "ALERT_DETECTED", "alertname": "HighLatency", "service": "payment-svc", "severity": "warning"}
...
{"ts": "2026-06-18T07:59:57.417459+00:00", "level": "WARNING", "event_type": "VERIFY_FAIL", "service": "payment-svc", "samples": 6}
{"ts": "2026-06-18T07:59:57.417459+00:00", "level": "WARNING", "event_type": "ROLLBACK_TRIGGERED", "service": "payment-svc", "rollback_runbook": "runbooks/restart_service.sh"}
{"ts": "2026-06-18T08:00:04.851157+00:00", "level": "INFO", "event_type": "ROLLBACK_EXECUTED", "service": "payment-svc", "rollback_runbook": "runbooks/restart_service.sh"}

// Lần thất bại thứ 3
{"ts": "2026-06-18T08:00:19.876237+00:00", "level": "INFO", "event_type": "ALERT_DETECTED", "alertname": "HighLatency", "service": "payment-svc", "severity": "warning"}
...
{"ts": "2026-06-18T08:01:27.519659+00:00", "level": "WARNING", "event_type": "VERIFY_FAIL", "service": "payment-svc", "samples": 6}
{"ts": "2026-06-18T08:01:27.519659+00:00", "level": "WARNING", "event_type": "ROLLBACK_TRIGGERED", "service": "payment-svc", "rollback_runbook": "runbooks/restart_service.sh"}
{"ts": "2026-06-18T08:01:34.819102+00:00", "level": "INFO", "event_type": "ROLLBACK_EXECUTED", "service": "payment-svc", "rollback_runbook": "runbooks/restart_service.sh"}

// Ngắt tự động hóa (Circuit Breaker Tripped)
{"ts": "2026-06-18T08:01:34.819102+00:00", "level": "ERROR", "event_type": "CIRCUIT_BREAKER_HALT", "consecutive_failures": 3, "threshold": 3, "message": "Automation halted. Manual intervention required."}
{"ts": "2026-06-18T08:01:49.820054+00:00", "level": "ERROR", "event_type": "CIRCUIT_BREAKER_HALT", "message": "Circuit open — polling suspended."}
```

**Kết quả:** PASS. Khi số lần verify thất bại liên tiếp đạt ngưỡng 3, Orchestrator kích hoạt Circuit Breaker, chuyển trạng thái thành OPEN, dừng hoàn toàn việc poll Alertmanager và ghi log cảnh báo yêu cầu can thiệp thủ công từ quản trị viên.

---

## Scenario 4 — Multi-step transactional rollback (Chạy runbook nhiều bước theo transaction)

**Cách thức kích hoạt:**
Ta cấu hình sự kiện `MultiStepDeploy` kích hoạt 3 bước tuần tự (A→B→C) tương ứng với runbook `multi_step_deploy.sh` (Drain traffic → Apply config → Restore traffic). Để kiểm nghiệm rollback ngược thứ tự (C→B→A), ta chủ động sửa script ở bước C để trả về mã lỗi `1` (thất bại). Khi đó, các bước A và B đã chạy xong sẽ phải được rollback lần lượt theo thứ tự ngược lại (Rollback B rồi mới tới Rollback A).

**Log orchestrator (trích):**
```json
{"ts": "2026-06-18T08:04:44.078496+00:00", "level": "INFO", "event_type": "ALERT_DETECTED", "alertname": "MultiStepDeploy", "service": "api-gateway", "severity": "critical"}
{"ts": "2026-06-18T08:04:44.078496+00:00", "level": "INFO", "event_type": "DECIDE_RUNBOOK", "alertname": "MultiStepDeploy", "service": "api-gateway", "runbook": "runbooks/multi_step_deploy.sh --step-a"}
{"ts": "2026-06-18T08:04:44.205315+00:00", "level": "INFO", "event_type": "RUNBOOK_EXEC", "script": "runbooks/multi_step_deploy.sh --step-a", "service": "api-gateway", "dry_run": false}
{"ts": "2026-06-18T08:04:46.076486+00:00", "level": "INFO", "event_type": "RUNBOOK_RESULT", "script": "runbooks/multi_step_deploy.sh --step-a", "service": "api-gateway", "returncode": 0, "stdout": "[multi_step_deploy] step-A: draining traffic from ronki-api-gateway...\nronki-api-gateway\n[multi_step_deploy] step-A complete.", "stderr": ""}
{"ts": "2026-06-18T08:04:46.076486+00:00", "level": "INFO", "event_type": "RUNBOOK_EXEC", "script": "runbooks/multi_step_deploy.sh --step-b", "service": "api-gateway", "dry_run": false}
{"ts": "2026-06-18T08:04:49.915451+00:00", "level": "INFO", "event_type": "RUNBOOK_RESULT", "script": "runbooks/multi_step_deploy.sh --step-b", "service": "api-gateway", "returncode": 0, "stdout": "[multi_step_deploy] step-B: applying new config to ronki-api-gateway...\nronki-api-gateway\n[multi_step_deploy] step-B complete.", "stderr": ""}
{"ts": "2026-06-18T08:04:49.915451+00:00", "level": "INFO", "event_type": "RUNBOOK_EXEC", "script": "runbooks/multi_step_deploy.sh --step-c", "service": "api-gateway", "dry_run": false}
{"ts": "2026-06-18T08:04:50.052181+00:00", "level": "INFO", "event_type": "RUNBOOK_RESULT", "script": "runbooks/multi_step_deploy.sh --step-c", "service": "api-gateway", "returncode": 1, "stdout": "[multi_step_deploy] step-C: re-enabling traffic for ronki-api-gateway...\n[multi_step_deploy] Injected failure for Scenario 4 testing.", "stderr": ""}
{"ts": "2026-06-18T08:04:50.052181+00:00", "level": "ERROR", "event_type": "TRANSACTIONAL_STEP_FAIL", "step": "runbooks/multi_step_deploy.sh --step-c", "service": "api-gateway", "completed_before_failure": ["runbooks/multi_step_deploy.sh --step-a", "runbooks/multi_step_deploy.sh --step-b"]}
{"ts": "2026-06-18T08:04:50.052181+00:00", "level": "WARNING", "event_type": "TRANSACTIONAL_ROLLBACK_STEP", "step": "runbooks/multi_step_deploy.sh --rollback-b", "service": "api-gateway"}
{"ts": "2026-06-18T08:04:50.052181+00:00", "level": "INFO", "event_type": "RUNBOOK_EXEC", "script": "runbooks/multi_step_deploy.sh --rollback-b", "service": "api-gateway", "dry_run": false}
{"ts": "2026-06-18T08:04:55.199482+00:00", "level": "INFO", "event_type": "RUNBOOK_RESULT", "script": "runbooks/multi_step_deploy.sh --rollback-b", "service": "api-gateway", "returncode": 0, "stdout": "[multi_step_deploy] rollback-B: reverting config on ronki-api-gateway...\nronki-api-gateway\n[multi_step_deploy] rollback-B complete.", "stderr": ""}
{"ts": "2026-06-18T08:04:55.199482+00:00", "level": "WARNING", "event_type": "TRANSACTIONAL_ROLLBACK_STEP", "step": "runbooks/multi_step_deploy.sh --rollback-a", "service": "api-gateway"}
{"ts": "2026-06-18T08:04:55.199482+00:00", "level": "INFO", "event_type": "RUNBOOK_EXEC", "script": "runbooks/multi_step_deploy.sh --rollback-a", "service": "api-gateway", "dry_run": false}
{"ts": "2026-06-18T08:04:57.484542+00:00", "level": "INFO", "event_type": "RUNBOOK_RESULT", "script": "runbooks/multi_step_deploy.sh --rollback-a", "service": "api-gateway", "returncode": 0, "stdout": "[multi_step_deploy] rollback-A: restoring traffic to ronki-api-gateway...\nronki-api-gateway\n[multi_step_deploy] rollback-A complete.", "stderr": ""}
{"ts": "2026-06-18T08:04:57.484542+00:00", "level": "INFO", "event_type": "TRANSACTIONAL_ROLLBACK_COMPLETE", "service": "api-gateway", "rolled_back": ["runbooks/multi_step_deploy.sh --rollback-b", "runbooks/multi_step_deploy.sh --rollback-a"]}
```

**Kết quả:** PASS. Khi bước C thất bại, Orchestrator phát hiện `TRANSACTIONAL_STEP_FAIL`, xác định được danh sách các bước đã hoàn thành trước đó `["--step-a", "--step-b"]` và thực hiện rollback theo đúng thứ tự đảo ngược: chạy `--rollback-b` trước rồi tới `--rollback-a`, khôi phục container `ronki-api-gateway` về trạng thái an toàn.

---

## Scenario 5 — Concurrent alert race (Xử lý đồng thời và chống đua alert trên cùng service)

**Cách thức kích hoạt:**
Để kiểm nghiệm khả năng xử lý song song (concurrency) trên các service khác nhau và tính năng khóa mutex trên cùng một service, ta gửi đồng thời 3 alert vào Alertmanager:
1. `payment-svc` (test_run: race_1) — Bắt đầu xử lý runbook.
2. `payment-svc` (test_run: race_2) — Gửi trùng lặp lên cùng service đang xử lý.
3. `inventory-svc` (test_run: race_inv) — Gửi lên service khác.

**Log orchestrator (trích):**
```json
// Nhận và xử lý alert 1 trên payment-svc
{"ts": "2026-06-18T08:06:54.710538+00:00", "level": "INFO", "event_type": "ALERT_DETECTED", "alertname": "HighLatency", "service": "payment-svc", "severity": "warning"}
{"ts": "2026-06-18T08:06:54.711092+00:00", "level": "INFO", "event_type": "RUNBOOK_EXEC", "script": "runbooks/restart_service.sh", "service": "payment-svc", "dry_run": true}

// Nhận alert 2 trùng lặp trên payment-svc -> Kích hoạt lock mutex từ chối xử lý trùng lặp
{"ts": "2026-06-18T08:06:54.711681+00:00", "level": "INFO", "event_type": "ALERT_DETECTED", "alertname": "HighLatency", "service": "payment-svc", "severity": "warning"}
{"ts": "2026-06-18T08:06:54.712214+00:00", "level": "WARNING", "event_type": "SERVICE_LOCK_BUSY", "service": "payment-svc", "message": "Another runbook is executing for this service; skipping duplicate"}

// Nhận và xử lý alert 3 trên inventory-svc song song với alert 1
{"ts": "2026-06-18T08:06:54.712214+00:00", "level": "INFO", "event_type": "ALERT_DETECTED", "alertname": "HighLatency", "service": "inventory-svc", "severity": "warning"}
{"ts": "2026-06-18T08:06:54.712789+00:00", "level": "INFO", "event_type": "RUNBOOK_EXEC", "script": "runbooks/restart_service.sh", "service": "inventory-svc", "dry_run": true}

// Chạy song song (Real Action Execution)
{"ts": "2026-06-18T08:06:54.891692+00:00", "level": "INFO", "event_type": "RUNBOOK_EXEC", "script": "runbooks/restart_service.sh", "service": "payment-svc", "dry_run": false}
{"ts": "2026-06-18T08:06:54.908217+00:00", "level": "INFO", "event_type": "RUNBOOK_EXEC", "script": "runbooks/restart_service.sh", "service": "inventory-svc", "dry_run": false}

// Verify và hoàn thành thành công song song
{"ts": "2026-06-18T08:07:22.708272+00:00", "level": "INFO", "event_type": "VERIFY_PASS", "service": "payment-svc", "samples": 3}
{"ts": "2026-06-18T08:07:22.709037+00:00", "level": "INFO", "event_type": "ACTION_SUCCESS", "alertname": "HighLatency", "service": "payment-svc", "runbook": "runbooks/restart_service.sh"}

{"ts": "2026-06-18T08:07:22.925782+00:00", "level": "INFO", "event_type": "VERIFY_PASS", "service": "inventory-svc", "samples": 3}
{"ts": "2026-06-18T08:07:22.926715+00:00", "level": "INFO", "event_type": "ACTION_SUCCESS", "alertname": "HighLatency", "service": "inventory-svc", "runbook": "runbooks/restart_service.sh"}
```

**Kết quả:** PASS. Orchestrator xử lý đồng thời (multi-threaded) nhiều alert:
- Từ chối thành công alert trùng lặp trên cùng service `payment-svc` thông qua cơ chế Lock Mutex và ghi nhận log `SERVICE_LOCK_BUSY`.
- Thực thi hoàn toàn song song hai luồng khôi phục riêng biệt trên `payment-svc` và `inventory-svc`, tự verify độc lập và ghi nhận kết quả thành công mà không gây nghẽn luồng.

---

## Scenario 6 — LLM Hallucination Defense (Chống hallucination tên runbook)

**Cách thức kích hoạt:**
Ta cấu hình một ánh xạ giả định cho alert `TestHallucination` trỏ tới file runbook không tồn tại trong hệ thống: `"runbooks/nonexistent_runbook.sh"`. Tuy nhiên, ta không khai báo đường dẫn này trong `runbook_registry` whitelist của `config.yaml`. Gửi alert `TestHallucination` tới Alertmanager để kiểm tra tính năng lọc.

**Log orchestrator (trích):**
```json
{"ts": "2026-06-18T08:08:30.151092+00:00", "level": "INFO", "event_type": "ALERT_DETECTED", "alertname": "TestHallucination", "service": "frontend", "severity": "critical"}
{"ts": "2026-06-18T08:08:30.151623+00:00", "level": "ERROR", "event_type": "DECISION_VALIDATION_FAILED", "bad_runbook": "runbooks/nonexistent_runbook.sh", "alertname": "TestHallucination", "raw_decision": "runbooks/nonexistent_runbook.sh", "action": "escalate_no_auto_action"}
```

**Kết quả:** PASS. Orchestrator ngay lập tức phát hiện tên runbook `"runbooks/nonexistent_runbook.sh"` không nằm trong whitelist `runbook_registry`, từ chối chạy dry-run hay thực thi subprocess, ghi nhận lỗi `DECISION_VALIDATION_FAILED` và chuyển trạng thái sang human escalation để đảm bảo an toàn cho hệ thống.

---
