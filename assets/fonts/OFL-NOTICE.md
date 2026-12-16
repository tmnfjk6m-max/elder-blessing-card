# 字型授權說明（Fonts / SIL Open Font License 1.1）

本專案 `assets/fonts/*.woff2` 皆為開源字型之子集（只嵌入本工具詞庫與介面實際用到的字元），供離線瀏覽使用。各字型原作者與授權如下（全部採用 **SIL Open Font License 1.1**）：

| 檔案 | 字型 | 來源 / 作者 | 授權 |
|---|---|---|---|
| PingAnKaiHant.woff2 / PingAnKaiHans.woff2 | 霞鶩文楷 TC / 霞鶩文楷（LXGW WenKai） | LXGW (lxgw) | SIL OFL 1.1 |
| PingAnSongHant.woff2 / PingAnSongHans.woff2 | Noto Serif CJK TC / SC | Adobe & Google (Noto Project) | SIL OFL 1.1 |
| PingAnHeiHant.woff2 / PingAnHeiHans.woff2 | Noto Sans CJK TC / SC | Adobe & Google (Noto Project) | SIL OFL 1.1 |
| PingAnRoundHant.woff2 | jf open 粉圓 2.1 | justfont（jf open huninn） | SIL OFL 1.1 |
| PingAnRoundHans.woff2 | ZCOOL KuaiLe（站酷快乐体） | ZCOOL | SIL OFL 1.1 |
| PingAnBrushHans.woff2 | Ma Shan Zheng（马善政毛笔楷书） | Ma Shan Zheng | SIL OFL 1.1 |
| PingAnHandHant.woff2 | Iansui（芫荽） | But Ko 等 | SIL OFL 1.1 |
| PingAnLatinKai.woff2 | Cormorant Garamond Bold | Christian Thalmann | SIL OFL 1.1 |
| PingAnLatinSong.woff2 | Playfair Display Bold | Claus Eggers Sørensen | SIL OFL 1.1 |
| PingAnLatinHei.woff2 | Inter Bold | Rasmus Andersson | SIL OFL 1.1 |
| PingAnLatinRound.woff2 | Fredoka SemiBold | Milena Brandão & Hafontia | SIL OFL 1.1 |
| PingAnLatinBrush.woff2 | Great Vibes | TypeSETit | SIL OFL 1.1 |
| PingAnLatinHand.woff2 | Caveat Bold | Impallari Type | SIL OFL 1.1 |

備註：

- 子集化使用 `fontTools/pyftsubset`，僅供本網站內嵌渲染文字使用；字型本身仍受原 OFL 1.1 條款保護。
- 若要用於其他專案，請至各字型原始倉庫下載完整字型並遵循其 OFL 條款（保留作者版權聲明、不得單獨販售字型本體）。
- 中文「行楷毛筆」在繁體模式優先使用系統的 Xingkai（行楷）；若裝置未安裝，會自動退回已內嵌的霞鶩文楷。