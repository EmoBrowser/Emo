# キャラクター追加ガイド

[Emoの紹介ページに戻る](README.md)

好きなキャラクターの表情画像19枚を用意し、ZIPにまとめてEmoに追加できます。

## 追加方法

1. 表情画像を用意します。AIで作成するか、手持ちの画像を使用してください。
2. 画像をZIPにまとめます。下のZIP作成用プロンプトを利用できます。
3. 左メニューの **キャラクター → キャラクターを追加** または **設定 → キャラクター → ＋ キャラクターを追加（ZIP）** でZIPを展開せずに選択します。

<img src="assets/04-characters.png" alt="キャラクター追加画面" width="680">

### 追加したキャラがスレ住人に割り当てられないとき

「キャラクタープリセット」が「標準のみ」になっていると、追加キャラは自動割り当ての対象から外れます。「追加のみ」か、使いたいキャラを含むプリセットを選んでください。

## 必要な表情画像

追加用ZIPに必要な表情は下記の19種類です。カスタム感情の画像は、キャラを追加した後にアプリで別途設定できます。

**19種類・透過PNG・256 × 256 px・1枚1 MiB以下**（ZIPは16 MiB以下）

<table>
<tr>
<td align="center"><img src="assets/guide-01-G01.png" width="92" alt="通常"><br><strong>通常</strong><br><code>G01.png</code></td>
<td align="center"><img src="assets/guide-01-G02.png" width="92" alt="発言"><br><strong>発言</strong><br><code>G02.png</code></td>
<td align="center"><img src="assets/guide-01-G03.png" width="92" alt="微笑み"><br><strong>微笑み</strong><br><code>G03.png</code></td>
<td align="center"><img src="assets/guide-01-G04.png" width="92" alt="真顔"><br><strong>真顔</strong><br><code>G04.png</code></td>
<td align="center"><img src="assets/guide-01-G05.png" width="92" alt="横目"><br><strong>横目</strong><br><code>G05.png</code></td>
</tr>
<tr>
<td align="center"><img src="assets/guide-01-G06.png" width="92" alt="半目"><br><strong>半目</strong><br><code>G06.png</code></td>
<td align="center"><img src="assets/guide-01-G07.png" width="92" alt="思案"><br><strong>思案</strong><br><code>G07.png</code></td>
<td align="center"><img src="assets/guide-01-G08.png" width="92" alt="脱力"><br><strong>脱力</strong><br><code>G08.png</code></td>
<td align="center"><img src="assets/guide-01-G09.png" width="92" alt="説明"><br><strong>説明</strong><br><code>G09.png</code></td>
<td align="center"><img src="assets/guide-01-G10.png" width="92" alt="熱弁"><br><strong>熱弁</strong><br><code>G10.png</code></td>
</tr>
<tr>
<td align="center"><img src="assets/guide-01-E01.png" width="92" alt="喜び"><br><strong>喜び</strong><br><code>E01.png</code></td>
<td align="center"><img src="assets/guide-01-E03.png" width="92" alt="悲しみ"><br><strong>悲しみ</strong><br><code>E03.png</code></td>
<td align="center"><img src="assets/guide-01-E05.png" width="92" alt="期待"><br><strong>期待</strong><br><code>E05.png</code></td>
<td align="center"><img src="assets/guide-01-E09.png" width="92" alt="不満"><br><strong>不満</strong><br><code>E09.png</code></td>
<td align="center"><img src="assets/guide-01-E10.png" width="92" alt="激怒"><br><strong>激怒</strong><br><code>E10.png</code></td>
</tr>
<tr>
<td align="center"><img src="assets/guide-01-C01.png" width="92" alt="疑問"><br><strong>疑問</strong><br><code>C01.png</code></td>
<td align="center"><img src="assets/guide-01-C04.png" width="92" alt="笑い"><br><strong>笑い</strong><br><code>C04.png</code></td>
<td align="center"><img src="assets/guide-01-S01.png" width="92" alt="グギィ！"><br><strong>グギィ！</strong><br><code>S01.png</code></td>
<td align="center"><img src="assets/guide-01-S05.png" width="92" alt="絶望"><br><strong>絶望</strong><br><code>S05.png</code></td>
<td></td>
</tr>
</table>

## AIに依頼する

### 表情画像を作成する

作りたいキャラクターの画像や設定と一緒に、以下のプロンプトを画像生成AIに送ってください。コード欄のコピー機能で全文をコピーできます。

<details>
<summary>画像生成用プロンプト</summary>

```text
添付した作成対象のキャラクター画像を基準に、Emoで使用する19種類の表情画像を作成してください。元画像がない場合は、私のキャラクター指定に従ってください。

・顔、髪型、髪色、体型、衣装を全画像で統一する。
・同じ正方形のバストアップ構図を基本にし、顔の大きさ、目の高さ、人物の位置を揃える。表情や仕草は明確に描き分ける。
・背景は完全に透過させ、文字や透かしを入れない。
・透過PNG、256×256px、1枚1 MiB以下。19枚を個別の画像にして、次のファイル名で用意する。画像生成だけで対応できない場合は、後でファイル加工を行う。
・同じ画像を複数の表情に流用しない。

G01.png：通常（自然な無表情）
G02.png：発言（話している口元）
G03.png：微笑み（穏やかな笑顔）
G04.png：真顔（真剣で冷静）
G05.png：横目（横をちらりと見る）
G06.png：半目（目を半分閉じる）
G07.png：思案（考え込む仕草）
G08.png：脱力（力が抜けた表情）
G09.png：説明（落ち着いて説明する）
G10.png：熱弁（熱意を込めて語る）
E01.png：喜び（嬉しさが伝わる笑顔）
E03.png：悲しみ（眉尻が下がる悲しい顔）
E05.png：期待（目を輝かせて待つ）
E09.png：不満（不服そうに眉を寄せる）
E10.png：激怒（強い怒り）
C01.png：疑問（首をかしげる）
C04.png：笑い（思わず吹き出す）
S01.png：グギィ！（羨ましくて悔しい、歯を食いしばる）
S05.png：絶望（望みを失い、虚脱した表情）
```

</details>

### 標準キャラクターと絵柄を合わせる（任意）

参考PNGを保存し、作成対象の画像と区別して添付します。以下の追加プロンプトを画像生成用プロンプトに追記してください。

<table>
<tr>
<td align="center"><a href="assets/guide-01-G01.png"><img src="assets/guide-01-G01.png" width="76" alt="標準 01"><br>標準 01 PNG</a></td>
<td align="center"><a href="assets/guide-02-G01.png"><img src="assets/guide-02-G01.png" width="76" alt="標準 02"><br>標準 02 PNG</a></td>
<td align="center"><a href="assets/guide-03-G01.png"><img src="assets/guide-03-G01.png" width="76" alt="標準 03"><br>標準 03 PNG</a></td>
<td align="center"><a href="assets/guide-04-G01.png"><img src="assets/guide-04-G01.png" width="76" alt="標準 04"><br>標準 04 PNG</a></td>
<td align="center"><a href="assets/guide-05-G01.png"><img src="assets/guide-05-G01.png" width="76" alt="標準 05"><br>標準 05 PNG</a></td>
</tr>
<tr>
<td align="center"><a href="assets/guide-06-G01.png"><img src="assets/guide-06-G01.png" width="76" alt="標準 06"><br>標準 06 PNG</a></td>
<td align="center"><a href="assets/guide-07-G01.png"><img src="assets/guide-07-G01.png" width="76" alt="標準 07"><br>標準 07 PNG</a></td>
<td align="center"><a href="assets/guide-08-G01.png"><img src="assets/guide-08-G01.png" width="76" alt="標準 08"><br>標準 08 PNG</a></td>
<td align="center"><a href="assets/guide-09-G01.png"><img src="assets/guide-09-G01.png" width="76" alt="標準 09"><br>標準 09 PNG</a></td>
<td align="center"><a href="assets/guide-10-G01.png"><img src="assets/guide-10-G01.png" width="76" alt="標準 10"><br>標準 10 PNG</a></td>
</tr>
</table>

画像をクリックし、PNGのダウンロードボタンから保存できます。

<details>
<summary>絵柄統一用の追加プロンプト</summary>

```text
添付したEmo標準キャラクターのPNGは絵柄の参考資料です。作成対象のキャラクターとは区別してください。線画の太さ、頭身、デフォルメの度合い、色彩、陰影、描き込みの密度、表情の表現方法、構図や余白を参考画像に合わせてください。ただし参考キャラクターの容姿や衣装はコピーせず、作成対象の固有の特徴を維持してください。
```

</details>

### 画像をリネームしてZIPにする

用意した19枚の画像と一緒に、ファイル加工に対応したAIに送ってください。

<details>
<summary>ZIP作成用プロンプト</summary>

```text
添付したキャラクターの表情画像を、Emoのキャラクター追加用ZIPとして加工してください。
・表情と対応するファイル名を確認し、以下の19枚にリネームする。
・すべて透過PNG、256×256px、1枚1 MiB以下にする。必要な場合は構図を保って余白調整・縮小し、人物を変形させない。元絵を描き直さない。
・19枚に重複がなく、背景透過されていることを確認する。不足や判別不能な画像がある場合は報告する。
・character.json（UTF-8）を作成し、{"name":"キャラクター名","keywords":[],"scope":"from","only":false} の名前を希望の表示名（64文字以内・既存キャラクターと重複しない名前）に変更する。指定がなければ名前を確認する。
・Emoで書き出したキャラクターZIPを参考資料として添付している場合は、その構成に従う。
・ZIP直下にcharacter.jsonと19枚のPNGを収録し、余計なファイルや親フォルダーを含めない。ZIPは16 MiB以下にし、ダウンロードできるファイルとして渡す。

G01.png：通常
G02.png：発言
G03.png：微笑み
G04.png：真顔
G05.png：横目
G06.png：半目
G07.png：思案
G08.png：脱力
G09.png：説明
G10.png：熱弁
E01.png：喜び
E03.png：悲しみ
E05.png：期待
E09.png：不満
E10.png：激怒
C01.png：疑問
C04.png：笑い
S01.png：グギィ！
S05.png：絶望
```

</details>

作成したZIPを追加方法の手順3で選択してください。

[Emoの紹介ページに戻る](README.md)
