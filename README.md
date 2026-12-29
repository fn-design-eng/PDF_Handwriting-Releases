# PDF手書き — Windows配布版

PDFに手書き・文字・図形・画像/PDFスタンプ等の注釈を追加し、保存・印刷するWindowsアプリです。

[最新の配布版をダウンロード](https://github.com/fn-design-eng/PDF_Handwriting-Releases/releases/latest)

## 使用方法

配布ページから使いたい形式を選んでください。

- ポータブル版はZIPまたは7zを、書き込み可能なフォルダーへすべて展開し、`PDF手書き-portable/PDF手書き.exe`を起動します。
  更新する場合は、PDFを保存してPDF手書きの全ウィンドウを閉じます。新版を展開し、`PDF手書き-portable` の中身を、現在の `PDF手書き.exe` があるフォルダーに上書きコピーします。元のフォルダーと `Stamps` は残し、同じ場所の `PDF手書き.exe` を起動してください。
- インストール版は`_x64_setup.exe`で終わるセットアップを実行します。管理者権限の確認後、Program Filesにインストールします。

Windows 10/11 x64とMicrosoft Edge WebView2 Runtimeが必要です。文字注釈・日付スタンプにはWindowsのMSゴシック・MS P明朝を利用します。フォントファイルは同梱しません。

両版の起動にはMicrosoft Visual C++ ランタイム（v14、x64）も必要です。セットアップでは不足時だけ導入を案内します。ポータブル版で「MSVCP140.dll が見つからない」などのエラーが出た場合や、古いランタイムで起動できない場合は、[Microsoft公式のx64版をダウンロード](https://aka.ms/vc14/vc_redist.x64.exe)し、`vc_redist.x64.exe` を実行してインストールした後、PDF手書きを起動し直してください。

ポータブル版はEXE、`bin`、`licenses`、利用案内・対応ソースを含むフォルダー一式を保持してください。使い方は同梱の`README.txt`、変更点は各リリースの案内をご覧ください。

アプリとセットアップのEXEはAuthenticode未署名です。ダウンロードしたファイルのSHA-256は、同じリリースの`SHA256SUMS.txt`にある同名ファイルの値と照合できます。

## 利用条件

公式セットアップとポータブル版一式の第三者への再配布は許可していません。紹介する場合は、このページのリンクを共有してください。

自作部分は[MITライセンス](LICENSE)で利用・改変・再配布できます。第三者成分にはそれぞれの条件を適用します。第三者の許諾・著作権・NOTICEと必要な対応ソースは、配布アーカイブへ同梱しています。再配布が認められた成分を配布する場合は、該当する表記と対応ソースを保持してください。

本ソフトウェアは、Independent JPEG GroupおよびFreeType Teamの成果を一部利用しています。該当成分を含めて再配布する場合は、同梱の許諾本文に加えて次の謝辞も配布文書に保持してください。

- This software is based in part on the work of the Independent JPEG Group.
- This software is based in part on the work of the FreeType Team.

## このリポジトリの内容

ここには配布物・利用案内・配布記録を保存します。アプリの開発リポジトリはPrivateで維持しています。GitHubが自動生成するSource code ZIP/tar.gzには、この配布用リポジトリの案内・記録を収録します。MPL対象等の第三者対応ソースは、配布アーカイブ内の`third-party-sources.zip`から無償取得できます。
