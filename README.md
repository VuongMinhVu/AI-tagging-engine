📘 AI Image Tagging – Colab Notebook

(Thay [https://colab.research.google.com/drive/1TGOmu5Gt0qkQS2MKkBhey6J2RwCjQFDo#scrollTo=Frc-cTf-0Wul] bằng link Colab của bạn.)

📑 Mục lục

Giới thiệu

Yêu cầu

Mở Notebook trên Google Colab


Thiết lập Runtime GPU T4

Hướng dẫn chạy từng Cell

Upload ảnh vào Colab

Dung lượng mô hình

Xóa cache mô hình khi đầy dung lượng

Giấy phép

📘 Giới thiệu

Notebook này dùng để:

Phân tích hình ảnh bằng mô hình AI (BLIP2 / HuggingFace)

Gán nhãn (tags)

Nhận dạng đối tượng, bối cảnh, hành động

Phục vụ chức năng tìm kiếm ảnh thông minh

Notebook chạy 100% trên Google Colab, không cần cài đặt gì trên máy.

🧩 Yêu cầu

Tài khoản Google

Google Colab

Kết nối Internet ổn định

🔗 Mở Notebook trên Google Colab

Nhấn nút bên dưới để mở trực tiếp:

⚙️ Thiết lập Runtime GPU T4

Vào menu Runtime

Chọn Change runtime type

Chọn:

Hardware accelerator: GPU

GPU type: T4

Nhấn Save

(Hoặc chuyển T4 runtype trên google collab)

❗ GPU T4 giúp chạy mô hình nhanh hơn 5–10 lần so với CPU.

▶️ Hướng dẫn chạy từng Cell

Notebook gồm 6 cell chính:

Cell 1 – Cài thư viện

Cài HuggingFace, Transformers, Torch…


Cell 2 – Import

Import model, processor, utils.


Cell 3 – Tải mô hình

Tải BLIP2 hoặc mô hình bạn chọn.

Lần đầu có thể mất 1–5 phút tùy tốc độ mạng.


Cell 4 – Load ảnh

Chỉnh tên file ảnh:

image_path = "/content/your_image.jpg"


Cell 5 – Chạy mô hình

Xử lý hình ảnh → sinh mô tả, tag, nhãn.


Cell 6 – Hiển thị kết quả

In ra:

hành động

đối tượng

ngữ cảnh

tags dùng để tìm kiếm

💾 Dung lượng mô hình
Mô hình	Dung lượng tải về
blip2-flan-t5-base	~0.9 GB
blip2-flan-t5-xl	~2.3 GB
blip2-opt-2.7b	~15 GB

Colab thường giới hạn bộ nhớ, nên bạn nên ưu tiên model nhẹ.

🧹 Xóa cache mô hình khi đầy dung lượng

Colab thường hết dung lượng ổ cứng. Bạn có thể xóa cache bằng:

rm -rf ~/.cache/huggingface

©️ Giấy phép

MIT License – bạn có thể dùng cho mục đích cá nhân hoặc thương mại.