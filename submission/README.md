# Day 21 Submission — Nhóm 07 (Gói dữ liệu `day21-g03`)

## 1. Phiên bản công cụ & Guideline

- **CVAT**: `CVAT Community 2.75.0`
- **Toolkit**: `dms_lab 1.1.0` (Python `3.12.10`)
- **Guideline & Schema**: `guideline dms-lab-v1.1` (`config/taxonomy.v1.1.yaml`, `config/skeleton50.yaml`)
- **Gói dữ liệu nhóm**: `day21-g03` (`g03-c1`, `g03-c2`, `g03-c3` và 3 ảnh thật LaPa `g03-c1r`, `g03-c2r`, `g03-c3r`; `driver_id = drv-g03`)

## 2. Các lệnh tái lập kết quả (Reproducibility)

Chạy từ thư mục gốc của repo (có thể tái lập trực tiếp từ `submission/manifest` và `submission/exports` mà không cần dữ liệu media cục bộ):

```powershell
# 1. Kiểm tra dữ liệu nguồn và môi trường (trên máy làm lab có gói đề giải nén ở data/)
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat off

# 2. Tạo task trên CVAT cục bộ của từng thành viên
# Thành viên A: python -m dms_lab create-tasks --clips c1 --apply
# Thành viên B: python -m dms_lab create-tasks --clips c2 --apply
# Thành viên C: python -m dms_lab create-tasks --clips c3 --apply
# Thành viên D: python -m dms_lab create-tasks --clips c1 --replica 2 --apply

# 3. Chuẩn hóa và kiểm tra lượt 1 (Before) từ 6 ZIP của A, B, C
python -m dms_lab normalize --input submission/exports/before --manifest submission/manifest --out work/before
python -m dms_lab check --input work/before --out reports/before

# 4. Chuẩn hóa và kiểm tra lượt 2 (After) sau khi review và sửa lỗi trên CVAT
python -m dms_lab normalize --input submission/exports/after --manifest submission/manifest --out work/after
python -m dms_lab check --input work/after --out reports/after

# 5. Chuẩn hóa bản gán độc lập (c1-r2) và đo đồng thuận trên phần giao (Overlap)
python -m dms_lab normalize --input submission/exports/overlap --manifest submission/manifest --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json

# 6. Sinh mẫu phiếu QC và tính quyết định Release / Hold / Rework trước & sau sửa lỗi
python -m dms_lab qc --form-template qc/qc_form.csv --manifest submission/manifest
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
```

## 3. Phân vai và Bảng đóng góp (5 thành viên)

| Thành viên | Vai trò chính | Đóng góp |
|---|---|---|
| **Vũ Gia Khang** | Annotator A (`c1`) & Reviewer hỗ trợ | Tạo task và gán nhãn video `g03-c1` (fatigue, 480 frames) + 4 ảnh landmark của `c1` (3 ảnh tổng hợp + 1 ảnh thật LaPa `g03-c1r`); xoá bản skeleton trùng (`DUPLICATE_POINT_ID`) trên CVAT ở lượt `after`; tham gia đối chiếu phân xử `c1`. |
| **Phan Đình Giáp** | Annotator B (`c2`) & Report hỗ trợ | Tạo task và gán nhãn video `g03-c2` (distraction, `simulated_gray`, 480 frames) + 4 ảnh landmark của `c2` (3 ảnh tổng hợp + 1 ảnh thật LaPa `g03-c2r`); rà soát và sửa biên sớm `gaze=phone` ở frames `0..9` trên CVAT cho lượt `after`; tổng hợp ca khó `c2`. |
| **Nguyễn Phương Nga** | Annotator C (`c3`) & Report trưởng | Tạo task và gán nhãn video `g03-c3` (occlusion, 480 frames) + 4 ảnh landmark của `c3` (3 ảnh tổng hợp + 1 ảnh thật LaPa `g03-c3r`); bổ sung cờ `partial_event` ở `472..479` và gom group box `face` + 7 cụm skeleton trên CVAT cho lượt `after`; biên soạn `submission/report.md`. |
| **Kiều Xuân Bắc** | Annotator độc lập (`c1-r2`) & Adjudicator | Gán độc lập bản overlap `g03-c1` (`--replica 2`: 1 video + 3 ảnh tổng hợp, không xem bài của A); xuất `exports/overlap/`; cùng Reviewer phân xử các điểm bất đồng giữa hai bản gán `c1` trong `qc/agreement.json`. |
| **Khưu Minh Phú** | Data Engineer / QC Lead & Reviewer trưởng | Thiết lập pipeline kiểm tra, thu thập và làm sạch thông tin cá nhân trong 14 file ZIP (`before`, `after`, `overlap`); chạy `normalize`, `check`, `compare`, `qc`; kiểm chứng bằng chứng trên video/ảnh để ghi `qc/review_log.csv`, điền `qc/qc_form.csv`, đóng gói `submission/` và gắn tag nộp bài. |
