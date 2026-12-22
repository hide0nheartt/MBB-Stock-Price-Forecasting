# Dự báo giá cổ phiếu Ngân hàng TMCP Quân đội (MBB) bằng các mô hình Học máy

Repository lưu trữ mã nguồn Python và dữ liệu thực nghiệm phục vụ Báo cáo Thực tập tốt nghiệp, nghiên cứu ứng dụng các mô hình Machine Learning trong dự báo giá cổ phiếu **MBB**.

## Danh sách tệp

| Tên tệp | Nội dung |
| :--- | :--- |
| `01_Data_Loading_and_Inspection.ipynb` | Đọc dữ liệu gốc và kiểm tra cấu trúc. |
| `02-DataPreprocessing.ipynb` | Tiền xử lý và làm sạch dữ liệu. |
| `02_bank_clean.parquet` | Dữ liệu nhóm cổ phiếu ngân hàng đã làm sạch. |
| `02_mbb_preprocessed.parquet` | Dữ liệu cổ phiếu MBB sau tiền xử lý. |
| `03-EDA-MBB.ipynb` | Phân tích khám phá dữ liệu (EDA). |
| `04-FeatureEngineering.ipynb` | Tạo các đặc trưng đầu vào cho mô hình. |
| `05.1-NaiveModel.ipynb` | Mô hình cơ sở (Naive). |
| `05.2-LinearRegression.ipynb` | Mô hình Hồi quy tuyến tính (Linear Regression). |
| `05.3-RandomForest.ipynb` | Mô hình Random Forest. |
| `05.4-XGBoost.ipynb` | Mô hình XGBoost. |
| `06-ModelEvaluation.ipynb` | Đánh giá hiệu năng và kiểm định thống kê. |

## Công cụ sử dụng

* **Ngôn ngữ:** Python 3.x (Google Colab / Jupyter Notebook)
* **Thư viện:** `pandas`, `numpy`, `scikit-learn`, `xgboost`, `statsmodels`, `matplotlib`, `seaborn`

## Cách sử dụng

Nhấp trực tiếp vào từng tệp `.ipynb` để xem mã nguồn và biểu đồ kết quả, hoặc tải các tệp `.ipynb` cùng dữ liệu `.parquet` lên Google Colab để chạy lại thực nghiệm.
