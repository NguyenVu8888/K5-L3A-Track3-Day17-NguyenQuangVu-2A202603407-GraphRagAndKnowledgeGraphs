# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Nguyễn Quang Vũ · **MSSV:** 2A202603407 · **Cấu hình chạy:** `codex-cli`, strong và fast cùng dùng `gpt-6.2-sol` với mức suy luận `low`. Retrieval dùng BM25.

## 0. Đọc repo (mục 0.1)

1. Các hệ thống dùng cùng bộ câu hỏi, model strong và tiêu chí chấm. Năm phương án retrieval dùng chung prompt sinh câu trả lời, còn `closed_book` dùng prompt baseline riêng. Mỗi worker có bộ đếm LLM riêng. `imap()` gom lượt gọi, token và thời gian từ các worker về tiến trình chạy. Benchmark chụp bộ đếm của từng câu trước khi chấm để loại chi phí judge.
2. Front matter chứa `url`, `title`, `section`, `prev`, `next`, `links`, `symbols`; loader bổ sung slug từ tên tệp và body Markdown. Agent dùng `links` và `next` để khám phá trang. Graph dùng `next` cho cạnh `NEXT`, `links` cho `LINKS_TO` và `symbols` cho `MENTIONS`/`MEMBER_OF`. `prev` lưu thứ tự tài liệu.
3. Có 13 `single_hop`, 4 `multi_hop`, 3 `cross_component`, 2 `aggregation`, 2 `unanswerable` và 1 `conflict`. Dự đoán flat dễ bỏ sót một vế của câu nhiều bước, liên thành phần hoặc có nguồn mâu thuẫn khi top 6 dành nhiều chỗ cho cùng một trang.

## 1. Khám phá corpus

Corpus Graph Nexus gồm **110 trang**, chia thành **11 section**.

| Section | Số trang |
|---|---:|
| `timeline-js` | 24 |
| `timeline-react` | 21 |
| `examples` | 13 |
| `features` | 12 |
| `installing` | 10 |
| `basics` | 8 |
| `best-practices` | 7 |
| `integrations` | 6 |
| `about` | 5 |
| `graph-nexus` | 3 |
| `site` | 1 |
| **Tổng** | **110** |

- **Trang dài nhất:** `graph-nexus-timeline-js-api` — 41.246 ký tự Markdown.
- **Trang ngắn nhất:** `examples-teammessages` — 105 ký tự Markdown.
- **Số cặp gần trùng:** 17 cặp trên toàn bộ corpus, gồm 16 cặp khác section. Đo bằng Jaccard trên shingle 5 từ với ngưỡng ≥ 0,5, mỗi cặp được tính một lần. Wiki ánh xạ 16 trang sang trang chuẩn.

| API symbol | Số trang chứa symbol |
|---|---:|
| `Chart.load` | 12 |
| `Chart.layout` | 10 |
| `Chart.foreground` | 8 |
| `Chart.options` | 6 |
| `Graph.neighbours` | 6 |

**Nhận xét.** Hai section `timeline-js` và `timeline-react` có tổng cộng 45/110 trang (40,9%). Trong danh sách đã kiểm tra, cả hai đều có các trang cùng chủ đề như *Accessibility*, *Architecture*, *Entities*, *Events* và *Export*. Cặp trang mình chọn để kiểm tra độ trùng là graph-nexus-timeline-js-accessibility và graph-nexus-timeline-react-accessibility, có Jaccard **0,6384** trên shingle 5 từ (565 cụm chung trên 885 cụm phân biệt), vượt ngưỡng gần trùng **0,5**. Hai trang có 8 heading chung, gồm *ARIA Support* và *Keyboard Controls*. Bản Plain JS có mục *Compliance with Regulations*, còn bản React có mục *Audio*.

Với câu hỏi về hỗ trợ ARIA dành riêng cho React, các từ khóa chung có thể đưa chunk của cả hai phiên bản vào top 6. Nếu chunk Plain JS chiếm một vị trí, ngữ cảnh có thể có ít chỗ hơn cho bằng chứng dành riêng cho React. Đây là
giả thuyết để kiểm tra ở Part 2.
## 2. Chunking, BM25, RRF và flat RAG

| Câu | Gold tìm được với `fixed` top-6 | Gold tìm được với `heading` top-6 |
|---|---:|---:|
| q01 | 1/1 | 1/1 |
| q02 | 1/1 | 1/1 |
| q09 | 1/2 | 1/2 |
| q10 | 1/2 | 1/2 |
| q11 | 2/3 | 3/3 |
| q18 | 1/2 | 1/2 |
| **Recall trung bình trên 23 câu có gold** | **92,03%** | **93,48%** |

Cả hai cách tìm ít nhất một gold ở 23/23 câu có đáp án. Chênh lệch đến từ q11, nơi breadcrumb `PDF Export > Dependencies` giúp đoạn ngắn nêu việc không cần thư viện được tìm thấy. Breadcrumb giữ tên tính năng khi đoạn chỉ chứa nội dung của một mục con. Tokenizer giữ nguyên tên API và tách `GraphNexus.webGLSupport` thành các phần như `webgl` và `support`. RRF cộng điểm theo thứ hạng khi bật thêm embeddings. Thí nghiệm này dùng BM25.

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| q01 | 1 | `answer` | Judge đánh dấu đã đủ bằng chứng |
| q25 (cài trên Svelte) | 4 | `search → search → open_page → follow_links` | Hết bước sau khi mở danh sách liên kết. Trả lời rằng tài liệu không đề cập. |
| q24 (giá giấy phép) | 4 | `search → search → open_page → search` | Tìm kiếm cuối không thêm bằng chứng. Trả lời rằng tài liệu không đề cập. |

Trung bình, agentic dùng 2,28 lượt gọi và khoảng 2.361/84 token vào/ra mỗi câu, so với 1 lượt và 1.146/55 token của flat. q07 có thêm một lần mở trang rồi đạt 1 điểm, so với 0,5 của flat. q24 và q25 dùng 5 lượt mỗi câu. Flat dùng 1 lượt và cũng từ chối đúng ở cả hai câu.

## 4. Compiled wiki

- Đối chiếu tài liệu gốc của q11. Mục *Dependencies* trong `graph-nexus-features-pdf-export` nói PDF writer đã tích hợp và không cần cài thêm. `graph-nexus-about-security` và `graph-nexus-integrations-third-party-libraries` nêu PDFKit, kèm SVG-to-PDFKit tùy chọn. Hai phía đưa ra yêu cầu triển khai khác nhau.
- Dòng trong `data/wiki/export.md`: “CONFLICT: PDF export uses a built-in writer and requires no extra installation, import, or script tag [graph-nexus-features-pdf-export] vs PDF export requires importing PDFKit, optionally with SVG-to-PDFKit [graph-nexus-about-security]. The third-party integrations page also identifies PDFKit as the PDF export library [graph-nexus-integrations-third-party-libraries].”
- Wiki biên dịch **22 chủ đề** từ 110 trang với 132 lượt gọi, 241.410 token vào và 65.833 token ra. Lint tìm được 21 dòng `CONFLICT:`. Chi phí index ước tính **0,5133 USD** theo giá giả định.

## 5. Knowledge graph

Chạy `--no-llm` trên 110 trang thu được 398 node gồm 110 Page, 11 Section, 266 Symbol và 11 Object. Trong 1.398 cạnh, lớp deterministic có 434 `MENTIONS`, 347 `LINKS_TO`, 256 `MEMBER_OF`, 110 `IN_SECTION` và 95 `NEXT`. Lớp derived có 156 `RELATED`.

Graph đầy đủ có **1.065 node / 3.711 cạnh**. Thêm 667 thực thể gồm 204 Feature, 132 Option, 110 Value, 78 Component, 52 Method, 33 Library, 31 Event và 27 Mode. Lớp LLM có 810 cạnh (233 `CONFIGURED_BY`, 204 `PART_OF`, 141 `REQUIRES`, 101 `DEFAULT_IS`, 50 `ALTERNATIVE_TO`, 38 `IGNORES`, 26 `INCOMPATIBLE_WITH`, 17 `REPLACED_BY`). Lớp derived có 1.113 `MENTIONED_IN` và 546 `RELATED`.

- Trong 810 triple trả về, bộ lọc loại 0 vì ontology/định dạng và 0 vì evidence (0% ở mỗi nhóm). Index dùng 110 lượt gọi, 147.055 token vào và 51.311 token ra, tương ứng 0,8072 USD theo giá giả định.
- Ba triple có bằng chứng trực tiếp gồm `PDF writer —PART_OF→ Nexus` [graph-nexus-features-pdf-export], `PDF chart export —REQUIRES→ PDFKit` và `map mode —REQUIRES→ Leaflet` [graph-nexus-about-security]. Hai triple đầu giữ lại hai phía của mâu thuẫn PDF.
- Triple sai `ChartEvents —REQUIRES→ chart.on` lọt qua vì quan hệ nằm trong ontology và trích dẫn xuất hiện trong [API Reference](data/raw/graph-nexus-api.md#chartevents). Nguồn nói chart phát sự kiện và người dùng đăng ký nhận qua `chart.on()`. Triple biến API đăng ký nhận thành điều kiện để sự kiện xảy ra.

## 6. GraphRAG

- q11 dùng ba seed thực thể (`pdf export`, `export`, `nexus`) và ba trang seed BM25 (thư viện bên thứ ba, bảo mật, kiến trúc). Flat top 6 thêm trang tổng quan Graph Nexus, Chart Export và PDF Export. Subgraph 2 hop còn tới Upgrading và hai trang Timeline Export. Phần ngữ cảnh GraphRAG giữ cả đoạn nói PDF writer đã tích hợp và bằng chứng nói cần PDFKit.
- Bỏ hub cut-off tăng từ **200 node / 406 cạnh / 51 trang** lên **330 node / 740 cạnh / 91 trang**. Cả hai lượt đều nêu hai phía và đạt 1 điểm. Trên q11, mức 40 giữ kết quả chấm với ít hơn 130 node và 334 cạnh.

## 7. Benchmark

Chạy đủ 150 cặp hệ thống–câu hỏi, 0 lỗi. Bảng và điểm từng câu nằm trong [out/benchmark.md](out/benchmark.md).

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 32% | 0% | 15.47 | 1.0 | 67 / 41 | 0.0005 | 0 |
| flat | 86% | 93% | 15.09 | 1.0 | 1146 / 55 | 0.0028 | 0 |
| agentic | 88% | 92% | 36.72 | 2.3 | 2361 / 84 | 0.0026 | 0 |
| wiki | 68% | 98% | 16.11 | 1.0 | 1959 / 54 | 0.0045 | 0 |
| graph | 82% | 90% | 16.21 | 1.0 | 2701 / 50 | 0.0059 | 0 |
| hybrid | 86% | 98% | 16.52 | 1.0 | 2793 / 53 | 0.0061 | 0 |

1. **Theo loại câu.** Flat và agentic đồng hạng đầu ở `single_hop` (92%). Agentic đứng đầu `aggregation` (100%) nhờ mở trang Graph Centrality ở q07 và xác định thêm các thuật toán dùng hướng cạnh. Với `conflict`, wiki, graph và hybrid đạt 100% trên q11 nhờ trình bày hai yêu cầu PDF đối lập. Ở `cross_component`, flat, agentic, graph và hybrid cùng 67%. Graph được 1 ở q09 vì nêu cả giới hạn mở combo trong map mode, nhưng bỏ sót trang migration ở q14 và được 0. Ở `multi_hop`, flat, agentic, wiki và hybrid cùng 88%; graph được 62% sau khi mất điểm ở q17 và q18. Cả năm hệ retrieval đều từ chối đúng ở hai câu `unanswerable`.
2. **Recall và điểm chấm.** Flat ở q11 có recall 3/3 và điểm 0,5 vì chỉ nêu phía PDFKit. Wiki ở q21 có recall 1/1 nhưng điểm 0 vì câu trả lời không liệt kê ngôn ngữ. Chiều ngược lại, flat ở q10 chỉ tìm 1/2 trang gold mà vẫn đạt 1 điểm vì trang 3D View đã nêu đủ hai ý.
3. **Hòa vốn.** Số câu hòa vốn bằng chi phí index chia cho khoản tiết kiệm mỗi câu so với flat, nếu khoản tiết kiệm dương. Flat tốn khoảng 0,00284 USD/câu, wiki 0,00446 và graph 0,00590. Cả wiki và graph đều có chi phí mỗi câu cao hơn flat, nên không có điểm hòa vốn theo chi phí trong lần chạy này. Dùng cùng mức giá giả định cho hai tầng sẽ tăng chi phí index wiki lên khoảng 1,1412 USD, và kết luận giữ nguyên.
4. **Đối chiếu thủ công do trợ lý thực hiện.** Điểm tham chiếu khớp judge ở 5/5 câu flat. q01 (1) nêu đúng API WebGL, q09 (0,5) thiếu giới hạn mở combo, q11 (0,5) thiếu phía nói PDF writer đã tích hợp, q18 (0,5) thiếu nhịp major release hằng năm và q25 (1) từ chối đúng. Judge dùng cùng model với generator, nên khả năng thiên về cách diễn đạt của chính model hoặc câu trả lời dài vẫn cần được đo với mẫu lớn hơn. [Zheng và cộng sự (2023)](https://arxiv.org/abs/2306.05685), [Panickssery và cộng sự (2024)](https://proceedings.neurips.cc/paper_files/paper/2024/hash/7f1f0218e45f5414c79c0679633e47bc-Abstract.html).
5. **Độ bất định.** Bootstrap ghép cặp 1.000 lượt trên cùng ID câu hỏi cho khoảng 95% của chênh lệch so với flat. Agentic +2 điểm phần trăm, khoảng [−4, +8]. Graph −4, khoảng [−14, +6]. Hybrid 0, khoảng [−6, +6]. Cả ba khoảng chứa 0. Trên nhóm 8 câu `multi_hop + cross_component + conflict`, hybrid hơn flat 6,25 điểm phần trăm và graph thấp hơn 6,25 điểm.

Kết quả dùng 25 câu, một lượt sinh mỗi cấu hình và một judge. Token qua CLI ước lượng theo số ký tự. Giá strong 2/10 và fast 0,10/0,50 USD trên một triệu token vào/ra là giá giả định dù cả hai tầng dùng cùng model. Các số USD mô tả kịch bản tính giá của lab.

## 8. Khuyến nghị

Với tài liệu SDK nội bộ, tôi sẽ bắt đầu bằng flat heading BM25 vì đạt 86%, mất trung bình 15,09 giây và triển khai được với một lượt sinh. Tôi sẽ thử wiki có trích nguồn hoặc GraphRAG ở các chủ đề thường có tài liệu mâu thuẫn, vì cả hai giúp trả lời đủ hai phía ở q11. Agentic đáng thử với câu cần tổng hợp như q07, nhưng lượt này mất trung bình 36,72 giây. Tôi sẽ mở rộng tập câu hỏi theo nhóm trước khi quyết định đầu tư index cho toàn bộ corpus.
