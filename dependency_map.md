# Workshop 4 - Dependency Map, Plan B and Critical Path

## Product

**StudyMate AI** - sản phẩm phụ thuộc vào AI để bóc câu hỏi, xác định đáp án, gắn chủ đề, sinh bài học và hỗ trợ luyện tập cá nhân hóa cho sinh viên ôn trắc nghiệm Python.

## 1. Ba external dependencies có thể ảnh hưởng dự án trong 30 ngày tới

### Dependency 1: OpenAI API / mô hình AI

**Rủi ro**

StudyMate AI phụ thuộc vào mô hình AI để bóc câu hỏi, xác định đáp án, gắn chủ đề, sinh bài giảng, sinh câu luyện và giải thích. Nếu API lỗi, bị giới hạn tốc độ, tăng chi phí hoặc chất lượng phản hồi giảm, luồng học chính có thể bị ảnh hưởng.

**Worst-case scenario**

Người học upload đề nhưng hệ thống không bóc được câu hỏi hoặc không sinh được bài luyện do API lỗi, timeout hoặc quá hạn mức.

**Plan B**

1. Cache kết quả đã sinh để giảm số lần gọi AI.
2. Giới hạn số lần gọi AI theo user / ngày.
3. Cho phép người dùng chỉnh tay câu hỏi / đáp án nếu AI bóc chưa tốt.
4. Chuẩn bị khả năng đổi model rẻ hơn hoặc model dự phòng cho các tác vụ ít quan trọng.
5. Nếu AI lỗi, hệ thống trả thông báo rõ ràng và cho phép thử lại sau.

**Cost của Plan B**

Thời gian: khoảng 5-7 ngày để làm bản tối thiểu gồm cache, quota đơn giản và fallback lỗi rõ ràng.  
Chi phí: tăng nhẹ công phát triển; chi phí AI giảm nếu cache hoạt động tốt.

### Dependency 2: Chất lượng file đề đầu vào

**Rủi ro**

Hệ thống phụ thuộc vào đề / tài liệu do người dùng tải lên. Nếu file bị scan mờ, thiếu text, định dạng xấu, thiếu lựa chọn hoặc đáp án không rõ ràng, AI có thể bóc sai câu hỏi hoặc mất nội dung lựa chọn.

**Worst-case scenario**

Người học upload đề nhưng hệ thống bóc thiếu câu, mất đáp án / lựa chọn hoặc tạo ra dữ liệu không đủ tin cậy để luyện tập.

**Plan B**

1. Kiểm tra chất lượng file trước khi xử lý.
2. Cảnh báo nếu PDF có quá ít text hoặc có khả năng là file scan.
3. Cho phép người dùng xem lại, thêm, sửa, xóa câu hỏi trước khi luyện tập.
4. Đánh dấu câu thiếu lựa chọn hoặc đáp án là "cần review".
5. Không đưa câu chưa đạt validate vào luồng luyện chính.

**Cost của Plan B**

Thời gian: khoảng 3-5 ngày để hoàn thiện cảnh báo chất lượng file và luồng review câu hỏi.  
Chi phí: chủ yếu là công frontend / backend; không làm tăng nhiều chi phí AI.

### Dependency 3: Dữ liệu đánh giá / golden dataset

**Rủi ro**

Để chứng minh AI hoạt động chính xác, dự án cần bộ dữ liệu chuẩn được con người xác nhận. Nếu không có golden dataset đủ tốt, các số liệu accuracy có thể bị xem là chưa đủ tin cậy.

**Worst-case scenario**

Ban giám khảo hoặc người dùng hỏi "AI đúng bao nhiêu phần trăm?" nhưng nhóm chỉ có số đo trên vài đề nhỏ, chưa có dữ liệu review tay đủ chắc.

**Plan B**

1. Dùng candidate golden dataset hiện có gồm 4 đề Python thật, 120 câu.
2. Chỉ đưa 105 câu đủ điều kiện vào eval.
3. Loại hoặc review lại 15 câu thiếu / mất nội dung lựa chọn.
4. Cho 1-2 thành viên review tay đáp án và nhãn chủ đề.
5. Tính lại accuracy chính thức trên tập đã review.

**Cost của Plan B**

Thời gian: khoảng 1-2 ngày để review tay 105 câu và tính metric.  
Chi phí: gần như không tốn chi phí AI, chủ yếu là thời gian review của nhóm.

## 2. Critical Path cho cột NOW

### Các task chính

1. Hoàn thiện luồng tải đề Python và parse tài liệu.
2. Bóc câu hỏi trắc nghiệm từ đề thật.
3. Xác định đáp án và gắn chủ đề kiến thức Python.
4. Cho người dùng review / chỉnh sửa câu hỏi trước khi luyện tập.
5. Làm bài chẩn đoán để phát hiện điểm yếu.
6. Sinh bài giảng, giải thích và câu luyện theo lỗ hổng.
7. Kiểm tra mức độ nắm vững và bài kiểm tra đầu ra.
8. Đo evaluation metrics, guardrails, cost và golden dataset.

### Dependency giữa các task

| Dependency | Giải thích |
| --- | --- |
| Task 1 chặn Task 2 | Vì phải parse được tài liệu thì mới bóc được câu hỏi. |
| Task 2 chặn Task 3 và Task 4 | Vì phải có câu hỏi thì mới xác định đáp án, gắn chủ đề và cho người dùng review. |
| Task 3 chặn Task 5 | Vì phải có đáp án và chủ đề thì mới chẩn đoán đúng điểm yếu. |
| Task 5 chặn Task 6 | Vì phải biết người học yếu phần nào thì mới sinh bài giảng / câu luyện theo lỗ hổng. |
| Task 6 chặn Task 7 | Vì người học cần luyện tập trước khi kiểm tra mức độ nắm vững. |
| Task 1-7 chặn Task 8 | Vì chỉ khi luồng sản phẩm chạy được thì mới đo evaluation, guardrails, cost và golden dataset có ý nghĩa. |

## Critical Path

```text
Tải đề và parse tài liệu
  -> Bóc câu hỏi
  -> Xác định đáp án và gắn chủ đề
  -> Chẩn đoán điểm yếu
  -> Sinh bài học / câu luyện
  -> Kiểm tra mức độ nắm vững
  -> Đo đánh giá
```

Đây là chuỗi dài nhất và quan trọng nhất. Nếu một bước trong chuỗi này lỗi, người học sẽ không đi được từ đề Python thật đến lộ trình luyện tập cá nhân hóa.

## Summary Table

| Dependency | Worst-case | Plan B | Cost |
| --- | --- | --- | --- |
| OpenAI API / mô hình AI | Không bóc được câu hỏi hoặc không sinh được bài luyện | Cache, quota, fallback model, thông báo lỗi rõ ràng, cho thử lại | 5-7 ngày |
| Chất lượng file đề đầu vào | Bóc thiếu câu, mất đáp án / lựa chọn | File quality check, review flow, validate trước khi luyện | 3-5 ngày |
| Golden dataset | Không chứng minh được accuracy đủ tin cậy | Review tay 105 câu, loại 15 câu lỗi, tính lại metric | 1-2 ngày |

