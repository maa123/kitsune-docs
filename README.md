# kitsune-docs

## KitsuneBot

### 目次

1. [画像関連](#画像関連)
2. [テキスト関連](#テキスト関連)
3. [ランダム選択](#ランダム選択)
4. [情報取得](#情報取得)
5. [その他](#その他)

### 画像関連

#### 画像生成

| コマンド | 説明 |
| --- | --- |
| `@kita_kitsune gen_flux` <br> `プロンプト` | FLUX.1を使用して画像を生成します。 |
| `@kita_kitsune gen_xl` <br> `プロンプト` | SDXLを使用して画像を生成します。 |

#### 画像添付

画像を添付する必要があります。

| コマンド | 説明 |
| --- | --- |
| `@kita_kitsune _image` | 画像を分析し、内容を説明します。 |
| `@kita_kitsune _image` <br> `質問文` | 画像についての質問に回答します。 |
| `@kita_kitsune re_image` | 画像からプロンプトを生成し、画像生成を実行します。 |

#### 画像編集

| コマンド | 説明 |
| --- | --- |
| `@kita_kitsune _imgedit` <br> `プロンプト` | 画像を編集します。<br>画像を添付しない場合、前回の編集結果を編集します。 |
| `@kita_kitsune _imgedit_ltl` <br> `プロンプト` | 直近のLTLの画像を編集します |

#### 3Dモデル生成

画像を一枚添付する必要があります。

| コマンド | 説明 |
| --- | --- |
| `@kita_kitsune gen_3d` | 画像から3Dモデルを生成します。 |


### テキスト関連

#### LTL予測

| コマンド | 説明 |
| --- | --- |
| `@kita_kitsune gen_ltl` | 直近のLTLから次の投稿を予測します。 |
| `@kita_kitsune gen_ltl self` <br> `文章` | 直近のLTLと文章から、ユーザーの次の投稿を予測します。 |

#### 会話機能

| コマンド | 説明 |
| --- | --- |
| `@kita_kitsune プロンプト` | プロンプトに対して応答します。 <br> この機能では内部でWeb検索や画像生成、コード実行などを行うことがあります。 |
| `@kita_kitsune モデル名` <br> `プロンプト` | 指定したAIモデルを使用して応答します。 |

##### モデル名

| モデル名 | 説明 |
| --- | --- |
| `4.1` | GPT-4.1 nanoを使用します |
| `grok` | Grok 4.3 を使用します |
| `inkling` | Inkling 2 Small を使用します |
| `qwen3` | Qwen3-30B-A3Bを使用します |
| `qwen4` | Qwen4-35B-A3Bを使用します |
| `r1` | DeepSeek R1 distill Llama 70Bを使用します |
| `v4f` | DeepSeek V4 Flash 0731を使用します |
| `v4.1f` | DeepSeek V4.1 Flash 1017を使用します |
| `nova` | Amazon Nova Microを使用します |
| `ergo` | Amazon Ergoを使用します |
| `haiku` | Claude Haiku 5.5を使用します |
| `mercury` | Mercury 2.5を使用します |
| `2.5` | Gemini 2.5 Flashを使用します |
| `3.5` | Gemini 3.5 Flash-Liteを使用します |
| `3.6` | Gemini 3.6 Flashを使用します |
| `3.7` | Gemini 3.7 Flashを使用します |
| `3.8` | Gemini 3.8 Flashを使用します |
| `gemini4` | Gemini 4 Argonを使用します |
| `carbon` | Gemini 4 Carbonを使用します |
| `hydrogen` | Gemini 4 Hydrogenを使用します |
| `gpto` | gpt-oss-120bを使用します |
| `gpt5` | GPT-5 Nanoを使用します |
| `gpt54` | GPT-5.4 Nanoを使用します |
| `luna` | GPT-6 Lunaを使用します |
| `pro` | GPT-6 Luna Proを使用します |
| `mimo2` | Mimo V2.6 Flashを使用します |
| `muse` | Muse Emberを使用します |
| `glm53` | GLM 5.3 Flashを使用します |
| `nvidia` | NVIDIA Nemotron 3.5 Lightningを使用します |
| `lfm25` | LFM2.5-24B-A2Bを使用します |

#### YouTube関連

| コマンド | 説明 |
| --- | --- |
| `@kita_kitsune _youtube` <br> `動画IDまたはURL` | 指定されたYouTubeの動画内容の要約を作成します。 |
| `@kita_kitsune _youtube_img` <br> `動画IDまたはURL` | 指定されたYouTubeの動画内容を表す画像を生成します。 |

### ランダム選択

| コマンド | 説明 |
| --- | --- |
| `きたきつね、選べ` <br> `選択肢1` <br> `選択肢2` | 選択肢から1つをランダムに選びます。|
| `select` <br> `選択肢1` <br> `選択肢2` ... | 選択肢から1つを選び、何番目かも表示します。 |
| `~いい？` | 「いい？」で終わる質問に回答します。 |
| `数字d数字` | サイコロを振ります。 <br> 例: `2d6` |

### 情報取得

| コマンド | 説明 |
| --- | --- |
| `@kita_kitsune _search` <br> `キーワード` | キーワードに一致する投稿を検索します。 |
| `@kita_kitsune _search` | 添付画像に類似した投稿を検索します。 |
| `@kita_kitsune _mediacount` | ユーザーのメディアファイル保存容量を表示します。 |
| `@kita_kitsune _getloc` | Botが接続しているサーバーの所在地を表示します。 |

### その他

#### JavaScript実行機能

V8エンジンを使用します。
Web APIなどは使用できません。

| コマンド | 説明 |
| --- | --- |
| `#script` <br> `JavaScriptコード` | JavaScriptを実行します。 |
