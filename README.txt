TABLE TRAINER v2

GitHub Pagesへの配置:
1. このZIPを解凍
2. 中の index.html / manifest.webmanifest / sw.js をリポジトリ直下へアップロード
3. 既存ファイルは同名なら置き換える
4. Settings > Pages > main / (root) を保存
5. https://ユーザー名.github.io/リポジトリ名/ を開く

OCRはTesseract.jsをCDNから読み込み、ブラウザ内で実行します。初回は通信が必要です。
この版は数字OCRの結果を座標付きマーカーに変換します。テーブル形状・柱・壁の意味理解を行う生成AIではありません。検出結果は必ず人が確認してください。
学習履歴はブラウザのlocalStorageに保存されます。ブラウザのデータ消去で失われることがあります。
