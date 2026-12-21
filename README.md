# Customer Preference Profiling

Bộ khung dự án Python để phân tích và xây dựng hồ sơ sở thích khách hàng.

## Cấu trúc

- `docs/`: tài liệu dự án.
- `notebooks/`: notebook phục vụ khám phá và phân tích dữ liệu (EDA).
- `src/customer_preference_profiling/`: mã nguồn cốt lõi.
- `sample_data/`: dữ liệu mẫu không nhạy cảm.
- `pyproject.toml`: metadata dự án và khai báo dependencies.

## Bắt đầu

Yêu cầu Python 3.10 trở lên.

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
python -m pip install -e ".[dev]"
```

Đặt dữ liệu ví dụ trong `sample_data/`. Không đưa dữ liệu khách hàng hoặc dữ liệu nhạy cảm lên repository.
