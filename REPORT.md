# Báo cáo Day 16 · Buổi 1 Track 4 (1 trang)

**Mã số:** 2A202603587
**Seed (in từ set_student):** 683564070

## 0. Kết quả

Accuracy val của bản nộp: **91.81%** · Số lần chạy trong `runs.csv`: **16**.

## 1. Vì sao bản khởi điểm (thí nghiệm A) học kém?

- Loss bước 0 là 3.76, khớp với ln(43), giúp giảm nghi ngờ về lỗi tính loss.
- Overfit một batch: loss giảm còn 1.5845 khi chưa chuẩn hoá và 0.0166 sau chuẩn hoá, cho thấy cơ chế huấn luyện có khả năng hoạt động đúng.
- Các đặc trưng HOG và màu sắc có mean/std khác nhau, gây khó khăn cho quá trình tối ưu.
- Sau chuẩn hoá, validation accuracy tăng từ 47.2% lên 88.2%, cho thấy thang đo đầu vào là nguyên nhân quan trọng khiến A học kém.

## 2. Bảng thí nghiệm (mỗi lần chỉ đổi một thứ)

| Mã | Lượt tham chiếu | Tham số thay đổi | Dự đoán val (%) | Kết quả val (%) | Hiện tượng (underfit / overfit / phân kỳ / ổn) | Vì sao |
|---|---|---|---|---|---|---|
| A | Khởi điểm | Không | 75 | 47.2 | Underfit | Đầu vào chưa chuẩn hoá |
| B | A | Chuẩn hoá | 80 | 88.2 | Ổn | Thang đo đồng đều hơn |
| C | B | Momentum | 77 | 91.0 | Ổn | Cập nhật trọng số hiệu quả hơn |
| D | C | Learning rate | 78 | 88.1 | Ổn | Tốc độ học thấp hơn |
| E | C | Adam | 79 | 87.2 | Overfit | Train tốt hơn val |
| F | C | Batch size | 81 | 91.0 | Ổn | Batch size chưa thay đổi |
| F-lr | F | Learning rate | 82 | 88.1 | Ổn | Tốc độ học thấp hơn |
| G | C | Hidden layers | 83 | 91.3 | Ổn | Tăng khả năng biểu diễn |
| H | G | Epoch | 84 | 91.8 | Overfit | Train đạt 100% |
| M | Mạng sâu | ReLU | 85 | 77.9 | Overfit | Chênh lệch train và val lớn |
| I | C | Dropout | 86 | 91.5 | Ổn | Hạn chế overfitting |
| J | C | Weight decay | 87 | 91.0 | Ổn | Điều chuẩn trọng số |
| K | C | Scheduler | 88 | 90.8 | Ổn | Điều chỉnh learning rate |
| L | C | Input noise | 89 | 91.0 | Ổn | Tăng khả năng chống nhiễu |
| X | C | Weight decay | 90 | 91.0 | Ổn | Kết quả không cải thiện |
| final | H | Giữ nguyên cấu hình | 0.918* | 91.81 | Overfit | Tái lập cấu hình tốt nhất |

*Lượt final nhập nhầm đơn vị dự đoán: 0.918 thay vì 91.8.*

### 2b. Ba hình đã chọn để trình chiếu

- **A:** Val 47.2%, mô hình underfit do đầu vào chưa chuẩn hoá; cần chuẩn hoá đặc trưng.
- **B:** Val tăng lên 88.2% sau chuẩn hoá; tiếp tục cải thiện bằng momentum.
- **Final:** Val đạt 91.81%, train đạt 100%; có thể thử dropout để giảm overfitting.

## 3. Cấu hình cuối

- Hidden layers: (512, 256), tăng khả năng biểu diễn.
- Activation: ReLU, giúp gradient lan truyền hiệu quả.
- Optimizer: SGD, learning rate 0.01, momentum 0.9.
- Batch size: 128, cân bằng tốc độ và độ ổn định.
- Epochs: 100, giúp mô hình học đầy đủ hơn.
- Normalize: True, đồng nhất thang đo đầu vào.
- Dropout, weight decay, input noise, label smoothing: 0.
- Scheduler: None; Nesterov: False.
- Seed offset: 0, đảm bảo khả năng tái lập.

**Ba lượt tốt nhất:** Final (91.81%), H (91.8%), I (91.5%).

**Ba lượt tệ nhất:** A (47.2%), M (77.9%), E (87.2%).

Lớp yếu nhất là lớp 37 (Go straight or left), accuracy khoảng 33.3%, bị nhầm sang Ahead only 20 lần, có thể do ký hiệu mũi tên tương tự nhau.

## 4. Điều tôi KHÔNG chắc

Kết quả có thể thay đổi theo seed. Validation accuracy chưa phản ánh đầy đủ hiệu quả trên tập test. Chưa kiểm chứng đầy đủ ảnh hưởng của sigmoid và tanh trên mạng sâu.

## 5. Nếu có thêm 30 phút, tôi sẽ thử gì và dự đoán kết quả

Thử thêm dropout 0.2 hoặc 0.4 trên cấu hình H để giảm overfitting. Dự đoán validation accuracy có thể đạt khoảng 92–93%.