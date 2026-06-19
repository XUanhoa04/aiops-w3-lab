# MLOps Lifecycle Pipeline

## Hướng dẫn chạy nhanh (Quick Start)

Pipeline này mô phỏng vòng đời MLOps đầy đủ từ Train, Serve, Detect Drift, Retrain, đến Auto-Rollback. Bạn có thể làm theo các bước dưới đây để chạy thử:

**1. Khởi động hạ tầng Docker:**
```bash
bash scripts/start_stack.sh
```
Sau lệnh này, MLflow, Prometheus, Pushgateway và Grafana sẽ chạy. (Bạn có thể mở `http://localhost:3000` để xem Dashboard).

**2. Khởi tạo Model v1 (Baseline):**
Chạy pipeline trên dữ liệu baseline để train model và đăng ký nó vào MLflow (alias `production`):
```bash
uv run python mlops-solution/pipeline.py --data data/baseline.csv
```

**3. Khởi động API Phục vụ Model (Serve):**
Mở một terminal mới và chạy:
```bash
uv run python mlops-solution/serve.py --port 8000
```
API sẽ chạy và load model v1 từ MLflow.

**4. Kích hoạt Hệ thống Orchestrator (Retrain tự động):**
Tại terminal ban đầu, đưa dữ liệu `drifted.csv` vào để mô phỏng sự cố. Orchestrator sẽ phát hiện drift, train v2 (sliding window), hỏi ý kiến của bạn, và tự động swap.
```bash
uv run python mlops-solution/retrain.py \
    --reference data/baseline.csv \
    --current data/drifted.csv \
    --holdout data/holdout.csv \
    --post-deploy-eval data/post_deploy_eval.csv \
    --serve-url http://localhost:8000
```
Khi được hỏi `Promote staging → production? [y/N]`, hãy gõ `y` để duyệt.

Hệ thống sẽ cập nhật alias `production` thành v2, gọi `/reload` lên `serve.py` và ngay lập tức chạy mô phỏng 24 chu kỳ giám sát hậu triển khai. Nếu v2 sụt giảm độ chính xác trên `post_deploy_eval.csv`, bạn sẽ được chứng kiến cơ chế **Auto-Rollback** tự động đưa v1 quay trở lại!
