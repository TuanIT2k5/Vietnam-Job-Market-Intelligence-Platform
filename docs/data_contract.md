# Data Contract — Vietnam Job Market Intelligence Platform (v1.0)

> **Tài liệu chuẩn hóa cho W1-01 / W1-02**  
> **Nguồn duy nhất được phê duyệt**: `tinix_vn_jd_it` ([source_registry.yaml](source_registry.yaml))  
> **Phạm vi MVP**: Tin tuyển dụng CNTT Việt Nam (`~12.016` dòng thô / `~11.302` tin duy nhất theo nội dung JD, giai đoạn `2022–2026`, giấy phép `CC BY-NC 4.0`).

---

## 1. Điều chỉnh thiết kế so với SRS v1.0 (dựa trên dữ liệu thực tế)

1. **Trục thời gian (`year` thay vì `posted_at`)**: Nguồn dữ liệu chỉ có trường `year` (`2022–2026`), không có ngày đăng chi tiết.
   - `published_year` (`INTEGER`, bắt buộc `2022..2026`) là trục thời gian chính cho Analytics & Text-to-SQL.
   - `published_at` giữ `NULL`; `observed_at` / `fetched_at` ghi thời điểm nạp vào hệ thống (UTC).
2. **Định danh trích dẫn (`citation`)**: Nguồn không có `source_url` gốc.
   - Mỗi trích dẫn RAG / Roadmap trỏ tới: `job_id` (canonical), đường dẫn nội bộ `/jobs/{job_id}`, nguồn `tinix_vn_jd_it (CC BY-NC 4.0)` và `published_year`.

---

## 2. Hợp đồng dữ liệu theo 3 lớp (Medallion)

### 2.1. Lớp Bronze (Raw bất biến — FR-02)
- **Định dạng**: Parquet / JSONL partition theo `data/bronze/tinix_vn_jd_it/year={YYYY}/`.
- **Nguyên tắc**: Không chỉnh sửa nội dung gốc từ `data.parquet` (sau bước lọc tập CNTT có ghi log quy tắc lọc).
- **Trường metadata bắt buộc bổ sung**:
  - `raw_id` (UUID/hash ổn định từ `source_id + source_job_id + content_hash`)
  - `source_id` (`"tinix_vn_jd_it"`)
  - `source_job_id` (từ cột `id` gốc)
  - `content_hash` (SHA-256 của toàn bộ payload bản ghi gốc)
  - `fetched_at` (UTC ISO-8601)
  - `schema_version` (`"1.0"`)
  - `run_id` (mã lần chạy ingestion)
- **Manifest**: Mỗi partition xuất kèm `manifest.json` (tổng số dòng, `content_hash` tệp, thời điểm chạy, `filter_version`).

### 2.2. Lớp Silver (Chuẩn hóa, Kiểm định, Dedup — FR-03, FR-04)
- **Định dạng**: `data/silver/jobs_clean/year={YYYY}/part.parquet` + `data/silver/quarantine/year={YYYY}/part.parquet`.
- **Chuẩn hóa văn bản**: Unicode **NFC**, cắt khoảng trắng thừa (`strip`), chuẩn hóa chữ hoa/thường cho trường phân loại (`Nhân Viên` → `Nhân viên`, `IT phần mềm` → `IT Phần mềm`).

#### Quy tắc xử lý giá trị `NULL`, rỗng và Placeholder

| Trường | Hard Rule (Quarantine nếu vi phạm) | Quy tắc chuẩn hóa Soft Rule (Silver → Gold) |
| --- | --- | --- |
| `source_job_id`, `year` | Bắt buộc có, `year` ∈ `[2022, 2026]` | Kiểu `int64` / `int16`. |
| `job_title` | Bắt buộc khác `NULL`/rỗng/placeholder | Lưu `title_raw` + `title_norm` (lowercase, bỏ mã nội bộ thừa nếu cần). |
| `job_description`, `requirements`, `benefits` | **Quarantine** nếu cả `job_description` **và** `requirements` đều `NULL`/rỗng/`< 30` ký tự | Section nào `NULL`/placeholder → set `NULL`. Section `< 30` ký tự gắn cờ `is_short = True` và **bỏ qua khi chunking vào Qdrant (W5-01)**, vẫn giữ bản ghi ở Gold nếu phần còn lại hợp lệ. |
| `company_name` | Không bắt buộc | `NULL` / `"không có"` / `"."` → `NULL`. **Không** dùng `company = NULL` làm khóa khớp trong fuzzy dedup. |
| `salary` | Không bắt buộc | Giữ `salary_raw`. Map `"0 VND"`, `"Đang cập nhật"`, `"Chưa xác định"`, `NULL` → `salary_min = NULL`, `salary_max = NULL`, `salary_status = 'unknown'`. Map `"Thỏa thuận"`/`"Thương lượng"`/`"Cạnh tranh"` → `is_negotiable = True`, `salary_status = 'negotiable'`. **Không bao giờ đổi lương thiếu thành `0`**. |
| `experience_level`, `education_level` | Không bắt buộc | Phân biệt rõ: `"Không"` / `"Không yêu cầu"` → `not_required` (kinh nghiệm `0`); `NULL` / `"Chưa cập nhật"` / `"Khác"` → `unknown`. |
| `job_position`, `job_type`, `job_industry` | Không bắt buộc | Chuẩn hóa chữ hoa/thường; map `"Chưa cập nhật"`, `"Chưa xác định"`, `"Nghề nghiệp khác"`, `"Khác"`, `NULL` → `unknown`. |
| `location` | Không bắt buộc | Giữ `location_raw`. Trích `province_or_city` chuẩn (Hà Nội, TP. Hồ Chí Minh, Đà Nẵng...) + `remote_flag`. Không nhận diện được hoặc `NULL`/`"Thỏa thuận"` → `province_or_city = 'unknown'`. |

#### Quy tắc Quarantine (`quality_issues`)
Mỗi bản ghi bị loại khỏi Silver hợp lệ phải ghi vào `quality_issues` với:
- `raw_id`, `source_id`, `rule_id` (ví dụ: `DQ_MISSING_TITLE`, `DQ_EMPTY_JD_ALL`, `DQ_INVALID_YEAR`), `reason`, `detected_at`, `status = 'quarantined'`.

#### Quy tắc Deduplication (FR-04, W2-03)
1. **Exact dedup (tầng 1)**: Khớp theo `source_id + source_job_id`, sau đó khớp theo SHA-256 của `(job_description_norm + requirements_norm + benefits_norm)`.
2. **Fuzzy dedup (tầng 2)**: Block theo `(company_norm, province_or_city)` (bỏ qua nếu `company_norm IS NULL`), so khớp độ tương đồng trên `title_norm + job_description_norm`.
   - Ngưỡng cao → gán cùng `canonical_job_id`, lưu liên kết nguồn vào `job_sources`.
   - Vùng xám (không chắc chắn) → **không tự gộp**, gắn cờ `dedup_review_flag = True` để kiểm tra mẫu.

---

### 2.3. Lớp Gold (PostgreSQL + Qdrant — FR-05 → FR-12)

#### Bảng quan hệ chính (PostgreSQL)
- `sources` (`id`, `name`, `type`, `license`, `access_policy`, `enabled`)
- `ingestion_runs` (`id`, `source_id`, `partition_key`, `started_at`, `finished_at`, `status`, `counts_json`, `error_summary`)
- `raw_records` (`id`, `source_id`, `source_job_id`, `raw_uri`, `content_hash`, `fetched_at`)
- `locations` (`id`, `province_or_city`, `location_raw`, `remote_flag`)
- `jobs` (`id` canonical, `title_raw`, `title_norm`, `role_family`, `company`, `location_id`, `seniority`, `experience_norm`, `education_norm`, `employment_type`, `job_industry_norm`, `job_description`, `requirements`, `benefits`, `published_year`, `status`, `first_seen_at`, `last_seen_at`)
- `job_sources` (`job_id`, `raw_id`, `published_year`, `fetched_at`; `UNIQUE(job_id, raw_id)`)
- `job_snapshots` (`id`, `job_id`, `observed_at`, `version_hash`, `salary_min`, `salary_max`, `currency`, `period`, `gross_net`, `salary_status`, `is_negotiable`, `salary_raw`)
- `skills` (`id`, `name`, `category`, `aliases_json`, `taxonomy_version`)
- `job_skills` (`job_id`, `snapshot_id`, `skill_id`, `requirement_type` [`required`/`preferred`/`unknown`], `evidence_text`, `confidence`)
- `quality_issues` (`id`, `raw_id`, `rule_id`, `reason`, `status`)

#### Quy tắc Analytics Views & Text-to-SQL (FR-07, FR-10)
- Mỗi job chỉ được đếm **1 lần** trong kỳ (chọn snapshot mới nhất của `job_id`).
- Thống kê lương chỉ tính trên bản ghi có `salary_status = 'parsed'`, `currency = 'VND'`, `period = 'month'`, `salary_min > 0` và `salary_max <= 500_000_000` (loại outlier bất thường); **ẩn trung vị nếu cỡ mẫu `< 10` tin**.
- Mọi kết quả thống kê trả kèm: `sample_size`, `total_jobs`, `missing_rate`, `year_range`.

#### Vector Index (Qdrant `job_chunks` — FR-08, FR-09)
- Chunk tách theo từng section hợp lệ (`job_description`, `requirements`, `benefits`), độ dài mục tiêu **300–500 token**, overlap nhỏ nếu section vượt 500 token.
- Payload bắt buộc trên mỗi point: `point_id` (ổn định theo `job_id + snapshot_id + section + chunk_index`), `job_id`, `snapshot_id`, `section`, `role_family`, `province_or_city`, `published_year`, `text_hash`, `embedding_version`, `text`.

---

## 3. Tiêu chí nghiệm thu Data Contract (W1–W2)
- [ ] Nguồn `tinix_vn_jd_it` được đăng ký `approved` trong `docs/source_registry.yaml`; nguồn chưa duyệt bị từ chối khi chạy ingestion.
- [ ] Chạy lại cùng 1 partition `year` là **idempotent** (không nhân bản `raw_records`, `jobs`, `job_snapshots` hay Qdrant points).
- [ ] 100% bản ghi ở Gold truy vết được `job_id → job_sources → raw_records → Bronze`.
- [ ] Không có bản ghi nào ở Gold có `salary_min = 0` do chuyển đổi từ giá trị thiếu/`0 VND`.
