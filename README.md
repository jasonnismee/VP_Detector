# Pneumonia Detection using ResNet18 & Transfer Learning
Dự án sử dụng Deep Learning (Mô hình ResNet18) để phân loại ảnh X-quang phổi thành 2 lớp: **NORMAL** (Bình thường) và **PNEUMONIA** (Viêm phổi).

Dự án không chỉ tập trung vào độ chính xác mà còn áp dụng kỹ thuật **Explainable AI (Grad-CAM)** để đảm bảo mô hình thực sự "nhìn" vào vùng phổi bệnh chứ không học vẹt.

## 📊 Kết quả (Performance)

| Giai đoạn | Phương pháp | Val Accuracy | Nhận xét |
| :--- | :--- | :--- | :--- |
| **Giai đoạn 1** | **Feature Extraction** (Frozen Backbone) | **89.74%** | **Model tốt nhất**. Ổn định, tổng quát hóa tốt. |
| **Giai đoạn 2** | Fine-tuning (Unfreeze All) | 89.10% | Có dấu hiệu Overfitting do dataset nhỏ (~5k ảnh). |

> **Kết luận:** Đối với bộ dữ liệu này, việc giữ nguyên kiến thức của ResNet18 (ImageNet) và chỉ huấn luyện lớp phân loại cuối cùng mang lại hiệu quả cao nhất.

## 🛠️ Cài đặt (Installation)

1. **Clone repository:**
   ```bash
   git clone [https://github.com/jasonnismee/VP_Detector.git](https://github.com/jasonnismee/VP_Detector.git)
   ```

2. **Tạo môi trường ảo:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # Trên Windows: venv\Scripts\activate
   ```

3. **Cài đặt thư viện:**
   ```bash
   pip install -r requirements.txt
   ```

