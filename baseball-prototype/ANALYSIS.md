# 野球ゲーム解析まとめ（打撃・守備・投球）と打席プロトタイプ

Codexなど、別のエージェントへの引き継ぎ用資料です。対象は主にMLB The Show（25・26）で、Super Mega Baseball（SMB）、MVP Baseball 2005、ファミスタと比較しています。

- 情報源は、検索で拾えた解説記事・レビューと既知の仕様です。公式サイトは通信制限で直接読めていません。
- **[推定]** と付けた部分は一次資料で確認できていません。
- 数値はすべてプロトタイプ用の仮の値です。

---

## 0. 結論（全体を貫く設計原則）

1. **共通の型**：打撃・守備・投球はすべて、次の1つの型で表せる。
   「狙い → 実行の質 q（0〜1） → 許容範囲の円 → 結果 → 毎回のフィードバック」
2. **2つの円**：打席は「投手のズレの円」と「打者のPCIの円」の勝負。バランス調整は常にこの2つの比率で考える。
3. **能力値は結果ではなく、許容幅にかける倍率**：PCIの大きさ、タイミング窓の広さ、送球メーターの緑の範囲などを広げたり狭めたりする。こうすると、能力値が高くても腕前の手応えが残る。
4. **2軸を独立させる**：位置のズレは打球角度と当たりの質に、時間のズレは方向と打球速度に効かせる。凡打の原因を説明できるので、納得感が生まれる。
5. **入力の評価と結果を分けて見せる**：「Perfect-Perfectなのにアウト」問題への対策として、打球速度・角度・ヒット確率を毎回表示する。
6. **失敗は送球に置き、捕球は自動にする**：プレイヤーが原因を理解できる場所に失敗を置く。
7. **投球の操作は一人作業になりやすい**：疲労・ここ一番で使う資源・球種ごとの精度差といった資源管理の層で、イニングをまたいだ流れを作る。
8. **難易度は自由度を削って作る**：操作の自由度を減らし、その代わりに得られる結果の上限を下げる（例：Big ZoneではPerfect-Perfectが出ない）。

---

## 1. 打撃（MLB The Show）

| 項目 | 内容 |
|---|---|
| 入力方式 | Timing（タイミングのみ）→ Directional（方向も操作）→ Big Zone（9分割、26で新規、Perfect-Perfectは出ない）→ Zone（PCIを自由に操作）。Fixed Zone（26で新規）は、スティックを離してもPCIが元の位置に戻らない |
| PCI | 中心が芯。外側の輪はVisionの範囲。大きさはContact（左右投手別）とVisionで決まる。状況によって縮む（PCI shrinkage）。26でも縮み方に変更なし |
| PCIの操作性 | PCI Anchor（毎球の初期位置）、PCI Sensitivity（26で新規、移動速度）、スティックのデッドゾーン |
| タイミング | Very Early / Early / Good / Late / Very Late と、最上位のPerfect |
| スイング | Contact（窓が広く打球速度は低い）／Normal／Power（窓が狭く打球速度は高い） |
| 打球の生成 [推定] | 縦のズレで打球角度（ボールがPCI中心より下ならゴロ、上ならフライ）。タイミングで方向（早いと引っ張り）。当たりの質 × Power で打球速度。20で打撃エンジンを刷新し、打球速度をMLBの分布に近づけた |
| Ambush（25で新規） | 投球前に内角か外角かを張る。当たればPCIが大きくなり、タイミングにもわずかに有利。外れれば小さくなり、窓も狭くなる。オフにできる |
| 弱点 | Perfect-Perfectでもアウトになるため、理不尽に感じられる |

## 2. 守備

| 段階 | MLB The Show | 他作品 |
|---|---|---|
| 初動・コース取り | 自動／手動を選べる。Reactionが初動の速さと判定窓の広さに効く | SMBはほぼCPUが担当 |
| 捕球 | 飛び込み・ジャンプはボタン操作。フェンス際ではジャンプのメーターが出る。[推定] 普通の捕球は自動で、エラーはFieldingに応じた確率で決まる | SMBは際どい打球のときだけ一瞬スローモーションになり、飛び込むか跳ぶかを決めさせる。ファミスタは触れれば捕る |
| 送球 | Button／Button Accuracy／Analog。Button Accuracyの緑の範囲は「送球距離 × Arm Accuracy」で大きさが決まる。Arm Strengthは送球の速さ。体勢が整う前に投げるとそれやすい | SMBは押す長さが送球の強さ。上限を超えると悪送球。ファミスタは方向キーで塁を選ぶ |
| フィードバック | Fielding Feedback 2.0（25〜26） | — |

## 3. 投球

| 項目 | 内容 |
|---|---|
| 入力方式 | Pinpoint（球種ごとのスティック操作＋リリースのタイミング。最も難しい）／Meter（2回押し）／Pulse（伸び縮みする円が最小のときに押す）／Pure Analog／Classic（球種とコースを選ぶだけ） |
| 能力値 | Control（ズレの大きさ）、Velocity、Break、H/9・K/9・BB/9・HR/9 [推定：結果側の補正]、Pitch Clutch、Stamina（黄色・赤になると制球・球速・効果が落ちる） |
| 多投率（26で新規） | 実際のMLBでその投手があまり投げない球種ほど、制球が難しくなる |
| Bear Down（26で新規） | その1球だけ球速と制球が上がる。使う回数は好投すると貯まる。スタミナを多く消費する |
| SMB | 円の中のどこかにランダムに球が落ちる（円を画面に見せている）。縮む輪で強さを決める。4では投げた後に2つのカーソルを重ねる操作が追加 |
| MVP 2005 | 投球メーター。会心の範囲を細かく分けて、上級者の差を出している |
| ファミスタ | 投げた後に十字キーで球を曲げられる（投げた後も駆け引きが続く） |

---

## 4. プロトタイプ（`baseball-prototype/index.html`）

外部ライブラリを使わない、単一ファイルのブラウザゲームです。打者だけを操作し、CPUの投手が投げます。

### 実装の対応表

| 関数・定数 | 役割 |
|---|---|
| `PITCHES` | 球種の定義：名前、球速差`dv`、変化`brk`（描画用）、投げる頻度`use`、色 |
| `makePitch()` | カウントに応じて球種と狙いを決め、ズレの円 `r` から実際の到達点 `fin` を作る |
| `pciR()` / `sigma()` | PCIの半径（m）と、タイミングの幅σ（ms） |
| `resolve()` | 打撃判定。タイミング評価、当たった位置の評価、当たりの質 q、打球速度・角度・方向を出し、ヒット確率を120回のモンテカルロで求める |
| `field()` | 簡易守備。ゴロは内野手との角度差で判定。フライとライナーは、外野手と内野手が落下点に届くかで判定する。`FIELDERS` は `[角度, 距離m, 走速, 反応s]` |
| `apply()`, `strike()`, `ball()`, `out()`, `advance()` | カウント・アウト・走者・得点の処理 |
| `drawScene()` ほか | キャッチャー後方視点の描画（透視投影は `proj()`）。守備図は `drawField()` |
| `P` / `S` / `G` | 設定・成績・試合状態。`claude.hot` のスナップショットで保持する |

### モデル式（現在の値）

```
投手  r = (0.02 + 0.14×(1−Control)) × (1.5 − q) × (1 + (0.5 − use)×0.8) × (1 + max(0, 球数−70)/50)
      到達点 = 狙った点 + N(0, r/2)
打者  R = 0.075 + 0.06×Contact [m]   外側の輪 Rv = R × (1.1 + 0.35×Vision)
      σ = 38ms × (0.8 + 0.4×Contact) × {ミート 1.35, 通常 1, 強振 0.7}
      Ambush：的中なら R×1.25, σ×1.1 ／ 外れなら R×0.75, σ×0.85
判定  タイミング：|dt| ≤ 0.35σ でパーフェクト、≤ σ でグッド、≤ 2σ で早い／遅い、≤ 2.6σ でかなり早い／遅い、それを超えると空振り
      位置：d ≤ 0.3R で芯、≤ R で当たり、≤ Rv でかすり（70%でファウル）、それを超えると空振り
      q = 位置の質 × exp(−(dt/1.2σ)²)
打球  打球速度 = (55 + (145 + 35×Power − 55) × q^0.7) × {0.88, 1, 1.08} [km/h]
      打球角度 = 14° + 55° × clamp(縦のズレ/R, ±1.4)   方向 = 28° × dt/σ + 10° × (横のズレ/R)   |方向| > 45° ならファウル
      飛距離 = v² sin(2×角度)/g × 0.70   滞空時間 = 2v sin(角度)/g × 0.8   フェンス = 98 + 24 cos(2×方向) [m]
```

### ボットでの検証（難易度「リアル」、各60球）

| 腕前（位置のズレ／タイミングのズレ） | 打球速度の平均 | 前に飛んだ打球の安打率 | 空振り数／スイング数 | 本塁打 |
|---|---|---|---|---|
| 上級（2cm／12ms、少し下側を狙う） | 157 km/h | .686 | 0/35 | 9 |
| 中級（5cm／30ms） | 132 km/h | .483 | 0/33 | 1 |
| 初心者（9cm／60ms） | 112 km/h | .348 | 14/44 | 1 |

- デスクトップとスマホの表示で、コンソールエラーや横方向のはみ出しはありません。
- 使ったボットのスクリプトは保存していません。内部の状態を外から操作できる口を、テスト用のコピーにだけ足して検証しました。

### 未解決の課題（優先順）

1. 中級の安打率が高すぎる（実際のMLBは.300前後）。ライナーの捕球判定と、打球角度の分布を見直す。
2. 中級で空振りがほぼ出ない。外側の輪とタイミング窓を、腕前に対して狭める。
3. 上級の本塁打が出すぎる（35打球中9本）。飛距離の係数か、フェンス距離を調整する。
4. 投手側の操作（ズレの円を使った投球の入力）がまだない。
5. 守備は自動判定だけ。送球のメーター（押す長さ＝強さ）と、際どい打球でのスローモーションの選択が未実装。

---

## 主な情報源

- MLB The Show 23 Manual – Pitching Controls: https://manuals.theshow.com/en-us/23/xbox-xs/pitching-controls.html
- theshow.com – MLB The Show 26 Gameplay Updates: https://theshow.com/news/mlb-the-show-26-fielding-feedback-gameplay/
- Operation Sports（Ambush、PCI Sensitivity、PCI shrinkage、Perfect-Perfect、能力値、投球方式の比較、スタミナ）: https://www.operationsports.com/
- Push Square – MLB The Show 25 打撃・投球ガイド: https://www.pushsquare.com/guides/mlb-the-show-25-how-to-hit-the-ball-better-and-more-often
- ShowZone – 26 Gameplay Feature Premiere: https://showzone.gg/news/mlb-the-show-26-gameplay-feature-premiere-breakdown
- AppTrigger – Bear Down Pitching: https://apptrigger.com/mlb-features-premiere-explains-bear-down-pitching-01kgqypa4pnz
- PC Gamer / God is a Geek – Super Mega Baseball レビュー: https://www.pcgamer.com/au/super-mega-baseball-3-review/
- EA – Super Mega Baseball 4 Accessibility: https://ea.com/able/resources/super-mega-baseball/super-mega-baseball-4
- GameSpot / Wikipedia – MVP Baseball 2005: https://en.wikipedia.org/wiki/MVP_Baseball_2005
- MLB.com – Catch Probability: https://mlb.com/glossary/statcast/catch-probability
