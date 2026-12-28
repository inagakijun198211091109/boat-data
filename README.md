# ボート予想 Mac用一式（2026-12-25）

## 中身
- ボートルール.md … 予想のルールの全部。プログラムはこれに従う
- src/get_data.py … 出走表・展示・結果を BoatraceOpenAPI から取る（初回は2023-12-23からの3年分、以後は足りない日だけ）
- src/fit.py, src/mkH.py … 確率モデル（W0.pkl / W1.pkl）と直近の調子（H.pkl）。H.pkl は毎晩 mkH.py で作り直す
- src/today.py <YYYYMMDD> … その日の全会場・全レースの逃げ率（今日／3年／14年）・5/6来ない率・上位3点・飛ぶサインを計算して today_<日付>.pkl に保存（公式サイトから締切時刻も取る）
- src/pdf_morning.py <YYYYMMDD> … today_<日付>.pkl から「今日のおすすめ」PDF（逃げ率70%以上、赤＝3つ・黄＝2つ、5/6サイン、会場の上位下位）を out/ に作る
- src/race_all.py <会場番号> <R> [YYYYMMDD] … 1レース分（展示・確率・オッズ・当地・モーター・今節・女子・5/6サイン・選手の癖）を一度に出す
- src/one_race.py … race_all.py が中で使う
- src/save_odds.py [YYYYMMDD] … その日の全レースの確定3連単オッズを odds/<日付>.json に保存（レース後にまとめて取る）
- W0.pkl, W1.pkl, H.pkl … 確率モデル。fem.pkl … 女子の一覧と混合戦成績。racer_habit.pkl … 選手の癖（本番STと展示STの差、コース別2着癖）
- raw/*.lzh … 14年分（2012〜2024）の60日分の公式データ（today.py の14年の逃げ率に使う）

会場番号：1桐生 2戸田 3江戸川 4平和島 5多摩川 6浜名湖 7蒲郡 8常滑 9津 10三国 11びわこ 12住之江 13尼崎 14鳴門 15丸亀 16児島 17宮島 18徳山 19下関 20若松 21芦屋 22福岡 23唐津 24大村

## 必要なもの（Python 3.11以上）
pip install numpy pandas scipy requests weasyprint lhafile
weasyprint は日本語フォント（Noto Sans CJK JP など）が要る。Macに無ければ pdf_morning.py の font-family をヒラギノ角ゴ（"Hiragino Sans"）に変える。

## 毎日の流れ（自動）
- 毎朝 8:20  python3 src/get_data.py → python3 src/today.py → python3 src/pdf_morning.py → out/ のPDFを iCloud Drive（または Google ドライブ）の「ボート」フォルダにコピー
- 毎晩 21:30 python3 src/get_data.py → python3 src/save_odds.py → python3 src/mkH.py
- 実行したフォルダ（boat）を基準に動く。cd してから実行する
