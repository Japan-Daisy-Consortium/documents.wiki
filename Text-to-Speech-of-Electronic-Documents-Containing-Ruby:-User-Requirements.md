# 1. Introduction

We are concerned about issues around the text-to-speech of HTML documents and EPUB publications containing ruby.  Although typographical characteristics of ruby have been covered by JLreq and Simple Ruby, text-to-speech issues have been unrecognized widely. This document focuses on user requirements, while a companion document (now in Japanese only) focuses on implementation issues.

Section 2 enumerates the roles ruby plays in relation to base characters. Section 3 describes possible options for using base characters and/or ruby for the text-to-speech and discusses the pros and cons of each option. Section 4 shows ruby markup issues around the text-to-speech. Section 5 introduces alternative mechanisms (SSML and PLS), Section 6 describes the use of ruby in translating HTML or EPUB to braille, and Section 7 provides a brief summary of the text-to-speech of Word documents and PDF documents containing ruby.

# 2. Roles of Ruby

## 2.1 Furigana

The primary use of ruby is to indicate how to read CJK ideographic characters ([furigana](https://www.w3.org/TR/2020/NOTE-jlreq-20200811/#term.furigana)).

Nowadays, it is not common to attach ruby to all CJK ideographic characters ([general ruby](https://www.w3.org/TR/jlreq/#term.general-ruby)).  Ruby is typically attached to difficult CJK ideographic characters only ([para ruby](https://www.w3.org/TR/jlreq/#term.para-ruby)).

Ruby is used in trade books, newspapers, textbooks, teaching materials, etc., but is rarely used in business documents.

Even for simple CJK ideographic characters, ruby may be added for some readers who have difficulties with CJK ideographic characters (in electronic documents, it is easy to make ruby visible or invisible based on user preferences). Such ruby is called furigana-added-for-enhanced-accessibility.

Some simple CJK ideographic characters have more than one possible reading and thus require ruby for disambiguation.  This is common for names of people and places. For example, "山崎" (a person's name) may be read as "Yamazaki" or "Yamasaki". 

In the case of para ruby, ruby is often attached to the first occurrence of a CJK ideographic character, and not on the second and subsequent occurrences of the same character, probably because users should learn from the first occurrence.

## 2.2 Gikun

Especially in Japan, ruby is also used for indicating something different from the reading of a CJK ideographic character.
Such ruby is called Gikun.  Gikun tends to be used in light novels and comics.

Here are some examples of Gikun:

* <ruby><rb>生命</rb><rt>いのち</rt></ruby> (the typical reading of 生命 is SEIMEI rather than いのち (INOCHI), where both 生命 and いのち mean "Life")
* <ruby><rb>背景</rb><rt>バック</rt></ruby> (the typical reading of 背景 is HAIKEI rather than バック ("back"), which is an English translation)
* <ruby><rb>牛乳</rb><rt>ミルク</rt></ruby> (the typical reading of 牛乳 is GYUUNYUU rather than ミルク ("milk"), which is an English translation)

Even when Gikun is used for a compound word, it is unlikely to be repeated for later occurrences of the same word.  Moreover, different GIKUN may be added for subsequent occurrences of the same word.  For example, the next occurrence of 生命 may well be <ruby><rb>生命</rb><rt>ライフ</rt></ruby> where ライフ ("life") is an English translation.

## 2.3 Unusual names of people and places

Unusual names of people in Japan are written in CJK ideographic characters but read as something completely different from the typical reading of the CJK ideographic characters.  For example, <ruby><rb>男</rb><rt>あだむ</rt></ruby> is an unusual name, where 男 (usually read as OTOKO) means "man" and あだむ is "Adam" in Kana.

Character names in comics, animation and light novels are sometimes extremely difficult to read. Many of the character names in [Demon Slayer (Kimetsu no Yaiba)](https://en.wikipedia.org/wiki/Demon_Slayer:_Kimetsu_no_Yaiba) fall into this category. For example, almost no one can read 不死川 玄弥 as "Shinazugawa Gennya" from the beginning.

Names of places are sometimes hard to read for historical reasons.  For example, <ruby><rb>神居古潭</rb><rt>かむいこたん</rt></ruby>, <ruby><rb>温根沼</rb><rt>おんねとう</rt></ruby>, <ruby><rb>音威子府</rb><rt>おといねっぷ</rt></ruby> are names of places in Hokkaido (the northern island of Japan).  These names are hard to read since they came from [the Ainu language](https://en.wikipedia.org/wiki/Ainu_people#Language), which is totally different from the Japanese language.

In many cases, the first occurrence of an unusual name is accompanied by ruby but the other occurrences are not.

## 2.4 Interlinear notes

Interlinear notes look similar to ruby.  A note from JLreq (just before [4.2.2](https://www.w3.org/TR/jlreq/#note_numbers)) introduces interlinear notes.

> NOTE<br><br>Other than these styles of note, explanations of facts and persons in study aid books and history texts, and modern translations of Japanese classic texts are sometimes set between lines. These notes are called interlinear notes (see Figure 241).

In the example shown in Figure 241, 徳川家康 (Tokugawa Ieyasu) is accompanied by an interlinear note "1543-1616 江戸幕府最後の将軍" (1543-1616 the last shogun of the Edo shogunate). Other examples are: a modern kana phrase as an interlinear note for a historical kana phrase, a standard Japanese expression as an interlinear note for an expression in a dialect, a modern CJK ideographic character as an interlinear note for a traditional CJK ideographic character, an English text chunk as an interlinear note for a Japanese text chunk, and an official name as an interlinear note for an abbreviated name.

One could argue that HTML ruby elements should not be used for representing interlinear notes (see [Kobayashi Sensei's mail in Japanese](https://lists.w3.org/Archives/Public/public-i18n-japanese/2021AprJun/0051.html)). However, it is not difficult to imagine that ruby elements are actually used for representing interlinear notes.

## 2.5 Ruby to indicate the reading of a foreign phrase in language textbooks 

In language textbooks, ruby is sometimes used to indicate the reading of a foreign phrase in hiragana or katakana. For example, a Chinese phrase 我去学校 may have ウオ チュー シュエシャオ as ruby.

## 2.6 Double-sided Ruby

A sequence of base characters may be accompanied by two ruby text chunks.  Typically, one of them is Furigana and the other is either a GIKUN or interlinear note.  In [an example in JLreq](https://www.w3.org/TR/jlreq/#fig2_3_12), 東南 is accompanied by たつみ and とうなん.  Here 東南 means "southeast", とうなん (TOUNAN) is a furigana, and たつみ (Tatsumi) is a GIKUN, since 辰巳 (read as たつみ) means the same direction as 東南.

![東洋 has upper-side ruby オリエントand lower-side ruby とうよう](https://japan-daisy-consortium.github.io/documents/ja/ruby_req/rdr001.png)

Here とうよう is a furigana and オリエント is a Gikun.

![織田信長 has upper-side ruby "1534〜82" and lower-side ruby おだのぶなが](https://japan-daisy-consortium.github.io/documents/ja/ruby_req/rdr002.png)

Here おだのぶなが is a furigana and "1534-82" is an interlinear note.


# 3. Which should be read aloud, base characters or ruby, or both?

There are three possible options: (1) both base characters and ruby, (2) ruby only, and (3) base characters only.

## 3.1 Reading aloud both base characters and ruby

In this option, base characters are read aloud first and ruby is then read aloud.  Many implementations (screen readers, in particular) support this option only.  For example, <ruby><rb>foo</rb><rt>bar</rt></ruby> is read aloud as "foo bar".

### 1) Furigana

The option of reading aloud both interferes with readers' understanding significantly.  This is true for both [group ruby](https://www.w3.org/TR/jlreq/#term.group-ruby) and [mono ruby](https://www.w3.org/TR/jlreq/#term.mono-ruby). 

Consider an example from "The Rich Man and the Chicken" by 小川未明 (OGAWA Mimei). Note that the mono ruby for 新鮮 is expressed by two rt elements: one for 新 and the other is for 鮮.

#### Original text

<ruby><rb>鶏</rb><rt>にわとり</rt></ruby>でも<ruby><rb>飼</rb><rt>か</rt></ruby>って、<ruby><rb>新</rb><rt>しん</rt><rb>鮮</rb><rt>せん</rt></ruby>な<ruby>卵<rt>たまご</rt></ruby>を<ruby>産<rt>う</rt></ruby>まして<ruby>食<rt>た</rt></ruby>べようと<ruby>思<rt>おも</rt></ruby>いました。

If there is no ruby, this should be read aloud as:<br/> 
にわとりでもかって、しんせんなたまごをうましてたべようとおもいました。 
(Niwatori demo katte shinsenna tamagowo umashite tabeyouto omoimashita.)

Translation in English: I thought that I should raise a hen so that I can eat fresh eggs.

#### Reading

The option of reading aloud both provides:<br/> 
にわとりにわとりでもかかって、しんしんせんせんなたまごたまごをううましてたたべようとおもおもいました。 
(Niwatoriniwatori demo kakatte shinshinsensenna tamagotamagowo uumashite tatabeyouto omoomoimashita.)

This reading does not make any sense at all.

Moreover, in some cases, reading both completely changes the meaning (see [examples](http://www.asahi-net.or.jp/~eb2m-mrt/rubytest.html)).

### 2) Gikun

The option of reading aloud both is sensible.

<ruby><rb>生命</rb><rt>いのち</rt></ruby> is read aloud as "Seimei Inochi", where "Seimei" is a loan word from Chinese and "Inochi" is a native Japanese word.  Both means life.

### 3) Unusual names of people and places

The option of reading aloud both interferes with readers' understanding significantly. 

<ruby><rb>不死川玄弥</rb><rt>しなずがわげんや</rt></ruby> ("Fushikawa Genya") is read aloud as "Fushikawa Genya Shinazugawa Genya", which suggests two persons rather than one person.

### 4) Interlinear notes

The option of reading aloud both is sensible.

For example, <ruby><rb>徳川家康</rb><rt>1543-1616 江戸幕府最後の将軍</rt></ruby> is read aloud as "Tokugawa Ieyasu 1543-1616 Edo Bakufu Saigono Shougun", 
which means "Tokugawa Ieyasu 1543-1616, the last shogun of the Edo shogunate".

### 5) Ruby to indicate the reading of a foreign phrase in language books

The option of reading aloud both interferes with readers' understanding significantly.  

In the example of 我去学校, even if ウオ チュー シュエシャオ is read aloud using the Japanese text-to-speech engine, the result will not be helpful to learners because of the incorrect pronunciation and four tones. Katakana pronunciation is also useless in languages such as English.

### 6) Double-sided ruby

Since there are two ruby text chunks, double-sided ruby leads to reading aloud three times. One of the ruby text chunks is typically furigana, so the description in 1) applies. If the other ruby text chunk is a Gikun, the description in 2) applies; if it is an interlinear note, the description in 4) applies.

## 3.2 Reading aloud ruby only
 
In this option, ruby is read aloud but base characters are not.  For example, <ruby><rb>foo</rb><rt>bar</rt></ruby> is read aloud as "bar".

## 1) Furigana

The option of reading aloud ruby only typically provides not-incorrect-but-unnatural results. In addition, it sometimes causes mistakes in deciding whether へ should be read aloud as え (/e/) or へ (/he/) and whether は should be read aloud as わ (/wa/) or は (/ha/).  This is because the morphological analysis does not work properly and pronunciation dictionaries for compound words cannot be used, as kana characters are used instead of CJK ideographic characters.

Even when this option is used, it might be wise to ignore furigana-added-for-enhanced-accessibility but rely on base characters.

If furigana is assigned only for the first occurrence of a word, there is a risk that the first occurrence and the others are read aloud differently.
 
Note: One way to avoid this problem is for the text-to-speech engine to maintain a correspondence table between base characters and ruby.

### 2) Gikun

The option of reading aloud ruby only provides an understandable result but does not properly convey the author's intention.

<ruby><rb>生命</rb><rt>いのち</rt></ruby> will be read aloud as いのち ("inochi").

### 3) Unusual names of people and places

The option of reading aloud ruby only works correctly.  However, if the first occurrence of a name is accompanied by ruby and the other occurrences are not, the first occurrence is read aloud differently from the others thus suggesting different persons or places.

For example, <ruby><rb>不死川玄弥</rb><rt>しなずがわげんや</rt></ruby> is read aloud as Shinazugawa Genya correctly.  But later occurrences of 不死川玄弥 are read aloud as Fushikawa Genya if they do not have ruby.

Note: A workaround is available as described in the note in 1).

### 4) Interlinear notes

The option of reading aloud ruby provides incomprehensible results often.

If "1543-1616 江戸幕府最後の将軍" is attached to 徳川家康 as ruby, it will be read aloud as "1543-1616 エドバクフサイゴノショウグン" (1543-1616 the last shogun of the Edo shogunate), which is reasonable. But if only "1543-1616" is attached as ruby, the result is "1543-1616" which does not make any sense.

### 5) Ruby to indicate the reading of a foreign phrase in language books

The option of reading aloud ruby only interferes with readers' understanding significantly.  

In the example of 我去学校 (ウオ チュー シュエシャオ), even if ウオ チュー シュエシャオ is read out in the Japanese style, it will not be helpful to learners because of the inaccurate pronunciation and the four tones (tones). Katakana pronunciation is also useless in languages such as English.

### 6) Double-sided ruby

The option of reading aloud ruby only makes two ruby text chunks be read aloud while ignoring base characters.  Since one of the ruby text chunks is typically furigana, the description in 1) applies. If the other ruby text chunk is a Gikun, the description in 2) applies; if it is an interlinear note, the description in 4) applies.

### 3.3 Reading aloud base characters only


In this option, base characters are read aloud but ruby is not.  For example, <ruby><rb>foo</rb><rt>bar</rt></ruby> is read aloud as "foo".

Note: This option does not necessarily ignore ruby.  Although text-to-speech engines mainly use base characters, they may also use ruby as a hint.

### 1) Furigana

The option of reading aloud base characters only may or may not provide good results, depending on text-to-speech engines.

The Ministry of Internal Affairs and Communications' [Guidelines for producing e-books that support accessibility through text-to-speech](https://www.soumu.go.jp/main_content/000354698.pdf) (2015) states the following

> The characters that can be read out loud by TTS engines are currently limited to JIS X 0208:1997.  CJK ideographic characters  half of the JIS characters are not read out loud.
Almost half of the JIS characters are not available for reading out loud.

There are many cases where words made up of kanji characters in JIS X 0208 cannot be read out loud correctly.

As more emphasis is placed on accessibility, and as text-to-speech engines are improved, it is expected that more and more words will be read out correctly. However, there are cases where the text-to-speech engine
There are some cases where the reading cannot be identified (such as the aforementioned "Yamazaki").

### 2) Gikun

The parent-character priority reading results in a perfectly understandable result. However, since gikun is ignored, the author's intent is not completely conveyed.

Inochi (life) is read out as "seimei".

### 3) Unusual names of people and places

The parent-character priority reading often results in the wrong reading, but it is not confusing because it produces the same result for the first and subsequent readings.

Genya Fushikawa will be read as "Genya Fushikawa", and the same reading will be used for names without ruby other than the first occurrence.

### 4) Interlinear notes

The parent-character priority reading will result in a perfectly understandable result. However, since interline notes are ignored, the author's intent is not completely understood.

If "Tokugawa Ieyasu" is written as "1543-1616, the last shogun of the Edo shogunate", only "Tokugawa Ieyasu" will be read out loud.

### 5) Ruby to indicate the reading of a foreign phrase in language books

Parenthetical priority reading is most appropriate when an appropriate natural language is identified and read out loud by a text-to-speech engine in that language. On the other hand, if the natural language fails to be identified or the text-to-speech engine for that language is not available, learning is hampered.

### 6) Double-sided ruby

Parenthetical priority reading will ignore the two rubi and read the parenthetical. Since one of the rubi is often a frigana, the description in 1) applies. If the other ruby is a gikun, the description in 2) applies, and if it is a line-spacing note, the description in 4) applies.
# 4. miscellaneous issues about ruby markup
## 4.1 Conversion from small writing characters to parallel characters
In modern kana orthography, sulcus and 促音 are expressed with small writing characters ("ja", "ju", "yo", "k"). However, in the case of rubi, they are often expressed using juji ("ya", "yu", "yo", "ts") instead of kanaji to prevent the characters from becoming too small. See the note at the end of 3.3.3 Character Size for Ruby in Japanese Typography Requirements.

CSS has a function (full-size-kana in CSS text-transform) that converts small characters into regular characters. By using this function, you can use small writing characters for rubi when creating HTML documents, but use lined writing characters when displaying them. In this way, it is easy to obtain the sulci and prompt sounds when reading out the ruby. On the other hand, if the ruby is written in parallel, it is not easy to obtain the sulci and 促音.

## 4.2 Whether to use a single ruby element per idiom
It has been argued that it is better to create one ruby element for the entire idiom, rather than one ruby element for each parent character, even when applying monorubi to an idiom. In other words, if the two parent letters of "life" are assigned "sei" and "mei" as monorubi, then instead of creating a separate ruby element for each of sei and mei, only one ruby element should be created.

The advantage of having a single ruby element for the entire idiom is that you can use CSS to control whether the layout should be monorubi or idiomatic ruby. It is also pointed out that it is easy to create a table of correspondences between idioms and rubrics when rubrics are used for reading out loud.

## 4.3 How to clearly indicate that a word is a frigana added for accessibility
If it is clearly indicated in the markup that the furigana is added for accessibility, it can be displayed for some readers who have difficulty with kanji, but not for other readers. It is necessary to establish a standard explicit method.

## 4.4 How to clearly indicate that the text is a gikun or line note
It was discussed in Section 3 that the reading of yikun and interline notes differs from other cases. There is a need to standardize the markup method to clearly indicate that a text is a gikun or interline note.

# 5.Alternatives to ruby
## 5.1 SSML

In EPUB publications, [SSML](https://www.w3.org/TR/speech-synthesis11/) attributes can be attached to XHTML elements for specifying phonemic/phonetic pronunciations.  SSML attributes are used by text-to-speech engines for speech synthesis but they are not used for visual rendering.  SSML can control text-to-speech much better than ruby.

However, it has been reported that attaching SSML to CJK ideographic characters thoroughly significantly increases the authoring cost.  Although
SSML has been used by some textbook publishers in Japan, it is unlikely to be widely used for trade books.

## 5.2 PLS

While SSML attributes are embedded within XHTML content documents in EPUB publications, PLS dictionaries (see Pronunciation Lexicon Specification) in EPUB publications are stored externally to and referenced by XHTML content documents.  A PLS dictionary contains a collection of words or phrases containing pronunciation information.

PLS is a powerful mechanism for the text-to-speech of unusual names of people and places.  Every occurrence of a word or phrase is read aloud in the same way regardless of ruby.

# 6. Use of Ruby for Automatic Braille Translation

Conversion of HTML documents and EPUB publications as braille is
expected to become important in the near future.

Japanese braille does not have CJK ideographic characters and does not
distinguish hiragana and katakana.  (Note: Han braille has CJK
ideographic characters, but it is not widely used.)

Braille has some syntactical differences from the Japanese writing
system.  First, the space character is inserted as delimiters between
words.  Second, two Japanese particles はand へ are written as they
are pronounced; that is, は and へ are represented as if they were わ
and え.  Third, う pronounced as the elongated sound is represented by
the long vowel character.

Natural language processing is required for handling these differences
in the conversion to braille.  But, unlike in the case of
text-to-speech, accents are not relevant.

When generating Braille, the problem is how to convert CJK idegraphic characters into Braille. If the reading cannot be determined, it cannot be converted into correct Braille. As in the case of speechreading, ruby can be used to determine the reading, and PLS and SSML are available as alternatives.

For furigana and difficult-to-read names of people and places, it is advantageous to use Braille for the parent characters in order to perform natural language processing correctly, and it is advantageous to use Braille for rubi in order to avoid misreading kanji notation. It is also possible to use both parent characters and ruby.

# 7. Document formats other than HTML and EPUB

## 7.1 OOXML

Microsoft Word reads aloud neither base characters nor ruby. Therefore, text-to-speech does not work when ruby is used.

## 7.2 PDF

Ruby in PDF documents is represented as separate lines containing tiny characters.  The relationship between base characters and ruby is not explicitly represented.

Some implementations read aloud the ruby line first and then read the original line, which contains base characters.  Such implementations provide incomprehensible results.  Other implementations simply ignore ruby lines.  Subsection 3.3 applies to these implementations.

# References
* Requirements for Japanese Text Layout (W3C Working Group Note), available at https://www.w3.org/TR/jlreq/.
* Rules for Simple Placement of Japanese Ruby (W3C First Public Working Draft), available at https://www.w3.org/TR/simple-ruby/.