# Báo cáo Gán nhãn DMS & Kiểm tra Chất lượng (Day 21) — Nhóm 07 (`day21-g03`)

## 1. Tổng quan lô dữ liệu & Phân tích các ca khó

Lô dữ liệu `day21-g03` gồm 3 video cabin tổng hợp (CFR 30 fps, 16 s, 480 frames/clip, `driver_id = drv-g03`) và 12 ảnh landmark (9 ảnh anchor tổng hợp + 3 ảnh khuôn mặt thật từ dataset LaPa). Các ca khó tiêu biểu nhóm đã xử lý theo Guideline `dms-lab-v1.1`:

- **Clip `g03-c1` (`synthetic_rgb`, kịch bản `fatigue`) & ảnh `g03-c1r`**:
  - *Video*: Phân biệt rõ đoạn nhắm mắt đủ ngưỡng sự kiện (`frames 18..33`, 16 frames = 0.533 s `> 0.5 s` → `eyes_closed_event=true`, đặt `false` tại frame `34`) với các nhịp chớp mắt sát ngưỡng (`frames 71..85`, đúng 15 frames = 0.500 s chưa vượt `0.5 s`, và `238..240` dài 3 frames → `eye=closed` nhưng `eyes_closed_event=false`). Tương tự, đoạn ngáp `frames 126..154` dài 29 frames (`0.967 s < 1.0 s`) được giữ `mouth=yawn` nhưng `yawn_event=false`. Hai frame lệch trạng thái hai mắt (`189`, `193`: mắt trái `closed`, mắt phải `open`) được gán `eye=unknown` + `review_reason=asymmetric` + `can_review=true`. Đoạn nhắm mắt cuối clip `frames 466..479` (14 frames bị cắt bởi biên frame `479`) được gán `eyes_closed_event=true` + `review_reason=partial_event` (trạng thái `pending`).
  - *Landmark*: 3 frame anchor (`f00028`, `f00081`, `f00191`) có mắt khép/hé mở (mi trên và mi dưới sát nhau vẫn giữ đủ 50 điểm, không xoá điểm). Ảnh thật `g03-c1r_lapa_8604096936_0.jpg` (mặt tâm gần `(740, 800)`) được gán đủ 50 điểm cùng group với box `face` (`g03-c1r-drv`).
- **Clip `g03-c2` (`simulated_gray`, kịch bản `distraction`) & ảnh `g03-c2r`**:
  - *Video*: Ghi nhận trung thực `modality=simulated_gray` (không suy diễn là camera hồng ngoại NIR). Các đoạn nhoè hình (`frames 53..63` và `114..119`) không đoán mò nhãn mà đặt `unknown` kèm `review_reason=blur`, `can_review=true`. Đặc biệt, các đoạn tài xế nhìn điện thoại trong clip đều ngắn hơn ngưỡng 1 giây (`frames 10..29` dài 20 frames, `78..89` dài 12 frames, `99..113` dài 15 frames, `120..125` dài 6 frames — đều `< 30 frames`) nên giữ `gaze=phone` nhưng `phone_event=false` xuyên suốt.
  - *Ca phát hiện nhờ đối chiếu CVAT*: Ở lượt `Before`, công cụ báo `EVENT_STATE_CONFLICT` tại `frames 0..29` vì người gán đặt sớm `gaze=phone` từ frame `0` (kéo thành 30 frames). Khi mở lại video trên CVAT, Reviewer phát hiện điện thoại chỉ thực sự xuất hiện từ **frame `10` đến `29`** (20 frames `< 30 frames`); nhờ vậy nhóm sửa đúng bản chất (`gaze=road` ở `0..9`, giữ `phone_event=false`) thay vì bật nhầm sự kiện dương tính giả!
  - *Landmark*: Ảnh thật `g03-c2r_lapa_11895262983_1.jpg` (tâm gần `(370, 442)`) có che khuất mạnh vùng mắt/lông mày: 28 điểm thấy rõ đặt `visible`, 22 điểm bị che nhưng còn ước lượng được cấu trúc mặt đặt `occluded` kèm `visibility_reason` (tránh đặt `outside` làm mất điểm vị trí so với nhãn gốc LaPa).
- **Clip `g03-c3` (`synthetic_rgb`, kịch bản `occlusion`) & ảnh `g03-c3r`**:
  - *Video*: Có đủ sự kiện ngáp chuẩn (`frames 55..84`, đúng 30 frames = 1.000 s → `yawn_event=true`, trả về `false` ở frame `85`), chớp mắt sát ngưỡng (`frames 125..139`, 15 frames `< 16 frames` → `eyes_closed_event=false`), các khoảng che khuất mắt (`174..192`, `228..254` → `eye=occluded`, `eyes_closed_event=unknown`) và che khuất miệng (`252..329`, `360..394` → `mouth=occluded`, không nối sự kiện băng qua đoạn `unknown`). Đoạn nhắm mắt chạm biên cuối clip `frames 472..479` (8 frames) được bổ sung `eyes_closed_event=true` + `review_reason=partial_event` (`pending`) ở lượt `After`.
  - *Landmark*: Cả 3 ảnh tổng hợp (`f00178`, `f00233`, `f00319` có che khuất mắt/môi với `VISIBILITY_MIN` hợp lệ) và ảnh thật biểu cảm mạnh `g03-c3r_lapa_6590115311_3.jpg` (tâm gần `(296, 393)`) đều được bổ sung đầy đủ box `face` và gom chung 1 group với 7 cụm skeleton ở lượt `After`.

---

## 2. Kết quả Kiểm tra Chất lượng Trước và Sau khi sửa (`Before` vs `After`)

Mẫu số được giữ **riêng biệt theo từng tầng** (không cộng gộp frame, điểm landmark và sự kiện):

| Tầng kiểm tra (Layer) | Mẫu số (`sample_n`) | Lỗi xác nhận lượt 1 (`Before`) | Tỉ lệ lỗi `Before` | Lỗi tồn đọng lượt 2 (`After`) | Tỉ lệ lỗi `After` |
|---|---:|---:|---:|---:|---:|
| `A_state_frames` (Frame trạng thái) | `1440` | `18` | `1.25%` | `0` | `0.00%` |
| `A_landmark_points` (Điểm mốc 50×12) | `600` | `98` | `16.33%` | `0` | `0.00%` |
| `B_events` (Sự kiện hành vi) | `4` | `1` | `25.00%` | `0` | `0.00%` |

- **Lượt 1 (`Before`)**: Tổng cộng **101 flags** (`0 blocker`, `100 error`, `1 review`), gồm:
  - `94` lỗi `DUPLICATE_POINT_ID` trên 3 ảnh anchor của `g03-c1` (vẽ trùng bản sao skeleton trong cùng group) → `status = fixed`.
  - `4` lỗi `BAD_GROUP` trên 4 ảnh của `g03-c3` / `g03-c3r` (quên gom group / thiếu box `face`) → `status = fixed`.
  - `2` lỗi `EVENT_STATE_CONFLICT`: `g03-c2` frames `0..29` (đặt sớm `gaze=phone` ở `0..9`, đã sửa về `gaze=road`) và `g03-c3` frames `472..479` (bổ sung sự kiện chạm biên `partial_event`) → `status = fixed` (tổng 18 frame bị ảnh hưởng và 1 sự kiện chạm biên bị sót).
  - `1` cờ `review` `EVENT_DURATION` ở `g03-c1` frames `466..479` (14 frames chạm biên cuối clip đã gán đúng `partial_event`, `status=pending`) → `status = false_positive`.
- **Lượt 2 (`After`)**: Giảm từ `100 error` xuống **`0 blocker, 0 error`**! Chỉ còn đúng **2 cờ `review` `EVENT_DURATION`** hợp lệ cho 2 đoạn sự kiện `pending` bị cắt ngang ở cuối clip (`g03-c1` `466..479` và `g03-c3` `472..479`). Toàn bộ 101 dòng bằng chứng được lưu trong `submission/qc/review_log.csv`.

---

## 3. Đo đồng thuận độc lập (`Overlap c1` vs `c1-r2`) & Phân xử

Đối chiếu độc lập giữa **Vũ Gia Khang** (`work/after`, `g03-c1`) và **Kiều Xuân Bắc** (`work/overlap`, `g03-c1-r2`) qua `compare --intersect` (`submission/qc/agreement.json`):

- **Sự kiện (`events`)**: **`TP = 1, FP = 0, FN = 0, Precision = 1.0, Recall = 1.0, F1 = 1.0`** (`tIoU = 1.0`, sai số biên `start_err = 0`, `end_err = 0` trên sự kiện `eyes_closed` `18..33`; đồng thời cả hai cùng bắt khớp đoạn `pending` cuối clip `466..479`).
- **Trạng thái theo frame (`states`, 480 frames)**: `frame_error_rate = 0.06875` (**tỉ lệ đồng thuận toàn phần đạt `93.125%`**, chỉ lệch `33/480` frames):
  - Đồng thuận tuyệt đối `100%` trên `eye_right` ($\kappa = 1.0$), `head` (`1.0`), `gaze` (`1.0`), `yawn_event` (`1.0`), `phone_event` (`1.0`), `eyes_closed_event` ($\kappa = 1.0$); `eye_left` đạt `99.17%` ($\kappa = 0.972$) và `eye` tổng hợp đạt `99.16%` ($\kappa = 0.971$).
  - Khác biệt chủ yếu nằm ở trường `mouth` (`agreement = 94.38%`, $\kappa = 0.707$, lệch 27 frames quanh đoạn `288..307` khi tài xế mấp máy môi nhẹ: một người gán `other_open`/`closed`, người kia gán `talk`, còn đoạn ngáp `yawn` `126..154` khớp tuyệt đối `29/29` frames) và 4 frame chuyển tiếp mí mắt `half ↔ closed`.
- **Điểm mốc (`landmarks`, 3 ảnh anchor tổng hợp = 150 điểm)**: `missing = 0`, `status_errors = 0` (`150/150 visible`), **`NME = 0.0148` (`1.48%` kích thước mặt)**; `111/150` điểm khớp chặt trong dung sai `±5 px` (`point_errors = 39`, chủ yếu lệch vài pixel dọc đường cong lông mày và viền môi).
- **Phân xử (Adjudication)**: Reviewer cùng hai người gán xem lại đoạn `288..307` trên `g03-c1` (cử động mở miệng ngắn ngắt quãng không tạo âm thoại rõ ràng nên chốt giữ `other_open` của bản chính `c1`) và giữ biên chuyển tiếp `half`/`asymmetric` ở frames `189, 193` có bật `can_review=true`.

---

## 4. Quyết định QC & Phân tích hạn chế

### Quyết định QC (`submission/qc/qc_summary.json`)
- **Lượt 1 (`Before`)**: **`Rework (batch)`** — do tỉ lệ lỗi xác nhận vượt ngưỡng `10%` ở hai tầng `A_landmark_points` (`98/600 = 16.33%`) và `B_events` (`1/4 = 25.00%`).
- **Lượt 2 (`After`)**: **`Release`** — sau khi sửa trực tiếp trên CVAT và tái kiểm từ `exports/after/`, tỉ lệ lỗi xác nhận ở cả 3 tầng đều bằng **`0.00%` (`≤ 5%`)**, không còn lỗi hệ thống hay lỗi nghiêm trọng treo, quyền dữ liệu (`clips.csv`) hợp lệ và đã hoàn tất phân xử đồng thuận. *(Lưu ý: Quyết định chỉ áp dụng cho lô mẫu kiểm tra trong bài lab, không phải chứng nhận sản phẩm thương mại hay tiêu chuẩn Euro NCAP).*

### Hạn chế của dữ liệu và quy trình kiểm tra
1. **Khoảng cách miền dữ liệu (Domain Gap)**: 3 video và 9 ảnh anchor là đồ hoạ hoạt hình tổng hợp (`synthetic_rgb`, `simulated_gray`), thiếu nhiễu cảm biến thực tế, loá phản xạ kính dưới đèn hồng ngoại (true NIR) và rung lắc khoang lái thật. 3 ảnh thật từ LaPa là ảnh đời thường ngoài xe (in-the-wild RGB), khác góc camera cabin và nhãn gốc LaPa không có trạng thái `visible`/`occluded` từng điểm.
2. **Giới hạn của bộ kiểm tra quy tắc (`check`)**: Rule checker chỉ kiểm tra tính nhất quán nội tại (cấu trúc group, trùng/thiếu ID, mâu thuẫn giữa state và event), **không đo độ chính xác thực tế (`accuracy: not_evaluated`)**. Như đã chứng minh ở ca `g03-c2` frames `0..9`, nếu người gán vừa kéo nhầm `gaze=phone` thành 30 frames vừa bật `phone_event=true` thì máy sẽ báo `0 flag` dù sai hoàn toàn so với hình ảnh thật — do đó bắt buộc phải kết hợp đối chiếu video bằng mắt và gán độc lập (`overlap`).
3. **Độ dài clip ngắn (16 giây)**: Mỗi clip chỉ dài 480 frames (16 s), dẫn tới các sự kiện bị cắt ngang ở biên (`pending` ở cuối `g03-c1` và `g03-c3`) và không đủ cửa sổ thời gian để tính chỉ số buồn ngủ chuẩn như PERCLOS 60 giây.
