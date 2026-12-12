# Memo quyết định · Nhóm MissYou · Day26

**Quyết định: SỬA.** Đây là đề xuất có điều kiện, không phải kết quả pilot. Hai chỉ số đã đo đều dưới ngưỡng: M2 và M3. Ba chỉ số chưa đo: M1, M4 và M6. Chi tiết nằm trong [dashboard-v2.md](dashboard-v2.md).

**1 · Triệu chứng và nguyên nhân.** Học viên K5 Track 1 dùng Claude Code để làm lab: từ 25/11/2026 có 69/70 commit mang trailer Claude (M5). Mức dùng gần như tuyệt đối nhưng cách làm chưa đổi theo. Ở bước tự kiểm và soát chéo (W3), 7/12 bài phải sửa sau commit nội dung chính (M2 = 58%). Các bước đề giao cho người, như chấm tay hay soát chéo, lại do AI làm hoặc AI giả lập. Hai nguyên nhân đang xử lý:
- **A1:** không có cổng kiểm của người, đối chiếu rubric, đặt trước lúc chốt.
- **A2:** ranh giới người–AI không được chốt trước theo từng bước. Khi thiếu bạn thật vì lẻ nhóm, AI được dùng để giả lập luôn vai người.

**2 · Bằng chứng và framework.** Bằng chứng lấy từ git log và AI log của 23 repo trên máy học viên, có thể đo lại bằng lệnh ghi trong Khối B:
- E1: 0/22 commit có trailer Claude trước 25/11, so với 69/70 sau đó.
- E2: bảng phân loại 12 bài theo hash commit. Ví dụ Day25 phải thu về 1 trang sau 1 giờ 43 phút; Day14 thêm Part 3 sau commit "Complete".
- E3: AI log Day21 có 11/14 dòng cột "Bạn làm gì?" là "—", và 0/5 bước đề giao cho người có dấu vết người làm.

Hai framework đã dùng, mỗi cái đổi một chỗ trong thiết kế:
- **Chuỗi kiểm soát tin cậy** cho thấy lỗi được bắt *sau khi dùng* đầu ra, còn lớp kiểm *khi có đầu ra* thì thiếu. Vì vậy cổng được đặt trước commit chốt thay vì thêm đào tạo.
- **Mollick** cho thấy ba loại bước phải là Just Me (chọn bằng chứng thật, chấm tay/soát chéo, giải thích kết luận) nhưng đang chạy như Automated. Vì vậy bảng phân vai trở thành bước bắt buộc ở W1.

**3 · Can thiệp chính.** Học viên là owner của cả hai can thiệp.
- **A1:** cổng **G1 Rubric-gate**. Học viên tự tick từng tiêu chí rubric kèm vị trí bằng chứng trước commit `final:`. AI chỉ được điền cột gợi ý riêng. Hoàn thành khi mỗi bài có bảng G1 có ghi giờ, đặt trước commit `final:`.
- **A2:** **bảng phân vai 5 phút** ở đầu W1 và luật "không giả lập vai người". Thiếu bạn thì đổi ca với học viên lẻ nhóm khác hoặc hỏi TA (bàn giao H3). Nếu không có ai, ghi "chưa soát chéo người".

Bài Day26 đã thử áp dụng: có bảng G1 ở mục 9 của dashboard, và không dùng AI đóng vai người phản biện. Nhưng học viên giao luôn cho Claude Code việc tick G1, rà bằng chứng và commit. Claude Code rà và tick cột người với nhãn "AI, ủy quyền". Vì vậy M3 của Day26 là 1/3 và M1 vẫn Chưa đo. A2 lặp lại ngay trong bài này, và đây là thêm một lý do để kết luận Sửa thay vì Tiếp tục.

**4 · Quyết định và căn cứ.**
- M2 = 7/12, vượt ngưỡng 30%.
- M3 = 0/5 (Day21) và 1/3 (Day26), dưới ngưỡng 90%.

Cả hai cùng kích hoạt luật **Sửa**. Không chọn **Dừng**: chưa có sự cố S1, Claude Code nằm đúng chỗ làm việc, và đã có bài kiểm soát tốt (Day21 `…04090…` tự phát hiện lỗi đo bằng assert; Day22 học viên tự mở nguồn gốc). Không chọn **Tiếp tục**: M1, M4 và M6 chưa đo, kỳ đo chưa đủ 5 bài theo quy trình mới. M5 cao không được dùng làm căn cứ mở rộng. Quyết định sẽ đổi trong kỳ đo đầu (đến 13/01/2027) theo hai hướng:
- Sang **Dừng** giao AI ở bước liên quan, nếu có sự cố S1 hoặc M4 ≤ 2/4 ở 2 bài liền.
- Sang **Tiếp tục**, nếu trên ≥ 5 bài đạt M3 ≥ 90%, M2 ≤ 30%, M1 ≥ 80%, M4 ≥ 3/4 và M6 ≤ 45 phút.

**5 · Việc tiếp theo.**

| Việc | Người làm | Hạn | Kiểm lại bằng |
|---|---|---|---|
| Tự tick cột học viên trong bảng G1 Day26 (mục 9) và ghi giờ bắt đầu/kết thúc, để có lần đo M1 và M6 đầu tiên. Sửa sau hạn thì ghi tệp và thời điểm theo `RULES.md`. | Đinh Hoàng Phong | 20/12/2026 | Số ô "Đủ"/13 ở cột người; commit trên fork |
| Nhờ một người thật (học viên lẻ nhóm khác hoặc TA) chọn ngẫu nhiên 1 dòng A# và hỏi 4 câu phản biện | Đinh Hoàng Phong; người hỏi | 20/12/2026 | Ghi kết quả M4 (x/4) vào bảng này |
| Dùng bảng phân vai và G1 cho 3 bài nộp kế tiếp | Đinh Hoàng Phong | 13/01/2027 (mốc 30 ngày) | M1, M3, M6 có số đo thật trên ≥ 3 bài |
| Đo lại M2 và M3 trên ≥ 5 bài, áp luật quyết định | Đinh Hoàng Phong | 12/02/2027 (mốc 60 ngày) | Lệnh `git log` trong Khối B và bảng phân vai |

**Phản biện chéo:** chưa thực hiện với người thật vì học viên làm một mình. Việc này được đưa vào dòng thứ hai của bảng trên, và cố ý không giả lập bằng AI.

---

**Ghi chú sử dụng AI.**
- **Đã dùng vào việc gì:** Claude Code (Opus 5.5) đọc đề, chạy lệnh `git log` và `grep` để đếm commit và trích AI log, phân loại 12 bài theo commit, rồi viết nháp dashboard và memo.
- **Học viên đã làm gì:** chọn tình huống (phương án dùng chính git log của mình), xác nhận MSSV, tên nhóm và quyền fork.
- **Cách kiểm lại:** mọi số đều chạy lại được bằng lệnh ghi ở Khối B. Bảng E2 có hash để đối chiếu từng ca. Lỗi đếm ban đầu (trailer nhiều dòng làm sai số commit) đã được phát hiện và chạy lại bằng định dạng một dòng.
- **Phần còn chưa kiểm:** phân loại "Có/Không/Không rõ" ở E2 do Claude Code làm từ message và diff. Theo yêu cầu học viên, Claude Code đã rà lần 2 bằng diff ngày 13/12/2026: 1 ca chuyển sang "Không rõ", M2 không đổi. Lần rà theo rubric cũng do Claude Code làm và phát hiện M5 thiếu target, đã sửa. Cột người trong G1 cũng do Claude Code tick theo ủy quyền, có ghi nhãn, nên không tính vào M1. Cột học viên trong bảng G1 phải do chính học viên điền, AI không điền.
