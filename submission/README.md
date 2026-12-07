# Day 21 · DMS — bài nộp nhóm g03

Gói đề `day21-g03`, `driver_id = drv-g03`, 3 clip (c1, c2, c3) và 12 ảnh landmark (9 ảnh tổng hợp, 3 ảnh LaPa).

## Phiên bản

| Thành phần | Phiên bản |
|---|---|
| CVAT | 2.82.0 (CVAT Community chạy local; preflight cảnh báo bản đã kiểm là 2.75, các bước export/import đều PASS) |
| Toolkit | `dms_lab` 1.1.0 |
| Guideline | `dms-lab-v1.1` |
| Python / FFmpeg | 3.11.9 / 9.1 |

## Lệnh đã chạy (từ gốc repo, PowerShell, venv `.venv`)

```powershell
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on          # 29 checks, 0 FAIL, 1 WARN (phiên bản CVAT)
python -m dms_lab create-tasks --clips c1                               # dry-run, rồi --apply cho c1, c2, c3
python -m dms_lab create-tasks --clips c1 --apply
python -m dms_lab create-tasks --clips c2 --apply
python -m dms_lab create-tasks --clips c3 --apply

# lượt 1
python -m dms_lab export --out exports/before
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before        # 8 flag: 0 blocker, 0 error, 8 review

# review -> sửa trên CVAT -> lượt 2
python -m dms_lab export --out exports/after
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after          # 7 flag: 0 blocker, 0 error, 7 review
python -m dms_lab compare --ref work/after --pred work/before --out qc/before_vs_after.json

# QC
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv

# overlap: 2 zip -r2 của annotator độc lập
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab check --input work/overlap --out reports/overlap          # 0 error, 1 review (partial 466-479)
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
```

Zip export chỉ chứa `annotations.xml` (annotations-only). Trường `<owner>` là tài khoản CVAT local `day21_g03` với
email giả `example.invalid`, không có tên hay email thật.

## Đóng góp

| Thành viên | Vai trò | Đóng góp |
|---|---|---|
| A — Hà Huy Dũng (2A202603271) | Annotator A/B/C, reviewer, QC | Gán state/event 3 clip và 50 điểm cho 12 ảnh, xem flag, sửa p10 (gọng kính) trên CVAT, chạy normalize/check/compare/qc. |
| D — Triệu Hoàng Hiếu (2A202603294) | Annotator độc lập | Gán độc lập c1 và 3 ảnh tổng hợp của c1 (task `-r2`) để đo đồng thuận. |

Nhóm dùng coding agent để chạy pipeline và viết script đo pixel phía annotator (độ mở mắt và miệng theo từng frame,
trích đường nét cho ảnh tổng hợp). Script nằm ngoài repo, không sinh media hay gold. Mọi nhãn đều đã được chồng lên ảnh
và kiểm bằng mắt.
