Japan DAISY Consortium

2021-09-XX
***

The Japan DAISY Consortium has promoted DAISY textbooks for those Japanese students who have print disabilities.  We have always provided organizational and technical support to those who create DAISY textbooks in Japan.  We are thus practical rather than religious or political.

The purpose of introducing ruby to the Japanese language was probably to help those who cannot read difficult CJK ideographic characters.  Ruby indeed helps such people.  However, we have observed that ruby also hampers accessibility.  First, existing text-to-speech implementations do not work well for documents containing ruby.  Second, the typical rendering of ruby is hard to read for low-vision and dyslexic people.

Making ruby accessible is a challenge.  It is necessary to improve browser implementations, and it is also necessary to improve HTML documents and CSS stylesheets.

We believe that CSS of W3C will play a critical role in making ruby accessible.  We also believe that some features of W3C HTML Ruby not present in WHATWG HTML are crucial for making ruby accessible.  The Japan DAISY Consortium cordially requests browser vendors, W3C, and WHATWG to study accessibility problems around ruby.  These problems have been sadly overlooked, as we see them.

# Current status of ruby accessibility

## 1) T2S

As of 2021, T2S does not work for documents containing ruby.  We created [a wiki page](https://github.com/Japan-Daisy-Consortium/documents/wiki/Text-to-Speech-of-Electronic-Documents-Containing-Ruby:-User-Requirements) about this problem and hope to create a W3C note from it.

That wiki is restricted to user requirements and thus does not consider possible enhancements to current implementations.  Here we would like to point out that the generation of accessibility trees requires special treatment of ruby.  Simply stripping tags representing ruby while keeping text leads to double reading of base and ruby, which is very annoying and, in the worst case, completely misleading.

Ideally, each base-ruby pair should be clearly represented in the accessibility tree or DOM tree.  It then becomes easier to use both the base and ruby to choose the most appropriate phonetics.

## 2) Low vision

Ruby is much smaller than normal text.  It is thus difficult for low-vision people to read.  A traditional remedy is to convert smaller characters (e.g., っ U+3063) to similar-but-larger characters (e.g., つ U+3064).  But IT technology allows other possibilities.  It is certainly possible to change the font size of ruby depending on user preferences.  Prof. Nakano of Keio University reported that low-vision students prefer ruby long in height.

## 3) Dyslexia

Some dyslexic people cannot separate base characters and ruby.  Thus, a base character with associated ruby looks like an unknown character having a strange radical to them.

To overcome this problem, it is important to widen the gap between base characters and ruby.  But this is not possible in most browsers except FireFox.  The use of a different color for ruby is also helpful and is fortunately supported by most browsers.

## 4) Textual fallback

Although visual rendering of ruby is expected to put the ruby in parallel to the base, the textual or linear fallback of ruby is often required.  Such fallback is used for metadata, user interface components (see [an EPUB issue](https://github.com/w3c/epub-specs/issues/1793)), and so forth.  When mono ruby is attached to a sequence of base characters, it is unfortunately too common to see ruby after each base character (e.g., 東とう京きょう).  Such awkward result is a natural consequence of the inappropriate markup (e.g., `<ruby>東<rt>とう</rt>京<rt>きょう</rt></ruby>`).

## 5) Attaching ruby to some but not all of the CJK ideographic characters in a compound word

Consider a compound word 頸動脈, where 頸 is difficult but the others are easy.  Attaching ruby to this character only is a sensible option.  It is important to wrap the entire world by an HTML ruby element.  But 

     ` <p><ruby>頸<rt>けい</rt>動<rt/>脈<rt/></ruby>`
      `<p><ruby><rb>頸</rb><rt>けい</rt><rb>動</rb><rt/><rb>脈</rb><rt/></ruby>`

## 6) Conversion to braille



