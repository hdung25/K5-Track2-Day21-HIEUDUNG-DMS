# Báo cáo Day 21 · nhóm g03

## 1. Cách gán

* **State:** đo khe mắt và miệng theo từng frame bằng pixel (khe mắt mở 22 px, half 13–14 px, nhắm = vạch mi 6 px),
  đo vị trí khuôn mặt để tìm đoạn cúi đầu hoặc quay đầu, đo vùng điện thoại và độ nét (Laplacian) để tìm đoạn mờ. Mỗi biên
  đều được kiểm bằng ảnh phóng to trước khi đặt keyframe trên track `face_state`.
* **Landmark ảnh tổng hợp:** đặt điểm theo đường nét (lông mày: tâm nét; mắt: mi trên/dưới ở ¼ ½ ¾; môi ngoài 1/6…5/6).
  Phương pháp được hiệu chỉnh trên frame chính diện: sai khác ≤ 2,5 px.
* **Landmark ảnh thật (LaPa):** gán tay trên ảnh phóng to có lưới 10–20 px, chỉ một mặt theo tâm trong
  `README_day21-g03.md`. Không tra nhãn gốc LaPa.

## 2. Ca khó và cách xử lý

| Clip | Frame | Tình huống | Nhãn |
|---|---|---|---|
| c1 | 18–33 | nhắm **16** frame | `eyes_closed_event` true 18, false 34 |
| c1 | 71–85 | nhắm **15** frame (= 0,5 s, chưa đủ > 0,5 s) | state `closed`, event false |
| c1 | 126–154 | ngáp **29** frame | `mouth=yawn`, `yawn_event` false (< 30) |
| c1 | 188–193 | chỉ mắt trái (theo ảnh) nhắm | `eye=unknown` + `asymmetric` + `can_review` |
| c1 | 285–311 | miệng mở/khép dao động | `mouth=talk` |
| c1 | 466–479 | nhắm tới frame cuối (14 frame) | event true + `partial_event` → `pending` |
| c2 | 10–29 | điện thoại trong khung nhưng mắt nhìn đường | `gaze=road`, `phone_event` false |
| c2 | 53–63 | tài xế rời khung, chỉ còn tựa đầu | track `outside` (không kéo nhãn qua) |
| c2 | 99–128 | cúi đầu nhìn điện thoại, **30** frame | `head=down`, `gaze=phone`, `phone_event` true |
| c2 | 206–230 | cúi nhìn đùi, không có điện thoại | `head=down`, `gaze=other` (không phải phone) |
| c2 | 253–280 / 305–321 | quay trái / quay phải | `left`+`mirror` / `right`+`side` |
| c3 | 21–29 | ảnh mờ nhưng vẫn thấy mắt mở | giữ giá trị quan sát + `blur` + `can_review` |
| c3 | 55–84 | ngáp **30** frame | `yawn_event` true 55, false 85 |
| c3 | 125–139 | nhắm 15 frame | event false |
| c3 | 174–192 / 228–254 | tay che mắt trái / kính râm | `eye=occluded` + `occlusion`, `eyes_closed_event` unknown |
| c3 | 296–329, 360–394 | khẩu trang | `mouth=occluded`, `yawn_event` unknown |
| c3 | 472–479 | nhắm tới cuối clip | event true + `partial_event` → `pending` |

Landmark: mắt nhắm thì mi trên và mi dưới trùng nhau (c1 f28, f81 hai mắt; f191 chỉ mắt trái). Mắt sau tay là `occluded`
+ `hand`. Mắt sau kính râm tổng hợp (tròng đen đặc) là `outside` + `sunglasses`. Môi dưới khẩu trang là `outside` +
`mask`; chóp mũi p12–13 là `occluded` + `mask`. Ở ảnh thật c2r, mắt và lông mày sau kính râm vẫn thấy mờ khi tăng tương
phản, nên để `occluded` + `sunglasses` với vị trí ước lượng.

## 3. Số liệu trước/sau

| | before | after |
|---|---:|---:|
| Flag (blocker / error / review) | 0 / 0 / 8 | 0 / 0 / 7 |
| Lỗi đã xác nhận: frame state (n = 1429 frame visible) | 0 | 0 |
| Lỗi đã xác nhận: điểm landmark (n = 600) | 10 (1,7 %) | 0 |
| Lỗi đã xác nhận: event (n = 5) | 0 | 0 |
| Quyết định `qc` | Release | Release |

`compare` before→after: event TP=3, FP=0, FN=0; state frame error 0; landmark 10 điểm khác nhau (chính là 10 điểm đã sửa).

## 4. Đồng thuận và phân xử (c1, bản `-r2` gán độc lập)

`qc/agreement.json` (`compare --intersect`, 480 frame và 3 ảnh tổng hợp của c1):

* `eye_left`, `eye_right`, `eye`, `mouth`, `head`, `gaze`: agreement 1,0 (kappa 1,0).
* Event: TP = 1, FP = 0, FN = 0. Cả hai cùng có eyes_closed 18–33 và pending 466–479.
* Landmark: 0 lỗi trên 150 điểm, NME 0,003.
* State: frame error 1,25 %, tức 6/480 frame.

Bất đồng duy nhất là frame 188–193 (nháy một mắt): A gán `eyes_closed_event=false`, D gán `unknown`. Phân xử giữ
**false**: cả hai mắt đều quan sát được và một mắt mở rõ, nên chắc chắn không phải "nhắm mắt". Theo guideline 4.2,
`unknown` chỉ dùng khi không quan sát được bằng chứng (tay, kính râm, khẩu trang). Reference sau phân xử = `work/after`.

## 5. Review và sửa

`qc/review_log.csv` ghi 8 flag:

* 7 flag là `false_positive`: 2 event `partial` chạm biên cuối, và 5 cụm `VISIBILITY_MIN` có điểm ước lượng có căn cứ.
* 1 flag là `fixed`: `VISIBILITY_MIN` cụm `songmui` ở c3 f319. Khi xem lại, p10 (đỉnh sống mũi) đã bị đặt `occluded`
  chỉ vì sợi gọng kính trong đi qua. Kính trong không che giải phẫu, đỉnh mũi vẫn thấy ở y = 234. Đã sửa p10 → `visible`
  trên CVAT ở cả 3 ảnh c3 (cùng một loại lỗi) rồi export lại vào `exports/after`.
* Ảnh thật c1r: đối chiếu với một bản gán tham khảo có AI hỗ trợ (không nộp) và xem chồng trên ảnh. Chóp mũi p12–13 của
  bản đầu nằm lệch ra nền, viền môi trên p31–35 nằm trên da, nên đã sửa 7 điểm này trên CVAT. Các điểm còn lại giữ nguyên
  vì khớp ảnh bằng hoặc tốt hơn.

## 6. Hạn chế

* **Hướng nhìn khi quay đầu:** quay trái → `mirror` theo quy ước clip demo (frame 115). Quay phải → `side` là suy luận,
  không có ví dụ mẫu. Cúi nhìn đùi được gán `other` chứ không phải `cluster`, theo guideline 4.1.
* **Ảnh thật LaPa** được gán tay, sai số ước lượng khoảng 5–10 px. Mắt xa ở c1r (mặt nghiêng) và mắt/lông mày sau kính
  râm ở c2r là chỗ kém chắc nhất.
* **p10 dưới cầu kính râm** (c3 f233) nằm sát mép trên thanh cầu. Nhóm chọn `visible` vì pixel y = 234 vẫn là da mũi.
* **Đồng thuận** chỉ đo trên c1 và 3 ảnh tổng hợp, chưa đo trên c2/c3 và ảnh thật.
* CVAT 2.82 mới hơn bản đã kiểm (2.75). Preflight và export vẫn PASS.
* `pytest`: 83 pass, 1 fail (`test_report_html_escapes`, lỗi giải mã Unicode khi đọc file trên Windows), không liên quan
  đến dữ liệu.
* Clip tổng hợp 16 s không đại diện cho NIR hay mặt thật. Checker chỉ báo flag, không đo accuracy.
