# Workshop 1 - RICE Matrix

## Product

**StudyMate AI** - sản phẩm giúp sinh viên ôn luyện trắc nghiệm Python từ đề thật bằng cách tải đề lên, bóc câu hỏi tự động, chẩn đoán điểm yếu, sinh bài giảng theo lỗ hổng và luyện tập đúng trọng tâm.

## 1. Bảng RICE cho 5 tính năng cốt lõi

| # | Tính năng | Reach / quý | Impact | Confidence | Effort | RICE Score | Giải thích |
| ---: | --- | ---: | ---: | ---: | ---: | ---: | --- |
| 1 | Upload đề Python và bóc câu hỏi tự động | 300 | 3 | 80% | 2.0 | 360 | Đây là cửa vào chính của sản phẩm. Người dùng phải upload đề thì mới có dữ liệu để học. |
| 2 | Chẩn đoán điểm yếu theo chủ đề Python | 260 | 3 | 80% | 1.5 | 416 | Tính năng tạo khác biệt lớn: không chỉ chấm đúng/sai mà biết người học yếu phần nào. |
| 3 | Sinh bài giảng và giải thích theo lỗ hổng | 240 | 2 | 80% | 1.0 | 384 | Tác động cao, giúp người học hiểu vì sao sai và học lại đúng phần yếu. |
| 4 | Luyện tập thích nghi + kiểm tra mức độ nắm vững | 220 | 3 | 80% | 2.5 | 211.2 | Tính năng quan trọng dài hạn, nhưng phức tạp hơn vì cần quản lý vòng luyện, streak, mastery gate. |
| 5 | Dashboard admin quản lý user, token và chi phí AI | 20 | 2 | 50% | 1.5 | 13.3 | Hữu ích cho vận hành và scale, nhưng người dùng trực tiếp ít, phù hợp làm sau MVP. |

## 2. Xếp hạng ưu tiên

| Thứ tự | Tính năng | RICE Score |
| ---: | --- | ---: |
| 1 | Chẩn đoán điểm yếu theo chủ đề Python | 416 |
| 2 | Sinh bài giảng và giải thích theo lỗ hổng | 384 |
| 3 | Upload đề Python và bóc câu hỏi tự động | 360 |
| 4 | Luyện tập thích nghi + kiểm tra mức độ nắm vững | 211.2 |
| 5 | Dashboard admin quản lý user, token và chi phí AI | 13.3 |

## 3. Phân tích từng tính năng

### Upload đề Python và bóc câu hỏi tự động

Đây là tính năng nền tảng. Nếu không có upload và bóc đề, người học vẫn phải nhập câu hỏi thủ công, làm mất lợi thế chính của sản phẩm. Reach cao vì gần như mọi user đều cần dùng. Effort tương đối cao vì phải xử lý nhiều định dạng file, parse tài liệu, bóc câu hỏi, xác định đáp án và xử lý lỗi format.

### Chẩn đoán điểm yếu theo chủ đề Python

Đây là tính năng có điểm RICE cao nhất. Lý do là nó trực tiếp giải quyết pain point: người học không biết mình yếu phần nào. Nếu hệ thống chỉ chấm đúng/sai thì chưa khác nhiều so với Google Form. Nhưng nếu biết người học yếu ở vòng lặp, hàm, kiểu dữ liệu, OOP hay xử lý lỗi thì sản phẩm có giá trị rõ hơn.

### Sinh bài giảng và giải thích theo lỗ hổng

Tính năng này có effort thấp hơn nhưng impact cao. Sau khi phát hiện gap, hệ thống cần giúp người học hiểu lại kiến thức. Đây là phần AI phát huy tốt: sinh bài giảng ngắn, giải thích câu sai và đưa ví dụ Python phù hợp.

### Luyện tập thích nghi + kiểm tra mức độ nắm vững

Đây là tính năng rất quan trọng nhưng effort cao hơn. Nó cần quản lý câu luyện, sinh bù câu hỏi, kiểm soát vòng luyện, mini-streak và mastery gate. Đây là phần làm sản phẩm sâu hơn chatbot, nhưng nên triển khai sau khi phần chẩn đoán và giải thích đã ổn.

### Dashboard admin quản lý user, token và chi phí AI

Tính năng này quan trọng cho vận hành thật, đặc biệt khi scale hoặc demo business. Tuy nhiên, với MVP cho người học, reach trực tiếp thấp vì chỉ admin dùng. Nên đưa vào roadmap hoặc làm bản tối giản sau: thống kê số user, số lần gọi AI, token và chi phí.

## 4. Ma trận 2x2 Value - Effort

**Trục ngang:** Effort thấp -> cao  
**Trục dọc:** Value thấp -> cao

| Nhóm | Tính năng | Lý do |
| --- | --- | --- |
| Quick Win - làm trước | Sinh bài giảng và giải thích theo lỗ hổng | Giá trị cao, effort vừa phải, trực tiếp làm sản phẩm khác chatbot thường. |
| Quick Win - làm trước | Chẩn đoán điểm yếu theo chủ đề Python | Giá trị cao, tạo khác biệt chính vì giúp người học biết mình yếu phần nào. |
| Strategic Bet - đầu tư dài hạn | Upload đề Python và bóc câu hỏi tự động | Đây là lõi sản phẩm, tạo lợi thế dài hạn, nhưng cần nhiều công sức để làm ổn định. |
| Strategic Bet - đầu tư dài hạn | Luyện tập thích nghi + kiểm tra mức độ nắm vững | Là phần giúp sản phẩm sâu hơn, nhưng cần nền tảng chẩn đoán và giải thích ổn trước. |
| Non-starter / Làm sau | Dashboard admin quản lý user, token và chi phí AI | Có giá trị vận hành, nhưng chưa phải ưu tiên số 1 của MVP cho người học. |
| Non-starter / Làm sau | Mở rộng hệ thống từ trắc nghiệm Python sang nhiều môn học khác | Có giá trị dài hạn, nhưng làm quá sớm sẽ tăng độ phức tạp về dữ liệu, prompt, nhãn chủ đề và cách đánh giá. |

## Kết luận ưu tiên

Trong MVP, nhóm nên tập trung làm tốt trước một ngách cụ thể là ôn luyện trắc nghiệm Python. Luồng ưu tiên là: tải đề, bóc câu hỏi, phát hiện điểm yếu, học lại và luyện tập. Sau khi lõi sản phẩm ổn định, nhóm mới nên mở rộng sang admin dashboard hoặc nhiều môn trắc nghiệm khác.

