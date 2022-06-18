# ルビの読み上げに関連する情報

[日本DAISYコンソーシアムからブラウザベンダ、W3C, WHATWGに送った公開書簡](https://www.normanet.ne.jp/~jdc/tech/index.html#openLetter)

W3Cノート["Text to Speech of Electronic Documents Containing Ruby: User Requirements"
(W3C Editor's Draft)](https://www.w3.org/standards/types#ED) DAISYコンソーシアムとして日本DAISYコンソーシアム技術委員会委員長の村田が作成

報道記事[Webのルビ仕様にはアクセシビリティを阻害している面がある。「日本DAISYコンソーシアム」が改善を求めてブラウザベンダ、WHATWG、W3Cらに公開書簡](https://www.publickey1.jp/blog/21/webdaisywhatwgw3c.html)

# DRMとアクセシビリティ

欧州アクセシビリティ法のSection IVのf(電子書籍)の(vi)で、以下のことが要求されている。
Additional accessibility requirements related to specific services
> デジタル著作権管理（DRM）によってアクセシビリティ機能を妨げないことを保証すること。

[LCP: アクセシビリティと 両立する著作権保護DRM](https://www.slideshare.net/MURATAMakoto/lcp-drm-85758396)
DRM inside社のセミナーで用いた資料。アクセシビリティのためになぜLCPが役立つかを説明したもの。

LCPの国際規格化状況
1. 概論: ISO/IEC TS 23078-1:2020
Information technology — Specification of DRM technology for digital publications — Part 1: Overview of copyright protection technologies in use in the publishing industry(現状は技術仕様だが国際規格化を予定）
1. LCP: ISO/IEC TS 23078-2:2020
Information technology — Specification of DRM technology for digital publications — Part 2: User key-based protection(現状は技術仕様だが国際規格化を予定)
1. 韓国提案DRM: ISO/IEC TS 23078-3:2021
Information technology — Specification of DRM technology for digital publications — Part 3: Device key-based protection(現状は技術仕様だが国際規格化を予定)

# 読み上げ可能なEPUBであることの明示方法

## [EPUB Accessibility Techniques 1.1](https://www.w3.org/TR/epub-a11y-tech-11/)に従った機械可読な方法

    <meta
        property="schema:accessModeSufficient">
       textual
    </meta>

## [Accessibility Summary Authoring Guidelines for EPUB Publications [Draft Community Group Report]](https://www.w3.org/standards/types#reports)に従った人間可読な方法

    <meta
        property="schema:accessibilitySummary">
    This title is screen reader friendly and it will be accessible to a person using text-to-speech or refreshable braille.
    </meta>

# 読み上げ実装状況についての調査
## Amazonの読み上げの現状 

スマートフォンではOS標準の読み上げソフトがスクリーンリーダによって呼び出される。Kindleリーダが、音声合成エンジンやスクリーンリーダを呼び出すことはない。 

PC（英語版のみ）についてはJAWS、NVDA、Microsoft NarratorをKindleリーダが直接呼び出す。それ以外のものを呼び出すことはない。これらがどの音声合成エンジンを呼び出すかは、それらの設定による。 

そのほかAlexaアプリでの読み上げが提供されている。 

「Kindle無料アプリのユーザー補助」を参照 
https://www.amazon.co.jp/gp/help/customer/display.html?nodeId=GPJMQMFGZCDH5NRF 

## Koboの読み上げの現状 

Kobo本社の人に問い合わせたところ読み上げは現状ではサポートしていないという回答だったが、日本のkoboでは読み上げが出来る。 

