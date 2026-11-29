# idea

[한국어](README.md) | **日本語**

DigiMan Hackathon 2026 のテーマを決めるために、メンバーが作ったアイデアのデモを集めたリポジトリです。
ここにあるコードはすべて**テーマ選定用のデモ**です。画面と流れを見せるのが目的なので、実際に動く機能は一部だけで、残りは仮のデータで埋めています。

## チームのテーマ：찍으면 안심（撮って安心・ドレドレ）

アイデア会議のあと、チームのテーマは **찍으면 안심（撮って安心）** に決まりました。日本人旅行者が LINE 公式アカウント「ドレドレ」にクリニックの広告や薬の箱の写真を送ると、韓国の健康保険審査評価院（HIRA）と食品医薬品安全処（MFDS）の公式情報、そして現地で見せられる韓国語の質問が返ってきます。コードはチームのリポジトリ [DigiMan-Hackathon-2026/line-agent](https://github.com/DigiMan-Hackathon-2026/line-agent) にあり、このリポジトリの `line-agent/` フォルダはその前の段階の LINE 旅行秘書の記録です。

AWS ソウルリージョンで、Webhook（web）、写真の処理（worker）、電話と管理画面（call）の 3 つの ECS サービスに分かれて動いています。web が LINE のイベントを SQS FIFO キューに入れ、2 つのアベイラビリティゾーンの worker が取り出して処理します。RDS は Multi-AZ です。詳しくは [분산 운영 구조](https://github.com/DigiMan-Hackathon-2026/line-agent/blob/main/docs/DISTRIBUTED_RUNTIME.md)（韓国語）をご覧ください。図の中の文字は韓国語です。

![ドレドレの AWS 構成図：CloudFront、内部 ALB、2a・2c に分かれた web・worker・call サービス、SQS キュー、Multi-AZ の RDS](https://raw.githubusercontent.com/DigiMan-Hackathon-2026/line-agent/main/docs/images/doredore-aws-architecture.png)

![写真処理の流れ：LINE → CloudFront → ALB → web → SQS FIFO → worker → clinic・drug・マッチングモデル → 返信](https://raw.githubusercontent.com/DigiMan-Hackathon-2026/line-agent/main/docs/images/doredore-ops-1-photo-flow.png)

## フォルダ構成

```
line-agent/         이상무（イ・サンム）· 찍으면 안심の前段階、LINE旅行秘書の記録（お店の候補・AI電話予約、最新コードはチームのリポジトリ）
idea/
├── doil/       최도일（チェ・ドイル）
│   ├── subway/          1. 地下鉄案内サービス
│   └── omiyage-seoul/   2. オミヤゲ・ソウル
├── sion/       한시온（ハン・シオン）
├── sangmu/     이상무（イ・サンム）
│   └── kokoseoul/       1. 地下鉄案内サービス（ココソウル：案内・クエスト・スタンプ）
├── jonghoon/   임종훈（イム・ジョンフン）
│   └── handcarry/       3. ハンドキャリー仲介
├── minyoung/   허민영（ホ・ミニョン）
└── yeeun/      유예은（ユ・イェウン）
```

自分のフォルダにデモのコードや企画書を入れてください。空のフォルダには、git がフォルダを残せるように `.gitkeep` だけが入っています。

## アイデア一覧

2026年11月22日の会議で出たアイデアの一覧です。

| # | アイデア | 提案者 | 状況 |
|---|---|---|---|
| 1 | 地下鉄案内サービス | 최도일, 한시온, 이상무 | デモ3種 |
| 2 | オミヤゲ・ソウル | 최도일 | デモあり |
| 3 | ハンドキャリー仲介（円安活用） | 임종훈 | 企画書（PRD）、デモあり |
| 4 | クスリ | 허민영 | デモあり |
| 5 | 代わりに伝えて（대신전해） | 허민영 | デモあり |
| 6 | ことばの温度（말의 온도） | 허민영 | デモあり |
| 7 | Tasuke（人をつなぐ） | 要確認 | デモあり |
| 8 | ソウル日和 | 유예은 | 企画書あり |

### 1. 地下鉄案内サービス（方向判定＋スタンプ／クエスト＋3D）

- **提案:** 최도일, 한시온, 이상무
- **内容:** ホームの案内板を撮ると「この電車に乗っていいか」を日本語で判定する。3Dマップで電車を追いかけ、駅に着いたらスタンプとクエストを集める。APIをつないで、実際の運行状況に合わせて案内する。
- **根拠:** 7号線の終着駅表記の事例（長岩／石南 方面）
- **コード:** [`idea/doil/subway`](idea/doil/subway)、[`idea/sangmu/kokoseoul`](idea/sangmu/kokoseoul)（ココソウルのウェブ／モバイル、クエストのウェブ・モバイルデモのコード）
- **デモ:**
  - 地下鉄アプリ: https://subway-seven-drab.vercel.app
  - 3D: https://subway-seven-drab.vercel.app/#ride
  - クエスト（Web）: https://yeogiseoul-platform-preview-hjyvtena9-koko-seoul.vercel.app/quests
  - クエスト（モバイル）: https://yeogiseoul-platform-preview-j8m5otr50-koko-seoul.vercel.app/mobile-preview

`subway` デモについて:
- 1ファイルの Web アプリ（PWA）で、日本語と韓国語を切り替えられます。
- 案内板の文字認識は端末の中で行います。まずブラウザの `TextDetector`（Apple 端末では Apple Vision）を使い、使えない場合は Tesseract.js に切り替えます。
- カメラは HTTPS か localhost でしか起動しません。
- 3D画面は Three.js で描いています。Chrome のグラフィック アクセラレーションをオンにしてください。
- 路線の判定、記録の統計、コレクションはデモ用のデータです。

### 2. オミヤゲ・ソウル

- **提案:** 최도일
- **内容:** 人数・予算・日持ちを入力すると配るお土産をおすすめし、売っている店と韓国語の購入フレーズまで案内する。
- **コード:** [`idea/doil/omiyage-seoul`](idea/doil/omiyage-seoul)（企画と機能仕様はフォルダ内の `README.md`、`PLAN.md`、韓国語）
- **デモ:** https://omiyage-seoul.vercel.app/seoul-color.html （パステル版: https://omiyage-seoul.vercel.app）

### 3. ハンドキャリー仲介（円安活用）

- **提案:** 임종훈
- **内容:** 日本人旅行者が日本限定の商品を持ってきて韓国の購入者に渡し、ウォンで精算を受ける。
- **状況:** 企画書（PRD）あり、デモあり
- **コード:** [`idea/jonghoon/handcarry`](idea/jonghoon/handcarry)（デモ画面と説明は [`idea/jonghoon/README.md`](idea/jonghoon/README.md)、韓国語）
- **デモ:** https://handcarry-prototype.vercel.app/buyer
- **検討が必要:** 本人確認、購入の証明、安全な受け渡し方法

### 4. クスリ

- **提案:** 허민영
- **内容:** 日本の常備薬と同じ成分の韓国の薬を探してくれる。
- **状況:** デモあり（文字認識・薬局マップは仮のデモ）

### 5. 代わりに伝えて（대신전해）

- **提案:** 허민영
- **内容:** 言いにくいキャンセルや断りを、AIがメッセージや電話で代わりに伝える。
- **状況:** デモあり（実際の送信は仮のデモ）

### 6. ことばの温度（말의 온도）

- **提案:** 허민영
- **内容:** 恋愛シミュレーションで学ぶ生活の韓国語。話すとAIが採点し、恋人キャラクターが直してくれる。
- **状況:** デモあり（音声機能は Chrome でのみ動作）

### 7. Tasuke（人をつなぐ）

- **提案:** 要確認（デモは한시온が共有）
- **内容:** 位置情報をもとに、「言葉が通じない」「道に迷った」といった助けの依頼と、助けられる人をつなぐ。
- **デモ:** https://tasuke-two.vercel.app/
- **備考:** 1番に「困ったときに人が助ける機能」として組み込める

### 8. ソウル日和

- **提案:** 유예은（21日の企画案）
- **内容:** 日本人の中高年女性向けの、AIによるオーダーメイドのソウル旅行アプリ。好みに合わせたおすすめ、日本語での移動案内、メニューや案内文を撮って翻訳し、文化的な背景も説明する。
- **状況:** 企画書あり

## デモの起動

静的ファイルなので、ビルドせずに開けます。カメラとサービスワーカーを使うときは、ローカルサーバーで開いてください。

```bash
cd idea/doil/subway
python3 -m http.server 8000
# http://localhost:8000
```
