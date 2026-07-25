# MuCraft ゲーム設計リスク監査・推奨仕様案

Status: DESIGN PROPOSAL / NO IMPLEMENTATION AUTHORITY  
対象: Normal mode、4–12人協力PvE、1試合30–60分  
目的: 面白さ、納得可能性、協力、再プレイ性を実装前に検証可能な仕様へ落とす

## 0. 結論

MuCraftの最も強い輪郭は、単なる「Minecraftでハクスラ」でも
「PvE版Annihilation」でもない。

> 敵地を探索して即席の戦力を作り、警告された包囲を仲間と切り返し、
> それまでの防衛成果で得た攻略時間を使って敵本陣のBossを倒す、
> 40分前後の協力型遠征攻城ゲーム。

この輪郭に寄せる推奨度は **100%**。

現状案には面白い材料が多いが、襲撃、探索ゲート、死亡ドロップ、
耐久低下、コア損傷、時間制限、途中参加格差がそれぞれ独立して
プレイヤーを罰する。これらをそのまま重ねると、敗北理由が
「判断ミス」ではなく「常に何かを失わされ続けた」に見える。

最重要の変更は次の5つ。

1. **固定間隔の襲撃を廃止し、休息を保証するThreat Directorへ統合する**
   — 推奨度 **100%**
2. **Kit変更回数と死亡時アイテム保持率の連動を廃止する**
   — 推奨度 **100%**
3. **拠点防衛の成功を、最終Bossへ集中できる安全時間に変換する**
   — 推奨度 **100%**
4. **探索ゲート、拠点襲撃、Boss増援で一つの敵予算を共有する**
   — 推奨度 **100%**
5. **自由設置バリケードを、防衛区画内の半固定Blueprint方式へ寄せる**
   — 推奨度 **96%**

加えて、実装時に「結局何を受け取るのか」が曖昧にならないよう、
報酬を次の4層へ分離する。

1. **Run-local loot**: 装備、素材、食料。現在の試合だけで使い、終了時に消える
2. **Team progression**: Lieutenant key、checkpoint、Expedition Windowなど、その試合の全員へ効く
3. **Result reward**: 遠征経験値と支給ポイント。Lobbyへ持ち帰る主要報酬
4. **Collection reward**: cosmetic、称号、将来の市場対象。combat powerと分離する

旧MythicMobsのBoss dropや検証用itemを、そのままMuCraftの永続報酬とは
扱わない。詳細は10.5を正本とする。

## 1. 数値の読み方

本文の割合は統計的発生確率ではない。

- **対処優先度**: その問題を設計・実装のどの段階までに解決すべきか
- **推奨度**: 複数案の中で、その案を採用する設計判断の強さ
- **期待改善度**: 対処により親問題がどの程度軽くなる見込みか
- **残留懸念**: 対処後にも残る二次問題の大きさ

各割合は独立評価であり、兄弟項目の合計を100%にするものではない。

### グレード

| Grade | 意味 | 必須時期 |
|---|---|---|
| G5 / Critical | 中核サイクルを壊す、理不尽な敗北、技術的破綻 | 最初の実プレイ前 |
| G4 / High | 継続率・協力・バランスを大きく損なう | 公開テスト前 |
| G3 / Medium | 最適化で単調化、特定層の不満、悪用 | バランスβ前 |
| G2 / Low | 数値調整・UIで改善可能 | β中 |
| G1 / Polish | 演出、説明、触感 | リリース候補前 |

## 2. 比較したゲームサイクル

### Annihilation

本来は、Phaseごとに資源と攻撃条件が変化し、敵Nexusを攻めながら
自Nexusを守る対称PvPである。Nexus破壊後は復活不能になり、Class変更は
自陣から行う。つまり「防衛」は外部から追加された仕事ではなく、
敵プレイヤーの勝利行動を止めることそのものである。

MuCraftで敵チームを定刻Mobへ置換するだけでは、敵に意図・経済・迷いが
ないため、防衛は設計者が課す定期作業に変わる。PvE化するなら、
防衛成功が攻撃側の進捗へ変換される必要がある。

参考:

- [Shotbow Annihilation Game Summary](https://wiki.shotbow.net/Annihilation_Game_Summary)
- [Shotbow Nexus Update](https://shotbow.net/forum/threads/nexus-update.378994/)

### Left 4 Dead

AI Directorは4人の緊張度を見て、脅威の山と休息の谷を作る。
固定タイマーで敵を増やし続けるのではなく、高緊張時は大きな脅威を
一時的に除く。MuCraftの採掘・クラフト・探索には、戦闘していない
時間も必要である。

固定45–90秒襲撃へ変えると、弱いチームほど回復や相談ができず、
負けていること自体が次の敗北原因になる。

参考:

- [Valve: Replayable Cooperative Game Design — Left 4 Dead](https://steamcdn-a.akamaihd.net/apps/valve/2009/GDC2009_ReplayableCooperativeGameDesign_Left4Dead.pdf)

### Deep Rock Galactic

主要目的が明確で、採掘と戦闘が同じ地形上にあり、Swarmは事前に
告知される。難易度と人数は敵数、敵能力、Wave間隔などへ分けて反映し、
敵には同時存在上限がある。失敗時にも一部報酬があり、途中参加者は
参加後に獲得された資源だけを受け取る。

MuCraftが「大量Mob」だけを輸入し、目的の明快さ、休息、部分報酬、
参加時点の公平性を輸入しない場合、採掘が戦闘の合間ではなく
戦闘に邪魔される作業になる。

参考:

- [Deep Rock Galactic — official Steam page](https://store.steampowered.com/app/548430/Deep_Rock_Galactic/)
- [Official Wiki: Swarm](https://deeprockgalactic.wiki.gg/wiki/Swarm)
- [Official Wiki: Difficulty Scaling](https://deeprockgalactic.wiki.gg/wiki/Difficulty_Scaling)
- [Official Wiki: Resources and late join](https://deeprockgalactic.wiki.gg/wiki/Secondary_Objective)
- [Official Wiki: Missions and failure rewards](https://deeprockgalactic.wiki.gg/wiki/Missions)

### Orcs Must Die! 3

罠、敵レーン、防衛対象の組合せが主ゲームであり、地形も防衛用に
設計されている。これを探索ゲームへそのまま混ぜると、
「遠くへ進むほど帰還が面倒」「最適解は一人を自陣に残す」になりやすい。
MuCraftでは帰還と前線復帰を一組で設計し、防衛を担当固定にしない。

参考:

- [Orcs Must Die! 3 — official Steam page](https://store.steampowered.com/app/1522820/Orcs_Must_Die_3/)

### Risk of Rain 2

時間経過による難易度上昇が画面上に明示され、探索を続けるか先へ進むかが
中心判断になる。MuCraftでも時間圧を採用できるが、時間、Gate抽選、
Raid抽選、耐久消耗を別々の見えない罰にしてはならない。
全圧力を一つのThreat表示へ集約する。

参考:

- [Risk of Rain 2 Wiki: Difficulty](https://riskofrain2.wiki.gg/wiki/Difficulty)

### Guild Wars 2 dynamic events

参加者数に応じてEventが上下にscaleし、参加した全員へ個別報酬を与える。
非参加者が近くにいるだけでscaleする問題や、参加判定の期限も存在する。
MuCraftでは「接続人数」ではなく「戦闘へ参加可能な有効人数」でscaleし、
共有Chestの早い者勝ちを避ける。

参考:

- [Guild Wars 2 Wiki: Dynamic event](https://wiki.guildwars2.com/wiki/Event_system)

## 2.1 成り得るゲームのバリエーション

### A. Expedition Siege — 推奨度100%

探索・Craft 55%、Crisis Defense 25%、Boss/攻城20%。

長所:

- 現在の全主要要素が一つの因果へ繋がる
- Kitをroleにしなくても判断差を作れる
- MuProjectの街、鉱山、敵地を広く使える
- Lobby/Instance型と相性が良い

短所:

- Threat Directorと帰還導線の品質が必要
- 1試合の調整項目が多い

本書の推奨形。

### B. Defense First — 推奨度61%

探索30%、基地建築30%、Wave defense40%。

長所:

- Core、Barricade、Trapperが明確
- 初見playerにも目的が分かりやすい

短所:

- 鉱山と敵地が「次Waveまでの素材回収」に縮む
- 最適建築が発見されると作業化する
- 防衛担当Kitが事実上のroleになる

Tower Defenseへ寄せたい場合だけ採用。

### C. PvE Annihilation直訳 — 推奨度44%

PhaseとNexusを残し、敵teamを定期Mobへ置換。

長所:

- Minecraft communityへ説明しやすい
- 既知のmap構造を使える

短所:

- 敵teamに作戦がないので防衛が時計仕事になる
- 敵経済をplayerが妨害できない
- PvPの読み合いをMob数で代替し、単調化しやすい

名称上の参考には使うが、systemは直訳しない。

### D. PvE Extraction — 推奨度38%

好きな時にBoss前でも撤退し、lootを持ち帰る。

長所:

- death lossとrarity durabilityに強い意味が出る
- 1 runごとの緊張が高い

短所:

- persistent stash、市場、装備格差が必要になる
- 仲間がBoss攻略より早期撤退を選べる
- 「session内gearが主、persistent powerは小さい」と衝突

将来の別modeにはできるが、Normalへ混ぜない。

### E. Roguelite Boss Rush — 推奨度57%

短い部屋、選択報酬、複数Bossを連続攻略。

長所:

- build差とreplay性を作りやすい
- 30分へ収めやすい

短所:

- MuProjectの街・採掘・自由Craftの価値が下がる
- Base defenseが余計な要素になる

別instance modeとしては有望。

## 3. 現行値から見える即時リスク

現行の固定Raid Directorでは、壁破壊が35分以前に起きない前提でも、
次のWave数になる。

| 試合時間 | Wave数 | 12人時の最大構成概算 |
|---:|---:|---:|
| 30分 | 23 | 約356体 |
| 40分 | 34 | 約632体 |
| 60分 | 61 | 約1,388体 |

これとは別に、探索Gateは最大5基、各Gateの同時生存上限を合計すると
最大60体になり得る。拠点Raid側の64体上限と独立しているため、
Boss、野生Mob、Golemを含めずとも124体前後が経路探索する可能性がある。

さらに外周では、8人が10秒ごとに各4%抽選を行うと、
配置失敗を無視した期待値は1分あたり約1.92回であり、短時間で
Gate上限へ張り付きやすい。

これは「敵が多くて難しい」より先に、次の問題を起こす。

- 採掘・クラフトの休息がなくなる
- Mobが残って次Waveと重なり、負けが雪だるま化する
- Paper main threadのpathfinding負荷が跳ねる
- 脅威源が多すぎて、何を止めれば安全になるか理解できない
- TrapperのDecoyが多数Mobのtargetを毎秒書き換え、攻略を単純化する

## 4. 懸念点サマリー

| ID | Grade | 懸念 | 対処優先度 |
|---|---|---|---:|
| R-01 | G5 | 探索・防衛・Bossの主従が曖昧 | 100% |
| R-02 | G5 | 固定Raidで緊張が常時化する | 100% |
| R-03 | G5 | Gate/Raid/Bossの敵予算が独立 | 100% |
| R-04 | G5 | 死亡、耐久、転職が損失を重ねる | 100% |
| R-05 | G5 | コア低耐久が防衛手段を停止し負けを加速 | 99% |
| R-06 | G5 | 最終Bossと拠点防衛が同時でクライマックスが分散 | 98% |
| R-07 | G5 | 途中参加者が弱いのに人数scaleだけ増やす | 98% |
| R-08 | G5 | Kitの永続強化が横ではなく縦へ伸び得る | 100% |
| R-09 | G5 | 自由建築とMob経路探索が破綻・悪用・griefを生む | 99% |
| R-10 | G4 | 強Gateの序盤出現が不可避なら理不尽 | 96% |
| R-11 | G4 | Gate破壊がBlock作業量だけで単調 | 90% |
| R-12 | G4 | 装備耐久と修理劣化が楽しい武器の使用を抑制 | 96% |
| R-13 | G4 | 禁止Enchant後のEnchant設備が投資罠になる | 94% |
| R-14 | G5 | 共有資源・Chest・貢献点が仲間同士の競争を作る | 98% |
| R-15 | G4 | 30–60分後の敗北が無報酬に見える | 94% |
| R-16 | G4 | 基地へ戻る移動が防衛を仕事化する | 97% |
| R-17 | G4 | Bossが人数・装備・Kit依存で詰む | 96% |
| R-18 | G3 | 固定Lane交互出現が完全攻略される | 78% |
| R-19 | G4 | Persistent Marketを足すと戦闘power経済が壊れる | 91% |
| R-20 | G4 | 何が起きたか伝わらず、敗北を学習できない | 97% |
| R-22 | G5 | 報酬の存在期間と受取物が混在し、実装ごとに意味が変わる | 100% |

## 5. 詳細リスクツリー

### R-01 — ゲームの主動詞が多すぎる

**Grade G5 / 対処優先度 100%**

現在は「採掘する」「Chestを探す」「Gateを壊す」「Raidで帰る」
「Barricadeを作る」「中Bossを2体倒す」「壁を壊す」「最終Bossを倒す」
が同じ強さで並んでいる。プレイヤーが短く説明できないゲームは、
失敗時に何を改善すればよいかも分からない。

```text
R-01 主動詞の競合 100%
├─ A. 遠征攻城を主軸に固定 100%
│  ├─ 探索・装備作成 = 攻城準備
│  ├─ 防衛 = 攻城時間を買う行為
│  └─ Boss = 明確な勝利行動
├─ B. 画面上の主目的を常に1つだけ表示 97%
│  └─ 二次目標は「推奨」として別表示
└─ C. 各行動をSiege Momentumへ接続 95%
   └─ 残留懸念: 万能通貨化すると行動差が消える 42%
```

**推奨仕様**:

- 一文PitchをUI、Lobby、Tutorialで同一にする
- 現在の主目的は `GEAR_UP / DEFEAT_LIEUTENANTS / BREACH / KILL_BOSS`
  のいずれか一つ
- Base Raidは主目的を置換せず、20秒間のCrisis表示を重ねる
- 防衛成功は最終攻略の安全時間へ変換する

期待改善度 **88%**。残留懸念 **18%**。

### R-02 — 固定襲撃に休息がない

**Grade G5 / 対処優先度 100%**

45–90秒ごとの固定Waveは、上手いチームにも苦しいチームにも同じ時刻で来る。
苦戦中ほど回復、回収、相談が必要なのに、次のWaveがそれを奪う。

```text
R-02 常時緊張 100%
├─ Threat Director導入 100%
│  ├─ REST 45–90秒
│  ├─ BUILDUP 20–35秒
│  ├─ ASSAULT 45–90秒
│  └─ RECOVERY 60–120秒
├─ Boss/Last Stand中は通常Raid停止 100%
├─ 高緊張時は大型脅威を予約解除 98%
└─ 純粋な時間加速だけを残す 28%
   └─ 却下理由: 劣勢へ追撃し続ける
```

Directorが見る値:

- 直近45秒の被Damage
- down中人数、死亡人数
- Coreへの直近漏出Damage
- 現在の敵costとGate数
- 最後の完全休息からの秒数
- 前線と自陣の分散距離
- BossまたはObjective交戦中か

開始禁止条件:

- 2人以上down
- CoreがLAST_STAND
- Bossがactive
- global enemy costが上限の75%以上
- 前回ASSAULT終了から45秒未満

期待改善度 **94%**。残留懸念 **14%**。

### R-03 — 敵上限がサブシステムごとに独立

**Grade G5 / 対処優先度 100%**

64 Raid mobs、最大60 Gate mobs、野生Mob、Boss、Golemが別管理である。
ゲーム上の難易度とserver負荷の両方が予測不能になる。

```text
R-03 独立敵予算 100%
├─ Global Threat Budget共有 100%
│  ├─ grunt cost 1
│  ├─ ranged cost 1.5
│  ├─ elite cost 4
│  ├─ siegebreaker cost 8
│  └─ boss reservation 18–24
├─ Pathfinding entity hard cap 100%
├─ 予算超過Mobはspawn待機/門内演出 96%
└─ 個別capだけ維持 12%
```

Normal暫定値:

```text
budget = clamp(18 + 3 * effectivePlayers, 30, 54)
pathfindingHardCap = 48
deployableHardCap = min(2 * effectivePlayers, 16)
```

Boss active時は24 costを先に予約し、Gateと通常Raidを縮小する。
TPS低下時に難易度を下げるのではなく、未spawn分をGate内の演出へ変換する。

期待改善度 **97%**。残留懸念 **10%**。

### R-04 — 一度の失敗へ複数の罰が重なる

**Grade G5 / 対処優先度 100%**

死亡すると装備を失い得る。装備は使用でも壊れ、修理でも最大値が下がる。
転職回数はさらに死亡保持率を下げる。戻る時間中にもRaidと制限時間は進む。
どの損失も単独なら意味があるが、同時適用は回復不能な雪だるまになる。

特に転職保持率は、最初の2回で「自由に試せる」と学習させてから、
3回目に死亡という無関係な場面で罰するため、因果が分かりにくい。

```text
R-04 損失stack 100%
├─ 転職と死亡保持率を切断 100%
│  ├─ 期待改善 55%
│  └─ 残留: 無限counter-switch 35%
│     └─ 90秒recalibration + 変更chargeで対処 96%
├─ deathをdown/recoveryへ二段階化 96%
├─ 装備をgrave回収式へ変更 94%
└─ random保持率を継続 9%
   └─ 却下理由: 説明不能、stack単位の結果が不透明
```

**推奨死亡仕様**:

1. HP 0で20秒down。味方は4秒channelでrevive
2. down終了または全滅で死亡
3. Kit item、装備中Armor、Main weaponは100%保持
4. Backpackはowner専用Graveへ入り5分維持
5. 素材・消耗品の25%だけ確定消失
6. Void等で回収不能なら90秒後にBaseへ転送し、同じ25%だけ失う

Randomではなく確定規則にする。期待改善度 **92%**。残留懸念 **20%**。

### R-05 — コアが弱るほど防衛能力が止まる

**Grade G5 / 対処優先度 99%**

25%以下でKit変更と防衛item rechargeを止める現行案は、
優勢側ではなく劣勢側から選択肢を奪う。さらに0から50だけ修理すれば
90秒Last Standを何度でも解除でき、逆に理解したチームは簡単に延命できる。

```text
R-05 Core negative feedback 99%
├─ Critical時に緊急防衛を強化 98%
│  ├─ defense recharge +25%
│  ├─ raid scrap drop +25%
│  └─ emergency recall cooldown -50%
├─ Last Standを1試合1回へ制限 100%
├─ 復旧閾値を15%=150 integrityへ 98%
├─ 1 waveの漏出damageを200でcap 97%
└─ 防衛機能停止を継続 18%
```

推奨Core状態:

| Integrity | State | 効果 |
|---:|---|---|
| 61–100% | STABLE | 通常 |
| 31–60% | STRAINED | respawn +2秒、repair drop +15% |
| 1–30% | CRITICAL | respawn +4秒、defense recharge +25%、緊急Recall強化 |
| 0% 初回 | LAST_STAND | 45秒、150まで直さなければ敗北 |
| 0% 再発 | DESTROYED | 即敗北 |

低耐久には一つの罰と複数の逆転手段を与える。
意図的に低耐久を維持して緊急bonusをfarmできないよう、
CRITICAL bonusはCrisis中だけ有効、Perfect Defense reserveは
Core 60%未満では半減、match終了時Core integrityを小bonusへ反映する。
期待改善度 **91%**。残留懸念 **17%**。

### R-06 — 最終Bossと拠点防衛がクライマックスを奪い合う

**Grade G5 / 対処優先度 98%**

Bossと同時に最大RaidをBaseへ送ると、全員でBoss mechanicsを学ぶ楽しさと、
自陣へ残る責任が衝突する。常に誰か一人が「Bossを遊べない」が最適なら、
協力ではなく当番になる。

```text
R-06 climax split 98%
├─ 防衛成果をExpedition Windowへ変換 100%
│  ├─ perfect defense 1回 = shield reserve +45秒
│  ├─ reserve min 120秒 / max 300秒
│  └─ Boss開始時にCore shieldとして自動展開
├─ Boss中の通常Raid停止 99%
├─ Boss専用addだけGlobal Budget内でspawn 97%
└─ 2名を常時自陣へ残す 21%
```

防衛を上手く行ったチームほど、最後に全員でBossへ集中できる。
防衛失敗もBossを不可能にはせず、安全時間が短くなるだけにする。

期待改善度 **96%**。残留懸念 **8%**。

### R-07 — 途中参加がチームを一時的に弱くする

**Grade G5 / 対処優先度 98%**

新規参加者は装備が弱い。一方、接続人数で即時scaleすると敵だけ増える。
既存参加者のreconnectと新規late joinを分けない場合、補給箱の再取得も起きる。

```text
R-07 late join disadvantage 98%
├─ effectivePlayersを120秒で徐々に増加 100%
├─ phase別Reinforcement Crateを1回支給 97%
├─ reconnectは保存snapshotを復元 100%
├─ join前に得た資源・報酬を除外 94%
└─ 接続直後にfull scaling 8%
```

Reinforcement Crate:

| Join time | 内容 | power ceiling |
|---:|---|---|
| 0–8分 | 選択Kitのみ | STARTER |
| 8–15分 | food、iron相当tool、Recall 1 | field中央値の60% |
| 15–20分 | armor一式、weapon、food | field中央値の75% |

Crate itemは売却・Team pool投入不可。新規参加だけに1回。
既存playerのreconnectは退出時inventoryを復元し、Crateを出さない。

期待改善度 **93%**。残留懸念 **15%**。

### R-08 — Kitが永続的な縦powerになる

**Grade G5 / 対処優先度 100%**

現行validationはKit単体で合計12%、upgrade単体で4%までだが、
複数upgradeを合算した最終上限がない。「高Level Kitほど強い」
「最大で2–3人分」は、Kitはroleではなくfield gearが強いという前提と衝突する。

```text
R-08 meta power creep 100%
├─ 高Level = 高powerを廃止 100%
├─ upgradeを相互排他sidegradeへ 98%
├─ active upgrade budgetを導入 100%
├─ Normal Kitを常に95%以上viableにする 98%
└─ 2–3人分の能力を許す 5%
```

Kit power budget:

- passive: 1 stat最大3%、全合計5%
- active: 持続10–45秒、cooldown120–360秒
- sustained team DPS寄与: 10%以下
- 瞬間的player-equivalent: 通常0.25人、最大1人を10秒まで
- Objectiveに必須のKitを作らない
- Kit別win-rate差4 percentage points以内
- 高Levelは複雑さ、選択肢、見た目をunlockし、純粋な強さをunlockしない

期待改善度 **95%**。残留懸念 **12%**。

### R-09 — 自由建築とpathfindingが衝突する

**Grade G5 / 対処優先度 99%**

Minecraftの自由建築は魅力だが、Raid Laneの完全封鎖、NPC囲い、
Mob stack、迂回不能、意図的grief、main-thread pathfinding再計算を生む。
「3–32 connected blocks」は形状が合法でも経路が合法とは限らない。

```text
R-09 build/path exploit 99%
├─ Defense Plot + Blueprint方式 96%
│  ├─ block投入で段階建築
│  ├─ nav corridorを常に保証
│  └─ destructionを耐久値で処理
├─ 自由装飾枠を別に残す 91%
├─ placementごとにnav検証 62%
│  └─ 残留: 高cost、race、複雑な誤判定 68%
└─ 完全自由建築 20%
```

推奨Defense Plot:

- 各Lane 3–5 socket
- Barricade、Iron Gate、Slow Lantern、Disruptorから選択
- 見た目はBlockを段階設置してMinecraftらしさを残す
- collision shapeはapproved schematicだけ
- 1 Laneを完全封鎖できない
- 敵Breacherは耐久値を削り、自然Blockを無制限に破壊しない

期待改善度 **94%**。残留懸念 **13%**。

### R-10 — 最強Gateの序盤出現

**Grade G4 / 対処優先度 96%**

どの場所にも最強Gateが出ること自体は、世界の恐怖と記憶に残る事件になる。
しかし序盤装備で避けられず、採掘場所や帰路を封鎖するなら理不尽である。

```text
R-10 early strongest gate 96%
├─ 最強Gateの出現可能性は維持 88%
│  ├─ dormant状態30秒
│  ├─ map全体へThreat表示
│  ├─ 接近/攻撃までspawn開始しない
│  └─ 回避可能な迂回路を保証
├─ 序盤撃破時は相応のjackpot報酬 94%
├─ 必須Resource nodeを封鎖しない 100%
└─ 出現直後に最大Mobを放つ 4%
```

「存在し得る」と「必ず今戦わせる」を分離する。Obsidian Gateは
rare optional eventとして扱い、序盤の主要進行条件にしない。

期待改善度 **87%**。残留懸念 **21%**。

### R-11 — Gate破壊が採掘作業になる

**Grade G4 / 対処優先度 90%**

42 blockを一つずつ壊すだけなら、敵を処理した後に残る長いcleanupになる。
Block数が多いことと攻略が深いことは同じではない。

```text
R-11 gate cleanup 90%
├─ 3つのweak point方式 96%
│  ├─ crystal破壊
│  ├─ elite dropをsocketへ投入
│  └─ structural block直接破壊
├─ 方法を混ぜると最速 92%
├─ Tierでmechanicを追加 88%
└─ 単純block数だけ増加 18%
```

例:

- Rubble: 6 block、直接破壊のみ
- Stone: 12 blockまたはGuard Captain撃破で6 damage
- Iron: 2 weak point + 10 structure
- Fortified: shield crystalを先に停止
- Obsidian: 3 weak point、elite key、最後にcore block

期待改善度 **82%**。残留懸念 **20%**。

### R-12 — 耐久が「良いitemを使わない」動機になる

**Grade G4 / 対処優先度 96%**

現行repairは現在のmaximumへ0.90、次に0.85を掛けるため、
元最大値ではなく劣化後最大値へ複利で縮む。Common 0.60と
Legendary 2.20は3.67倍差であり、rarityがstatでも強い場合は二重強化になる。

```text
R-12 durability avoidance 96%
├─ 0 durabilityで消滅させずWORN化 98%
├─ repairをoriginal maximum基準にする 100%
├─ rarity耐久差を最大2倍以内へ 93%
├─ Boss lootへ残り試合時間保証 95%
└─ 複利repair劣化を維持 11%
```

推奨:

- 0で `WORN`: damage/armor -20%、特殊効果停止、itemは残る
- Repair 1回目: original maxの100%
- 2回目: 80%
- 3回目以降: 60%
- Commonはrepair不可でもすぐ再craft可能
- Legendaryは強さではなくbuild固有効果と長い寿命を持つ
- 30%/10%で音・Lore・ActionBar警告

期待改善度 **90%**。残留懸念 **16%**。

### R-13 — Enchant設備が投資罠になる

**Grade G4 / 対処優先度 94%**

Protection、Unbreaking、Mendingを抜く判断は上限管理として理解できる。
ただしTableとBookshelfを自作させ、XPも使わせた後で有用候補が少ないと、
経験者ほど「作らないのが正解」と判断する。

```text
R-13 enchant trap 94%
├─ Vanilla random UIをcustom 3-choiceへ 98%
├─ 禁止候補を表示段階から完全除外 100%
├─ XP costと効果を事前表示 100%
├─ enchantをsidegrade中心にする 94%
└─ vanilla候補を後処理で削除 24%
```

推奨Enchant pool:

- weapon: Cleave、Execute、Stagger、Elemental Focus
- tool: Vein Pulse、Salvage、Quick Hands
- armor: Mobility、Recovery、Hazard Resist
- utility: Chest Sense、Recall Stability、Repair Efficiency

純粋な常時Damage Reductionは入れず、条件・trade-offを持たせる。
TableとBookshelfは物理設備として必要だが、結果はCustom GUIで決定する。

期待改善度 **88%**。残留懸念 **19%**。

### R-14 — 協力ゲーム内で仲間が競争相手になる

**Grade G5 / 対処優先度 98%**

Chestの早取り、Oreの取り合い、Boss dropの取り合い、貢献点稼ぎは、
敵ではなく味方を損失源にする。特に途中参加者は採掘済みfieldへ来る。

```text
R-14 internal competition 98%
├─ Chestをpersonal loot化 98%
├─ Boss rewardをteam unlock + personal roll化 100%
├─ Common resourceをTeam Requisitionへdeposit可能 94%
├─ contributionを報酬主軸から外す 96%
└─ shared physical dropの早取り 12%
```

Loot原則:

- Chestは各player 1回だけ開けられ、内容は個別
- Bossは全員へ確定token、個別item候補3つ
- Rare nodeは採掘者へitem、Teamへ少量の共有credit
- 他人のGraveは取得不能、持ち主のために運ぶ操作だけ可能
- 参加前に回収済み資源はlate join報酬へ含めない

ContributionはAFK判定、commendation、実績には使うが、
勝利報酬の大部分を個人scoreで差別化しない。

期待改善度 **93%**。残留懸念 **11%**。

### R-15 — 長時間後の失敗が「全部無駄」に見える

**Grade G4 / 対処優先度 94%**

40分後のBoss失敗が0報酬なら、次回への学習より退出が先に来る。
逆に失敗でも満額なら勝利動機がない。

```text
R-15 late failure 94%
├─ progress別partial reward 97%
│  ├─ participation base
│  ├─ lieutenant progress
│  ├─ wall breach
│  └─ boss phase reached
├─ victory multiplier 100%
├─ ABORTED/AFKは別処理 100%
└─ defeat 0 reward 7%
```

暫定報酬:

| 結果 | 基準報酬 |
|---|---:|
| early defeat <10分 | 15% |
| 1 lieutenant | 25% |
| wall breach | 40% |
| final boss attempt | 55% |
| victory | 100% |

個人参加時間とAFK判定を掛ける。敗北でも採掘した永続itemは持ち帰らないため、
pointsの部分報酬は経済を壊しにくい。

期待改善度 **86%**。残留懸念 **18%**。

### R-16 — 帰還移動が防衛を担当固定にする

**Grade G4 / 対処優先度 97%**

敵地へ進んだplayerがRaid warningを見て徒歩で戻る場合、
間に合わないか、以後遠出しなくなる。Teleportだけでは前線へ戻る二度手間が残る。

```text
R-16 travel tax 97%
├─ RecallとForward Returnを一組で提供 100%
│  ├─ base recall 6秒channel
│  ├─ damageで中断
│  ├─ cooldown 6分
│  └─ defense後60秒以内はcheckpointへ帰還可
├─ 中間checkpoint unlock 94%
└─ 徒歩帰還のみ 9%
```

Raid warning中はRecall channelを4秒へ短縮してよい。
防衛後に元の前線へ戻れるから、全員が交代で守れる。

期待改善度 **92%**。残留懸念 **14%**。

### R-17 — Bossがparty条件で詰む

**Grade G4 / 対処優先度 96%**

HPだけを人数倍するとspongeになる。特定Kit、Enchant、Rare dropを要求すると、
Session内で取り逃した時点で勝敗が決まる。

```text
R-17 boss hard lock 96%
├─ activation時のeffectivePlayers snapshotでscale 98%
├─ HPよりadd数/同時mechanic数をscale 95%
├─ 全mechanicを全Kitで解決可能 100%
├─ wipe後はphase checkpointを残す 91%
└─ 特定Kit必須 3%
```

Boss設計基準:

- 主要mechanic 3つまで
- 即死は20秒以上前から段階予兆、または明確な安全地帯
- 4人時は同時処理1、8人時2、12人時3
- HP scaleは4→12人で最大2.2倍程度
- player加入/退出は90秒EMAで反映し、戦闘中の急変を避ける
- wipe後はBoss HP全回復でもphase unlockは保持

期待改善度 **89%**。残留懸念 **20%**。

### R-18 — Lane交互固定は解かれた後に作業化する

**Grade G3 / 対処優先度 78%**

完全ランダムは理不尽だが、North/South完全交互は一度理解すると判断がない。

```text
R-18 lane solved 78%
├─ anti-repeat weighted random 91%
│  ├─ 前回以外 70%
│  ├─ 同Lane連続 20%
│  └─ split feint 10% late only
├─ Laneは20秒前に確定表示 100%
└─ 完全random直前告知 14%
```

出現Laneは変えても、warning後に裏切らない。
予測と対応を遊びにし、騙し討ちは演出上のlate modifierへ限定する。

期待改善度 **72%**。残留懸念 **22%**。

### R-19 — Marketを足すと別ゲームになる

**Grade G4 / 対処優先度 91%**

Session itemは終了時に消える。ここへpersistent player marketを入れると、
価格形成、bot、不正取引、古参資産、combat power格差が主問題になる。
現行の面白さ検証より先に経済運営が必要になる。

```text
R-19 market scope 91%
├─ 初期はpersistent P2P marketを入れない 95%
├─ Match-local Requisition Board導入 92%
│  ├─ fixed price
│  ├─ team shared stock
│  └─ defense/recall/repair utilityのみ
├─ 将来はcosmetic/recipe素材だけ検討 76%
└─ combat gear自由市場 8%
```

Requisition Boardは「市場らしい資源判断」を残しつつ、
価格操作とpay-to-winを持ち込まない。

期待改善度 **84%**。残留懸念 **10%**。

### R-20 — プレイヤーが敗因を説明できない

**Grade G4 / 対処優先度 97%**

Gate、Raid、Core、Boss、耐久、時間が同時に動くと、
何が敗北へ繋がったか分からない。理不尽さは実際の難易度だけでなく、
予兆、回避手段、結果の説明不足から生まれる。

```text
R-20 unreadable failure 97%
├─ Threat HUD一本化 100%
├─ warningにLane/ETA/推奨人数を表示 98%
├─ death/defeat recap 95%
├─ unavoidable damageをtelemetry化 97%
└─ chat messageだけ 16%
```

HUD最小要素:

- Current objective
- Core integrity/state
- Threat state (`REST / BUILDUP / ASSAULT / RECOVERY`)
- 次の確定脅威のLaneと秒数
- Recall可否
- Expedition Window reserve

期待改善度 **91%**。残留懸念 **12%**。

## 6. 推奨度100%の設計パッケージ

### 6.1 中核サイクル

```text
LobbyでKit選択
  ↓
安全な3分で初期資源と進路を決める
  ↓
探索・採掘・Chest・Gateからfield powerを得る
  ↓
Threat warningを見て「続行 / 帰還 / 分隊」を判断
  ↓
Base Crisisを切り返しExpedition Windowを貯める
  ↓
Lieutenantを2体倒しWallをbreach
  ↓
貯めた安全時間中に全員でFinal Boss
  ↓
Victory / progressに応じたDefeat reward
```

この因果を崩さない。

- 探索は装備とObjective情報を得る
- 防衛は最終攻略時間を得る
- Bossは唯一の勝利手段
- Kitは行動方法を変えるが、担当を固定しない
- Persistent progressionは選択肢を増やすが、勝率を購入しない

### 6.2 対象人数と試合時間

**推奨度 100%**

| 項目 | 推奨 |
|---|---|
| balance基準 | 8人 |
| Normal admission | 4–12人 |
| 1–3人 | 別のExpedition Lite rule |
| 13人以上 | 別instanceへ分割 |
| 目標中央値 | 40–44分 |
| hard cap | 50分 |
| 30分 | Quick modeとして別設定 |
| 60分 | Long modeとして別設定 |

「30–60分のどこか」では調整基準が2倍ずれる。Normalの標準を42分へ固定し、
他の長さはmode modifierとして分ける。

### 6.3 推奨timeline

| 時間 | Phase | 主な状態 |
|---:|---|---|
| 0:00–3:00 | ARRIVAL | Core shield、Gateなし、Kitと進路確認 |
| 3:00–12:00 | ESTABLISH | outer探索、Common/Uncommon、軽いCrisis 1–2回 |
| 12:00–24:00 | EXPAND | Lieutenant 1、Rare素材、Gate mechanic追加 |
| 24:00–34:00 | SIEGE | Lieutenant 2、強Raid、Wall準備 |
| 34:00–44:00 | ASSAULT | Expedition Window、Final Boss |
| 44:00–50:00 | OVERTIME | Threat最大、Boss攻略継続、追加報酬なし |

Phaseは時間だけで進めず、Objective進捗と時間の両方を使う。
早いチームは先へ進める。遅いチームは敵powerではなく報酬効率と
Threat頻度が徐々に厳しくなる。

### 6.4 Threat Director v1

**固定Wave置換の推奨度 100%**

#### 状態

```text
REST
  ├─ minimum 45s
  └─ crafting/mining保証
      ↓
BUILDUP
  ├─ 20–35s
  ├─ Lane、Threat tier、ETA表示
  └─ Recall短縮
      ↓
ASSAULT
  ├─ 45–90s
  ├─ spawn budget消費
  └─ Gate/Raid/Boss addを統合
      ↓
RECOVERY
  ├─ 60–120s
  ├─ large spawn禁止
  └─ loot/repair/forward return
      └────────→ REST
```

#### Team Intensity

0–100の非表示内部値。UIには4段階だけ出す。

```text
recentDamageRatio       0–25
downedPlayersRatio      0–20
coreLeakRecent          0–20
activeThreatBudgetRatio 0–20
teamSeparation          0–10
lowSupplyEstimate       0–5
```

- `>=70`: ASSAULT開始禁止、Recoveryを延長
- `45–69`: 小型Pressureのみ
- `<45`: 次のBUILDUPを許可
- 120秒以上戦闘がない: 小型field encounterを許可

Directorは勝たせるために敵を消すのではなく、
「回復不能な重なり」を禁止する。

#### Threat budget

| Entity | cost |
|---|---:|
| Grunt | 1 |
| Archer/control | 1.5 |
| Armored | 3 |
| Elite | 4 |
| Breacher | 5 |
| Siegebreaker | 8 |
| Mid-boss | 14 |
| Final Boss reservation | 18–24 |
| Golem | deployable budget 2 |
| Decoy | deployable budget 1 |

`effectivePlayers`は接続者の90秒EMA。late joinは120秒で1人分へ増える。

### 6.5 Base Core v2

**推奨度 100%**

Coreの役目は即死判定ではなく、チームの防衛成績を記録し、
最終攻略時間へ変換すること。

```text
integrity = 1000
leakDamagePerWaveCap = 200
lastStandCount = 1
lastStandDuration = 45s
recoveryThreshold = 150
```

Mob別leak:

| Mob | Core damage |
|---|---:|
| Grunt | 8 |
| Archer | 10 |
| Armored | 14 |
| Elite | 20 |
| Breacher | 24 |
| Siegebreaker | 35 |

全Mob一律10は、見た目と脅威の関係を壊す。

#### Repair

- Raid Mobが`Siege Scrap`を落とす
- `1 Siege Scrap + 1 Iron`で50 repair
- 4秒channel、damageで中断
- 1 Crisis中のrepair上限200
- actual lost integrityだけContribution対象
- 自作damageや同じdamageの往復でpointを増やせない

#### Perfect defense

条件:

- そのCrisisでCore leak 0
- 主要Defense Plotが1つ以上生存
- Waveを時間内にclear

報酬:

- Expedition Window reserve +45秒
- Team Requisition +1
- 個人Support/Combat差にかかわらず全員へ小報酬

### 6.6 Raid v2

**推奨度 98%**

- 定刻ではなくDirectorが開始
- warningは最低20秒
- spawnからCore到達まで最低15秒の経路
- Laneはwarning後に変更しない
- 1 Crisisは2–4 subwave
- 敵が残っている間に次Crisisを開始しない
- `effectivePlayers`増加はenemy count中心、HPは小さくscale
- 劣勢時に敵damageを上げない

暫定scale:

| effective players | count | HP | damage |
|---:|---:|---:|---:|
| 4 | 0.75x | 0.90x | 0.95x |
| 6 | 0.90x | 0.95x | 0.98x |
| 8 | 1.00x | 1.00x | 1.00x |
| 10 | 1.15x | 1.05x | 1.03x |
| 12 | 1.30x | 1.10x | 1.05x |

人数増加をHP spongeだけで処理しない。

### 6.7 Exploration Gate v2

**最強Gateを全域で可能にする案の採用推奨度 88%**

条件付きで採用する。

- OuterのObsidian出現率は1–2%
- 30秒dormant
- 必須Resource、Spawn、帰還路から24 block以上
- 発見時にmap markerとThreat rank表示
- playerが24 block以内へ入り、さらに攻撃/採掘するまで起動しない
- 回避可能
- 序盤撃破はEpic候補とExpedition Window +60秒

Gateは「不運で死ぬ罠」ではなく、
「今挑むか後で戻るか」のoptional decisionにする。

### 6.8 Defense Plot

**自由Barricadeからの変更推奨度 96%**

各Laneに次を配置:

| Plot | Cost例 | 役割 | 上限 |
|---|---|---|---:|
| Wood Barricade | plank 12 | ground block、低耐久 | lane 2 |
| Iron Gate | iron 8 + bars 6 | 高耐久、Breacherに弱い | lane 1 |
| Slow Lantern | redstone 4 + crystal 1 | 8 block slow field | lane 1 |
| Disruptor | copper 8 + XP | armored traitを一時停止 | team 2 |
| Alarm Bell | iron 4 | Lane予告+5秒、weakpoint表示 | team 1 |

全playerが作れる。Kitは速度、cost、再配置を少し改善するだけ。
Plot修理はCrisis中50%効率、Recovery中100%効率。

### 6.9 Recall / Forward Return

**推奨度 100%**

全player共通itemでありKitではない。

```text
Recall:
  channel 6s
  Crisis warning中 4s
  damageでcancel
  cooldown 360s
  Baseへ移動

Forward Return:
  Crisis clear後60sだけ有効
  直前のadmitted checkpointへ戻る
  combat中不可
```

「防衛へ戻れる」だけでは半分の解決である。
元の探索へ戻れることまで保証する。

## 7. Kitの輪郭

### 7.1 Kit設計原則

Kitはroleではない。次の3点だけを変える。

1. 開始5分の便利さ
2. 2–6分に一度の戦術的な動詞
3. ごく小さなpassiveまたは情報

禁止:

- そのKitがいないとObjectiveを達成できない
- 常時2人分以上のdamage/heal
- 高Level Kitが低Level Kitの完全上位互換
- Kit変更でability cooldownをreset
- Kit変更回数で死亡時lossを増やす

### 7.2 最初に実装するKit

最初から8–12 Kitを作らず、4つでloopを検証する推奨度 **100%**。

#### Normal — 推奨度100%

目的: 無料の基準であり、最後まで弱くならない。

- Start: stone tool、food、Compass
- Active `Adapt`: その場で1回だけFIELD recipeの必要素材を20%減免
  （節約価値上限8、BREACH/BOSS recipe不可）
- Passive: なし
- Unlock: 初期

Normalのwin-rateを全Kit中央値から±2 points以内にする。

#### Trapper — 採用推奨度98%

Fantasyは良いが、damage summonではなく「敵の流れを変えるKit」にする。

**Golem Beacon**

- Mythic Iron Golem 2体
- lifetime 45秒
- cooldown 360秒
- 1体あたり0.20 player相当、2体合計0.40 player相当
- playerからdamage不可
- Base/Defense Regionから24 block外へ出ない
- Final Bossへtarget不可
- 主能力はknockback/stagger、damageは低い

**Decoy**

- lifetime 25秒
- cooldown 120秒
- radius 14
- Boss、Lieutenant、Siegebreakerは完全taunt不可
- Eliteは3秒だけtaunt後に90秒resistance
- 同じMobへの連続tauntは50%→25% duration

**Item drop**

- 通常Qはcancelして警告
- Sneak+Qを1秒長押しするとdrop成立
- 成立した瞬間にactive summonを破壊
- owner以外は使用不可

現行の3分Golemは、40分試合で複数回使うと防衛の相当部分をAIへ任せる。
45秒に縮めて「危機を切り返す」能力にする。

#### Surveyor — 採用推奨度96%

- Start: low-tier pickaxe、Map Lens
- Active `Survey Pulse`: radius36、12秒
  - personal unopened Chest
  - Gate weak point
  - Rare node方向
  - 次のcheckpoint
- cooldown 180秒
- Passive: Compass情報更新+20%
- 独占能力ではなく、他playerも目視探索できる

「探索が速い」ではなく「チームの次の判断が良くなる」Kit。

#### Quartermaster — 採用推奨度93%

- Start: portable basic station、少量coal
- Active `Field Station`: 60秒、cooldown300秒
  - smelt/craft speed +25%
  - recipe検索
  - Common itemをSalvageへ変換、1回上限
- Passive: Team Requisition deposit時に5% bonus、phase capあり
- 最強craftを専有しない

### 7.3 後から検討するKit

| Kit | 推奨度 | 動詞 | Mandatory化リスク |
|---|---:|---|---:|
| Breaker | 88% | Gate weakpointへcharge | 36% |
| Pathfinder | 84% | temporary scaffold / checkpoint | 42% |
| First Responder | 82% | 1 revive channel短縮 | 55% |
| Warden | 70% | projectile shield | 68% |
| Forager | 76% | food/salvage変換 | 31% |

WardenとMedic系は「いないと困るrole」になりやすいため後回し。

### 7.4 Kit変更

**転職保持率penaltyの廃止推奨度 100%**

置換仕様:

```text
successfulChanges 0–2:
  cost 0

successfulChanges 3+:
  Recalibration Shard 1

all changes:
  base quartermasterのみ
  channel 8s
  cooldown 90s
  active summon破壊
  ability-family cooldown維持
```

Recalibration ShardはMid-boss、Rare Chest、Team Requisitionから得る。
死亡時lossと結びつけない。

### 7.5 Kit upgrade

Upgradeは累積購入ではなく、match前に選ぶLoadout budget方式。

```text
upgrade slots = 2
budget = 4
minor sidegrade cost = 1
major sidegrade cost = 2
```

Trapper例:

- `Heavy Frame` cost2: Golem lifetime +15s、移動速度-20%
- `Rapid Decoy` cost2: Decoy cooldown -25%、radius -3
- `Salvaged Core` cost1: Golem death時にSiege Scrap 1、match cap2
- `Silent Lure` cost1: Decoy設置音低下、taunt開始+2秒

同じ軸のupgradeは相互排他。全取得して純powerを積まない。

## 8. Item、Craft、Enchant、Loot

### 8.1 powerの出所

| Source | 目的 | power目安 |
|---|---|---:|
| Kit | 開幕の方向付け | 25–35 |
| Common Chest | 即時の穴埋め | 40–55 |
| Field Craft | 労力に対する主装備 | 60–80 |
| Dangerous Chest | tempoとrare effect | 70–90 |
| Breach Craft | 後半build完成 | 85–105 |
| Boss/Final | 勝利補助・記念 | 100–115 |

同時間帯では、面倒なCraftがChest品より約10–15%強くてよい。
Chestは「今すぐ使える」、Craftは「選べて少し強い」で差別化する。

### 8.2 Recipe表示

全recipeを最初から知る方針は維持できる。

- 未達条件も灰色で表示
- 必要XP、特殊item、作業時間を先に表示
- `今作れる`、`素材1つ不足`、`Breach後`でfilter
- 30以上のrecipeを同一画面へ平坦表示しない
- Recipe pinを3つまでHUDへ出す

### 8.3 Personal loot

- Chest内容はplayerごとに生成
- 1人1Chest 1回
- late joinにも未開封状態
- rarity bad-luck protection:
  - Dangerous Chest 4回連続Rare未満なら次はRare保証
- Bossは候補3つから1つ選択
- Team unlock itemは全員へ同じ機能を解放

### 8.4 Durability v2

```text
durability reaches 0
  -> WORN
  -> item remains
  -> base stats -20%
  -> unique effect disabled
  -> repairable
```

| Rarity | base durability factor | repair回数 |
|---|---:|---:|
| Common | 0.70 | 0 |
| Uncommon | 0.90 | 1 |
| Rare | 1.10 | 2 |
| Epic | 1.25 | 2 |
| Legendary | 1.40 | 3 |

repair最大値はoriginal基準。Rarity間の寿命差を2倍以内にする。

### 8.5 Enchant v2

Table、Bookshelf、XPというMinecraftの準備は残す。
結果だけをdeterministic choiceへ変える。

1. Tableをplayer craft
2. Bookshelf数でTier 1–3
3. itemを置く
4. 禁止Enchantを除いた3候補を表示
5. XPを払って1つ選ぶ
6. rerollはLapis追加、回数cap

禁止:

- Protection系
- Unbreaking
- Mending
- 常時大幅damage増加

許可するCustom Enchantは、条件・用途・trade-offが明示できるものだけ。

## 9. Death、Revive、Respawn

### 9.1 Downed state

**導入推奨度 96%**

```text
health 0
  -> DOWNED 20s
  -> move不可、crawlのみ
  -> enemy target priority低下
  -> teammate revive channel 4s
  -> damageでrevive channel中断
  -> timer 0でdeath
```

全員downで10秒team wipe判定。まだ立っているplayerがいる間は復活可能。

### 9.2 Death cost

| Item | 処理 |
|---|---|
| Kit-bound item | 100%保持 |
| Equipped armor | 100%保持 |
| Main weapon | 100%保持 |
| Backpack equipment | Grave |
| Material/consumable | 75% Grave、25%消失 |
| Objective key | Team stateへ返却 |

Graveはowner専用5分。回収不能位置では90秒後にBaseへ転送。

### 9.3 Respawn

| Core | delay |
|---|---:|
| STABLE | 6秒 |
| STRAINED | 8秒 |
| CRITICAL | 10秒 |
| LAST_STAND | 12秒 |

Core低耐久の罰は4秒差に留め、防衛能力はむしろ緊急強化する。

## 10. Progression、Contribution、報酬

### 10.1 Persistent progression

Persistent pointsの二重構造は良い。

- cumulative: Level判定、減らない
- spendable: Kit/sidegrade/cosmeticへ使う

ただしLevel unlockは強さではなく複雑さへ使う。

推奨配分:

| Unlock | cumulative Level | spendable |
|---|---:|---:|
| Normal/Surveyor | 0 | 0 |
| Trapper | 1 | low |
| Quartermaster | 2 | low |
| sidegrade slot 2 | 3 | 0 |
| complex Kit | 4+ | medium |
| cosmetic/effect | any | medium/high |

新規playerが初日から最終Bossへ十分貢献できなければならない。

### 10.2 Contributionの用途

現行のCombat、Objective、Gathering、Crafting、Support、Revive分類は維持可能。
ただしraw scoreをそのままpoints差へ変えると、効率行動のfarmになる。

推奨:

- Team outcome: 報酬の70%
- Participation/progress: 20%
- Individual contribution: 最大10%
- live順位表は出さない
- end screenでは「最も助けた行動」を称賛し、総合順位を作らない
- categoryごとにphase cap
- repairはnet integrity、craftはTeamが初めて得たrecipeだけ高評価
- same correlation、同一Block反復、自己damageは無効

### 10.3 Failure reward

敗北でも進捗に応じ15–55%。Victoryは100%に加え、
Core integrity、optional Gate、Boss timeで小さなbonus。

勝利と敗北の差は十分残し、40分が完全消失しないようにする。

### 10.4 Team Requisition Board

Persistent Marketではなくmatch-local fixed-price shop。

Deposit:

- wood、stone、common ore、duplicate Common item
- contributor名は表示するが個人所有権は消える

Purchase:

- Core repair material
- Recall recharge
- Defense Plot refill
- shared food crate
- Recalibration Shard
- Expedition Window +15秒、match cap2

購入は個人連打で消費されないよう、5秒提案表示後にTeam stockから購入。
高額purchaseは2人confirm。Combat gearそのものは売らない。

### 10.5 報酬契約 — プレイヤーは最終的に何を受け取るか

**Grade G5 / 対処優先度 100%**

「item」「point」「token」「credit」を同じ報酬として記述すると、
試合終了時に消える物とLobbyへ持ち帰る物が実装ごとに入れ替わる。
報酬の正本を次のように固定する。

| 層 | 具体例 | 保存期間 | 主な目的 |
|---|---|---|---|
| Run-local | 武器、防具、素材、食料、craft catalyst | 試合終了まで | その試合のbuildを作る |
| Team progression | Lieutenant key、Core ward、checkpoint、Window | 試合終了まで・Team共有 | 攻略状態を前へ進める |
| Result | 遠征経験値、支給ポイント | 永続 | Level、Kit、sidegrade、cosmetic解放 |
| Collection | cosmetic素材、称号、図鑑記録 | 永続 | 収集と市場。combat powerへ直結させない |

#### Result reward

- **遠征経験値**: cumulative値。減らず、Levelと複雑なKitの解放条件になる
- **支給ポイント**: spendable値。Kit、sidegrade、cosmeticへ使う
- 基準量は `Team outcome 70% + Participation/progress 20% +
  Individual contribution 最大10%`
- 敗北時は進捗に応じて勝利基準の15–55%
- AFK、意図的な放置、参加3分未満にはpassive completion rewardを出さない
- 途中参加者は参加前に完了したObjectiveのResult rewardを受け取らない

#### Boss / Lieutenant reward

- Lieutenant報酬は原則Run-localまたはTeam progressionであり、
  その試合の後半を変える
- Final Boss撃破はResult reward 100%を確定し、全eligible playerへ
  同一のBoss tokenを1つ記録する
- 追加の個人報酬は共有dropにせず、候補3つから1つを選ぶ
- Final Boss撃破で試合が直ちに終わる場合、候補は次の試合のcombat gearに
  しない。Collection reward、cosmetic、称号、または支給ポイントbonusとする
- 旧AzMythic item IDや検証用金インゴットは移行資料・受取経路fixtureであり、
  MuCraft正式報酬ではない

#### Optional high-risk reward

Obsidian Gate、Rare event、危険な近道は、避けても勝利可能でなければならない。
挑戦時は次の二種類を同時に置く。

1. その試合を有利にする即時報酬
   - 高品質Chest
   - Window reserve
   - shortcut解放
   - rare craft catalyst
2. 試合終了時に確定する小さなCollection / Result bonus
   - Gate討伐記録
   - cosmetic素材
   - 支給ポイントbonus

失敗時に永続combat powerを失わせない。高危険を選んだ理由が、
勝敗にかかわらずEnd recapへ残るようにする。

#### Market境界

- Team Requisition Boardはmatch-localであり、Lobby市場ではない
- 初期実装ではplayer間のcombat gear売買を行わない
- Persistent Marketを追加する場合、最初の対象はCollection rewardと
  recipe/cosmetic素材に限定する
- 遠征経験値、支給ポイント、Boss tokenは直接取引不可

```text
R-22 reward ontology 100%
├─ 報酬4層を保存期間で分離 100%
├─ Result rewardの二重pointを明記 100%
├─ Boss shared dropを廃止し個人選択化 100%
├─ Final Boss後に使えないRun-local gearを報酬にしない 98%
├─ Optional危険へ即時+永続の二段報酬 94%
└─ 旧MythicMobs dropを無条件で正式移植 6%
```

## 11. Mid-boss、Wall、Final Boss

### 11.1 Lieutenant

毎回同じ順序の2体では作業化する。3候補から2体をmap manifestで選ぶ。

| Type | 変えるもの | reward |
|---|---|---|
| Gate Warden | Exploration Gate強化 | Gate breaker key |
| Quartermaster | enemy armor/supply | craft catalyst |
| Beastmaster | Raid mob composition | Core ward |

どの2体でもWallを開けられる。倒す順序で後続の脅威が変わる。

### 11.2 Wall breach

単なるBlock破壊ではなく、2つのLieutenant keyをsocketへ入れ、
60秒の攻城Crisisを耐える。

- Wallに3 weak point
- playerはattackまたはchargeでdamage
- enemy reinforcementはGlobal Budget内
- 成功時にcheckpoint unlock
- 全playerへForward Return anchor

### 11.3 Final Boss

Final Bossの目的はbuild完成を試すこと。基地当番を試すことではない。

推奨phase:

1. **Read**: 予兆とsafe zoneを学ぶ
2. **Break**: Armor weakpoint + adds
3. **Commit**: Arena変化、全mechanic混合

Boss開始時にExpedition Windowを展開。

- reserve 120–300秒
- その間Core無敵、通常Raid停止
- Window終了後はCore Raid再開するがBoss arena内に明確警告
- Boss HPはresetしないか、phase checkpointを保持

これにより序盤防衛が最終戦へ意味を持つ。

## 12. 「理不尽ではない」の判定条件

難しいことと理不尽なことを分ける。

### Fairness contract

脅威が大きいほど、次の4項目を満たす。

1. **予兆**: 見る・聞く・HUDのうち2つ以上
2. **猶予**: 対処開始までの最低秒数
3. **選択**: 戦う、避ける、遅らせるのうち2つ以上
4. **説明**: 失敗後に原因を一文で表示

| Threat | 最低予兆 | 回避可否 | Damage cap |
|---|---:|---|---:|
| normal field encounter | 3秒 | 可 | なし |
| Exploration Gate | dormant 30秒 | 可 | Gate cap |
| Base Crisis | 20秒 | 帰還/分隊 | Core 200/wave |
| Elite attack | 1.5秒 | dodge/interrupt | player max HP 60% |
| Boss lethal | 5秒以上 | safe zone/interrupt | 原則即死なし |

### 理不尽判定質問

Playtest後、死亡ごとにplayerへ聞く。

- 何に倒されたか説明できるか
- 5秒前に何をすれば避けられたか
- 次回は違う行動を取れるか
- Gear/Kitではなく判断で改善できるか

4項目中3未満なら、その死亡は難易度ではなくreadability問題。

### Threat公平性decision tree

```text
脅威がplayerへ損失を与えた
├─ 事前予兆が2 channel以上あったか
│  ├─ No → 原則「理不尽」。予兆を追加
│  └─ Yes
│     └─ 判断してから対処する最低時間があったか
│        ├─ No → 数値ではなく猶予を増やす
│        └─ Yes
│           └─ Gear/特定Kitなしで2つ以上の対処法があったか
│              ├─ No → Mandatory loadout。対処法を追加
│              └─ Yes
│                 └─ 失敗が次の失敗を自動確定させたか
│                    ├─ Yes → loss cascade。comebackを追加
│                    └─ No → 高難易度として許容可能
```

Randomnessは結果ではなく状況を変えるために使う。
Lane、Mob組合せ、Gate tierはrandomでよいが、warning後のLane変更、
回避不能な最強Gate、random item消失は避ける。

## 13. 面白いロジックかの判定

面白さは要素数ではなく「判断が別の結果を生むか」で測る。

### 残すべき判断

- 危険なGateへ今挑むか、装備後に戻るか
- Raid warning時に全員戻るか、分隊するか
- Common素材を自分のCraftかTeam defenseへ使うか
- Lieutenantをどちらから倒すか
- Expedition WindowをBossへいつ使うか
- Kitを変えるためにBaseへ戻る価値があるか

### 削るべき作業

- 既に勝敗が決まった後の42 block cleanup
- 45秒ごとに同じLaneへ戻る
- 低耐久itemを何度も同じ素材で直す
- 貢献点のため同じ行動を反復
- Boss中に一人だけBaseへ残る

### 1 decision / 3–5 minutes

Normalでは3–5分に一度、チームへ意味のある選択が発生すればよい。
45秒ごとに判断を要求すると、実際には毎回同じ反応を自動化する。

## 14. UI・Communication

### HUD

```text
[Objective] Lieutenant: Gate Warden  1/2
[Core] 740/1000 STRAINED
[Threat] BUILDUP — North Lane 18s
[Window] 135s stored
[Recall] READY
```

### Alert level

- Blue: information、Gate discovered
- Yellow: Crisis BUILDUP、20秒以上
- Red: Core leak、Boss lethal、Last Stand

Redを常用しない。頻繁な警報は警報として機能しなくなる。

### End recap

- Victory/Defeatの直接原因
- Core total leakと最も大きいWave
- Lieutenants/Breach/Boss progress
- playerごとの称賛1つ
- 次回改善できる一文

例:

> South LaneのSiegebreaker 2体がCoreへ70 damageを与え、
> 2回目のCore停止により敗北しました。次回はDisruptorまたは
> Breacher優先targetが有効です。

## 15. 難易度設定

最初からMob statを細かく変える5段階は不要。

### Normal

- 本文の基準
- revive/downあり
- Last Stand 1回
- failure rewardあり

### Hard（後から）

- Threat budget +15%
- warning -5秒、最低15秒
- Elite mechanic追加
- reward +25%
- Core damageは増やしすぎない

### Expedition Lite（1–3人）

- Base Crisis規模を大幅縮小
- Golem assistance 1
- Lieutenantは1体
- Boss mechanic同時数1
- 同じNormal leaderboardへ混ぜない

## 16. 実装直前のDomain設計案

ここからはコードではなく、責務と状態の提案である。

### 16.1 Aggregate / Service

| Component | Authority | 主な状態 |
|---|---|---|
| MatchAggregate | 勝敗・phase・roster | phase、timer、result |
| ThreatDirector | 脅威開始許可 | state、intensity、budget |
| BaseCoreAggregate | Core damage/repair | integrity、lastStandUsed |
| CrisisAggregate | 1回の防衛 | lane、subwaves、leak、perfect |
| GateAggregate | 1 Gateの状態 | dormant/active/exhausted/destroyed |
| PlayerRunState | death/join/Kit | down、grave、join snapshot |
| KitRuntime | active/cooldown/change | selected Kit、family cooldown |
| ExpeditionWindow | 最終安全時間 | stored、active、expiresAt |
| RequisitionLedger | Team資源 | deposits、purchases、caps |
| ContributionLedger | anti-AFK/commendation | phase別category |

`ThreatDirector`はMobをspawnしない。spawn許可とbudget allocationだけを返す。
Paper adapterがspawnし、実体IDを登録する。

### 16.2 主要event

```text
PLAYER_ADMITTED
PLAYER_RECONNECTED
PLAYER_DOWNED
PLAYER_REVIVED
PLAYER_DIED
PLAYER_GRAVE_RECOVERED

THREAT_BUILDUP_STARTED
CRISIS_STARTED
CRISIS_SUBWAVE_CLEARED
CORE_LEAKED
CORE_REPAIRED
CRISIS_CLEARED
PERFECT_DEFENSE_AWARDED

GATE_DISCOVERED
GATE_ACTIVATED
GATE_WEAKPOINT_DESTROYED
GATE_DESTROYED

KIT_CHANGE_STARTED
KIT_CHANGED
DEPLOYABLE_SPAWNED
DEPLOYABLE_EXPIRED

LIEUTENANT_DEFEATED
WALL_BREACH_STARTED
WALL_BREACHED
EXPEDITION_WINDOW_STARTED
FINAL_BOSS_ACTIVATED
FINAL_BOSS_PHASE_CHANGED
FINAL_BOSS_DEFEATED
```

全eventに:

- eventId
- matchId
- occurredAt
- actorId optional
- correlationId
- phase

を持たせる。

### 16.3 必須invariant

```text
activeThreatCost <= globalThreatBudget
pathfindingEntityCount <= hardCap
coreLeakInOneCrisis <= 200
lastStandStartedCount <= 1
expeditionWindowStoredSeconds <= 300
onePlayerHasAtMostOneActiveKit
kitChangeNeverReducesDeathRetention
abilityFamilyCooldownSurvivesKitChange
bossActive => normalBaseCrisisNotActive
lateJoinSupplyGrantedAtMostOnce
reconnectNeverReceivesLateJoinSupply
graveOwnerCannotChange
objectiveItemNeverBecomesWorldLoot
```

違反時は難易度を続行せず、該当subsystemをfail closedして証跡を残す。

### 16.4 Threat Director設定案

```yaml
normal:
  targetPlayers: 8
  minPlayers: 4
  maxPlayers: 12
  rest:
    minimumSeconds: 45
    maximumSeconds: 90
  buildup:
    minimumWarningSeconds: 20
  recovery:
    minimumSeconds: 60
    maximumSeconds: 120
  intensity:
    assaultBlockThreshold: 70
    pressureOnlyThreshold: 45
  budget:
    base: 18
    perEffectivePlayer: 3
    minimum: 30
    maximum: 54
    pathfindingHardCap: 48
  exclusions:
    blockDuringBoss: true
    blockDuringLastStand: true
    blockWithDownedPlayers: 2
```

数値はconfig化し、codeへ埋めない。Match resultへ使用config revisionを記録する。

### 16.5 World manifest追加候補

現在のanchorだけでは、実際に間に合うLaneか検証できない。

```text
raidLane:
  spawn
  coreTarget
  stagingRegion
  routeWaypoints[]
  minimumTravelSeconds
  maximumTravelSeconds
  defensePlots[]
  recallLanding

defensePlot:
  id
  blueprintTypeAllowlist[]
  boundingRegion
  navCorridorRegion

checkpoint:
  id
  position
  unlockCondition
  forwardReturnAllowed

resourceRegion:
  expectedCommonYield
  expectedRareYield
  replenishmentPolicy
```

MuProject側のworld admissionで次を検査:

- Spawn→Core routeが15–35秒
- 2 block幅のnav corridor
- Plotを全建築してもrouteが1本以上残る
- Core、Quartermaster、Recall landingが封鎖不能
- 各初期spawnからwood/stone/foodまで90秒以内
- Lieutenant間の移動時間差が30%以内
- 必須Resourceの総量が12人分を満たす

### 16.6 Kit schema追加候補

```text
KitDefinition:
  powerBudget
  passiveBudget
  activeAbilityFamily
  cooldownSeconds
  maximumPlayerEquivalent
  objectiveExclusive=false
  bossTargetAllowed
  allowedRegions
  upgradeGroups[]

KitUpgrade:
  budgetCost
  mutuallyExclusiveGroup
  delta
  tradeoff
```

validation:

- 合計active upgrade cost <= 4
- 同じexclusive groupは1つ
- final modifier合計 <= 5%
- playerEquivalent <= 1.0、10秒超なら <=0.5
- `objectiveExclusive`は必ずfalse

## 17. Abuse / Grief対策

### Kit

- Kit itemを他人へ渡せない
- ordinary dropをcancel、意図dropだけ許可
- cooldownはplayer+ability familyで管理
- reconnectでcooldown復元
- change中にdamageでcancel

### Core repair

- current missing integrity以上をpoint化しない
- phase/correlation cap
- Siege ScrapはCrisis由来のみ
- repair cancel時は素材を消費しない
- 0→150未満ではLast Stand解除しない

### Contribution

- 同じBlockのplace/break反復は0
- Team stockのdeposit/withdraw反復は0
- AFK中のsummon damageだけではfull participationにしない
- Decoy tauntはSupportだが1 Mob 1 Crisis 1回だけ

### Building

- Blueprint外BlockはDefenseとして認識しない
- Core/Quartermaster/Recall周囲をplacement禁止
- piston、fluid、explosionでDefense Plotを移動不能
- Team memberの完成Defenseを直接破壊不能
- 変更はRecovery stateのみ、Crisis中はrepairだけ

### Late join

- UUIDごと1 Crate
- reconnect snapshotとexclusive
- Crate itemはTeam stock、trade、drop不可
- join後3分未満はcompletion/victory passive rewardなし

## 18. Playtest scenario

### PT-01: 4人最低人数

- 2人探索、2人Craft中にCrisis
- 全員Recallしてclear可能か
- Forward Returnで90秒以内に元進捗へ戻れるか
- Boss mechanicsが1同時処理に収まるか

Pass:

- Core leak中央値100以下
- down 0–2
- Crisis後Recovery 60秒以上

### PT-02: 8人基準

- 4探索、2Craft、2Base近辺
- 1人late join at 15:00
- 途中でObsidian Gateを発見するが回避
- 2 Lieutenantを別順序で攻略

Pass:

- late joinが5分以内にfield gear中央値75%以上
- enemy count増加がjoinから120秒以降
- Obsidian Gateが必須経路を塞がない

### PT-03: 12人上限

- 全員が同じCrisisへ帰還
- Decoy 2、Golem 4が同時
- Gate 2基active

Pass:

- pathfinding entity <=48
- p95 tick <=45ms
- threat budget invariant違反0
- player視点で敵密度が不足しない

### PT-04: 劣勢comeback

- Core 220
- 2人down
- Defense Plot半壊

Pass:

- Directorが大型ASSAULTを開始しない
- emergency toolsで1 Crisis後400以上へ回復可能
- 敗北しても直接原因を80%以上のplayerが説明可能

### PT-05: Trapper exploit

- BossへDecoy
- Q誤操作
- Kit変更往復
- disconnect/reconnect
- 複数Trapperでtaunt chain

Pass:

- Boss target変更0
- ordinary Qでsummon消失0
- 意図dropで即消失
- cooldown reset0
- Elite永久taunt0

### PT-06: 40分後Boss wipe

Pass:

- phase checkpoint保持
- playerの次の改善行動が明確
- partial reward 55%
- 直後quit意向が30%未満

### PT-07: grief

- Core囲い
- Quartermaster囲い
- Lane完全封鎖
- Team stock全消費
- 他人Grave取得

Pass: すべて不可能。

## 19. Telemetryと合否基準

### Game health

| Metric | 目標 | Stop line |
|---|---:|---:|
| match duration median | 40–44分 | <32 or >50 |
| first meaningful choice | <90秒 | >180秒 |
| combat : recovery | 55:45前後 | combat >70% |
| player説明可能な死亡 | >=80% | <65% |
| unavoidable Core damage | <10% | >20% |
| death後5分以内quit | <8% | >15% |
| final Boss到達率 | 55–75% | <40% |
| Normal win-rate | 35–55% | <25 or >65 |
| late join 5分後gear ratio | >=75% | <60% |

### Kit health

| Metric | 目標 | Stop line |
|---|---:|---:|
| Kit pick-rate | 8–40% | <5 or >55 |
| Kit win-rate差 | <=4 points | >7 |
| Normal pick-rate | >=12% | <5 |
| Kit別damage差 | <=15% | >25% |
| objective completion exclusive | 0 | 1件以上 |

### Technical health

| Metric | 目標 | Stop line |
|---|---:|---:|
| p95 tick | <=45ms | >50ms |
| p99 tick | <=80ms | >120ms |
| active pathfinders | <=48 | >54 |
| target rewrite/entity/sec | <=10 | >25 |
| orphan summon | 0 | 1件以上 |
| duplicate reward | 0 | 1件以上 |

### Economy / reward health

| Metric | 目標 | Stop line |
|---|---:|---:|
| individual contribution share | <=10% reward | >20% |
| one category share | <=40% contribution | >55% |
| Team stock unused | 15–45% matches | >70% |
| failure reward/victory | 15–55% | >70% |

Stop lineへ達した場合、content追加を止めてsystemを直す。

## 20. 実装順序案

この節のSlice A–Dはgame system全体の段階を指す。
地形・道路・Resource Siteだけを先に証明する最小world成果物は、
25章の **World Slice A0** と呼び、名称を区別する。

### Gameplay System Slice A — まず面白さを確認

推奨度 **100%**

1. 8人固定、40分固定
2. Threat Director stateとglobal budget
3. Core v2、1 Last Stand
4. 2 Lane、Blueprint Barricadeだけ
5. Normal/Trapper/Surveyor/Quartermaster
6. Recall + Forward Return
7. 1 Lieutenant pair + 1 Boss
8. Personal Chest

Market、Level upgrade、多数Kitは入れない。

### Gameplay System Slice B — 公平性

1. Downed/Grave
2. late join Crate/effective scaling
3. partial failure reward
4. deterministic Enchant
5. contribution normalization

### Gameplay System Slice C — 再プレイ性

1. Lieutenant 3候補から2
2. Gate mechanic variants
3. Kit sidegrades
4. difficulty mode
5. Requisition Board

### Gameplay System Slice D — Persistent progression

PlaytestでNormal Kit viabilityとwin-rate差を確認後だけ導入。

## 21. 採用・却下の最終推奨

### そのまま残す

- Lobby → isolated instance → Lobby
- 20分late join window
- Kitはroleではない
- Field gearがKitより強い
- 2 Lieutenant → Wall → Final Boss
- player-built enchanting fixture
- strongest Gateが全域でrare出現し得る
- Coreという防衛対象
- TrapperのGolem/Decoy fantasy
- source worldをMuProject、runtimeをMuCraftが担当

### 条件付きで残す

- 30–60分: Normalを42分へ固定し、別modeへ分離
- rarity durability: WORN化とoriginal基準repairへ変更
- frequent raid: fixed intervalではなくDirector管理
- free barricade: approved Defense Plot内だけ
- high-level Kit: 強さではなく複雑さunlock
- strongest early Gate: dormant、optional、回避可能

### 廃止推奨

- Kit変更回数で死亡保持率を10%ずつ下げる — **廃止推奨100%**
- Core Critical時に防衛item rechargeを止める — **廃止推奨99%**
- Gate/Raid/Bossごとの独立Mob cap — **廃止推奨100%**
- Final Boss中の通常Base Raid — **廃止推奨99%**
- 0 integrityから50 repairで無制限Last Stand解除 — **廃止推奨100%**
- 複利で最大耐久が下がるrepair — **廃止推奨96%**
- 高Level Kitを純粋に強くする — **廃止推奨100%**

## 22. 最終的なゲームの輪郭

MuCraftの楽しさは、Mob数やitem数そのものではない。

- 遠くへ進めば強くなるが、守りへ戻る判断が必要
- 防衛が成功すれば、最後に仲間全員でBossへ集中できる
- Rareな最強Gateは恐ろしいが、見て避け、後で挑める
- Kitは「誰が必要か」ではなく「どう解くか」を変える
- 死亡は痛いが、40分のplayerを戦力外にはしない
- 敗北しても何が悪かったか分かり、次の試合で改善できる

この状態なら、MMO的なLobby/Instance/Progressionを持ちながら、
RPGのLevel上げではなく、1試合ごとの判断と協力が中心になる。

## 23. MuProject / MythicMobs成果物による品質変動

### 23.1 結論

改善は必要。推奨度 **100%**。

ただし「MythicMobsへVFXを増やす」だけでは不足する。
必要なのは次の4層を別々の正本として持つこと。

```text
EncounterSpec
  └─ いつ、何体、どの役割を組み合わせるか
      ↓
MobBehaviorSpec
  └─ 何を見て、誰を狙い、いつ諦めるか
      ↓
AttackSpec
  └─ 予兆、commit、damage、interrupt、recovery
      ↓
EffectSpec
  └─ gameplay VFX、impact、decorative、sound
      ↓
generated MythicMobs YAML
```

EffectSpecはVFXの正本、YAMLは派生成果物とする。
Global pacing、勝敗、Core damage、Threat budgetはMuCraft authorityに残し、
MythicMobs YAMLへ埋め込まない。

### 23.2 体感品質への設計上の寄与

以下は統計ではなく、制作優先度としての配分。

| Layer | 品質寄与目安 | 失敗時 |
|---|---:|---|
| MuProject geometry / sightline / route | 30% | Mobが詰まる、予兆が見えない |
| Encounter composition / pacing | 25% | 同じ敵が多いだけ |
| Mob behavior / attack grammar | 25% | 人形的、最短距離だけ |
| VFX / sound / impact feedback | 20% | 理不尽、攻撃が軽い |

良いVFX + 悪いbehaviorは「派手な人形」になる。
良いbehavior + 悪いVFXは「賢いが理不尽」になる。
両方良くてもMuProjectの路地幅、段差、遮蔽物が悪ければ戦闘は崩れる。

### 23.3 「人間寄り」に必要なのは知能ではなく意図

Mobがplayerのように高度な判断をする必要はない。
playerが次を読み取れることが重要。

- 今、何を狙っているか
- 攻撃を始めたか
- 途中で止められるか
- どこへ逃げればよいか
- 攻撃後に反撃できるか
- DecoyやBarricadeへどう反応したか

推奨行動文法:

```text
OBSERVE
  -> SELECT INTENT
  -> TELEGRAPH
  -> COMMIT
  -> IMPACT
  -> RECOVERY
  -> REASSESS
```

毎tick targetを選び直さない。Intent決定後は短時間commitし、
終了後に再評価する。この「迷わない時間」と「隙」が、
機械的な最短距離AIより生物らしく見せる。

### 23.4 Mob role

最初は役割を6種類以内へ制限する。

| Role | Intent | playerのcounterplay |
|---|---|---|
| Grunt | playerへ圧力 | kite、stagger |
| Archer | line of sight維持 | cover、接近 |
| Controller | 移動区域を制限 | zone外へ移動、interrupt |
| Breacher | Defense Plot優先 | focus fire、Decoy一時誘導 |
| Elite Caller | 周囲Mobを同期 | interrupt、先に撃破 |
| Siegebreaker | Coreへslow commit | weakpoint、Disruptor |

同時に攻撃するMob数をAttack Tokenで制限する。

```text
meleeToken = min(3 + players / 3, 6)
rangedToken = min(2 + players / 4, 4)
heavyToken = 1
```

Tokenを持たないMobは囲む、移動する、威嚇する。
全員が同じtickに攻撃する状態を避ける。

MythicMobs単体でgroup token管理が不安定なら、
MuCraft側のEngagement Coordinatorがtokenだけ割り当て、
MythicMobsは割当済み行動を実行する。

### 23.5 AttackSpec品質契約

Attackごとに最低限次を持つ。

```text
id
mobRole
intent
targetPolicy
telegraphTicks
commitTicks
damageTick
recoveryTicks
damageShape
radius / height / angle
interruptible
interruptThreshold
counterplay[]
threatCost
effectSpecId
```

暫定最低値:

| Attack | Telegraph | Recovery |
|---|---:|---:|
| Normal melee | 8–14 ticks | 8–16 ticks |
| Ranged aimed | 14–24 ticks | 12–20 ticks |
| Elite control | 24–45 ticks | 20–35 ticks |
| Siegebreaker/Core attack | 40–70 ticks | 30–50 ticks |
| Boss lethal | 100 ticks以上 | mechanic依存 |

高damageほど予兆、commit、recoveryのどれかを長くする。
Tracking attackはcommit後に追尾角度を制限する。

### 23.6 EffectSpec / VFX品質契約

既存AzMythic規則をMuCraftでも採用する推奨度 **100%**。

- `telegraph / impact / recovery`を必ず分離
- Telegraphはdamageより前に終了
- 表示半径とdamage半径の差は0.25 block以内
- Impactはdamage tickから2–6 tickの強い変化
- Recoveryを新しい危険区域に見せない
- 赤、橙、黄を危険表示へ優先
- 青、紫、白は属性・装飾
- gameplay layerは性能削減対象にしない
- decorative layerから先に密度を落とす

既存effect単体budget:

| Scale | particles/tick | duration | active layers |
|---|---:|---:|---:|
| normal | 80 | 60 ticks | 4 |
| raid | 120 | 160 ticks | 6 |
| boss | 250 | 160 ticks | 8 |

ただし単体budgetを守っても、30 Mobが同時に使えばscene全体は超過する。
MuCraft側にEncounter VFX Budgetを追加する。

```text
gameplay layer: 常に表示
impact layer: 距離と重要度で優先
decorative layer: scene budget超過時に削減
```

Boss gameplay telegraphをRaid decorative particleが隠す場合、
Raid側decorativeを即時停止する。

### 23.7 具体例: Breacher

```text
OBSERVE:
  16 block以内のDefense Plotを探す

SELECT:
  Plotあり -> BREACH
  Plotなし -> Core route
  playerに3秒以上blockされた -> playerへ一時target

TELEGRAPH 30 ticks:
  正面cone、橙、低い警告音

COMMIT 10 ticks:
  追尾角度15度以内、knockback resistance上昇

IMPACT:
  Plot durability damage
  playerには中damage + knockback

RECOVERY 24 ticks:
  移動速度低下、weakpoint露出

REASSESS:
  Decoy resistance、Plot状態、Core routeを再確認
```

VFXだけでなく、狙い、commit、interrupt、隙まで一組にする。

### 23.8 MuProject側の必要成果物

MuProjectは見た目の良い街だけでなく、戦闘の読みやすさを保証する。

- Raid route幅、段差、頭上clearance
- Telegraphを見通せるsightline
- Archer用coverとplayer用cover
- Boss arenaのsafe zone視認性
- Spawn地点をplayer視界へ直接出さないocclusion
- Defense Plotとnav corridor
- Effect colorが背景Blockへ埋もれないcontrast evidence
- 4/8/12人時の退避面積

World manifestには座標だけでなく、route travel time、minimum width、
line-of-sight checkpoint、arena capacityを持たせる。

### 23.9 Human reviewが必要な範囲

Static validationで保証できる:

- tick、radius、targeter一致
- 未知mechanic禁止
- particle budget
- phase順序
- missing Mythic ID

Simulatorで保証できる:

- 時系列
- 形状
- camera angle
- layer別視認

Human playtestでしか保証できない:

- 攻撃意図が一度で伝わるか
- 怖いが避けられると感じるか
- Hitが重く感じるか
- 複数Mob時に重要Telegraphを見失わないか
- Recoveryを反撃機会として理解できるか

VFXを完全自動生成してhuman reviewを省く案の推奨度は **8%**。
Spec生成とvalidationは自動化し、最終採否をhuman reviewに残す。

### 23.10 成果物の最小単位

1 Mob完成の定義:

1. MobBehaviorSpec
2. 1–3 AttackSpec
3. 各AttackのEffectSpec
4. generated MythicMobs YAML
5. simulator preview
6. performance estimate
7. 4/8/12人scene test
8. fairness review記録

YAMLだけを完成物と扱わない。

### 23.11 制作順

1. Grunt、Archer、Breacherの3体
2. 3体だけで1 Crisisを構成
3. MuProject test laneで4/8/12人視認確認
4. Elite Callerを追加
5. Siegebreakerを追加
6. Lieutenant
7. Final Boss
8. decorative VFX密度を最後に上げる

最初から多数Mobと豪華VFXを作るより、
3体で「意図が読め、組合せで変化する」ことを確認する。

### 23.12 AI草案と人間制作のsemantic gap

**Grade G5 / 対処優先度 100%**

本当の問題は、MythicMobs制作者が人間的感覚を持つかではない。
AI草案の内部期待が文章へ完全に出ておらず、人間が別の妥当な解釈で
高品質なMobを作った後、AI側が「期待と違う」と判定できてしまうこと。

例:

> 「BreacherはBarricadeを優先し、重い攻撃で破壊する」

この一文だけでも次は全部成立する。

- 高速でBarricadeへ走り、短時間で破壊する
- 遅く歩き、長い予兆後に一撃で破壊する
- playerを無視してBarricadeだけを攻撃する
- playerに妨害されるとtargetを変える
- 範囲攻撃でBarricadeとplayerを同時に攻撃する

どれも文章違反ではない。しかしplay感は全く違う。

```text
R-21 semantic gap 100%
├─ AIの未記述期待を採否基準にしない 100%
├─ proseをContent Acceptance Packへ変換 100%
├─ 人間制作者が実装前に解釈を返す 98%
├─ golden sample 3体で感覚を校正 100%
├─ blind playtestを最終根拠にする 96%
└─ 完成YAMLを見てAIが主観修正 12%
```

#### 原則

AIが明文化しなかった期待は、制作後のreject理由にできない。

採否authority:

1. 明示されたgameplay contract
2. 自動validation
3. 合意済みreference
4. blind playtest結果
5. 人間review

AIの「イメージと違う」は5番目のadvisoryに留める。

### 23.13 Content Acceptance Pack

人間へprose草案だけを渡さない。
MobまたはAttackごとに次を1 packageとして渡す。

```text
content-pack/
  intent-card.yaml
  behavior-spec.yaml
  attack-spec.yaml
  effect-spec.json
  acceptance-scenarios.yaml
  creative-freedom.yaml
  negative-examples.md
  reference/
    simulator-preview.json
    expected-event-trace.json
```

#### Intent Card

数値ではなく、体験目的を固定する。

```text
playerShouldFeel:
  - 遅いが放置できない
  - 攻撃開始を見て妨害できる

playerShouldDo:
  - Breacherを優先targetにする
  - weakpointまたはinterruptを使う

playerShouldNotNeed:
  - 特定Kit
  - 事前暗記

failureShouldTeach:
  - Barricadeへ到達させる前に止める
```

#### Observable Contract

外から観測できる結果だけを固定する。

```text
MUST:
  - Plotが16 block以内かつrouteを塞ぐ時だけPlotを優先
  - target選択後30 ticksは変更しない
  - damage 30 ticks前から橙telegraph
  - impact後24 ticksは次攻撃不可

MUST NOT:
  - Bossをtauntする
  - player背後へteleportする
  - warning後にdamage radiusを変える

MAY:
  - 歩行animation
  - decorative smoke
  - 属性色のaccent
  - recovery中の音
```

内部のYAML構造は人間制作者に任せる。

### 23.14 Creative freedom boundary

| 区分 | 内容 | 変更authority |
|---|---|---|
| LOCKED | damage tick、radius、target policy、counterplay、threat cost | design review必須 |
| BOUNDED | movement speed、cooldown、particle density | declared range内 |
| CREATIVE | model、animation flavor、decorative VFX、voice | 制作者判断 |
| UNRESOLVED | 草案で決められていない事項 | 実装前に質問・仮説登録 |

人間の感覚を排除するのではなく、どこへ使ってよいかを明確にする。

### 23.15 Interpretation return

制作開始前に、人間制作者は短い解釈票を返す。

```text
I understand this mob as:
  遅い攻城役。player killより防衛設備の圧力が目的。

My assumptions:
  移動速度0.82
  attack間隔4秒
  playerへはknockback中心

Ambiguities:
  Decoyへ何秒反応するか未定
  Plotが複数ある時のpriority未定

Proposed deviations:
  狭い路地でtelegraphをconeからlineへ変更したい
```

草案側はこの時点で承認、修正、未決定を返す。
完成後に初めて解釈差が判明する状態を避ける。

### 23.16 Golden calibration set

大量制作前に3つだけ共同で完成させる。推奨度 **100%**。

1. **Golden Grunt**
   - 最小telegraph、基本impact、基本targeting
2. **Golden Breacher**
   - Objective priority、interrupt、Defense Plot連携
3. **Golden Boss Attack**
   - 大型予兆、safe zone、scene budget priority

この3つから次をstyle bibleへ固定する。

- warning colorとbrightness
- sound distance
- movementの重さ
- hit stop相当のimpact表現
- recoveryの見え方
- Mythic skill分割方法
- performance downgrade方法

以降のMobは「AI草案の記憶」ではなく、このgolden setとの比較でreviewする。

### 23.17 Acceptance scenario

Breacher例:

```text
Scenario A:
  8 players
  Wood Barricade 1
  player妨害なし
Expected:
  15–25秒で接触
  attack前30 tick warning
  3–5 attackで破壊

Scenario B:
  playerがinterrupt
Expected:
  attack cancel
  24–40 tick recovery
  immediate re-castなし

Scenario C:
  Decoy使用
Expected:
  最大3秒だけ反応
  90秒taunt resistance

Scenario D:
  狭いMuProject路地
Expected:
  telegraph面積90%以上がplayer視点で見える
  nav stuck 0
```

YAML implementationが異なっても、観測結果がcontract内なら合格。

### 23.18 Review loop

```text
AI draft
  ↓
Acceptance Pack生成
  ↓
Human interpretation return
  ↓
合意 / unresolved解消
  ↓
Human MythicMobs制作
  ↓
static validate + simulator
  ↓
canonical scene
  ↓
blind human playtest
  ↓
ACCEPT / REVISE with contract evidence
```

AIが完成品を見て新しい期待を追加した場合、それは不具合指摘ではなく
次revisionのdesign changeとして記録する。既存成果物を失敗扱いしない。

## 24. 試合幅・地形・緊張曲線の精緻化

この節は設計レビュー後の対話で明確になった改善を、既存設計へ統合する。
中核サイクルを変更するものではなく、「破綻しにくいが予定調和になる」
状態を避けるための契約である。

### 24.1 難易度は余裕を準備し、終盤で使い切らせる

MuCraftは常時切羽詰まるゲームにしない。推奨度 **100%**。

```text
探索の余裕
  -> 危険の予告
  -> 帰るか欲張るかの判断
  -> 短時間のCrisis
  -> 防衛成功による安堵
  -> より深い遠征
  -> 蓄えた安全時間をBossで消費
  -> 紙一重または余裕を残した決着
```

切迫感は、敵HPや敵数を常時上げるのではなく、playerが次を選んだ時に強める。

- 強Gateへの早期挑戦
- Crisis警告後も探索を継続
- 危険な近道の使用
- optional rewardの深追い
- Expedition Windowを使い切るBoss継続

Threat Directorは勝率を均一化するrubber-band AIではない。
回復不能な脅威の重複を止める交通整理役とし、playerの成功を必ずcounterする
挙動は禁止する。

### 24.2 PvEの試合幅

PvPの予測不能性を、完全randomではなく次の積として再構成する。

```text
試合の幅
= 初期条件の変化
× 途中イベント
× 敵roleの組み合わせ
× player行動への限定反応
× 過去の判断が残す結果
```

一試合で強く変化させる軸は2–3個まで。すべてを同時に変えず、
何が今回の特徴だったかをEnd recapで説明できるようにする。

不確実性は三層に分ける。

| 層 | 例 | 目的 |
|---|---|---|
| 予測可能 | 次のCrisis時期、Lane、危険度 | 計画を立てられる |
| 状況から推測可能 | 敵編成、Gate放置の影響、重要Defense | 観察と経験を報いる |
| 最後まで未確定 | Rare event、少数の敵枠、Boss副pattern | 驚きを残す |

敵反応はplayer戦術を無効化しない。

- 同じLaneを連続完封すると別Laneの重みが少し上がる
- Barricadeが多いとBreacher候補率が少し上がる
- Decoy多用後、一部Eliteが短時間耐性を持つ
- 全員遠征時、軽量侵入の候補率が上がる

反応採用率の暫定範囲は30–60%。必ずcounterを出す挙動は禁止する。

### 24.3 地形は背景ではなく判断system

危険度は敵の強さだけでなく、次の積で決まる。

```text
現在地
× Baseまでの帰還時間
× 使用可能経路
× 敵による経路圧力
× Crisisまでの残り時間
```

奥地はRare資源とChestが多い一方、帰還に時間がかかる。
突然の完全封鎖で罰するのではなく、playerが欲張った結果として
危険な位置へ入るようにする。

重要地点には原則3種類の経路を持たせる。

1. **主要経路**: 速く分かりやすいが、敵圧力を受けやすい
2. **迂回経路**: 遅いが、原則として完全閉鎖されない
3. **条件付き経路**: Gate撃破、修復、資源投入で利用可能

経路状態:

| 状態 | 生まれる判断 |
|---|---|
| Gate占拠 | 戦って短縮するか迂回する |
| 環境危険 | 損害を受けて通るか安全路を選ぶ |
| 一方通行 | 遠征用と帰還用を分ける |
| 修復可能 | 時間・資源を近道へ投資する |
| 時間限定開放 | 今使うか、後で諦める |
| 完全閉鎖 | 他経路が保証される場合だけ使用 |

完全閉鎖だけでは残った道を歩く一本道になる。Gate、修復、危険状態を使い、
「短いが戦闘」「長いが安全」のような比較を残す。

### 24.4 生成は検証済み構成から選ぶ

マップ全体を毎回作り直さない。ランドマークと距離感を学べるよう骨格を固定し、
橋、門、地下道、Gate占領地点など局所接続だけを変える。

最初は1 mapに3可変接続点を作る。

```text
北門: 通常 / Gate占拠 / 完全閉鎖
地下道: 通常 / 浸水 / 未開通
橋: 通常 / 修復可能 / 敵監視下
```

各状態を独立random抽選せず、play可能と確認した構成setから選択する。

```text
構成A: 北門閉鎖 + 地下道通常 + 橋修復可能
構成B: 北門Gate占拠 + 地下道浸水 + 橋通常
構成C: 北門通常 + 地下道未開通 + 橋敵監視下
```

生成後の必須validation:

- Baseから全必須Objectiveへ到達可能
- 各主要地点からBaseへ最低1経路
- 同一地区の完全閉鎖は1か所以内
- Gateを倒さなくても必須進行可能
- 最強Gateが唯一の帰路を塞がない
- 固定されたgeometryに対し、4/8/12人時の実測capacity evidenceを持つ
- 最長帰還時間が警告時間を超える場合、RecallまたはCheckpointを保証
- Crisis中の経路変更は事前予告され、手前に分岐がある

MuProject world manifest追加項目:

```text
routeId
from / to
normalTravelSeconds
detourTravelSeconds
minimumWidth
capacity4 / capacity8 / capacity12
stateCandidates[]
affectedByGate[]
recallAllowed
lineOfSightCheckpoints[]
escapeNodes[]
```

### 24.5 表側は4情報以内に圧縮する

内部systemが精密でも、playerへ同時に要求する判断は次へ圧縮する。

1. 今どこを攻略するか
2. 次のCrisisはいつ、どちらから来るか
3. Coreはどれだけ危険か
4. Bossへ安全に挑める時間はどれだけあるか

可変地形は開始時に全回答を表示しない。一方で到着まで完全に隠さない。

- 遠方の煙、崩落、Gate光で異常を示す
- 分岐前の道標へ閉鎖・危険状態を出す
- Surveyorは異常を早期発見できる
- 一度発見した状態をTeam mapへ共有する
- HUDへ推定帰還時間を出す

### 24.6 予定調和を検出するPlaytest

既存の合否に次を追加する。

| Metric | 目標 | Stop line |
|---|---:|---:|
| 意味の違うteam判断 | 3–5分に1回 | 8分以上発生なし |
| Crisis後の前線再開 | 90秒以内 | 150秒超 |
| 3試合目の新しい作戦会話 | 1試合2回以上 | 0回 |
| 可変軸の説明一致率 | player 80%以上 | 60%未満 |
| 唯一経路の予告なし閉鎖 | 0 | 1件以上 |
| Optional危険の自発挑戦率 | 20–60% | <10% or >80% |
| Directorに操作された感覚 | <20% | >35% |

設計の目標は「毎回違う物がrandomに出る」ことではない。

> playerが計画を立てられるが、その計画を最後まで同じ形では
> 実行できず、観察して相談し直すゲーム。

この状態を、MuCraftの再プレイ性に関する正式な設計目標とする。

## 25. World Slice A0 完成仕様・現状監査

Status: **ACTIVE DESIGN / PARTIAL IMPLEMENTATION / NOT HUMAN ACCEPTED**

対象: Base、Resource Site、地形、道路、限定戦闘、往復loop

目的: Gameplay System Slice Aへ拡張する前に、MuCraftの最小空間体験を実worldで証明する

この章はWorld Slice A0の設計、制作順、合否、現状を統合した正本とする。
別ファイルへ分散していた完成仕様は本章へ統合し、以後はここを更新する。

### 25.1 結論

World Slice A0の完成形は、単なる道路、schematic、地形previewではない。

```text
Base
  -> 出発
  -> Primary Route
  -> 中間landmark
  -> 限定戦闘
  -> Resource Site
  -> 資源objective
  -> 帰還判断
  -> Base
```

playerがこの往復loopを理解し、移動し、戦い、戻れるところまでを
最初のgameplay完成単位とする。推奨度 **100%**。

次の状態だけでは完成ではない。

- schematicが読み込める
- Objective座標が接続されている
- WorldPainter maskが連続している
- deterministic verifierが`PASS`
- LocalAIが`CANDIDATE`
- Inspectorが描画できる
- 上空から完成して見える

道路単体PASSはengineering milestoneであり、gameplay milestoneではない。

### 25.2 authorityと既存contractの関係

runtimeのNormal modeは`normal-mode-implementation-spec-v1.md`、
template admissionは`world-template-contract.md`と
`gameplay-geometry-contract-v4.md`を正本とする。

World Slice A0は次を許可しない。

- production worldへの配置
- template publication
- formal catalog promotion
- `HUMAN_ACCEPTED`の自動付与
- LocalAIによる最終採否
- BuildSrc原本の変更
- rejected revisionの上書き・削除

4/8/12人capacityについて、人数から道路幅を算出したり、
人数に応じて道路を動的に広げたりしない。

```text
PRIMARY_ROUTE_7
RESOURCE_WORK_ROAD_5
```

5と7は固定断面のdesign variantであり、収容人数ではない。
Gameplay Geometry Contract v4が要求する4/8/12人capacityは、
固定された完成worldに対するsimulationまたはplay reviewで実測し、
幅だけから推定しない。

### 25.3 完成範囲

World Slice A0へ含める。

- bounded Base departure area
- Base exit interface
- `PRIMARY_ROUTE_7`
- 必要箇所の`RESOURCE_WORK_ROAD_5`
- 最低1つの中間landmark
- 待機・合流・退避可能な小空間
- 1 Resource Site
- blockから測定したResource Site connector
- measured ground plane
- 1 bounded encounter location
- 1 resource objective
- Base→Resource Siteの往路
- Resource Site→Baseの復路
- 上記を同一場所に見せる周辺地形
- deterministic、section、fixed-camera、human-walk evidence

World Slice A0合格前は含めない。

- Defense Gate拡張
- Boss Approach
- Boss arena
- Threat Director統合
- 完全なCrisis
- 複数encounter chain
- 3状態のroute variation
- 全Normal map生成
- RoadKitの大量生産
- map全体のprocedural decoration
- production deployment

### 25.4 品質の供給源

推奨方式は次のhybridである。推奨度 **99%**。

```text
WorldPainter
  -> 地形大形状、heightmap、route mask

BuildSrc / schematic-library
  -> 人間制作の建築、橋、階段、擁壁、入口、landmark

MuCraft RoadKit
  -> 通常道路断面、地形適応、接続

deterministic validation
  -> identity、接地、路面、到達、clearance

LocalAI
  -> 検索、比較、失敗分類、修正順

human review
  -> 景観、自然さ、操作感、最終採否
```

BuildSrcは建築品質の正本になり得るが、完全な道路網の正本ではない。
道路関連資産は次に分類する。

```text
NATIVE_ROAD_ASSET
ROAD_ADAPTABLE_COMPONENT
NO_ROAD_SUPPORT
```

未知のconnector、勾配、ground plane、capacityは`UNKNOWN`のまま保持し、
推測で埋めない。

BuildSrcまたはschematic-libraryを利用する派生物は、必ず次を持つ。

- source asset ID
- source revision
- source schematic SHA-256
- registry identity
- validation tier
- reuse permission
- adaptation recipe
- derived schematic SHA-256

### 25.5 空間構成

```text
Base departure area
  -> Base exit
  -> Primary Route導入
  -> 中間landmark
  -> 地形適応区間
  -> 待機・合流pocket
  -> Resource Work Road
  -> Resource Site approach
  -> Resource Site entrance
  -> Resource Site objective
```

往路だけでなく復路からも理解できることを必須とする。

Base departure area:

- safe areaから出ることが分かる
- marker wallへ依存せず最初のrouteが読める
- 停止・方向転換・合流ができる
- Core、Quartermaster、保護機能と競合しない
- 帰還時にBase silhouetteを認識できる

中間landmark:

- 歩行面の外に置く
- 到着前から見える
- 往路と復路のorientationへ寄与する
- clearanceとcombat sightlineを塞がない
- random decorationだけを目的にしない

Resource Site:

- 主構造を認識できる
- exterior connectorをblockから証明する
- ground planeを測定する
- approachと帰路が読める
- 待機・合流場所を持つ
- objective位置をboundedにする
- 周辺地形が建物を埋没・浮遊させない
- 主路面を建物selectionで上書きしない

最初の候補は`quarry-undercroft`方向を維持する。
より良い新revisionが証拠付きで成立した場合だけ置換する。

### 25.6 RoadKit v1

#### 固定断面

```text
PRIMARY_ROUTE_7
RESOURCE_WORK_ROAD_5
```

`PRIMARY_ROUTE_7`はBaseからResource Site近傍までの主路、
`RESOURCE_WORK_ROAD_5`は資源地への接近・作業道とする。

見た目上、宣言幅すべてを同一舗装にする必要はない。
必要な歩行面を保ったうえで、路肩、排水、摩耗、植生を使える。

#### 地形適応mode

各道路区間を次のいずれかへ分類する。

```text
ROAD_FOLLOW_TERRAIN
ROAD_CUT_FILL
ROAD_STAIRS_OR_RAMP
ROAD_BRIDGE
```

`ROAD_FOLLOW_TERRAIN`:

- 小さな起伏だけに使う
- 歩行面を連続させる
- 未宣言の強制jumpを作らない
- 浮遊、埋没、1 block穴を作らない

`ROAD_CUT_FILL`:

- 浅い窪み、限定的な切土・盛土に使う
- 切土・盛土量に上限を持つ
- 露出した直方体掘削面を残さない
- 必要箇所へ擁壁を持つ
- 不自然なplateauを作らない

`ROAD_STAIRS_OR_RAMP`:

- 短い意図的な高低差に使う
- 両端connectorを一致させる
- head collisionを作らない
- 装飾を歩行envelopeへ侵入させない

`ROAD_BRIDGE`:

- 谷、水路、空洞、切盛土では不自然な区間に使う
- 固定幅の連続deck
- deck穴0
- 両端abutment
- 必要な支柱が地盤まで到達
- 両端connector一致
- 橋下地形を巨大掘削しない

橋判定を深さ3、長さ4など単一閾値だけで決めない。
少なくとも次を入力にする。

- depth
- span
- valley floor width
- entry/exit elevation
- bank grade
- water/void
- required fill volume
- required retaining-wall height
- connector compatibility

どのmodeでも成立しない場合、別route、別component、別placementへ戻る。
自由な幅変更、自由曲げ、無制限伸縮、巨大掘削、任意穴埋めは禁止する。

### 25.7 final-block road validation

road mask、予定centerline、支持数だけでは合格にしない。
最終assemblyの実blockからwalkable surfaceを再構築して検証する。

- 全centerline区間にwalkable top surface
- 足元がair、liquid、非支持stateでない
- 原則2 block以上のhead clearance
- 許容外step 0
- 許容外grade 0
- 1 block以上の路面穴0
- 幅方向の内部欠損0
- edge erosionによる欠損0
- 後段の地形・装飾による路面上書き0
- bridge deck欠損0
- abutment両端存在
- 必要支柱の地盤到達
- road/bridge/building connector一致
- Base→Resource Site surface連結
- Resource Site→Base surface連結

下層supportが存在するだけでは、playerが立つsurfaceの証拠にならない。

各candidateは次の中間状態を比較可能に保存する。

```text
terrain-only
route-classification
road-surface-before-structures
structures-and-bridges-applied
final-assembly
```

可視欠陥の座標について、どの段階で初めて発生したか追跡可能にする。

### 25.8 review経路

標準順:

1. 軽量2D俯瞰
2. route縦断面
3. 代表横断面
4. 違反座標一覧
5. final-block surface validation
6. 限定offline Minecraft export
7. GPU Minecraft fixed camera
8. 往復first-person walk
9. 必要な局所だけ3D Inspector

大規模CPU Canvasまたは全地域CPU 3D描画を標準経路にしない。
一時viewer／HTTP processは、人間が保持を求めない限り確認後に停止する。

fixed camera:

- Baseからroute出口
- route入口から最初のlandmark
- 中間地点の往路方向
- 中間地点のBase方向
- Resource Site approach
- Resource Siteから帰還方向
- 最大高低差区間
- bridge、主要擁壁、stairs
- road-to-building connector

human terminal review:

- 道が生成物ではなく意図された構造に見える
- 地形、道路、橋、建築が同じ場所に属して見える
- 過剰な道標なしで方向が読める
- 復路方向も読める
- 窪地へ適切な橋・切盛土・階段が選ばれている
- scaleと支持構造に納得できる
- Resource Site到着を認識できる
- 歩行が退屈・不自然・反復的でない

human rejectionは画像、位置、理由、candidate identityとともに
`REJECTED_HUMAN_VISUAL`または`REJECTED_HUMAN_PLAY`で保存する。

### 25.9 movement、encounter、最小loop

final-blockとfixed-camera review合格後だけmovement評価へ進む。

- 不要な引っ掛かり・強制jumpがない
- 主路を説明なしで追える
- landmarkがorientationへ寄与する
- Resource Site到着を認識できる
- 振り返った後に帰路を再取得できる
- off-road shortcutが主路を無意味にしない
- 不合理な落下を誘発しない
- Resource Site前で停止・合流できる
- 往路・復路時間を記録する

4人reviewは操作感、視認性、合流、退避、後続combatを確認する
代表human scenarioであり、道路幅の計算ではない。

movement合格後、Resource Site approachまたは意図的に拡幅した
中間pocketへ1 bounded encounterだけ追加する。

- retreatとreposition
- sightline
- enemy navigation
- 不自然なoff-road侵入
- 戦闘後の方向再取得
- 道路そのものが偶発的なarenaになっていない

Threat Director、Crisis、Gate、Bossはまだ入れない。

最初のgameplay合格単位:

```text
Base
  -> Primary Route
  -> bounded encounter
  -> Resource Site
  -> resource objective
  -> return decision
  -> Base
```

記録:

- outbound time
- encounter time
- objective interaction time
- return time
- orientation failure
- navigation defect
- retreat failure
- human disposition

### 25.10 合格後のroute variation

最小往復loopがhuman acceptedになった後だけ次へ進む。

```text
NORMAL_PRIMARY_ROUTE
PARTIAL_BLOCKAGE_WITH_PERMANENT_DETOUR
CONDITIONAL_SHORTCUT_OPEN
```

すべての構成で必須Objective到達、Base帰還、恒久経路を保証する。
shortcutは常に唯一の正解にせず、時間、危険、資源、前提行動の
いずれかとtrade-offにする。

その後の拡張順:

```text
Base <-> Resource Site
  -> Resource Site <-> Defense Gate
  -> Defense Gate <-> Boss Approach
  -> Boss Approach <-> Boss Arena
  -> complete Base return
```

各connectionを新しいimmutable revisionとして検証する。
全mapを一度に生成しない。

### 25.11 candidate state

```text
DRAFT_INPUTS
PASS_SHA_BOUND_INPUTS
PASS_ROUTE_CLASSIFICATION
PASS_FINAL_BLOCK_SURFACE_VALIDATION
PASS_LIGHTWEIGHT_SECTION_REVIEW
PASS_OFFLINE_EXPORT_VALIDATION
READY_FOR_GPU_HUMAN_WALK_REVIEW
REJECTED_DETERMINISTIC
REJECTED_HUMAN_VISUAL
REJECTED_HUMAN_PLAY
READY_FOR_BOUNDED_ENCOUNTER
READY_FOR_SLICE_LOOP_REVIEW
HUMAN_ACCEPTED
```

`HUMAN_ACCEPTED`だけがhuman dispositionを表す。
どの先行stateもpublication、production、catalog promotionを意味しない。

### 25.12 fail-closed

次の場合は停止または前revisionへ戻る。

- source identity/SHA不一致
- provenance/reuse permission不足
- BuildSrc原本変更が必要
- connector/ground planeが推定のまま
- 可視欠陥のroot causeを特定できない
- final surfaceに穴がある
- 4つの地形適応modeのどれでも成立しない
- 無制限伸縮・巨大掘削が必要
- deterministic evidenceとrendered evidenceが矛盾
- production world mutationが必要
- LocalAIへ最終採否authorityが必要
- rejected revisionの上書きが必要

### 25.13 現状監査 — 2026-07-26

状態語:

- `DONE`: 宣言したscopeで証拠付き完了
- `PARTIAL`: 一部成立したが次gateへ昇格不可
- `REJECTED`: 証拠を保持した不合格
- `NOT RUN`: 未実施
- `BLOCKED`: 前提不足により意図的停止

| Area | State | Current evidence / limit |
|---|---|---|
| BuildSrc inventory | DONE | 582件、source schematic SHA 582/582一致、registry不変 |
| MuCraft asset candidates | DONE | 80件、`REUSE` 32、`ADAPT` 48 |
| Asset yard selection | DONE | 18件 |
| Resource Site proposals | DONE | 3案 |
| LocalAI asset advisory | DONE | `REWORK` 16、`CANDIDATE` 2、自動承認0 |
| Road source audit | DONE | native road 1、adaptable component 50、road supportなし532 |
| WorldPainter candidate-r7 inputs | DONE | 27/27 input PASS |
| WorldPainter Minecraft export | NOT RUN | r7は`TERRAIN_AND_ROUTE_INPUT_ONLY` |
| RoadKit fixed profiles | PARTIAL | 5幅・7幅の局所候補はdeterministic PASS |
| RoadKit complete component library | NOT RUN | contractは定義、components未生成 |
| Multiplayer road capacity | NOT RUN | 幅から推定しない。固定worldで別途実測 |
| Resource Site selection | DONE | `quarry-undercroft`方向、shaft houseはSERVER_VALIDATED |
| Resource connector measurement | PARTIAL | door→外周をblock-derived測定したが完成world未検証 |
| Base exit interface | PARTIAL | assembly-r2に試作あり、人間却下candidateに属する |
| Intermediate landmark | PARTIAL | assembly-r2に試作あり、人間却下candidateに属する |
| Waiting/regrouping pocket | PARTIAL | assembly-r2に11×11試作あり、人間却下candidateに属する |
| assembly-r1 | REJECTED | 建築selectionが主路面9 cellsを破壊 |
| assembly-r2 deterministic review | PARTIAL | machine receiptはPASSだったが可視欠陥を見逃した |
| assembly-r2 human review | REJECTED | 路面穴、窪地へ橋なし、CPU描画過重 |
| Visible-hole root cause | PARTIAL | cross-section continuity不足とdepression分類欠落を記録。段階別座標追跡は未完 |
| Four terrain-adaptation modes | PARTIAL | 設計済み。実装・区間分類・最終block検証は未完 |
| Final-block surface verifier | NOT RUN | 予定mask/supportではなく最終blockから再構築する必要あり |
| Lightweight section evidence | NOT RUN | 縦断面・横断面・違反座標report未作成 |
| Limited offline Minecraft world | NOT RUN | exportなし |
| FSV STATIC_LOAD / isolated paste | NOT RUN | 実施権限・前段PASS待ち |
| GPU fixed-camera review | NOT RUN | CPU large-scene経路は停止 |
| Outbound/return first-person walk | NOT RUN | 実worldなし |
| Four-player human movement review | NOT RUN | 固定geometry完成後に実施 |
| Bounded encounter | NOT RUN | movement acceptance待ち |
| Resource objective interaction | NOT RUN | gameplay未統合 |
| Minimal outbound-and-return loop | NOT RUN | World Slice A0未完成 |
| Route state variation | NOT RUN | 最小loop human acceptance待ち |
| Defense Gate / Boss expansion | NOT RUN | World Slice A0合格まで禁止 |
| `HUMAN_ACCEPTED` | NOT RUN | 自動付与禁止 |
| Production/template publication | NOT RUN | authorityなし |

#### 現在成立していること

- BuildSrcの正本性と候補棚卸し
- BuildSrcだけでは道路網が足りないという事実
- WorldPainterを地形・route inputに限定する境界
- 5幅・7幅を人数別道路にしないcontract
- Base→Resource Siteの局所road proof
- Resource Site候補とblock-derived connectorの試行
- failed candidateをappend-onlyで保持する運用
- LocalAIが採用authorityを持たないこと
- CPU large-scene renderingを標準経路から外す判断

#### まだ成立していないこと

- 穴0の完成道路
- 橋、切盛土、階段、地形追従の4mode実装
- 合成後実blockによるsurface validation
- Minecraftにexportされた限定world
- GPU camera evidence
- 往復徒歩
- 4人での操作感
- encounter
- resource取得
- 帰還判断
- 最小gameplay loop
- route variation
- full Slice AまたはNormal template

現状を「map生成成功」「道路完成」「Slice A完成」と表現してはならない。

### 25.14 Definition of Done

World Slice A0は次をすべて満たした時だけ完成する。

Identity/provenance:

- source/derived identityをSHA-bound
- BuildSrc原本不変
- adapted assetがparentとrecipeを宣言
- rejected evidenceを保持

Terrain/road:

- 全区間を4modeのいずれかへ分類
- final-block surface validation PASS
- road hole 0
- unsupported road/bridge 0
- exposed rectangular excavation 0
- connector mismatch 0
- 往復surface連結

Region:

- Base departureが読める
- landmarkがorientationへ寄与
- Resource Siteが地形・道路と自然に接続
- ground planeと入口を実測
- regrouping areaとobjectiveを持つ

Runtime/review:

- limited world export成功
- deterministic world check PASS
- GPU fixed-camera evidence
- 往復first-person walk PASS
- 4人human review
- bounded encounter PASS

Gameplay:

- Baseを出る
- Resource Siteへ到達
- resource objectiveを得る
- 帰還判断をする
- Baseへ戻る
- travel/encounter timeを記録
- humanが明示的にacceptまたはrevise

Authority:

- automatic `HUMAN_ACCEPTED`なし
- production deploymentなし
- template publicationなし
- separate authorityなしのcatalog promotionなし

### 25.15 次の作業

次の作業はmap拡張ではない。推奨度 **100%**。

1. rejected `assembly-r2`の正確な穴座標を特定
2. 各穴が最初に発生したpipeline段階を確定
3. 4つのterrain-adaptation modeを実装
4. Base→Resource Siteだけを新revision生成
5. final-block surfaceを検証
6. 軽量な縦断面・横断面・違反座標証拠を生成
7. bounded candidateだけをoffline Minecraft export
8. GPU fixed-cameraと往復human walk review

これがPASSした後だけbounded encounterを追加し、
最小往復gameplay loopへ進む。
