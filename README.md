# UTSUROI

UTSUROIデスクトップアプリの公式配布リポジトリです。

> [!WARNING]
> 現在はアルファ版です。予期しない不具合や仕様変更が発生する可能性があります。

## ダウンロード

[Releases](https://github.com/Anti-Pattern-Inc/UTSUROI-APP/releases) から最新版をダウンロードしてください。

現在公開しているのは、Intel MacとApple Silicon Macの両方に対応した署名なしのmacOS Universal版と、Linux x64 AppImage版です。

## macOSへのインストール・更新

1. UTSUROIが起動中の場合は終了します。
2. DMGを開き、`UTSUROI.app`を`Applications`へドラッグします。
3. 旧バージョンがある場合は「置き換える」を選択します。

アプリ本体を置き換えても、設定やログイン情報は保持されます。

このアルファ版はApple Developer IDによる署名・公証を行っていません。初回起動でブロックされた場合は、一度起動を試したあと、**システム設定 → プライバシーとセキュリティ → このまま開く**から許可してください。会社などが管理するMacでは、管理ポリシーにより許可できない場合があります。

新しいバージョンがある場合、アプリの設定画面からReleasesページを開けます。更新は新しいDMGをダウンロードし、同じ手順で置き換えてください。

## Linuxへのインストール・更新

AppImageをダウンロードし、実行権限を付けて起動します。

```sh
chmod +x UTSUROI-*.AppImage
./UTSUROI-*.AppImage
```

Linux版はアプリ内の更新確認に対応しています。更新を適用できない環境では、新しいAppImageをダウンロードして古いファイルと置き換えてください。

## ファイルの確認

各ReleaseにはOS別のSHA-256ファイルを添付しています。ダウンロードしたアプリと同じフォルダで次を実行すると、ファイルを確認できます。

```sh
shasum -a 256 -c SHA256SUMS-macOS.txt
sha256sum -c SHA256SUMS-Linux.txt
```

このリポジトリは配布専用です。アプリケーションのソースコードは含まれていません。
