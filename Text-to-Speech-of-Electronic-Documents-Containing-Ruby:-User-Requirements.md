# 1. Introduction

This document studies issues around the text-to-speech of HTML documents and EPUB publications containing ruby from the end user's point-of-view.
Section 1 enumerates roles ruby plays in relation to base characters. Section 2 describes possible options of using base characters and/or ruby for text-to-speech, and discusses their advantages and disadvantages. Section 3 studies ruby markup issues around text-to-speech. Section 4 describes alternative mechanisms (SSML and PLS), Section 5 describes the use of ruby in Braille generation, and Section 6 describes ruby reading outside of EPUB and HTML.  A companion document studies implementation approaches.

# 2.  Roles of Ruby

## 2.1 Furigana

The primary use of ruby is to indicate how to read CJK ideographic characters (furigana).

Nowadays, it is not common to attach ruby to all CJK ideographic characters (general ruby).  Ruby is typically attached to difficult CJK ideographic characters only (para ruby).

Ruby is used in trade books, newspapers, textbooks, teaching materials, etc., but is rarely used in business documents.

Even for simple CJK ideographic characters, ruby may be added for some readers who have difficulties with CJK ideographic characters (in electronic documents, it is easy to make ruby visible or invisible based on user preferences). Such ruby is called furigana-added-for-enhanced-accessibility.

Some simple CJK ideographic characters have more than one possible reading and thus require ruby for disambiguation.  This is common in names of people and places. For example, a person's name "山崎" may be read as "Yamazaki" or "Yamasaki". 

In the case of paralubics, the rubi is often applied only on the first appearance, and not on the second and subsequent appearances. The reason for this is that the reader should be able to read the text without the ruby.

1.2 Yoshikun