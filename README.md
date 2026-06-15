# Đánh giá mô hình InternVL trên các bộ dữ liệu đa phương thức

## Giới thiệu

Notebook này được xây dựng nhằm thực hiện quá trình **đánh giá (evaluation)** các mô hình **InternVL** trên nhiều bộ dữ liệu khác nhau như TextVQA, ScienceQA, CLEVR, POPE, RealWorldQA,...

Toàn bộ quy trình từ tải mô hình, tải dữ liệu, thực hiện suy luận đến tính toán kết quả đều được tự động hóa trong notebook.

---

## Chức năng

* Tải mô hình InternVL từ Hugging Face.
* Tải bộ dữ liệu cần đánh giá.
* Thực hiện suy luận trên toàn bộ tập dữ liệu.
* Tính toán các chỉ số đánh giá.
* Lưu kết quả dự đoán để phục vụ phân tích.

---

## Hướng dẫn sử dụng

1. Mở notebook.
2. Cài đặt các thư viện cần thiết (nếu chưa có).
3. Chạy lần lượt các cell trong notebook.
4. Chờ quá trình đánh giá hoàn thành và xem kết quả.

---

## Cấu hình mô hình và bộ dữ liệu

Notebook được thiết kế để có thể tái sử dụng cho nhiều mô hình và nhiều bộ dữ liệu khác nhau.

Chỉ cần thay đổi tên mô hình và tên bộ dữ liệu trong phần cấu hình, toàn bộ pipeline còn lại sẽ hoạt động mà **không cần chỉnh sửa thêm**.

Ví dụ:

```python
model_name = "OpenGVLab/InternVL3_5-8B"

dataset_name = "TextVQA"
```

có thể thay bằng:

```python
model_name = "OpenGVLab/InternVL2-4B"

dataset_name = "ScienceQA"
```

hoặc bất kỳ mô hình InternVL và bộ dữ liệu nào khác được hỗ trợ.

---

## Lưu ý

> **Đối với các mô hình hoặc bộ dữ liệu khác, chỉ cần thay đổi tên mô hình (`model_name`) và tên bộ dữ liệu (`dataset_name`) trong phần cấu hình. Không cần chỉnh sửa các phần còn lại của notebook.**

Điều này giúp notebook có thể dễ dàng sử dụng để đánh giá nhiều phiên bản InternVL khác nhau trên nhiều benchmark khác nhau.

---

## Kết quả đầu ra

Sau khi chạy hoàn tất, notebook sẽ sinh ra:

* Kết quả dự đoán của mô hình.
* Các chỉ số đánh giá tương ứng.
* File kết quả (nếu được cấu hình lưu).
* Dữ liệu phục vụ cho việc phân tích và so sánh hiệu năng giữa các mô hình.

---

## Mục đích

Notebook được xây dựng nhằm hỗ trợ việc:

* So sánh hiệu năng giữa các phiên bản InternVL.
* Đánh giá khả năng suy luận đa phương thức trên nhiều benchmark.
* Phân tích ưu điểm và hạn chế của từng mô hình.
* Hỗ trợ nghiên cứu và thực nghiệm trong lĩnh vực Multimodal Large Language Models (MLLMs).
