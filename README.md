# 計量に依存しない対称性（$xyz=1$・モノトピー）とカラー空間・グルーオンの再解釈

**Author:** Moriaki Mizuno (MU-300)  
**License:** CC0 1.0 Universal (Public Domain Dedication)

---

## 1. 概要（Summary）
計量（長さや角度）や結合法則を仮定せず、逆元性のみを課した**インバース・ループ（inverse loop）**の代数構造から、$xyz = 1$ の基本六つ組（hexad）および**モノトピー（monotopy）とコンパニオン（companion）**による対称性が導かれる。

本ノートは、この純粋に代数的な対称性の帰結として、現代素粒子論（標準模型）におけるカラー空間 $SU(3)$ とグルーオンを対比・再解釈したものである。

---

## 2. 計量から解放された対称性

1. **インバース・ループと基本六つ組（hexad）**
   逆元写像を $x^{\dashv}$ とすると、基本関係式 $xy = z$（2重形式 / duplex form）は $z \to z^{\dashv}$ の置き換えによって **$xyz = 1$（3重形式 / triplex form）** へと変換され、結合法則なしでも括弧が不要になる。
   * 正の巡回：$xyz = 1,\ yzx = 1,\ zxy = 1$
   * 逆元の巡回：$z^{\dashv}y^{\dashv}x^{\dashv} = 1,\ x^{\dashv}z^{\dashv}y^{\dashv} = 1,\ y^{\dashv}x^{\dashv}z^{\dashv} = 1$

   これら6つの式は、左右からの逆元作用および全体の反転（$\dashv$）からなる対称群 $S_3$ によって互いに結ばれており、**「6つの姿に分裂して見えるが、対称性で割ればただ1つの閉じた関係（1点）」**として捉えることができる。

2. **モノトピーとコンパニオン $(b, a)$ による「ひねり」の許容**
   イソトピー $(\alpha, \beta \mid \gamma)$ を構成する写像（モノトピー）$\gamma$ は、コンパニオンと呼ばれる一組のループ元 $(b, a)$ を用いて次式で特徴づけられる。
   $$(xy)^\gamma = (x^\gamma b) \cdot (a y^\gamma)$$
   * **$(b, a) = (1, 1)$ のとき：** 基準点 $1$ を固定する狭義の**自己同型（automorphism）**となり、八元数では14次元の $G_2$ に対応する。
   * **$(b, a) \neq (1, 1)$ を許すとき：** 単位元 $1$ を動かす自由度（ひねり）を備えた**モノトピー**となり、すべての元への推移性（モゥファン恒等式 $zx \cdot yz = z(xy)z$）を通じて、$\mathrm{Spin}_8$（28次元・トリアリティ）へと開く。

   八元数が「対称性がない」と敬遠されてきた背景は、計量と結合法則（行列積）に縛られた視点から自己同型のみを見ていたためであり、本質的には計量に依存しない高次の対称性（モノトピー）を内蔵している。
> **【本ノートの着眼点】**  
> 八元数が「対称性がない」と敬遠されてきた背景は、**計量と結合法則（行列積）に縛られた視点から自己同型のみを見ていた**ためであり、本質的には**計量に依存しない高次の対称性（モノトピー）を内蔵している**。

---

## 3. 標準模型におけるカラー空間とグルーオンの再解釈

以上の代数構造から眺めると、標準模型の記述は低エネルギー観測・計算（摂動論）のためのボトムアップな分離として位置づけられる。

1. **カラー空間 $SU(3)$ は単独では成立しない**
   八元数の枠組みにおいて $SU(3)$ は、自己同型群 $G_2$ の中で1本の虚数単位（基準軸）を固定して初めて切り出される安定化部分群（断面）である。$xyz = 1$ の閉じ（無色への閉包）は、6変化（$S_3$）および背後の全体構造と切り離して単独で成立するものではない。

2. **「グルーオン（8個）」は後付けの媒介粒子ではなく断面上の自由度である**
   標準模型では、孤立した粒子（クォーク）と計量時空を先に置いたため、色の変化や結合の理由として**後付けで媒介場（グルーオン）**を導入している。
   * しかし、$xyz = 1$ とひねり $(b, a)$ を内蔵した本体系においては、粒子を結びつける外付けの接着剤は原理的に不要である。
   * 実験室（PETRAの3ジェット事象等）で観測されたのは「個別に分離された8種類のグルーオン素子」ではなく、**3方向へ展開されたエネルギーの束（ジェット）**および結合定数のスケール変化である。
   * したがって「8個のグルーオン」の実体は、独立した8種の素子ではなく、$G_2$ の1軸固定によって生じた **$SU(3)$ 断面における8次元分の回転・置換の自由度（$\dim SU(3) = 3^2 - 1 = 8$）** がエネルギー分布として観測されたものである。

---

## English Abstract (for Repository README / Index)

**Metric-Free Symmetry ($xyz = 1$, Monotopy) and a Reinterpretation of Color Space & Gluons**

In the algebra of Moufang and inverse loops, the relation $xy = z$ reduces to the triplex form $xyz = 1$, forming an $S_3$-symmetric hexad that requires no associativity or human-defined metric. By introducing monotopies with companion pairs $(b, a)$ via $(xy)^\gamma = (x^\gamma b)(a y^\gamma)$, symmetry extends beyond strict automorphisms ($G_2$, where $(b,a)=(1,1)$) to triality ($\mathrm{Spin}_8$).

Within this framework, color space $SU(3)$ is not an isolated structure but a cross-section of $G_2$ obtained by fixing one imaginary axis. Consequently, the 8 gluons of the Standard Model need not be viewed as ad-hoc mediating particles; rather, they correspond to the 8 degrees of freedom of rotational/phase transitions within the $SU(3)$ cross-section, observed experimentally as energy jets (e.g., 3-jet events) rather than 8 individually isolated gauge elements.
