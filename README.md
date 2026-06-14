# 國立臺灣大學論文模板（空白版）

這是一份內容已清空、可直接填寫的台大論文 LaTeX 模板。已修正原模板右上角校徽浮水印會出現黑框的問題。

## 編譯方式

必須使用 **XeLaTeX**（因為含中文字型）：

```
latexmk -xelatex main.tex
```

VS Code 使用者：用 LaTeX Workshop 並選擇 XeLaTeX recipe（不要用預設的 pdfLaTeX，否則中文字型會壞掉）。

`latexmk` 會自動偵測 `\cite` 並執行 BibTeX。若手動編譯，順序為：
`xelatex main → bibtex main → xelatex main → xelatex main`。

## 檔案結構

| 檔案 / 資料夾 | 說明 |
|---|---|
| `main.tex` | 主檔，控制整體結構與各章的 `\input` |
| `ntusetup.tex` | **個人資訊**（題目、姓名、學號、指導教授）與套件、數學巨集設定 |
| `ntuthesis.cls` | 模板類別檔（一般不需修改） |
| `ntu_acceptance_certificate.tex` | 口試委員會審定書（**獨立編譯**成 PDF 後被 main.tex 引入） |
| `references.bib` | 參考文獻資料庫（BibTeX）；內文用 `\cite{key}` 引用 |
| `front/abstract.tex` | 中英文摘要 |
| `front/acknowledgement.tex` | 致謝 |
| `contents/chapter01.tex` | 第一章內容（要多章就複製此檔，並在 `main.tex` 取消對應 `\input` 的註解） |
| `back/appendixA.tex` | 附錄 A（要多個附錄就複製成 appendixB.tex 等） |
| `figures/` | 校徽圖（`seal.pdf` 原圖、`seal_light.png` 已淡化的浮水印圖） |
| `fonts/` | 中英文字型 |

## 開始撰寫

1. 打開 `ntusetup.tex`，填入你的題目、姓名、學號、指導教授等資訊。
2. 在 `front/` 與 `contents/` 下填入摘要、致謝與各章內容。
3. 把參考文獻條目加進 `references.bib`，在內文用 `\cite{key}` 引用。

## 設定選項（在 `main.tex` 的 `\documentclass[...]`）

- `degree = master | doctor`：碩士 / 博士
- `language = chinese | english`：論文主要語言
- `watermark = true | false`：右上角校徽浮水印開關
- `doi = true | false`：頁尾 DOI 顯示

## 口試審定書

審定書由 `ntu_acceptance_certificate.tex` **單獨編譯**成 `ntu_acceptance_certificate.pdf`，
再由 `main.tex` 以 `\includepdf` 引入：

```
latexmk -xelatex ntu_acceptance_certificate.tex   # 改完審定書內容後要重新編譯這個
```

改題目、姓名、學號、日期請編輯 `ntu_acceptance_certificate.tex`。
若想改用模板內建自動生成的版本，可在 `main.tex` 把 `\includepdf` 那行註解掉、
改用 `\makeverification`。

## 參考文獻（BibTeX）

書目條目寫在 `references.bib`，內文用 `\cite{key}` 引用。樣式在 `main.tex` 設定：

```latex
\bibliographystyle{plainnat}   % natbib 數字式；可改 unsrtnat、abbrvnat 等
\bibliography{references}
```

- 只有被 `\cite` 的條目會列出；若要列出 `.bib` 中全部條目，加 `\nocite{*}`。
- natbib 以 `[numbers]` 載入（在 `ntusetup.tex`），引用顯示為 `[1]`。
  若想改成 (作者, 年) 樣式，把該行改為 `\usepackage[authoryear]{natbib}`。

## 注意：`latexmk -C`

`latexmk -C` 會把所有「可重新生成」的檔案清掉，**包含 `ntu_acceptance_certificate.pdf`**
（因為有同名的 `.tex`）。清乾淨後請記得先重新編譯審定書，再編譯 `main.tex`：

```
latexmk -xelatex ntu_acceptance_certificate.tex
latexmk -xelatex main.tex
```

## 浮水印備註

校徽浮水印改用「預先淡化好的圖片」`figures/seal_light.png`（25% 濃度），
而非在編譯時用 PDF 透明度淡化——因為封面那頁的透明度會失效，導致濃淡不一或黑框。
若要調整濃淡，需重新製作 `seal_light.png`。
