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


2.3 Difficult to read names of people and places
Names of people (kira-kira-name) such as Otoko Adamu, Shinhime Hato, and Momiji Meipuru are actually used in Japan. How a kira-kira name is read has almost nothing to do with the reading of the kanji. Even Japanese people cannot read kira-kira names unless they are labeled with ruby.

In many cases, the names of characters in animation and novels are extremely difficult to read. Many of the character names in Demon Slayer (Kimetsu no Yaiba) fall into this category. For example, almost no one can read Genya Shinazugawa as "Genya Shinazugawa" from the beginning.

Kamuikotan, Onnenuma, and Otorineppu are difficult-to-read place names in Hokkaido.

In many cases, only the first occurrence of a place name is marked with ruby, but not the second and subsequent occurrences.