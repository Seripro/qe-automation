---
marp: true
theme: default
size: 16:9
paginate: true
lang: ja
title: "SeeK-path：バンド図の経路を選ぶ"
description: "Hinuma et al., Computational Materials Science 128 (2017), 140–184 の論文紹介。"
style: |
  section {
    background: white;
    color: black;
    font-family: Arial, Helvetica, sans-serif;
    font-size: 38px;
    line-height: 1.35;
    padding: 54px 72px 64px;
  }
  h1 { color: black; font-size: 62px; line-height: 1.15; }
  h2 { color: black; font-size: 48px; line-height: 1.15; margin-bottom: 32px; }
  p, li { margin-top: 16px; margin-bottom: 16px; }
  strong { color: black; }
  a { color: black; }
  code { color: black; background: none; }
  footer { color: black; font-size: 20px; bottom: 24px; left: 72px; }
  section::after { color: black; font-size: 20px; bottom: 24px; right: 36px; }
  section.cover { justify-content: center; }
  section.cover h1 { margin-bottom: 24px; }
  section.cover p { font-size: 38px; }
  section.figure { justify-content: flex-start; }
  section.figure h2 { margin-bottom: 12px; }
  section.figure p { text-align: center; margin: 10px 0; }
  section.figure img { object-fit: contain; max-width: 100%; }
  section.figure > p:last-of-type { font-size: 34px; }
  section.figure.side-by-side {
    display: grid;
    grid-template-columns: 510px 1fr;
    grid-template-rows: 84px 490px;
    column-gap: 48px;
    align-content: start;
    align-items: center;
  }
  section.figure.side-by-side h2 { grid-column: 1 / -1; }
  section.figure.side-by-side > p:last-of-type { font-size: 38px; text-align: left; }
  section.reference p { font-size: 34px; }
---

<!-- _class: cover -->
<!-- _paginate: false -->

# SeeK-path

バンド図の経路を選ぶ

Hinuma ほか（2017）

<!--
今日は、SeeK-pathの基になった論文を紹介します。
このツールは、バンド図に使う経路を選びます。
私は、開発中のQuantum ESPRESSO用Webアプリで使っています。

出典：Hinuma et al., Band structure diagram paths based on crystallography,
Computational Materials Science 128 (2017), 140–184.
DOI: https://doi.org/10.1016/j.commatsci.2016.10.015
-->

---

<!-- _footer: "私のプロジェクト" -->

## この論文を選んだ理由

私のアプリは **Quantum ESPRESSO（QE）** を実行します。

バンド経路の選択に **SeeK-path** を使っています。

経路をどのように選ぶのかを理解したいと考えました。

<!--
私のプロジェクトは、WebブラウザからQEを実行できるようにするものです。
アプリでは、すでにSeeK-pathを使っています。
この論文を読むことで、出力される経路の根拠を理解できます。

出典：../../scripts/generate_kpath.py および ../gui-workflow-spec.md。
このスライドは私のプロジェクトの説明であり、論文の結果ではありません。
-->

---

<!-- _class: figure -->
<!-- _footer: "私のSi計算、2026年11月19日" -->

## バンド図

![h:420](seekpath-slides-assets/silicon-bands.png)

縦軸：エネルギー。横軸：k点経路に沿った距離。

<!--
これは、私のプロジェクトで計算したシリコンのバンド図です。
各曲線は、1つのバンドのエネルギーを示しています。
横軸は、k空間内の経路に沿っています。
下にある記号は、その経路上の点の名前です。
縦軸は、フェルミエネルギーをゼロとしています。
この図は軸を説明するために使っており、すべての計算条件を十分に検証したと主張するものではありません。

出典：../experiments/silicon/2026-11-19-band.md およびその output/bands.png。
画像は、元の図をグレースケールにしたものです。
-->

---

<!-- _footer: "論文：第1節、140–141ページ" -->

## 経路を選ぶという問題

k空間は **3次元** です。

バンド図では **いくつかの線** に沿って描きます。

どの線を選べばよいのでしょうか？

<!--
通常の1枚のバンド図では、3次元のk空間全体を表示できません。
そこで、いくつかの線を選び、それに沿ったエネルギーを描きます。
多くの物質を調べるときには、適切な共通ルールが役立ちます。

出典：論文、第1節、140–141ページ、PDFの1–2ページ。
-->

---

<!-- _footer: "論文：第1節、141ページ" -->

## 先行研究

Setyawan と Curtarolo（2010）

- 標準的な単位胞とバンド経路を示しました。
- 経路の自動選択を可能にしました。

本論文は、この研究を基にしています。

<!--
この論文より前から、経路の自動選択は可能でした。
SetyawanとCurtaroloは、単位胞、点の名前、経路の一式を示しました。
Hinumaらは、単位胞の規則、点の名前、結晶対称性の利用に関する問題を議論しています。

出典：論文、第1節、141ページ、PDFの2ページ。
先行研究：W. Setyawan and S. Curtarolo, Computational Materials Science
49 (2010), 299–312。本論文の参考文献3。
-->

---

<!-- _footer: "論文：第1節、141ページ" -->

## 本論文が加えたこと

- 結晶の単位胞に関する共通ルール。
- k点の標準的な名前。
- 結晶対称性に基づく経路。

<!--
本論文は、単位胞の規則と点の名前を結晶学の慣例に合わせています。
これらは、結晶を記述するときに使う共通ルールです。
また、どの線を含めるかを決めるために、結晶全体の対称性を使います。
すでに名前がある点については、CDMLとBilbao Crystallographic Serverに従っています。

出典：論文、第1節、141ページ、PDFの2ページ。
本論文では、これらの慣例と矛盾しない追加のラベルも定義しています。
-->

---

<!-- _footer: "論文：第2–4節" -->

## 手法の流れ

1. k点座標に使う標準的な単位胞を定める。
2. 特殊なk点と線を見つける。
3. 結晶の対称性に応じて経路を選ぶ。

<!--
まず、この手法では単位胞を明確に定義します。
k点の座標は基底ベクトルに依存するため、これは重要です。
次に、対称性に基づいて点と線を分類します。
そして、バンド構造の概観を得るために必要な線を選びます。

出典：論文、第2–4節。
詳しい手法では、逆空間におけるWyckoff位置の考え方、
基底変換、点の座標と経路の表を使います。
-->

---

<!-- _footer: "論文：第4.3節、規則1–4、153ページ" -->

## 経路の選択には結晶対称性を使う

特殊な点と線を含めます。

結晶に応じて、必要な線を追加します。

**格子の種類だけでは決まりません。**

<!--
特殊な点と線は、一般の点にはない対称性を持っています。
著者らは、経路に関する4つの規則を示しています。
これらの規則は、特殊な点と線を網羅し、それらをつなぐ線もいくつか加えます。
同じ格子の種類でも、結晶全体の対称性によっては追加の線が必要になります。

出典：論文、第4.3節、153ページの規則1–4、PDFの14ページ。
規則1–3は、そのブラベー格子で最も高い対称性を出発点とします。
規則4では、実際の結晶が持つ特殊な点と線も含めます。
第4.4–4.5節では、当初の時間反転対称性の仮定を外した場合を議論しています。
時間反転対称性と反転対称性の両方がない場合は、反転した経路を追加します。
-->

---

<!-- _class: figure side-by-side -->
<!-- _footer: "論文：図2、175ページ。切り抜き・グレースケール化。" -->

## 立方格子に追加する線

![h:490](seekpath-slides-assets/paper-fig-02.png)

結晶によっては  
**M–X₁** も必要です。

<!--
これは、単純立方格子の第一ブリルアンゾーンです。
Γは中心にあります。
論文では、基本の経路と、MからX₁への追加の線を示しています。
この追加の線が必要になる空間群があります。
次のスライドで、その理由を示します。

出典：論文、図2、175ページ、PDFの36ページ、および第4.3.1節。
図は元のページから切り抜き、グレースケールにしています。
破線が、追加する区間M–X₁です。
-->

---

<!-- _class: figure side-by-side -->
<!-- _footer: "論文：第4.3.1節、図26、181ページ。切り抜き・グレースケール化。" -->

## 経路によってバンドが異なる場合

![h:490](seekpath-slides-assets/paper-fig-26.png)

**X–M** と **X₁–M** を比較。  
**Cr₃Si：** 同じバンド。  
**AlPt：** 異なるバンド。

<!--
どちらの物質も、ブラベー格子は単純立方格子です。
各物質について、Mの両側を比べます。
Cr₃Siでは、2つの経路で同じバンドが得られます。
AlPtでは、バンドが異なります。
そのため、AlPtには追加の線が必要です。
比較しているのは各物質内の2つの経路であり、2つの物質のエネルギー同士ではありません。

出典：論文、第4.3.1節、159–160ページ、および図26、181ページ、PDFの42ページ。
論文では、この計算にPBE、PAW、VASPを使っています。
図は切り抜き、グレースケールにしています。バンドのデータは変更していません。
-->

---

<!-- _footer: "論文：第5節、164–165ページ" -->

## ツールとしてのSeeK-path

**入力**
単位胞のベクトル、原子の位置、原子の種類。

**出力**
標準化した基本単位胞、k点、経路。

<!--
SeeK-pathは、結晶構造を入力として受け取ります。
spglibを使って、結晶の対称性を調べます。
そして、論文の表と式を使い、点と経路を返します。
座標の定義に使った基本単位胞も返します。
ユーザーは、時間反転対称性の有無を指定できます。

出典：論文、第5節、特に164–166ページ。
入力形式は (cell, positions, numbers) です。
点の座標は、返された基本単位胞の逆格子基底で表されます。
SeeK-pathは経路を選びます。バンドのエネルギーを計算するものではありません。
-->

---

<!-- _class: figure side-by-side -->
<!-- _footer: "論文：図3、175ページ。切り抜き・グレースケール化。" -->

## シリコンで使った経路

![h:490](seekpath-slides-assets/paper-fig-03.png)

私のSi計算の経路は  
主要な線に沿っています。

<!--
この図は、面心立方格子の経路を示しています。
私のシリコン計算では、Γ–X–U、続いてK–Γ–L–W–Xを使いました。
UとKの間では、経路が途切れています。
追加の破線X–W₂は、一部の空間群でのみ必要です。
記録したシリコンの経路には、この追加の線は含まれていません。

出典：論文、図3、175ページ、PDFの36ページ。
プロジェクト側の出典：../experiments/silicon/2026-11-19-band.md。
このスライドは、論文の図と私のプロジェクトを対応づけています。
図は論文から切り抜き、グレースケールにしています。
-->

---

<!-- _footer: "私のプロジェクト：scripts/generate_kpath.py" -->

## 私のアプリでの使い方

1. QEの入力から結晶構造を読み取る。
2. SeeK-pathに経路を選ばせる。
3. QEでバンドのエネルギーを計算する。

<!--
私のスクリプトは、pwscf.inから結晶構造を読み取ります。
seekpath.get_pathを呼び出し、経路をQEの入力ファイルに書き込みます。
その後、QEがその経路に沿ったエネルギーを計算します。
SCFで使うk点メッシュは役割が異なり、積分のために体積内の点をサンプリングします。

出典：../../scripts/generate_kpath.py、特に main() と generate_kp_pwscf()。
このスライドは私のプロジェクトの説明であり、論文で報告された結果ではありません。
seekpath-summary.mdには、追加の確認事項として、
入力の単位胞と返されたk点座標の基底が一致している必要があると記録しています。
このスライドでは、その確認が完了したとは主張していません。
-->

---

<!-- _footer: "論文：第4.3節、151ページ。手法の適用範囲。" -->

## 経路から分かること

共通の経路は、有用な **概観** を与えます。

経路上にない特徴は、見落とすことがあります。

ほかの計算条件も、引き続き確認が必要です。

<!--
経路が示すのは、k空間の一部だけです。
論文では、必要に応じて目的に合った経路を選ぶべきだと述べています。
例えば、バンドの極小が選んだ線から外れた場所にあるかもしれません。
また、SeeK-pathはQEのすべての設定の精度を確認するものではありません。

出典：論文、第4.3節の冒頭、151ページ、PDFの12ページ。
ほかの計算条件に関する説明は、手法の適用範囲についての補足であり、
この論文の数値的な結果ではありません。
-->

---

<!-- _footer: "論文：第6節、181–182ページ" -->

## 要点

- 結晶対称性が、バンド経路の選択に役立ちます。
- 共通ルールによって、結果を比較しやすくなります。
- SeeK-pathが、経路の選択を自動化します。

<!--
主な成果は、結晶学に基づいて点と経路の共通の組を定めたことです。
具体例から、結晶全体の対称性が重要である理由が分かります。
SeeK-pathによって、私のアプリを含む自動計算でも、この手法を簡単に使えます。

出典：論文、第6節、181–182ページ、PDFの42–43ページ。
-->

---

<!-- _class: reference -->
<!-- _footer: "主な出典" -->

## 紹介した論文

Y. Hinuma, G. Pizzi, Y. Kumagai,  
F. Oba, and I. Tanaka

**Band structure diagram paths**  
**based on crystallography**

*Computational Materials Science* 128 (2017), 140–184

[doi.org/10.1016/j.commatsci.2016.10.015](https://doi.org/10.1016/j.commatsci.2016.10.015)

<!--
この発表の主な出典となる論文です。
図2、図3、図26は、この論文から引用しています。
シリコンのバンド図は、私自身のプロジェクトのものです。
論文全文：seekpath_research_paper.pdf。
日本語の読書メモと論文の各節との対応：seekpath-summary.md。
-->
