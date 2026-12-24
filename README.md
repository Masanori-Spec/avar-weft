# AvarWeft | 可変フォントのデザイン軸を揃える

[配布ZIPをダウンロード](./AvarWeft-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 実ネイティブ証拠PDF（配布ZIP内: `examples/proof.pdf`） · 共有軸レビュー（配布ZIP内: `examples/duet/review.html`） · 保護ノット追加（配布ZIP内: `examples/pinned/review.html`） · 恒等マップ（配布ZIP内: `examples/identity/review.html`） · HOLD（配布ZIP内: `examples/hold/review.html`） · 設計・差分（配布ZIP内: `METHODS.md`） · 検証（配布ZIP内: `VERIFICATION.md`） · [MIT](LICENSE)

複数の可変フォントで同じ「太さ」の調整意図を共有したい。でも各書体のwghtユーザー尺度の最小・標準・最大が異なるため、同じ数値でもデザイン空間での位置は異なります。

AvarWeftは、**各書体の指定ユーザー位置を許容されるデザイン軸位置へ変換する、最少レコードの共有OpenType avar v1マップ**を設計します。保護ノット、増加条件、F2DOT14で厳密に表される指定点を守り、同じレコード数なら指定目標からの加重偏差費用を最小化。合成可変TTFで実際のHarfBuzz/FreeTypeを検証します。

## まず見る

1. ZIPを全展開してexamples/proof.pdfとexamples/duet/review.htmlを開く
2. Reedのwght[100,500,900]とLoamの[200,400,800]で共有。既定の恒等マップに対する12件の違反を0に、任意ノット2つを追加した全5レコード、偏差費用0。x=-8192→-12288とx=8192→4096
3. examples/duet/native内の-source.ttfと-planned.ttfは、元の可変書体とavar追加版。実アプリへのフォントインストールはしていない。フォントを直接開くか検証コマンドで読む
4. pinnedでは保護ノット追加により6レコード、identityは3つの必須恒等レコードのみ、HOLDでは不可能な保護ノットを自動緩和しない

**重要な実測注意点:** 追加プローブLoamの375→正規化−3072はHarfBuzz・FreeType C APIで一致。ただしPillowの分数参照362.5は362整数と同じ結果になり、96pxで620画素・進み幅1pxの差。整数指定ペアは全ラスタ一致、分数座標はC APIで厳密確認した上でPillowの結果を区別して記録。任意のアプリで分数入力の描画一致を保証しません。

## 自作の軸契約

Python 3.10以上・標準ライブラリのみ。Windowsはpy -3。

    python3 avarweft.py examples/duet.json my-review
    python3 -m unittest discover -s tests -v

出力先は未作成ディレクトリ。成功0、解なし3、入力/ファイルエラー2。JSON軸マップ、HTML計画を出力。既存フォントを直接変更しません。

- knots: 3～18の昇順x（F2DOT14整数、−16384…16384）、1～6の許可y、required真偽値。−16384、0、16384は同じyの必須レコード
- faces: 1～5。id、axis=[min,default,max]（1～1000の厳密昇順整数）、probes（1～16のuser位置・許容lo/hi・目標prefer・0～10000の偏差cost）
- 既定正規化xが厳密F2DOT14になる整数user位置のみ、補間yも宣言プローブでは厳密F2DOT14整数。x/yは16384で割ると通常の正規化値。増加yのマップに限定
- 最少レコード数 → 全指定点の加重絶対偏差 → 安定マップ順

## 限界

1軸wght、avar v1、厳密増加、明示候補・有限プローブ。プローブ間の任意位置の誤差評価、avar v2/多軸/任意フォントの互換性、既存avarの保護・統合、光学的な黒みや字幅の等しさ、アプリ間の分数指定、GUI/他版、実需要は未検証。Synthetic TTFはオリジナルの矩形字形で、他者の商用フォントは使用していません。
