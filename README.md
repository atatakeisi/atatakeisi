# atatakeisi

音響機材をどう積むか、手のひらサイズのロボットをどう動かすか。身近な疑問を、ブラウザで試せるアプリや電子工作にしています。

## Loadform 2 ｜ 音響機材の積載シミュレーション

先に降ろしたい機材を、ほかのケースを動かさずに取り出せるでしょうか。架空の機材16点をドラッグして並べ替え、積み込みと荷降ろしの順番を試せます。

**[ブラウザで試す](https://atatakeisi.github.io/Loadform2/)**　·　[操作ガイド](https://atatakeisi.github.io/Loadform2/guide.html)　·　[ソースコード](https://github.com/atatakeisi/Loadform2)　·　[Lean 4 で検証した範囲](https://github.com/atatakeisi/Loadform2/blob/main/formal/README.md)

> 架空の条件で試すための試作品です。荷崩れや軸重などの安全性は判定できません。実際の運搬には使えません。

[![Loadform 2 の積載計画画面。荷室内の機材配置と積み込み順](https://atatakeisi.github.io/Loadform2/guide-plan.png)](https://atatakeisi.github.io/Loadform2/)

Rust · WebAssembly · WebGL · Lean 4

## ブラウザで使えるツール

| 作品 | できること | コード |
| --- | --- | --- |
| [Rustani](https://atatakeisi.github.io/Rustani/) | ブラウザで表を作って計算する。GridCraft をもとにした非公式の改変版です。 | [Rustani](https://github.com/atatakeisi/Rustani) |
| [Rust-TAX](https://atatakeisi.github.io/Rust-TAX/) | TikTok ライバー向けに、配信収入から税金や国民健康保険料の目安を試算する。 | [Rust-TAX](https://github.com/atatakeisi/Rust-TAX) |
| [GitHub 超入門](https://atatakeisi.github.io/Github_SuperGuide/) | GitHub の基本を初めての人向けに解説。 | [Github_SuperGuide](https://github.com/atatakeisi/Github_SuperGuide) |

## M5Stack で作るロボット

### ちびスタックちゃん

ATOMS3R と Atomic Echo Base で動く小さなロボットです。C++ 版から、録音後の音声解析を Rust に移植しました。

[Rust と C++ の混在版](https://github.com/atatakeisi/chibi-stackchan-rust)　·　[C++ 版](https://github.com/atatakeisi/chibi-stackchan)　·　[USB・OTA 更新ガイド](https://atatakeisi.github.io/chibi-stackchan-updates/)

### 四足歩行ロボット

ATOM S3 から SCS0009 サーボを制御し、Wi-Fi 経由でブラウザから操作します。

[8軸コントローラー](https://github.com/atatakeisi/ATOMS30009)　·　[サーボ制御と Web UI](https://github.com/atatakeisi/ATOMS3_SCS0009)

---

[公開リポジトリ一覧](https://github.com/atatakeisi?tab=repositories&type=public)　·　[Loadform 旧版](https://github.com/atatakeisi/Loadform)
