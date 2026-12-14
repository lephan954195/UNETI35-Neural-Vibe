# SoundSense AI – Nhận diện âm thanh trong môi trường trường học
## 1. Cài đặt môi trường

Yêu cầu Python và các thư viện được liệt kê trong `requirements.txt`.

Cài đặt bằng lệnh:

```bash
pip install -r requirements.txt
```

Dự án được phát triển và thực nghiệm trên Google Colab. Khi chạy trên môi trường này, cần kết nối Google Drive để truy cập dữ liệu.

## 2. Hướng dẫn chạy chương trình

### Bước 1: Chuẩn bị dữ liệu

Đặt dữ liệu theo cấu trúc mà Notebook khai báo.

Đường dẫn Google Drive được sử dụng trong quá trình thực nghiệm:

```text
/content/drive/MyDrive/AI03/
```

Cần có các thành phần dữ liệu:
- `data/dataaugmentation/train/`
- `data/dataaugmentation/test/`
- `data/dataaugmentation/noise_samples/` (nếu thực hiện các thí nghiệm sử dụng noise).

tải dữ liệu và đường dẫn drive ở đây:
https://drive.google.com/drive/folders/1P0rLuSGT1sd1KR4AiJIHHOx0cjjawYTx?hl=vi
tải thư mục lên "drive của tôi" để có thể chạy googlecolab
### Bước 2: Chạy các Notebook

Mở thư mục `notebooks/` và chạy lần lượt:

**Notebook 01 – Baseline Random Forest + MFCC**

`01_baseline_rf_mfcc.ipynb`

Thực hiện tiền xử lý âm thanh, trích xuất MFCC, huấn luyện Random Forest và đánh giá baseline.

**Notebook 02 – Baseline YAMNet + SVM**

`02_baseline_yamnet_svm.ipynb`

Tải YAMNet pretrained, trích xuất embedding, huấn luyện SVM và đánh giá baseline.

**Notebook 03 – Final Model**

`03_final_model.ipynb`

Thực hiện các thí nghiệm tăng cường dữ liệu, Group Cross Validation, tối ưu tham số SVM, huấn luyện mô hình cuối cùng và lưu các thành phần phục vụ dự đoán.

## 3. Kết quả thực nghiệm

### 3.1. So sánh hai mô hình baseline

| Chỉ số | Random Forest + MFCC | YAMNet + SVM |
|---|---:|---:|
| Accuracy | 87,50% | 92,50% |
| Macro-Precision | 87,70% | 94,55% |
| Macro-Recall | 87,50% | 92,50% |
| Macro-F1 | 87,31% | 92,84% |

YAMNet + SVM đạt kết quả tốt hơn trên tập Validation Fold 4 và được lựa chọn để tiếp tục thực nghiệm.

### 3.2. Mô hình cuối cùng

Cấu hình được lựa chọn:

- Feature Extractor: YAMNet pretrained.
- Embedding: Mean + Standard Deviation, 2.048 chiều.
- Preprocessing: StandardScaler.
- Classifier: SVM Polynomial.
- Kernel: `poly`.
- C: `100`.
- Gamma: `scale`.
- Class weight: `balanced`.

Kết quả đánh giá được ghi nhận trên 40 tệp âm thanh gốc thuộc Fold 4:

- Accuracy: 100%.
- Macro-Precision: 100%.
- Macro-Recall: 100%.
- Macro-F1: 100%.

Đây là kết quả trên tập đánh giá Fold 4 của bộ dữ liệu thực nghiệm, không đại diện cho mức chính xác được đảm bảo trên mọi âm thanh thực tế.

## 4. Kết quả và sản phẩm đầu ra

Các kết quả thực nghiệm được lưu trong thư mục `results/`, bao gồm:

- Các chỉ số đánh giá mô hình (`metrics.json`).
- Confusion Matrix.
- Classification Report.
- Bảng so sánh các thí nghiệm.
- Các file mô hình đã huấn luyện.
- Metadata và danh sách tệp được sử dụng trong thực nghiệm.

Mô hình cuối cùng được lưu dưới dạng file Joblib để phục vụ dự đoán âm thanh mới.

## Lưu ý

- Cần sử dụng đúng metadata và cấu trúc thư mục dữ liệu.
- Cần kiểm tra đường dẫn dữ liệu trước khi chạy Notebook.
- YAMNet pretrained được tải từ TensorFlow Hub; cần kết nối Internet khi chưa có bản cache.
- Kết quả có thể thay đổi nếu khác phiên bản thư viện, môi trường hoặc dữ liệu đầu vào.
- Các xác suất do SVM cung cấp chỉ mang tính tham khảo, chưa được đảm bảo hiệu chuẩn.
- Hệ thống chỉ phân loại âm thanh vào 5 nhãn đã huấn luyện, không tự xác nhận một sự cố thực tế.

## Thông tin nhóm

- Mã đội: [UNETI35]
- Tên đội: [NeuralVibe]
- Thành viên 1: [Lê Văn Mạnh]
- Thành viên 2: [Lê Thị Hương Phấn]
- Thành viên 3: [Trần Đình Quang]
