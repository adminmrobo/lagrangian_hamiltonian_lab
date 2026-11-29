**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 두 장의 지도 — 라그랑지안 vs 해밀토니안

공 하나의 움직임을 **빼서(T − V)** 그리면 라그랑지안, **더해서(T + V)** 그리면 해밀토니안입니다.
앞의 지도는 길 전체를 보고, 뒤의 지도는 지금 이 순간의 화살표를 봅니다. AI 모델·경제학·양자에서 두 지도가 어디에 쓰이는지 연구실 해설(비전공자판)로 봅니다.

- 공개 주소: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/
- 소속: 「좌표축 위의 그릇」 시리즈 특집 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- 글 · 안상선 ((주)M-Robo 대표) · [저자 소개](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 편 구성
| 파일 | 편 | 방 |
|---|---|---|
| `index.html` | 목차 · 비교 카드 한 장 | — |
| `00_orientation.html` | 0편 가방 점검 | 그릇·오르막 화살표·굽음 복습 + 퀴즈 3문항 |
| `01_lagrangian.html` | ①편 차이의 지도 — 라그랑지안 | 1 두 에너지 · 2 작용 · 3 뉴턴 법칙 · 4 라그랑주 승수 |
| `02_hamiltonian.html` | ②편 합의 지도 — 해밀토니안 | 5 지도 바꿔 그리기 · 6 위상 공간의 그릇 · 7 해밀턴 식 · 8 테일러 · 8-1 두 지도 나란히 |
| `03_ai_lagrangian.html` | ③편 AI 속의 라그랑지안 | 9 SVM 쌍대 · 10 안전 강화학습 λ · 11 RLHF 거리 벌점 |
| `04_ai_hamiltonian.html` | ④편 AI 속의 해밀토니안 | 12 모멘텀 · 13 HMC·랑주뱅·확산 · 14 역전파의 그림자 가격 |
| `05_economics.html` | ⑤편 경제학의 두 지도 | 15 솔로우 황금률 · 16 중첩세대 · 17 램지 · 18 투자 q 이론 |
| `06_quantum.html` | ⑥편 양자 (심화) | 19 연산자 · 20 변분 원리 · 21 양자 어닐링 |
| `07_duel.html` | ⑦편 대결 | 22 HNN·LNN · 대결 「같은 공, 두 지도」(무승부) · 비교 총정리 |

빠른 길: 0편 → 방 1~3 → 방 6~7 → ③·④편 → 대결.

## 연결한 도감·연구실
[머신러닝 모델 도감](https://adminmrobo.github.io/machine_learning_model_atlas/) (방 9 SVM) · [머신러닝 연구소 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[신경망 도감](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (방 11 트랜스포머, 13 확산, 14·22 Neural ODE, 21 홉필드·볼츠만) · [신경망 연구소 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[역전파 연구실](https://adminmrobo.github.io/backprop_lab/) (방 14) · [확률 분포 도감](https://adminmrobo.github.io/probability_distribution_dictionary/) (방 13)

## 폴더
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

다시 만들기: `python3 build/make_og.py && python3 build/build.py` · 검산: `python3 build/check_numbers.py`

## 원자료와 다르게 쓴 곳
1. @askwhyvalley 「Taylor Series」 — e^x 2차 꼬리표 "1 + x x x²/2" → 1 + x + x²/2, sin x 3차 꼬리표 "x − x²/6" → x − x³/6
2. @askwhyvalley 「The Hamiltonian Operator」 — 기호 상자 "Hamiltonion" → Hamiltonian
3. matharium 「Lagrange Multipliers」 — 예시에 λ = √2/2를 더해 적음

## 남은 일
- ~~표지·장면 그림 11장(젠스파크)~~ — 반영 완료 (v1.2)
- 번역(언어팩), ahnboat_lab_cover_status 명부 등록, 페르소나 평가

캐릭터 이름·설정·그림은 저작권자 안상선의 허락 없이 사용할 수 없습니다.

---

<a id="en"></a>

# Two maps — Lagrangian vs Hamiltonian

When you describe a ball's motion by **subtracting (T − V)**, you get the Lagrangian; by **adding (T + V)**, you get the Hamiltonian.
The first map looks at the whole path; the second looks at the arrow at this very moment. We look at where the two maps are used in AI models, economics, and quantum, in a lab commentary for non-specialists.

- Public address: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html
- Series: "Bowls on a Coordinate Axis" special ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and in six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. If you come in through a translated address, it opens as is.
- Append `?lang=en` (and so on) to the address to open directly in that language.
- Translated files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure of the parts
| Files | Part | Room |
|---|---|---|
| `index.html` | Index · comparison card on one page | — |
| `00_orientation.html` | Part 0 Orientation check | Review of bowls, uphill arrows, and curvature + 3 quiz questions |
| `01_lagrangian.html` | Part ① The map of differences — Lagrangian | 1 Two energies · 2 Action · 3 Newton's law · 4 Lagrange multipliers |
| `02_hamiltonian.html` | Part ② The map of sums — Hamiltonian | 5 Redrawing the map · 6 Bowl in phase space · 7 Hamilton's equations · 8 Taylor series · 8-1 Two maps side by side |
| `03_ai_lagrangian.html` | Part ③ The Lagrangian inside AI | 9 SVM dual · 10 Safe RL λ · 11 RLHF penalty for distance |
| `04_ai_hamiltonian.html` | Part ④ The Hamiltonian inside AI | 12 Momentum · 13 HMC, Langevin, diffusion · 14 Shadow prices in backpropagation |
| `05_economics.html` | Part ⑤ The two maps in economics | 15 Solow Golden Rule · 16 Overlapping Generations · 17 Ramsey · 18 Tobin's q Theory |
| `06_quantum.html` | Part ⑥: Quantum (Advanced) | 19 Operators · 20 Variational Principle · 21 Quantum Annealing |
| `07_duel.html` | Part ⑦: Showdown | 22 HNN·LNN · Showdown "Same Ball, Two Maps" (draw) · Comparison Summary |

Fast track: Part 0 → Rooms 1–3 → Rooms 6–7 → Parts ③·④ → Showdown.

## Linked atlases and labs
[Machine Learning Model Atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) (Room 9 SVM) · [Machine Learning Lab 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (Room 11 Transformer, 13 Diffusion, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Neural Network Lab 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Backpropagation Lab](https://adminmrobo.github.io/backprop_lab/) (Room 14) · [Probability Distribution Atlas](https://adminmrobo.github.io/probability_distribution_dictionary/) (Room 13)

## Folder
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Rebuild: `python3 build/make_og.py && python3 build/build.py` · Check: `python3 build/check_numbers.py`

## Places where the source was rewritten
1. @askwhyvalley "Taylor Series" — quadratic tag for e^x "1 + x x x²/2" → 1 + x + x²/2, cubic tag for sin x "x − x²/6" → x − x³/6
2. @askwhyvalley "The Hamiltonian Operator" — symbol box "Hamiltonion" → Hamiltonian
3. matharium "Lagrange Multipliers" — added λ = √2/2 to the example

## Remaining work
- ~~Cover and scene illustrations, 11 images (Genspark)~~ — applied (v1.2)
- Translation (language pack), registration in the ahnboat_lab_cover_status roster, persona evaluation

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="zh"></a>

# 两张地图 — 拉格朗日 vs 哈密顿

把一个球的运动**相减（T − V）**画出来是拉格朗日，**相加（T + V）**画出来是哈密顿。
前一张地图看整条路径，后一张地图看此刻这一瞬间的箭头。从研究室讲解（非专业版）看两张地图在 AI 模型、经济学、量子中的用途。

- 公开网址：https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html
- 所属：「坐标轴上的碗」系列特辑 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- 作者 · 安相善（(株)M-Robo 代表） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过翻译版网址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 篇章结构
| 文件 | 篇 | 房 |
|---|---|---|
| `index.html` | 目录 · 对比卡片一览 | — |
| `00_orientation.html` | 0篇 入门检查 | 碗、上坡箭头、弯曲的复习 + 3道测验题 |
| `01_lagrangian.html` | ①篇 差异的地图 — 拉格朗日 | 1 两种能量 · 2 作用量 · 3 牛顿定律 · 4 拉格朗日乘子 |
| `02_hamiltonian.html` | ②篇 和的地图 — 哈密顿 | 5 换图重画 · 6 相空间的碗 · 7 哈密顿方程 · 8 泰勒展开 · 8-1 两张地图并排 |
| `03_ai_lagrangian.html` | ③篇 AI 中的拉格朗日 | 9 SVM 对偶 · 10 安全强化学习 λ · 11 RLHF 距离罚分 |
| `04_ai_hamiltonian.html` | ④篇 AI 中的哈密顿 | 12 动量 · 13 HMC·朗之万·扩散 · 14 反向传播的影子价格 |
| `05_economics.html` | ⑤篇 经济学的两张地图 | 15 索洛黄金律 · 16 嵌套世代 · 17 拉姆齐 · 18 投资q理论 |
| `06_quantum.html` | ⑥篇 量子（进阶） | 19 算符 · 20 变分原理 · 21 量子退火 |
| `07_duel.html` | ⑦篇 对决 | 22 HNN·LNN · 对决「同一个球，两张地图」（平局）· 比较总览 |

快速路线：0篇 → 房间1~3 → 房间6~7 → ③·④篇 → 对决。

## 相连的图鉴·研究室
[机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/)（房间9 SVM）· [机器学习研究所 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[神经网络图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（房间11 Transformer，13 扩散，14·22 Neural ODE，21 霍普菲尔德·玻尔兹曼）· [神经网络研究所 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[反向传播研究室](https://adminmrobo.github.io/backprop_lab/)（房间14）· [概率分布图鉴](https://adminmrobo.github.io/probability_distribution_dictionary/)（房间13）

## 文件夹
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

重新生成：`python3 build/make_og.py && python3 build/build.py` · 校验：`python3 build/check_numbers.py`

## 与原始资料不同的写法
1. @askwhyvalley「Taylor Series」——e^x 二阶标签 "1 + x x x²/2" → 1 + x + x²/2，sin x 三阶标签 "x − x²/6" → x − x³/6
2. @askwhyvalley「The Hamiltonian Operator」——符号框 "Hamiltonion" → Hamiltonian
3. matharium「Lagrange Multipliers」——示例中补写了 λ = √2/2

## 剩余工作
- ~~封面与场景插图 11 张（Genspark）~~ ——已反映（v1.2）
- 翻译（语言包）、登记到 ahnboat_lab_cover_status 名册、人格评估

角色名称、设定与插图未经版权所有者安相善许可不得使用。

---

<a id="ja"></a>

# 二枚の地図 — ラグランジアン vs ハミルトニアン

一つの玉の動きを**引いて(T − V)**描けばラグランジアン、**足して(T + V)**描けばハミルトニアンです。
前の地図は道全体を見て、後ろの地図は今この瞬間の矢印を見ます。AIモデル・経済学・量子で二つの地図がどこに使われるかを、研究室の解説(非専門家向け)で見ます。

- 公開アドレス: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html
- 所属: 「座標軸の上の器」シリーズ特集 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- 執筆 · アン・サンソン ((株)M-Robo 代表) · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移ります。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 編の構成
| ファイル | 編 | 部屋 |
|---|---|---|
| `index.html` | 目次 · 比較カード一枚 | — |
| `00_orientation.html` | 0編 持ち物チェック | 器・上り矢印・曲がりの復習 + クイズ3問 |
| `01_lagrangian.html` | ①編 差の地図 — ラグランジアン | 1 二種類のエネルギー · 2 作用 · 3 ニュートンの法則 · 4 ラグランジュ乗数 |
| `02_hamiltonian.html` | ②編 和の地図 — ハミルトニアン | 5 地図の描き直し · 6 位相空間の器 · 7 ハミルトンの式 · 8 テイラー · 8-1 二枚の地図を並べる |
| `03_ai_lagrangian.html` | ③編 AIの中のラグランジアン | 9 SVMの双対 · 10 安全強化学習 λ · 11 RLHFの距離罰則 |
| `04_ai_hamiltonian.html` | ④編 AIの中のハミルトニアン | 12 モーメンタム · 13 HMC・ランジュバン・拡散 · 14 逆伝播の影の価格 |
| `05_economics.html` | ⑤編 経済学の二つの地図 | 15 ソロウの黄金律 · 16 世代重なり · 17 ラムゼー · 18 投資 q 理論 |
| `06_quantum.html` | ⑥編 量子（応用） | 19 演算子 · 20 変分原理 · 21 量子アニーリング |
| `07_duel.html` | ⑦編 対決 | 22 HNN・LNN · 対決「同じ球、二つの地図」（引き分け）· 比較の総まとめ |

近道：0編 → 部屋1〜3 → 部屋6〜7 → ③・④編 → 対決。

## つないだ図鑑・研究室
[機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/)（部屋9 SVM）· [機械学習研究所3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[ニューラルネットワーク図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（部屋11 トランスフォーマー、13 拡散、14・22 Neural ODE、21 ホップフィールド・ボルツマン）· [ニューラルネットワーク研究所3D](https://adminmrobo.github.io/ai_in_3d/) ·
[誤差逆伝播法の研究室](https://adminmrobo.github.io/backprop_lab/)（部屋14）· [確率分布図鑑](https://adminmrobo.github.io/probability_distribution_dictionary/)（部屋13）

## フォルダ
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

作り直し：`python3 build/make_og.py && python3 build/build.py` · 検算：`python3 build/check_numbers.py`

## 原典と違えて書いた箇所
1. @askwhyvalley「Taylor Series」— e^x の2次の注記 "1 + x x x²/2" → 1 + x + x²/2、sin x の3次の注記 "x − x²/6" → x − x³/6
2. @askwhyvalley「The Hamiltonian Operator」— 記号ボックスの "Hamiltonion" → Hamiltonian
3. matharium「Lagrange Multipliers」— 例題に λ = √2/2 を加えて記載

## 残りの作業
- ~~表紙・場面の絵11枚（Genspark）~~ — 反映済み（v1.2）
- 翻訳（言語パック）、ahnboat_lab_cover_status の名簿登録、ペルソナ評価

キャラクター名・設定・絵は著作権者の安相善（アン・サンソン）の許諾なく使用できません。

---

<a id="uz"></a>

# Ikki xarita — Lagranjian va Gamiltonian

Bitta zarra harakatini **ayirib (T − V)** chizsak Lagranjian, **qoʻshib (T + V)** chizsak Gamiltonian boʻladi.
Oldingi xarita butun yoʻlni, keyingisi hozirgi lahzaning oʻqini koʻradi. AI modellari, iqtisod va kvantda ikki xarita qayerda ishlatilishini tadqiqotchi sharhida (noyob mutaxassis boʻlmaganlar uchun) koʻrasiz.

- Ochiq manzil: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html
- Qaysi seriyaga kiradi: «Oʻq ustidagi idishlar» maxsus qismi ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta xorijiy tilda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tarjima fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qismlar tuzilishi
| Fayllar | qism | xona |
|---|---|---|
| `index.html` | Mundarija · taqqoslash kartasi | — |
| `00_orientation.html` | 0-qism Asboblarni tekshirish | Idishlar, tik oʻq va egrilik takrori + 3 ta test |
| `01_lagrangian.html` | ①-qism Ayirmalar xaritasi — Lagranjian | 1 ikki energiya · 2 ta'sir · 3 Nyuton qonuni · 4 Lagranj koeffitsiyenti |
| `02_hamiltonian.html` | ②-qism Yigʻindi xaritasi — Gamiltonian | 5 xaritani qayta chizish · 6 faza fazosidagi idish · 7 Gamilton tenglamasi · 8 Teylor · 8-1 ikki xarita yonma-yon |
| `03_ai_lagrangian.html` | ③-qism AI ichidagi Lagranjian | 9 SVM ikkilamchi · 10 xavfsiz mustahkamlovchi oʻrganish λ · 11 RLHF masofa jarimasi |
| `04_ai_hamiltonian.html` | ④-qism AI ichidagi Gamiltonian | 12 moment · 13 HMC·Langevin·diffuziya · 14 teskari tarqalishda soya narxi |
| `05_economics.html` | ⑤-qism Iqtisodning ikki xaritasi | 15 Solou oltin qoidasi · 16 Ustma-ust avlodlar · 17 Ramsey · 18 Investitsiya q nazariyasi |
| `06_quantum.html` | ⑥-qism Kvant (chuqur) | 19 Operatorlar · 20 Variatsion printsip · 21 Kvant qizdirish (annealing) |
| `07_duel.html` | ⑦-qism Bellashuv | 22 HNN va LNN · Bellashuv «Bir shar, ikki xarita» (durang) · Umumiy taqqoslash |

Tez yo'l: 0-qism → 1–3-xonalar → 6–7-xonalar → ③ va ④-qismlar → Bellashuv.

## Ulangan katalog va laboratoriyalar
[Mashinali o'qitish modellari katalogi](https://adminmrobo.github.io/machine_learning_model_atlas/) (9-xona SVM) · [Mashinali o'qitish laboratoriyasi 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Neyron tarmoqlar katalogi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (11-xona Transformer, 13 diffuziya, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Neyron tarmoqlar laboratoriyasi 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Teskari tarqalish laboratoriyasi](https://adminmrobo.github.io/backprop_lab/) (14-xona) · [Ehtimollik taqsimoti katalogi](https://adminmrobo.github.io/probability_distribution_dictionary/) (13-xona)

## Papka
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Qayta yaratish: `python3 build/make_og.py && python3 build/build.py` · Tekshirish: `python3 build/check_numbers.py`

## Asl manbadan farq qilgan joylar
1. @askwhyvalley «Taylor Series» — e^x 2-tartibli belgi "1 + x x x²/2" → 1 + x + x²/2, sin x 3-tartibli belgi "x − x²/6" → x − x³/6
2. @askwhyvalley «The Hamiltonian Operator» — belgi qutisi "Hamiltonion" → Hamiltonian
3. matharium «Lagrange Multipliers» — misolga λ = √2/2 qo'shib yozilgan

## Qolgan ishlar
- ~~Muqova va sahna rasmlari 11 ta (Genspark)~~ — aks ettirildi (v1.2)
- Tarjima (tillar to'plami), ahnboat_lab_cover_status ro'yxatiga kiritish, persona baholash

Qahramon nomlari, sozlamalari va rasmlaridan muallif Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Две карты — Лагранжиан против Гамильтониана

Если нарисовать движение одного мяча через **разность (T − V)**, получится лагранжиан, а через **сумму (T + V)** — гамильтониан.
Первая карта смотрит на весь путь, вторая — на стрелку в этот момент. Где две карты применяются в ИИ, экономике и квантовой механике, разбираем в объяснении лаборатории (для неспециалистов).

- Публичный адрес: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html
- Раздел: спецвыпуск серии «Чаши на осях координат» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Автор · Ан Сан Сун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переводной версии, она открывается сразу.
- Можно дописать к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав частей
| Файлы | Часть | Комната |
|---|---|---|
| `index.html` | Оглавление · сравнительная карта | — |
| `00_orientation.html` | Часть 0 Проверка рюкзака | Повторение чаш, стрелок наклона и изгиба + 3 проверочных вопроса |
| `01_lagrangian.html` | Часть ① Карта разностей — Лагранжиан | 1 Две энергии · 2 Действие · 3 Закон Ньютона · 4 Множители Лагранжа |
| `02_hamiltonian.html` | Часть ② Карта сумм — Гамильтониан | 5 Перерисовка карты · 6 Чаша в фазовом пространстве · 7 Уравнения Гамильтона · 8 Тейлор · 8-1 Две карты рядом |
| `03_ai_lagrangian.html` | Часть ③ Лагранжиан в ИИ | 9 Двойственность SVM · 10 λ безопасного RL · 11 Штраф расстояния RLHF |
| `04_ai_hamiltonian.html` | Часть ④ Гамильтониан в ИИ | 12 Момент · 13 HMC, Ланжевен, диффузия · 14 Теневые цены обратного распространения |
| `05_economics.html` | Часть ⑤ Две карты в экономике | Золотое правило Солоу 15 · Перекрывающиеся поколения 16 · Рамсей 17 · Инвестиционная теория q 18 |
| `06_quantum.html` | Часть ⑥ Квантовая (продвинутая) | Операторы 19 · Вариационный принцип 20 · Квантовый отжиг 21 |
| `07_duel.html` | Часть ⑦ Поединок | HNN·LNN 22 · Поединок «Одинаковый шар, две карты» (ничья) · Итоговое сравнение |

Быстрый путь: Часть 0 → Залы 1–3 → Залы 6–7 → Части ③·④ → Поединок.

## Связанные атласы и лаборатории
[Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) (зал 9 SVM) · [Лаборатория машинного обучения 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Атлас нейронных сетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (зал 11 трансформер, 13 диффузия, 14·22 Neural ODE, 21 Хопфилд·Больцман) · [Лаборатория нейронных сетей 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Лаборатория обратного распространения](https://adminmrobo.github.io/backprop_lab/) (зал 14) · [Атлас распределений вероятностей](https://adminmrobo.github.io/probability_distribution_dictionary/) (зал 13)

## Папка
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Пересборка: `python3 build/make_og.py && python3 build/build.py` · Проверка: `python3 build/check_numbers.py`

## Где текст отличается от первоисточника
1. @askwhyvalley «Taylor Series» — подпись к квадратичному члену e^x "1 + x x x²/2" → 1 + x + x²/2, к кубическому члену sin x "x − x²/6" → x − x³/6
2. @askwhyvalley «The Hamiltonian Operator» — надпись в блоке символов "Hamiltonion" → Hamiltonian
3. matharium «Lagrange Multipliers» — в примере добавлено λ = √2/2

## Оставшиеся дела
- ~~Обложка и 11 сценических иллюстраций (Genspark)~~ — внесено (v1.2)
- Перевод (языковой пакет), регистрация в реестре ahnboat_lab_cover_status, оценка персонажей

Имена персонажей, настройки и иллюстрации не могут быть использованы без разрешения правообладателя Ахн Сансуна.

---

<a id="vi"></a>

# Hai bản đồ — Lagrangian và Hamiltonian

Khi lấy chuyển động của một quả bóng **trừ đi (T − V)** để vẽ ra Lagrangian, và **cộng vào (T + V)** để vẽ ra Hamiltonian.
Bản đồ trước nhìn cả đường đi, bản đồ sau nhìn mũi tên ngay khoảnh khắc này. Ta xem hai bản đồ được dùng ở đâu trong mô hình AI, kinh tế và lượng tử qua phần giải thích của phòng thí nghiệm (bản dành cho người không chuyên).

- Địa chỉ công khai: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html
- Thuộc: đặc biệt của loạt 「Những cái bát trên trục tọa độ」 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: Chọn trong hộp 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: Khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản dịch đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc các phần
| Tệp | Phần | Phòng |
|---|---|---|
| `index.html` | Mục lục · bảng so sánh trên một trang | — |
| `00_orientation.html` | Phần 0 Định hướng | Ôn lại bát, mũi tên dốc, và độ cong + 3 câu hỏi kiểm tra |
| `01_lagrangian.html` | Phần ① Bản đồ hiệu — Lagrangian | 1 Hai loại năng lượng · 2 Tác dụng · 3 Định luật Newton · 4 Nhân tử Lagrange |
| `02_hamiltonian.html` | Phần ② Bản đồ tổng — Hamiltonian | 5 Vẽ lại bản đồ · 6 Bát trong không gian pha · 7 Phương trình Hamilton · 8 Taylor · 8-1 Hai bản đồ cạnh nhau |
| `03_ai_lagrangian.html` | Phần ③ Lagrangian trong AI | 9 Đối ngẫu SVM · 10 λ học tăng cường an toàn · 11 Phạt khoảng cách RLHF |
| `04_ai_hamiltonian.html` | Phần ④ Hamiltonian trong AI | 12 Động lượng · 13 HMC·Langevin·khuếch tán · 14 Giá bóng của lan truyền ngược |
| `05_economics.html` | Phần ⑤ Hai bản đồ của kinh tế học | 15 Quy tắc vàng Solow · 16 Thế hệ chồng lấn · 17 Ramsey · 18 Lý thuyết q đầu tư |
| `06_quantum.html` | Tập ⑥ Lượng tử (nâng cao) | 19 Toán tử · 20 Nguyên lý biến phân · 21 Ủ lượng tử (quantum annealing) |
| `07_duel.html` | Tập ⑦ Đối đầu | 22 HNN·LNN · Đối đầu “Hai bản đồ cho cùng một quả bóng” (hòa) · Tổng kết so sánh |

Lối nhanh: Tập 0 → Phòng 1~3 → Phòng 6~7 → Tập ③·④ → Đối đầu.

## Bộ sưu tập và phòng thí nghiệm liên kết
[Atlas mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) (Phòng 9 SVM) · [Phòng thí nghiệm học máy 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Atlas mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (Phòng 11 Transformer, 13 Khuếch tán, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Phòng thí nghiệm mạng nơ-ron 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Phòng thí nghiệm lan truyền ngược](https://adminmrobo.github.io/backprop_lab/) (Phòng 14) · [Atlas phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/) (Phòng 13)

## Thư mục
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Dựng lại: `python3 build/make_og.py && python3 build/build.py` · Kiểm tra số: `python3 build/check_numbers.py`

## Những chỗ viết khác với nguồn gốc
1. @askwhyvalley 「Taylor Series」 — nhãn bậc 2 của e^x "1 + x x x²/2" → 1 + x + x²/2, nhãn bậc 3 của sin x "x − x²/6" → x − x³/6
2. @askwhyvalley 「The Hamiltonian Operator」 — hộp ký hiệu "Hamiltonion" → Hamiltonian
3. matharium 「Lagrange Multipliers」 — thêm λ = √2/2 vào ví dụ

## Việc còn lại
- ~~Ảnh bìa·ảnh cảnh 11 tấm (Genspark)~~ — đã phản ánh (v1.2)
- Bản dịch (gói ngôn ngữ), đăng ký trong bảng ahnboat_lab_cover_status, đánh giá nhân vật

Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Two maps — Lagrangian vs Hamiltonian

When you describe a ball's motion by **subtracting (T − V)**, you get the Lagrangian; by **adding (T + V)**, you get the Hamiltonian.
The first map looks at the whole path; the second looks at the arrow at this very moment. We look at where the two maps are used in AI models, economics, and quantum, in a lab commentary for non-specialists.

- Public address: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html
- Series: "Bowls on a Coordinate Axis" special ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and in six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. If you come in through a translated address, it opens as is.
- Append `?lang=en` (and so on) to the address to open directly in that language.
- Translated files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure of the parts
| Files | Part | Room |
|---|---|---|
| `index.html` | Index · comparison card on one page | — |
| `00_orientation.html` | Part 0 Orientation check | Review of bowls, uphill arrows, and curvature + 3 quiz questions |
| `01_lagrangian.html` | Part ① The map of differences — Lagrangian | 1 Two energies · 2 Action · 3 Newton's law · 4 Lagrange multipliers |
| `02_hamiltonian.html` | Part ② The map of sums — Hamiltonian | 5 Redrawing the map · 6 Bowl in phase space · 7 Hamilton's equations · 8 Taylor series · 8-1 Two maps side by side |
| `03_ai_lagrangian.html` | Part ③ The Lagrangian inside AI | 9 SVM dual · 10 Safe RL λ · 11 RLHF penalty for distance |
| `04_ai_hamiltonian.html` | Part ④ The Hamiltonian inside AI | 12 Momentum · 13 HMC, Langevin, diffusion · 14 Shadow prices in backpropagation |
| `05_economics.html` | Part ⑤ The two maps in economics | 15 Solow Golden Rule · 16 Overlapping Generations · 17 Ramsey · 18 Tobin's q Theory |
| `06_quantum.html` | Part ⑥: Quantum (Advanced) | 19 Operators · 20 Variational Principle · 21 Quantum Annealing |
| `07_duel.html` | Part ⑦: Showdown | 22 HNN·LNN · Showdown "Same Ball, Two Maps" (draw) · Comparison Summary |

Fast track: Part 0 → Rooms 1–3 → Rooms 6–7 → Parts ③·④ → Showdown.

## Linked atlases and labs
[Machine Learning Model Atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) (Room 9 SVM) · [Machine Learning Lab 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (Room 11 Transformer, 13 Diffusion, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Neural Network Lab 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Backpropagation Lab](https://adminmrobo.github.io/backprop_lab/) (Room 14) · [Probability Distribution Atlas](https://adminmrobo.github.io/probability_distribution_dictionary/) (Room 13)

## Folder
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Rebuild: `python3 build/make_og.py && python3 build/build.py` · Check: `python3 build/check_numbers.py`

## Places where the source was rewritten
1. @askwhyvalley "Taylor Series" — quadratic tag for e^x "1 + x x x²/2" → 1 + x + x²/2, cubic tag for sin x "x − x²/6" → x − x³/6
2. @askwhyvalley "The Hamiltonian Operator" — symbol box "Hamiltonion" → Hamiltonian
3. matharium "Lagrange Multipliers" — added λ = √2/2 to the example

## Remaining work
- ~~Cover and scene illustrations, 11 images (Genspark)~~ — applied (v1.2)
- Translation (language pack), registration in the ahnboat_lab_cover_status roster, persona evaluation

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="en"></a>

# Two maps — Lagrangian vs Hamiltonian

When you describe a ball's motion by **subtracting (T − V)**, you get the Lagrangian; by **adding (T + V)**, you get the Hamiltonian.
The first map looks at the whole path; the second looks at the arrow at this very moment. We look at where the two maps are used in AI models, economics, and quantum, in a lab commentary for non-specialists.

- Public address: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html
- Series: "Bowls on a Coordinate Axis" special ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and in six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. If you come in through a translated address, it opens as is.
- Append `?lang=en` (and so on) to the address to open directly in that language.
- Translated files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure of the parts
| Files | Part | Room |
|---|---|---|
| `index.html` | Index · comparison card on one page | — |
| `00_orientation.html` | Part 0 Orientation check | Review of bowls, uphill arrows, and curvature + 3 quiz questions |
| `01_lagrangian.html` | Part ① The map of differences — Lagrangian | 1 Two energies · 2 Action · 3 Newton's law · 4 Lagrange multipliers |
| `02_hamiltonian.html` | Part ② The map of sums — Hamiltonian | 5 Redrawing the map · 6 Bowl in phase space · 7 Hamilton's equations · 8 Taylor series · 8-1 Two maps side by side |
| `03_ai_lagrangian.html` | Part ③ The Lagrangian inside AI | 9 SVM dual · 10 Safe RL λ · 11 RLHF penalty for distance |
| `04_ai_hamiltonian.html` | Part ④ The Hamiltonian inside AI | 12 Momentum · 13 HMC, Langevin, diffusion · 14 Shadow prices in backpropagation |
| `05_economics.html` | Part ⑤ The two maps in economics | 15 Solow Golden Rule · 16 Overlapping Generations · 17 Ramsey · 18 Tobin's q Theory |
| `06_quantum.html` | Part ⑥: Quantum (Advanced) | 19 Operators · 20 Variational Principle · 21 Quantum Annealing |
| `07_duel.html` | Part ⑦: Showdown | 22 HNN·LNN · Showdown "Same Ball, Two Maps" (draw) · Comparison Summary |

Fast track: Part 0 → Rooms 1–3 → Rooms 6–7 → Parts ③·④ → Showdown.

## Linked atlases and labs
[Machine Learning Model Atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) (Room 9 SVM) · [Machine Learning Lab 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (Room 11 Transformer, 13 Diffusion, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Neural Network Lab 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Backpropagation Lab](https://adminmrobo.github.io/backprop_lab/) (Room 14) · [Probability Distribution Atlas](https://adminmrobo.github.io/probability_distribution_dictionary/) (Room 13)

## Folder
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Rebuild: `python3 build/make_og.py && python3 build/build.py` · Check: `python3 build/check_numbers.py`

## Places where the source was rewritten
1. @askwhyvalley "Taylor Series" — quadratic tag for e^x "1 + x x x²/2" → 1 + x + x²/2, cubic tag for sin x "x − x²/6" → x − x³/6
2. @askwhyvalley "The Hamiltonian Operator" — symbol box "Hamiltonion" → Hamiltonian
3. matharium "Lagrange Multipliers" — added λ = √2/2 to the example

## Remaining work
- ~~Cover and scene illustrations, 11 images (Genspark)~~ — applied (v1.2)
- Translation (language pack), registration in the ahnboat_lab_cover_status roster, persona evaluation

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="zh"></a>

# 两张地图 — 拉格朗日 vs 哈密顿

把一个球的运动**相减（T − V）**画出来是拉格朗日，**相加（T + V）**画出来是哈密顿。
前一张地图看整条路径，后一张地图看此刻这一瞬间的箭头。从研究室讲解（非专业版）看两张地图在 AI 模型、经济学、量子中的用途。

- 公开网址：https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html
- 所属：「坐标轴上的碗」系列特辑 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- 作者 · 安相善（(株)M-Robo 代表） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过翻译版网址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 篇章结构
| 文件 | 篇 | 房 |
|---|---|---|
| `index.html` | 目录 · 对比卡片一览 | — |
| `00_orientation.html` | 0篇 入门检查 | 碗、上坡箭头、弯曲的复习 + 3道测验题 |
| `01_lagrangian.html` | ①篇 差异的地图 — 拉格朗日 | 1 两种能量 · 2 作用量 · 3 牛顿定律 · 4 拉格朗日乘子 |
| `02_hamiltonian.html` | ②篇 和的地图 — 哈密顿 | 5 换图重画 · 6 相空间的碗 · 7 哈密顿方程 · 8 泰勒展开 · 8-1 两张地图并排 |
| `03_ai_lagrangian.html` | ③篇 AI 中的拉格朗日 | 9 SVM 对偶 · 10 安全强化学习 λ · 11 RLHF 距离罚分 |
| `04_ai_hamiltonian.html` | ④篇 AI 中的哈密顿 | 12 动量 · 13 HMC·朗之万·扩散 · 14 反向传播的影子价格 |
| `05_economics.html` | ⑤篇 经济学的两张地图 | 15 索洛黄金律 · 16 嵌套世代 · 17 拉姆齐 · 18 投资q理论 |
| `06_quantum.html` | ⑥篇 量子（进阶） | 19 算符 · 20 变分原理 · 21 量子退火 |
| `07_duel.html` | ⑦篇 对决 | 22 HNN·LNN · 对决「同一个球，两张地图」（平局）· 比较总览 |

快速路线：0篇 → 房间1~3 → 房间6~7 → ③·④篇 → 对决。

## 相连的图鉴·研究室
[机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/)（房间9 SVM）· [机器学习研究所 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[神经网络图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（房间11 Transformer，13 扩散，14·22 Neural ODE，21 霍普菲尔德·玻尔兹曼）· [神经网络研究所 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[反向传播研究室](https://adminmrobo.github.io/backprop_lab/)（房间14）· [概率分布图鉴](https://adminmrobo.github.io/probability_distribution_dictionary/)（房间13）

## 文件夹
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

重新生成：`python3 build/make_og.py && python3 build/build.py` · 校验：`python3 build/check_numbers.py`

## 与原始资料不同的写法
1. @askwhyvalley「Taylor Series」——e^x 二阶标签 "1 + x x x²/2" → 1 + x + x²/2，sin x 三阶标签 "x − x²/6" → x − x³/6
2. @askwhyvalley「The Hamiltonian Operator」——符号框 "Hamiltonion" → Hamiltonian
3. matharium「Lagrange Multipliers」——示例中补写了 λ = √2/2

## 剩余工作
- ~~封面与场景插图 11 张（Genspark）~~ ——已反映（v1.2）
- 翻译（语言包）、登记到 ahnboat_lab_cover_status 名册、人格评估

角色名称、设定与插图未经版权所有者安相善许可不得使用。

---

<a id="ja"></a>

# 二枚の地図 — ラグランジアン vs ハミルトニアン

一つの玉の動きを**引いて(T − V)**描けばラグランジアン、**足して(T + V)**描けばハミルトニアンです。
前の地図は道全体を見て、後ろの地図は今この瞬間の矢印を見ます。AIモデル・経済学・量子で二つの地図がどこに使われるかを、研究室の解説(非専門家向け)で見ます。

- 公開アドレス: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html
- 所属: 「座標軸の上の器」シリーズ特集 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- 執筆 · アン・サンソン ((株)M-Robo 代表) · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移ります。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 編の構成
| ファイル | 編 | 部屋 |
|---|---|---|
| `index.html` | 目次 · 比較カード一枚 | — |
| `00_orientation.html` | 0編 持ち物チェック | 器・上り矢印・曲がりの復習 + クイズ3問 |
| `01_lagrangian.html` | ①編 差の地図 — ラグランジアン | 1 二種類のエネルギー · 2 作用 · 3 ニュートンの法則 · 4 ラグランジュ乗数 |
| `02_hamiltonian.html` | ②編 和の地図 — ハミルトニアン | 5 地図の描き直し · 6 位相空間の器 · 7 ハミルトンの式 · 8 テイラー · 8-1 二枚の地図を並べる |
| `03_ai_lagrangian.html` | ③編 AIの中のラグランジアン | 9 SVMの双対 · 10 安全強化学習 λ · 11 RLHFの距離罰則 |
| `04_ai_hamiltonian.html` | ④編 AIの中のハミルトニアン | 12 モーメンタム · 13 HMC・ランジュバン・拡散 · 14 逆伝播の影の価格 |
| `05_economics.html` | ⑤編 経済学の二つの地図 | 15 ソロウの黄金律 · 16 世代重なり · 17 ラムゼー · 18 投資 q 理論 |
| `06_quantum.html` | ⑥編 量子（応用） | 19 演算子 · 20 変分原理 · 21 量子アニーリング |
| `07_duel.html` | ⑦編 対決 | 22 HNN・LNN · 対決「同じ球、二つの地図」（引き分け）· 比較の総まとめ |

近道：0編 → 部屋1〜3 → 部屋6〜7 → ③・④編 → 対決。

## つないだ図鑑・研究室
[機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/)（部屋9 SVM）· [機械学習研究所3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[ニューラルネットワーク図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（部屋11 トランスフォーマー、13 拡散、14・22 Neural ODE、21 ホップフィールド・ボルツマン）· [ニューラルネットワーク研究所3D](https://adminmrobo.github.io/ai_in_3d/) ·
[誤差逆伝播法の研究室](https://adminmrobo.github.io/backprop_lab/)（部屋14）· [確率分布図鑑](https://adminmrobo.github.io/probability_distribution_dictionary/)（部屋13）

## フォルダ
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

作り直し：`python3 build/make_og.py && python3 build/build.py` · 検算：`python3 build/check_numbers.py`

## 原典と違えて書いた箇所
1. @askwhyvalley「Taylor Series」— e^x の2次の注記 "1 + x x x²/2" → 1 + x + x²/2、sin x の3次の注記 "x − x²/6" → x − x³/6
2. @askwhyvalley「The Hamiltonian Operator」— 記号ボックスの "Hamiltonion" → Hamiltonian
3. matharium「Lagrange Multipliers」— 例題に λ = √2/2 を加えて記載

## 残りの作業
- ~~表紙・場面の絵11枚（Genspark）~~ — 反映済み（v1.2）
- 翻訳（言語パック）、ahnboat_lab_cover_status の名簿登録、ペルソナ評価

キャラクター名・設定・絵は著作権者の安相善（アン・サンソン）の許諾なく使用できません。

---

<a id="uz"></a>

# Ikki xarita — Lagranjian va Gamiltonian

Bitta zarra harakatini **ayirib (T − V)** chizsak Lagranjian, **qoʻshib (T + V)** chizsak Gamiltonian boʻladi.
Oldingi xarita butun yoʻlni, keyingisi hozirgi lahzaning oʻqini koʻradi. AI modellari, iqtisod va kvantda ikki xarita qayerda ishlatilishini tadqiqotchi sharhida (noyob mutaxassis boʻlmaganlar uchun) koʻrasiz.

- Ochiq manzil: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html
- Qaysi seriyaga kiradi: «Oʻq ustidagi idishlar» maxsus qismi ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta xorijiy tilda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tarjima fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qismlar tuzilishi
| Fayllar | qism | xona |
|---|---|---|
| `index.html` | Mundarija · taqqoslash kartasi | — |
| `00_orientation.html` | 0-qism Asboblarni tekshirish | Idishlar, tik oʻq va egrilik takrori + 3 ta test |
| `01_lagrangian.html` | ①-qism Ayirmalar xaritasi — Lagranjian | 1 ikki energiya · 2 ta'sir · 3 Nyuton qonuni · 4 Lagranj koeffitsiyenti |
| `02_hamiltonian.html` | ②-qism Yigʻindi xaritasi — Gamiltonian | 5 xaritani qayta chizish · 6 faza fazosidagi idish · 7 Gamilton tenglamasi · 8 Teylor · 8-1 ikki xarita yonma-yon |
| `03_ai_lagrangian.html` | ③-qism AI ichidagi Lagranjian | 9 SVM ikkilamchi · 10 xavfsiz mustahkamlovchi oʻrganish λ · 11 RLHF masofa jarimasi |
| `04_ai_hamiltonian.html` | ④-qism AI ichidagi Gamiltonian | 12 moment · 13 HMC·Langevin·diffuziya · 14 teskari tarqalishda soya narxi |
| `05_economics.html` | ⑤-qism Iqtisodning ikki xaritasi | 15 Solou oltin qoidasi · 16 Ustma-ust avlodlar · 17 Ramsey · 18 Investitsiya q nazariyasi |
| `06_quantum.html` | ⑥-qism Kvant (chuqur) | 19 Operatorlar · 20 Variatsion printsip · 21 Kvant qizdirish (annealing) |
| `07_duel.html` | ⑦-qism Bellashuv | 22 HNN va LNN · Bellashuv «Bir shar, ikki xarita» (durang) · Umumiy taqqoslash |

Tez yo'l: 0-qism → 1–3-xonalar → 6–7-xonalar → ③ va ④-qismlar → Bellashuv.

## Ulangan katalog va laboratoriyalar
[Mashinali o'qitish modellari katalogi](https://adminmrobo.github.io/machine_learning_model_atlas/) (9-xona SVM) · [Mashinali o'qitish laboratoriyasi 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Neyron tarmoqlar katalogi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (11-xona Transformer, 13 diffuziya, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Neyron tarmoqlar laboratoriyasi 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Teskari tarqalish laboratoriyasi](https://adminmrobo.github.io/backprop_lab/) (14-xona) · [Ehtimollik taqsimoti katalogi](https://adminmrobo.github.io/probability_distribution_dictionary/) (13-xona)

## Papka
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Qayta yaratish: `python3 build/make_og.py && python3 build/build.py` · Tekshirish: `python3 build/check_numbers.py`

## Asl manbadan farq qilgan joylar
1. @askwhyvalley «Taylor Series» — e^x 2-tartibli belgi "1 + x x x²/2" → 1 + x + x²/2, sin x 3-tartibli belgi "x − x²/6" → x − x³/6
2. @askwhyvalley «The Hamiltonian Operator» — belgi qutisi "Hamiltonion" → Hamiltonian
3. matharium «Lagrange Multipliers» — misolga λ = √2/2 qo'shib yozilgan

## Qolgan ishlar
- ~~Muqova va sahna rasmlari 11 ta (Genspark)~~ — aks ettirildi (v1.2)
- Tarjima (tillar to'plami), ahnboat_lab_cover_status ro'yxatiga kiritish, persona baholash

Qahramon nomlari, sozlamalari va rasmlaridan muallif Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Две карты — Лагранжиан против Гамильтониана

Если нарисовать движение одного мяча через **разность (T − V)**, получится лагранжиан, а через **сумму (T + V)** — гамильтониан.
Первая карта смотрит на весь путь, вторая — на стрелку в этот момент. Где две карты применяются в ИИ, экономике и квантовой механике, разбираем в объяснении лаборатории (для неспециалистов).

- Публичный адрес: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html
- Раздел: спецвыпуск серии «Чаши на осях координат» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Автор · Ан Сан Сун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переводной версии, она открывается сразу.
- Можно дописать к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав частей
| Файлы | Часть | Комната |
|---|---|---|
| `index.html` | Оглавление · сравнительная карта | — |
| `00_orientation.html` | Часть 0 Проверка рюкзака | Повторение чаш, стрелок наклона и изгиба + 3 проверочных вопроса |
| `01_lagrangian.html` | Часть ① Карта разностей — Лагранжиан | 1 Две энергии · 2 Действие · 3 Закон Ньютона · 4 Множители Лагранжа |
| `02_hamiltonian.html` | Часть ② Карта сумм — Гамильтониан | 5 Перерисовка карты · 6 Чаша в фазовом пространстве · 7 Уравнения Гамильтона · 8 Тейлор · 8-1 Две карты рядом |
| `03_ai_lagrangian.html` | Часть ③ Лагранжиан в ИИ | 9 Двойственность SVM · 10 λ безопасного RL · 11 Штраф расстояния RLHF |
| `04_ai_hamiltonian.html` | Часть ④ Гамильтониан в ИИ | 12 Момент · 13 HMC, Ланжевен, диффузия · 14 Теневые цены обратного распространения |
| `05_economics.html` | Часть ⑤ Две карты в экономике | Золотое правило Солоу 15 · Перекрывающиеся поколения 16 · Рамсей 17 · Инвестиционная теория q 18 |
| `06_quantum.html` | Часть ⑥ Квантовая (продвинутая) | Операторы 19 · Вариационный принцип 20 · Квантовый отжиг 21 |
| `07_duel.html` | Часть ⑦ Поединок | HNN·LNN 22 · Поединок «Одинаковый шар, две карты» (ничья) · Итоговое сравнение |

Быстрый путь: Часть 0 → Залы 1–3 → Залы 6–7 → Части ③·④ → Поединок.

## Связанные атласы и лаборатории
[Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) (зал 9 SVM) · [Лаборатория машинного обучения 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Атлас нейронных сетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (зал 11 трансформер, 13 диффузия, 14·22 Neural ODE, 21 Хопфилд·Больцман) · [Лаборатория нейронных сетей 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Лаборатория обратного распространения](https://adminmrobo.github.io/backprop_lab/) (зал 14) · [Атлас распределений вероятностей](https://adminmrobo.github.io/probability_distribution_dictionary/) (зал 13)

## Папка
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Пересборка: `python3 build/make_og.py && python3 build/build.py` · Проверка: `python3 build/check_numbers.py`

## Где текст отличается от первоисточника
1. @askwhyvalley «Taylor Series» — подпись к квадратичному члену e^x "1 + x x x²/2" → 1 + x + x²/2, к кубическому члену sin x "x − x²/6" → x − x³/6
2. @askwhyvalley «The Hamiltonian Operator» — надпись в блоке символов "Hamiltonion" → Hamiltonian
3. matharium «Lagrange Multipliers» — в примере добавлено λ = √2/2

## Оставшиеся дела
- ~~Обложка и 11 сценических иллюстраций (Genspark)~~ — внесено (v1.2)
- Перевод (языковой пакет), регистрация в реестре ahnboat_lab_cover_status, оценка персонажей

Имена персонажей, настройки и иллюстрации не могут быть использованы без разрешения правообладателя Ахн Сансуна.

---

<a id="vi"></a>

# Hai bản đồ — Lagrangian và Hamiltonian

Khi lấy chuyển động của một quả bóng **trừ đi (T − V)** để vẽ ra Lagrangian, và **cộng vào (T + V)** để vẽ ra Hamiltonian.
Bản đồ trước nhìn cả đường đi, bản đồ sau nhìn mũi tên ngay khoảnh khắc này. Ta xem hai bản đồ được dùng ở đâu trong mô hình AI, kinh tế và lượng tử qua phần giải thích của phòng thí nghiệm (bản dành cho người không chuyên).

- Địa chỉ công khai: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html
- Thuộc: đặc biệt của loạt 「Những cái bát trên trục tọa độ」 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: Chọn trong hộp 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: Khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản dịch đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc các phần
| Tệp | Phần | Phòng |
|---|---|---|
| `index.html` | Mục lục · bảng so sánh trên một trang | — |
| `00_orientation.html` | Phần 0 Định hướng | Ôn lại bát, mũi tên dốc, và độ cong + 3 câu hỏi kiểm tra |
| `01_lagrangian.html` | Phần ① Bản đồ hiệu — Lagrangian | 1 Hai loại năng lượng · 2 Tác dụng · 3 Định luật Newton · 4 Nhân tử Lagrange |
| `02_hamiltonian.html` | Phần ② Bản đồ tổng — Hamiltonian | 5 Vẽ lại bản đồ · 6 Bát trong không gian pha · 7 Phương trình Hamilton · 8 Taylor · 8-1 Hai bản đồ cạnh nhau |
| `03_ai_lagrangian.html` | Phần ③ Lagrangian trong AI | 9 Đối ngẫu SVM · 10 λ học tăng cường an toàn · 11 Phạt khoảng cách RLHF |
| `04_ai_hamiltonian.html` | Phần ④ Hamiltonian trong AI | 12 Động lượng · 13 HMC·Langevin·khuếch tán · 14 Giá bóng của lan truyền ngược |
| `05_economics.html` | Phần ⑤ Hai bản đồ của kinh tế học | 15 Quy tắc vàng Solow · 16 Thế hệ chồng lấn · 17 Ramsey · 18 Lý thuyết q đầu tư |
| `06_quantum.html` | Tập ⑥ Lượng tử (nâng cao) | 19 Toán tử · 20 Nguyên lý biến phân · 21 Ủ lượng tử (quantum annealing) |
| `07_duel.html` | Tập ⑦ Đối đầu | 22 HNN·LNN · Đối đầu “Hai bản đồ cho cùng một quả bóng” (hòa) · Tổng kết so sánh |

Lối nhanh: Tập 0 → Phòng 1~3 → Phòng 6~7 → Tập ③·④ → Đối đầu.

## Bộ sưu tập và phòng thí nghiệm liên kết
[Atlas mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) (Phòng 9 SVM) · [Phòng thí nghiệm học máy 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Atlas mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (Phòng 11 Transformer, 13 Khuếch tán, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Phòng thí nghiệm mạng nơ-ron 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Phòng thí nghiệm lan truyền ngược](https://adminmrobo.github.io/backprop_lab/) (Phòng 14) · [Atlas phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/) (Phòng 13)

## Thư mục
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Dựng lại: `python3 build/make_og.py && python3 build/build.py` · Kiểm tra số: `python3 build/check_numbers.py`

## Những chỗ viết khác với nguồn gốc
1. @askwhyvalley 「Taylor Series」 — nhãn bậc 2 của e^x "1 + x x x²/2" → 1 + x + x²/2, nhãn bậc 3 của sin x "x − x²/6" → x − x³/6
2. @askwhyvalley 「The Hamiltonian Operator」 — hộp ký hiệu "Hamiltonion" → Hamiltonian
3. matharium 「Lagrange Multipliers」 — thêm λ = √2/2 vào ví dụ

## Việc còn lại
- ~~Ảnh bìa·ảnh cảnh 11 tấm (Genspark)~~ — đã phản ánh (v1.2)
- Bản dịch (gói ngôn ngữ), đăng ký trong bảng ahnboat_lab_cover_status, đánh giá nhân vật

Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 两张地图 — 拉格朗日 vs 哈密顿

把一个球的运动**相减（T − V）**画出来是拉格朗日，**相加（T + V）**画出来是哈密顿。
前一张地图看整条路径，后一张地图看此刻这一瞬间的箭头。从研究室讲解（非专业版）看两张地图在 AI 模型、经济学、量子中的用途。

- 公开网址：https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html
- 所属：「坐标轴上的碗」系列特辑 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- 作者 · 安相善（(株)M-Robo 代表） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过翻译版网址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 篇章结构
| 文件 | 篇 | 房 |
|---|---|---|
| `index.html` | 目录 · 对比卡片一览 | — |
| `00_orientation.html` | 0篇 入门检查 | 碗、上坡箭头、弯曲的复习 + 3道测验题 |
| `01_lagrangian.html` | ①篇 差异的地图 — 拉格朗日 | 1 两种能量 · 2 作用量 · 3 牛顿定律 · 4 拉格朗日乘子 |
| `02_hamiltonian.html` | ②篇 和的地图 — 哈密顿 | 5 换图重画 · 6 相空间的碗 · 7 哈密顿方程 · 8 泰勒展开 · 8-1 两张地图并排 |
| `03_ai_lagrangian.html` | ③篇 AI 中的拉格朗日 | 9 SVM 对偶 · 10 安全强化学习 λ · 11 RLHF 距离罚分 |
| `04_ai_hamiltonian.html` | ④篇 AI 中的哈密顿 | 12 动量 · 13 HMC·朗之万·扩散 · 14 反向传播的影子价格 |
| `05_economics.html` | ⑤篇 经济学的两张地图 | 15 索洛黄金律 · 16 嵌套世代 · 17 拉姆齐 · 18 投资q理论 |
| `06_quantum.html` | ⑥篇 量子（进阶） | 19 算符 · 20 变分原理 · 21 量子退火 |
| `07_duel.html` | ⑦篇 对决 | 22 HNN·LNN · 对决「同一个球，两张地图」（平局）· 比较总览 |

快速路线：0篇 → 房间1~3 → 房间6~7 → ③·④篇 → 对决。

## 相连的图鉴·研究室
[机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/)（房间9 SVM）· [机器学习研究所 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[神经网络图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（房间11 Transformer，13 扩散，14·22 Neural ODE，21 霍普菲尔德·玻尔兹曼）· [神经网络研究所 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[反向传播研究室](https://adminmrobo.github.io/backprop_lab/)（房间14）· [概率分布图鉴](https://adminmrobo.github.io/probability_distribution_dictionary/)（房间13）

## 文件夹
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

重新生成：`python3 build/make_og.py && python3 build/build.py` · 校验：`python3 build/check_numbers.py`

## 与原始资料不同的写法
1. @askwhyvalley「Taylor Series」——e^x 二阶标签 "1 + x x x²/2" → 1 + x + x²/2，sin x 三阶标签 "x − x²/6" → x − x³/6
2. @askwhyvalley「The Hamiltonian Operator」——符号框 "Hamiltonion" → Hamiltonian
3. matharium「Lagrange Multipliers」——示例中补写了 λ = √2/2

## 剩余工作
- ~~封面与场景插图 11 张（Genspark）~~ ——已反映（v1.2）
- 翻译（语言包）、登记到 ahnboat_lab_cover_status 名册、人格评估

角色名称、设定与插图未经版权所有者安相善许可不得使用。

---

<a id="en"></a>

# Two maps — Lagrangian vs Hamiltonian

When you describe a ball's motion by **subtracting (T − V)**, you get the Lagrangian; by **adding (T + V)**, you get the Hamiltonian.
The first map looks at the whole path; the second looks at the arrow at this very moment. We look at where the two maps are used in AI models, economics, and quantum, in a lab commentary for non-specialists.

- Public address: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html
- Series: "Bowls on a Coordinate Axis" special ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and in six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. If you come in through a translated address, it opens as is.
- Append `?lang=en` (and so on) to the address to open directly in that language.
- Translated files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure of the parts
| Files | Part | Room |
|---|---|---|
| `index.html` | Index · comparison card on one page | — |
| `00_orientation.html` | Part 0 Orientation check | Review of bowls, uphill arrows, and curvature + 3 quiz questions |
| `01_lagrangian.html` | Part ① The map of differences — Lagrangian | 1 Two energies · 2 Action · 3 Newton's law · 4 Lagrange multipliers |
| `02_hamiltonian.html` | Part ② The map of sums — Hamiltonian | 5 Redrawing the map · 6 Bowl in phase space · 7 Hamilton's equations · 8 Taylor series · 8-1 Two maps side by side |
| `03_ai_lagrangian.html` | Part ③ The Lagrangian inside AI | 9 SVM dual · 10 Safe RL λ · 11 RLHF penalty for distance |
| `04_ai_hamiltonian.html` | Part ④ The Hamiltonian inside AI | 12 Momentum · 13 HMC, Langevin, diffusion · 14 Shadow prices in backpropagation |
| `05_economics.html` | Part ⑤ The two maps in economics | 15 Solow Golden Rule · 16 Overlapping Generations · 17 Ramsey · 18 Tobin's q Theory |
| `06_quantum.html` | Part ⑥: Quantum (Advanced) | 19 Operators · 20 Variational Principle · 21 Quantum Annealing |
| `07_duel.html` | Part ⑦: Showdown | 22 HNN·LNN · Showdown "Same Ball, Two Maps" (draw) · Comparison Summary |

Fast track: Part 0 → Rooms 1–3 → Rooms 6–7 → Parts ③·④ → Showdown.

## Linked atlases and labs
[Machine Learning Model Atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) (Room 9 SVM) · [Machine Learning Lab 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (Room 11 Transformer, 13 Diffusion, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Neural Network Lab 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Backpropagation Lab](https://adminmrobo.github.io/backprop_lab/) (Room 14) · [Probability Distribution Atlas](https://adminmrobo.github.io/probability_distribution_dictionary/) (Room 13)

## Folder
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Rebuild: `python3 build/make_og.py && python3 build/build.py` · Check: `python3 build/check_numbers.py`

## Places where the source was rewritten
1. @askwhyvalley "Taylor Series" — quadratic tag for e^x "1 + x x x²/2" → 1 + x + x²/2, cubic tag for sin x "x − x²/6" → x − x³/6
2. @askwhyvalley "The Hamiltonian Operator" — symbol box "Hamiltonion" → Hamiltonian
3. matharium "Lagrange Multipliers" — added λ = √2/2 to the example

## Remaining work
- ~~Cover and scene illustrations, 11 images (Genspark)~~ — applied (v1.2)
- Translation (language pack), registration in the ahnboat_lab_cover_status roster, persona evaluation

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="zh"></a>

# 两张地图 — 拉格朗日 vs 哈密顿

把一个球的运动**相减（T − V）**画出来是拉格朗日，**相加（T + V）**画出来是哈密顿。
前一张地图看整条路径，后一张地图看此刻这一瞬间的箭头。从研究室讲解（非专业版）看两张地图在 AI 模型、经济学、量子中的用途。

- 公开网址：https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html
- 所属：「坐标轴上的碗」系列特辑 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- 作者 · 安相善（(株)M-Robo 代表） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过翻译版网址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 篇章结构
| 文件 | 篇 | 房 |
|---|---|---|
| `index.html` | 目录 · 对比卡片一览 | — |
| `00_orientation.html` | 0篇 入门检查 | 碗、上坡箭头、弯曲的复习 + 3道测验题 |
| `01_lagrangian.html` | ①篇 差异的地图 — 拉格朗日 | 1 两种能量 · 2 作用量 · 3 牛顿定律 · 4 拉格朗日乘子 |
| `02_hamiltonian.html` | ②篇 和的地图 — 哈密顿 | 5 换图重画 · 6 相空间的碗 · 7 哈密顿方程 · 8 泰勒展开 · 8-1 两张地图并排 |
| `03_ai_lagrangian.html` | ③篇 AI 中的拉格朗日 | 9 SVM 对偶 · 10 安全强化学习 λ · 11 RLHF 距离罚分 |
| `04_ai_hamiltonian.html` | ④篇 AI 中的哈密顿 | 12 动量 · 13 HMC·朗之万·扩散 · 14 反向传播的影子价格 |
| `05_economics.html` | ⑤篇 经济学的两张地图 | 15 索洛黄金律 · 16 嵌套世代 · 17 拉姆齐 · 18 投资q理论 |
| `06_quantum.html` | ⑥篇 量子（进阶） | 19 算符 · 20 变分原理 · 21 量子退火 |
| `07_duel.html` | ⑦篇 对决 | 22 HNN·LNN · 对决「同一个球，两张地图」（平局）· 比较总览 |

快速路线：0篇 → 房间1~3 → 房间6~7 → ③·④篇 → 对决。

## 相连的图鉴·研究室
[机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/)（房间9 SVM）· [机器学习研究所 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[神经网络图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（房间11 Transformer，13 扩散，14·22 Neural ODE，21 霍普菲尔德·玻尔兹曼）· [神经网络研究所 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[反向传播研究室](https://adminmrobo.github.io/backprop_lab/)（房间14）· [概率分布图鉴](https://adminmrobo.github.io/probability_distribution_dictionary/)（房间13）

## 文件夹
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

重新生成：`python3 build/make_og.py && python3 build/build.py` · 校验：`python3 build/check_numbers.py`

## 与原始资料不同的写法
1. @askwhyvalley「Taylor Series」——e^x 二阶标签 "1 + x x x²/2" → 1 + x + x²/2，sin x 三阶标签 "x − x²/6" → x − x³/6
2. @askwhyvalley「The Hamiltonian Operator」——符号框 "Hamiltonion" → Hamiltonian
3. matharium「Lagrange Multipliers」——示例中补写了 λ = √2/2

## 剩余工作
- ~~封面与场景插图 11 张（Genspark）~~ ——已反映（v1.2）
- 翻译（语言包）、登记到 ahnboat_lab_cover_status 名册、人格评估

角色名称、设定与插图未经版权所有者安相善许可不得使用。

---

<a id="ja"></a>

# 二枚の地図 — ラグランジアン vs ハミルトニアン

一つの玉の動きを**引いて(T − V)**描けばラグランジアン、**足して(T + V)**描けばハミルトニアンです。
前の地図は道全体を見て、後ろの地図は今この瞬間の矢印を見ます。AIモデル・経済学・量子で二つの地図がどこに使われるかを、研究室の解説(非専門家向け)で見ます。

- 公開アドレス: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html
- 所属: 「座標軸の上の器」シリーズ特集 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- 執筆 · アン・サンソン ((株)M-Robo 代表) · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移ります。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 編の構成
| ファイル | 編 | 部屋 |
|---|---|---|
| `index.html` | 目次 · 比較カード一枚 | — |
| `00_orientation.html` | 0編 持ち物チェック | 器・上り矢印・曲がりの復習 + クイズ3問 |
| `01_lagrangian.html` | ①編 差の地図 — ラグランジアン | 1 二種類のエネルギー · 2 作用 · 3 ニュートンの法則 · 4 ラグランジュ乗数 |
| `02_hamiltonian.html` | ②編 和の地図 — ハミルトニアン | 5 地図の描き直し · 6 位相空間の器 · 7 ハミルトンの式 · 8 テイラー · 8-1 二枚の地図を並べる |
| `03_ai_lagrangian.html` | ③編 AIの中のラグランジアン | 9 SVMの双対 · 10 安全強化学習 λ · 11 RLHFの距離罰則 |
| `04_ai_hamiltonian.html` | ④編 AIの中のハミルトニアン | 12 モーメンタム · 13 HMC・ランジュバン・拡散 · 14 逆伝播の影の価格 |
| `05_economics.html` | ⑤編 経済学の二つの地図 | 15 ソロウの黄金律 · 16 世代重なり · 17 ラムゼー · 18 投資 q 理論 |
| `06_quantum.html` | ⑥編 量子（応用） | 19 演算子 · 20 変分原理 · 21 量子アニーリング |
| `07_duel.html` | ⑦編 対決 | 22 HNN・LNN · 対決「同じ球、二つの地図」（引き分け）· 比較の総まとめ |

近道：0編 → 部屋1〜3 → 部屋6〜7 → ③・④編 → 対決。

## つないだ図鑑・研究室
[機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/)（部屋9 SVM）· [機械学習研究所3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[ニューラルネットワーク図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（部屋11 トランスフォーマー、13 拡散、14・22 Neural ODE、21 ホップフィールド・ボルツマン）· [ニューラルネットワーク研究所3D](https://adminmrobo.github.io/ai_in_3d/) ·
[誤差逆伝播法の研究室](https://adminmrobo.github.io/backprop_lab/)（部屋14）· [確率分布図鑑](https://adminmrobo.github.io/probability_distribution_dictionary/)（部屋13）

## フォルダ
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

作り直し：`python3 build/make_og.py && python3 build/build.py` · 検算：`python3 build/check_numbers.py`

## 原典と違えて書いた箇所
1. @askwhyvalley「Taylor Series」— e^x の2次の注記 "1 + x x x²/2" → 1 + x + x²/2、sin x の3次の注記 "x − x²/6" → x − x³/6
2. @askwhyvalley「The Hamiltonian Operator」— 記号ボックスの "Hamiltonion" → Hamiltonian
3. matharium「Lagrange Multipliers」— 例題に λ = √2/2 を加えて記載

## 残りの作業
- ~~表紙・場面の絵11枚（Genspark）~~ — 反映済み（v1.2）
- 翻訳（言語パック）、ahnboat_lab_cover_status の名簿登録、ペルソナ評価

キャラクター名・設定・絵は著作権者の安相善（アン・サンソン）の許諾なく使用できません。

---

<a id="uz"></a>

# Ikki xarita — Lagranjian va Gamiltonian

Bitta zarra harakatini **ayirib (T − V)** chizsak Lagranjian, **qoʻshib (T + V)** chizsak Gamiltonian boʻladi.
Oldingi xarita butun yoʻlni, keyingisi hozirgi lahzaning oʻqini koʻradi. AI modellari, iqtisod va kvantda ikki xarita qayerda ishlatilishini tadqiqotchi sharhida (noyob mutaxassis boʻlmaganlar uchun) koʻrasiz.

- Ochiq manzil: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html
- Qaysi seriyaga kiradi: «Oʻq ustidagi idishlar» maxsus qismi ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta xorijiy tilda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tarjima fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qismlar tuzilishi
| Fayllar | qism | xona |
|---|---|---|
| `index.html` | Mundarija · taqqoslash kartasi | — |
| `00_orientation.html` | 0-qism Asboblarni tekshirish | Idishlar, tik oʻq va egrilik takrori + 3 ta test |
| `01_lagrangian.html` | ①-qism Ayirmalar xaritasi — Lagranjian | 1 ikki energiya · 2 ta'sir · 3 Nyuton qonuni · 4 Lagranj koeffitsiyenti |
| `02_hamiltonian.html` | ②-qism Yigʻindi xaritasi — Gamiltonian | 5 xaritani qayta chizish · 6 faza fazosidagi idish · 7 Gamilton tenglamasi · 8 Teylor · 8-1 ikki xarita yonma-yon |
| `03_ai_lagrangian.html` | ③-qism AI ichidagi Lagranjian | 9 SVM ikkilamchi · 10 xavfsiz mustahkamlovchi oʻrganish λ · 11 RLHF masofa jarimasi |
| `04_ai_hamiltonian.html` | ④-qism AI ichidagi Gamiltonian | 12 moment · 13 HMC·Langevin·diffuziya · 14 teskari tarqalishda soya narxi |
| `05_economics.html` | ⑤-qism Iqtisodning ikki xaritasi | 15 Solou oltin qoidasi · 16 Ustma-ust avlodlar · 17 Ramsey · 18 Investitsiya q nazariyasi |
| `06_quantum.html` | ⑥-qism Kvant (chuqur) | 19 Operatorlar · 20 Variatsion printsip · 21 Kvant qizdirish (annealing) |
| `07_duel.html` | ⑦-qism Bellashuv | 22 HNN va LNN · Bellashuv «Bir shar, ikki xarita» (durang) · Umumiy taqqoslash |

Tez yo'l: 0-qism → 1–3-xonalar → 6–7-xonalar → ③ va ④-qismlar → Bellashuv.

## Ulangan katalog va laboratoriyalar
[Mashinali o'qitish modellari katalogi](https://adminmrobo.github.io/machine_learning_model_atlas/) (9-xona SVM) · [Mashinali o'qitish laboratoriyasi 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Neyron tarmoqlar katalogi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (11-xona Transformer, 13 diffuziya, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Neyron tarmoqlar laboratoriyasi 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Teskari tarqalish laboratoriyasi](https://adminmrobo.github.io/backprop_lab/) (14-xona) · [Ehtimollik taqsimoti katalogi](https://adminmrobo.github.io/probability_distribution_dictionary/) (13-xona)

## Papka
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Qayta yaratish: `python3 build/make_og.py && python3 build/build.py` · Tekshirish: `python3 build/check_numbers.py`

## Asl manbadan farq qilgan joylar
1. @askwhyvalley «Taylor Series» — e^x 2-tartibli belgi "1 + x x x²/2" → 1 + x + x²/2, sin x 3-tartibli belgi "x − x²/6" → x − x³/6
2. @askwhyvalley «The Hamiltonian Operator» — belgi qutisi "Hamiltonion" → Hamiltonian
3. matharium «Lagrange Multipliers» — misolga λ = √2/2 qo'shib yozilgan

## Qolgan ishlar
- ~~Muqova va sahna rasmlari 11 ta (Genspark)~~ — aks ettirildi (v1.2)
- Tarjima (tillar to'plami), ahnboat_lab_cover_status ro'yxatiga kiritish, persona baholash

Qahramon nomlari, sozlamalari va rasmlaridan muallif Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Две карты — Лагранжиан против Гамильтониана

Если нарисовать движение одного мяча через **разность (T − V)**, получится лагранжиан, а через **сумму (T + V)** — гамильтониан.
Первая карта смотрит на весь путь, вторая — на стрелку в этот момент. Где две карты применяются в ИИ, экономике и квантовой механике, разбираем в объяснении лаборатории (для неспециалистов).

- Публичный адрес: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html
- Раздел: спецвыпуск серии «Чаши на осях координат» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Автор · Ан Сан Сун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переводной версии, она открывается сразу.
- Можно дописать к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав частей
| Файлы | Часть | Комната |
|---|---|---|
| `index.html` | Оглавление · сравнительная карта | — |
| `00_orientation.html` | Часть 0 Проверка рюкзака | Повторение чаш, стрелок наклона и изгиба + 3 проверочных вопроса |
| `01_lagrangian.html` | Часть ① Карта разностей — Лагранжиан | 1 Две энергии · 2 Действие · 3 Закон Ньютона · 4 Множители Лагранжа |
| `02_hamiltonian.html` | Часть ② Карта сумм — Гамильтониан | 5 Перерисовка карты · 6 Чаша в фазовом пространстве · 7 Уравнения Гамильтона · 8 Тейлор · 8-1 Две карты рядом |
| `03_ai_lagrangian.html` | Часть ③ Лагранжиан в ИИ | 9 Двойственность SVM · 10 λ безопасного RL · 11 Штраф расстояния RLHF |
| `04_ai_hamiltonian.html` | Часть ④ Гамильтониан в ИИ | 12 Момент · 13 HMC, Ланжевен, диффузия · 14 Теневые цены обратного распространения |
| `05_economics.html` | Часть ⑤ Две карты в экономике | Золотое правило Солоу 15 · Перекрывающиеся поколения 16 · Рамсей 17 · Инвестиционная теория q 18 |
| `06_quantum.html` | Часть ⑥ Квантовая (продвинутая) | Операторы 19 · Вариационный принцип 20 · Квантовый отжиг 21 |
| `07_duel.html` | Часть ⑦ Поединок | HNN·LNN 22 · Поединок «Одинаковый шар, две карты» (ничья) · Итоговое сравнение |

Быстрый путь: Часть 0 → Залы 1–3 → Залы 6–7 → Части ③·④ → Поединок.

## Связанные атласы и лаборатории
[Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) (зал 9 SVM) · [Лаборатория машинного обучения 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Атлас нейронных сетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (зал 11 трансформер, 13 диффузия, 14·22 Neural ODE, 21 Хопфилд·Больцман) · [Лаборатория нейронных сетей 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Лаборатория обратного распространения](https://adminmrobo.github.io/backprop_lab/) (зал 14) · [Атлас распределений вероятностей](https://adminmrobo.github.io/probability_distribution_dictionary/) (зал 13)

## Папка
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Пересборка: `python3 build/make_og.py && python3 build/build.py` · Проверка: `python3 build/check_numbers.py`

## Где текст отличается от первоисточника
1. @askwhyvalley «Taylor Series» — подпись к квадратичному члену e^x "1 + x x x²/2" → 1 + x + x²/2, к кубическому члену sin x "x − x²/6" → x − x³/6
2. @askwhyvalley «The Hamiltonian Operator» — надпись в блоке символов "Hamiltonion" → Hamiltonian
3. matharium «Lagrange Multipliers» — в примере добавлено λ = √2/2

## Оставшиеся дела
- ~~Обложка и 11 сценических иллюстраций (Genspark)~~ — внесено (v1.2)
- Перевод (языковой пакет), регистрация в реестре ahnboat_lab_cover_status, оценка персонажей

Имена персонажей, настройки и иллюстрации не могут быть использованы без разрешения правообладателя Ахн Сансуна.

---

<a id="vi"></a>

# Hai bản đồ — Lagrangian và Hamiltonian

Khi lấy chuyển động của một quả bóng **trừ đi (T − V)** để vẽ ra Lagrangian, và **cộng vào (T + V)** để vẽ ra Hamiltonian.
Bản đồ trước nhìn cả đường đi, bản đồ sau nhìn mũi tên ngay khoảnh khắc này. Ta xem hai bản đồ được dùng ở đâu trong mô hình AI, kinh tế và lượng tử qua phần giải thích của phòng thí nghiệm (bản dành cho người không chuyên).

- Địa chỉ công khai: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html
- Thuộc: đặc biệt của loạt 「Những cái bát trên trục tọa độ」 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: Chọn trong hộp 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: Khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản dịch đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc các phần
| Tệp | Phần | Phòng |
|---|---|---|
| `index.html` | Mục lục · bảng so sánh trên một trang | — |
| `00_orientation.html` | Phần 0 Định hướng | Ôn lại bát, mũi tên dốc, và độ cong + 3 câu hỏi kiểm tra |
| `01_lagrangian.html` | Phần ① Bản đồ hiệu — Lagrangian | 1 Hai loại năng lượng · 2 Tác dụng · 3 Định luật Newton · 4 Nhân tử Lagrange |
| `02_hamiltonian.html` | Phần ② Bản đồ tổng — Hamiltonian | 5 Vẽ lại bản đồ · 6 Bát trong không gian pha · 7 Phương trình Hamilton · 8 Taylor · 8-1 Hai bản đồ cạnh nhau |
| `03_ai_lagrangian.html` | Phần ③ Lagrangian trong AI | 9 Đối ngẫu SVM · 10 λ học tăng cường an toàn · 11 Phạt khoảng cách RLHF |
| `04_ai_hamiltonian.html` | Phần ④ Hamiltonian trong AI | 12 Động lượng · 13 HMC·Langevin·khuếch tán · 14 Giá bóng của lan truyền ngược |
| `05_economics.html` | Phần ⑤ Hai bản đồ của kinh tế học | 15 Quy tắc vàng Solow · 16 Thế hệ chồng lấn · 17 Ramsey · 18 Lý thuyết q đầu tư |
| `06_quantum.html` | Tập ⑥ Lượng tử (nâng cao) | 19 Toán tử · 20 Nguyên lý biến phân · 21 Ủ lượng tử (quantum annealing) |
| `07_duel.html` | Tập ⑦ Đối đầu | 22 HNN·LNN · Đối đầu “Hai bản đồ cho cùng một quả bóng” (hòa) · Tổng kết so sánh |

Lối nhanh: Tập 0 → Phòng 1~3 → Phòng 6~7 → Tập ③·④ → Đối đầu.

## Bộ sưu tập và phòng thí nghiệm liên kết
[Atlas mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) (Phòng 9 SVM) · [Phòng thí nghiệm học máy 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Atlas mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (Phòng 11 Transformer, 13 Khuếch tán, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Phòng thí nghiệm mạng nơ-ron 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Phòng thí nghiệm lan truyền ngược](https://adminmrobo.github.io/backprop_lab/) (Phòng 14) · [Atlas phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/) (Phòng 13)

## Thư mục
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Dựng lại: `python3 build/make_og.py && python3 build/build.py` · Kiểm tra số: `python3 build/check_numbers.py`

## Những chỗ viết khác với nguồn gốc
1. @askwhyvalley 「Taylor Series」 — nhãn bậc 2 của e^x "1 + x x x²/2" → 1 + x + x²/2, nhãn bậc 3 của sin x "x − x²/6" → x − x³/6
2. @askwhyvalley 「The Hamiltonian Operator」 — hộp ký hiệu "Hamiltonion" → Hamiltonian
3. matharium 「Lagrange Multipliers」 — thêm λ = √2/2 vào ví dụ

## Việc còn lại
- ~~Ảnh bìa·ảnh cảnh 11 tấm (Genspark)~~ — đã phản ánh (v1.2)
- Bản dịch (gói ngôn ngữ), đăng ký trong bảng ahnboat_lab_cover_status, đánh giá nhân vật

Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 二枚の地図 — ラグランジアン vs ハミルトニアン

一つの玉の動きを**引いて(T − V)**描けばラグランジアン、**足して(T + V)**描けばハミルトニアンです。
前の地図は道全体を見て、後ろの地図は今この瞬間の矢印を見ます。AIモデル・経済学・量子で二つの地図がどこに使われるかを、研究室の解説(非専門家向け)で見ます。

- 公開アドレス: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html
- 所属: 「座標軸の上の器」シリーズ特集 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- 執筆 · アン・サンソン ((株)M-Robo 代表) · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移ります。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 編の構成
| ファイル | 編 | 部屋 |
|---|---|---|
| `index.html` | 目次 · 比較カード一枚 | — |
| `00_orientation.html` | 0編 持ち物チェック | 器・上り矢印・曲がりの復習 + クイズ3問 |
| `01_lagrangian.html` | ①編 差の地図 — ラグランジアン | 1 二種類のエネルギー · 2 作用 · 3 ニュートンの法則 · 4 ラグランジュ乗数 |
| `02_hamiltonian.html` | ②編 和の地図 — ハミルトニアン | 5 地図の描き直し · 6 位相空間の器 · 7 ハミルトンの式 · 8 テイラー · 8-1 二枚の地図を並べる |
| `03_ai_lagrangian.html` | ③編 AIの中のラグランジアン | 9 SVMの双対 · 10 安全強化学習 λ · 11 RLHFの距離罰則 |
| `04_ai_hamiltonian.html` | ④編 AIの中のハミルトニアン | 12 モーメンタム · 13 HMC・ランジュバン・拡散 · 14 逆伝播の影の価格 |
| `05_economics.html` | ⑤編 経済学の二つの地図 | 15 ソロウの黄金律 · 16 世代重なり · 17 ラムゼー · 18 投資 q 理論 |
| `06_quantum.html` | ⑥編 量子（応用） | 19 演算子 · 20 変分原理 · 21 量子アニーリング |
| `07_duel.html` | ⑦編 対決 | 22 HNN・LNN · 対決「同じ球、二つの地図」（引き分け）· 比較の総まとめ |

近道：0編 → 部屋1〜3 → 部屋6〜7 → ③・④編 → 対決。

## つないだ図鑑・研究室
[機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/)（部屋9 SVM）· [機械学習研究所3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[ニューラルネットワーク図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（部屋11 トランスフォーマー、13 拡散、14・22 Neural ODE、21 ホップフィールド・ボルツマン）· [ニューラルネットワーク研究所3D](https://adminmrobo.github.io/ai_in_3d/) ·
[誤差逆伝播法の研究室](https://adminmrobo.github.io/backprop_lab/)（部屋14）· [確率分布図鑑](https://adminmrobo.github.io/probability_distribution_dictionary/)（部屋13）

## フォルダ
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

作り直し：`python3 build/make_og.py && python3 build/build.py` · 検算：`python3 build/check_numbers.py`

## 原典と違えて書いた箇所
1. @askwhyvalley「Taylor Series」— e^x の2次の注記 "1 + x x x²/2" → 1 + x + x²/2、sin x の3次の注記 "x − x²/6" → x − x³/6
2. @askwhyvalley「The Hamiltonian Operator」— 記号ボックスの "Hamiltonion" → Hamiltonian
3. matharium「Lagrange Multipliers」— 例題に λ = √2/2 を加えて記載

## 残りの作業
- ~~表紙・場面の絵11枚（Genspark）~~ — 反映済み（v1.2）
- 翻訳（言語パック）、ahnboat_lab_cover_status の名簿登録、ペルソナ評価

キャラクター名・設定・絵は著作権者の安相善（アン・サンソン）の許諾なく使用できません。

---

<a id="en"></a>

# Two maps — Lagrangian vs Hamiltonian

When you describe a ball's motion by **subtracting (T − V)**, you get the Lagrangian; by **adding (T + V)**, you get the Hamiltonian.
The first map looks at the whole path; the second looks at the arrow at this very moment. We look at where the two maps are used in AI models, economics, and quantum, in a lab commentary for non-specialists.

- Public address: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html
- Series: "Bowls on a Coordinate Axis" special ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and in six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. If you come in through a translated address, it opens as is.
- Append `?lang=en` (and so on) to the address to open directly in that language.
- Translated files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure of the parts
| Files | Part | Room |
|---|---|---|
| `index.html` | Index · comparison card on one page | — |
| `00_orientation.html` | Part 0 Orientation check | Review of bowls, uphill arrows, and curvature + 3 quiz questions |
| `01_lagrangian.html` | Part ① The map of differences — Lagrangian | 1 Two energies · 2 Action · 3 Newton's law · 4 Lagrange multipliers |
| `02_hamiltonian.html` | Part ② The map of sums — Hamiltonian | 5 Redrawing the map · 6 Bowl in phase space · 7 Hamilton's equations · 8 Taylor series · 8-1 Two maps side by side |
| `03_ai_lagrangian.html` | Part ③ The Lagrangian inside AI | 9 SVM dual · 10 Safe RL λ · 11 RLHF penalty for distance |
| `04_ai_hamiltonian.html` | Part ④ The Hamiltonian inside AI | 12 Momentum · 13 HMC, Langevin, diffusion · 14 Shadow prices in backpropagation |
| `05_economics.html` | Part ⑤ The two maps in economics | 15 Solow Golden Rule · 16 Overlapping Generations · 17 Ramsey · 18 Tobin's q Theory |
| `06_quantum.html` | Part ⑥: Quantum (Advanced) | 19 Operators · 20 Variational Principle · 21 Quantum Annealing |
| `07_duel.html` | Part ⑦: Showdown | 22 HNN·LNN · Showdown "Same Ball, Two Maps" (draw) · Comparison Summary |

Fast track: Part 0 → Rooms 1–3 → Rooms 6–7 → Parts ③·④ → Showdown.

## Linked atlases and labs
[Machine Learning Model Atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) (Room 9 SVM) · [Machine Learning Lab 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (Room 11 Transformer, 13 Diffusion, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Neural Network Lab 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Backpropagation Lab](https://adminmrobo.github.io/backprop_lab/) (Room 14) · [Probability Distribution Atlas](https://adminmrobo.github.io/probability_distribution_dictionary/) (Room 13)

## Folder
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Rebuild: `python3 build/make_og.py && python3 build/build.py` · Check: `python3 build/check_numbers.py`

## Places where the source was rewritten
1. @askwhyvalley "Taylor Series" — quadratic tag for e^x "1 + x x x²/2" → 1 + x + x²/2, cubic tag for sin x "x − x²/6" → x − x³/6
2. @askwhyvalley "The Hamiltonian Operator" — symbol box "Hamiltonion" → Hamiltonian
3. matharium "Lagrange Multipliers" — added λ = √2/2 to the example

## Remaining work
- ~~Cover and scene illustrations, 11 images (Genspark)~~ — applied (v1.2)
- Translation (language pack), registration in the ahnboat_lab_cover_status roster, persona evaluation

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="zh"></a>

# 两张地图 — 拉格朗日 vs 哈密顿

把一个球的运动**相减（T − V）**画出来是拉格朗日，**相加（T + V）**画出来是哈密顿。
前一张地图看整条路径，后一张地图看此刻这一瞬间的箭头。从研究室讲解（非专业版）看两张地图在 AI 模型、经济学、量子中的用途。

- 公开网址：https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html
- 所属：「坐标轴上的碗」系列特辑 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- 作者 · 安相善（(株)M-Robo 代表） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过翻译版网址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 篇章结构
| 文件 | 篇 | 房 |
|---|---|---|
| `index.html` | 目录 · 对比卡片一览 | — |
| `00_orientation.html` | 0篇 入门检查 | 碗、上坡箭头、弯曲的复习 + 3道测验题 |
| `01_lagrangian.html` | ①篇 差异的地图 — 拉格朗日 | 1 两种能量 · 2 作用量 · 3 牛顿定律 · 4 拉格朗日乘子 |
| `02_hamiltonian.html` | ②篇 和的地图 — 哈密顿 | 5 换图重画 · 6 相空间的碗 · 7 哈密顿方程 · 8 泰勒展开 · 8-1 两张地图并排 |
| `03_ai_lagrangian.html` | ③篇 AI 中的拉格朗日 | 9 SVM 对偶 · 10 安全强化学习 λ · 11 RLHF 距离罚分 |
| `04_ai_hamiltonian.html` | ④篇 AI 中的哈密顿 | 12 动量 · 13 HMC·朗之万·扩散 · 14 反向传播的影子价格 |
| `05_economics.html` | ⑤篇 经济学的两张地图 | 15 索洛黄金律 · 16 嵌套世代 · 17 拉姆齐 · 18 投资q理论 |
| `06_quantum.html` | ⑥篇 量子（进阶） | 19 算符 · 20 变分原理 · 21 量子退火 |
| `07_duel.html` | ⑦篇 对决 | 22 HNN·LNN · 对决「同一个球，两张地图」（平局）· 比较总览 |

快速路线：0篇 → 房间1~3 → 房间6~7 → ③·④篇 → 对决。

## 相连的图鉴·研究室
[机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/)（房间9 SVM）· [机器学习研究所 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[神经网络图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（房间11 Transformer，13 扩散，14·22 Neural ODE，21 霍普菲尔德·玻尔兹曼）· [神经网络研究所 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[反向传播研究室](https://adminmrobo.github.io/backprop_lab/)（房间14）· [概率分布图鉴](https://adminmrobo.github.io/probability_distribution_dictionary/)（房间13）

## 文件夹
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

重新生成：`python3 build/make_og.py && python3 build/build.py` · 校验：`python3 build/check_numbers.py`

## 与原始资料不同的写法
1. @askwhyvalley「Taylor Series」——e^x 二阶标签 "1 + x x x²/2" → 1 + x + x²/2，sin x 三阶标签 "x − x²/6" → x − x³/6
2. @askwhyvalley「The Hamiltonian Operator」——符号框 "Hamiltonion" → Hamiltonian
3. matharium「Lagrange Multipliers」——示例中补写了 λ = √2/2

## 剩余工作
- ~~封面与场景插图 11 张（Genspark）~~ ——已反映（v1.2）
- 翻译（语言包）、登记到 ahnboat_lab_cover_status 名册、人格评估

角色名称、设定与插图未经版权所有者安相善许可不得使用。

---

<a id="ja"></a>

# 二枚の地図 — ラグランジアン vs ハミルトニアン

一つの玉の動きを**引いて(T − V)**描けばラグランジアン、**足して(T + V)**描けばハミルトニアンです。
前の地図は道全体を見て、後ろの地図は今この瞬間の矢印を見ます。AIモデル・経済学・量子で二つの地図がどこに使われるかを、研究室の解説(非専門家向け)で見ます。

- 公開アドレス: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html
- 所属: 「座標軸の上の器」シリーズ特集 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- 執筆 · アン・サンソン ((株)M-Robo 代表) · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移ります。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 編の構成
| ファイル | 編 | 部屋 |
|---|---|---|
| `index.html` | 目次 · 比較カード一枚 | — |
| `00_orientation.html` | 0編 持ち物チェック | 器・上り矢印・曲がりの復習 + クイズ3問 |
| `01_lagrangian.html` | ①編 差の地図 — ラグランジアン | 1 二種類のエネルギー · 2 作用 · 3 ニュートンの法則 · 4 ラグランジュ乗数 |
| `02_hamiltonian.html` | ②編 和の地図 — ハミルトニアン | 5 地図の描き直し · 6 位相空間の器 · 7 ハミルトンの式 · 8 テイラー · 8-1 二枚の地図を並べる |
| `03_ai_lagrangian.html` | ③編 AIの中のラグランジアン | 9 SVMの双対 · 10 安全強化学習 λ · 11 RLHFの距離罰則 |
| `04_ai_hamiltonian.html` | ④編 AIの中のハミルトニアン | 12 モーメンタム · 13 HMC・ランジュバン・拡散 · 14 逆伝播の影の価格 |
| `05_economics.html` | ⑤編 経済学の二つの地図 | 15 ソロウの黄金律 · 16 世代重なり · 17 ラムゼー · 18 投資 q 理論 |
| `06_quantum.html` | ⑥編 量子（応用） | 19 演算子 · 20 変分原理 · 21 量子アニーリング |
| `07_duel.html` | ⑦編 対決 | 22 HNN・LNN · 対決「同じ球、二つの地図」（引き分け）· 比較の総まとめ |

近道：0編 → 部屋1〜3 → 部屋6〜7 → ③・④編 → 対決。

## つないだ図鑑・研究室
[機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/)（部屋9 SVM）· [機械学習研究所3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[ニューラルネットワーク図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（部屋11 トランスフォーマー、13 拡散、14・22 Neural ODE、21 ホップフィールド・ボルツマン）· [ニューラルネットワーク研究所3D](https://adminmrobo.github.io/ai_in_3d/) ·
[誤差逆伝播法の研究室](https://adminmrobo.github.io/backprop_lab/)（部屋14）· [確率分布図鑑](https://adminmrobo.github.io/probability_distribution_dictionary/)（部屋13）

## フォルダ
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

作り直し：`python3 build/make_og.py && python3 build/build.py` · 検算：`python3 build/check_numbers.py`

## 原典と違えて書いた箇所
1. @askwhyvalley「Taylor Series」— e^x の2次の注記 "1 + x x x²/2" → 1 + x + x²/2、sin x の3次の注記 "x − x²/6" → x − x³/6
2. @askwhyvalley「The Hamiltonian Operator」— 記号ボックスの "Hamiltonion" → Hamiltonian
3. matharium「Lagrange Multipliers」— 例題に λ = √2/2 を加えて記載

## 残りの作業
- ~~表紙・場面の絵11枚（Genspark）~~ — 反映済み（v1.2）
- 翻訳（言語パック）、ahnboat_lab_cover_status の名簿登録、ペルソナ評価

キャラクター名・設定・絵は著作権者の安相善（アン・サンソン）の許諾なく使用できません。

---

<a id="uz"></a>

# Ikki xarita — Lagranjian va Gamiltonian

Bitta zarra harakatini **ayirib (T − V)** chizsak Lagranjian, **qoʻshib (T + V)** chizsak Gamiltonian boʻladi.
Oldingi xarita butun yoʻlni, keyingisi hozirgi lahzaning oʻqini koʻradi. AI modellari, iqtisod va kvantda ikki xarita qayerda ishlatilishini tadqiqotchi sharhida (noyob mutaxassis boʻlmaganlar uchun) koʻrasiz.

- Ochiq manzil: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html
- Qaysi seriyaga kiradi: «Oʻq ustidagi idishlar» maxsus qismi ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta xorijiy tilda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tarjima fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qismlar tuzilishi
| Fayllar | qism | xona |
|---|---|---|
| `index.html` | Mundarija · taqqoslash kartasi | — |
| `00_orientation.html` | 0-qism Asboblarni tekshirish | Idishlar, tik oʻq va egrilik takrori + 3 ta test |
| `01_lagrangian.html` | ①-qism Ayirmalar xaritasi — Lagranjian | 1 ikki energiya · 2 ta'sir · 3 Nyuton qonuni · 4 Lagranj koeffitsiyenti |
| `02_hamiltonian.html` | ②-qism Yigʻindi xaritasi — Gamiltonian | 5 xaritani qayta chizish · 6 faza fazosidagi idish · 7 Gamilton tenglamasi · 8 Teylor · 8-1 ikki xarita yonma-yon |
| `03_ai_lagrangian.html` | ③-qism AI ichidagi Lagranjian | 9 SVM ikkilamchi · 10 xavfsiz mustahkamlovchi oʻrganish λ · 11 RLHF masofa jarimasi |
| `04_ai_hamiltonian.html` | ④-qism AI ichidagi Gamiltonian | 12 moment · 13 HMC·Langevin·diffuziya · 14 teskari tarqalishda soya narxi |
| `05_economics.html` | ⑤-qism Iqtisodning ikki xaritasi | 15 Solou oltin qoidasi · 16 Ustma-ust avlodlar · 17 Ramsey · 18 Investitsiya q nazariyasi |
| `06_quantum.html` | ⑥-qism Kvant (chuqur) | 19 Operatorlar · 20 Variatsion printsip · 21 Kvant qizdirish (annealing) |
| `07_duel.html` | ⑦-qism Bellashuv | 22 HNN va LNN · Bellashuv «Bir shar, ikki xarita» (durang) · Umumiy taqqoslash |

Tez yo'l: 0-qism → 1–3-xonalar → 6–7-xonalar → ③ va ④-qismlar → Bellashuv.

## Ulangan katalog va laboratoriyalar
[Mashinali o'qitish modellari katalogi](https://adminmrobo.github.io/machine_learning_model_atlas/) (9-xona SVM) · [Mashinali o'qitish laboratoriyasi 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Neyron tarmoqlar katalogi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (11-xona Transformer, 13 diffuziya, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Neyron tarmoqlar laboratoriyasi 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Teskari tarqalish laboratoriyasi](https://adminmrobo.github.io/backprop_lab/) (14-xona) · [Ehtimollik taqsimoti katalogi](https://adminmrobo.github.io/probability_distribution_dictionary/) (13-xona)

## Papka
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Qayta yaratish: `python3 build/make_og.py && python3 build/build.py` · Tekshirish: `python3 build/check_numbers.py`

## Asl manbadan farq qilgan joylar
1. @askwhyvalley «Taylor Series» — e^x 2-tartibli belgi "1 + x x x²/2" → 1 + x + x²/2, sin x 3-tartibli belgi "x − x²/6" → x − x³/6
2. @askwhyvalley «The Hamiltonian Operator» — belgi qutisi "Hamiltonion" → Hamiltonian
3. matharium «Lagrange Multipliers» — misolga λ = √2/2 qo'shib yozilgan

## Qolgan ishlar
- ~~Muqova va sahna rasmlari 11 ta (Genspark)~~ — aks ettirildi (v1.2)
- Tarjima (tillar to'plami), ahnboat_lab_cover_status ro'yxatiga kiritish, persona baholash

Qahramon nomlari, sozlamalari va rasmlaridan muallif Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Две карты — Лагранжиан против Гамильтониана

Если нарисовать движение одного мяча через **разность (T − V)**, получится лагранжиан, а через **сумму (T + V)** — гамильтониан.
Первая карта смотрит на весь путь, вторая — на стрелку в этот момент. Где две карты применяются в ИИ, экономике и квантовой механике, разбираем в объяснении лаборатории (для неспециалистов).

- Публичный адрес: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html
- Раздел: спецвыпуск серии «Чаши на осях координат» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Автор · Ан Сан Сун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переводной версии, она открывается сразу.
- Можно дописать к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав частей
| Файлы | Часть | Комната |
|---|---|---|
| `index.html` | Оглавление · сравнительная карта | — |
| `00_orientation.html` | Часть 0 Проверка рюкзака | Повторение чаш, стрелок наклона и изгиба + 3 проверочных вопроса |
| `01_lagrangian.html` | Часть ① Карта разностей — Лагранжиан | 1 Две энергии · 2 Действие · 3 Закон Ньютона · 4 Множители Лагранжа |
| `02_hamiltonian.html` | Часть ② Карта сумм — Гамильтониан | 5 Перерисовка карты · 6 Чаша в фазовом пространстве · 7 Уравнения Гамильтона · 8 Тейлор · 8-1 Две карты рядом |
| `03_ai_lagrangian.html` | Часть ③ Лагранжиан в ИИ | 9 Двойственность SVM · 10 λ безопасного RL · 11 Штраф расстояния RLHF |
| `04_ai_hamiltonian.html` | Часть ④ Гамильтониан в ИИ | 12 Момент · 13 HMC, Ланжевен, диффузия · 14 Теневые цены обратного распространения |
| `05_economics.html` | Часть ⑤ Две карты в экономике | Золотое правило Солоу 15 · Перекрывающиеся поколения 16 · Рамсей 17 · Инвестиционная теория q 18 |
| `06_quantum.html` | Часть ⑥ Квантовая (продвинутая) | Операторы 19 · Вариационный принцип 20 · Квантовый отжиг 21 |
| `07_duel.html` | Часть ⑦ Поединок | HNN·LNN 22 · Поединок «Одинаковый шар, две карты» (ничья) · Итоговое сравнение |

Быстрый путь: Часть 0 → Залы 1–3 → Залы 6–7 → Части ③·④ → Поединок.

## Связанные атласы и лаборатории
[Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) (зал 9 SVM) · [Лаборатория машинного обучения 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Атлас нейронных сетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (зал 11 трансформер, 13 диффузия, 14·22 Neural ODE, 21 Хопфилд·Больцман) · [Лаборатория нейронных сетей 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Лаборатория обратного распространения](https://adminmrobo.github.io/backprop_lab/) (зал 14) · [Атлас распределений вероятностей](https://adminmrobo.github.io/probability_distribution_dictionary/) (зал 13)

## Папка
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Пересборка: `python3 build/make_og.py && python3 build/build.py` · Проверка: `python3 build/check_numbers.py`

## Где текст отличается от первоисточника
1. @askwhyvalley «Taylor Series» — подпись к квадратичному члену e^x "1 + x x x²/2" → 1 + x + x²/2, к кубическому члену sin x "x − x²/6" → x − x³/6
2. @askwhyvalley «The Hamiltonian Operator» — надпись в блоке символов "Hamiltonion" → Hamiltonian
3. matharium «Lagrange Multipliers» — в примере добавлено λ = √2/2

## Оставшиеся дела
- ~~Обложка и 11 сценических иллюстраций (Genspark)~~ — внесено (v1.2)
- Перевод (языковой пакет), регистрация в реестре ahnboat_lab_cover_status, оценка персонажей

Имена персонажей, настройки и иллюстрации не могут быть использованы без разрешения правообладателя Ахн Сансуна.

---

<a id="vi"></a>

# Hai bản đồ — Lagrangian và Hamiltonian

Khi lấy chuyển động của một quả bóng **trừ đi (T − V)** để vẽ ra Lagrangian, và **cộng vào (T + V)** để vẽ ra Hamiltonian.
Bản đồ trước nhìn cả đường đi, bản đồ sau nhìn mũi tên ngay khoảnh khắc này. Ta xem hai bản đồ được dùng ở đâu trong mô hình AI, kinh tế và lượng tử qua phần giải thích của phòng thí nghiệm (bản dành cho người không chuyên).

- Địa chỉ công khai: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html
- Thuộc: đặc biệt của loạt 「Những cái bát trên trục tọa độ」 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: Chọn trong hộp 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: Khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản dịch đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc các phần
| Tệp | Phần | Phòng |
|---|---|---|
| `index.html` | Mục lục · bảng so sánh trên một trang | — |
| `00_orientation.html` | Phần 0 Định hướng | Ôn lại bát, mũi tên dốc, và độ cong + 3 câu hỏi kiểm tra |
| `01_lagrangian.html` | Phần ① Bản đồ hiệu — Lagrangian | 1 Hai loại năng lượng · 2 Tác dụng · 3 Định luật Newton · 4 Nhân tử Lagrange |
| `02_hamiltonian.html` | Phần ② Bản đồ tổng — Hamiltonian | 5 Vẽ lại bản đồ · 6 Bát trong không gian pha · 7 Phương trình Hamilton · 8 Taylor · 8-1 Hai bản đồ cạnh nhau |
| `03_ai_lagrangian.html` | Phần ③ Lagrangian trong AI | 9 Đối ngẫu SVM · 10 λ học tăng cường an toàn · 11 Phạt khoảng cách RLHF |
| `04_ai_hamiltonian.html` | Phần ④ Hamiltonian trong AI | 12 Động lượng · 13 HMC·Langevin·khuếch tán · 14 Giá bóng của lan truyền ngược |
| `05_economics.html` | Phần ⑤ Hai bản đồ của kinh tế học | 15 Quy tắc vàng Solow · 16 Thế hệ chồng lấn · 17 Ramsey · 18 Lý thuyết q đầu tư |
| `06_quantum.html` | Tập ⑥ Lượng tử (nâng cao) | 19 Toán tử · 20 Nguyên lý biến phân · 21 Ủ lượng tử (quantum annealing) |
| `07_duel.html` | Tập ⑦ Đối đầu | 22 HNN·LNN · Đối đầu “Hai bản đồ cho cùng một quả bóng” (hòa) · Tổng kết so sánh |

Lối nhanh: Tập 0 → Phòng 1~3 → Phòng 6~7 → Tập ③·④ → Đối đầu.

## Bộ sưu tập và phòng thí nghiệm liên kết
[Atlas mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) (Phòng 9 SVM) · [Phòng thí nghiệm học máy 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Atlas mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (Phòng 11 Transformer, 13 Khuếch tán, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Phòng thí nghiệm mạng nơ-ron 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Phòng thí nghiệm lan truyền ngược](https://adminmrobo.github.io/backprop_lab/) (Phòng 14) · [Atlas phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/) (Phòng 13)

## Thư mục
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Dựng lại: `python3 build/make_og.py && python3 build/build.py` · Kiểm tra số: `python3 build/check_numbers.py`

## Những chỗ viết khác với nguồn gốc
1. @askwhyvalley 「Taylor Series」 — nhãn bậc 2 của e^x "1 + x x x²/2" → 1 + x + x²/2, nhãn bậc 3 của sin x "x − x²/6" → x − x³/6
2. @askwhyvalley 「The Hamiltonian Operator」 — hộp ký hiệu "Hamiltonion" → Hamiltonian
3. matharium 「Lagrange Multipliers」 — thêm λ = √2/2 vào ví dụ

## Việc còn lại
- ~~Ảnh bìa·ảnh cảnh 11 tấm (Genspark)~~ — đã phản ánh (v1.2)
- Bản dịch (gói ngôn ngữ), đăng ký trong bảng ahnboat_lab_cover_status, đánh giá nhân vật

Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ikki xarita — Lagranjian va Gamiltonian

Bitta zarra harakatini **ayirib (T − V)** chizsak Lagranjian, **qoʻshib (T + V)** chizsak Gamiltonian boʻladi.
Oldingi xarita butun yoʻlni, keyingisi hozirgi lahzaning oʻqini koʻradi. AI modellari, iqtisod va kvantda ikki xarita qayerda ishlatilishini tadqiqotchi sharhida (noyob mutaxassis boʻlmaganlar uchun) koʻrasiz.

- Ochiq manzil: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html
- Qaysi seriyaga kiradi: «Oʻq ustidagi idishlar» maxsus qismi ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta xorijiy tilda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tarjima fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qismlar tuzilishi
| Fayllar | qism | xona |
|---|---|---|
| `index.html` | Mundarija · taqqoslash kartasi | — |
| `00_orientation.html` | 0-qism Asboblarni tekshirish | Idishlar, tik oʻq va egrilik takrori + 3 ta test |
| `01_lagrangian.html` | ①-qism Ayirmalar xaritasi — Lagranjian | 1 ikki energiya · 2 ta'sir · 3 Nyuton qonuni · 4 Lagranj koeffitsiyenti |
| `02_hamiltonian.html` | ②-qism Yigʻindi xaritasi — Gamiltonian | 5 xaritani qayta chizish · 6 faza fazosidagi idish · 7 Gamilton tenglamasi · 8 Teylor · 8-1 ikki xarita yonma-yon |
| `03_ai_lagrangian.html` | ③-qism AI ichidagi Lagranjian | 9 SVM ikkilamchi · 10 xavfsiz mustahkamlovchi oʻrganish λ · 11 RLHF masofa jarimasi |
| `04_ai_hamiltonian.html` | ④-qism AI ichidagi Gamiltonian | 12 moment · 13 HMC·Langevin·diffuziya · 14 teskari tarqalishda soya narxi |
| `05_economics.html` | ⑤-qism Iqtisodning ikki xaritasi | 15 Solou oltin qoidasi · 16 Ustma-ust avlodlar · 17 Ramsey · 18 Investitsiya q nazariyasi |
| `06_quantum.html` | ⑥-qism Kvant (chuqur) | 19 Operatorlar · 20 Variatsion printsip · 21 Kvant qizdirish (annealing) |
| `07_duel.html` | ⑦-qism Bellashuv | 22 HNN va LNN · Bellashuv «Bir shar, ikki xarita» (durang) · Umumiy taqqoslash |

Tez yo'l: 0-qism → 1–3-xonalar → 6–7-xonalar → ③ va ④-qismlar → Bellashuv.

## Ulangan katalog va laboratoriyalar
[Mashinali o'qitish modellari katalogi](https://adminmrobo.github.io/machine_learning_model_atlas/) (9-xona SVM) · [Mashinali o'qitish laboratoriyasi 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Neyron tarmoqlar katalogi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (11-xona Transformer, 13 diffuziya, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Neyron tarmoqlar laboratoriyasi 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Teskari tarqalish laboratoriyasi](https://adminmrobo.github.io/backprop_lab/) (14-xona) · [Ehtimollik taqsimoti katalogi](https://adminmrobo.github.io/probability_distribution_dictionary/) (13-xona)

## Papka
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Qayta yaratish: `python3 build/make_og.py && python3 build/build.py` · Tekshirish: `python3 build/check_numbers.py`

## Asl manbadan farq qilgan joylar
1. @askwhyvalley «Taylor Series» — e^x 2-tartibli belgi "1 + x x x²/2" → 1 + x + x²/2, sin x 3-tartibli belgi "x − x²/6" → x − x³/6
2. @askwhyvalley «The Hamiltonian Operator» — belgi qutisi "Hamiltonion" → Hamiltonian
3. matharium «Lagrange Multipliers» — misolga λ = √2/2 qo'shib yozilgan

## Qolgan ishlar
- ~~Muqova va sahna rasmlari 11 ta (Genspark)~~ — aks ettirildi (v1.2)
- Tarjima (tillar to'plami), ahnboat_lab_cover_status ro'yxatiga kiritish, persona baholash

Qahramon nomlari, sozlamalari va rasmlaridan muallif Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

---

<a id="en"></a>

# Two maps — Lagrangian vs Hamiltonian

When you describe a ball's motion by **subtracting (T − V)**, you get the Lagrangian; by **adding (T + V)**, you get the Hamiltonian.
The first map looks at the whole path; the second looks at the arrow at this very moment. We look at where the two maps are used in AI models, economics, and quantum, in a lab commentary for non-specialists.

- Public address: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html
- Series: "Bowls on a Coordinate Axis" special ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and in six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. If you come in through a translated address, it opens as is.
- Append `?lang=en` (and so on) to the address to open directly in that language.
- Translated files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure of the parts
| Files | Part | Room |
|---|---|---|
| `index.html` | Index · comparison card on one page | — |
| `00_orientation.html` | Part 0 Orientation check | Review of bowls, uphill arrows, and curvature + 3 quiz questions |
| `01_lagrangian.html` | Part ① The map of differences — Lagrangian | 1 Two energies · 2 Action · 3 Newton's law · 4 Lagrange multipliers |
| `02_hamiltonian.html` | Part ② The map of sums — Hamiltonian | 5 Redrawing the map · 6 Bowl in phase space · 7 Hamilton's equations · 8 Taylor series · 8-1 Two maps side by side |
| `03_ai_lagrangian.html` | Part ③ The Lagrangian inside AI | 9 SVM dual · 10 Safe RL λ · 11 RLHF penalty for distance |
| `04_ai_hamiltonian.html` | Part ④ The Hamiltonian inside AI | 12 Momentum · 13 HMC, Langevin, diffusion · 14 Shadow prices in backpropagation |
| `05_economics.html` | Part ⑤ The two maps in economics | 15 Solow Golden Rule · 16 Overlapping Generations · 17 Ramsey · 18 Tobin's q Theory |
| `06_quantum.html` | Part ⑥: Quantum (Advanced) | 19 Operators · 20 Variational Principle · 21 Quantum Annealing |
| `07_duel.html` | Part ⑦: Showdown | 22 HNN·LNN · Showdown "Same Ball, Two Maps" (draw) · Comparison Summary |

Fast track: Part 0 → Rooms 1–3 → Rooms 6–7 → Parts ③·④ → Showdown.

## Linked atlases and labs
[Machine Learning Model Atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) (Room 9 SVM) · [Machine Learning Lab 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (Room 11 Transformer, 13 Diffusion, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Neural Network Lab 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Backpropagation Lab](https://adminmrobo.github.io/backprop_lab/) (Room 14) · [Probability Distribution Atlas](https://adminmrobo.github.io/probability_distribution_dictionary/) (Room 13)

## Folder
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Rebuild: `python3 build/make_og.py && python3 build/build.py` · Check: `python3 build/check_numbers.py`

## Places where the source was rewritten
1. @askwhyvalley "Taylor Series" — quadratic tag for e^x "1 + x x x²/2" → 1 + x + x²/2, cubic tag for sin x "x − x²/6" → x − x³/6
2. @askwhyvalley "The Hamiltonian Operator" — symbol box "Hamiltonion" → Hamiltonian
3. matharium "Lagrange Multipliers" — added λ = √2/2 to the example

## Remaining work
- ~~Cover and scene illustrations, 11 images (Genspark)~~ — applied (v1.2)
- Translation (language pack), registration in the ahnboat_lab_cover_status roster, persona evaluation

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="zh"></a>

# 两张地图 — 拉格朗日 vs 哈密顿

把一个球的运动**相减（T − V）**画出来是拉格朗日，**相加（T + V）**画出来是哈密顿。
前一张地图看整条路径，后一张地图看此刻这一瞬间的箭头。从研究室讲解（非专业版）看两张地图在 AI 模型、经济学、量子中的用途。

- 公开网址：https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html
- 所属：「坐标轴上的碗」系列特辑 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- 作者 · 安相善（(株)M-Robo 代表） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过翻译版网址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 篇章结构
| 文件 | 篇 | 房 |
|---|---|---|
| `index.html` | 目录 · 对比卡片一览 | — |
| `00_orientation.html` | 0篇 入门检查 | 碗、上坡箭头、弯曲的复习 + 3道测验题 |
| `01_lagrangian.html` | ①篇 差异的地图 — 拉格朗日 | 1 两种能量 · 2 作用量 · 3 牛顿定律 · 4 拉格朗日乘子 |
| `02_hamiltonian.html` | ②篇 和的地图 — 哈密顿 | 5 换图重画 · 6 相空间的碗 · 7 哈密顿方程 · 8 泰勒展开 · 8-1 两张地图并排 |
| `03_ai_lagrangian.html` | ③篇 AI 中的拉格朗日 | 9 SVM 对偶 · 10 安全强化学习 λ · 11 RLHF 距离罚分 |
| `04_ai_hamiltonian.html` | ④篇 AI 中的哈密顿 | 12 动量 · 13 HMC·朗之万·扩散 · 14 反向传播的影子价格 |
| `05_economics.html` | ⑤篇 经济学的两张地图 | 15 索洛黄金律 · 16 嵌套世代 · 17 拉姆齐 · 18 投资q理论 |
| `06_quantum.html` | ⑥篇 量子（进阶） | 19 算符 · 20 变分原理 · 21 量子退火 |
| `07_duel.html` | ⑦篇 对决 | 22 HNN·LNN · 对决「同一个球，两张地图」（平局）· 比较总览 |

快速路线：0篇 → 房间1~3 → 房间6~7 → ③·④篇 → 对决。

## 相连的图鉴·研究室
[机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/)（房间9 SVM）· [机器学习研究所 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[神经网络图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（房间11 Transformer，13 扩散，14·22 Neural ODE，21 霍普菲尔德·玻尔兹曼）· [神经网络研究所 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[反向传播研究室](https://adminmrobo.github.io/backprop_lab/)（房间14）· [概率分布图鉴](https://adminmrobo.github.io/probability_distribution_dictionary/)（房间13）

## 文件夹
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

重新生成：`python3 build/make_og.py && python3 build/build.py` · 校验：`python3 build/check_numbers.py`

## 与原始资料不同的写法
1. @askwhyvalley「Taylor Series」——e^x 二阶标签 "1 + x x x²/2" → 1 + x + x²/2，sin x 三阶标签 "x − x²/6" → x − x³/6
2. @askwhyvalley「The Hamiltonian Operator」——符号框 "Hamiltonion" → Hamiltonian
3. matharium「Lagrange Multipliers」——示例中补写了 λ = √2/2

## 剩余工作
- ~~封面与场景插图 11 张（Genspark）~~ ——已反映（v1.2）
- 翻译（语言包）、登记到 ahnboat_lab_cover_status 名册、人格评估

角色名称、设定与插图未经版权所有者安相善许可不得使用。

---

<a id="ja"></a>

# 二枚の地図 — ラグランジアン vs ハミルトニアン

一つの玉の動きを**引いて(T − V)**描けばラグランジアン、**足して(T + V)**描けばハミルトニアンです。
前の地図は道全体を見て、後ろの地図は今この瞬間の矢印を見ます。AIモデル・経済学・量子で二つの地図がどこに使われるかを、研究室の解説(非専門家向け)で見ます。

- 公開アドレス: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html
- 所属: 「座標軸の上の器」シリーズ特集 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- 執筆 · アン・サンソン ((株)M-Robo 代表) · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移ります。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 編の構成
| ファイル | 編 | 部屋 |
|---|---|---|
| `index.html` | 目次 · 比較カード一枚 | — |
| `00_orientation.html` | 0編 持ち物チェック | 器・上り矢印・曲がりの復習 + クイズ3問 |
| `01_lagrangian.html` | ①編 差の地図 — ラグランジアン | 1 二種類のエネルギー · 2 作用 · 3 ニュートンの法則 · 4 ラグランジュ乗数 |
| `02_hamiltonian.html` | ②編 和の地図 — ハミルトニアン | 5 地図の描き直し · 6 位相空間の器 · 7 ハミルトンの式 · 8 テイラー · 8-1 二枚の地図を並べる |
| `03_ai_lagrangian.html` | ③編 AIの中のラグランジアン | 9 SVMの双対 · 10 安全強化学習 λ · 11 RLHFの距離罰則 |
| `04_ai_hamiltonian.html` | ④編 AIの中のハミルトニアン | 12 モーメンタム · 13 HMC・ランジュバン・拡散 · 14 逆伝播の影の価格 |
| `05_economics.html` | ⑤編 経済学の二つの地図 | 15 ソロウの黄金律 · 16 世代重なり · 17 ラムゼー · 18 投資 q 理論 |
| `06_quantum.html` | ⑥編 量子（応用） | 19 演算子 · 20 変分原理 · 21 量子アニーリング |
| `07_duel.html` | ⑦編 対決 | 22 HNN・LNN · 対決「同じ球、二つの地図」（引き分け）· 比較の総まとめ |

近道：0編 → 部屋1〜3 → 部屋6〜7 → ③・④編 → 対決。

## つないだ図鑑・研究室
[機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/)（部屋9 SVM）· [機械学習研究所3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[ニューラルネットワーク図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（部屋11 トランスフォーマー、13 拡散、14・22 Neural ODE、21 ホップフィールド・ボルツマン）· [ニューラルネットワーク研究所3D](https://adminmrobo.github.io/ai_in_3d/) ·
[誤差逆伝播法の研究室](https://adminmrobo.github.io/backprop_lab/)（部屋14）· [確率分布図鑑](https://adminmrobo.github.io/probability_distribution_dictionary/)（部屋13）

## フォルダ
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

作り直し：`python3 build/make_og.py && python3 build/build.py` · 検算：`python3 build/check_numbers.py`

## 原典と違えて書いた箇所
1. @askwhyvalley「Taylor Series」— e^x の2次の注記 "1 + x x x²/2" → 1 + x + x²/2、sin x の3次の注記 "x − x²/6" → x − x³/6
2. @askwhyvalley「The Hamiltonian Operator」— 記号ボックスの "Hamiltonion" → Hamiltonian
3. matharium「Lagrange Multipliers」— 例題に λ = √2/2 を加えて記載

## 残りの作業
- ~~表紙・場面の絵11枚（Genspark）~~ — 反映済み（v1.2）
- 翻訳（言語パック）、ahnboat_lab_cover_status の名簿登録、ペルソナ評価

キャラクター名・設定・絵は著作権者の安相善（アン・サンソン）の許諾なく使用できません。

---

<a id="uz"></a>

# Ikki xarita — Lagranjian va Gamiltonian

Bitta zarra harakatini **ayirib (T − V)** chizsak Lagranjian, **qoʻshib (T + V)** chizsak Gamiltonian boʻladi.
Oldingi xarita butun yoʻlni, keyingisi hozirgi lahzaning oʻqini koʻradi. AI modellari, iqtisod va kvantda ikki xarita qayerda ishlatilishini tadqiqotchi sharhida (noyob mutaxassis boʻlmaganlar uchun) koʻrasiz.

- Ochiq manzil: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html
- Qaysi seriyaga kiradi: «Oʻq ustidagi idishlar» maxsus qismi ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta xorijiy tilda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tarjima fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qismlar tuzilishi
| Fayllar | qism | xona |
|---|---|---|
| `index.html` | Mundarija · taqqoslash kartasi | — |
| `00_orientation.html` | 0-qism Asboblarni tekshirish | Idishlar, tik oʻq va egrilik takrori + 3 ta test |
| `01_lagrangian.html` | ①-qism Ayirmalar xaritasi — Lagranjian | 1 ikki energiya · 2 ta'sir · 3 Nyuton qonuni · 4 Lagranj koeffitsiyenti |
| `02_hamiltonian.html` | ②-qism Yigʻindi xaritasi — Gamiltonian | 5 xaritani qayta chizish · 6 faza fazosidagi idish · 7 Gamilton tenglamasi · 8 Teylor · 8-1 ikki xarita yonma-yon |
| `03_ai_lagrangian.html` | ③-qism AI ichidagi Lagranjian | 9 SVM ikkilamchi · 10 xavfsiz mustahkamlovchi oʻrganish λ · 11 RLHF masofa jarimasi |
| `04_ai_hamiltonian.html` | ④-qism AI ichidagi Gamiltonian | 12 moment · 13 HMC·Langevin·diffuziya · 14 teskari tarqalishda soya narxi |
| `05_economics.html` | ⑤-qism Iqtisodning ikki xaritasi | 15 Solou oltin qoidasi · 16 Ustma-ust avlodlar · 17 Ramsey · 18 Investitsiya q nazariyasi |
| `06_quantum.html` | ⑥-qism Kvant (chuqur) | 19 Operatorlar · 20 Variatsion printsip · 21 Kvant qizdirish (annealing) |
| `07_duel.html` | ⑦-qism Bellashuv | 22 HNN va LNN · Bellashuv «Bir shar, ikki xarita» (durang) · Umumiy taqqoslash |

Tez yo'l: 0-qism → 1–3-xonalar → 6–7-xonalar → ③ va ④-qismlar → Bellashuv.

## Ulangan katalog va laboratoriyalar
[Mashinali o'qitish modellari katalogi](https://adminmrobo.github.io/machine_learning_model_atlas/) (9-xona SVM) · [Mashinali o'qitish laboratoriyasi 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Neyron tarmoqlar katalogi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (11-xona Transformer, 13 diffuziya, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Neyron tarmoqlar laboratoriyasi 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Teskari tarqalish laboratoriyasi](https://adminmrobo.github.io/backprop_lab/) (14-xona) · [Ehtimollik taqsimoti katalogi](https://adminmrobo.github.io/probability_distribution_dictionary/) (13-xona)

## Papka
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Qayta yaratish: `python3 build/make_og.py && python3 build/build.py` · Tekshirish: `python3 build/check_numbers.py`

## Asl manbadan farq qilgan joylar
1. @askwhyvalley «Taylor Series» — e^x 2-tartibli belgi "1 + x x x²/2" → 1 + x + x²/2, sin x 3-tartibli belgi "x − x²/6" → x − x³/6
2. @askwhyvalley «The Hamiltonian Operator» — belgi qutisi "Hamiltonion" → Hamiltonian
3. matharium «Lagrange Multipliers» — misolga λ = √2/2 qo'shib yozilgan

## Qolgan ishlar
- ~~Muqova va sahna rasmlari 11 ta (Genspark)~~ — aks ettirildi (v1.2)
- Tarjima (tillar to'plami), ahnboat_lab_cover_status ro'yxatiga kiritish, persona baholash

Qahramon nomlari, sozlamalari va rasmlaridan muallif Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Две карты — Лагранжиан против Гамильтониана

Если нарисовать движение одного мяча через **разность (T − V)**, получится лагранжиан, а через **сумму (T + V)** — гамильтониан.
Первая карта смотрит на весь путь, вторая — на стрелку в этот момент. Где две карты применяются в ИИ, экономике и квантовой механике, разбираем в объяснении лаборатории (для неспециалистов).

- Публичный адрес: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html
- Раздел: спецвыпуск серии «Чаши на осях координат» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Автор · Ан Сан Сун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переводной версии, она открывается сразу.
- Можно дописать к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав частей
| Файлы | Часть | Комната |
|---|---|---|
| `index.html` | Оглавление · сравнительная карта | — |
| `00_orientation.html` | Часть 0 Проверка рюкзака | Повторение чаш, стрелок наклона и изгиба + 3 проверочных вопроса |
| `01_lagrangian.html` | Часть ① Карта разностей — Лагранжиан | 1 Две энергии · 2 Действие · 3 Закон Ньютона · 4 Множители Лагранжа |
| `02_hamiltonian.html` | Часть ② Карта сумм — Гамильтониан | 5 Перерисовка карты · 6 Чаша в фазовом пространстве · 7 Уравнения Гамильтона · 8 Тейлор · 8-1 Две карты рядом |
| `03_ai_lagrangian.html` | Часть ③ Лагранжиан в ИИ | 9 Двойственность SVM · 10 λ безопасного RL · 11 Штраф расстояния RLHF |
| `04_ai_hamiltonian.html` | Часть ④ Гамильтониан в ИИ | 12 Момент · 13 HMC, Ланжевен, диффузия · 14 Теневые цены обратного распространения |
| `05_economics.html` | Часть ⑤ Две карты в экономике | Золотое правило Солоу 15 · Перекрывающиеся поколения 16 · Рамсей 17 · Инвестиционная теория q 18 |
| `06_quantum.html` | Часть ⑥ Квантовая (продвинутая) | Операторы 19 · Вариационный принцип 20 · Квантовый отжиг 21 |
| `07_duel.html` | Часть ⑦ Поединок | HNN·LNN 22 · Поединок «Одинаковый шар, две карты» (ничья) · Итоговое сравнение |

Быстрый путь: Часть 0 → Залы 1–3 → Залы 6–7 → Части ③·④ → Поединок.

## Связанные атласы и лаборатории
[Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) (зал 9 SVM) · [Лаборатория машинного обучения 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Атлас нейронных сетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (зал 11 трансформер, 13 диффузия, 14·22 Neural ODE, 21 Хопфилд·Больцман) · [Лаборатория нейронных сетей 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Лаборатория обратного распространения](https://adminmrobo.github.io/backprop_lab/) (зал 14) · [Атлас распределений вероятностей](https://adminmrobo.github.io/probability_distribution_dictionary/) (зал 13)

## Папка
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Пересборка: `python3 build/make_og.py && python3 build/build.py` · Проверка: `python3 build/check_numbers.py`

## Где текст отличается от первоисточника
1. @askwhyvalley «Taylor Series» — подпись к квадратичному члену e^x "1 + x x x²/2" → 1 + x + x²/2, к кубическому члену sin x "x − x²/6" → x − x³/6
2. @askwhyvalley «The Hamiltonian Operator» — надпись в блоке символов "Hamiltonion" → Hamiltonian
3. matharium «Lagrange Multipliers» — в примере добавлено λ = √2/2

## Оставшиеся дела
- ~~Обложка и 11 сценических иллюстраций (Genspark)~~ — внесено (v1.2)
- Перевод (языковой пакет), регистрация в реестре ahnboat_lab_cover_status, оценка персонажей

Имена персонажей, настройки и иллюстрации не могут быть использованы без разрешения правообладателя Ахн Сансуна.

---

<a id="vi"></a>

# Hai bản đồ — Lagrangian và Hamiltonian

Khi lấy chuyển động của một quả bóng **trừ đi (T − V)** để vẽ ra Lagrangian, và **cộng vào (T + V)** để vẽ ra Hamiltonian.
Bản đồ trước nhìn cả đường đi, bản đồ sau nhìn mũi tên ngay khoảnh khắc này. Ta xem hai bản đồ được dùng ở đâu trong mô hình AI, kinh tế và lượng tử qua phần giải thích của phòng thí nghiệm (bản dành cho người không chuyên).

- Địa chỉ công khai: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html
- Thuộc: đặc biệt của loạt 「Những cái bát trên trục tọa độ」 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: Chọn trong hộp 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: Khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản dịch đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc các phần
| Tệp | Phần | Phòng |
|---|---|---|
| `index.html` | Mục lục · bảng so sánh trên một trang | — |
| `00_orientation.html` | Phần 0 Định hướng | Ôn lại bát, mũi tên dốc, và độ cong + 3 câu hỏi kiểm tra |
| `01_lagrangian.html` | Phần ① Bản đồ hiệu — Lagrangian | 1 Hai loại năng lượng · 2 Tác dụng · 3 Định luật Newton · 4 Nhân tử Lagrange |
| `02_hamiltonian.html` | Phần ② Bản đồ tổng — Hamiltonian | 5 Vẽ lại bản đồ · 6 Bát trong không gian pha · 7 Phương trình Hamilton · 8 Taylor · 8-1 Hai bản đồ cạnh nhau |
| `03_ai_lagrangian.html` | Phần ③ Lagrangian trong AI | 9 Đối ngẫu SVM · 10 λ học tăng cường an toàn · 11 Phạt khoảng cách RLHF |
| `04_ai_hamiltonian.html` | Phần ④ Hamiltonian trong AI | 12 Động lượng · 13 HMC·Langevin·khuếch tán · 14 Giá bóng của lan truyền ngược |
| `05_economics.html` | Phần ⑤ Hai bản đồ của kinh tế học | 15 Quy tắc vàng Solow · 16 Thế hệ chồng lấn · 17 Ramsey · 18 Lý thuyết q đầu tư |
| `06_quantum.html` | Tập ⑥ Lượng tử (nâng cao) | 19 Toán tử · 20 Nguyên lý biến phân · 21 Ủ lượng tử (quantum annealing) |
| `07_duel.html` | Tập ⑦ Đối đầu | 22 HNN·LNN · Đối đầu “Hai bản đồ cho cùng một quả bóng” (hòa) · Tổng kết so sánh |

Lối nhanh: Tập 0 → Phòng 1~3 → Phòng 6~7 → Tập ③·④ → Đối đầu.

## Bộ sưu tập và phòng thí nghiệm liên kết
[Atlas mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) (Phòng 9 SVM) · [Phòng thí nghiệm học máy 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Atlas mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (Phòng 11 Transformer, 13 Khuếch tán, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Phòng thí nghiệm mạng nơ-ron 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Phòng thí nghiệm lan truyền ngược](https://adminmrobo.github.io/backprop_lab/) (Phòng 14) · [Atlas phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/) (Phòng 13)

## Thư mục
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Dựng lại: `python3 build/make_og.py && python3 build/build.py` · Kiểm tra số: `python3 build/check_numbers.py`

## Những chỗ viết khác với nguồn gốc
1. @askwhyvalley 「Taylor Series」 — nhãn bậc 2 của e^x "1 + x x x²/2" → 1 + x + x²/2, nhãn bậc 3 của sin x "x − x²/6" → x − x³/6
2. @askwhyvalley 「The Hamiltonian Operator」 — hộp ký hiệu "Hamiltonion" → Hamiltonian
3. matharium 「Lagrange Multipliers」 — thêm λ = √2/2 vào ví dụ

## Việc còn lại
- ~~Ảnh bìa·ảnh cảnh 11 tấm (Genspark)~~ — đã phản ánh (v1.2)
- Bản dịch (gói ngôn ngữ), đăng ký trong bảng ahnboat_lab_cover_status, đánh giá nhân vật

Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Две карты — Лагранжиан против Гамильтониана

Если нарисовать движение одного мяча через **разность (T − V)**, получится лагранжиан, а через **сумму (T + V)** — гамильтониан.
Первая карта смотрит на весь путь, вторая — на стрелку в этот момент. Где две карты применяются в ИИ, экономике и квантовой механике, разбираем в объяснении лаборатории (для неспециалистов).

- Публичный адрес: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html
- Раздел: спецвыпуск серии «Чаши на осях координат» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Автор · Ан Сан Сун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переводной версии, она открывается сразу.
- Можно дописать к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав частей
| Файлы | Часть | Комната |
|---|---|---|
| `index.html` | Оглавление · сравнительная карта | — |
| `00_orientation.html` | Часть 0 Проверка рюкзака | Повторение чаш, стрелок наклона и изгиба + 3 проверочных вопроса |
| `01_lagrangian.html` | Часть ① Карта разностей — Лагранжиан | 1 Две энергии · 2 Действие · 3 Закон Ньютона · 4 Множители Лагранжа |
| `02_hamiltonian.html` | Часть ② Карта сумм — Гамильтониан | 5 Перерисовка карты · 6 Чаша в фазовом пространстве · 7 Уравнения Гамильтона · 8 Тейлор · 8-1 Две карты рядом |
| `03_ai_lagrangian.html` | Часть ③ Лагранжиан в ИИ | 9 Двойственность SVM · 10 λ безопасного RL · 11 Штраф расстояния RLHF |
| `04_ai_hamiltonian.html` | Часть ④ Гамильтониан в ИИ | 12 Момент · 13 HMC, Ланжевен, диффузия · 14 Теневые цены обратного распространения |
| `05_economics.html` | Часть ⑤ Две карты в экономике | Золотое правило Солоу 15 · Перекрывающиеся поколения 16 · Рамсей 17 · Инвестиционная теория q 18 |
| `06_quantum.html` | Часть ⑥ Квантовая (продвинутая) | Операторы 19 · Вариационный принцип 20 · Квантовый отжиг 21 |
| `07_duel.html` | Часть ⑦ Поединок | HNN·LNN 22 · Поединок «Одинаковый шар, две карты» (ничья) · Итоговое сравнение |

Быстрый путь: Часть 0 → Залы 1–3 → Залы 6–7 → Части ③·④ → Поединок.

## Связанные атласы и лаборатории
[Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) (зал 9 SVM) · [Лаборатория машинного обучения 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Атлас нейронных сетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (зал 11 трансформер, 13 диффузия, 14·22 Neural ODE, 21 Хопфилд·Больцман) · [Лаборатория нейронных сетей 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Лаборатория обратного распространения](https://adminmrobo.github.io/backprop_lab/) (зал 14) · [Атлас распределений вероятностей](https://adminmrobo.github.io/probability_distribution_dictionary/) (зал 13)

## Папка
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Пересборка: `python3 build/make_og.py && python3 build/build.py` · Проверка: `python3 build/check_numbers.py`

## Где текст отличается от первоисточника
1. @askwhyvalley «Taylor Series» — подпись к квадратичному члену e^x "1 + x x x²/2" → 1 + x + x²/2, к кубическому члену sin x "x − x²/6" → x − x³/6
2. @askwhyvalley «The Hamiltonian Operator» — надпись в блоке символов "Hamiltonion" → Hamiltonian
3. matharium «Lagrange Multipliers» — в примере добавлено λ = √2/2

## Оставшиеся дела
- ~~Обложка и 11 сценических иллюстраций (Genspark)~~ — внесено (v1.2)
- Перевод (языковой пакет), регистрация в реестре ahnboat_lab_cover_status, оценка персонажей

Имена персонажей, настройки и иллюстрации не могут быть использованы без разрешения правообладателя Ахн Сансуна.

---

<a id="en"></a>

# Two maps — Lagrangian vs Hamiltonian

When you describe a ball's motion by **subtracting (T − V)**, you get the Lagrangian; by **adding (T + V)**, you get the Hamiltonian.
The first map looks at the whole path; the second looks at the arrow at this very moment. We look at where the two maps are used in AI models, economics, and quantum, in a lab commentary for non-specialists.

- Public address: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html
- Series: "Bowls on a Coordinate Axis" special ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and in six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. If you come in through a translated address, it opens as is.
- Append `?lang=en` (and so on) to the address to open directly in that language.
- Translated files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure of the parts
| Files | Part | Room |
|---|---|---|
| `index.html` | Index · comparison card on one page | — |
| `00_orientation.html` | Part 0 Orientation check | Review of bowls, uphill arrows, and curvature + 3 quiz questions |
| `01_lagrangian.html` | Part ① The map of differences — Lagrangian | 1 Two energies · 2 Action · 3 Newton's law · 4 Lagrange multipliers |
| `02_hamiltonian.html` | Part ② The map of sums — Hamiltonian | 5 Redrawing the map · 6 Bowl in phase space · 7 Hamilton's equations · 8 Taylor series · 8-1 Two maps side by side |
| `03_ai_lagrangian.html` | Part ③ The Lagrangian inside AI | 9 SVM dual · 10 Safe RL λ · 11 RLHF penalty for distance |
| `04_ai_hamiltonian.html` | Part ④ The Hamiltonian inside AI | 12 Momentum · 13 HMC, Langevin, diffusion · 14 Shadow prices in backpropagation |
| `05_economics.html` | Part ⑤ The two maps in economics | 15 Solow Golden Rule · 16 Overlapping Generations · 17 Ramsey · 18 Tobin's q Theory |
| `06_quantum.html` | Part ⑥: Quantum (Advanced) | 19 Operators · 20 Variational Principle · 21 Quantum Annealing |
| `07_duel.html` | Part ⑦: Showdown | 22 HNN·LNN · Showdown "Same Ball, Two Maps" (draw) · Comparison Summary |

Fast track: Part 0 → Rooms 1–3 → Rooms 6–7 → Parts ③·④ → Showdown.

## Linked atlases and labs
[Machine Learning Model Atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) (Room 9 SVM) · [Machine Learning Lab 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (Room 11 Transformer, 13 Diffusion, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Neural Network Lab 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Backpropagation Lab](https://adminmrobo.github.io/backprop_lab/) (Room 14) · [Probability Distribution Atlas](https://adminmrobo.github.io/probability_distribution_dictionary/) (Room 13)

## Folder
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Rebuild: `python3 build/make_og.py && python3 build/build.py` · Check: `python3 build/check_numbers.py`

## Places where the source was rewritten
1. @askwhyvalley "Taylor Series" — quadratic tag for e^x "1 + x x x²/2" → 1 + x + x²/2, cubic tag for sin x "x − x²/6" → x − x³/6
2. @askwhyvalley "The Hamiltonian Operator" — symbol box "Hamiltonion" → Hamiltonian
3. matharium "Lagrange Multipliers" — added λ = √2/2 to the example

## Remaining work
- ~~Cover and scene illustrations, 11 images (Genspark)~~ — applied (v1.2)
- Translation (language pack), registration in the ahnboat_lab_cover_status roster, persona evaluation

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="zh"></a>

# 两张地图 — 拉格朗日 vs 哈密顿

把一个球的运动**相减（T − V）**画出来是拉格朗日，**相加（T + V）**画出来是哈密顿。
前一张地图看整条路径，后一张地图看此刻这一瞬间的箭头。从研究室讲解（非专业版）看两张地图在 AI 模型、经济学、量子中的用途。

- 公开网址：https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html
- 所属：「坐标轴上的碗」系列特辑 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- 作者 · 安相善（(株)M-Robo 代表） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过翻译版网址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 篇章结构
| 文件 | 篇 | 房 |
|---|---|---|
| `index.html` | 目录 · 对比卡片一览 | — |
| `00_orientation.html` | 0篇 入门检查 | 碗、上坡箭头、弯曲的复习 + 3道测验题 |
| `01_lagrangian.html` | ①篇 差异的地图 — 拉格朗日 | 1 两种能量 · 2 作用量 · 3 牛顿定律 · 4 拉格朗日乘子 |
| `02_hamiltonian.html` | ②篇 和的地图 — 哈密顿 | 5 换图重画 · 6 相空间的碗 · 7 哈密顿方程 · 8 泰勒展开 · 8-1 两张地图并排 |
| `03_ai_lagrangian.html` | ③篇 AI 中的拉格朗日 | 9 SVM 对偶 · 10 安全强化学习 λ · 11 RLHF 距离罚分 |
| `04_ai_hamiltonian.html` | ④篇 AI 中的哈密顿 | 12 动量 · 13 HMC·朗之万·扩散 · 14 反向传播的影子价格 |
| `05_economics.html` | ⑤篇 经济学的两张地图 | 15 索洛黄金律 · 16 嵌套世代 · 17 拉姆齐 · 18 投资q理论 |
| `06_quantum.html` | ⑥篇 量子（进阶） | 19 算符 · 20 变分原理 · 21 量子退火 |
| `07_duel.html` | ⑦篇 对决 | 22 HNN·LNN · 对决「同一个球，两张地图」（平局）· 比较总览 |

快速路线：0篇 → 房间1~3 → 房间6~7 → ③·④篇 → 对决。

## 相连的图鉴·研究室
[机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/)（房间9 SVM）· [机器学习研究所 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[神经网络图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（房间11 Transformer，13 扩散，14·22 Neural ODE，21 霍普菲尔德·玻尔兹曼）· [神经网络研究所 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[反向传播研究室](https://adminmrobo.github.io/backprop_lab/)（房间14）· [概率分布图鉴](https://adminmrobo.github.io/probability_distribution_dictionary/)（房间13）

## 文件夹
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

重新生成：`python3 build/make_og.py && python3 build/build.py` · 校验：`python3 build/check_numbers.py`

## 与原始资料不同的写法
1. @askwhyvalley「Taylor Series」——e^x 二阶标签 "1 + x x x²/2" → 1 + x + x²/2，sin x 三阶标签 "x − x²/6" → x − x³/6
2. @askwhyvalley「The Hamiltonian Operator」——符号框 "Hamiltonion" → Hamiltonian
3. matharium「Lagrange Multipliers」——示例中补写了 λ = √2/2

## 剩余工作
- ~~封面与场景插图 11 张（Genspark）~~ ——已反映（v1.2）
- 翻译（语言包）、登记到 ahnboat_lab_cover_status 名册、人格评估

角色名称、设定与插图未经版权所有者安相善许可不得使用。

---

<a id="ja"></a>

# 二枚の地図 — ラグランジアン vs ハミルトニアン

一つの玉の動きを**引いて(T − V)**描けばラグランジアン、**足して(T + V)**描けばハミルトニアンです。
前の地図は道全体を見て、後ろの地図は今この瞬間の矢印を見ます。AIモデル・経済学・量子で二つの地図がどこに使われるかを、研究室の解説(非専門家向け)で見ます。

- 公開アドレス: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html
- 所属: 「座標軸の上の器」シリーズ特集 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- 執筆 · アン・サンソン ((株)M-Robo 代表) · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移ります。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 編の構成
| ファイル | 編 | 部屋 |
|---|---|---|
| `index.html` | 目次 · 比較カード一枚 | — |
| `00_orientation.html` | 0編 持ち物チェック | 器・上り矢印・曲がりの復習 + クイズ3問 |
| `01_lagrangian.html` | ①編 差の地図 — ラグランジアン | 1 二種類のエネルギー · 2 作用 · 3 ニュートンの法則 · 4 ラグランジュ乗数 |
| `02_hamiltonian.html` | ②編 和の地図 — ハミルトニアン | 5 地図の描き直し · 6 位相空間の器 · 7 ハミルトンの式 · 8 テイラー · 8-1 二枚の地図を並べる |
| `03_ai_lagrangian.html` | ③編 AIの中のラグランジアン | 9 SVMの双対 · 10 安全強化学習 λ · 11 RLHFの距離罰則 |
| `04_ai_hamiltonian.html` | ④編 AIの中のハミルトニアン | 12 モーメンタム · 13 HMC・ランジュバン・拡散 · 14 逆伝播の影の価格 |
| `05_economics.html` | ⑤編 経済学の二つの地図 | 15 ソロウの黄金律 · 16 世代重なり · 17 ラムゼー · 18 投資 q 理論 |
| `06_quantum.html` | ⑥編 量子（応用） | 19 演算子 · 20 変分原理 · 21 量子アニーリング |
| `07_duel.html` | ⑦編 対決 | 22 HNN・LNN · 対決「同じ球、二つの地図」（引き分け）· 比較の総まとめ |

近道：0編 → 部屋1〜3 → 部屋6〜7 → ③・④編 → 対決。

## つないだ図鑑・研究室
[機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/)（部屋9 SVM）· [機械学習研究所3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[ニューラルネットワーク図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（部屋11 トランスフォーマー、13 拡散、14・22 Neural ODE、21 ホップフィールド・ボルツマン）· [ニューラルネットワーク研究所3D](https://adminmrobo.github.io/ai_in_3d/) ·
[誤差逆伝播法の研究室](https://adminmrobo.github.io/backprop_lab/)（部屋14）· [確率分布図鑑](https://adminmrobo.github.io/probability_distribution_dictionary/)（部屋13）

## フォルダ
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

作り直し：`python3 build/make_og.py && python3 build/build.py` · 検算：`python3 build/check_numbers.py`

## 原典と違えて書いた箇所
1. @askwhyvalley「Taylor Series」— e^x の2次の注記 "1 + x x x²/2" → 1 + x + x²/2、sin x の3次の注記 "x − x²/6" → x − x³/6
2. @askwhyvalley「The Hamiltonian Operator」— 記号ボックスの "Hamiltonion" → Hamiltonian
3. matharium「Lagrange Multipliers」— 例題に λ = √2/2 を加えて記載

## 残りの作業
- ~~表紙・場面の絵11枚（Genspark）~~ — 反映済み（v1.2）
- 翻訳（言語パック）、ahnboat_lab_cover_status の名簿登録、ペルソナ評価

キャラクター名・設定・絵は著作権者の安相善（アン・サンソン）の許諾なく使用できません。

---

<a id="uz"></a>

# Ikki xarita — Lagranjian va Gamiltonian

Bitta zarra harakatini **ayirib (T − V)** chizsak Lagranjian, **qoʻshib (T + V)** chizsak Gamiltonian boʻladi.
Oldingi xarita butun yoʻlni, keyingisi hozirgi lahzaning oʻqini koʻradi. AI modellari, iqtisod va kvantda ikki xarita qayerda ishlatilishini tadqiqotchi sharhida (noyob mutaxassis boʻlmaganlar uchun) koʻrasiz.

- Ochiq manzil: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html
- Qaysi seriyaga kiradi: «Oʻq ustidagi idishlar» maxsus qismi ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta xorijiy tilda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tarjima fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qismlar tuzilishi
| Fayllar | qism | xona |
|---|---|---|
| `index.html` | Mundarija · taqqoslash kartasi | — |
| `00_orientation.html` | 0-qism Asboblarni tekshirish | Idishlar, tik oʻq va egrilik takrori + 3 ta test |
| `01_lagrangian.html` | ①-qism Ayirmalar xaritasi — Lagranjian | 1 ikki energiya · 2 ta'sir · 3 Nyuton qonuni · 4 Lagranj koeffitsiyenti |
| `02_hamiltonian.html` | ②-qism Yigʻindi xaritasi — Gamiltonian | 5 xaritani qayta chizish · 6 faza fazosidagi idish · 7 Gamilton tenglamasi · 8 Teylor · 8-1 ikki xarita yonma-yon |
| `03_ai_lagrangian.html` | ③-qism AI ichidagi Lagranjian | 9 SVM ikkilamchi · 10 xavfsiz mustahkamlovchi oʻrganish λ · 11 RLHF masofa jarimasi |
| `04_ai_hamiltonian.html` | ④-qism AI ichidagi Gamiltonian | 12 moment · 13 HMC·Langevin·diffuziya · 14 teskari tarqalishda soya narxi |
| `05_economics.html` | ⑤-qism Iqtisodning ikki xaritasi | 15 Solou oltin qoidasi · 16 Ustma-ust avlodlar · 17 Ramsey · 18 Investitsiya q nazariyasi |
| `06_quantum.html` | ⑥-qism Kvant (chuqur) | 19 Operatorlar · 20 Variatsion printsip · 21 Kvant qizdirish (annealing) |
| `07_duel.html` | ⑦-qism Bellashuv | 22 HNN va LNN · Bellashuv «Bir shar, ikki xarita» (durang) · Umumiy taqqoslash |

Tez yo'l: 0-qism → 1–3-xonalar → 6–7-xonalar → ③ va ④-qismlar → Bellashuv.

## Ulangan katalog va laboratoriyalar
[Mashinali o'qitish modellari katalogi](https://adminmrobo.github.io/machine_learning_model_atlas/) (9-xona SVM) · [Mashinali o'qitish laboratoriyasi 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Neyron tarmoqlar katalogi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (11-xona Transformer, 13 diffuziya, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Neyron tarmoqlar laboratoriyasi 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Teskari tarqalish laboratoriyasi](https://adminmrobo.github.io/backprop_lab/) (14-xona) · [Ehtimollik taqsimoti katalogi](https://adminmrobo.github.io/probability_distribution_dictionary/) (13-xona)

## Papka
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Qayta yaratish: `python3 build/make_og.py && python3 build/build.py` · Tekshirish: `python3 build/check_numbers.py`

## Asl manbadan farq qilgan joylar
1. @askwhyvalley «Taylor Series» — e^x 2-tartibli belgi "1 + x x x²/2" → 1 + x + x²/2, sin x 3-tartibli belgi "x − x²/6" → x − x³/6
2. @askwhyvalley «The Hamiltonian Operator» — belgi qutisi "Hamiltonion" → Hamiltonian
3. matharium «Lagrange Multipliers» — misolga λ = √2/2 qo'shib yozilgan

## Qolgan ishlar
- ~~Muqova va sahna rasmlari 11 ta (Genspark)~~ — aks ettirildi (v1.2)
- Tarjima (tillar to'plami), ahnboat_lab_cover_status ro'yxatiga kiritish, persona baholash

Qahramon nomlari, sozlamalari va rasmlaridan muallif Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Две карты — Лагранжиан против Гамильтониана

Если нарисовать движение одного мяча через **разность (T − V)**, получится лагранжиан, а через **сумму (T + V)** — гамильтониан.
Первая карта смотрит на весь путь, вторая — на стрелку в этот момент. Где две карты применяются в ИИ, экономике и квантовой механике, разбираем в объяснении лаборатории (для неспециалистов).

- Публичный адрес: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html
- Раздел: спецвыпуск серии «Чаши на осях координат» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Автор · Ан Сан Сун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переводной версии, она открывается сразу.
- Можно дописать к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав частей
| Файлы | Часть | Комната |
|---|---|---|
| `index.html` | Оглавление · сравнительная карта | — |
| `00_orientation.html` | Часть 0 Проверка рюкзака | Повторение чаш, стрелок наклона и изгиба + 3 проверочных вопроса |
| `01_lagrangian.html` | Часть ① Карта разностей — Лагранжиан | 1 Две энергии · 2 Действие · 3 Закон Ньютона · 4 Множители Лагранжа |
| `02_hamiltonian.html` | Часть ② Карта сумм — Гамильтониан | 5 Перерисовка карты · 6 Чаша в фазовом пространстве · 7 Уравнения Гамильтона · 8 Тейлор · 8-1 Две карты рядом |
| `03_ai_lagrangian.html` | Часть ③ Лагранжиан в ИИ | 9 Двойственность SVM · 10 λ безопасного RL · 11 Штраф расстояния RLHF |
| `04_ai_hamiltonian.html` | Часть ④ Гамильтониан в ИИ | 12 Момент · 13 HMC, Ланжевен, диффузия · 14 Теневые цены обратного распространения |
| `05_economics.html` | Часть ⑤ Две карты в экономике | Золотое правило Солоу 15 · Перекрывающиеся поколения 16 · Рамсей 17 · Инвестиционная теория q 18 |
| `06_quantum.html` | Часть ⑥ Квантовая (продвинутая) | Операторы 19 · Вариационный принцип 20 · Квантовый отжиг 21 |
| `07_duel.html` | Часть ⑦ Поединок | HNN·LNN 22 · Поединок «Одинаковый шар, две карты» (ничья) · Итоговое сравнение |

Быстрый путь: Часть 0 → Залы 1–3 → Залы 6–7 → Части ③·④ → Поединок.

## Связанные атласы и лаборатории
[Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) (зал 9 SVM) · [Лаборатория машинного обучения 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Атлас нейронных сетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (зал 11 трансформер, 13 диффузия, 14·22 Neural ODE, 21 Хопфилд·Больцман) · [Лаборатория нейронных сетей 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Лаборатория обратного распространения](https://adminmrobo.github.io/backprop_lab/) (зал 14) · [Атлас распределений вероятностей](https://adminmrobo.github.io/probability_distribution_dictionary/) (зал 13)

## Папка
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Пересборка: `python3 build/make_og.py && python3 build/build.py` · Проверка: `python3 build/check_numbers.py`

## Где текст отличается от первоисточника
1. @askwhyvalley «Taylor Series» — подпись к квадратичному члену e^x "1 + x x x²/2" → 1 + x + x²/2, к кубическому члену sin x "x − x²/6" → x − x³/6
2. @askwhyvalley «The Hamiltonian Operator» — надпись в блоке символов "Hamiltonion" → Hamiltonian
3. matharium «Lagrange Multipliers» — в примере добавлено λ = √2/2

## Оставшиеся дела
- ~~Обложка и 11 сценических иллюстраций (Genspark)~~ — внесено (v1.2)
- Перевод (языковой пакет), регистрация в реестре ahnboat_lab_cover_status, оценка персонажей

Имена персонажей, настройки и иллюстрации не могут быть использованы без разрешения правообладателя Ахн Сансуна.

---

<a id="vi"></a>

# Hai bản đồ — Lagrangian và Hamiltonian

Khi lấy chuyển động của một quả bóng **trừ đi (T − V)** để vẽ ra Lagrangian, và **cộng vào (T + V)** để vẽ ra Hamiltonian.
Bản đồ trước nhìn cả đường đi, bản đồ sau nhìn mũi tên ngay khoảnh khắc này. Ta xem hai bản đồ được dùng ở đâu trong mô hình AI, kinh tế và lượng tử qua phần giải thích của phòng thí nghiệm (bản dành cho người không chuyên).

- Địa chỉ công khai: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html
- Thuộc: đặc biệt của loạt 「Những cái bát trên trục tọa độ」 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: Chọn trong hộp 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: Khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản dịch đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc các phần
| Tệp | Phần | Phòng |
|---|---|---|
| `index.html` | Mục lục · bảng so sánh trên một trang | — |
| `00_orientation.html` | Phần 0 Định hướng | Ôn lại bát, mũi tên dốc, và độ cong + 3 câu hỏi kiểm tra |
| `01_lagrangian.html` | Phần ① Bản đồ hiệu — Lagrangian | 1 Hai loại năng lượng · 2 Tác dụng · 3 Định luật Newton · 4 Nhân tử Lagrange |
| `02_hamiltonian.html` | Phần ② Bản đồ tổng — Hamiltonian | 5 Vẽ lại bản đồ · 6 Bát trong không gian pha · 7 Phương trình Hamilton · 8 Taylor · 8-1 Hai bản đồ cạnh nhau |
| `03_ai_lagrangian.html` | Phần ③ Lagrangian trong AI | 9 Đối ngẫu SVM · 10 λ học tăng cường an toàn · 11 Phạt khoảng cách RLHF |
| `04_ai_hamiltonian.html` | Phần ④ Hamiltonian trong AI | 12 Động lượng · 13 HMC·Langevin·khuếch tán · 14 Giá bóng của lan truyền ngược |
| `05_economics.html` | Phần ⑤ Hai bản đồ của kinh tế học | 15 Quy tắc vàng Solow · 16 Thế hệ chồng lấn · 17 Ramsey · 18 Lý thuyết q đầu tư |
| `06_quantum.html` | Tập ⑥ Lượng tử (nâng cao) | 19 Toán tử · 20 Nguyên lý biến phân · 21 Ủ lượng tử (quantum annealing) |
| `07_duel.html` | Tập ⑦ Đối đầu | 22 HNN·LNN · Đối đầu “Hai bản đồ cho cùng một quả bóng” (hòa) · Tổng kết so sánh |

Lối nhanh: Tập 0 → Phòng 1~3 → Phòng 6~7 → Tập ③·④ → Đối đầu.

## Bộ sưu tập và phòng thí nghiệm liên kết
[Atlas mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) (Phòng 9 SVM) · [Phòng thí nghiệm học máy 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Atlas mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (Phòng 11 Transformer, 13 Khuếch tán, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Phòng thí nghiệm mạng nơ-ron 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Phòng thí nghiệm lan truyền ngược](https://adminmrobo.github.io/backprop_lab/) (Phòng 14) · [Atlas phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/) (Phòng 13)

## Thư mục
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Dựng lại: `python3 build/make_og.py && python3 build/build.py` · Kiểm tra số: `python3 build/check_numbers.py`

## Những chỗ viết khác với nguồn gốc
1. @askwhyvalley 「Taylor Series」 — nhãn bậc 2 của e^x "1 + x x x²/2" → 1 + x + x²/2, nhãn bậc 3 của sin x "x − x²/6" → x − x³/6
2. @askwhyvalley 「The Hamiltonian Operator」 — hộp ký hiệu "Hamiltonion" → Hamiltonian
3. matharium 「Lagrange Multipliers」 — thêm λ = √2/2 vào ví dụ

## Việc còn lại
- ~~Ảnh bìa·ảnh cảnh 11 tấm (Genspark)~~ — đã phản ánh (v1.2)
- Bản dịch (gói ngôn ngữ), đăng ký trong bảng ahnboat_lab_cover_status, đánh giá nhân vật

Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Hai bản đồ — Lagrangian và Hamiltonian

Khi lấy chuyển động của một quả bóng **trừ đi (T − V)** để vẽ ra Lagrangian, và **cộng vào (T + V)** để vẽ ra Hamiltonian.
Bản đồ trước nhìn cả đường đi, bản đồ sau nhìn mũi tên ngay khoảnh khắc này. Ta xem hai bản đồ được dùng ở đâu trong mô hình AI, kinh tế và lượng tử qua phần giải thích của phòng thí nghiệm (bản dành cho người không chuyên).

- Địa chỉ công khai: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html
- Thuộc: đặc biệt của loạt 「Những cái bát trên trục tọa độ」 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: Chọn trong hộp 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: Khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản dịch đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc các phần
| Tệp | Phần | Phòng |
|---|---|---|
| `index.html` | Mục lục · bảng so sánh trên một trang | — |
| `00_orientation.html` | Phần 0 Định hướng | Ôn lại bát, mũi tên dốc, và độ cong + 3 câu hỏi kiểm tra |
| `01_lagrangian.html` | Phần ① Bản đồ hiệu — Lagrangian | 1 Hai loại năng lượng · 2 Tác dụng · 3 Định luật Newton · 4 Nhân tử Lagrange |
| `02_hamiltonian.html` | Phần ② Bản đồ tổng — Hamiltonian | 5 Vẽ lại bản đồ · 6 Bát trong không gian pha · 7 Phương trình Hamilton · 8 Taylor · 8-1 Hai bản đồ cạnh nhau |
| `03_ai_lagrangian.html` | Phần ③ Lagrangian trong AI | 9 Đối ngẫu SVM · 10 λ học tăng cường an toàn · 11 Phạt khoảng cách RLHF |
| `04_ai_hamiltonian.html` | Phần ④ Hamiltonian trong AI | 12 Động lượng · 13 HMC·Langevin·khuếch tán · 14 Giá bóng của lan truyền ngược |
| `05_economics.html` | Phần ⑤ Hai bản đồ của kinh tế học | 15 Quy tắc vàng Solow · 16 Thế hệ chồng lấn · 17 Ramsey · 18 Lý thuyết q đầu tư |
| `06_quantum.html` | Tập ⑥ Lượng tử (nâng cao) | 19 Toán tử · 20 Nguyên lý biến phân · 21 Ủ lượng tử (quantum annealing) |
| `07_duel.html` | Tập ⑦ Đối đầu | 22 HNN·LNN · Đối đầu “Hai bản đồ cho cùng một quả bóng” (hòa) · Tổng kết so sánh |

Lối nhanh: Tập 0 → Phòng 1~3 → Phòng 6~7 → Tập ③·④ → Đối đầu.

## Bộ sưu tập và phòng thí nghiệm liên kết
[Atlas mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) (Phòng 9 SVM) · [Phòng thí nghiệm học máy 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Atlas mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (Phòng 11 Transformer, 13 Khuếch tán, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Phòng thí nghiệm mạng nơ-ron 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Phòng thí nghiệm lan truyền ngược](https://adminmrobo.github.io/backprop_lab/) (Phòng 14) · [Atlas phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/) (Phòng 13)

## Thư mục
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Dựng lại: `python3 build/make_og.py && python3 build/build.py` · Kiểm tra số: `python3 build/check_numbers.py`

## Những chỗ viết khác với nguồn gốc
1. @askwhyvalley 「Taylor Series」 — nhãn bậc 2 của e^x "1 + x x x²/2" → 1 + x + x²/2, nhãn bậc 3 của sin x "x − x²/6" → x − x³/6
2. @askwhyvalley 「The Hamiltonian Operator」 — hộp ký hiệu "Hamiltonion" → Hamiltonian
3. matharium 「Lagrange Multipliers」 — thêm λ = √2/2 vào ví dụ

## Việc còn lại
- ~~Ảnh bìa·ảnh cảnh 11 tấm (Genspark)~~ — đã phản ánh (v1.2)
- Bản dịch (gói ngôn ngữ), đăng ký trong bảng ahnboat_lab_cover_status, đánh giá nhân vật

Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.

---

<a id="en"></a>

# Two maps — Lagrangian vs Hamiltonian

When you describe a ball's motion by **subtracting (T − V)**, you get the Lagrangian; by **adding (T + V)**, you get the Hamiltonian.
The first map looks at the whole path; the second looks at the arrow at this very moment. We look at where the two maps are used in AI models, economics, and quantum, in a lab commentary for non-specialists.

- Public address: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html
- Series: "Bowls on a Coordinate Axis" special ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and in six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. If you come in through a translated address, it opens as is.
- Append `?lang=en` (and so on) to the address to open directly in that language.
- Translated files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open directly](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure of the parts
| Files | Part | Room |
|---|---|---|
| `index.html` | Index · comparison card on one page | — |
| `00_orientation.html` | Part 0 Orientation check | Review of bowls, uphill arrows, and curvature + 3 quiz questions |
| `01_lagrangian.html` | Part ① The map of differences — Lagrangian | 1 Two energies · 2 Action · 3 Newton's law · 4 Lagrange multipliers |
| `02_hamiltonian.html` | Part ② The map of sums — Hamiltonian | 5 Redrawing the map · 6 Bowl in phase space · 7 Hamilton's equations · 8 Taylor series · 8-1 Two maps side by side |
| `03_ai_lagrangian.html` | Part ③ The Lagrangian inside AI | 9 SVM dual · 10 Safe RL λ · 11 RLHF penalty for distance |
| `04_ai_hamiltonian.html` | Part ④ The Hamiltonian inside AI | 12 Momentum · 13 HMC, Langevin, diffusion · 14 Shadow prices in backpropagation |
| `05_economics.html` | Part ⑤ The two maps in economics | 15 Solow Golden Rule · 16 Overlapping Generations · 17 Ramsey · 18 Tobin's q Theory |
| `06_quantum.html` | Part ⑥: Quantum (Advanced) | 19 Operators · 20 Variational Principle · 21 Quantum Annealing |
| `07_duel.html` | Part ⑦: Showdown | 22 HNN·LNN · Showdown "Same Ball, Two Maps" (draw) · Comparison Summary |

Fast track: Part 0 → Rooms 1–3 → Rooms 6–7 → Parts ③·④ → Showdown.

## Linked atlases and labs
[Machine Learning Model Atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) (Room 9 SVM) · [Machine Learning Lab 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (Room 11 Transformer, 13 Diffusion, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Neural Network Lab 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Backpropagation Lab](https://adminmrobo.github.io/backprop_lab/) (Room 14) · [Probability Distribution Atlas](https://adminmrobo.github.io/probability_distribution_dictionary/) (Room 13)

## Folder
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Rebuild: `python3 build/make_og.py && python3 build/build.py` · Check: `python3 build/check_numbers.py`

## Places where the source was rewritten
1. @askwhyvalley "Taylor Series" — quadratic tag for e^x "1 + x x x²/2" → 1 + x + x²/2, cubic tag for sin x "x − x²/6" → x − x³/6
2. @askwhyvalley "The Hamiltonian Operator" — symbol box "Hamiltonion" → Hamiltonian
3. matharium "Lagrange Multipliers" — added λ = √2/2 to the example

## Remaining work
- ~~Cover and scene illustrations, 11 images (Genspark)~~ — applied (v1.2)
- Translation (language pack), registration in the ahnboat_lab_cover_status roster, persona evaluation

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="zh"></a>

# 两张地图 — 拉格朗日 vs 哈密顿

把一个球的运动**相减（T − V）**画出来是拉格朗日，**相加（T + V）**画出来是哈密顿。
前一张地图看整条路径，后一张地图看此刻这一瞬间的箭头。从研究室讲解（非专业版）看两张地图在 AI 模型、经济学、量子中的用途。

- 公开网址：https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html
- 所属：「坐标轴上的碗」系列特辑 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- 作者 · 安相善（(株)M-Robo 代表） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过翻译版网址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 篇章结构
| 文件 | 篇 | 房 |
|---|---|---|
| `index.html` | 目录 · 对比卡片一览 | — |
| `00_orientation.html` | 0篇 入门检查 | 碗、上坡箭头、弯曲的复习 + 3道测验题 |
| `01_lagrangian.html` | ①篇 差异的地图 — 拉格朗日 | 1 两种能量 · 2 作用量 · 3 牛顿定律 · 4 拉格朗日乘子 |
| `02_hamiltonian.html` | ②篇 和的地图 — 哈密顿 | 5 换图重画 · 6 相空间的碗 · 7 哈密顿方程 · 8 泰勒展开 · 8-1 两张地图并排 |
| `03_ai_lagrangian.html` | ③篇 AI 中的拉格朗日 | 9 SVM 对偶 · 10 安全强化学习 λ · 11 RLHF 距离罚分 |
| `04_ai_hamiltonian.html` | ④篇 AI 中的哈密顿 | 12 动量 · 13 HMC·朗之万·扩散 · 14 反向传播的影子价格 |
| `05_economics.html` | ⑤篇 经济学的两张地图 | 15 索洛黄金律 · 16 嵌套世代 · 17 拉姆齐 · 18 投资q理论 |
| `06_quantum.html` | ⑥篇 量子（进阶） | 19 算符 · 20 变分原理 · 21 量子退火 |
| `07_duel.html` | ⑦篇 对决 | 22 HNN·LNN · 对决「同一个球，两张地图」（平局）· 比较总览 |

快速路线：0篇 → 房间1~3 → 房间6~7 → ③·④篇 → 对决。

## 相连的图鉴·研究室
[机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/)（房间9 SVM）· [机器学习研究所 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[神经网络图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（房间11 Transformer，13 扩散，14·22 Neural ODE，21 霍普菲尔德·玻尔兹曼）· [神经网络研究所 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[反向传播研究室](https://adminmrobo.github.io/backprop_lab/)（房间14）· [概率分布图鉴](https://adminmrobo.github.io/probability_distribution_dictionary/)（房间13）

## 文件夹
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

重新生成：`python3 build/make_og.py && python3 build/build.py` · 校验：`python3 build/check_numbers.py`

## 与原始资料不同的写法
1. @askwhyvalley「Taylor Series」——e^x 二阶标签 "1 + x x x²/2" → 1 + x + x²/2，sin x 三阶标签 "x − x²/6" → x − x³/6
2. @askwhyvalley「The Hamiltonian Operator」——符号框 "Hamiltonion" → Hamiltonian
3. matharium「Lagrange Multipliers」——示例中补写了 λ = √2/2

## 剩余工作
- ~~封面与场景插图 11 张（Genspark）~~ ——已反映（v1.2）
- 翻译（语言包）、登记到 ahnboat_lab_cover_status 名册、人格评估

角色名称、设定与插图未经版权所有者安相善许可不得使用。

---

<a id="ja"></a>

# 二枚の地図 — ラグランジアン vs ハミルトニアン

一つの玉の動きを**引いて(T − V)**描けばラグランジアン、**足して(T + V)**描けばハミルトニアンです。
前の地図は道全体を見て、後ろの地図は今この瞬間の矢印を見ます。AIモデル・経済学・量子で二つの地図がどこに使われるかを、研究室の解説(非専門家向け)で見ます。

- 公開アドレス: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html
- 所属: 「座標軸の上の器」シリーズ特集 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- 執筆 · アン・サンソン ((株)M-Robo 代表) · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移ります。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 編の構成
| ファイル | 編 | 部屋 |
|---|---|---|
| `index.html` | 目次 · 比較カード一枚 | — |
| `00_orientation.html` | 0編 持ち物チェック | 器・上り矢印・曲がりの復習 + クイズ3問 |
| `01_lagrangian.html` | ①編 差の地図 — ラグランジアン | 1 二種類のエネルギー · 2 作用 · 3 ニュートンの法則 · 4 ラグランジュ乗数 |
| `02_hamiltonian.html` | ②編 和の地図 — ハミルトニアン | 5 地図の描き直し · 6 位相空間の器 · 7 ハミルトンの式 · 8 テイラー · 8-1 二枚の地図を並べる |
| `03_ai_lagrangian.html` | ③編 AIの中のラグランジアン | 9 SVMの双対 · 10 安全強化学習 λ · 11 RLHFの距離罰則 |
| `04_ai_hamiltonian.html` | ④編 AIの中のハミルトニアン | 12 モーメンタム · 13 HMC・ランジュバン・拡散 · 14 逆伝播の影の価格 |
| `05_economics.html` | ⑤編 経済学の二つの地図 | 15 ソロウの黄金律 · 16 世代重なり · 17 ラムゼー · 18 投資 q 理論 |
| `06_quantum.html` | ⑥編 量子（応用） | 19 演算子 · 20 変分原理 · 21 量子アニーリング |
| `07_duel.html` | ⑦編 対決 | 22 HNN・LNN · 対決「同じ球、二つの地図」（引き分け）· 比較の総まとめ |

近道：0編 → 部屋1〜3 → 部屋6〜7 → ③・④編 → 対決。

## つないだ図鑑・研究室
[機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/)（部屋9 SVM）· [機械学習研究所3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[ニューラルネットワーク図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（部屋11 トランスフォーマー、13 拡散、14・22 Neural ODE、21 ホップフィールド・ボルツマン）· [ニューラルネットワーク研究所3D](https://adminmrobo.github.io/ai_in_3d/) ·
[誤差逆伝播法の研究室](https://adminmrobo.github.io/backprop_lab/)（部屋14）· [確率分布図鑑](https://adminmrobo.github.io/probability_distribution_dictionary/)（部屋13）

## フォルダ
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

作り直し：`python3 build/make_og.py && python3 build/build.py` · 検算：`python3 build/check_numbers.py`

## 原典と違えて書いた箇所
1. @askwhyvalley「Taylor Series」— e^x の2次の注記 "1 + x x x²/2" → 1 + x + x²/2、sin x の3次の注記 "x − x²/6" → x − x³/6
2. @askwhyvalley「The Hamiltonian Operator」— 記号ボックスの "Hamiltonion" → Hamiltonian
3. matharium「Lagrange Multipliers」— 例題に λ = √2/2 を加えて記載

## 残りの作業
- ~~表紙・場面の絵11枚（Genspark）~~ — 反映済み（v1.2）
- 翻訳（言語パック）、ahnboat_lab_cover_status の名簿登録、ペルソナ評価

キャラクター名・設定・絵は著作権者の安相善（アン・サンソン）の許諾なく使用できません。

---

<a id="uz"></a>

# Ikki xarita — Lagranjian va Gamiltonian

Bitta zarra harakatini **ayirib (T − V)** chizsak Lagranjian, **qoʻshib (T + V)** chizsak Gamiltonian boʻladi.
Oldingi xarita butun yoʻlni, keyingisi hozirgi lahzaning oʻqini koʻradi. AI modellari, iqtisod va kvantda ikki xarita qayerda ishlatilishini tadqiqotchi sharhida (noyob mutaxassis boʻlmaganlar uchun) koʻrasiz.

- Ochiq manzil: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html
- Qaysi seriyaga kiradi: «Oʻq ustidagi idishlar» maxsus qismi ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta xorijiy tilda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tarjima fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qismlar tuzilishi
| Fayllar | qism | xona |
|---|---|---|
| `index.html` | Mundarija · taqqoslash kartasi | — |
| `00_orientation.html` | 0-qism Asboblarni tekshirish | Idishlar, tik oʻq va egrilik takrori + 3 ta test |
| `01_lagrangian.html` | ①-qism Ayirmalar xaritasi — Lagranjian | 1 ikki energiya · 2 ta'sir · 3 Nyuton qonuni · 4 Lagranj koeffitsiyenti |
| `02_hamiltonian.html` | ②-qism Yigʻindi xaritasi — Gamiltonian | 5 xaritani qayta chizish · 6 faza fazosidagi idish · 7 Gamilton tenglamasi · 8 Teylor · 8-1 ikki xarita yonma-yon |
| `03_ai_lagrangian.html` | ③-qism AI ichidagi Lagranjian | 9 SVM ikkilamchi · 10 xavfsiz mustahkamlovchi oʻrganish λ · 11 RLHF masofa jarimasi |
| `04_ai_hamiltonian.html` | ④-qism AI ichidagi Gamiltonian | 12 moment · 13 HMC·Langevin·diffuziya · 14 teskari tarqalishda soya narxi |
| `05_economics.html` | ⑤-qism Iqtisodning ikki xaritasi | 15 Solou oltin qoidasi · 16 Ustma-ust avlodlar · 17 Ramsey · 18 Investitsiya q nazariyasi |
| `06_quantum.html` | ⑥-qism Kvant (chuqur) | 19 Operatorlar · 20 Variatsion printsip · 21 Kvant qizdirish (annealing) |
| `07_duel.html` | ⑦-qism Bellashuv | 22 HNN va LNN · Bellashuv «Bir shar, ikki xarita» (durang) · Umumiy taqqoslash |

Tez yo'l: 0-qism → 1–3-xonalar → 6–7-xonalar → ③ va ④-qismlar → Bellashuv.

## Ulangan katalog va laboratoriyalar
[Mashinali o'qitish modellari katalogi](https://adminmrobo.github.io/machine_learning_model_atlas/) (9-xona SVM) · [Mashinali o'qitish laboratoriyasi 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Neyron tarmoqlar katalogi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (11-xona Transformer, 13 diffuziya, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Neyron tarmoqlar laboratoriyasi 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Teskari tarqalish laboratoriyasi](https://adminmrobo.github.io/backprop_lab/) (14-xona) · [Ehtimollik taqsimoti katalogi](https://adminmrobo.github.io/probability_distribution_dictionary/) (13-xona)

## Papka
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Qayta yaratish: `python3 build/make_og.py && python3 build/build.py` · Tekshirish: `python3 build/check_numbers.py`

## Asl manbadan farq qilgan joylar
1. @askwhyvalley «Taylor Series» — e^x 2-tartibli belgi "1 + x x x²/2" → 1 + x + x²/2, sin x 3-tartibli belgi "x − x²/6" → x − x³/6
2. @askwhyvalley «The Hamiltonian Operator» — belgi qutisi "Hamiltonion" → Hamiltonian
3. matharium «Lagrange Multipliers» — misolga λ = √2/2 qo'shib yozilgan

## Qolgan ishlar
- ~~Muqova va sahna rasmlari 11 ta (Genspark)~~ — aks ettirildi (v1.2)
- Tarjima (tillar to'plami), ahnboat_lab_cover_status ro'yxatiga kiritish, persona baholash

Qahramon nomlari, sozlamalari va rasmlaridan muallif Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Две карты — Лагранжиан против Гамильтониана

Если нарисовать движение одного мяча через **разность (T − V)**, получится лагранжиан, а через **сумму (T + V)** — гамильтониан.
Первая карта смотрит на весь путь, вторая — на стрелку в этот момент. Где две карты применяются в ИИ, экономике и квантовой механике, разбираем в объяснении лаборатории (для неспециалистов).

- Публичный адрес: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html
- Раздел: спецвыпуск серии «Чаши на осях координат» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Автор · Ан Сан Сун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переводной версии, она открывается сразу.
- Можно дописать к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав частей
| Файлы | Часть | Комната |
|---|---|---|
| `index.html` | Оглавление · сравнительная карта | — |
| `00_orientation.html` | Часть 0 Проверка рюкзака | Повторение чаш, стрелок наклона и изгиба + 3 проверочных вопроса |
| `01_lagrangian.html` | Часть ① Карта разностей — Лагранжиан | 1 Две энергии · 2 Действие · 3 Закон Ньютона · 4 Множители Лагранжа |
| `02_hamiltonian.html` | Часть ② Карта сумм — Гамильтониан | 5 Перерисовка карты · 6 Чаша в фазовом пространстве · 7 Уравнения Гамильтона · 8 Тейлор · 8-1 Две карты рядом |
| `03_ai_lagrangian.html` | Часть ③ Лагранжиан в ИИ | 9 Двойственность SVM · 10 λ безопасного RL · 11 Штраф расстояния RLHF |
| `04_ai_hamiltonian.html` | Часть ④ Гамильтониан в ИИ | 12 Момент · 13 HMC, Ланжевен, диффузия · 14 Теневые цены обратного распространения |
| `05_economics.html` | Часть ⑤ Две карты в экономике | Золотое правило Солоу 15 · Перекрывающиеся поколения 16 · Рамсей 17 · Инвестиционная теория q 18 |
| `06_quantum.html` | Часть ⑥ Квантовая (продвинутая) | Операторы 19 · Вариационный принцип 20 · Квантовый отжиг 21 |
| `07_duel.html` | Часть ⑦ Поединок | HNN·LNN 22 · Поединок «Одинаковый шар, две карты» (ничья) · Итоговое сравнение |

Быстрый путь: Часть 0 → Залы 1–3 → Залы 6–7 → Части ③·④ → Поединок.

## Связанные атласы и лаборатории
[Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) (зал 9 SVM) · [Лаборатория машинного обучения 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Атлас нейронных сетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (зал 11 трансформер, 13 диффузия, 14·22 Neural ODE, 21 Хопфилд·Больцман) · [Лаборатория нейронных сетей 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Лаборатория обратного распространения](https://adminmrobo.github.io/backprop_lab/) (зал 14) · [Атлас распределений вероятностей](https://adminmrobo.github.io/probability_distribution_dictionary/) (зал 13)

## Папка
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Пересборка: `python3 build/make_og.py && python3 build/build.py` · Проверка: `python3 build/check_numbers.py`

## Где текст отличается от первоисточника
1. @askwhyvalley «Taylor Series» — подпись к квадратичному члену e^x "1 + x x x²/2" → 1 + x + x²/2, к кубическому члену sin x "x − x²/6" → x − x³/6
2. @askwhyvalley «The Hamiltonian Operator» — надпись в блоке символов "Hamiltonion" → Hamiltonian
3. matharium «Lagrange Multipliers» — в примере добавлено λ = √2/2

## Оставшиеся дела
- ~~Обложка и 11 сценических иллюстраций (Genspark)~~ — внесено (v1.2)
- Перевод (языковой пакет), регистрация в реестре ahnboat_lab_cover_status, оценка персонажей

Имена персонажей, настройки и иллюстрации не могут быть использованы без разрешения правообладателя Ахн Сансуна.

---

<a id="vi"></a>

# Hai bản đồ — Lagrangian và Hamiltonian

Khi lấy chuyển động của một quả bóng **trừ đi (T − V)** để vẽ ra Lagrangian, và **cộng vào (T + V)** để vẽ ra Hamiltonian.
Bản đồ trước nhìn cả đường đi, bản đồ sau nhìn mũi tên ngay khoảnh khắc này. Ta xem hai bản đồ được dùng ở đâu trong mô hình AI, kinh tế và lượng tử qua phần giải thích của phòng thí nghiệm (bản dành cho người không chuyên).

- Địa chỉ công khai: https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html
- Thuộc: đặc biệt của loạt 「Những cái bát trên trục tọa độ」 ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: Chọn trong hộp 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: Khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản dịch đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/lagrangian_hamiltonian_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc các phần
| Tệp | Phần | Phòng |
|---|---|---|
| `index.html` | Mục lục · bảng so sánh trên một trang | — |
| `00_orientation.html` | Phần 0 Định hướng | Ôn lại bát, mũi tên dốc, và độ cong + 3 câu hỏi kiểm tra |
| `01_lagrangian.html` | Phần ① Bản đồ hiệu — Lagrangian | 1 Hai loại năng lượng · 2 Tác dụng · 3 Định luật Newton · 4 Nhân tử Lagrange |
| `02_hamiltonian.html` | Phần ② Bản đồ tổng — Hamiltonian | 5 Vẽ lại bản đồ · 6 Bát trong không gian pha · 7 Phương trình Hamilton · 8 Taylor · 8-1 Hai bản đồ cạnh nhau |
| `03_ai_lagrangian.html` | Phần ③ Lagrangian trong AI | 9 Đối ngẫu SVM · 10 λ học tăng cường an toàn · 11 Phạt khoảng cách RLHF |
| `04_ai_hamiltonian.html` | Phần ④ Hamiltonian trong AI | 12 Động lượng · 13 HMC·Langevin·khuếch tán · 14 Giá bóng của lan truyền ngược |
| `05_economics.html` | Phần ⑤ Hai bản đồ của kinh tế học | 15 Quy tắc vàng Solow · 16 Thế hệ chồng lấn · 17 Ramsey · 18 Lý thuyết q đầu tư |
| `06_quantum.html` | Tập ⑥ Lượng tử (nâng cao) | 19 Toán tử · 20 Nguyên lý biến phân · 21 Ủ lượng tử (quantum annealing) |
| `07_duel.html` | Tập ⑦ Đối đầu | 22 HNN·LNN · Đối đầu “Hai bản đồ cho cùng một quả bóng” (hòa) · Tổng kết so sánh |

Lối nhanh: Tập 0 → Phòng 1~3 → Phòng 6~7 → Tập ③·④ → Đối đầu.

## Bộ sưu tập và phòng thí nghiệm liên kết
[Atlas mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) (Phòng 9 SVM) · [Phòng thí nghiệm học máy 3D](https://adminmrobo.github.io/machine_learning_in_3d/) ·
[Atlas mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (Phòng 11 Transformer, 13 Khuếch tán, 14·22 Neural ODE, 21 Hopfield·Boltzmann) · [Phòng thí nghiệm mạng nơ-ron 3D](https://adminmrobo.github.io/ai_in_3d/) ·
[Phòng thí nghiệm lan truyền ngược](https://adminmrobo.github.io/backprop_lab/) (Phòng 14) · [Atlas phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/) (Phòng 13)

## Thư mục
```
assets/lab.css        낮의 연구실(흰 배경) 디자인
assets/panels.js      실험 패널 27개, 퀴즈, 지식 색인·꾸러미 (build/build.py가 만듦)
assets/fig/           비교 카드 SVG (build/make_card.py)
assets/img/           젠스파크 표지·장면 그림 자리 (docs/IMAGE_PROMPTS.md)
assets/chars/         캐릭터 표정 WebP (fruitfly-lab-expressions)
assets/og/            공유 미리보기 1200×630
build/                문구(content_a·b·c.py) → 페이지(build.py), 패널(panels_src.js), 검산(check_numbers.py), og(make_og.py)
docs/                 그림 요청 목록 (제작 지침은 프로젝트 문서 SPACE_COORDINATE_GUIDE v1.2)
```

Dựng lại: `python3 build/make_og.py && python3 build/build.py` · Kiểm tra số: `python3 build/check_numbers.py`

## Những chỗ viết khác với nguồn gốc
1. @askwhyvalley 「Taylor Series」 — nhãn bậc 2 của e^x "1 + x x x²/2" → 1 + x + x²/2, nhãn bậc 3 của sin x "x − x²/6" → x − x³/6
2. @askwhyvalley 「The Hamiltonian Operator」 — hộp ký hiệu "Hamiltonion" → Hamiltonian
3. matharium 「Lagrange Multipliers」 — thêm λ = √2/2 vào ví dụ

## Việc còn lại
- ~~Ảnh bìa·ảnh cảnh 11 tấm (Genspark)~~ — đã phản ánh (v1.2)
- Bản dịch (gói ngôn ngữ), đăng ký trong bảng ahnboat_lab_cover_status, đánh giá nhân vật

Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.
