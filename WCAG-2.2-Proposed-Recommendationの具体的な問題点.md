# WCAG 2.2 Proposed Recommendationの具体的な問題点

注: この資料は、W3C日本語組版タスクフォースに所属する数人のメンバーが作成した文書から抜粋したものであり、WCAG 2.2 Proposed Recommendationの具体的な問題点を指摘している。


以下では、現在のProposed Recommendationにある組版関連要求事項が、日本・中国・韓国・台湾のコンテンツにどのような問題をもたらすかを説明します。



### 1) 不必要な段落間スペース

段落の間でフォントの大きさの二倍の空白(Spacing following paragraphs to at least 2 times the font size)という設定がSuccess Criterion 1.4.12 Text Spacingで言及されています。この設定は日本語のコンテンツに不適切です。日本語組版では一般に行頭字下げによって段落を識別していますので、段落間に空行はありません。



現在のSuccess Criterion 1.4.12は、コンテンツ表示のとき、この設定をブラウザやEPUBリーダが行っても、壊れないコンテンツでなければならないと定めています。壊れるとはテキストの一部が表示されなくなること等を意味します。



日本語でWebページやEPUB書籍を作成するとき、字下げの方法で組んでいるにもかかわらず、段落間にスペースが空く可能性を考慮する必要が出てくることになります。その考慮をしない日本語のWebページやEPUB書籍は、アクセシビリティ的に何ら欠点がないのにもかかわらず、WCAG 2.2に適合しないことになります。特にEPUB固定レイアウト書籍で日本語の料理本や絵本などを表現しようとしたとき、限られた大きさのテキストボックスの中でこの考慮を行わなければならないことになり、影響が大きくなります。



### 2) 縦書き非対応

Success Criterion 1.4.8 Visual Presentationにある五つの要求事項のうち、以下の三つは縦書きに対応していません。

* Width is no more than 80 characters or glyphs (40 if CJK).
* Text is not justified (aligned to both the left and the right margins).
* Text can be resized without assistive technology up to 200 percent in a way that does not require the user to scroll horizontally to read a line of text on a full-screen window.


一つ目はwidthという表現、二つ目はthe left and the right marginsという表現、三つめはhorizontallyという表現が、横書きだけを考慮したものになっています。



現在の文面では、縦書きのWebページやEPUB書籍が、このSuccess Criterionを満たすことはできません。



### 3) その他の不適切な値

Success Criterion 1.4.8 Visual Presentationにある



Line spacing (leading) is at least space-and-a-half within paragraphs, and paragraph spacing is at least 1.5 times larger than the line spacing.


Success Criterion 1.4.12 Text Spacingにある



* Line height (line spacing) to at least 1.5 times the font size;
* Letter spacing (tracking) to at least 0.12 times the font size;


は、CJKコンテンツのアクセシビリティを確保するために適切なものではありません。特にルビのある場合には1.5倍の行間では足りません。