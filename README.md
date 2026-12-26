# Template Slide LaTeX — Bài giảng Logic II

Template Beamer tiếng Việt (biên dịch bằng **XeLaTeX**) kế thừa giao diện từ mẫu `main.tex` gốc, tổ chức dạng mô-đun theo 4 phần của `references/logic2.pdf` (từ **Review** đến **First-order Logic**).

## Cấu trúc thư mục

```text
Presentation/
├── main.tex                         # File gốc duy nhất để biên dịch
├── config/
│   ├── packages.tex                 # Thư viện, font tiếng Việt (XeLaTeX), toán học, TikZ
│   ├── theme.tex                    # Bảng màu (ink, accent, accent2, light, mist) & style Beamer
│   ├── macros.tex                   # Macro hỗ trợ (\sectionslide, \infrule, ký hiệu logic)
│   └── metadata.tex                 # Tiêu đề, tác giả, môn học, ngày, footline
├── sections/
│   ├── 00_frontmatter.tex           # Slide bìa & Slide mục lục
│   ├── 01_review.tex                # Phần 1: Review (logic2.pdf, tr. 3–20)
│   ├── 02_prop_modus_ponens.tex     # Phần 2: Propositional Modus Ponens (tr. 21–32)
│   ├── 03_prop_resolution.tex       # Phần 3: Propositional Resolution (tr. 33–56)
│   ├── 04_first_order_logic.tex     # Phần 4: First-order Logic (tr. 57–86)
│   └── 99_closing.tex               # Slide kết thúc
├── components/
│   └── layout_examples.tex          # Mẫu bố cục (2 cột, 3 cột, bảng, TikZ) để copy-paste
├── figures/                         # Ảnh (.png/.pdf) hoặc sơ đồ TikZ tách riêng
└── references/
    └── logic2.pdf                   # Tài liệu tham khảo gốc
```

## Hướng dẫn biên dịch (XeLaTeX)

- **Trên Overleaf**: Vào **Menu → Compiler → XeLaTeX**, chọn `main.tex` làm Main document và nhấn **Recompile**.
- **Trên máy cá nhân (CLI)**:
  ```bash
  xelatex main.tex
  xelatex main.tex
  ```
  (Chạy 2 lần để cập nhật đúng tổng số trang và tọa độ TikZ `remember picture,overlay`.)
- **Trên VS Code (LaTeX Workshop)**: Dòng `% !TEX program = xelatex` ở đầu `main.tex` sẽ tự động kích hoạt XeLaTeX.
- **Tự động trên GitHub Actions**: Mỗi khi `push` có thay đổi ở `main.tex`, `config/`, `sections/`, hoặc `figures/`, workflow `.github/workflows/build-pdf.yml` sẽ tự biên dịch bằng XeLaTeX và đính kèm file `main.pdf` trong mục **Actions → Artifacts** (`logic2-slides-pdf`).

## Quy ước cho người phụ trách

1. **Thông tin chung**: Chỉ chỉnh sửa trong `config/metadata.tex` (slide bìa, footline và slide kết sẽ tự cập nhật).
2. **Soạn nội dung**: Mỗi người chỉ chỉnh sửa file tương ứng trong `sections/` (`01_review.tex` đến `04_first_order_logic.tex`). Khi cần biên dịch nhanh phần mình đang làm, có thể comment tạm các dòng `\input{sections/...}` khác trong `main.tex`.
3. **Hình ảnh & sơ đồ**: Đặt ảnh vào `figures/` và chèn bằng `\includegraphics[width=...]{ten_anh.png}` (đã khai báo sẵn `\graphicspath{{figures/}}`).
4. **Mẫu bố cục**: Copy các khung sẵn có từ `components/layout_examples.tex`.

## Các macro có sẵn (`config/macros.tex`)

| Lệnh | Công dụng |
| :--- | :--- |
| `\sectionslide{Phần X}{Tên phần}` | Tạo slide ngăn cách phần (nền đậm `ink`) |
| `\infrule{tiền đề}{kết luận}` | Viết luật suy diễn dạng phân số ngang (dùng trong `$ ... $` hoặc `\[ ... \]`) |
| `\KB` | Ký hiệu cơ sở tri thức $\mathrm{KB}$ |
| `\Models{f}` | Tập mô hình $\mathcal{M}(f)$ |
| `\entails`, `\derives`, `\nderives` | Các ký hiệu $\models$, $\vdash$, $\nvdash$ |

## Các kiểu hộp nội dung (Block)

- `\begin{block}{Tiêu đề} ... \end{block}` — Hộp tiêu chuẩn (tiêu đề màu `accent`).
- `\begin{exampleblock}{Tiêu đề} ... \end{exampleblock}` — Hộp ví dụ / tóm tắt (tiêu đề màu `ink`).
- `\begin{alertblock}{Tiêu đề} ... \end{alertblock}` — Hộp nhấn mạnh / cảnh báo (tiêu đề màu `accent2`).
