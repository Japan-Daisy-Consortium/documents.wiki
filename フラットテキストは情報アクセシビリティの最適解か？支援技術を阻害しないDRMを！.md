# フラットテキストは情報アクセシビリティの最適解か？支援技術を阻害しないDRMを！

慶應義塾大学政策・メディア研究科特任教授
村田　真

## はじめに

最近、フラットテキストが情報アクセシビリティの優れた解であるという議論をよく見る。文書処理に30年以上関わってきた私[[1,2,3]](https://github.com/Japan-Daisy-Consortium/documents/wiki/%E3%83%95%E3%83%A9%E3%83%83%E3%83%88%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88%E3%81%AF%E6%83%85%E5%A0%B1%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B7%E3%83%93%E3%83%AA%E3%83%86%E3%82%A3%E3%81%AE%E6%9C%80%E9%81%A9%E8%A7%A3%E3%81%8B%EF%BC%9F%E6%94%AF%E6%8F%B4%E6%8A%80%E8%A1%93%E3%82%92%E9%98%BB%E5%AE%B3%E3%81%97%E3%81%AA%E3%81%84DRM%E3%82%92%EF%BC%81#%E5%8F%82%E8%80%83%E8%B3%87%E6%96%99)からすれば、フラットテキストが最適解であるという意見には承服しかねる。現実解の一つであることは認めるが、アクセシビリティ技術の発展方向からは外れていると思う。この文書では、その理由を説明する。

## 文書構造

文書処理の歴史を振り返って見れば、テキストに論理的な構造を与えるという方向にずっと進んできたことは疑いない。今日のオフィス文書(OOXMLとODF)、Webページ(HTML)、ページものの印刷物(InDesign)は、いずれもその方向に沿っている。そして、論理構造つきのテキストから、IT技術によって高度なレイアウトを得ている。

アクセシビリティのための支援技術も、この流れにそって発展してきた。それは、DAISYコンソーシアムやW3Cのアクセシビリティ技術を見れば一目瞭然である。OOXML文書（すなわちMS Office文書）についてもまったく同じことが言える。

情報アクセシビリティにおける論理構造つき文書の利点を一つだけ示す。それはナビゲーションである。先頭から順に読んでいく物語ならいざ知らず、報告書のような文章を読むときは、前の章に戻ったり、章を一つ読み飛ばして次の章に行くようなナビゲーションがきわめて重要である。ナビゲーションが不十分なら、先頭から順に読んで行く以外の方法はなくなってしまう。私の知る視覚障害者の多くは、誤読をそれほど問題視しないが、不十分なナビゲーションを深刻な問題と考えている。

## フランスの動向

フランスではフラットテキストの提供が義務付けられており、実際に出版社から提供されている。一方、フランスはEPUB書籍による情報アクセシビリティにとても積極的に取り組んでいる。このことから、フラットテキストによる情報アクセシビリティでは不十分だという認識になっていることが分かる。日本でも同じことが起こるだろう。

## DRM

では、なぜ国内ではフラットテキストが情報アクセシビリティの最適解だと思われているのか？私は、デジタル著作権管理がかかっていないフラットテキストと、デジタル著作権管理がかかっている電子書籍を比較しているからのではないかと考えている。

確かに、デジタル著作権管理がかかっているフラットテキストを見ることはないし、商用の電子書籍でデジタル著作権管理がかかっていないものは数少ない。そのせいで、本来はフラットテキストの利点ではないもの（支援技術が自由に利用できること）がフラットテキストの利点だと思われているのではないか。

となると進むべき方向が見えてくる。それは支援技術を阻害しないデジタル著作権管理である。平成22年度の総務省委託事業でそのようなデジタル著作権管理が検討されたが構想だけに終わった。しかし、今ならこの方向のISO/IEC技術仕様が存在する。ISO/IEC TS 23078-2:2020[[6]](#参考資料)である。これはReadium LCPという仕様を追認したものであり、もともとヨーロッパの半官半民の組織であるEDRLabによって開発された。ヨーロッパでは、この仕様を用いることによって、DRMに阻害されることなくEPUB書籍に支援技術を適用している。

日本国内ではどうすればよいのだろうか？ISO/IEC TS 23078-2:2020をDRMとして用いた電子書店が一つ出現すればよい。そうすれば、商用電子書籍についてDRMに阻害されることなく支援技術を利用することができる。


## 現実解の一つとしての利用

フラットテキストは最適解ではないと主張しているだけであって現実解の一つであることは否定しない。EPUB化されていない電子書籍について、最低限のアクセシビリティのためにフラットテキストを用いることは十分にありうる。EPUBがアクセシブルでない場合（たとえば、すべての文字が画像になっているEPUBや、目次での出現順が本文と違うEPUB）についてもフラットテキストは有力な手段となる。

### 参考資料
1.  [文書フォーマットの国際化とオープン化](https://moji.or.jp/seminar/blog/docformat/)
2. [Wikipediaの記事「村田真」](https://ja.wikipedia.org/wiki/%E6%9D%91%E7%94%B0%E7%9C%9F)
3. [Google scholarによる村田の論文リストと引用回数](https://scholar.google.com/citations?user=pBpKoG0AAAAJ&hl=ja)
4. [LCP: アクセシビリティと両立する著作権保護DRM](https://www.slideshare.net/MURATAMakoto/lcp-drm-85758396)
5. [アクセシビリティを考慮した電子出版サービスの実現　(総務省　平成22年度新ＩＣＴ利活用サービス創出支援事業)](https://aebs.or.jp/itc/itc01.html)
6. [ISO/IEC TS 23078-2:2020 Information technology — Specification of DRM technology for digital publications — Part 2: User key-based protection](https://www.iso.org/standard/79485.html)
7. [An EPUB DRM based on LCP to become an international standard](https://www.edrlab.org/2018/09/11/an-epub-drm-lcp-to-become-an-iso-standard/)
8. [What is Readium LCP ?](https://www.edrlab.org/readium-lcp/)
9. [Readium Licensed Content Protection Specification 1.0の日本語抄訳](https://github.com/Advanced-Publishing-Laboratory/readium-lcp-specs/blob/japanese/Japanese/readium-lcp-draft.md)
10. [Readium License Status Document Specification 1.0の日本語抄訳](https://github.com/Advanced-Publishing-Laboratory/readium-lcp-specs/blob/japanese/Japanese/readium-lsd-draft.md)