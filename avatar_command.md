# アバターコマンド
このプロジェクトのアバターには、マインクラフトのチャット欄に入力することで実行できるコマンドがあります。
この記事では、これらのコマンドについて解説します。

## Figuraコマンド
[Figura](https://modrinth.com/mod/figura)には、チャット欄で実行できるコマンドが用意されています。

```
/figura
```

サブコマンドとして、様々な機能が用意されていますが、このページで特に重要なのは`run`コマンドです。

```
/figura run <code>
```

このコマンドを使用すると、現在適用中のアバターに対して任意のコードを実行できます。

## アバターコマンド一覧
### pings.enableZombiesMode()
```
/figura run pings.enableZombiesMode()
```
Zombiesモードを有効化します。
このモードは、[Hypixel Zombies](https://w.atwiki.jp/hypixeljp/pages/225.html)で利用でき、アバターをHypixel Zombies向けに適用します。
詳しくは、[Zombiesモードの記事](https://github.com/Gakuto1112/FiguraBlueArchiveCharacters/wiki/zombies_mode)をご覧ください。

### pings.disableZombiesMode()
```
/figura run pings.disableZombiesMode()
```
Zombiesモードを無効化します。

Zombiesモードについては、[Zombiesモードの記事](https://github.com/Gakuto1112/FiguraBlueArchiveCharacters/wiki/zombies_mode)をご覧ください。

### pings.setHaloForceRender()
```
/figura run pings.setHaloForceRender([true|false])
```
ヘイローの強制描画モードを設定します。

このアバターには、ヘイロー（頭の輪っか）がありますが、影Modを適用した際にヘイローの影ができないように制御されています。
それ故に、一部Mod環境下ではヘイローが描画されないことがあります。
その場合に、こちらのコマンドでヘイローを強制的に描画させてください。

## applyAvatar()
```
/figura run pings.setHaloForceRender(<プレイヤー名: string>)
```
**（これはデバッグ用のコマンドです。リリース用のアバターでは使用できません。）**

指定されたプレイヤーに現在適用中のアバターのコピーを適用させます。
適用されたプレイヤーは、ローカル上であたかもFBACを使用しているかのように振る舞われます。

引数としてアバターを適用させるプレイヤー名を指定します。
英字の大文字・小文字は区別されます。

プレイヤー名を指定しない場合、視線が合っているプレイヤーが対象となります。
20ブロック先までが検索対象となります。

このコマンドを正しく使うためにはFiguraの設定より、**デバッグモードとチャットメッセージを有効にする必要があります。**
