🛠 Hướng dẫn cài đặt và sử dụng
1. Yêu cầu môi trường

Python >= 3.9

Hệ điều hành: Windows / macOS / Linux

Khuyến nghị sử dụng virtual environment hoặc Anaconda

2. Cài đặt thư viện

Di chuyển đến thư mục chứa dự án và chạy:

pip install -r requirements.txt


Nếu chưa có file requirements.txt, có thể cài đặt thủ công:

pip install pandas numpy scikit-learn xgboost optuna streamlit joblib matplotlib seaborn

3. Chuẩn bị tệp mô hình

Đảm bảo các tệp sau tồn tại trong thư mục gốc của dự án:

fraud_model_pipeline.pkl
fraud_threshold_020.pkl


fraud_model_pipeline.pkl: pipeline mô hình đã được huấn luyện

fraud_threshold.pkl: ngưỡng quyết định dùng để phân loại gian lận

4. Chạy ứng dụng dự đoán

Tại thư mục dự án, chạy lệnh:

streamlit run app.py


Sau khi chạy thành công, mở trình duyệt và truy cập:

http://localhost:8501

5. Hướng dẫn sử dụng ứng dụng

Tải lên file dữ liệu giao dịch định dạng CSV (chưa one-hot encoding)

Ứng dụng sẽ tự động:

Tiền xử lý dữ liệu

Trích xuất đặc trưng

Dự đoán xác suất gian lận

Kết quả hiển thị bao gồm:

Xác suất gian lận của từng giao dịch

Nhãn dự đoán gian lận (0/1)

Tỷ lệ gian lận tổng thể

Thống kê xác suất (min / mean / max)

Có thể:

Lọc chỉ các giao dịch gian lận

Điều chỉnh số dòng hiển thị

Tải kết quả dự đoán về máy

6. Lưu ý

File dữ liệu đầu vào cần chứa các cột cơ bản như:

Transaction Date

Transaction Amount

Payment Method

Product Category

Device Used

Shipping Address

Billing Address

Các cột không cần thiết sẽ được tự động loại bỏ trong quá trình tiền xử lý.

Ứng dụng sử dụng decision threshold mặc định = 0.3 nhằm ưu tiên phát hiện gian lận.

📌 Ứng dụng được thiết kế để hỗ trợ phát hiện sớm gian lận trong bối cảnh dữ liệu mất cân bằng, phù hợp cho mục đích học tập và trình diễn mô hình.