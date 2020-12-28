1. Ubuntu用のファイルをダウンロードします。<br>
  [ダウンロードリンク](https://firestorage.jp/download/1599167b8a2b026565f846c426f75f197e7a0dac) <br>
2. ダウンロードしたファイルを解凍します。 <br>
  `tar zxvf KABURAGI_1.5.0.1.tar.gz` <br>
3. 解凍したフォルダに移動します。 <br>
  `cd KABURAGI` <br>
4. configureファイルに実行権限を付与します。
  `chmod +x ./configure` <br>
5. configureファイルを実行します。
  `./configure` (実行中にパスワードを聞かれます) <br>
  必要なパッケージをインストールするので <br>
  必要に応じて「y」を入力してください。 <br>
6. makeを実行します。 <br>
  `make` <br>
7. make plug-inを実行します。 <br>
  `make plug-in` <br>
8. make installを管理者権限で実行します。 <br>
  `sudo make install` <br>
9. make shortcutを**_ユーザー権限_**で実行します。 <br>
  `make shortcut` (sudoは付けないでください) <br>
成功したらデスクトップにショートカットが作成されます。
![デスクトップのショートカット](https://camo.githubusercontent.com/ca9f05e9a6641d7389407d7b1e590598aae72873/68747470733a2f2f64336a3576776f6d6566763436632e636c6f756466726f6e742e6e65742f70686f746f732f6c617267652f3835373736303733302e706e673f31343033343137313230) <br>
![起動画面](https://camo.githubusercontent.com/6f57e99ac6c1c59ffe9fefea014e44aac475d624/68747470733a2f2f64336a3576776f6d6566763436632e636c6f756466726f6e742e6e65742f70686f746f732f6c617267652f3835373736303733372e706e673f31343033343137313233)