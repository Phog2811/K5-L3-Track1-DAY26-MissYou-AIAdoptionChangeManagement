# Dashboard Hành Động v2 · Nhóm MissYou · Claude Code trong bài lab K5

> **Trạng thái dữ liệu (chốt 13/12/2026).** Mọi số trong tệp lấy từ `git log` và các tệp `AI_SUPPORT_LOG.md` trong các repo bài lab của tài khoản `Phog2811` trên máy học viên. Có thể đo lại bằng lệnh ghi ở từng dòng Khối B. Số nào chưa đo được ghi **Chưa đo**, kèm người đo và ngày đo. Không có số giả lập hay ước lượng nào được trình bày như kết quả. Tệp không chứa tên bạn cùng nhóm hay dữ liệu của người khác: các repo được gọi theo ngày lab.

## 1 · Phạm vi

| Trường | Nội dung |
|---|---|
| Công cụ AI | **Claude Code** (bản mở rộng VS Code, mô hình Claude Opus 5.5). Các chức năng dùng trong bài lab: đọc repo đề, lập kế hoạch, viết tệp bài làm, chạy lệnh và `git commit/push`. |
| Nhóm người dùng chính | Học viên K5 Track 1 làm lab hằng ngày bằng Claude Code. Mẫu quan sát là **một học viên** (Đinh Hoàng Phong), gồm cả bài cá nhân và các bài nhóm có commit của học viên. |
| Vai trò liên quan | **Người dùng và chủ bài nộp:** học viên. **Người nhận đầu ra:** giảng viên/TA chấm theo rubric trên LMS. **Người phản biện:** bạn cùng bàn hoặc bạn đổi ca (theo đề các lab). **Chủ dữ liệu:** học viên (repo, AI log); điểm LMS do lớp giữ. |
| Mục tiêu công việc | Mỗi bài lab được nộp đúng hạn, đạt rubric, và **học viên tự giải thích được kết luận** (yêu cầu trong `RULES.md` của các lab). Một ca xong khi commit cuối nằm trên nhánh mặc định trước 23:59 và link đã nộp lên LMS. "Dùng AI nhiều hơn" không phải mục tiêu. |

### Workflow trong phạm vi

| Mã | Tên | Điểm bắt đầu · người nhận | Đầu vào | Các bước hiện tại (AS-IS) | Đầu ra · điểm kết thúc | Ngoài phạm vi |
|---|---|---|---|---|---|---|
| **W1** | Đọc đề và lập kế hoạch | Học viên nhận link repo đề trên LMS và dán vào Claude Code | README, RUBRIC, RULES, `docs/` của repo đề | Claude đọc đề và đề xuất phương án. Học viên chọn phương án và trả lời "làm đi". | Kế hoạch được duyệt, hiện chỉ nằm trong phiên chat | Chọn môn học, nội dung bài giảng |
| **W2** | Tạo sản phẩm bài làm | Kế hoạch được duyệt | Đề, dữ liệu được phép dùng, bài các ngày trước | Claude viết tệp, chạy kiểm tra máy (assert, đếm) và commit. Học viên ít khi sửa tay. | Commit nội dung chính (thường có message "Complete…" hoặc "Lab XX: …") | Code hạ tầng ngoài bài lab |
| **W3** | Tự kiểm theo rubric và soát chéo | Bản nháp có đủ tệp | Rubric, checklist, yêu cầu soát chéo của đề | **Không có bước cố định.** Có bài AI tự kiểm, có bài AI đóng vai bạn cùng bàn, có bài người bổ sung kiểm tra sau khi đã commit "xong". | Bảng tự kiểm (hiện không được lưu) | Chấm điểm chính thức của TA |
| **W4** | Nộp bài và sửa sau chốt | Học viên quyết định nộp | Repo đã push | Push, nộp link LMS, rồi thêm commit sửa khi phát hiện thiếu | Link trên LMS, commit cuối trước hạn | Phúc khảo sau hạn |

### Triệu chứng quan sát được

Từ 25/11/2026 (Day13), **69/70 commit** của học viên mang trailer `Co-Authored-By: Claude`, nên mức dùng đã gần như tuyệt đối. Tuy vậy, ở bước **W3**, **7/12 bài** vẫn phải thêm commit bổ sung phần bắt buộc hoặc sửa để đạt ràng buộc đề **sau** commit nội dung chính. Ở bài có AI log tách cột người làm (Day21, repo `…2A202604090…`), **5/5 bước đề giao cho người** (chấm tay, kiểm tay, soát chéo, chốt quyết định) **không có dấu vết người làm**.

**Đơn vị quan sát:** 1 ca = 1 bài lab đã nộp (1 repo) có ít nhất 1 commit của `Phog2811`.

- **Đưa vào:** các repo trong `D:\VinLab` có commit của `Phog2811`. Kỳ "có Claude" từ 25/11 đến 13/12/2026 có 12 ca. Kỳ đối chiếu từ 09/11 đến 21/11/2026 có 11 ca.
- **Loại ra:** commit `Initial commit` do GitHub tạo từ template, commit merge, và repo không có commit của học viên (bản trùng của Day14, repo Day17 rỗng).
- **Ca đặc biệt:** Day21 có hai repo nộp riêng nên tính 2 ca, và được theo dõi riêng khi phân tích.
- **Hạn chế:** kỳ đối chiếu không có trailer Claude, nhưng điều đó **không chứng minh** học viên không dùng AI khác. Kỳ này chỉ dùng để thấy mốc bắt đầu dùng Claude Code, không dùng để so chất lượng.

## 2 · Quét năm vùng

| Vùng | Tín hiệu đã thấy | Điều chưa biết | Đánh dấu |
|---|---|---|---|
| **Sẵn sàng** | Công cụ, quyền repo và `gh` đều hoạt động. Mỗi lab có rubric 100 điểm nên mục tiêu đo được. **Thiếu người thật cho các bước soát chéo:** Day21 ghi "Chưa đổi ca với bạn cùng bàn thật". Day26 học viên làm một mình vì bị lẻ nhóm. | Điểm LMS của các lab trước chưa được tổng hợp | Có tín hiệu |
| **Workflow** | AI nằm đúng chỗ làm việc: trong IDE, đọc repo và commit trực tiếp, không phải chép qua lại. Điểm nghẽn là **W3 không có vị trí cố định trước khi chốt.** Ví dụ: Day25 phải thu 4 sản phẩm về 1 trang A4 sau 1 giờ 43 phút; Day14 thêm Part 3 (deploy) sau commit "Complete"; Day22 thêm mục 6 sau 12 giờ. | Thời gian thực tế học viên bỏ ra cho W3 | Có tín hiệu |
| **Con người** | Học viên khai báo trung thực ("AI-drafted, declared", "giả lập, ghi rõ"). Nhưng ở nhiều bước, vai của học viên chỉ là "duyệt" hoặc "—". Day24 ghi: "Đọc lại và giữ nguyên bản AI viết (không tự viết lại)". | Học viên có giải thích được kết luận khi không mở AI hay không: chưa từng kiểm | Chưa đủ dữ liệu |
| **Tin cậy** | Có chỗ kiểm soát tốt. Day21 (`…04090…`) dùng assert và tự phát hiện lỗi regex của chính bộ chấm. Day22 học viên tự mở nguồn EEOC. Ngược lại, các bước "chấm tay", "kiểm tay" và "soát chéo" ở Day21 (`…2A…`) do AI làm, nên lớp kiểm của người bị thay bằng AI kiểm AI. | Tỷ lệ lỗi lọt đến người chấm | Có tín hiệu |
| **Đo lường** | Chỉ có số đo mức dùng (trailer trong commit). Không lưu lần tự kiểm đầu, không đo việc học viên giải thích được bài, chưa gom điểm LMS. | Điểm LMS từng lab | Có tín hiệu |

## 3 · Bằng chứng

| Mã | Phép đo hoặc quan sát | Phạm vi · thời điểm | Kết quả (đã đo) | Hạn chế |
|---|---|---|---|---|
| **E1** | Đếm commit không phải merge, không phải `Initial commit`, có trailer `Co-Authored-By: Claude` | 23 repo, 09/11–13/12/2026 | Trước 25/11: **0/22** commit (11 bài). Từ 25/11: **69/70** commit (12 bài). Commit duy nhất không có trailer là `zzz` ở Day20 (+1 −1 dòng). | Chỉ đo việc có dùng. Không nói gì về chất lượng. |
| **E2** | Phân loại từng commit sau commit nội dung chính: có phải bổ sung phần bắt buộc, sửa lỗi hay chỉnh cho đạt ràng buộc đề không (bảng bên dưới) | 12 bài có Claude | **7/12 Có**, 2 Không, 3 Không rõ | Claude Code phân loại từ message và diff, rồi rà lần 2 bằng diff ngày 13/12/2026. Học viên chưa rà. Ba ca "Không rõ" được đưa vào mẫu số, không vào tử số. |
| **E3** | Đọc cột "Bạn làm gì?" trong `ngay-21/AI_SUPPORT_LOG.md` (repo Day21 `…2A202604090…`) | 14 dòng việc, 07/12/2026 | 11/14 dòng là "—". Cả 5 bước đề giao cho người đều không có dấu vết người làm: chấm tay 8 reply, kiểm tay 5 dòng điểm, kiểm tay cờ từ cấm, soát chéo với bạn cùng bàn (do "bạn cùng bàn giả lập bằng AI"), và quyết định Iterate (ghi "Cần duyệt lại"). | Chỉ một bài có cột này đủ chi tiết. Các bài khác dùng mẫu log khác. |
| **E4** | Trích AI log các lab khác | Day21 `…04090…`, Day22, Day24 | Day21: "Chưa đổi ca với bạn cùng bàn thật". Day24: "giữ nguyên bản AI viết (không tự viết lại)". Day22 là phản ví dụ: học viên tự mở và chép nguồn EEOC, tự chọn bỏ case HireVue vì thiếu nguồn. | Trích ý chính, không phải đo định lượng |
| **E5** | Khoảng cách từ `Initial commit` (lúc tạo repo) đến commit nội dung đầu tiên | Day22, Day23, Day24 | 9 phút, 13 phút, 102 phút. Khung lab là 120 phút. | `Initial commit` là lúc tạo repo, không phải lúc bắt đầu đọc đề. Chỉ là tín hiệu tốc độ. |
| **E6** | Bối cảnh Day26 (bài này) | Phiên làm việc 13/12/2026 | Học viên làm một mình và giao Claude Code đọc đề, lập kế hoạch và viết nháp. Học viên chọn tình huống, xác nhận MSSV, tên nhóm và cho phép fork. Sau bản nháp, học viên giao Claude Code tick luôn bảng G1, rà E2 và commit. Claude Code tick cột người với nhãn "AI, ủy quyền" (mục 9). Với 3 bước Just Me của Day26: **M3 = 1/3**. Bước có dấu vết người là chọn tình huống. Tick G1 không phải người làm. Phản biện người thật chưa làm. | Là ca đang làm, chưa có kết quả chấm. Cho thấy A2 lặp lại ngay ở bài áp dụng can thiệp. |

**Bảng phân loại E2.** Đối chiếu được bằng `git log` theo hash.

| Ca | Commit nội dung chính | Commit sau đó | Phân loại |
|---|---|---|---|
| Day13 | Các CP1–CP5 tăng dần | Chỉ ghi hash cuối, dọn to-do | Không |
| Day14 | `31adfed` "Complete Day 14 lab…" | `598453b` thêm Part 3 deploy sau 28 phút; commit "Complete" còn ô giữ chỗ `<ĐIỀN_URL_SAU_KHI_DEPLOY>` | **Có**: thiếu phần bắt buộc |
| Day16 | `5623a57` teardown memo | `8d7281d` điền ô "soát chéo với bạn cùng bàn" sau 41 phút | **Có**: bước người làm sau khi chốt |
| Day17 | Nhiều commit tăng dần | Thêm phần phản tư sau 10 giờ | Không rõ |
| Day19 | `71fde7d` | Các buổi tiếp theo (lab 2 buổi) | Không rõ |
| Day20 | `2078167` | `a7d160d` bổ sung phát hiện từ dùng thử app | **Có**: bổ sung bước bắt buộc |
| Day21 `…04090…` | `e13067f` | `8ed45fa` chạy thêm v1 trên dataset v1.1 để so v1 và v2 trên cùng bộ ca, đồng thời sửa `5-decision.md` | Không rõ: bổ sung phương pháp, không phải phần đề bắt buộc |
| Day21 `…2A…` | `2dd834d` chốt Iterate | `6c93333` soát chéo (giả lập) sau khi đã chốt quyết định, đồng thời xóa câu "Học viên nên đổi 5 ca với bạn cùng bàn thật" | **Có**: bước của Bước 2 làm sau Bước 6 |
| Day22 | `90de70d` | `5ba7bdf` thêm mục 6 sau 12 giờ | **Có**: thiếu phần bắt buộc |
| Day23 | `109b7d0` (1 commit) | — | Không |
| Day24 | `12dc947` | `f74cd5f` hoàn thiện AI log sau 2 phút, thay ô giữ chỗ `<!-- Sửa sau khi tự viết lại… -->` | **Có**: tệp bắt buộc còn ô giữ chỗ |
| Day25 | `46aa848` | `3d5f870` thu 4 sản phẩm về 1 trang sau 1 giờ 43 phút | **Có**: vi phạm ràng buộc "1 trang" |

## 4 · Khối A · Chẩn đoán và can thiệp

| Mã | Triệu chứng · vùng · workflow | Bằng chứng | Nguyên nhân gốc (và chỗ chưa chắc) | Framework và vì sao chọn | Can thiệp chính · owner · dấu hiệu hoàn thành | Chỉ số |
|---|---|---|---|---|---|---|
| **A1** | 7/12 bài phải sửa sau commit nội dung chính. Vùng **Workflow + Tin cậy**. Bước **W3 → W4**. | E2, E5. Day25 vi phạm "1 trang", Day14 thiếu Part 3, Day22 thiếu mục 6. | **Không có cổng kiểm của người, đối chiếu rubric, đặt trước commit chốt.** AI viết nhanh (9–13 phút), commit ngay, nên lỗi thiếu phần chỉ lộ ra khi học viên hoặc bạn nhìn lại sau đó. **Chưa chắc:** một vài commit sau có thể là bước làm theo kế hoạch. Đã tách ra bằng nhãn "Không rõ". | **Chuỗi kiểm soát tin cậy.** Lần theo lỗi trước, trong và sau đầu ra thì thấy lớp kiểm *khi có đầu ra* đang thiếu: lỗi được bắt *sau khi dùng*, tức sau khi đã chốt. Vì vậy thiết kế đặt cổng ở đúng chỗ đó, không đặt thêm bước đào tạo. | **Cổng G1 "Rubric-gate"** trước commit `final:`. Học viên tự tick từng tiêu chí rubric vào bảng (tiêu chí → vị trí bằng chứng → Đủ/Một phần/Không). AI chỉ được điền cột "AI tự đánh giá", không được tick cột người. **Owner:** học viên. **Hoàn thành khi:** mỗi bài có bảng G1 lưu trong repo, có giờ bắt đầu/kết thúc, và commit `final:` đến sau bảng. | M1, M2, M6 |
| **A2** | Các bước đề giao cho người (chấm tay, soát chéo, giải thích) do AI làm hoặc AI giả lập. Vùng **Con người + Sẵn sàng**. Bước **W1** (lúc chia việc) và **W3**. | E3 (0/5 bước người có dấu vết), E4, E6 | **Ranh giới người–AI không được chốt trước theo từng bước.** Mặc định cả bài là "Automated", người chỉ duyệt cuối. Khi thiếu bạn thật (lẻ nhóm, Sẵn sàng), AI được dùng để giả lập luôn vai người. **Cách giải thích khác:** do thiếu thời gian hoặc thiếu bạn chứ không do cách chia việc. Kiểm lại bằng cách tách M3 theo "có/không có bạn thật". Nếu M3 chỉ thấp ở ca không có bạn thì nguyên nhân thuộc Sẵn sàng, và can thiệp chuyển sang tìm người đổi ca. | **Mollick (Just Me / Delegated / Automated).** Gắn nhãn từng bước của lab cho thấy 3 loại bước phải là **Just Me**: chọn tình huống và bằng chứng thật, chấm tay/soát chéo, giải thích kết luận. Hiện cả 3 đang chạy như **Automated**. Kết quả này đổi thiết kế: bảng phân vai trở thành bước bắt buộc ở W1, và có luật "không giả lập vai người". | **Bảng phân vai 5 phút ở đầu W1.** Mỗi bước của đề được gắn nhãn Mollick và lưu cùng AI log. **Luật:** bước Just Me không giao AI. Thiếu bạn thật thì đổi ca với học viên lẻ nhóm khác hoặc hỏi TA. Nếu vẫn không có, ghi "chưa soát chéo người" và không tự tính là đạt. **Owner:** học viên. **Hoàn thành khi:** mỗi bước Just Me có dòng "Bạn làm gì?" cụ thể, trỏ tới tệp hoặc commit. | M3, M4, M5 |

### Phân vai người–AI theo Mollick (AS-IS → TO-BE)

| Bước trong một bài lab | AS-IS | TO-BE | Ranh giới trách nhiệm |
|---|---|---|---|
| Đọc đề, liệt kê tệp phải nộp và tiêu chí rubric (W1) | Delegated | Delegated | AI đọc và liệt kê. Người xác nhận danh sách tệp và hạn. |
| Chọn tình huống, nguồn bằng chứng thật (W1) | Delegated (AI đề xuất, người chọn) | **Just Me** | Người chọn và chịu trách nhiệm rằng dữ liệu là thật và được phép dùng |
| Viết nháp phân tích, bảng biểu (W2) | Automated | **Delegated** | AI viết nháp. Người sửa ít nhất các câu kết luận. |
| Lệnh đếm, `git`, kiểm định dạng (W2) | Automated | Automated | Rủi ro thấp, có tiêu chí là lệnh chạy lại được. Đường lui: `git revert`. |
| Chấm tay, soát chéo, kiểm tay mẫu (W3) | Automated / AI giả lập | **Just Me** (người thật) | Không giao AI. Thiếu người thì ghi "chưa soát chéo". |
| Tick bảng rubric G1, quyết định nộp (W3–W4) | Automated (AI tự kiểm) | **Just Me** | AI chỉ được gợi ý trong cột riêng |
| Trả lời câu phản biện về kết luận (W3) | Không có | **Just Me** | Trả lời không mở AI |

## 5 · Workflow trước/sau (cùng đơn vị: 1 bài lab)

| Mục so sánh | AS-IS · trước can thiệp | TO-BE · sau can thiệp |
|---|---|---|
| Bắt đầu, kết thúc | Bắt đầu khi dán link đề. Kết thúc khi link được nộp trên LMS. Tiêu chuẩn xong là "đã push". | Giữ nguyên điểm đầu và cuối để so trước/sau. Tiêu chuẩn xong thêm điều kiện: có commit `final:` **sau** bảng G1 và có bảng phân vai. |
| W1 | Claude đọc đề và đề xuất. Người chọn phương án. | Như cũ, **cộng** bảng phân vai 5 phút do người chốt. AI liệt kê tiêu chí rubric thành khung bảng G1 rỗng. |
| W2 | Claude viết và commit liên tục | Claude viết nháp và commit với message `draft:`. Người sửa câu kết luận. |
| W3 | Không cố định: AI tự kiểm, AI giả lập bạn, hoặc kiểm sau khi nộp | **G1:** người tick rubric (15–30 phút, ghi giờ). **G2:** bước Just Me do người thật làm (đổi ca với bạn). **G3:** trả lời 4 câu phản biện không mở AI. |
| W4 | Push, nộp, rồi có thể sửa nhiều lần | Commit `final:` rồi nộp. Sửa sau chốt phải ghi lý do vào bảng G1 (để tính M2). |
| Đường lui | Không có: lỗi được phát hiện ngẫu nhiên | AI sai hoặc thiếu căn cứ: người viết lại phần đó hoặc ghi "chưa đo". Claude không chạy được: làm tay theo bảng G1 (mẫu Markdown không cần AI). Không có bạn soát chéo: ghi rõ và báo TA. |

### Bàn giao

| Mã | Điều kiện kích hoạt | Người chuyển → người nhận | Thông tin tối thiểu | Hạn phản hồi | Nếu quá hạn hoặc AI sai |
|---|---|---|---|---|---|
| H1 | Claude báo xong nháp (commit `draft:`) | Claude Code → học viên | Danh sách tệp, các dòng ghi "Chưa đo", câu nào là AI suy luận | Trước khi bắt đầu G1 | Học viên không duyệt thì không có `final:`, bài chưa được tính là xong |
| H2 | Bảng G1 có tiêu chí "Một phần" hoặc "Không" | Học viên → Claude Code (sửa nháp) hoặc tự sửa | Mã tiêu chí, chỗ thiếu | Trong phiên làm bài | Sửa 2 vòng vẫn "Không" thì người tự viết phần đó |
| H3 | Cần soát chéo hoặc phản biện (G2, G3) | Học viên → bạn đổi ca (học viên lẻ nhóm khác hoặc bạn cùng bàn) | Link dashboard, 1 dòng A# chọn ngẫu nhiên, 4 câu phản biện | 24 giờ, và trước hạn nộp 2 giờ | Không có người: hỏi TA. Vẫn không có: ghi "chưa soát chéo người" trong memo, M4 = Chưa đo, **không giả lập bằng AI** |
| H4 | Nộp bài | Học viên → TA/giảng viên (LMS) | Một link fork | 23:59 ngày lab | Sửa sau hạn ghi tệp và giờ theo `RULES.md` |

### Kiểm soát ở ba thời điểm

| Thời điểm | Thiết kế | Owner | Dấu hiệu theo dõi |
|---|---|---|---|
| **Trước khi AI xử lý** | Chỉ đưa vào dữ liệu được phép (git log của chính mình, số tổng hợp). Không đưa tên người khác hay log thô. Bảng phân vai chốt bước nào AI không được làm. | Học viên | Có bảng phân vai trước commit `draft:` đầu tiên |
| **Khi có đầu ra AI** | G1: mỗi tiêu chí rubric phải trỏ tới một vị trí bằng chứng. Câu nghe hợp lý mà không có nguồn hoặc số đo thì **bị chặn**: phải ghi "Chưa đo" hoặc xóa. | Học viên | M1, và số dòng "Chưa đo" có kế hoạch đo |
| **Sau khi dùng đầu ra** | Mọi commit sau `final:` phải ghi lý do vào bảng G1. Lỗi cùng loại lặp ở 2 bài thì thêm một dòng kiểm vào mẫu G1. Nội dung AI giả lập bị trình bày như dữ liệu thật là sự cố **S1**: gỡ ngay và báo TA. | Học viên; TA nhận sự cố S1 | M2, số sự cố S1 |

### Chạy thử ba ca qua TO-BE

| Ca | Đi qua TO-BE thế nào |
|---|---|
| Ca chuẩn | Đề rõ, có bạn đổi ca. W1 lập phân vai, W2 viết nháp, G1 tick đủ, G2 bạn soát chéo, G3 trả lời 4/4 câu, commit `final:` rồi nộp. |
| Ca thiếu dữ liệu hoặc thiếu người | Day26: lẻ nhóm, chưa có số đo M1/M4. Dashboard ghi "Chưa đo" và kèm kế hoạch đo. H3 chuyển sang TA hoặc học viên lẻ nhóm khác. Không giả lập bạn cùng bàn. |
| Ca AI sai nhưng nghe hợp lý | Ví dụ AI viết "đã soát chéo với bạn" mà không có người. G1 yêu cầu trỏ tới bằng chứng, không trỏ được nên tiêu chí bị "Không" và câu phải sửa. Nếu lọt sau khi nộp thì là sự cố S1. |

## 6 · Lộ trình 30–60–90 ngày (đề xuất, bắt đầu 14/12/2026)

| Chặng | Việc phải xong | Người phụ trách | Dữ liệu xem | Điều kiện qua mốc | Nếu không qua |
|---|---|---|---|---|---|
| **0–30 ngày** (đến 13/01/2027) | Dùng bảng phân vai và G1 cho mọi bài nộp. Đo baseline thật M1, M3, M4, M6 trên ít nhất 3 bài đầu. Tìm ít nhất 1 người đổi ca soát chéo (học viên lẻ nhóm khác hoặc TA). | Học viên; người đổi ca | Bảng G1, AI log, git log | ≥ 3 bài có đủ bảng phân vai, G1 và số đo; đã có ≥ 1 người thật nhận vai H3 | Không tìm được người: hỏi TA trong giờ hỗ trợ, gia hạn chặng thêm 14 ngày, M4 giữ "Chưa đo". Bài thiếu G1: chưa tính đạt, quay lại W3. |
| **31–60 ngày** | Đo M2, M3, M4 trên ≥ 5 bài. Sửa mẫu G1 ở các tiêu chí hay bị "Không". Tách M3 theo có/không có bạn thật để kiểm cách giải thích khác của A2. | Học viên | M1–M4, M6 | M3 ≥ 90%, M2 ≤ 30%, trung vị M4 ≥ 3/4, không có sự cố S1 | Chỉ ra bước hỏng và sửa đúng bước đó (ví dụ M2 cao thì xem tiêu chí nào hay lọt). Có sự cố S1 thì **Dừng** giao AI ở bước liên quan. |
| **61–90 ngày** | So M2 với baseline 7/12. Gom điểm LMS các bài sau can thiệp. Chốt giữ quy trình và chia sẻ mẫu cho 1–2 học viên lẻ nhóm khác thử. | Học viên; học viên thử mẫu | M1–M6, điểm LMS | Đạt điều kiện **Tiếp tục** ở hai kỳ liền, và ≥ 1 học viên khác thử đạt M3 ≥ 90% | Giữ ở mức cá nhân, không chia sẻ. Ghi tiêu chí còn hỏng để chặng sau sửa. |

## 7 · Khối B · Đo lường và quyết định

| Mã | Cấp · tầng | Định nghĩa và công thức | Baseline | Target · ngưỡng | Dữ liệu đo · tần suất | Owner | Hành động nếu xấu |
|---|---|---|---|---|---|---|---|
| **M1** | **Sản phẩm** · chất lượng (đầu ra AI thô) | Số tiêu chí rubric mà **người** tick "Đủ" ở lần G1 đầu tiên, trên bản nháp AI chưa sửa, chia cho tổng tiêu chí rubric của bài. Lấy trung vị theo bài trong kỳ. Bài chưa có G1 không đưa vào mẫu số và đếm riêng. | **Chưa đo**: chưa từng lưu lần kiểm đầu. Bảng G1 Day26 (mục 9) đến 13/12/2026 chỉ có đánh giá của AI. Lần đo đầu là khi học viên tick cột người, hạn 20/12/2026. | ≥ 80% (cao là tốt). < 60% kích hoạt hành động. | Bảng G1 trong mỗi repo, mỗi bài | Học viên | < 60%: ở W1 bắt AI đối chiếu từng tiêu chí với tệp trước khi viết. Hai bài liền < 60% thì chuyển phần lỗi sang người viết. |
| **M2** | **Workflow** · làm lại | Số bài có ≥ 1 commit "sửa sau chốt" chia cho số bài trong kỳ. "Sửa sau chốt" là bổ sung phần bắt buộc, sửa sai hoặc chỉnh cho đạt ràng buộc đề. Không tính commit chỉ ghi hash hoặc dọn to-do. Mốc chốt: AS-IS là commit nội dung chính, TO-BE là commit `final:`. | **7/12 = 58%** (bài Day13–Day25, đo 13/12/2026, E2) | ≤ 30% sau 60 ngày, ≤ 20% sau 90 ngày (thấp là tốt). > 30% kích hoạt hành động. | `git log --format="%h %ad %s"` từng repo và lý do ghi trong bảng G1; mỗi 30 ngày | Học viên | > 30%: đọc lý do sửa, thêm dòng kiểm cho lỗi lặp vào mẫu G1. Nếu lỗi do thiếu thời gian G1, dời giờ commit `draft:` sớm hơn 30 phút. |
| **M3** | **Workflow** · hành vi | Số bước Just Me (theo bảng phân vai) có dấu vết người làm, chia cho tổng bước Just Me. "Có dấu vết" nghĩa là cột "Bạn làm gì?" ghi việc cụ thể và trỏ tới tệp hoặc commit. Tách theo ca có/không có bạn thật. | **0/5** ở Day21 `…2A…` (E3) và **1/3** ở Day26 (E6). Các bài khác **Chưa đo** vì log không tách cột. | ≥ 90% (cao là tốt). < 90% trong một bài thì bài đó không được commit `final:`. | Bảng phân vai và AI log; mỗi bài | Học viên | < 90%: làm bước còn thiếu trước khi nộp, hoặc ghi "chưa làm" trong memo. Nếu chỉ thấp ở ca không có bạn: ưu tiên tìm người đổi ca (H3). |
| **M4** | **Workflow** · giá trị (mục tiêu học) | Số câu phản biện (4 câu ở `docs/06`) học viên trả lời đạt khi **không mở AI**, chia cho 4. Người hỏi là người thật (bạn đổi ca hoặc TA), chọn ngẫu nhiên 1 dòng A#. "Đạt" là câu trả lời khớp dashboard và memo. | **Chưa đo**. Lần đo đầu là Day26 qua H3, hạn 20/12/2026, người đo là bạn đổi ca hoặc TA. | ≥ 3/4 mỗi bài. < 3/4 kích hoạt hành động. | Ghi kết quả vào memo mục "Việc tiếp theo"; mỗi bài | Học viên; người hỏi | < 3/4: học viên tự viết lại phần trả lời sai trước khi nộp bài kế tiếp. Hai bài liền ≤ 2/4: **Dừng** giao AI viết nháp phần phân tích, AI chỉ được rà. |
| **M5** | Sản phẩm · sử dụng (chỉ là tín hiệu) | Số commit có trailer `Co-Authored-By: Claude` chia cho số commit (không merge, không `Initial commit`) | **69/70 = 98,6%** (25/11–13/12/2026, E1) | Không có target tăng, và không dùng để quyết định mở rộng. **Ngưỡng cảnh báo:** M5 ≥ 90% trong khi M3 < 90% ở cùng kỳ. | `git log --author=Phog2811 --no-merges --format="%(trailers:key=Co-Authored-By,valueonly)"`; mỗi 30 ngày | Học viên | Tín hiệu xấu là M5 tăng trong khi M3 giảm, nghĩa là chế độ Automated đang lan. Khi đó rà lại bảng phân vai bài gần nhất. |
| **M6** | Workflow · năng suất (cái giá của cổng) | Số phút người dành cho G1 + G3 mỗi bài. Lấy giờ bắt đầu và kết thúc ghi trong bảng G1, tính trung vị theo kỳ. | **Chưa đo**. Lần đo đầu là Day26, học viên ghi giờ. | 15–30 phút. > 45 phút ở 2 bài liền kích hoạt hành động. | Bảng G1; mỗi bài | Học viên | > 45 phút: rút gọn G1 về các tiêu chí chiếm nhiều điểm nhất. **Không bỏ cổng.** |

### Luật quyết định (xét theo thứ tự, kỳ đo 30 ngày, tối thiểu 5 bài)

1. **Dừng** (dừng giao AI ở bước liên quan, làm tay bước đó). Kích hoạt khi có một sự cố S1 (nội dung AI giả lập bị trình bày như người hoặc dữ liệu thật), hoặc M4 ≤ 2/4 ở 2 bài liền. Học viên gỡ hoặc sửa trong 24 giờ và báo TA nếu là S1. Xét lại sau 2 bài làm tay đạt M4 ≥ 3/4. "Dừng" không có nghĩa là bỏ Claude Code cho các bước Automated rủi ro thấp (lệnh, git).
2. **Sửa.** Kích hoạt khi M3 < 90%, M2 > 30%, M1 < 60%, **hoặc** kỳ có < 5 bài hay còn chỉ số Chưa đo. Học viên sửa đúng bước gây lỗi theo cột "Hành động nếu xấu" và đo lại ở kỳ sau.
3. **Tiếp tục** (giữ quy trình mới ở mức cá nhân). Cần M3 ≥ 90%, M2 ≤ 30%, M1 ≥ 80%, trung vị M4 ≥ 3/4, M6 ≤ 45 phút, ≥ 5 bài và không có S1.
4. **Mở rộng** (chia sẻ mẫu cho học viên khác). Cần đạt **Tiếp tục** ở 2 kỳ liền và có ≥ 1 học viên khác thử đạt M3 ≥ 90%. Tiếp tục trong pilot không đồng nghĩa với mở rộng.

**Khi chỉ số trái chiều:** M4 (hiểu bài) và M3 (người làm đúng phần của người) được ưu tiên hơn M6 (tốc độ) và M5 (mức dùng). Bài làm nhanh hơn nhưng M2 tăng thì kết luận là **Sửa**, không phải thành công. M5 cao không bù được M3 hay M4 thấp.

## 8 · Truy vết và quyết định hiện tại

| Dòng A | Chỉ số | Giá trị hiện tại | So ngưỡng | Kết luận cho dòng |
|---|---|---|---|---|
| A1 | M1 · M2 · M6 | Chưa đo · 7/12 = 58% · Chưa đo | M2 > 30% | Sửa: áp dụng G1 |
| A2 | M3 · M4 · M5 | 0/5 (Day21) và 1/3 (Day26) · Chưa đo · 98,6% | M3 < 90%; M5 cao không bù được | Sửa: áp dụng bảng phân vai, không giả lập người |

**Quyết định: SỬA.** Đây là đề xuất có điều kiện. M2, M3 và M5 đã đo. M1, M4 và M6 chưa đo. Công cụ không phải vấn đề, vì Claude Code đã nằm đúng chỗ làm việc và có những bài kiểm soát tốt (Day21 `…04090…`, Day22), nên không chọn Dừng. Nhưng luồng làm việc chưa đổi theo: thiếu cổng kiểm của người và thiếu ranh giới người–AI. Vì vậy chưa thể Tiếp tục. Quyết định đổi khi đủ điều kiện của luật 1 hoặc luật 3 trong kỳ đo đầu tiên (đến 13/01/2027).

## 9 · Bảng G1 cho chính bài Day26 (lần đo M1 đầu tiên)

Hai cột đầu ra đánh giá do Claude Code điền: lần 1 khi viết nháp, lần 2 là lần rà theo rubric ngày 13/12/2026 (theo yêu cầu học viên). **Cả hai không tính vào M1.** Cột người do học viên tick khi đã tự mở đúng vị trí bằng chứng. M1 bằng số ô "Đủ" ở cột người chia cho 13. Ngày 13/12/2026 học viên **ủy quyền Claude Code tick cột này** (học viên cho biết BTC cho phép dùng AI cho toàn bộ bài). Các ô ghi `Đủ (AI, ủy quyền)`. Vì không phải người tick, M1 và M6 của Day26 vẫn là **Chưa đo** theo định nghĩa. Học viên có thể tự tick lại để có số đo thật (xem memo).

| Tiêu chí | Vị trí bằng chứng | AI lần 1 | AI rà lần 2 và việc đã sửa | Học viên tick (ủy quyền) |
|---|---|---|---|---|
| P1 · Phạm vi | Mục 1 | Đủ | Đủ | Đủ (AI, ủy quyền) |
| P2 · Triệu chứng | Mục 1, "Triệu chứng quan sát được" | Đủ | Đủ: có ai, bước nào, dấu hiệu, đơn vị ca | Đủ (AI, ủy quyền) |
| C1 · Năm vùng | Mục 2 | Đủ | Đủ: đủ 5 vùng, vùng Con người ghi "Chưa đủ dữ liệu" | Đủ (AI, ủy quyền) |
| C2 · Nguyên nhân và bằng chứng | Mục 3, mục 4 | Đủ | Đủ. Đã rà E2 bằng diff: Day21 `…04090…` chuyển sang "Không rõ", M2 vẫn 7/12. Còn giới hạn: E2 do AI phân loại. | Đủ (AI, ủy quyền) |
| C3 · Framework | Mục 4, bảng Mollick | Đủ | Đủ: mỗi framework ghi rõ thay đổi thiết kế nào | Đủ (AI, ủy quyền) |
| T1 · Can thiệp và workflow | Mục 4, mục 5 | Đủ | Đủ | Đủ (AI, ủy quyền) |
| T2 · Kiểm soát và bàn giao | Mục 5 (bàn giao, ba thời điểm, ba ca) | Đủ | Đủ | Đủ (AI, ủy quyền) |
| T3 · 30–60–90 | Mục 6 | Đủ | Đủ: mỗi mốc có việc, người, điều kiện, nhánh không qua | Đủ (AI, ủy quyền) |
| D1 · Hai cấp chỉ số | Mục 7 (M1 sản phẩm; M2–M4, M6 workflow); mục 8 | Đủ | Đủ | Đủ (AI, ủy quyền) |
| D2 · Đo lại được | Mục 7 | Đủ | **Một phần → đã sửa:** M5 thiếu target, nay đã thêm ngưỡng cảnh báo | Đủ (AI, ủy quyền) |
| D3 · Luật quyết định | Mục 7, "Luật quyết định" | Đủ | Đủ | Đủ (AI, ủy quyền) |
| M1 · Lập luận memo | `decision-memo.md` | Đủ | Đủ: đã cập nhật M3 Day26 cho khớp dashboard | Đủ (AI, ủy quyền) |
| M2 · Việc tiếp theo | `decision-memo.md`, mục 5 | Đủ | Đủ: đã dời hạn tick G1 vì cột người chưa được tick | Đủ (AI, ủy quyền) |
