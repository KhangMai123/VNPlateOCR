# VNPlateOCR

Ứng dụng nhận dạng biển số xe Việt Nam trên Windows. Hệ thống dùng YOLOv9s để tìm vùng biển số trong ảnh hoặc video, sau đó dùng OCR để đọc ký tự và xuất kết quả có chú thích. Dự án còn có bản mẫu trạm kiểm soát nhận kết quả quét từ Android qua mạng LAN.

**Đồ án Nhập môn Trí tuệ nhân tạo · Nhóm 05 · Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM**

[Xem video demo (1 phút 37 giây)](NhanDienBienSo_Demo.mp4) · [Tải bản Windows và Android](https://github.com/KhangMai123/VNPlateOCR/releases/tag/portfolio-demo) · [Đọc báo cáo kỹ thuật](Group5_VietnameseLicensPlatesDetection_Public.pdf)

![Ứng dụng Windows hiển thị vùng phát hiện, chuỗi OCR và ảnh cắt của biển số trong một ảnh bãi xe](docs/demo-preview.jpg)

## Hệ thống hoạt động thế nào

1. **Phát hiện vùng biển số.** YOLOv9s trả về các khung giới hạn. Tùy cấu hình, ứng dụng thử xoay ảnh, điều chỉnh gamma hoặc chia ảnh thành vùng nhỏ để tìm thêm biển số.
2. **Đọc và chuẩn hóa ký tự.** Ứng dụng cắt từng vùng, đọc bằng FastALPR hoặc `fast-plate-ocr`, rồi dùng quy tắc định dạng biển Việt Nam để xếp hạng các chuỗi OCR. Biển xe máy hai dòng có thêm bước đọc từng dòng và ghép ứng viên.
3. **Ổn định kết quả trong video.** Ứng dụng ghép các vùng qua nhiều khung hình bằng IoU, làm mượt tọa độ và chọn chuỗi OCR theo phiếu có trọng số. FFmpeg xuất video có chú thích và ghép lại âm thanh nếu video nguồn có âm thanh.
4. **Demo trạm kiểm soát.** Android gửi chuỗi đã quét qua `POST /scan`. Trạm PC chuẩn hóa chuỗi, đối chiếu danh sách cho phép, rồi trả quyết định cho qua hoặc từ chối và hiển thị lịch sử quét.

## Kết quả huấn luyện

Số liệu phát hiện biển số ở checkpoint có mAP50–95 cao nhất của mỗi lượt huấn luyện. Hai notebook ghi nhận 9.463 ảnh validation hợp lệ.

| Lượt huấn luyện | Precision | Recall | mAP50 | mAP50–95 |
| --- | ---: | ---: | ---: | ---: |
| [Từ đầu, 25 epoch](Group5_Notebook01_FirstTraining.ipynb) | 0,99332 | 0,99271 | 0,99439 | 0,76497 |
| [Huấn luyện tiếp từ checkpoint, 25 epoch](Group5_Notebook02_ContinuationTraining.ipynb) | 0,99448 | 0,99373 | 0,99450 | 0,77006 |

Các chỉ số trên đo chất lượng vùng phát hiện. Phần đọc đúng toàn bộ chuỗi biển số được minh họa trong demo và chưa có số liệu đánh giá định lượng trong hai notebook.

## Chạy trên Windows

Tải `HCMUS_VNPlateOCR_FINAL.exe` trong [GitHub Releases](https://github.com/KhangMai123/VNPlateOCR/releases/tag/portfolio-demo), mở ứng dụng, chọn ảnh, thư mục ảnh hoặc video và bấm **RUN**.

Để chạy từ mã nguồn, mở PowerShell ở thư mục gốc và dùng Python có Tkinter.

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r AppPythonYOLO_OCR\requirements.txt
.\.venv\Scripts\python.exe AppPythonYOLO_OCR\app_python.py
```

Ứng dụng có thể tìm trọng số [`best.pt`](best.pt) ở thư mục gốc. Lần đầu chạy có thể cần Internet để tải mô hình OCR. Khi xử lý video, đặt `ffmpeg` và `ffprobe` trong `PATH` hoặc giải nén gói FFmpeg từ Releases vào `AppPythonYOLO_OCR/`. Ảnh, ảnh cắt biển, video đã chú thích và `results.csv` được lưu trong `AppPythonYOLO_OCR/outputs_hcmus_image_first_final/` khi có kết quả tương ứng.

Để thử trạm kiểm soát, chạy `py PlateGatePC\Group5_AppPYMoRongThucTe.py`. Cài `cuu.apk` từ Releases trên thiết bị Android, kết nối cùng mạng LAN với PC, rồi nhập URL `http://<IP-của-PC>:8765/scan` do trạm hiển thị. Danh sách biển được phép có thể sửa ngay trên giao diện trạm.

## Mã nguồn và tài liệu

| Tệp hoặc thư mục | Nội dung |
| --- | --- |
| [`AppPythonYOLO_OCR/`](AppPythonYOLO_OCR/) | Ứng dụng Tkinter, pipeline phát hiện và OCR, cấu hình phụ thuộc Python |
| [`PlateGatePC/`](PlateGatePC/) | Giao diện trạm, HTTP server nội bộ và danh sách cho phép |
| [Notebook 01](Group5_Notebook01_FirstTraining.ipynb) · [Notebook 02](Group5_Notebook02_ContinuationTraining.ipynb) | Chuẩn bị dữ liệu, huấn luyện trên Kaggle và kết quả validation |
| [Báo cáo](Group5_VietnameseLicensPlatesDetection_Public.pdf) · [Slide seminar](Group5_SlideSeminar.pptx) | Thiết kế, thực nghiệm và phần trình bày đồ án |
