# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- Tôi dùng weight `yolo26n.pt`.
- Bộ test có 30 ảnh và 97 box (84 `car`, 6 `truck`, 7 `pedestrian`).
- Ở vòng 0, tôi dùng seed 42 để chọn ngẫu nhiên 20 ảnh từ các đoạn ghi. Trong cùng một đoạn, tôi tránh lấy hai ảnh cách nhau dưới 3 giây để bớt trùng cảnh.
- Tôi gán nhãn theo guideline và không thêm quy ước riêng.

## 2. Kết quả từng phase

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.699 | 0.796 | 0.804 | 0.800 | 0.879 | 0.363 | 0.855 |
| round0 | 20 | 0.827 | 0.885 | 0.876 | 0.881 | 0.913 | 0.710 | 0.859 |
| round1 | 35 | 0.793 | 0.876 | 0.876 | 0.876 | 0.942 | 0.551 | 0.886 |
| round2 | 50 | 0.829 | 0.875 | 0.866 | 0.870 | 0.929 | 0.690 | 0.868 |

## 3. Từng vòng active learning

| Vòng | Đã duyệt / đã chọn | Box giữ / chỉnh / đổi lớp / thêm / xóa | Ảnh model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 64 / 3 / 1 / 11 / 3 | `d19_085.jpg` (0,9347). Nhiều xe ở xa trông rất nhỏ nên có thể khó nhận ra. |
| round2 | 15 / 15 | 41 / 3 / 0 / 3 / 0 | `d19_012.jpg` (0,8204). Xe đỗ sát nhau dưới bóng cây nên model có thể khó tách từng chiếc. |

## 4. Phân tích

- So với baseline COCO, mAP50 của vòng 2 tăng từ 0,699 lên 0,829. `Truck` tăng nhiều nhất (+0,327 AP50), với số lần nhận nhầm giảm từ 11 xuống 2. `Car` tăng 0,050. `Pedestrian` tăng ít nhất (+0,013) và đã có AP50 khá cao ở baseline (0,855).
- Từ vòng 1 sang vòng 2, AP50 của `truck` tăng từ 0,551 lên 0,690, còn `car` và `pedestrian` giảm nhẹ.
- Ở `d19_035.jpg`, model bỏ sót một chiếc `car` ở ngưỡng tin cậy 0,25. Xe ở xa, box chỉ 20 × 16 px nên có thể khó nhận ra.
- Ở `d19_168.jpg`, model đoán `car` thành `truck` với độ tin cậy 0,3355. Xe nằm trong vùng tối và sát xe khác, có thể khiến model nhầm.
- Tôi chọn ảnh vòng 0 ngẫu nhiên theo đoạn ghi. Sang vòng 1 và 2, model ưu tiên những ảnh mà nó dự đoán chưa chắc chắn.

## 5. Giới hạn

- Bộ test chỉ có 30 ảnh từ ba đoạn ghi. Với 6 box `truck` và 7 box `pedestrian`, vài dự đoán khác đi cũng có thể làm điểm dao động khá nhiều.
- Tôi dừng ở vòng 2 vì đã hoàn thành hai vòng bắt buộc. Nếu có thêm hai giờ, tôi sẽ rà 15 ảnh vòng 3, chú ý xe ở xa và các trường hợp dễ nhầm `car` với `truck`, rồi train lại với cùng cấu hình.
