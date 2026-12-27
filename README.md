# 《眼科啓蒙》（田直方，文政七年序，千葉大學附屬圖書館亥鼻分館，國書 300055625） / Ganka keimō — A Japanese Introduction to Ophthalmology (Preface, 1824)

《眼科啓蒙》是日本江戶時代的眼科入門書，千葉大學附屬圖書館亥鼻分館藏本卷首署田直方，序末題文政甲申年（1824）。目錄按眼瞼、角膜、水晶液、網膜等部位分篇，列有近視、晩盲與斜視等條目。原書漢文旁的假名和返點可供研究眼科術語、醫學教育與漢文訓讀。

一冊 64 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。疑讀另標，未經人工全文校訂。

Ganka keimō is an Edo-period introduction to ophthalmology held by the Inohana Branch of Chiba University Library. The text credits 田直方 and its preface is dated 1824. The contents arrange entries by parts of the eye, including the eyelids, cornea, lens and retina, and list conditions such as myopia, night blindness and strabismus. Kana glosses and reading marks document how readers approached medical terminology in literary Chinese.

All 64 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.0** · [本版下載](https://github.com/poplolioi11/chiba-300055625-ganka-keimo/releases/tag/v0.2.0) · [書誌](https://kokusho.nijl.ac.jp/biblio/300055625) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055625/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055625-ganka-keimo)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[分幅文字](reading.txt)　[無幅號文字 · One line per column](continuous.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

千葉大學附屬圖書館亥鼻分館藏 DIG-CBUL-11237。館目與 001 攝影卡作 93765，002 封面紙籤與 008 藍色號碼作 93756。兩處號碼見[幅註](frames.tsv)。文政七年（1824）是敘末所記年款，本冊製作年代未定。

全冊 64 幅。第 010 幅右七經跨幅比對後補列「貪」字存疑，校記 010R07-035 另保留首輪判斷。 A cross-check flagged a further uncertain reading in 010R07. Event 010R07-035 includes the first decision.

第 062 幅左三與左四間，初稿衍出五字，兩版均不列入正文。初錄保留在幅註。覆核版訂正表有一筆 column 為 null，以 between 定位。其餘以 column 對回實欄，id 保留原校記號。

Frame 062 has seven written columns on the left. Five extra characters in the first pass have no image counterpart. They are recorded in the initial page note and as an unanchored deletion in the review log. Use column or between for alignment and id for event identity.

封面題名與 064 封底題記記在幅註。003 左面起敘，004 右面末有年款與署名。004L01 起目錄，至 008R01 結束。008L01 起為書題、題署與正文，063R01 為卷終題。先右面 R，再左面 L，兩面均自右向左，欄內自上而下。目錄同一格上下兩項合為一欄。共 1126 實欄，閱讀本一欄一行，不補現代標點。PDF 頁首連至原圖，長幅分頁。

[逐欄本](columns.txt)、JSON、逐欄 TSV 和 TEI 保存原字、句讀、訓點與夾注。〔 〕標小字與訓點，雙行作〔右｜左〕。〖 〗為暫讀，□ 為未辨。閱讀本略去部分旁訓及返點，校讀請核對逐欄本。 只有版面另記朱筆訓點的欄位才處理，限漢字後單層〔 〕內特定短假名或返點。保留正文假名、漢字小注、數字、雙行、巢狀註、疑讀與未辨字。形近的註記仍可能誤分。[閱讀本省略對照](reading-omissions.tsv) 共 165 筆，按欄列原文起點 start、終點 end、閱讀本回插位置 reading_offset、省去的原文及類別。偏移以欄首為零，計 Unicode 碼位，含括號，終點不含。逆序回插可復原逐欄文字。

[欄位對照](column-regions.tsv) 以幅號、面別及 observed_index 對應[版面索引](regions.tsv) 中的實欄，版面共 1787 個區塊。欄框可能重疊。眉批、版心、印記、破損及透字另記，不重複計欄。

序は 003 左から 004 右まで、目録は 004 左から 008 右までです。本文は 008 左から始まり、063 右に尾題があります。文政七年は序の年です。翻刻は訓点と割注を残しました。閲覧版では一部の仮名と返り点を省き、その位置と文字を別表に収めました。

The preface runs from 003L to 004R and is dated 1824. The contents span 004L through 008R. The main text begins on 008L and the end title appears on 063R. Read the right side first, each side from right to left and each column from top to bottom. The diplomatic text preserves kana, punctuation, paired notes and reading marks. Reading files omit selected bracketed kana and return marks only in columns with red reading marks. The omissions table records the source span, reading insertion point and exact text. Offsets count Unicode code points from zero within each column and exclude the end. Apply insertions in reverse order to restore the source column. The PDF links each page to its source image.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 487 段欄內成對的〔 〕，包括小標題、夾注及小字。夾注及旁訓保留原錄。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。
- This index covers paired brackets within a column, including short headings and annotations. Interlinear notes and glosses retain their original readings. The offsets include the brackets and count Unicode code points from zero with an exclusive end. Nested notes have greater depth. Column positions do not specify individual glyph coordinates.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標欄內成對的〔 〕、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 157 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 155 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。對讀[初錄版](https://github.com/poplolioi11/chiba-300055625-ganka-keimo/tree/v0.1.0)。 The review log records editorial decisions, including unchanged and unresolved readings.
- JSON and TSV retain the marked columns. TEI XML was parsed and checked against them without a formal TEI schema validation. The uncertainty index counts marked spans from offset zero within each column. Frame notes may overlap with those spans. Neither count measures errors.

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。分面、逐欄轉錄。目錄分項照錄，區分大字、夾註及可辨的旁訓，墨跡、朱筆、印記、蟲損與背透情況見幅註。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. The transcription follows each opening, side and column. It distinguishes entries in the contents, main text, interlinear notes and legible reading marks. Frame notes describe red and black marks, seals, insect damage and show-through.</p>

## Notes

<p>千葉大學附屬圖書館亥鼻分館，DIG-CBUL-11237，館目及攝影卡函號 93765。封面紙籤與第 008 幅藍色號碼均作 93756，兩種號碼分別保留，定位請用國書識別碼 300055625。第 004 幅所記文政甲申年為序年，未據此推定本冊製作年。目錄自第 004 幅左面至第 008 幅右面，第 008 幅左面另有題署、校者與總論，卷末題見第 063 幅。</p><p>Chiba University Library, Inohana Branch, DIG-CBUL-11237, shelf number 93765 in the catalogue and filming card. The cover label and the blue number in frame 008 read 93756. Both forms are recorded. Use NIJL identifier 300055625 to locate this copy. The year 1824 dates the preface in frame 004. The date of this copy has not been established. The contents extend from the left side of frame 004 to the right side of 008. The title, credits and opening discussion follow on the left of 008. The end title appears in 063.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《眼科啓蒙》（田直方，文政七年序，千葉大學附屬圖書館亥鼻分館，國書 300055625） / Ganka keimō — A Japanese Introduction to Ophthalmology (Preface, 1824)*. v0.2.0. GitHub. https://github.com/poplolioi11/chiba-300055625-ganka-keimo/releases/tag/v0.2.0

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055625-ganka-keimo/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
