# 1. Introduction

This document summarizes the issues from the user's point of view when using text-to-speech to read HTML documents and EPUB books with ruby. Section 1 explains what role ruby plays in relation to the base characters. Section 2 describes the options of using either the parent text or the ruby for text-to-speech, and discusses their advantages and disadvantages. Section 3 describes the conversion from small print to transliteration, Section 4 describes methods other than ruby (SSML and PLS), Section 5 describes the use of ruby in Braille generation, and 6 describes ruby reading outside of EPUB and HTML. In addition, the implementation method is described in another article. 

# 2.  The Role of Ruby

## 2.1 Furigana

The primary use of ruby is to indicate how to read CJK ideographic characters (furigana).

Nowadays, it is not common to attach ruby to all CJK ideographic characters (general ruby).  Ruby is attached to difficult  CJK ideographic characters only (para ruby). Ruby is rarely used in business documents. It is used in books, newspapers, textbooks, teaching materials, etc.

Even for simple CJK ideographic characters, rubi may be added for some readers who have difficulty with kanji (in electronic documents, different rubi can be displayed for each reader). Such rubi are called furigana, which are added for accessibility. Again, this may be done in full ruby or only in paralubics.

In order to identify the reading of a kanji, simple kanji may be marked with rubi. This is common in names of people and places. For example, a person's name "Yamazaki" may be read as "Yamazaki" or "Yamasaki," i.e., cloudy or not cloudy.

In the case of paralubics, the rubi is often applied only on the first appearance, and not on the second and subsequent appearances. The reason for this is that the reader should be able to read the text without the ruby.

1.2 Yoshikun