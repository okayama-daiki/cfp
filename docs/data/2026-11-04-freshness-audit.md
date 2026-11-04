# 2026年11月4日 会議情報の更新確認

59シリーズの参照先を自動照合し、今後の開催、推定値、新しい告知を公式ページで補足確認した。
既存11開催分を更新し、SIGAL第211回を追加した。更新後は59シリーズ・121開催分。
データは `data/conferences.json` に書き込み、公開用JSONとのハードリンクを維持した。

## 反映した情報

日付は、明記した場合を除き公式ページに記載された暦日。

| 対象         | 更新内容                                                                                                                         | 公式根拠                                                                                                                                     |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| SIROCCO-2027 | 要旨締切10月31日AoEを追加。本文締切を10月31日から11月7日AoEへ延長                                                                | [締切延長告知](https://cyprusconferences.org/sirocco2027/submissions-deadline-extended/)                                                     |
| SoCG-2027    | 論文登録11月25日AoE、本文12月2日AoE、通知2027年2月5日、最終原稿3月29日とCFPを追加                                                | [公式CFP](https://cgweek27.computational-geometry.org/contribute/)                                                                           |
| SIGAL-211    | 2027年1月26〜27日、宮崎県婦人会館。発表申込11月16日23:59 JST、原稿12月23日23:59 JST。上限8ページ                                 | [個別案内](https://www.ipsj.or.jp/kenkyukai/event/al211.html)、[研究会公式](http://www.ipsj-sigal.or.jp/)、[併催FPAI](https://sig-fpai.org/) |
| SIGAL-210    | 参加申込期限11月13日を追加                                                                                                       | [参加案内](https://www.ipsj.or.jp/kenkyukai/event/al210.html)                                                                                |
| ISSAC-2027   | 開催日2027年7月12〜15日を追加                                                                                                    | [公式シリーズページ](https://www.issac-conference.org/)                                                                                      |
| OPODIS-2026  | 最終原稿11月25日AoE、早期登録11月22日、通常登録12月4日を追加                                                                     | [CFP](https://opodis26.software.imdea.org/cfp.html)、[登録案内](https://opodis26.software.imdea.org/#registration)                           |
| NeurIPS-2026 | 最終原稿11月6日AoEを追加。Sydney本開催の会場をICC Sydneyまで具体化                                                               | [公式日程](https://neurips.cc/Conferences/2026/Dates)、[公式会場案内](https://neurips.cc/Conferences/2026/Children)                          |
| IJCAI-2027   | CFPと上限9ページ（本文7＋参考文献2）を追加。一次判定2月25日AoEと最終原稿5月7日AoEを追加し、採否通知4月21日もAoEに合わせてUTC変換 | [Main Track CFP](https://2027.ijcai.org/ijcai-2027-call-for-papers-main-track/)                                                              |
| ISMP-2027    | 採否通知2027年3月1日、通常料金の登録期限7月1日を追加                                                                             | [公式日程](https://ismp2027.mathopt.nl/)                                                                                                     |
| RAMP-2026    | 通常参加登録期限11月20日を追加。既存の早期期限10月31日も維持                                                                     | [参加案内](https://orsj.org/ramp/ramp2026/)                                                                                                  |
| SOFSEM-2027  | 会場をKarolos Papoulias Conference Center, University of Ioanninaまで具体化                                                      | [公式CFPの会場案内](https://sofsem2027.conf.uoi.gr/index.php?id=call-for-papers)                                                             |
| EURO-2027    | 採否通知を3月7日から3月16日、早期登録を3月28日から4月1日へ変更。後期登録4月22日と登録受付終了5月30日を追加                       | [公式日程](https://euro2027athens.com/important-days/)、[公式トップ](https://euro2027athens.com/)                                            |

## 日時の格納規約と公式記載の範囲

- 開催日は既存の暦日規約に合わせ、UTCの日付部分に格納した。
- AoEの日末は既存データに合わせて翌日 `11:59:59Z` に変換した。SIGAL-211の明示された23:59 JSTは同日 `14:59:00Z`。
- SoCGの通知・最終原稿、OPODISの参加登録、ISMPとEUROの通知、ISMPの通常登録は、公式に日付のみが記載されている。既存の多くの日付のみの項目と同様に同日 `00:00:00Z` を使った。これは格納上の代表値で、公式の正確な時刻・タイムゾーンを意味しない。
- EUROの登録期限も時刻・タイムゾーン未指定であり、既存のEURO登録期限と同様に同日 `23:59:59Z` を格納上の代表値とした。
- SIGAL-210とRAMPの時刻未指定の国内参加期限は、既存の国内登録期限と同様にJSTの日末として格納した。
- SIGAL-211の個別案内には開催年が「2026年」と記されている。研究会公式の年間予定と併催FPAIがともに2027年1月26〜27日を示すため、2027年を採用した。
- SoCGの登録は論文登録であり、過去回と同様に `abstract_submission_deadline` に対応させた。制限は500行であるため、ページ数は `null`。
- NeurIPSの12月2日12:00 AEDTは招待登録枠の割当と日程確定の期限であり、通常の参加登録期限には追加していない。Atlanta・Parisの会期もSydney本開催に混ぜていない。
- SIGALとRAMPの通常参加期限は会期中まで続く。現在の検証関数は会期開始後のマイルストーンを禁止していないため、以前の確認記録で未収録とした通常参加期限も今回は収録できた。

## 自動照合と未確定の項目

`automation:check-sources -- --all` は59シリーズに対し151回の取得を試行し、132回成功・19回失敗した。同一URLの重複取得を含み、取得成功だけで内容の最新性を判定したものではない。
取得失敗にはSIAM、INFORMS、IPCO、COMPの403、未公開の2027年個別ページ、接続失敗などが含まれる。SODA・SOSA・ACDA・INFORMS・IPCO・COMPは別途公式ページを閲覧して補足した。

`automation:update-conferences -- --dry-run` の候補は4件。STOC・ISAAC・DISCの3件は日付が変わらない根拠URLの置換であり、手動更新では変更しなかった。デプロイ時に取り込んだ10月25日のリモート自動更新では、この3件の根拠URLが公式トップに変更されていたため、そのリモート変更を維持した。SIROCCOの要旨締切追加は採用し、自動更新が扱わない確定済み本文締切の延長も公式告知に基づいて反映した。

- PODC-2027のCFPは詳細公開前の仮ページ。締切とページ数は未定のまま。
- ISSAC-2027は開催日のみ新たに確定でき、投稿関連4件は引き続き推定。
- FOCS-2027、AAAC-2027、ORSJ-spring-2027、CP-2027、WADS-2027、COCOON-2027、MFCS-2027の正式な投稿期限は確認できず、推定表示を維持した。
- ICALP-2027はTrack B第1ラウンドの締切を収録したまま。Track AとTrack B第2ラウンドの具体的日付は[公式CFP](https://icalp.uj.edu.pl/track-b/)・[EATCS案内](https://eatcs.org/index.php/future-icalps)で未定。
- EURO-2027の要旨締切は、[CFP](https://euro2027athens.com/call-for-abstracts/)の2月27日23:59 GMTと日程・投稿ページの2月28日の不一致が解消できず、既存のCFP値を維持した。
- LA-winter-2027は公式ページの講演募集がTBAのまま。LATINやIFORSなど取得できない参照先もあり、全項目の最新性を保証するものではない。終了済みの全開催の全項目は再調査していない。

## 検証

- JSON全件検証：121開催分が成功。重複ID・重複マイルストーン・シリーズ不整合なし。既存開催の削除なし、推定マイルストーン28件を維持。
- 公開用JSON：内容一致と同一inodeを確認。
- `vp check`：フォーマット・lint・型検査成功。
- `vp test`：8ファイル・55件成功。
- `vp run website#build`：成功。依存ライブラリの `use client` 指示子と500 kB超のバンドルに関する警告あり。
