# Phần Mềm Nhận Dạng 5 Vật Dụng Trong Nhà Bếp

Dự án phân loại và nhận dạng vị trí 5 loại đồ vật trong nhà bếp sử dụng Deep Learning.

## Các Vật Dụng Được Nhận Dạng
- Bát (Bowl)
- Đũa (Chopsticks) 
- Cốc (Glass)
- Dao (Knife)
- Muỗng (Spoon)

## Tính Năng
- **Phân loại đối tượng**: Xác định loại vật dụng trong ảnh
- **Định vị đối tượng**: Xác định vị trí (bounding box) của vật dụng
- **Giao diện web**: Ứng dụng Streamlit dễ sử dụng

## Mô Hình
- **Kiến trúc**: ResNet18 với hai nhánh (phân loại + định vị)
- **Framework**: PyTorch
- **Models**: ResNet, VGG, AlexNet

## Cài Đặt

1. Clone repository:
```bash
git clone <repo-url>
```

2. Cài đặt dependencies:
```bash
pip install -r requirements.txt
```

3. Chạy ứng dụng:
```bash
streamlit run app.py
```

## Cấu Trúc Thư Mục
```
├── app.py                    # Ứng dụng Streamlit chính
├── dashboard.py              # Dashboard phụ
├── train_classifier.py      # Huấn luyện mô hình phân loại
├── train_localizer.py       # Huấn luyện mô hình định vị
├── Data/                     # Dữ liệu huấn luyện
├── Weights/                  # Mô hình đã huấn luyện
└── *.ipynb                   # Jupyter notebooks thử nghiệm
```

## Sử Dụng
1. Mở ứng dụng web
2. Upload ảnh chứa vật dụng nhà bếp
3. Xem kết quả phân loại và định vị

