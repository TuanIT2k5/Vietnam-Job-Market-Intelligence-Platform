# Vietnam Job Market Intelligence Platform

Nền tảng giúp người tìm việc trong ngành CNTT tại Việt Nam tra cứu nhu cầu tuyển dụng, đọc bằng chứng từ mô tả công việc (JD) và chọn kỹ năng cần học dựa trên vị trí mục tiêu.

> **Trạng thái · Đề xuất thiết kế v1.0**  
> Tài liệu gốc của Phùng Tuấn Anh, ngày 26/12/2026. Các tính năng, API và chỉ tiêu dưới đây thuộc kế hoạch phát triển. Chưa có kết quả đo thực tế trong bộ tài liệu.

## Người dùng có thể tìm hiểu điều gì?

| Câu hỏi minh họa | Cách hệ thống dự kiến trả lời |
| --- | --- |
| Trong tháng trước, bao nhiêu tin Data Engineer tại Hà Nội nhắc đến Python? | Truy vấn PostgreSQL, trả số tin duy nhất, tổng số tin trong nhóm, bộ lọc và khoảng thời gian. |
| Các tin này yêu cầu dùng Python cho công việc gì? | Tìm đoạn JD liên quan, tổng hợp nhiệm vụ và dẫn nguồn kèm ngày thu thập. |
| CV của tôi đã thể hiện kỹ năng nào trong JD này? | Hiển thị đoạn bằng chứng để người dùng xác nhận hoặc sửa trước khi đối chiếu. |
| Tôi nên học gì trước? | Xếp ưu tiên theo yêu cầu JD và khoảng trống đã xác nhận, kèm bài tập và thời lượng dự kiến. |

MVP tập trung vào Software, Data và AI/ML, hỗ trợ JD tiếng Việt và tiếng Anh. Dự án dự kiến dùng 1–2 nguồn được phép sử dụng, hướng tới 1.000 tin duy nhất nếu nguồn đáp ứng. Mọi kết luận chỉ áp dụng cho mẫu đã thu thập.

Hệ thống không tự nộp đơn, chấm điểm ứng viên để tuyển dụng hay dự đoán lương cá nhân. Xử lý dữ liệu thời gian thực, phục vụ nhiều tổ chức độc lập và tinh chỉnh LLM nằm ngoài MVP.

## Kiến trúc dự kiến

```mermaid
flowchart TD
    A[API hoặc tệp được cấp phép] --> B[Bronze · Dữ liệu gốc]
    B --> C[Silver · Chuẩn hóa, loại trùng và NLP]
    C -->|Bản ghi lỗi| D[Cách ly và ghi lý do]
    C -->|Bản ghi hợp lệ| E[(PostgreSQL Gold)]
    E --> F[View thống kê]
    E --> G[Chia đoạn JD]
    G --> H[(Qdrant)]
    G --> I[BM25]
    H --> J[Tìm kiếm kết hợp và RAG]
    I --> J
    F --> K[Thống kê và Text-to-SQL]
    L[CV theo phiên] --> M[Trích xuất và xác nhận kỹ năng]
    M --> N[Đối chiếu và lập lộ trình]
    E -->|Yêu cầu JD| N
    J --> O[FastAPI]
    K --> O
    N --> O
    O --> P[React]
```

Dagster điều phối các bước xử lý theo nguồn và ngày, hỗ trợ chạy lại khi lỗi và nạp dữ liệu lịch sử. API chỉ gửi yêu cầu chạy tác vụ và trả mã theo dõi. Tần suất dự kiến là hằng ngày nếu nguồn cho phép.

| Thành phần | Công nghệ dự kiến |
| --- | --- |
| Thu thập và lưu bản gốc | Python, API, tệp hoặc Scrapy khi được phép, lưu cục bộ hoặc MinIO |
| Xử lý và kiểm tra | Pandas, Pandera, Parquet, spaCy, từ điển và biểu thức chính quy |
| Tìm kiếm | BM25, Qdrant, BGE-M3 hoặc mô hình đa ngôn ngữ nhẹ hơn |
| Ứng dụng | FastAPI, React, LLM qua API, Docker Compose |

Máy phát triển dự kiến có 16 GB RAM. Cần đo mức sử dụng bộ nhớ khi tạo embedding trước khi chọn mô hình chạy cục bộ.

## Yêu cầu chức năng

| Mã | Phạm vi và điều kiện chấp nhận |
| --- | --- |
| FR-01 | Quản lý nguồn: cấu hình nơi lấy dữ liệu, loại nguồn, quyền sử dụng, lịch chạy; nguồn chưa được phê duyệt không được kích hoạt. |
| FR-02 | Ingestion: tải dữ liệu qua API/file/crawler phù hợp; lưu raw payload, URL/ID nguồn, fetched_at, hash; retry có giới hạn, log lỗi. |
| FR-03 | Làm sạch: chuẩn Unicode, HTML, thời gian, địa điểm; bản ghi không đủ trường tối thiểu chuyển quarantine và có lý do. |
| FR-04 | Dedup: phát hiện cùng ID/URL/hash, sau đó fuzzy matching; lưu canonical ID và liên kết các bản ghi nguồn, không tự gộp nếu không chắc chắn. |
| FR-05 | NLP: trích kỹ năng, chức danh, seniority, hình thức làm việc, yêu cầu kinh nghiệm; lưu bằng chứng văn bản và trạng thái unknown. |
| FR-06 | Chuẩn hóa lương: min/max, currency, period, gross/net/unknown, negotiable; giữ bản gốc, không đổi lương thiếu thành 0. |
| FR-07 | Analytics: lọc theo ngày/khu vực/nghề; số tin duy nhất, top kỹ năng, phân bố seniority, median lương công bố có cỡ mẫu. |
| FR-08 | Search: tìm tin theo từ khóa và ngữ nghĩa; lọc theo metadata, xem JD gốc và thời điểm thu thập. |
| FR-09 | RAG: giải đáp trên JD, dẫn nguồn tin thật sự được truy xuất; từ chối hoặc báo thiếu dữ liệu nếu chứng cứ không đủ. |
| FR-10 | Text-to-SQL: truy vấn view cho phép, chỉ đọc, trả bảng/kết quả và phạm vi thời gian; chặn câu truy vấn không hợp lệ. |
| FR-11 | CV–JD: người dùng chủ động tải CV, phân tích kỹ năng có bằng chứng, so với JD; cho phép xác nhận/sửa kỹ năng, không dùng làm điểm tuyển dụng. |
| FR-12 | Career roadmap: đề xuất mục tiêu học theo khoảng trống kỹ năng, ưu tiên, bài tập và thứ tự; nêu nguồn JD và giới hạn. |
| FR-13 | Vận hành: hiển thị số bản ghi, tỷ lệ lỗi/duplicate, lần chạy gần nhất, trạng thái index, cho phép chạy lại có kiểm soát. |

## Dữ liệu và cách đọc chỉ số

Trước khi kích hoạt nguồn, cần ghi nhận quyền thu thập tự động, lưu trữ, xử lý và hiển thị JD. Tệp robots.txt chỉ cung cấp hướng dẫn truy cập. Nếu chưa xác nhận được quyền, dùng bộ dữ liệu được cấp phép hoặc mẫu tự tạo có nhãn demo.

| Lớp | Dữ liệu và quy tắc |
| --- | --- |
| Bronze | Giữ nguyên nội dung gốc và lưu đường dẫn, mã nguồn, thời điểm tải, mã băm, phiên bản schema. |
| Silver | Chuẩn Unicode NFC, ngày giờ và địa điểm. So khớp ID, URL, nội dung rồi mới xét độ tương đồng. Giữ riêng các cặp chưa chắc chắn. |
| Gold | Lưu tin chuẩn, phiên bản quan sát và bằng chứng kỹ năng. Liên kết mỗi đoạn tìm kiếm với đúng tin và phiên bản JD. |

**Ví dụ minh họa.** Ba lần quan sát cùng một tin có nội dung giống nhau chỉ đóng góp một tin cho chỉ số số tin duy nhất trong kỳ. Nếu JD nhắc Python bốn lần, tin đó vẫn chỉ đóng góp một lần cho thống kê Python.

- **Thời gian.** Phân biệt ngày đăng, ngày thu thập và ngày hết hạn. Lưu UTC, hiển thị theo Asia/Ho_Chi_Minh. Tin biến mất khỏi nguồn chưa đủ để kết luận công ty đã tuyển xong.
- **Lương.** Giữ nguyên chuỗi gốc, tách đơn vị tiền tệ, kỳ trả và gross/net. Ưu tiên VND/tháng, chỉ quy đổi khi có tỷ giá kèm ngày. Ẩn thống kê lương của nhóm dưới 10 tin hợp lệ theo ngưỡng đề xuất.
- **Độ phủ.** Mỗi biểu đồ cần ghi nguồn, bộ lọc, khoảng thời gian, số tin duy nhất và tỷ lệ thiếu. Ví dụ, nếu chỉ 8 trong 50 tin có lương hợp lệ, hiển thị cỡ mẫu 8/50 và ẩn trung vị.

### Mô hình dữ liệu đề xuất

| Bảng hoặc collection | Trường chính |
| --- | --- |
| sources | id, name, type, access_policy, schedule, enabled |
| ingestion_runs | id, source_id, started_at, status, counts, error_summary |
| raw_records | id, source_id, source_job_id, raw_uri, content_hash, fetched_at |
| jobs | id, title_raw, title_norm, company, location_id, seniority, employment_type, description, status, first_seen_at, last_seen_at |
| job_sources | job_id, raw_id, source_url, published_at, fetched_at; unique(job_id, raw_id) |
| job_snapshots | id, job_id, observed_at, version_hash, salary_min, salary_max, currency, period, gross_net, salary_raw, description_version |
| skills / job_skills | skill_id, name, alias; job_id, snapshot_id, skill_id, requirement, evidence, confidence |
| locations | id, province_or_city, district_optional, remote_flag |
| quality_issues | id, raw_id, rule_id, reason, status |
| Qdrant: job_chunks | point_id, job_id, snapshot_id, chunk_id, section, source_url, hash, embedding_version, text |

## AI và bảo vệ dữ liệu

### Hỏi đáp có dẫn nguồn

Chia JD theo trách nhiệm, yêu cầu và quyền lợi, thử độ dài 300–500 token mỗi đoạn. Sau khi lọc theo thông tin tin tuyển dụng, hệ thống kết hợp thứ hạng tìm kiếm ngữ nghĩa và BM25 bằng Reciprocal Rank Fusion (RRF). Có thể bổ sung bước xếp hạng lại nếu còn thời gian.

Mỗi trích dẫn phải thuộc các đoạn đã truy xuất. Khi đánh giá, cần kiểm tra cả việc đoạn trích có thực sự hỗ trợ câu trả lời hay không. Nếu thiếu bằng chứng, trợ lý nêu rõ giới hạn. Nội dung JD và CV chỉ được xử lý như dữ liệu đầu vào.

### Truy vấn thống kê

Bộ định tuyến chuyển câu hỏi định lượng sang Text-to-SQL. Mô hình chỉ nhận cấu trúc các view được phép. Dịch vụ kiểm tra cây cú pháp SQL, chỉ nhận một truy vấn SELECT với bảng, cột và hàm đã phê duyệt. PostgreSQL dùng quyền chỉ đọc, giới hạn 200 dòng và thời gian 3–5 giây. Nếu thiếu điều kiện quan trọng, trợ lý hỏi lại trước khi truy vấn.

### Đối chiếu CV với JD

Người dùng đồng ý xử lý trước khi tải PDF hoặc DOCX, dung lượng đề xuất tối đa 5 MB. Hệ thống kiểm tra loại tệp, che thông tin nhận dạng trước khi gọi LLM và cho người dùng xác nhận kỹ năng. Nếu nhà cung cấp chưa bảo đảm quyền riêng tư, xử lý cục bộ và chỉ gửi danh sách kỹ năng đã xác nhận.

**Độ bao phủ kỹ năng** = tổng trọng số kỹ năng khớp / tổng trọng số yêu cầu đã xác nhận. Bỏ qua phép tính nếu mẫu số bằng 0. Khi CV thiếu bằng chứng, người dùng có thể bổ sung trước khi hệ thống lập lộ trình.

CV chỉ tồn tại trong phiên, không đi vào nhật ký, bộ nhớ đệm hay chỉ mục tìm kiếm chung. Xóa dữ liệu khi kết thúc phiên hoặc theo yêu cầu.

## API dự kiến

| Phương thức và đường dẫn | Đầu vào, kết quả và lỗi chính |
| --- | --- |
| `GET /api/jobs` | q, mode (keyword/semantic), location, skill, seniority, page → danh sách; 400 bộ lọc sai. |
| `GET /api/jobs/{id}` | JD, metadata, lương bản gốc, nguồn, snapshot; 404. |
| `GET /api/analytics` | from, to, role, location → counts, trends, salary_sample, missing_rate; 400 ngày sai. |
| `POST /api/chat` | question, filters → answer, citations[], mode, limitations; 429 giới hạn, 503 dịch vụ lỗi. |
| `POST /api/analytics/query` | question → validated_sql, columns, rows, filters, limitations; 422 truy vấn bị từ chối. |
| `POST /api/cv/analyze` | multipart file, job_id → skill evidence, matched/missing/unknown, coverage; 413/415 kích thước/định dạng. |
| `DELETE /api/cv/session` | Session hiện tại → 204 sau khi xóa tệp và dữ liệu CV tạm; 404 nếu không có. |
| `POST /api/career/roadmap` | confirmed_skills, target_job_ids → structured steps[], citations[]; 422 input thiếu. |
| `GET /api/admin/pipeline` | admin only → run status, counts, quality report, index lag; 401/403. |
| `POST /api/admin/runs` | admin only, source_id, date partition → run_id; 409 trùng run. |

## Kế hoạch gốc trong 8 tuần

Một người thực hiện 32 tác vụ, mỗi tuần 18 giờ, tổng cộng **144 giờ** gồm lập trình, kiểm thử và tài liệu. Các tuần được tính từ thời điểm khởi động dự án.

| Tuần | Trọng tâm | Đầu ra |
| --- | --- | --- |
| 1 | Nguồn, ingestion, profiling | Raw data + source report |
| 2 | Cleaning, validation, dedup | Silver pipeline + DQ report |
| 3 | NLP, salary, Gold schema | Gold database + extraction audit |
| 4 | Dagster, analytics, API | Scheduled ETL + analytics API |
| 5 | Hybrid RAG | Search/chat có citations |
| 6 | SQL Agent, CV–JD | Read-only SQL + CV matching |
| 7 | Career roadmap, React UI | Integrated MVP |
| 8 | Benchmark, security, release | Portfolio release + report |

<details>
<summary>Chi tiết 32 tác vụ và phụ thuộc theo WBS</summary>

Mã phụ thuộc rút gọn thuộc cùng tuần với tác vụ hiện tại. Ví dụ, 02 trong dòng W1-03 tương ứng với W1-02.

| Mã | Công việc | Giờ | Phụ thuộc | Minh chứng |
| --- | --- | --- | --- | --- |
| W1-01 | Lập scope, repo, config, quyết định kiến trúc | 4 | — | README, env mẫu, data contract |
| W1-02 | Kiểm tra quyền và mẫu 1–2 nguồn | 4 | 01 | Source registry và quyết định go/no-go |
| W1-03 | Adapter file/API/crawler được phép | 6 | 02 | Raw payload, hash, manifest, retry |
| W1-04 | Test, log và báo cáo profiling raw | 4 | 03 | Fixture, thống kê null, duplicate sơ bộ |
| W2-01 | Parser HTML/JSON/CSV + schema | 4 | W1-03 | Record parse hợp lệ, raw pointer |
| W2-02 | Normalize Unicode, ngày, địa điểm | 4 | 01 | Test edge cases, unknown |
| W2-03 | Dedup exact + fuzzy và mapping | 6 | 02 | Canonical ID, test không gộp nhầm |
| W2-04 | Quarantine, Pandera, Silver Parquet | 4 | 03 | Quality report, rerun idempotent |
| W3-01 | Taxonomy ngành, skill alias, seniority | 4 | W2-04 | Từ điển có version, fixture |
| W3-02 | Extract skill/requirement/evidence | 5 | 01 | spaCy + regex/dictionary; mẫu gán nhãn |
| W3-03 | Normalize salary và cờ không rõ | 4 | W2-02 | Test VND/ngoại tệ/kỳ/Gross-net |
| W3-04 | PostgreSQL migrations + Gold load | 5 | 02, 03 | FK, snapshot, provenance và upsert |
| W4-01 | Dagster asset/job, partition, schedule | 5 | W3-04 | Run có lineage, retry, backfill |
| W4-02 | Views, KPI, salary sample, tests | 5 | W3-04 | SQL view có filter + counts |
| W4-03 | FastAPI jobs/analytics endpoints | 5 | 02 | OpenAPI, pagination, 400/404 |
| W4-04 | Run metrics, retry contract, integration | 3 | 01, 03 | Run log + kiểm thử recovery |
| W5-01 | Chunk JD theo section, metadata | 4 | W3-04 | Chunk ID ổn định, citation pointer |
| W5-02 | Embed/Qdrant upsert, BM25 index | 5 | 01 | Index rebuild + update/delete |
| W5-03 | Hybrid RRF, filter, reranker P1 | 5 | 02 | Baseline dense vs hybrid |
| W5-04 | Chat API, citation check, refusal | 4 | 03 | Answer schema, smoke tests |
| W6-01 | Router và schema prompt SQL | 4 | W4-02, W5-04 | Intent routing, SQL output |
| W6-02 | AST gate, role read-only, SQL API | 5 | 01 | Allowlist, timeout, attack tests |
| W6-03 | CV upload, parse, che PII, consent | 4 | W3-01 | Tạm thời, giới hạn file, xóa |
| W6-04 | Match evidence + coverage + API | 5 | 03, W4-03 | Matched/missing/unknown; tests |
| W7-01 | Roadmap prompt/schema/citations | 4 | W6-04, W5-04 | Roadmap cấu trúc + evidence |
| W7-02 | Dashboard và Job Explorer | 5 | W4-03, W5-03 | Filter/KPI/search/source link |
| W7-03 | Chat, SQL result, CV Lab UI | 6 | W6-02, W6-04, 01 | Luồng sử dụng tích hợp, xóa CV |
| W7-04 | Admin UI/auth, run trigger | 3 | W4-04 | 401/403, run status, retry |
| W8-01 | Audit data quality và audit 100 JD | 4 | W3-04, W4-04 | Báo cáo DQ/extraction/dedup |
| W8-02 | RAG 50 câu, SQL 30 câu, benchmark | 6 | W5-04, W6-02 | Metrics, latency, failure analysis |
| W8-03 | Security/E2E, fix và regression | 4 | W7-04 | Prompt injection/PII/SQL gate |
| W8-04 | Docker, README, demo và release | 4 | 01, 02, 03 | Compose, diagram, demo, report |

</details>

## Mục tiêu nghiệm thu

| Mã | Mục tiêu đề xuất, chưa đo |
| --- | --- |
| NFR-01 | Idempotency: chạy lại 1 partition không tăng số canonical job hoặc vector nếu dữ liệu không đổi; kiểm tra recovery sau lỗi. |
| NFR-02 | Chất lượng: 100% Gold có job_id và provenance; không có khóa trùng; 100% record Gold đạt schema; báo tỷ lệ pass trên tổng record đã parse (mục tiêu ≥95%); lấy mẫu 100 JD đánh giá extraction/dedup. |
| NFR-03 | RAG evaluation: 50 câu gán nhãn (30 retrieval, 10 multi-source, 10 thiếu chứng cứ); Recall@10 ≥0,80 trên câu answerable có nhãn, citations hợp lệ 100%; báo Faithfulness và latency. |
| NFR-04 | Text-to-SQL: 30 câu hỏi có gold query/result, execution accuracy ≥80%; toàn bộ test DDL/DML, multi-statement, truy cập ngoài allowlist bị chặn. |
| NFR-05 | Hiệu năng: trên môi trường demo và corpus mục tiêu 1.000 tin duy nhất nếu nguồn cho phép, dashboard p95 ≤2s và chat p95 ≤12s (không tính sự cố provider); báo cấu hình và cỡ mẫu. |
| NFR-06 | Bảo mật: secret qua env, admin auth, file validation, read-only SQL, rate limit, user consent, không log CV/PII; kiểm thử prompt injection và xóa dữ liệu. |
| NFR-07 | Khả năng vận hành: Docker Compose, README, dữ liệu demo được cấp phép, logging không lộ bí mật, backup và hướng dẫn rebuild index; test unit/integration/E2E. |

Khi phát hành, báo cáo cần ghi rõ mục tiêu, kết quả đo, cỡ mẫu, cấu hình máy, phiên bản mô hình và nguyên nhân của từng mục chưa đạt. Nếu có dưới 100 JD, kiểm tra toàn bộ và công bố cỡ mẫu thực tế. Đánh giá riêng khả năng từ chối trên 10 câu thiếu bằng chứng.

### Danh sách kiểm tra trước khi bàn giao

- [ ] Chạy lại một phân vùng và kiểm tra khả năng phục hồi sau lỗi.
- [ ] Đối chiếu KPI trên giao diện và kết quả SQL với dữ liệu mẫu tính tay.
- [ ] Kiểm tra liên kết trích dẫn sau khi JD thay đổi hoặc bị gỡ.
- [ ] Kiểm tra phân quyền quản trị, giới hạn tần suất, xóa CV và nhật ký.
- [ ] Chạy thử từ bản sao mã nguồn sạch với Docker Compose và dữ liệu demo được phép chia sẻ.
- [ ] Bàn giao hướng dẫn cấu hình, từ điển dữ liệu, tài liệu API, sao lưu, tạo lại chỉ mục và báo cáo đánh giá.

## Đề xuất điều chỉnh sau khi rà soát

Các mục dưới đây cần được thống nhất trước khi thay đổi kế hoạch gốc.

1. **Tuần 1 — Chốt nguồn.** Kiểm tra tỷ lệ tin có JD đầy đủ, lương và ngày đăng. Nếu chỉ có một ảnh chụp dữ liệu tại một thời điểm, giới hạn báo cáo ở mô tả mẫu hiện có.
2. **Tuần 2–3 — Chốt cách đếm.** Tách lần quan sát khỏi phiên bản nội dung. Quy định cách tính trung vị với khoảng lương, cách xử lý tin chỉ có một cận và cách đếm tin có nhiều địa điểm.
3. **Tuần 3–6 — Chuẩn bị bộ đánh giá.** Gán nhãn JD, soạn câu hỏi và kết quả SQL chuẩn trong lúc xây dựng từng module. Tách câu dùng để tinh chỉnh khỏi câu dùng để nghiệm thu.
4. **Tuần 4–7 — Tích hợp sớm.** Dựng dashboard tối giản khi API thống kê ổn định. Chốt trọng số kỹ năng và thời hạn phiên CV trước khi xây dựng CV Lab.
5. **Nếu tiến độ bị trễ.** Giảm còn một nguồn và bỏ bước xếp hạng lại trước. Nếu vẫn thiếu thời gian, cân nhắc chuyển CV và lộ trình sang bản kế tiếp hoặc kéo dài kế hoạch lên 14 tuần với 18 giờ mỗi tuần. Đây là phương án dự phòng, chưa được phê duyệt.

## Tài liệu tham chiếu

- `01_Dac_ta_Vietnam_Job_Market_Intelligence.docx` — phạm vi, kiến trúc và tiêu chí nghiệm thu.
- `02_Phan_ra_cong_viec_WBS.docx` — mã tác vụ, thời lượng, phụ thuộc và đầu ra.
- `03_Ke_hoach_trien_khai_8_tuan.docx` — trình tự triển khai và điều kiện bàn giao mỗi tuần.

