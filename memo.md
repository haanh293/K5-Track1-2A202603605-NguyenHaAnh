# Teardown · Gamma

Họ tên: Nguyễn Hà Anh · Mã học viên: 2A202603605 · Vì sao chọn sản phẩm này: Gamma là sản phẩm đứng trên model của các hãng khác nhưng vẫn vượt mốc 100 triệu USD ARR và đạt định giá 2,1 tỷ USD — rất đáng mổ xẻ để kiểm tra lớp bọc quanh model thực sự mỏng hay dày khi chính các hãng model nền đã nhảy vào mảng thuyết trình.

## §1. Timeline

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao đây là nước đi lớn | Link |
| :--- | :--- | :--- | :--- | :--- |
| 03/2023 | Pivot toàn lực sang AI, ra mắt Gamma AI trên Product Hunt | Gamma đã làm công cụ tạo slide truyền thống suốt 2 năm nhưng tăng trưởng phẳng, chỉ còn khoảng 12 tháng dòng tiền; ChatGPT và GPT-4 vừa bùng nổ | Đổi hẳn bản chất sản phẩm từ công cụ tự căn chỉnh slide sang nhập prompt tạo ngay bài thuyết trình, mở khóa tăng trưởng lan truyền | [Gamma Insights](https://gamma.app/insights/how-we-built-a-usd100m-business-differently) · [Product Hunt](https://www.producthunt.com/products/gamma-3) |
| 05/2024 | Gọi vốn Series A do Accel dẫn dắt | Nhiều startup AI thời kỳ đầu đốt tiền nhanh và gặp khó trong việc giữ khách khi model nền liên tục mạnh lên | Chứng minh mô hình tăng trưởng tự nhiên (PLG) vẫn có lãi với đội ngũ rất tinh gọn thay vì đốt tiền cho đội ngũ bán hàng | [Accel News](https://www.accel.com/news/our-series-a-in-gamma) |
| 09/2025 | Ra mắt Gamma 3.0 (Gamma Agent, Smart Diagrams, tính năng Team, gói Ultra) | Tính năng gõ prompt tạo một bản nháp slide đã bị nhiều đối thủ sao chép và người dùng phàn nàn khó chỉnh sửa sâu | Nâng cấp sản phẩm từ công cụ sinh bản nháp một lần thành trợ lý thiết kế tương tác nhiều bước và cộng tác nhóm | [Gamma Changelog](https://meetgamma.canny.io/changelog/gamma-30-is-here-the-visual-storytelling-platform) |
| 11/2025 | Gọi vốn Series B 68 triệu USD (định giá 2,1 tỷ USD, vượt 100 triệu USD ARR) và mở Public API | Các hãng model lớn bắt đầu tiến sát vào mảng tạo tài liệu và bài thuyết trình trực tiếp | Củng cố quy mô 70 triệu người dùng đồng thời mở API kết nối Zapier, Make, n8n để đưa Gamma vào quy trình tự động hóa thay vì chỉ là công cụ tạo slide rời | [Business Wire](https://www.businesswire.com/news/home/20251110805751/en/Gamma-Surpasses-%24100M-ARR-Raises-at-%242.1B-Valuation-as-It-Replaces-PowerPoint-for-the-AI-Era) · [Gamma API](https://gamma.app/integrations/gamma-api) |

## §2. JTBD và bốn lực

* **Nhóm khách hàng mục tiêu:** Sinh viên và người làm sản phẩm đang cần hoàn thiện nhanh một bài thuyết trình (bài tập lớn, bảo vệ đồ án, pitch deck hoặc đề xuất sản phẩm) từ ghi chú/tài liệu thô mà không có kỹ năng thiết kế chuyên sâu.
* **JTBD chính:** "Khi tôi đã có ghi chú hoặc tài liệu thô và sát hạn phải hoàn thiện một bài thuyết trình gọn đẹp, tôi muốn chuyển nội dung thành các trang trình bày có bố cục trực quan ngay lập tức, để tập trung vào lập luận thay vì tốn hàng giờ căn chỉnh thủ công."
* **Cách cũ người dùng từng làm:** Mở trang trắng trên PowerPoint hoặc Google Slides để tự chọn bố cục, chỉnh font, căn lề từng khung chữ và tìm ảnh minh họa; chọn mẫu trên Canva rồi dán chữ thủ công từng trang; hoặc nhờ ChatGPT viết dàn ý rồi tự copy-paste sang PowerPoint chỉnh tay.

| Lực | Phân tích cụ thể cho Gamma |
| :--- | :--- |
| **Đẩy** | Cách làm cũ trên PowerPoint/Google Slides tốn 2–4 giờ cho các thao tác căn lề, chọn màu, tìm ảnh và sửa bố cục trong khi hạn nộp đang rất gấp; thời gian trình bày thường chiếm nhiều hơn thời gian hoàn thiện nội dung *(giả định từ trải nghiệm phổ biến của nhóm sinh viên/người làm sản phẩm, phù hợp với phản hồi đánh giá cao yếu tố tiết kiệm thời gian trên [Product Hunt](https://www.producthunt.com/products/gamma-3))*. |
| **Kéo** | Chỉ cần dán dàn ý hoặc tải tài liệu thô lên là nhận ngay bộ thẻ (card) trình bày hoàn chỉnh kèm sơ đồ và hình ảnh trong 1–2 phút, có thể chỉnh nhanh bằng trợ lý AI và gửi thẳng đường link web để xem ([Gamma Changelog](https://meetgamma.canny.io/changelog/gamma-30-is-here-the-visual-storytelling-platform)). |
| **Thói quen** | Giảng viên, trường học, đồng nghiệp và khách hàng vẫn quen làm việc trên hệ PowerPoint/Google Slides và thường yêu cầu nộp file `.pptx` hoặc dùng đúng bộ mẫu thương hiệu có sẵn *(giả định từ chuẩn làm việc phổ biến tại trường học và doanh nghiệp)*. |
| **Nỗi lo** | Xuất từ Gamma sang `.pptx` thường bị vỡ bố cục, nhảy font hoặc chữ bị chuyển thành ảnh phẳng khó chỉnh sửa tiếp ([Reddit r/GammaApp](https://www.reddit.com/r/GammaApp/comments/1uxuxro/what_breaks_when_you_export_gamma_to_pptx_and_how/)); lo ngại bài thuyết trình bị "rập khuôn kiểu Gamma" dễ bị người nghe nhận ra *(giả định / phản hồi người dùng)*; lo hệ thống credit gói miễn phí chỉ cấp một lần dùng rất nhanh hết và phàn nàn về tự động gia hạn/hỗ trợ thanh toán ở các đánh giá 1–2 sao ([Trustpilot](https://www.trustpilot.com/review/gamma.app), [Gamma Pricing](https://gamma.app/pricing)). |

* **Lực mạnh nhất:** **Lực Đẩy** là lực mạnh nhất với nhóm sinh viên và người làm sản phẩm đang cần hoàn thiện bài thuyết trình gấp. Chính nỗi đau tốn quá nhiều thời gian và công sức vào khâu dàn trang thủ công trên PowerPoint/Google Slides khi sát hạn nộp là động lực trực tiếp ép họ phải bỏ cách làm cũ để tìm công cụ thay thế — thậm chí sẵn sàng chấp nhận rủi ro xuất `.pptx` bị lỗi hoặc giao diện na ná nhau miễn sao có ngay bản trình bày hoàn chỉnh kịp hạn.

## §3. Wrapper hay moat

### Bậc 1 · Bóc lớp

| Lớp | Có? | Bằng chứng |
| :--- | :--- | :--- |
| **Model nền** | Không tự làm (đi thuê) | Gamma không tự huấn luyện frontier LLM mà kết hợp nhiều model bên thứ ba: dùng Claude cho xử lý ngôn ngữ/dàn ý ([Anthropic Case Study](https://claude.com/customers/gamma)), cùng các model của OpenAI, Gemini và nhiều model tạo ảnh như Flux, Imagen, DALL-E ([Gamma Dev Docs](https://developers.gamma.app/reference/image-model-accepted-values)). |
| **Giao diện và prompt** | Có (rất mạnh) | Xây dựng giao diện dạng thẻ web (HTML/CSS), hệ thống bố cục thông minh, chọn theme nhanh và Gamma Agent chỉnh sửa trực tiếp từng thẻ ([Gamma Changelog](https://meetgamma.canny.io/changelog/gamma-30-is-here-the-visual-storytelling-platform)). |
| **Quy trình** | Có một phần | Hỗ trợ cộng tác nhóm, bình luận và mở Public API kết nối Zapier, Make, n8n để tự động tạo deck từ nguồn dữ liệu ngoài ([Gamma API](https://gamma.app/integrations/gamma-api)). Tuy nhiên nhóm sinh viên/cá nhân chủ yếu vẫn dùng đơn lẻ để ra bản nháp đầu *(giả định)*. |
| **Tích hợp vào việc hằng ngày** | Yếu | Không nằm sẵn trong nơi lưu trữ tài liệu, email, bảng tính hằng ngày như Google Workspace hay Microsoft 365; việc đưa kết quả về PowerPoint qua xuất `.pptx` vẫn hay lỗi bố cục ([Reddit r/GammaApp](https://www.reddit.com/r/GammaApp/comments/1uxuxro/what_breaks_when_you_export_gamma_to_pptx_and_how/)). |
| **Dữ liệu riêng của khách** | Yếu | Gamma chỉ lưu các bài trình bày đã tạo và bộ màu/logo cơ bản; dữ liệu gốc để lập bài thuyết trình (bảng tính Excel, tài liệu dự án, CRM, Google Drive) vẫn nằm hoàn toàn ở nền tảng khác *(giả định từ kiến trúc sản phẩm)*. |
| **Cách đánh giá chất lượng** | Yếu (chỉ ở mức thẩm mỹ chung) | Có các quy tắc dàn trang thẩm mỹ mặc định cho slide phổ thông, nhưng không có đội ngũ chuyên gia ngành chấm chuẩn nội dung chuyên sâu (khác với cách Harvey có luật sư đánh giá trong ngành luật) *(giả định)*. |
| **Kênh và lòng tin** | Có (mạnh ở độ phủ) | Lan truyền tự nhiên (PLG) qua link chia sẻ và nhãn thương hiệu, đạt 70 triệu người dùng, hơn 100 triệu USD ARR ([Business Wire](https://www.businesswire.com/news/home/20251110805751/en/Gamma-Surpasses-%24100M-ARR-Raises-at-%242.1B-Valuation-as-It-Replaces-PowerPoint-for-the-AI-Era), [a16z](https://a16z.com/announcement/investing-in-gamma/)). Dù vậy, lòng tin ở khâu dịch vụ khách hàng và gia hạn gói vẫn bị đánh giá thấp trên [Trustpilot](https://www.trustpilot.com/review/gamma.app). |
| **Phụ thuộc model** | Thấp với từng hãng lẻ, cao ở tầng nền | Nhờ kiến trúc đa model nên có thể chuyển đổi qua lại giữa Claude, GPT, Gemini, Flux ([Anthropic Case Study](https://claude.com/customers/gamma), [Gamma Dev Docs](https://developers.gamma.app/reference/image-model-accepted-values)), nhưng vẫn phụ thuộc hoàn toàn vào việc đi thuê model nền để tạo nội dung và hình ảnh. |

* **Nối với §2:** Lớp **Giao diện và prompt** giúp người dùng làm xong JTBD nhanh nhất vì đánh thẳng vào **Lực Đẩy** (thoát cảnh dàn trang thủ công). Lớp **Kênh và lòng tin** tạo độ nhận diện giúp người dùng nhớ tới Gamma khi cần làm gấp, nhưng vì thiếu **Tích hợp vào việc hằng ngày** và **Dữ liệu riêng của khách** nên Gamma không tạo được lực giữ chặt khi người dùng làm xong bài.

### Bậc 2 · Thử "model ngày mai"

| Lớp sản phẩm có | Nhãn | Vì sao? |
| :--- | :--- | :--- |
| **Giao diện và prompt** | **Bù model yếu (giá trị loại một)** | Đúng nguyên tắc "model làm được thì model sẽ làm": khi model nền tự tạo được bộ slide hoàn chỉnh với bố cục đẹp và xuất đúng định dạng gốc, giá trị của một lớp giao diện nhập prompt tách rời sẽ co lại rất nhanh. |
| **Quy trình (API, cộng tác nhóm)** | **Bền (giá trị loại hai)** | Tự động hóa sinh tài liệu hàng loạt qua API và làm việc nhóm là giá trị ngoài model, dù hiện tại lớp này vẫn còn nhỏ so với công dụng tạo slide cá nhân của Gamma. |
| **Tích hợp vào việc hằng ngày** | **Bù model yếu (giá trị loại một)** | Các cầu nối xuất `.pptx` hay đẩy qua công cụ trung gian chỉ để vá việc Gamma đứng ngoài hệ công cụ hằng ngày; khi model chạy sẵn trong Google Slides/PowerPoint thì ma sát này biến mất. |
| **Cách đánh giá chất lượng (thẩm mỹ chung)** | **Bù model yếu (giá trị loại một)** | Tiêu chuẩn thẩm mỹ bố cục phổ thông rất dễ bị các model đa phương thức thế hệ mới bắt kịp khi không có chuyên môn ngành sâu bảo vệ. |
| **Kênh và lòng tin** | **Bền (giá trị loại hai)** | Model mạnh lên không tự sinh ra 70 triệu người dùng sẵn có và độ nhận diện thương hiệu của Gamma. |
| **Phụ thuộc model (đa-model routing)** | **Bù model yếu (giá trị loại một)** | Việc ghép nhiều model chỉ tối ưu chất lượng/chi phí tạm thời khi mỗi model còn điểm yếu riêng, không ngăn được hãng model tự làm tính năng thuyết trình. |

### Bậc 3 · Thử "chép trong 6 tháng" (cho các lớp bền)

* **Muốn chép trong 6 tháng cần gì?**
  * Với lớp **Quy trình (API, chỉnh sửa nhóm, chia sẻ web):** Đối thủ hay hãng model chỉ cần thời gian kỹ thuật ngắn (trong vòng 6 tháng) vì không đòi hỏi dữ liệu độc quyền hay chuyên gia ngành.
  * Với lớp **Kênh và lòng tin (70 triệu người dùng):** Một startup mới không thể chép trong 6 tháng, nhưng **các hãng model nền lại không cần chép từ con số 0** vì họ đã nắm sẵn kênh phân phối khổng lồ (Google Workspace, Microsoft 365, cộng đồng người dùng chat AI).
* **Hãng model đã bước vào mảng này chưa? (Nước đi thật kèm link):** **Đã bước vào trực diện.**
  * **Google (06/2026):** Ra mắt **Gemini trong Google Slides** tự tạo nguyên bộ bài thuyết trình native có thể sửa trực tiếp, lấy dữ liệu ngay từ Google Drive và khớp luôn phong cách slide sẵn có của tổ chức ([Google Workspace Updates](https://workspaceupdates.googleblog.com/2026/06/create-fully-native-and-editable-presentations-with-Gemini-in-Google-Slides.html)).
  * **Anthropic:** Ra mắt **Claude for PowerPoint** chạy trực tiếp bên trong Microsoft PowerPoint, xây dựng và chỉnh sửa slide ngay trên template/slide master doanh nghiệp mà không làm vỡ định dạng ([Anthropic Docs](https://claude.com/docs/office-agents/powerpoint)).
* **Các lớp bền có ghép khớp với nhau không?** **Chưa ghép chặt.** Lớp bền lớn nhất của Gamma là **Kênh (70 triệu người dùng)** nhưng lại đứng tách rời khỏi **Dữ liệu riêng của khách** (nằm ở Drive, Excel, email) và **Tích hợp hằng ngày** (PowerPoint, Google Slides). Ngược lại, các hãng model lại có khả năng ghép chặt cả ba lớp: model nền + kho tài liệu gốc + công cụ trình chiếu mặc định.

### Bậc 4 · Kết luận độ dày lớp bọc

* **Độ dày lớp bọc:** **Mỏng** (giá trị cốt lõi kéo người dùng đến vẫn chủ yếu nằm ở lớp giao diện thẻ và prompt — thuộc nhóm *bù model yếu*; các lớp bền còn ít và chưa ghép chặt với dữ liệu hay công cụ làm việc hằng ngày).
* **Câu kết luận:** Lớp bọc của Gamma **mỏng**, vì giá trị khiến người dùng chọn Gamma vẫn chủ yếu nằm ở giao diện thẻ và prompt (bù model yếu), trong khi Gamma thiếu dữ liệu riêng của khách, thiếu chuẩn đánh giá chuyên ngành và lớp kênh phân phối chưa ghép chặt vào công cụ làm việc hằng ngày nơi tài liệu gốc tồn tại. Kết luận này sai nếu trong 12–24 tháng tới Gamma duy trì được tỷ lệ gia hạn cao ở nhóm đội nhóm và doanh nghiệp nhờ lớp quy trình tự động hóa (Public API, cộng tác nhóm, định dạng web-deck tương tác) bất chấp việc Gemini trong Google Slides và Claude trong PowerPoint đã tạo được bài thuyết trình gốc trực tiếp từ dữ liệu của khách.

## §4. Dự đoán

* **Dự đoán (6–12 tháng tới):** Trong 6–12 tháng tới, các hãng phát triển model nền (Google với Gemini trong Google Slides, Anthropic với Claude for PowerPoint, OpenAI) sẽ đủ khả năng **thay thế phần lớn những gì Gamma làm được hiện nay ở tác vụ biến nội dung thành bộ slide hoàn chỉnh**; điều này sẽ làm chậm mạnh đà tăng trưởng ở tệp sinh viên/người dùng cá nhân, buộc **Gamma phải phản ứng bằng cách không còn dựa vào "nhập prompt ra slide" mà dồn lực mở rộng Public API, tích hợp sâu vào các công cụ chứa dữ liệu gốc (Drive, Slack, CRM), sửa triệt để xuất/nhập `.pptx` và đẩy mạnh định dạng tài liệu/web tương tác để giữ người dùng trả phí**.
* **Dựa trên lớp nào ở §3:** Lớp **Giao diện và prompt** (giá trị loại một — đang bị model nền làm thay trực tiếp) sẽ mất dần lợi thế, buộc Gamma phải đầu tư gấp vào lớp **Quy trình** và vá lỗ hổng ở lớp **Tích hợp vào việc hằng ngày**.
* **Lập luận (nối §1 và §2):** Nước đi ra mắt **Gamma 3.0 (09/2025)** và mở **Public API (11/2025)** ở §1 cho thấy bản thân Gamma đã nhận ra giới hạn của tính năng sinh slide một lần và bắt đầu tìm đường chui vào quy trình tự động hóa. Về phía người dùng ở §2, khi các hãng model giải quyết luôn **Lực Đẩy** (tạo slide nhanh không cần căn chỉnh tay) ngay trong Google Slides và PowerPoint — đồng thời triệt tiêu luôn **Thói quen** ngại đổi công cụ và **Nỗi lo** vỡ file `.pptx` — nhóm sinh viên và người làm sản phẩm nhạy cảm về chi phí sẽ không còn đủ lý do trả tiền riêng cho Gamma nếu sản phẩm chỉ dừng ở việc tạo slide.

## §5. AI log

| Việc | AI hay bạn? | Kiểm lại thế nào |
| :--- | :--- | :--- |
| Giải thích đề bài, thang chấm và loại trừ sản phẩm không hợp lệ (tránh chọn sản phẩm của hãng model nền) | AI | Đọc đối chiếu trực tiếp lại toàn bộ đề bài và bảng chấm điểm 100 điểm của lớp |
| Tra cứu các mốc timeline, mô hình AI Gamma sử dụng, phản hồi người dùng và nước đi của Google/Anthropic | AI | Tự bấm mở kiểm tra trực tiếp các đường link nguồn ở §1–§3 trên trình duyệt để xác nhận link hoạt động, đúng mốc thời gian và khớp với nội dung trích dẫn |
| Chọn sản phẩm Gamma, xác định nhóm khách hàng (§2), chọn lực mạnh nhất (Lực Đẩy), phán đoán độ dày lớp bọc (Mỏng) và hướng dự đoán chính (§4) | Bản thân | Tự cân nhắc dựa trên khung "giá trị loại một / loại hai" và đối chiếu với trải nghiệm làm thuyết trình thực tế |
| Tinh chỉnh diễn đạt lập luận ở §3–§4 cho khớp đủ yêu cầu rubric (nối §4 về cả §3 và §1/§2, bổ sung vế "sai nếu") | AI hỗ trợ, Bản thân duyệt | Tự dùng thử trực tiếp trên `gamma.app` (tạo thử một bài thuyết trình và xuất thử sang `.pptx`) để kiểm chứng thực tế trải nghiệm và hạn chế xuất file, đồng thời đọc rà soát toàn bộ `memo.md` theo thang chấm trước khi nộp |
