# 1. Introduction

This document studies issues around the text-to-speech of HTML documents and EPUB publications containing ruby from the end user's point-of-view.  A companion document (at present in Japanese only) studies implementation approaches.

Section 2 enumerates roles ruby plays in relation to base characters. Section 3 describes possible options for using base characters and/or ruby for text-to-speech, and discusses their advantages and disadvantages. Section 4 studies ruby markup issues around text-to-speech. Section 5 introduces alternative mechanisms (SSML and PLS), Section 6 describes the use of ruby in Braille generation, and Section 7 describes ruby reading outside of EPUB and HTML.  

# 2.  Roles of Ruby

## 2.1 Furigana

The primary use of ruby is to indicate how to read CJK ideographic characters (furigana).

Nowadays, it is not common to attach ruby to all CJK ideographic characters ([general ruby](https://www.w3.org/TR/jlreq/#term.general-ruby)).  Ruby is typically attached to difficult CJK ideographic characters only ([para ruby](https://www.w3.org/TR/jlreq/#term.para-ruby)).

Ruby is used in trade books, newspapers, textbooks, teaching materials, etc., but is rarely used in business documents.

Even for simple CJK ideographic characters, ruby may be added for some readers who have difficulties with CJK ideographic characters (in electronic documents, it is easy to make ruby visible or invisible based on user preferences). Such ruby is called furigana-added-for-enhanced-accessibility.

Some simple CJK ideographic characters have more than one possible reading and thus require ruby for disambiguation.  This is common in names of people and places. For example, a person's name "山崎" may be read as "Yamazaki" or "Yamasaki". 

In the case of para ruby, ruby is often applied only on the first occurrence of a CJK ideographic character, and not on the second and subsequent occurrences, probably because users should learn from the first occurrence.

## 2.2 Gikun

Especially in Japan, ruby is also used for indicating something different from the reading of a CJK ideographic character.
Such is called gikun.  Gikun tends to be used in light novels and comics.

For example: 

* <ruby><rb>生命</rb><rt>いのち</rt></ruby> (the typical reading of 生命 is SEIMEI rather than いのち (INOCHI))
* <ruby><rb>背景</rb><rt>バック</rt></ruby> (the typical reading of 背景 is HAIKEI rather than バック ("back"), which is an English translation)
* <ruby><rb>牛乳</rb><rt>ミルク</rt></ruby> (the typical reading of 牛乳 is GYUUNYUU rather than ミルク ("milk"), which is an English translation)

Gikun is unlikely to be repeated.  Moreover, a different GIKUN may be added for subsequent occurrences of the same base characters.  For example, the next occurrence of 生命 may well be <ruby><rb>生命</rb><rt>ライフ</rt></ruby> where ライフ ("life") is an English translation.


## 2.3 Bizarre names of people and places

Bizarre names of people in Japan are written in CJK ideographic characters but read as something completely different from the typical reading of the CJK ideographic characters.  For example, <ruby><rb>男</rb><rt>あだむ</rt></ruby> (where 男 (usually read as OTOKO) means "man" and あだむ is "Adam" in Kana) is a bizarre name.

Character names in animation and novels are sometimes extremely difficult to read. Many of the character names in [Demon Slayer (Kimetsu no Yaiba)](https://en.wikipedia.org/wiki/Demon_Slayer:_Kimetsu_no_Yaiba) fall into this category. For example, almost no one can read 不死川 玄弥 as "Shinazugawa Gennya" from the beginning.

Names of places are sometimes hard to read for historical reasons.  For example, <ruby><rb>神居古潭</rb><rt>かむいこたん</rt></ruby>, <ruby><rb>温根沼</rb><rt>おんねとう</rt></ruby>, <ruby><rb>音威子府</rb><rt>おといねっぷ</rt></ruby> are names of places in Hokkaido (the northern island of Japan).  These names are hard to read since they came from [the Ainu language](https://en.wikipedia.org/wiki/Ainu_people#Language), which is totally different from the Japanese language.

In many cases, the first occurrence of a bizarre name is accompanied by ruby but the other occurrences are not.

## 2.4 Interlinear notes

Interlinear notes look similar to ruby.  The below note from JLreq (just before [4.2.2](https://www.w3.org/TR/jlreq/#note_numbers)) defines interlinear notes.

> NOTE<br><br>Other than these styles of note, explanations of facts and persons in study aid books and history texts, and modern translations of Japanese classic texts are sometimes set between lines. These notes are called interlinear notes (see Figure 241).

In the example shown in Figure 241, "Tokugawa Ieyasu" is accompanied by an interlinear note "1543-1616, the last shogun of the Edo shogunate". Other examples are: a modern kana phrase as an interlinear note for a historical kana phrase, a standard Japanese expression as an interlinear note for an expression in a dialect, a modern CJK ideographic character as an interlinear note for a traditional CJK ideographic character, an English text chunk as an interlinear note for a Japanese text chunk, and an official name as an interlinear note for an abbreviated name.

One could argue that HTML ruby elements should not be used for representing interlinear notes (see [Kobayashi Sensei's mail](https://lists.w3.org/Archives/Public/public-i18n-japanese/2021AprJun/0051.html)). However, it is not difficult to imagine that ruby elements are actually used for representing interlinear notes.