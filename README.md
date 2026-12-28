# 聖夜の地球便
時差のしくみを、動く図のレッスン・ドリルで学び、3Dの地球をそりで飛んで使う中学校社会科（地理）の教材。学ぶ→ドリル→飛ぶ→まとめ＋先生用ページ。

- 直す：`src/` → `python _work/build.py`。レッスン・ドリル・先生用は `src/learn.js`、任務は `src/data.js` と `src/game.js`
- 絵：`img/raw/` → `python _work/assets.py`。地球は `python _work/earth.py`、等時帯の地図は `python _work/zones.py`、音楽は `python _work/music.py <menu|fly|final>`
- 試験（全部まとめて）：`bash _work/all.sh`、公開版の確認は `python _work/live.py`
- 試験（学習）：`python _work/runall.py`（全レッスン・ドリルの通し、PCとスマホ）、`python _work/qcheck.py`（ドリル2,000問の検算）、`python _work/pre.py`（操作部が隠れないか）
- 試験（ゲーム）：`node _work/bot.js`、`python _work/play.py s1,s2 1280 720`、`python _work/regress.py a|b|c`、`python _work/lazy.py mash|near`
- 生徒用に全任務を開くURL：末尾に `?open=all`
- 地図：Natural Earth（パブリックドメイン）。等時帯は2012年版を、2026年の標準時（IANA tzdata）に合わせて直したもの（照合は `python _work/zq.py`）。絵と画面デザイン案：Codex（AI生成、案は `_work/comp/`）
- 2026-12-27 社会科版に改修（改修前の控え `_work/src-backup-1227`）。2026-12-28 公開（Fable 97点）。公開元は dev/apps/seiya-chikyubin。img の lm-*・earth.png・poro・zones.png は assets.js に入るので置かない。assets.js か world.js を変えたら src/template.html の `?v=` を上げる
- 2026-12-28 社会科の先生の要望で、一時停止（右上のボタン・Pキー）と所要時間の表示を追加。じゆう飛行は東京発に変更。同日公開。控え `_work/src-backup-r4`、試験 `python _work/run.py trip.py 1366 657 a|b`。外部フォントが遅い日は `_work/run.py` を通して試験する（控えは `_work/fontcache/`）
