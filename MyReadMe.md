
```
pip3 install kaggle

export KAGGLE_API_TOKEN=KGAT_06036541992e80b5a0a3b01e7f5cda9e
kaggle competitions list

kaggle datasets download -d rohanparekh/housing-price-prediction
unzip housing-price-prediction.zip

copy and rename the csv file to data/raw/house_dataset.csv


kaggle datasets list -s "housing price prediction"

```

| Tên Cột      | Kiểu Dữ Liệu | Loại Biến   | Thuật Toán Xử Lý / Encoding | Ghi Chú Quan Trọng                                                |
|--------------|--------------|-------------|-----------------------------|-------------------------------------------------------------------|
| date         | Object       | Time-series | pd.to_datetime              | Chuyển về năm/tháng để bắt trend thời gian.                       |
| price        | float64      | Target      | Loại bỏ giá trị = 0         | Có ~49 dòng giá bằng 0, cần xóa hoặc điền giá trị trung bình.     |
| bedrooms     | float64      | Discrete    | Giữ nguyên                  | Kiểm tra outliers (ví dụ: nhà 33 phòng ngủ).                      |
| bathrooms    | float64      | Continuous  | Giữ nguyên                  | Thường để dạng float vì có phòng tắm 1.5, 2.5.                    |
| sqft_...     | int64        | Continuous  | Log Transformation          | Các cột diện tích thường bị lệch (skewed), dùng Log để chuẩn hóa. |
| waterfront   | int64        | Binary      | Giữ nguyên                  | Đã là 0 và 1, không cần xử lý thêm.                               |
| view / cond. | int64        | Ordinal     | Giữ nguyên                  | Là thang điểm (0-4), giữ nguyên để mô hình hiểu thứ bậc.          |
| street       | object       | High-card.  | Drop (Xóa bỏ)               | Quá nhiều giá trị duy nhất, không có ý nghĩa thống kê cao.        |
| city         | object       | Categorical | Target Encoding             | Nên dùng Target Encoding hoặc One-Hot nếu số thành phố ít.        |
| statezip     | object       | Categorical | Label Encoding              | Chứa mã bưu điện, hữu ích để xác định khu vực giàu/nghèo.         |
| country      | object       | Constant    | Drop                        | Thường chỉ có "USA", không mang lại giá trị dự báo.               |



```
conda create -n ds_env python=3.12
conda activate ds_env
conda deactivate


# fix the issue with M1 chip
conda init zsh
source ~/.zshrc

# conda activate base

# test environment
python -c "import struct; print(struct.calcsize('P') * 8)"


# 1. Tạo môi trường mới tên là 'house_env' với Python 3.10 64-bit
conda create -n house_env python=3.12 -y

# 2. Kích hoạt môi trường
conda activate house_env

# 3. Cài đặt các thư viện từ file requirements.txt của bạn
pip install -r requirements.txt


python -m ipykernel install --user --name house_env --display-name "Python 3.12 (House-M1)"


# install required library
brew install libomp
brew install lightgbm
pip install lightgbm

```