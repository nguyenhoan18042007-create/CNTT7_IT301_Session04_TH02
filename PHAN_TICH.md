# Techcombank Savings CLI — phân tích và thiết kế

## 1. Dữ liệu và quy tắc
principal là đồng nguyên. rate_bp là điểm cơ bản theo năm (6,5% = 650); lãi từng tháng = principal * rate_bp // 120000, làm tròn xuống ngay từng tháng rồi nhập gốc. Không dùng float khi tính tiền hoặc đọc lãi suất. Chức năng 1 hợp lệ mới cập nhật đồng thời principal và rate_bp; nhập sai giữ cấu hình trước.

| Chức năng | Input | Output |
|---|---|---|
| 1. Nhập cấu hình | Tiền 1000000–10000000000; lãi 0–20%, tối đa 2 số lẻ, nhận dấu phẩy/chấm | "Đã lưu: gửi <tiền>, lãi <r>%/năm." r luôn có 2 số lẻ |
| 2. Tính số dư | Số tháng nguyên 1–600 | "Sau <n> tháng: <tiền>" |
| 3. Đạt mục tiêu | Tiền mục tiêu qua parse_money, cùng khoảng tiền hợp lệ | "Cần <k> tháng để đạt <tiền>." hoặc ValueError đúng thông báo |
| 4. Bảng năm | Số năm nguyên 1–50 | Mỗi dòng "Năm <i>: <tiền>", năm 1 trước |
| 5. Thoát | 5 | "Cảm ơn quý khách đã sử dụng dịch vụ Techcombank!" |

Chưa có cấu hình mà chọn 2–4: in "Chưa nhập tiền gửi và lãi suất (chức năng 1)." và quay lại ngay, không hỏi tham số tiếp. Giữ nguyên money, parse_money, parse_rate và show_menu.

## 2. Đệ quy và bảo đảm dừng
### balance_after(principal, rate_bp, months)
Cơ sở months == 0 trả principal. Bước: tính next_balance = principal + principal * rate_bp // 120000 rồi gọi balance_after(next_balance, rate_bp, months - 1). Giảm số tháng 1 mỗi lần; tính lãi trên số dư hiện tại đúng quy tắc. Lãi 0 vẫn dừng vì months giảm. Hàm hỗ trợ cơ sở 0; giao diện chỉ nhận 1–600. Từ chối số tháng ngoài 0–600.

### months_to_reach(principal, rate_bp, target, months=0)
1. Nếu principal >= target, trả months ngay (mặc định 0), kể cả khi rate_bp = 0 hoặc vừa đạt ở tháng 600.
2. Tính interest. Nếu interest <= 0 thì báo "Số dư không tăng, không bao giờ đạt mục tiêu" ngay, không gọi tiếp.
3. Nếu months >= 600 mà chưa đạt, báo "Cần hơn 600 tháng để đạt mục tiêu".
4. Gọi lại với principal + interest và months + 1. Không cộng thêm lần nữa khi trả, vì months đã là số tháng tích lũy.

Số dư nhỏ đến mức lãi làm tròn thành 0 cũng phải dừng ngay, không chỉ kiểm tra rate_bp == 0. Nếu có tăng thì mỗi bước hoặc tới mục tiêu, hoặc tăng biến đếm; không đi quá 600 bước.

### yearly_table(principal, rate_bp, years)
Cơ sở years == 0 trả []. Tính số dư một năm bằng balance_after(..., 12), rồi trả [next_balance] + yearly_table(next_balance, rate_bp, years - 1). Thứ tự năm được giữ, mỗi bước giảm years. Không tính lại từ tiền gốc cho từng mốc. Hàm hỗ trợ cơ sở 0; giao diện nhận 1–50.

## 3. Độ sâu, thời gian và bộ nhớ
months_to_reach có tối đa 601 khung của chính hàm (months 0..600). Với giới hạn Python thông thường khoảng 1000 và ngữ cảnh gọi nông của CLI, giới hạn 600 giúp tránh RecursionError mà không cần tăng recursionlimit; môi trường đặt giới hạn thấp hơn vẫn có thể lỗi, menu có bắt lỗi. Đây là giới hạn kỹ thuật của bài, không phải cam kết cho cấu hình Python tùy ý.

- balance_after m tháng: O(m) thời gian, m + 1 khung, O(m) bộ nhớ stack.
- months_to_reach k tháng: O(k) thời gian, O(k) stack với k <= 600.
- yearly_table y năm: 12y bước tính tháng, O(y) công việc số học; phép nối list đầu với đuôi sao chép tổng O(y²) tham chiếu. Tổng thời gian O(y²), stack và bộ nhớ phụ đỉnh O(y), đầu ra O(y). Khi tính một năm, chỉ có thêm 13 khung balance_after trên số khung yearly_table hiện có; không tạo 600 khung tháng cùng lúc cho bảng 50 năm.
- Các Big-O trên coi phép toán nguyên có chi phí cố định. Trong Python, số nguyên rất lớn có chi phí theo độ dài số.

## 4. Bẫy dữ liệu và thông báo
| Bẫy | Kết quả |
|---|---|
| Mục tiêu <= số dư | Trả 0 tháng |
| Lãi suất 0, chưa đạt | ValueError("Số dư không tăng, không bao giờ đạt mục tiêu") |
| principal=100000, rate_bp=1 | Lãi nguyên bằng 0, cùng lỗi như trên |
| Chưa đạt sau 600 tháng | ValueError("Cần hơn 600 tháng để đạt mục tiêu") |
| Tiền ngoài khoảng/không nguyên | "Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000" |
| Lãi sai | "Lỗi: Lãi suất phải từ 0 đến 20 (%/năm), tối đa 2 chữ số thập phân" |
| Tháng sai | "Lỗi: Số tháng phải là số nguyên từ 1 đến 600" |
| Năm sai | "Lỗi: Số năm phải là số nguyên từ 1 đến 50" |
| Menu sai | "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5." |

Hàm nghiệp vụ không input/print. Menu bắt ValueError và thêm tiền tố "Lỗi: ", rồi lặp. EOF/Ctrl+C thoát có lời chào. Không sửa cấu hình khi chỉ một trong hai trường ở chức năng 1 đúng.

## 5. Luồng chương trình
Khởi tạo cấu hình None → in menu → đọc lựa chọn → kiểm tra điều kiện đã nhập cấu hình → hỏi dữ liệu riêng từng chức năng → gọi hàm đệ quy → định dạng tiền bằng money → in kết quả → quay lại. Nếu chọn 5 thì kết thúc; lỗi đầu vào quay lại menu.

## 6. Đối chiếu mẫu
100000000 đồng, 650 điểm cơ bản: 1 tháng = 100541666; 12 tháng = 106697178; mục tiêu 120000000 cần 34 tháng; bảng 3 năm = [106697178, 113842881, 121467143]. Làm tròn riêng mỗi tháng nên không thay bằng công thức lũy thừa làm tròn một lần cuối. Bộ kiểm tra gốc giữ nguyên, kết quả thực tế trong KET_QUA.txt.
