# Workshop 2 - Now / Next / Later Roadmap

## Product

**StudyMate AI** - hệ thống giúp sinh viên biến đề trắc nghiệm Python thật thành lộ trình học cá nhân hóa.

## NOW

### Vấn đề cần giải quyết hiện tại

Sinh viên ôn trắc nghiệm Python từ đề thật nhưng vẫn mất nhiều thời gian tự tách câu hỏi, tự dò đáp án và không biết mình yếu phần kiến thức nào.

### Đang tập trung

1. Hoàn thiện luồng tải đề Python và bóc câu hỏi tự động.
2. Gắn chủ đề kiến thức Python cho từng câu hỏi.
3. Chẩn đoán điểm yếu của người học sau khi làm bài.
4. Sinh bài giảng ngắn và giải thích theo lỗ hổng kiến thức.
5. Đảm bảo các guardrails cơ bản: kiểm tra câu hỏi, AI giám khảo, không lộ đáp án trước khi trả lời.

### Lý do đặt ở Now

Đây là các tính năng cốt lõi của MVP và có RICE score cao nhất. Nếu chưa làm tốt phần này, sản phẩm chưa khác biệt rõ với việc dùng chatbot hoặc Google Form.

### Nhóm vấn đề Now

1. Làm sao biến đề Python thật thành bộ câu hỏi có cấu trúc?
2. Làm sao biết người học yếu chủ đề Python nào?
3. Làm sao giúp người học học lại đúng phần đang yếu?

## NEXT

### Vấn đề cần giải quyết tiếp theo

Sau khi người học đã có lộ trình học, hệ thống cần đảm bảo họ không chỉ làm đúng ngẫu nhiên mà thật sự nắm vững kiến thức.

### Sẽ làm sau Now

1. Hoàn thiện luyện tập thích nghi theo từng lỗ hổng.
2. Cải thiện cơ chế kiểm tra mức độ nắm vững trước khi qua chủ đề.
3. Sinh bù câu luyện khi kho câu hỏi bị thiếu.
4. Mở rộng và hoàn thiện golden dataset / human-labeled dataset.
5. Tính accuracy chính thức cho các bước bóc câu hỏi, xác định đáp án và gắn chủ đề.
6. Cải thiện khả năng truy vết câu hỏi về đoạn gốc trong tài liệu.

### Lý do đặt ở Next

Đây là nhóm tính năng có giá trị dài hạn nhưng cần nền tảng Now ổn định trước. Khi hệ thống đã bóc đề và phát hiện điểm yếu tốt, bước tiếp theo là làm cho quá trình luyện tập sâu hơn, đáng tin hơn và đo lường được tốt hơn.

### Nhóm vấn đề Next

1. Làm sao biết người học đã thật sự nắm vững một chủ đề?
2. Làm sao đo chất lượng AI bằng bộ dữ liệu được con người xác nhận?
3. Làm sao giảm rủi ro khi AI bóc đề hoặc gắn nhãn sai?

## LATER

### Vấn đề dài hạn

Khi sản phẩm có nhiều người dùng và nhiều lớp học hơn, nhóm cần mở rộng phạm vi môn học, quản lý chi phí AI và hỗ trợ vận hành ở quy mô lớn.

### Có thể làm về sau

1. Mở rộng từ trắc nghiệm Python sang nhiều môn trắc nghiệm khác.
2. Xây dựng dashboard admin quản lý người dùng, token và chi phí AI.
3. Theo dõi số user active, số lượt upload đề, số lần gọi AI và chi phí theo tháng.
4. Đặt hạn mức token / chi phí để kiểm soát ngân sách.
5. Cảnh báo dùng quá mức, lỗi AI hoặc chi phí vượt ngưỡng.
6. Phát triển dashboard cho giảng viên để xem lỗ hổng kiến thức của từng sinh viên / lớp.

### Lý do đặt ở Later

Các hướng này có giá trị vận hành và mở rộng lớn, nhưng chưa cần cho MVP. Nếu làm đa môn hoặc admin dashboard quá sớm, nhóm sẽ phân tán nguồn lực trước khi chứng minh được lõi sản phẩm cho môn Python.

### Nhóm vấn đề Later

1. Làm sao mở rộng StudyMate AI từ Python sang nhiều môn học?
2. Làm sao admin kiểm soát chi phí AI khi số người dùng tăng?
3. Làm sao giảng viên theo dõi tiến độ và lỗ hổng của cả lớp?

## Roadmap Summary

| Giai đoạn | Trọng tâm | Output chính |
| --- | --- | --- |
| Now | Chứng minh lõi sản phẩm cho trắc nghiệm Python | Upload đề, bóc câu hỏi, gắn chủ đề, chẩn đoán điểm yếu, sinh bài học |
| Next | Làm hệ thống học sâu hơn và đáng tin hơn | Luyện tập thích nghi, mastery gate, golden dataset, accuracy chính thức |
| Later | Mở rộng vận hành và quy mô | Đa môn, admin dashboard, quản lý token/chi phí, dashboard giảng viên |

