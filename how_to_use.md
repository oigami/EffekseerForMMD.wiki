# 使い方
まだ、導入をしていない方は先に[導入方法](https://github.com/oigami/EffekseerForMMD/wiki/introduction_method)を読んでください。

efkファイルの読み込みはドラッグ＆ドロップで読み込みます。読み込みに成功した場合、モデル操作欄にそのファイル名が表示されます。

# ボーン
### センターボーン
通常と同じく、オブジェクトの位置を示します。違いは一切ありません。

### 再生ボーン
現在のY座標を<font color="DarkBlue">Effekseerのフレーム数</font>として処理します。  
Y座標が0から100に増加している時、その間がベジェ曲線で補完され、その数値が<font color="DarkBlue">現在のフレーム</font>になります。  
あるフレームで止めたとき、Y座標が50だった場合、描画されるものは<font color="DarkBlue">Effekseerの50フレーム目</font>に相当します。

また、逆再生をすることはできません。表示されるのは前回の数値以上になっているときのみです。  
例えば、Y座標が100から0に減少している間は、表示されません。  
しかし、Y座標が50から50と変化しない場合は、常に<font color="DarkBlue">50フレーム目</font>が表示されます。

基本的にY座標のみで<font color="DarkBlue">現在のフレーム</font>が決まりますが、再生速度はベジェ曲線、キーフレームの間隔によって変わるので注意してください。


# ダミーモデル
最初に読み込んだときに、3角錐が表示されていますが、このモデルは変更することができます。
デフォルトのモデルは、`plugin/effekseerForMMD/efk.pmd`です。このモデルを書き換えることで、好きなモデルにできます。（上記ボーンがない場合、再生する事ができないので注意してください）
また、`A.efk`ファイルを読み込むとき、そのディレクトリに同名の`A.pmd`があった場合は、`A.pmd`が優先されて使われます。

現在モデルを、非表示にする機能がありませんが、開発予定です。また、拡張子がpmdのものしか認識しませんが、pmxでも使えるように修正する予定です。


# その他
操作に関しては[動画1](https://twitter.com/oigami013/status/797452424097054720),[動画2](https://twitter.com/oigami013/status/783529861306523648)も参考にしてください。  
有志の人が作成した[「EffekseerForMMDの備忘録」 / rn9dfj3 さんの作品 - ニコニ立体](http://3d.nicovideo.jp/works/td28150)も参考にしてください

質問や要望などは、twitter:[@oigami013](https://twitter.com/oigami013), github:[issue](https://github.com/oigami/EffekseerForMMD/issues)にお願いします。