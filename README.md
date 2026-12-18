# H.264のキーフレームを静止画に変換するテスト

H.264の設定情報（SPS・PPS）とキーフレーム（IDR）をGStreamerでデコードし、OpenCVの `cv::Mat`（BGR画像）として取り出すC++のサンプルです。付属データを使うと、1280 × 800ピクセルの静止画が1枚表示されます。

## ビルドと実行

ビルドには `g++`、GNU Make、`pkg-config`、OpenCV 4、GStreamer 1.0（Appライブラリを含む）の開発ファイルが必要です。実行には、下記のパイプラインで使うGStreamerプラグインと、OpenCVのウィンドウを表示できる環境が必要です。

リポジトリのルートで次のコマンドを実行します。

```sh
make
./test
```

`Image` ウィンドウに復号した画像が表示されます。ウィンドウを選択して Esc キーを押すと終了します。画像ファイルの保存処理はありません。

## 入力データ

プログラムは実行時のカレントディレクトリから、次の3ファイルを順に読み込みます。

| ファイル | 内容 |
| --- | --- |
| `1.bin` | SPS（Sequence Parameter Set）。解像度などの設定情報 |
| `2.bin` | PPS（Picture Parameter Set）。画像の復号に使う設定情報 |
| `3.bin` | 上記の設定に対応するIDRキーフレームのデータ |

## 処理の流れ

[main.c](main.c) が入力を読み込み、[videodecode.cpp](videodecode.cpp) の `CVideoDecode::Convert()` に渡します。デコードには次のGStreamerパイプラインを使います。

```text
appsrc → h264parse → openh264dec → videoconvert → appsink
```

`appsrc` にSPS、PPS、IDRの順でH.264バイトストリームを渡し、入力の終端を通知します。`appsink` で受け取ったBGR画素を `cv::Mat` にコピーし、呼び出し元が `cv::imshow()` で表示します。
