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