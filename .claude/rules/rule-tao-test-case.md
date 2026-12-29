# Đây là quy định chung bắt buộc đọc trước khi thuc hiện bất kỳ task nào
# # Sinh testcase
- Phải đặt tên test case  ID theo chuẩn mực cố định TC_<Module>_<Mã số>.
- Mỗi test case phải có các step rõ rạng, đọc vào hiểu ngay, phải có data input cho từng test case.
- Format testcase phải chuẩn gồm cá cột: Test case ID, Test case name, Preconditon, Steps, Data input, Expected result, Level, Is Automation
## Execution test case
- Khi thực hiện test case phải ghi rõ kết quả (Actual Result) và trạng thái (Status) của test case.
## Mở thiết bị
- Khi mở thiết bị phải mở maximize, đảm bảo môi trường giả, phản ánh đúng hành vi thật, kết quả đúng.
# Kỹ thuật sinh test case
- Khi sinh test case, phhải dựa vào các tài liệu : Requirement, Design, User Story, Use case, Flow chart
Dựa vào các kỹ thuật
1. Equivalence Partitoning (EF): Kỹ thuật phân vùng tương đương, chia dữa liệu đầu vào thành cá nhóm tương ddwong, chọn một giá trị đại diện cho mỗi nhóm để kiểm thử
2. Boundary Value Analysis (DVA): Kỹ thuật phân tích giá trị biên, tập trung vào cá giá trị biên của dữ liệu đầu vào, kiểm thử các giá trị ngay dưới, trên và tại các giá trị biên
3. Decision Table (ET): Kỹ thuật lập bảng các tổ hợp điều kiện và hành động tương ứng. Mỗi cột là một quy tắc nghiệp vụ và được chuyển thành ít nhất một test case.
4. State Transition Testing (STT): hiết kế test case dựa trên các trạng thái của hệ thống, sự kiện làm chuyển trạng thái và hành động đi kèm, gồm cả chuyển đổi hợp lệ và không hợp lệ.
5. Use Case Testing( UCT): Kỹ thuật thiết kế test case từ các kịch bản tương tác giữa tác nhân (actor) và hệ thống để đạt một mục tiêu, gồm luồng chính, luồng thay thế và luồng ngoệ.
6. Error Guessing (EG)Kỹ thuật dựa trên kinh nghiệm của tester để dự đoán chỗ hệ thống dễ sai, rồi thiết kế test case nhắm vào đó.
## Output test case
- Khi sinh test case xong , phải xuất ra file excel theo chuẩn template có sẵn.
- File excel phải được lưu ở thư mục đúng theo quy định của dự án
