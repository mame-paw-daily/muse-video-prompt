# 分割生成 → 拼接 → 検証

## 分割
- 節目ごとに分け、各段10秒以下、2-3カット。
- 各段プロンプトの冒頭で接续関係を宣言する（prompt-template.mdの分割長尺テンプレート）。

## 生成
- 第1段を通常生成し、返ってきた `snapshot_id` を記録する。
- 第N+1段は `resume_from_snapshot_id = 第N段のsnapshot_id` を渡し、参照画像は再送しない。
- 各段のサイズ（width/height）が一致するかffprobeで確認。一致しなければ拼接しない。

## 拼接
```bash
cd <作業ディレクトリ>
printf "file 'seg1.mp4'\nfile 'seg2.mp4'\nfile 'seg3.mp4'\n" > concat-list.txt
ffmpeg -y -loglevel error -f concat -safe 0 -i concat-list.txt -c copy <成片名>-full.mp4
ffprobe -v error -show_entries stream=duration -of default=noprint_wrappers=1 <成片名>-full.mp4
```
- 同じコーデック・同じサイズなら `-c copy` で無劣化拼接。サイズが違う段があれば先に統一してから拼接。

## 検証
- 各段からffmpegで3フレーム抽出して見る: 人物/服装/場面がプロンプトどおりか。
  例: `ffmpeg -y -loglevel error -i seg1.mp4 -vf "select='eq(n\,0)+eq(n\,75)+eq(n\,150)'" -vsync vfr frame-%d.jpg`
- 全編では段の継ぎ目±1秒と各節目でフレーム抽出し、顔変わり・服装の跳び・場面の断裂を確認。
- 結論を書く: 効いた点 / ずれた点 / ずれの原因の推測。音声と動的細部は「ユーザー最終確認」に入れる。

## 交付
- 分割ファイルも残す（単段だけ見たい場合があるため）。拼接成片が主交付。
- 置き場所は作業ディレクトリ配下、命名は `<テーマ>-segN.mp4` / `<テーマ>-full.mp4`。
