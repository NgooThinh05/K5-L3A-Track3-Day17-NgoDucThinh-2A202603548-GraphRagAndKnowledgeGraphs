# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Ngô Đức Thịnh · **MSSV:** 2A202603548 · **Provider / model:** `LLM_PROVIDER=openai` (OpenRouter), `MODEL_STRONG=openai/gpt-6-luna-pro` (`compile_wiki` dùng `openai/gpt-6-sol` cho 22 bài tổng hợp chủ đề trước khi đổi sang `openai/gpt-6-luna-pro`; toàn bộ 6 hệ thống trong benchmark dùng cùng `openai/gpt-6-luna-pro`), `MODEL_FAST=openai/gpt-6-luna`

## 0. Đọc repo (mục 0.1)

1. **Tính công bằng & hạch toán token đa luồng (`kb/llm.py`):** Mọi hệ thống đều gọi chung `flat_rag.generate()` với cùng `ANSWER_SYSTEM`, cùng `MODEL_STRONG` và `max_tokens=500`, chỉ khác `context` đầu vào nên chênh lệch accuracy phản ánh đúng chất lượng retrieval/cấu trúc tri thức. Mỗi luồng dùng `threading.local()` (`_local.usage`); trong `imap()`, mỗi worker `reset_usage()` đầu/cuối tác vụ rồi dùng `_lock` gọi `_merge(parent, child)` để cộng dồn token, số call và latency gốc (kể cả khi cache hit) về luồng cha chính xác, không mất dữ liệu do race condition.
2. **Metadata trang (`kb/crawl.py`):** Mỗi tệp trong `data/raw/*.md` có `url`, `title`, `section`, `prev`, `next`, `links`, `symbols`, kèm `slug` (từ tên tệp) và `markdown`. Trong đó `prev`/`next`/`links`/`symbols` được dùng ở Part 5 (`deterministic_layer`) để dựng cạnh `NEXT`, `LINKS_TO`, `MENTIONS`, `MEMBER_OF`; riêng `links` và `next` còn được dùng cho tool `follow_links` ở Part 3.
3. **Các loại câu hỏi (`data/questions.json`):** Gồm 6 nhóm trên 25 câu: `single_hop` (13), `multi_hop` (4), `cross_component` (3), `aggregation` (2), `unanswerable` (2), `conflict` (1). Dự đoán ban đầu: `flat` sẽ yếu ở `multi_hop`, `cross_component`, `conflict` (`q11`), và dễ bịa câu trả lời ở `unanswerable` (`q24`–`q25`) do các chunk rời rạc chỉ nhìn thấy một phần sự thật.

## 1. Khám phá corpus

| Section | Số trang | Section | Số trang |
|---|---:|---|---:|
| `timeline-js` | 24 | `best-practices` | 7 |
| `timeline-react` | 21 | `integrations` | 6 |
| `examples` | 13 | `about` | 5 |
| `features` | 12 | `graph-nexus` | 3 |
| `installing` | 10 | `site` | 1 |
| `basics` | 8 | **Tổng** | **110** |

- **Trang dài nhất / ngắn nhất:** `graph-nexus-timeline-js-api` (41,246 ký tự) / `examples-teammessages` (105 ký tự).
- **Số cặp gần trùng:** **16 cặp** (`Jaccard >= 0.5` trên shingle 5 từ giữa các section khác nhau, đều là `timeline-react-*` ↔ `timeline-js-*`).
- **Top symbol API:** `Chart.load` (12 trang), `Chart.layout` (10), `Chart.foreground` (8), `Chart.setProperties` / `Graph.neighbours` / `Chart.options` / `Chart.merge` / `Chart.expand` (cùng 6).
- **Nhận xét:** Corpus có 16 trang Timeline React lặp lại gần như nguyên văn Timeline JS khiến top-k chunk dễ bị loãng bởi bản sao. Đồng thời, thông tin tương tác giữa các tính năng (như `combos`–`map-mode` hay `selfLinks`–`centrality`) và các tuyên bố mâu thuẫn (PDF Export vs Security/Third-party Libraries) nằm rải ở nhiều trang khác nhau, khiến retrieval theo từng chunk đơn lẻ dễ bỏ sót vế còn lại.

## 2. Chunking, BM25, flat RAG

| Câu hỏi | Gold page(s) | `fixed` top-6 recall | `heading` top-6 recall |
|---|---|---:|---:|
| `q01` (WebGL support) | `graph-nexus-integrations-webgl` | 1.00 | 1.00 |
| `q06` (selfLinks + centrality) | `...-self-links`, `...-graph-centrality` | 1.00 | 1.00 |
| `q09` (combos + map mode) | `...-map-mode`, `...-combos` | 0.50 | 0.50 |
| `q10` (3D view + map mode) | `...-3d-view`, `...-map-mode` | 0.50 | 0.50 |
| `q11` (PDF dependencies) | `...-pdf-export`, `...-security`, `...-third-party-libraries` | **0.67** | **1.00** |
| `q17` (aggregate links beta) | `...-aggregate-links`, `...-alpha-beta-features` | 1.00 | 1.00 |
| `q23` (combos performance) | `...-performance`, `...-combos`, `...-layout-basics` | 1.00 | 1.00 |
| **Trung bình (23 câu có gold)** | — | **92.03%** | **93.48%** |

**Vai trò breadcrumb và tokenizer:** Nhiều mục con ngắn (ví dụ `## Dependencies` trong trang *PDF Export*) chỉ viết *"None. The PDF writer is built into Nexus..."* mà không lặp lại tên tính năng; gắn breadcrumb `PDF Export > Dependencies` giúp BM25 ghép đúng ngữ cảnh trang vào chunk nhỏ, nâng recall `q11` từ `0.67` lên `1.00`. Tokenizer `tokenize()` tách tên dạng chấm và `camelCase` (`GraphNexus.webGLSupport()` → `graphnexus.webglsupport`, `graphnexus`, `webglsupport`, `web`, `gl`, `support`) giúp truy vấn ngôn ngữ tự nhiên khớp thẳng với tên hàm/tuỳ chọn API.

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---:|---|---|
| `q01` (`single_hop`) | 1 | `answer()` (`sufficient=True`) | Đủ ngữ cảnh ngay từ initial search |
| `q07` (`aggregation`) | 4 | `search` (3 lần tinh chỉnh độ đo) → `answer()` (`sufficient=True`) | Đủ ngữ cảnh ở bước 4 (nâng điểm từ 0.5 lên 1.0) |
| `q13` (`single_hop`) | 2 | `open_page(graph-nexus-timeline-js-migration)` → `answer()` | Đủ ngữ cảnh sau khi đọc toàn trang |
| `q24` (`unanswerable`) | 4 | 4 × `search` (lần 4 `added=0`) | Bị kẹt không thêm bằng chứng mới (`sufficient=False`) |
| `q25` (`unanswerable`) | 4 | 3 × `search` + `open_page(...-importing-graph-nexus)` | Hết ngân sách `max_steps=4` (`sufficient=False`) |

*(Ghi chú: trên 25 câu, `judge` của `gpt-6-luna` không chọn `follow_links` mà chủ yếu dùng `search`/`open_page`; nhiều câu multi-hop như `q06`, `q23` dừng ở bước 1 vì top-4 initial search đã đủ.)*  
**Chi phí so với `flat`:** `agentic` tốn **2.52 LLM calls/câu** (+1.52 calls `MODEL_FAST`), **5,850 / 503** tokens và **\$0.00084/câu** (so với `flat` **1.0 call**, **4,688 / 314** tokens, **\$0.00063/câu**; latency 11.70s vs 6.90s), đổi lại tăng accuracy từ **84% → 86%** (cải thiện `q07`, `q13`).

## 4. Compiled wiki

- **Mâu thuẫn PDF tìm được trong `data/wiki/_lint.md` (trích nguyên văn):**
  - `dependencies-security`: `CONFLICT: PDF export requires importing PDFKit and optionally SVG-to-PDFKit [graph-nexus-about-security] vs PDF export requires no extra dependencies, imports, or script tags [graph-nexus-features-pdf-export].`
  - `export`: `CONFLICT: PDF export requires no extra dependencies, imports or script tags [graph-nexus-features-pdf-export] vs PDF export uses PDFKit and can also use SVG-to-PDFKit [graph-nexus-integrations-third-party-libraries].`
- **Kiểm chứng trên trang gốc:** Chính xác hoàn toàn — [graph-nexus-features-pdf-export.md](file:///c:/hoctap/AI/VinAIthucchien/LAB/Lab17/K5-L3A-Track3-Day17-NgoDucThinh-2A202603548-GraphRagAndKnowledgeGraphs/data/raw/graph-nexus-features-pdf-export.md#L18-L20) ghi *"None. The PDF writer is built into Nexus, so there is nothing extra to install, import or load with a script tag."*, trái ngược với [graph-nexus-about-security.md](file:///c:/hoctap/AI/VinAIthucchien/LAB/Lab17/K5-L3A-Track3-Day17-NgoDucThinh-2A202603548-GraphRagAndKnowledgeGraphs/data/raw/graph-nexus-about-security.md#L27) (*"importing PDFKit and optionally SVG-to-PDFKit"*) và [graph-nexus-integrations-third-party-libraries.md](file:///c:/hoctap/AI/VinAIthucchien/LAB/Lab17/K5-L3A-Track3-Day17-NgoDucThinh-2A202603548-GraphRagAndKnowledgeGraphs/data/raw/graph-nexus-integrations-third-party-libraries.md#L25).
- **Chi phí index wiki (`out/index_costs.json`):** **122 lời gọi** (100 enrich + 22 compile; cộng thêm 19 lời gọi ở lần smoke test 10 trang đầu), **196,481 token vào / 57,022 token ra**, **\$0.3998** (chạy `compile_topic` bằng `gpt-6-sol` \$2/\$10 trước khi đổi sang `gpt-6-luna-pro`).

## 5. Knowledge graph

Tổng cộng **1,045 node** và **3,334 cạnh** qua 3 lớp:

| Loại node | Số lượng | Lớp / Quan hệ | Số lượng |
|---|---:|---|---:|
| `Symbol` / `Page` / `Section` / `Object` | 266 / 110 / 11 / 11 | **deterministic** (`MENTIONS`, `LINKS_TO`, `MEMBER_OF`, `IN_SECTION`, `NEXT`) | **1,242** (434 / 347 / 256 / 110 / 95) |
| `Feature` / `Value` / `Option` | 179 / 134 / 120 | **llm** (`CONFIGURED_BY`, `REQUIRES`, `DEFAULT_IS`, `PART_OF`, `IGNORES`, `ALTERNATIVE_TO`, `INCOMPATIBLE_WITH`, `REPLACED_BY`) | **647** (224 / 124 / 115 / 93 / 36 / 29 / 16 / 10) |
| `Component` / `Method` / `Event` / `Library` / `Mode` | 76 / 60 / 29 / 28 / 21 | **derived** (`MENTIONED_IN`, `RELATED`) | **1,445** (981 / 464) |

- **Tỉ lệ triple bị loại:** sau khi đặt `LLM_MIN_MAX_TOKENS=6000` (tránh cắt cụt JSON do reasoning token), cả 647 triple từ 110 trang đều đúng ontology và qua `evidence_ok` (**sai ontology 0.0%**, **sai evidence 0.0%**).
- **3 triple hữu ích nhất:**
  1. `PDF chart export -[REQUIRES]-> PDFKit` `[graph-nexus-about-security]` — bắt đúng phụ thuộc gây mâu thuẫn ở `q11`.
  2. `map mode -[IGNORES]-> view3d` `[graph-nexus-features-3d-view]` — trích đúng câu *"Map mode is always 2D: `view3d` is ignored while a map is shown."* (trả lời thẳng `q10`).
  3. `layouts -[IGNORES]-> items inside combos` `[graph-nexus-about-performance]` — nối trực tiếp ý tối ưu hiệu năng cho `q23`.
- **1 triple sai/nhiễu lọt qua bộ lọc:** `[graph-nexus-timeline-js-handling-time]` `Higher Resolution Time -[PART_OF]-> Handling Time` với `evidence: "## Higher Resolution Time"`. Lọt qua `evidence_ok()` vì hàm này chỉ kiểm tra chuỗi con/trùng từ (≥ 70%) trên văn bản trang; dòng tiêu đề xuất hiện nguyên văn nhưng bản thân bằng chứng không hề chứng minh quan hệ `PART_OF` với `Handling Time`. (Tương tự, `pan -[DEFAULT_IS]-> 0.3` dùng trích dẫn `"amountnumberdefault: 0.3"` dù `0.3` là mặc định của tham số `amount`, không phải của hàm `pan`.)

## 6. GraphRAG

- **`q11` (mâu thuẫn PDF):** Subgraph của `graph` (40-hub cut-off) có **128 node, 284 cạnh**, 6 trang gắn passage gồm `pdf-export`, `chart-export`, `api`, `plain-javascript`, `rollup`, `architecture` (còn `flat` top-6 lấy `third-party-libraries`, `about-security`, `architecture`, `graph-nexus`, `chart-export`, `pdf-export` — recall **100%**). Tuy 40 fact của `graph` có `[about-security]` và `[third-party-libraries]` nói về `PDFKit`, nhưng đoạn gắn cho `pdf-export` lại là chunk `#0` (*Introduction*) thay vì `#1` (*Dependencies*), cộng thêm ontology đóng không có quan hệ phủ định kiểu `HAS_NO_DEPENDENCY`, nên `graph` và `hybrid` đều chỉ trả lời vế PDFKit (`score=0.5`).
- **Bỏ hub cut-off (`HUB_DEGREE = ∞`):** Subgraph trên `q11` phình gần gấp đôi lên **246 node, 611 cạnh** và ngữ cảnh tăng lên 3,054 token vì đi xuyên qua các hub bậc cao (`ent:nexus`, `page:graph-nexus-api`), nhưng câu trả lời không khá hơn (vẫn `score=0.5`, chỉ nói PDFKit). Hub cut-off giúp chặn nhiễu và giữ kích thước subgraph ổn định.

## 7. Benchmark

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---:|---:|---:|---:|---:|---:|---:|
| `closed_book` | 34% | 0% | 15.16 | 1.0 | 3087 / 1743 | 0.0012 | 0 |
| `flat` | 84% | 93% | 6.90 | 1.0 | 4688 / 314 | 0.0006 | 0 |
| `agentic` | **86%** | 92% | 11.70 | 2.5 | 5850 / 503 | 0.0008 | 0 |
| `wiki` | 74% | **98%** | 6.72 | 1.0 | 5589 / 336 | 0.0007 | 0 |
| `graph` | 76% | 74% | 7.43 | 1.0 | 9709 / 313 | 0.0011 | 0 |
| `hybrid` | **86%** | **98%** | 7.76 | 1.0 | 10218 / 330 | 0.0012 | 0 |

*(Bảng đầy đủ theo loại câu và từng câu xem tại [out/benchmark.md](file:///c:/hoctap/AI/VinAIthucchien/LAB/Lab17/K5-L3A-Track3-Day17-NgoDucThinh-2A202603548-GraphRagAndKnowledgeGraphs/out/benchmark.md).)*

1. **Hệ thống thắng theo loại câu:** `agentic` mạnh nhất ở `single_hop` (**96%** — ví dụ `q13` dùng `open_page` lấy trọn trang migration đạt 1.0 vs `flat` 0.5) và `aggregation` (**100%** — `q07` search 3 bước đủ `betweenness` đạt 1.0 vs `flat` 0.5). `hybrid` đạt **100%** ở `cross_component` (như `q09`: graph nối `combos ↔ map-mode` giúp sửa lỗi thiếu ý của `flat` 0.5), `aggregation` (**100%**) và `unanswerable` (**100%** — tránh được lỗi `q25` của `flat`/`agentic` bịa `npm install` cho Svelte). Duy nhất `wiki` thắng tuyệt đối ở `conflict` (`q11`: **100%** vs 50% của các hệ thống khác) nhờ dòng `CONFLICT:` biên dịch sẵn.
2. **Recall vs Accuracy:** Recall cao không đảm bảo accuracy cao. `wiki` có gold-page recall cao nhất (**98%**) nhưng accuracy thấp nhất nhóm retrieval (**74%**) vì các trang wiki tóm tắt làm mất chi tiết lẻ: ở `q03`, `q09`, `q15`, `q21` dù `recall=1.0` nhưng `wiki` đều trả lời *"does not cover this"* (`score=0.0`). Ngay cả `flat` cũng có các ca `recall=1.0` nhưng `score=0.5` như `q11` (trúng chunk Introduction của `pdf-export` thay vì mục Dependencies) hay `q12` (thiếu ý xuất SVG cho Unicode).
3. **Điểm hoà vốn:** Chi phí index một lần: `wiki` **\$0.3998** (`out/index_costs.json`), `graph` **\$0.2576** (816,839 in / 351,922 out, 110 calls). Khi suy luận, `flat` rẻ nhất (**\$0.00063/câu**), còn `wiki` (**\$0.00073/câu**) và `graph` (**\$0.00113/câu**) đều tốn nhiều token đầu vào hơn `flat` (5.6K và 9.7K vs 4.7K) nên **không bao giờ hoà vốn về tiền token so với `flat`**. Nếu so với `agentic` (**\$0.00084/câu**), `wiki` tiết kiệm \$0.00011/câu → cần khoảng **3,635 câu hỏi** mới bù chi phí index (chỉ hợp lý về chất lượng ở tác vụ có mâu thuẫn hoặc cross-component).
4. **Kiểm tra tay judge & khoảng tin cậy bootstrap (1,000 lần, seed=42):**
   - Kiểm tra tay 5 câu ngẫu nhiên theo tiêu chí: `flat q11` (0.5), `wiki q11` (1.0), `wiki q03` (0.0), `flat q25` (0.0), `graph q09` (1.0) → **đồng ý 5/5 (100%)**. Khi dùng cùng `openai/gpt-6-luna-pro` làm generator và judge, dễ xảy ra *self-preference bias* và *verbosity bias* (câu dài thêm chi tiết phụ nhưng không mâu thuẫn vẫn được 1.0, như `agentic q07`).
   - Bootstrap 95% CI hiệu accuracy so với `flat`: `agentic` **+2.0 pp [-4.0, +10.0]**, `hybrid` **+2.0 pp [-10.0, +16.0]**, `graph` **-8.0 pp [-26.0, +10.0]**, `wiki` **-10.0 pp [-28.0, +8.0]**. Cả 4 khoảng đều **chứa 0**, nên với **n = 25** câu, một lần chạy đơn lẻ và mức giá cấu hình theo OpenRouter (`$0.10 / $0.50` per 1M token), sự khác biệt tổng thể chưa có ý nghĩa thống kê.

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty (~100–500 trang), tôi sẽ chọn `flat` (heading chunking + BM25/RRF) làm baseline mặc định kết hợp kiểm tra đủ ngữ cảnh kiểu `agentic` cho câu hỏi khó, vì `flat` đạt 84% accuracy với 93% recall, không tốn chi phí index và chỉ mất \$0.0006/câu (6.90s). Chỉ nên đầu tư thêm `wiki` (lint mâu thuẫn như `q11`: 100%) khi tài liệu có nhiều phiên bản/đội biên soạn dễ đá nhau, và bật `hybrid` (86% accuracy, 100% ở `cross_component` và `unanswerable`) khi ứng dụng cần suy luận liên tính năng và chống bịa cao."*
