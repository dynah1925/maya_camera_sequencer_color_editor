# maya_camera_sequencer_color_editor
Maya 2026向けのカメラシーケンサー拡張ツール


# Maya カメラシーケンサー カラーエディター V48

Maya 2026向けのカメラシーケンサー拡張ツールです。
既存のShotを使って、カットの並べ替え、色分け、マーカー、
音声プレビュー、選択したShotの画像連番出力ができます。

## 起動方法

`Camera_Sequencer_Color_Editor_V48.py` をダウンロードし、
Mayaのユーザー `scripts` フォルダーに置きます。
MayaのScript Editorの「Python」タブで次を実行します。

```python
import Camera_Sequencer_Color_Editor_V48 as csce
csce.show_color_editor()
```

## 選んだカットだけ書き出す

タイムラインでShotを選択し、「レンダー」タブで
「選択Shotのみ（Maya元フレーム範囲）」をオンにします。
出力先と形式を指定し、「プラン確認」(しなくても動きます)→「1枚テスト」→「レンダリング」と進みます。

<img width="1536" height="1024" alt="Mayaショット編集の基本手順" src="https://github.com/user-attachments/assets/847aa550-be90-4539-8b94-193fe496146e" />

## ライセンス

自作コードは [MIT License](./LICENSE) です。
Windows x64向けのMP3読み込み機能に同梱する部品のライセンスは
[third_party](./third_party) をご覧ください。
