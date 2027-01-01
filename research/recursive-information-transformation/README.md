# 情報の再帰的変質 v0.2

情報の内容・根拠・確実性・意図と、主体間の再帰的な変換

**Recursive Transformation of Information: A Version-Aware Model of Content, Evidence, Certainty and Intent**

モノノミ研究所｜2027年1月2日｜v0.2

研究主体・研究方針：研究所代表（川村佳弘）
調査・分析・検証・資料作成支援：ドンちゃん（AI研究員）

暫定研究記録（探索的事例研究・文献照合／一般化・因果実証未実施、公開前レビュー修正版）

## 概要（研究要旨）

情報の伝達は、内容の劣化に限らない。根拠や限定条件が脱落して推論が事実として扱われ得る一方、内容や留保が保全され、検証によって根拠の支持状態が更新される場合もある。重要なのは、加工された出力が次の主体の入力となり、採用された場合に後続の判断の前提となり得る構造である。

政治・報道・科学技術・実務・日常の公開資料から目的抽出した10事例49記録（中間資料の欠測3記録を含む）を比較した。会計総額を別用途の財源とする主張、生成AIの架空判例が裁判書面の根拠に使われた過程、独立測定と版の訂正、制度情報の保全と利用条件の追加を観測した。

内容・命題属性・根拠・表明確実性と、根拠による支持、主体の意図・受け手の認識を分離し、伝達・検証・再利用を版付きの経路として記述する。訂正の到達や受け手の認識はほとんど未観測である。不確実性の吸収や継時再生等の先行研究と接続する探索的研究であり、発生頻度・因果効果・学術的新規性は未確定である。

**キーワード：** 情報の再帰的変質、不確実性の吸収、命題属性、根拠、情報の来歴、検証、訂正

## 1. 研究の出発点と研究目的

事実Aと事実Bから推論Cが生まれ、その生成根拠や推論という属性が失われた状態でCが伝達されると、次の主体はCを所与として別の推論Dを形成し得る。この連鎖が研究の着想であった。

ただし、伝達による情報の変化をすべて劣化とすることはできない。内容が維持される場合もあれば、根拠が増える場合、説明の対象を変えて使いやすくする場合、原情報の誤りを訂正する場合もある。情報を加工すること自体に、正誤や善悪が内在するわけではない。

本稿では、現実の事象、情報を受容・加工・発信する主体、主体が持つ既存の認識、情報の内容と根拠、主体の意図、伝達の関係、時間を構成因子に分解する。そのうえで、各因子の関係が次の加工・判断にどう引き継がれ、時間の経過とともにどう変化するかを観測する。

中心的な問いは、何が伝達されたかだけでなく、**それは何に支えられ、どの程度確かな情報として表現され、次に何の前提として使われたか**である。発信者の人物評価や政治的立場、AIの特別視を目的としない。

## 2. 研究方法と対象

研究準備段階で15の先行研究を照合し、2027年1月2日JSTに予備検証を実施した。政治・報道・科学技術・実務・日常の公開記録から、起点・派生・訂正・保全の異なる経路を追跡可能な10事例を目的抽出した。変質だけでなく、保全・適用別の追加・独立検証・訂正の事例も採用した。今回の正式稿は、予備検証の資料と判定の再整理であり、新規ケースの追加は行わず、公開前の自己レビューで原資料を再照合し、一部の比較条件・表現・関係を訂正した。

- 10ケース、49版／資料記録。うち3記録はM01の未取得中間資料（大学広報・報道2件）である。46記録の関連箇所は閲覧済みだが、抄録・部分閲覧・当事者の回顧・同じURLの別箇所を含む。

- 49は独立した情報変換、命題数、媒体数、事象数ではない。全49の版IDは一意で親IDの参照先は登録されていることを予備検証で確認した。

- 経路には明示引用／版更新・同じ配信系列・同じ情報への帰属・別資料による証言・独立観測を区別して付与する。A＝関係の確認、B＝関係推定（直接依存未確認）、C＝他資料による報告のみ。Aでも実際に当該URLを閲覧したことまで証明できない場合がある。

- 原資料へのアクセスが不十分な命題・経路は欠測または判定不能として保持する。情報の正確性は資料の種類、根拠、時点を考慮して判断する。発信主体の属性だけでは判定しない。

- 公表日は記録したが、受領時刻、原情報の生成時刻、検証の実作業時間、受信者の信念、訂正到達は大半で未観測である。

観測単位は現段階では版／資料であり、同一行に複数命題が含まれる。今後は版IDを維持したまま命題IDと伝達辺IDを追加し、根拠を命題ごとに検証する。第三者の独立符号化は未実施である。

## 3. 構成因子の定義

情報の「変質」を、情報そのものやその位置づけが伝達・加工・検証を通して変わることと定義する。変化の方向は評価と分け、内容が変わらない保全も比較対象に含める。原資料は現実そのものではなく、観測や記録の一つであり、訂正可能である。

| 因子 | 定義と観測対象 |
|---|---|
| 現実 R | 事象・制度・測定対象。時点を付し、記録との対応を確認する。 |
| 主体 O | 人・組織・メディア・AI・システム。受容、加工、発信、検証という役割は工程ごとに変わる。 |
| 認識 K | 知識・経験・先入観・価値基準・物語・AIの入力文脈。明示情報以外は推測で補わない。 |
| 情報 I | 内容、命題の種類、根拠、限定条件、来歴、表明確実性を記録する時点付きの版。根拠の支持状態は評価者・時点・根拠集合を別に記録する。 |
| 意図 J | 正確に伝える、説明を簡略化する、説得する、欺く等の目的。本人の説明、独立証拠、公的認定、不明を区別。 |
| 関係 G | 誰から誰へ何が渡ったか、何を参照・引用・使用したか。分岐・合流・再掲・独立検証を区別。 |
| 時間 T | 事象、公開、取得、加工、検証、訂正、受領、再利用の時点。公開時刻と実際の作業時間は異なる。 |

### 3.1 情報を独立した属性へ分解する

同じ文章が残ることは、同じ情報が維持されることと必ずしも一致しない。対象・条件・来歴が失われれば、同じ語や数字でも意味の範囲が変わる。また、情報の事実性と発信者の意図を混同しないため、以下の諸属性を別々に保持する。

| 属性 | 記録の例・判定基準 |
|---|---|
| 内容 P | 誰が、何を、いつ、どの対象・単位・分母で主張したか。 |
| 命題の種類 E | 観測・測定、他者の発言、推論・解釈、仮説・予測、価値判断・要望、不明。 |
| 根拠 B | 原資料、観測データ、引用、推論経路。根拠の存在、実在性、当該命題を支持する関係は別。 |
| 限定条件 L | 適用対象、範囲、比較基準、仮定、誤差、留保。 |
| 来歴 S | 発信者、資料ID、版、日時、直接引用・二次参照・同一配信元等。 |
| 表明確実性 Q | 可能性、条件付き、無条件断定など、表現から確認できる範囲。 |
| 根拠の支持状態 V | 支持・部分支持・不足・矛盾・未判定。評価者・根拠集合・判定時点を付す。伝達された属性と外部評価を区別する。 |
| 受け手の認識 U | 信じた／保留した／疑った等。明示発言・実験応答等がなければ不明。 |
| 主体の意図 J | 意図は情報の属性と独立して主体・行為ごとに記録。明示目的、独立証拠、本人供述、司法認定、不明。 |

「XがCと述べた」という命題が真でも、Cの内容自体が真とは限らない。発言の事実、発言内容の根拠、発言者がどの程度確信しているかをそれぞれ判定する。出典が明記されていても、実在性や支持関係は保証されない。逆に原資料が引用されていなくても、命題が直ちに偽となるわけではない。

**意図的虚偽と非意図的な変質**は、事実への適合性とは別軸である。意図的な編集・要約・翻訳は意図的虚偽と同義ではない。意図的に欺くという判断には、内容が虚偽であることに加えて、虚偽を知っていたことや欺く意図等の観測可能な証拠が必要となる。証拠不足の場合は「意図不明」とし、善意・悪意のどちらにも割り当てない。AIの出力についても、人間の指示・設計目的・出力という観測可能なものを記録し、AIの人格的な内的意図は仮定しない。

## 4. 情報の再帰的変質の構造モデル

受け取った情報の版 Iᵢ は、主体の既存認識 Kᵢ、明示された目的 Jᵢ、利用可能な追加根拠 Aᵢ、時間・資源の条件 Tᵢ のもとで加工され得る。評価者による根拠支持状態 V は別に記録する。概念的には次のように記す。これは関数形、効果量、因果関係を推定した数理モデルではなく、観測項目を明確にする操作記法である。

Iᵢ₊₁ = Fᵢ(Iᵢ, Kᵢ, Jᵢ, Aᵢ, Tᵢ)　（派生版が生成された場合）

複数入力の合流や分岐、派生版が生成されない場合、独立した再観測を含む。出力の一部が次の入力として利用されることを、ここで再帰性と呼ぶ。受容・引用・再利用・当該命題を前提にした後続推論は別の関係として記録し、保留や拒否を前提の採用と混同しない。同じ主張が何度も転載されても、独立した根拠がその回数だけ増えたとは扱わない。

### 図1. 情報の再帰的変質と検証の統合モデル（概念図）

![図1 情報の再帰的変質と検証の統合モデル](figures/figure-1.png)

**図1の読み方：** 灰系は記録・派生版、淡い茶系は主体による加工、緑系は検証・更新の分岐。矢印は実測の情報量ではなく概念上の関係。出典には根拠と来歴を含み、確実性は表明されたものを指す。派生版は真正な追加も架空の追加も含む。検証では確認・訂正・判断保留があり、更新が必要な場合に訂正・更新版が生じる。更新版の流通・到達・受容・採用は別々に観測し、破線は到達が確認できない場合を示す。出典：本研究の構造モデル（10事例をもとに整理した概念図）。

### 4.1 変換の種類と結果の評価を分離する

各辺でどの属性がどう変わったかを記録する。変化は一つに限定されず、同じ記事で内容の保全と条件の脱落が併存し得る。また、保全された情報がもともと誤っていた場合には、忠実な伝達でも正しい情報とは限らない。

| 属性変換の分類 | 内容 | 結果の評価例 |
|---|---|---|
| 脱落 | 根拠・文脈・条件・属性の一部が省かれる | 必要な条件なら弱化、冗長な情報の省略なら保全と両立 |
| 付加 | 数値・解釈・出典・条件・適用情報が増える | 独立根拠なら改善の可能性、架空根拠なら弱化 |
| 変形 | 対象、数量、指標、意味、表明確実性等が変わる | 妥当な翻訳・説明、または誤解・不支持 |
| 保全 | 比較対象の命題・重要な条件・根拠が維持される | 元の命題の妥当性とは別に、表現の忠実性を評価 |

変換操作と結果の評価は別の変数である。各記録で「何が変わったか」と、その変更による①意味・限定条件の保持、②根拠の支持状態の改善・弱化・維持・判定不能、③利用目的への適合を独立に評価する。原資料・版・経路が不足する場合は変換自体も判定不能とする。復元は以前の表現・情報に近づく場合、改善は根拠支持等の評価が向上する場合であり、同じことではない。一つの総合点に集約しない。

例：料金改定の公式通知を自治体が地域手続きへ適用することは、追加・変形でありながら根拠と整合し、利用者への具体的な案内となる。原来の文面への忠実さだけを点数にすると、こうした有用な変化を誤って負と評価する。

### 4.2 推論の前提化

前提が明示されずに伝わることと、その主張を次の判断の前提として利用することを区別する。以下は構造を示す架空例であり、実測値ではない。

- A：利用者が増えた。B：待ち時間が延びた。

- C：利用者増が待ち時間延長の原因かもしれない（相関からの暫定推論）。

- C′：利用者増が待ち時間延長の原因である（限定条件が脱落し、表明確実性が上がる）。

- D：利用者を制限すれば問題が解決する（C′を前提とした新たな政策推論）。

一方で、元の限定条件を維持する、独立した人員配置記録から他の原因を検討する、Cを保留するという経路もあり得る。C′の断定表現だけでは受け手が信じたことを証明しない。Dの明示的な前提としてC′が利用された場合、その再利用を別に記録できる。

## 5. 10事例の観測結果

以下は予備検証で確認した内容を、変換・評価の両軸に再整理したものである。各行のIDは観測台帳に対応する。事例内に相反する変換があり得るため、判定は排他的でない。件数・割合による一般化は行わない。

| 事例・台帳ID | 観測された変換と検証状況 | 原資料・根拠箇所 |
|---|---|---|
| P01 EU拠出（6記録） | 2014年会計総額191億ポンド、還付後147億、公的部門受取控除後99億を区別。週3.5億ポンド以上を他用途に回せるという陣営の説明への異議と会計区分の再提示。総額値自体と支出可能額は別。 | [議会証言 Q1389–1393](https://committees.parliament.uk/oralevidence/5589/html/)・[陣営書簡 p.1](https://uksa.statisticsauthority.gov.uk/wp-content/uploads/sites/2/2016/05/Letter-from-Dominic-Cummings-to-Sir-Andrew-Dilnot-210416.pdf)・[UKSA返書 pp.1–2](https://uksa.statisticsauthority.gov.uk/wp-content/uploads/sites/2/2016/05/Letter-from-Sir-Andrew-Dilnot-to-Mr-Cummings-10-May-2016-.pdf) |
| P02 離脱と雇用（3記録） | 財務省の条件付き失業増約50万と政府広報の最低50万雇用喪失という表現差。財務省報告内部にも雇用喪失の語があり、指標が実際に変わったかは未確認。予測・シナリオ属性は残存。 | [財務省報告 pp.8–9・§2.53–54](https://assets.publishing.service.gov.uk/media/5a80772140f0b62305b8b510/hm_treasury_analysis_the_immediate_economic_impact_of_leaving_the_eu_web.pdf)・[政府広報 見出し・shock scenario](https://www.gov.uk/government/news/britain-to-enter-recession-with-500000-uk-jobs-lost-if-it-left-eu-new-treasury-analysis-shows) |
| M01 GABAと暴動（5記録） | 健康男性の特性尺度との相関を暴動の原因へ外挿したと原著者が異議を唱えた。中間の広報・報道3記録の実物未取得。直接変換の判定は保留。 | [Boyら 原著抄録](https://pubmed.ncbi.nlm.nih.gov/21757187/)・[原著者寄稿 本文・参照記事](https://www.theguardian.com/science/blog/2011/aug/22/riot-control-newspapers-distorting-science) |
| M02 コーヒーと健康（4記録） | 報道に相関・因果未確定の留保が残る。一方、コーヒー摂取の有無を比較した肝硬変の推定相対リスク0.61（95% CI 0.45–0.84）から0.89（0.73–1.08）へ原典訂正。旧記事への訂正到達は不明。 | [BMJレビュー Abstract・Results](https://www.bmj.com/content/359/bmj.j5024)・[Reuters/VOA 本文](https://www.voanews.com/a/three-coffees-a-day-linked-to-more-health-than-harm-study-says/4131540.html)・[BMJ訂正 Fig.3・abstract（Europe PMC原文）](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC5765813/fullTextXML) |
| S01 OPERA（6記録） | v1は光速予測より60.7ns早い異常を報告し、追試の必要を明示。独立測定・CERN更新・v4（6.5ns、誤差付き）により支持状態が更新。初期測定記録の保全と訂正。 | [v1 抄録・履歴](https://arxiv.org/abs/1109.4897v1)・[CERN 原発表・2012/6/8更新](https://home.cern/opera-experiment-reports-anomaly-in-flight-time-of-neutrinos-from-cern-to-gran-sasso/)・[ICARUS 抄録・履歴](https://arxiv.org/abs/1203.3433)・[v4 抄録](https://arxiv.org/abs/1109.4897v4) |
| S02 アスパルテーム（4記録） | ハザード評価と摂取リスク評価の区別は保全。例示の体重が70kgから60〜70kgへ、他の摂取源なしの限定は記事の例示で明示されず。両資料の直接依存は未確認であり、全体を誤報としない。 | [共同評価 p.1](https://cdn.who.int/media/docs/default-source/nutrition-and-food-safety/jecfa-summary-of-findings-aspartame.pdf)・[WHO共同発表 例示](https://www.who.int/news/item/14-07-2023-aspartame-hazard-and-risk-assessment-results-released)・[Reuters掲載文 例示段落](https://www.investing.com/news/general/who-cancer-arm-deems-aspartame-possible-carcinogen-consumption-limits-unchanged-3125620) |
| S03 CrowdStrike（5記録） | 約850万Windows機器、全Windows機器の1%未満という企業推計を報道の引用段落が保全。見出しとリードには所有機器とも読める表現差。復旧側のセンサー99%と機器被害推計は別指標。 | [Microsoft 7/20数値段落](https://blogs.microsoft.com/blog/2024/07/20/helping-our-customers-through-the-crowdstrike-outage/)・[Reuters掲載文 見出し・本文](https://www.investing.com/news/stock-market-news/microsoft-says-about-85-million-of-its-devices-affected-by-crowdstrikerelated-outage-3527960)・[CRS p.2脚注17](https://www.everycrsreport.com/reports/R48135.html)・[原因報告 p.1](https://www.crowdstrike.com/wp-content/uploads/2024/08/Executive-Summary_Root-Cause-Analysis_Channel-File-291.pdf) |
| X01 架空判例（7記録） | 生成AIの実在しない判例を裁判書面に援用、個別事件の結論の前提にした。異議後の再提出、独立照合及び裁判所認定。架空根拠の付加と再前提化。 | [AIログ ECF46-1 pp.13–14](https://storage.courtlistener.com/recap/gov.uscourts.nysd.575368/gov.uscourts.nysd.575368.46.1.pdf)・[書面 ECF21 pp.6–8](https://storage.courtlistener.com/recap/gov.uscourts.nysd.575368/gov.uscourts.nysd.575368.21.0.pdf)・[ECF54 Findings §5–21,36–47](https://docs.justia.com/cases/federal/district-courts/new-york/nysdce/1:2022cv01461/575368/54) |
| D01 新紙幣（4記録） | 旧券の通用継続を金融機関・報道・地域案内が保全。自社の取扱日・注意・翻訳情報を追加。詐欺警告は観測したが個別詐欺の事実は観測していない。 | [日銀 本文2段落](https://www.boj.or.jp/note_tfjgs/note/related/note231212a.htm)・[十六銀行 p.1](https://www.juroku.co.jp/news/files/20240702_1.pdf)・[広島地域向け資料 p.8](https://h-ircd.jp/wp/wp-content/uploads/2024/08/%E5%85%A8%E4%BD%93_%E8%8B%B1%E8%AA%9E_HN_24.08.pdf#page=8) |
| D02 郵便料金（5記録） | 全国共通2024/10/1改定を保全し、差額切手や自治体別の発送手続きへ適用。全国共通の料金改定日と自治体の受付条件の違いを誤りとしない。 | [日本郵便 §2–4](https://www.post.japanpost.jp/notification/pressrelease/2024/00_honsha/0613_01_01.pdf)・[切手解説 差額](https://www.post.japanpost.jp/enjoy/culture/stamp/times/2024_09/)・[潮来市 本文・記](https://www.city.itako.lg.jp/ku-te/ku-te-info/page007794.html)・[川越市 本文・注記](https://www.city.kawagoe.saitama.jp/kurashi/koseki/1001887/1014433.html) |

### 5.1 同じ数値でも意味が変わる

P01では、会計上の総額と純額を異なるものとして扱わずに財源へ読み替えると、表面的な数字が維持されていても推論の支持関係が変わる。2016年4月21日の陣営書簡、5月10日の統計局長返書、5月27日の声明が定義の論点をたどる証拠となる。陣営の説明は週3.5億ポンド以上を他用途に回せるとの主張であり、全額の支出可能性を資料が証明したわけではない。後の統計表示変更も純額を変えず、定義を明瞭にする方向の変更として区別する（P01-01〜06）。[UKSA 2018年議会回答 p.1](https://qna.files.parliament.uk/qna-attachments/825275/original/HL4808.pdf)

P02では、モデルの失業の予測と政府広報の雇用喪失表現に違いがみられた。一方、財務省報告そのものも§2.56やBox 2.Aで雇用喪失という語を用い、広報本文に予測とシナリオの条件が残る。表現差が指標の変更や受け手の誤認を引き起こしたかは確認していない。同じ国民投票の双方の資料に同じ評価基準を適用した。見出し・本文・引用・予測属性は別々に記録する。

### 5.2 根拠が失われるだけでなく、存在しない根拠が加わる

X01（Mata v. Avianca）の判例援用では、提出されたAI出力記録と2023年3月1日の書面を比較し、同一の架空判例が訴訟期間に関する法的主張の前提として使われたことを確認した（X01-01・02）。3月15日に異議が出され、4月11日・12日に裁判所が判例提出を命じ、4月25日に判例風資料が提出された（ECF54 Findings §13–14,18）。翌4月26日、相手方書簡が独立の検索・照合による不一致を報告した。5月25日の申告、6月22日の裁判所判断に至る（X01-03〜07）。

この例では引用らしい形式が追加されても、根拠の実在性・支持関係は増えていない。同じ生成元への再照会は独立の照合ではなく、確認らしい表現が追加されても支持状態を更新できるとは限らない。ただし実際の生成時刻と再照会時点は不明であり、当事者の供述、裁判所の認定、研究所の情報変換判定を混同しない。裁判所の主観的悪意に関する認定を、AI自身の意図や一般的な法的評価に転用しない。

資料：[AIログ ECF46-1 pp.13–14](https://storage.courtlistener.com/recap/gov.uscourts.nysd.575368/gov.uscourts.nysd.575368.46.1.pdf)／[提出書面 ECF21 pp.6–8](https://storage.courtlistener.com/recap/gov.uscourts.nysd.575368/gov.uscourts.nysd.575368.21.0.pdf)／[再提出 ECF29-1 pp.1,3](https://storage.courtlistener.com/recap/gov.uscourts.nysd.575368/gov.uscourts.nysd.575368.29.1.pdf)／[異議 ECF30 pp.1–2](https://storage.courtlistener.com/recap/gov.uscourts.nysd.575368/gov.uscourts.nysd.575368.30.0.pdf)／[裁判所決定 ECF54 Findings §5–21,36–47](https://docs.justia.com/cases/federal/district-courts/new-york/nysdce/1:2022cv01461/575368/54)

### 図2. 架空根拠の再前提化と検証（X01）

![図2 架空根拠の再前提化と検証（X01）](figures/figure-2.png)

**図2の出典：** X01-01〜07、上記裁判資料。4月11・12日の提出命令はECF54 Findings §13–14,18で確認した中間工程であり、独立観測行は追加していない。赤系は不支持の根拠の生成・使用・提出、灰系は命令・本人申告、緑系は異議・独立検索の報告・裁判所の認定。実線は対応する引用・根拠使用及び命令への提出、破線は記録上の時系列を示し、直接的な因果や情報の取得経路を意味しない。AI生成時刻は未確認。

### 5.3 保全される情報と改善される情報

S01では異常が観測されたとの報告と、独立測定が必要であるという留保がCERNの発表と報道に残り、後続の独立測定、機器要因の説明、版改訂が記録された。測定記録の存在を否定するのではなく、測定から導ける物理的結論への支持を更新した。[CERN発表原文・更新](https://home.cern/opera-experiment-reports-anomaly-in-flight-time-of-neutrinos-from-cern-to-gran-sasso/)／[OPERA v1](https://arxiv.org/abs/1109.4897v1)／[OPERA v4](https://arxiv.org/abs/1109.4897v4)（S01-01〜06）。

M02では相関に関する表現を保った報道でも、元の数値が後から訂正された。訂正そのものが存在すること、旧版が保存されること、報道が更新されること、読者が新しい情報を読むことは別々である（M02-01〜04）。[BMJ訂正（Europe PMC原文）](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC5765813/fullTextXML)（Fig.3・abstract）。

D01・D02では、公式情報の意味を保ったうえで銀行や自治体が自らの利用条件を追加している。新紙幣の発行日と銀行の取扱開始日、郵便料金改定日と9月1日以降の到着分への対応依頼開始日は対象が異なるため矛盾とは限らない。こうした追加は個別の利用場面への適合を高め得る。実際の利用者の理解や作業負担の改善は未測定であり、案内の具体化という資料上の変化と、利用効果の実証とは区別する。

## 6. 時間と検証

伝達の速度が検証の速度を上回るとき、検証を経ていない命題が後続の推論へ利用される機会は増え得る。しかし、今回得られた時間は公表・訂正の暦日差であり、実際の作業時間や情報が流通した件数ではない。時間だけから検証の不足や主体の能力・意図を説明できない。

観測例：X01では3月1日の書面提出から3月15日の異議まで14日、4月25日再提出まで55日、6月22日の判断まで113日。M02は2017年11月22日の論文公開から2018年1月12日の訂正まで51暦日。S01は2011年9月23日のCERN公表から2012年6月8日の集約まで259暦日。いずれも原資料の公表日・判断日を比較したものであり、検証工数ではない。

モデルでは、検証開始・完了、訂正版の公開、元の受信者への到達、再採用、後続の推論への反映を分ける。検証が完了しても、その結果を知らない主体が旧版を再利用し続ける可能性がある。これを本研究の今後の観測課題とする。

## 7. 研究仮説の再評価

当初の六仮説のIDを維持し、予備検証で得られた保全・改善・根拠付加・欠測事例も用いて修正した。今回の観測によって検証すべき条件や観測指標を具体化したが、因果効果・発生頻度を評価する比較実験ではない。

| 仮説 | 観測からの評価と次の検証 |
|---|---|
| H1 変換 | 根拠・条件の脱落だけでなく追加・保全・改善を観測（P01、S02、D01、D02）。方向を先験的に仮定せず、同一入力・同段数で属性ごとの保持・付加・変形を比較する。条件間の差なしや逆方向も記録。 |
| H2 再前提化 | X01では架空根拠が後続主張で明示的に使用された。P01/P02も異なる形の前提化。原資料アクセスあり／なしで前提化率を比較し、同等・逆なら効果仮説を修正。受け手の内面は未検証。 |
| H3 主体・目的・形式 | 見出しと本文の差、文脈別の案内追加を観測したが、内面的な認識や目的の因果効果は未確定。同一入力で明示目的・形式を変えて比較し、差なしも記録する。 |
| H4 属性と根拠 | 発信主体の属性だけでは個別命題の正しさを確定しないという評価原則。属性表示が受容に及ぼす効果は独立した経験仮説とし、同一文・異なる発信元表示で検証する。 |
| H5 時間制約 | 異議後の再提出や後日の訂正等の時間差は確認。伝達量・到達・検証工数・時間不足による因果は未測定。時間圧力と原典アクセスを別操作し、時間差と再利用に関係がなければ該当条件の仮説を修正する。 |
| H6 保全・復元・改善 | 原典・独立測定・訂正と、利用条件を付加する資料を確認。支持が改善しない例、訂正未到達も別記録する。情報の支持状態、受け手の理解、訂正到達を独立比較し、改善しない例も収集する。 |

## 8. 先行研究との照合と本研究の位置づけ

情報の伝達に伴う構成的変化・情報の脱落・復元は既知の研究領域である。推論が証拠の代わりに流通して、組織内の意思決定で所与となる過程はMarch・Simon（1958、L5）の「不確実性の吸収」と特に直接的に重なる。したがって、推論の前提化を本研究独自の発見として扱わない。既存理論を否定せず、本研究の観測語彙と比較方法を明確にする。

| 先行研究で扱われている領域 | 本研究との関係・差異 |
|---|---|
| 継時再生・流言・記憶バイアス（L1–3） | 反復による省略・強調・同化・追加・再構成を既に扱う。今回の公開文書・根拠リンク・版履歴では同じ形式に限定せず観測する。 |
| 復元・知識生成（L4・L7） | 伝達が一方向に劣化するとは限らない。L4は復元と不確実性の吸収との関係にも言及する。近似的な記憶の復元、証言による知識生成、原資料・独立測定での改善を区別する。 |
| 不確実性の吸収（L5） | 証拠ではなく推論を伝え、その推論が後続判断の前提になる点が中心的に一致。組織調整の有用な側面も含む。本研究は版付きの命題、根拠の実在・支持、訂正・保全の辺を同時に記述する設計を試みる。 |
| 情報源モニタリング・カスケード（L6・L8） | 由来の帰属や先行者への追随を説明する。文章の出典欠落・複数転載・受け手の信念を同一視しない。 |
| Information Disorder（L9） | 主体・意図・メッセージ・解釈者・再循環を区別する枠組みが既にある。今回の意図分離、循環も重なる。 |
| 報道・伝播・SNS・訂正（L10–14） | 論文→広報→報道の外挿、内容とリスク判断の別推移、確実性と証拠の注釈、訂正表示の時間と効果を扱う。実際の伝達経路を追跡する設計にも先例がある。 |
| 人間とAIの混合継時再生（L15） | AIを含む反復要約も研究されている。L15は反復変換関数の合成（p.2719、式1）も扱うため、§4の反復記法を独自の理論式としない。今回は特定モデル・段数の優劣を推定せず、実在する根拠・版・後続判断を追跡する枠組みを提示する。 |

本研究の着眼点は、これらの既知の機構を異質な主体が混在する情報環境の下で接続し、①命題が同じでも属性が変わる、②実在しない根拠が付加される、③それが後続推論に利用される、④独立検証によって支持状態が更新され、訂正の再流通と利用は別の観測対象となる、という関係を一つの観測台帳で比較できるようにすることである。これが統合的な研究方法として有用かどうかは今後の検証課題であり、学術的新規性を確定したものではない。

## 9. モノノミ研究所の既存研究との関係

本稿は既存研究2本の改訂ではなく、異なる観測単位を持つ独立の通常研究である。

- [論理の飛躍はなぜ起こるのか v0.1](https://wakamin1972.github.io/research/logical-leaps/)：主体内の推論、金型の形成・反復、適用条件・自由度、推敲を扱う。本稿の主体内の加工に相当する。ただし、その出力が別の主体の前提として流通するときにどの属性が変わるかは、本稿の中心対象である。

- [情報加工の遅延 v0.1](https://wakamin1972.github.io/research/deferred-information-processing/)：原典を維持し、用途が明確になる利用時に加工を委ねる設計原則を扱う。本稿では原典の再参照、加工の位置・時点、追加された根拠、訂正の到達を観測することでその仮説と接続する。後加工が必ず正確であるとは仮定しない。

- 情報の再帰的変質：個々の主体の推論・加工を通じて生まれた命題・証拠・確実性が、主体間の経路でどう変わり、次の判断へ利用されるかを観測する。

三研究は個々の主体内の思考、情報加工をどこで実行するか、主体間で情報がどう変化するかという異なる視角を持つ。これらを相互参照することで、構成因子・関係性・時間的変化の共通方法論に接続する。

## 10. 観測の限界と反証可能性

目的抽出された公開資料10事例の探索であり、母集団、発生率、平均品質、国・業界・主体属性ごとの優劣を推定できない。49記録は独立した伝達数ではなく、3記録は未取得である。文書の一致・時系列が依存関係を必ず証明するとは限らず、訂正の到達・受信者の信念・主体の意図・生成時刻・検証工数は直接測定されていない場合が多い。

特に中間資料のないM01は、原著者の異議が記録されていることのみを観測とする。資料の誤りがある場合にも直ちに意図的虚偽と判定しない。選択偏り、記録の改訂、同一配信系列、部分閲覧、第三者独立符号化未実施の制約がある。今回の観測は既存研究で説明可能であり、独自理論としての優位性は未検証である。

今後の検証は以下の順序を想定する（今回未実施）。

1. 命題単位の符号化基準と情報属性を事前固定し、複数の判定者が独立に同一資料を評価する。未一致の属性と理由を保存し、分類を修正する。

2. 同一の原資料を用い、伝達段数・目的・主体の組み合わせ・原典参照の有無を制御する。脱落・付加・変形・保全の操作と、根拠による支持状態・用途適合の評価を別々に測る。段数・モデル・出力長の差を交絡させない。

3. 時間圧力、訂正提示の有無・時点を分け、生成／確認／到達／採用を別に測定する。独立検証と同一生成元への再照会を区別する。

4. 根拠保持が優れている系列、伝達で支持が改善する例、訂正が機能しない例、同一条件で差がない例も採用する。想定した方向と異なる結果はモデル修正の材料とする。

データの蓄積・観測台帳の版管理、再検証による補強・修正・反証・判断保留を維持し、既存の記録を上書きしない。

公開前の自己レビューでは、BMJ訂正の比較対象を台帳から正式稿へ誤って伝えていたこと等を原資料の再照合により確認し、原版を保持して訂正した。本稿自身にも観測対象とした種類の変換が生じた。これはレビュー時の文書比較による一例であり、原因・頻度・独立した検証能力の実証ではない。

## 11. 暫定結論

情報は、一度生成された状態のまま社会に流通するとは限らない。内容、限定条件、根拠、表明確実性のどれが維持され、どれが変わるかは、各主体と関係性によって異なり得る。観測対象とするのは個別の情報の正誤だけではなく、その出力が次の推論の材料となる関係である。

情報伝達の問題は、すべての加工を元に戻せば解消するというものでもない。根拠に沿った加工、独立検証、訂正、文脈に応じた追加によって、情報は保全され、あるいは支持状態や実用上の適合が改善され得る。重要なのは派生情報を排除することではなく、何が観測され、何が推論され、何が未確認であり、どの版から何が導かれたかを再び検証できる状態を維持することである。

本稿の到達点は、探索的な10事例49記録から、変換の種類・根拠・確実性・意図・再前提化・検証と訂正の経路を統合的に観測する枠組みを提示したことである。これを確定的な社会一般の法則とは扱わない。

## 参考文献・原資料

以下のL1〜L15は研究準備計画書の照合番号を引き継ぐ。閲覧日：2027年1月2日 JST。「本文確認」は該当箇所の確認であり全文精読ではない。「抄録」「書誌」までの資料はその範囲を超えた論証に用いない。

**[L1]** Bartlett, F. C. (1932). *Remembering: A Study in Experimental and Social Psychology*. Cambridge University Press. [原著スキャン](https://pure.mpg.de/pubman/item/item_2273030_5/component/file_2309291/Bartlett_1932_Remembering.pdf)（第VII章 pp.118–176、第VIII章冒頭・本文確認）。継時再生による変形の先例。

**[L2]** Allport, G. W., & Postman, L. (1947). *The Psychology of Rumor*. Henry Holt. [書誌](https://openlibrary.org/books/OL6512865M/The_psychology_of_rumor)（本文未確認）。同著者の1945年原著 “The Basic Psychology of Rumor,” *Transactions of the New York Academy of Sciences*, 8, 61–81, [DOI](https://doi.org/10.1111/j.2164-0947.1945.tb00216.x)／[再録](https://www.worldradiohistory.com/BOOKSHELF-ARH/Education/The-Process-and-Effects-of-Mass-Communication-Schramm-1960.pdf#page=159)（Schramm編1960 pp.141–155・本文確認）。詳細の省略・強調・同化と追加。1947年書籍そのものの記述と混同しない。

**[L3]** Xu, J., & Griffiths, T. L. (2010). A rational analysis of the effects of memory biases on serial reproduction. *Cognitive Psychology*, 60(2), 107–126. [著者公開本文](https://cocosci.princeton.edu/tom/papers/LabPublications/memorybias.pdf)（抄録・理論・§8.1–8.2）。記憶再構成のモデルと実験。

**[L4]** Kurke, L. B., Weick, K. E., & Ravlin, E. C. (1989). Can Information Loss Be Reversed: Evidence for Serial Reconstruction. *Communication Research*, 16(1), 3–24. [出版社抄録](https://journals.sagepub.com/doi/10.1177/009365089016001001)（本文未確認）。反復による復元。 抄録は不確実性の吸収との関係にも言及している。

**[L5]** March, J. G., & Simon, H. A. (1958). *Organizations*. Wiley. [原著第6章](https://web.mit.edu/curhan/www/docs/Articles/15341_Readings/Behavioral_Decision_Theory/March_%26_Simon_Cognitive_Limits_on_Rationality_Ch6_in_Organizations.pdf#page=15)（pp.155、165–166本文確認）。不確実性の吸収と後続判断。

**[L6]** Johnson, M. K., Hashtroudi, S., & Lindsay, D. S. (1993). Source monitoring. *Psychological Bulletin*, 114(1), 3–28. [原著](https://onlineacademiccommunity.uvic.ca/lindsaylab/wp-content/uploads/sites/4861/2020/07/JohnsonHashtroudiLindsay1993_0.pdf)（pp.3–4等）。記憶・認識の由来の帰属。

**[L7]** Lackey, J. (1999). Testimonial Knowledge and Transmission. *The Philosophical Quarterly*, 49(197), 471–490. [原著抄録](https://academic.oup.com/pq/article-abstract/49/197/471/1566303)（本文未確認）。証言による知識生成の哲学的議論。

**[L8]** Bikhchandani, S., Hirshleifer, D., & Welch, I. (1992). A Theory of Fads, Fashion, Custom, and Cultural Change as Informational Cascades. *Journal of Political Economy*, 100(5), 992–1026. [原著PDF](https://snap.stanford.edu/class/cs224w-2010/readings/bikhchandani92fads.pdf)（導入・p.992等本文）。先行者の行動への追随。

**[L9]** Wardle, C., & Derakhshan, H. (2017). *Information Disorder: Toward an interdisciplinary framework for research and policy making*. Council of Europe, DGI(2017)09. [原報告書](https://shorensteincenter.org/wp-content/uploads/2017/10/Information-Disorder-Toward-an-interdisciplinary-framework.pdf)（pp.5,20–25、Part 1）。虚偽・意図・主体・メッセージ・解釈者と流通。

**[L10]** Sumner, P., et al. (2014). The association between exaggeration in health related science news and academic press releases: retrospective observational study. *BMJ*, 349, g7015. [原著抄録](https://www.bmj.com/content/349/bmj.g7015.abstract)（本文未取得）。論文・広報・報道の外挿の関連。観察的関連で因果は未確定。

**[L11]** Moussaïd, M., Brighton, H., & Gaissmaier, W. (2015). The amplification of risk in experimental diffusion chains. *PNAS*, 112(18), 5631–5636. [著者プレプリント](https://arxiv.org/pdf/1504.05331)／[刊行DOI](https://doi.org/10.1073/pnas.1421883112)（抄録・実験設計確認）。内容とリスク認識を分離した伝播実験。

**[L12]** Zubiaga, A., et al. (2016). Analysing How People Orient to and Spread Rumours in Social Media by Looking at Conversational Threads. *PLOS ONE*, 11(3), e0150989. [原著](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0150989)（Results、図5–6）。支持・確実性・証拠、解決時間。解決投稿に到達できた範囲に限る。

**[L13]** Chuai, Y., et al. (2026). Community-based fact-checking reduces the spread of misleading posts on X (formerly Twitter). *Nature Communications*, 17, 4070. [原著PDF](https://www.nature.com/articles/s41467-026-72597-0.pdf)（p.3 Results）。注釈表示と再投稿量の差の差分析。理解や作業工数の測定とは異なる。

**[L14]** Brashier, N. M., Pennycook, G., Berinsky, A. J., & Rand, D. G. (2021). Timing matters when correcting fake news. *PNAS*, 118(5), e2020043118. [MIT原著登録・抄録](https://dspace.mit.edu/entities/publication/2bf5ceb1-e645-4b8e-a49d-60e2b26544d4)（本文未確認）。訂正の提示時点と後日の判断の比較。

**[L15]** Acharjee, S., Aich, U., Mandal, D., & Ali, A. (2025). Who Remembers What? Tracing Information Fidelity in Human-AI Chains. *IJCNLP-AACL 2025*, 2718–2726. [原著PDF](https://aclanthology.org/2025.ijcnlp-long.146.pdf)（§4–7本文）。人間・AI・混合要約の反復。単独系列と混合系列の段数が異なり、一般的な優劣は確定しない。 p.2719式(1)も反復変換関数を合成する記法である。

### 研究所内関連資料

- モノノミ研究所（2026-12-30）[論理の飛躍はなぜ起こるのか v0.1](https://wakamin1972.github.io/research/logical-leaps/)。

- モノノミ研究所（2026-12-30）[情報加工の遅延 v0.1](https://wakamin1972.github.io/research/deferred-information-processing/)。

原著・公表資料の直接URL、日付、根拠箇所は§5の各事例及び別添の観測台帳に記載。元の記録を必要最小限の要約で参照し、転載は行わない。

## Abstract

Information transmission does not necessarily result in deterioration. Evidence or qualifications may be lost, content and qualifications may be preserved, and evidential support may be updated through independent verification. Outputs may become premises of subsequent reasoning when adopted. This exploratory study compares ten purposively selected public cases represented by 49 document/version records, including three unavailable intermediate records. The cases include a fiscal claim based on a gross figure, a fabricated legal precedent used to support a court submission, independent scientific measurement and correction, and context-specific additions to official service notices. We propose a version-aware observational framework distinguishing propositional content, epistemic type, evidence, expressed certainty, independently assessed evidential support, actor intent, recipient belief, provenance and time. Omissions, additions, alterations and preservation are recorded separately from changes in evidential support or suitability for a stated purpose. The framework builds on established research on uncertainty absorption, serial reproduction, source monitoring, information disorder and iterative transformations. The observations establish neither prevalence, causal effects nor academic novelty. Actual reception, intent, verification effort and correction reach remain largely unobserved.

**Keywords:** recursive transformation of information; uncertainty absorption; evidential support; provenance; premise reuse; verification; correction

## 更新履歴

| 版 | 日付 | 変更内容 |
|---|---|---|
| v0.1 | 2027-01-02 | 研究準備計画書・予備検証10事例49記録に基づく初稿。変換と評価を分離し、根拠の実在・支持関係、独立検証、訂正到達、再前提化を統合。探索的研究の位置づけを明示。 |
| v0.2 | 2027-01-02 | 公開前の批判的自己レビューに基づき比較条件・表現・裁判手続き・構造図・操作と評価の区別・先行研究との重複・反証条件・研究要旨を修正。10事例49記録と原版を保持。 |
