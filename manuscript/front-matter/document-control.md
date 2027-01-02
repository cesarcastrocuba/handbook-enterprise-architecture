[Contents](../../README.md) · [Introduction](introduction.md) →

<a id="sec_document_control"></a>

# Document Control

<a id="tbl-0-1"></a>



Table 0.1: Document control

| Field | Value |
|:---|:---|
| Title | Enterprise Architecture Handbook |
| Author | Franz César Castro Cuba |
| Approver and maintainer | Franz César Castro Cuba |
| Version | 1.12.0 |
| Status | Released |
| Date | January 2027 |
| Language | English |
| License | Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) |
| Scope | The Enterprise Architect Role, Chapters <a href="../chapters/ch01-enterprise-architecture-foundations.md#sec-enterprise-architecture-foundations">1</a>–<a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainable-responsible-ea">23</a>, Conclusions, Appendices <a href="../appendices/appendix-a-worked-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">I</a> and References |
| Companion works | *Solutions Architecture Handbook*, which designs one solution across several systems, and *Software Architecture Handbook*, which structures one system; both are cross-referenced rather than repeated |
| Review cycle | At least annually, and whenever a referenced standard, framework or regulation publishes a new version |



<a id="B_sec_version_history_manuscr_812837511f"></a>

#### Version History

<a id="tbl-0-2"></a>



Table 0.2: Version history

| Version | Date | Summary of changes |
|:---|:---|:---|
| 1.0.2 | December 2026 | GitHub edition: each final release also publishes the book on the repository’s `read` branch, one Markdown file per chapter with its figures, readable on github.com (toolkit 0.23.0) |
| 1.0.3 | December 2026 | Contents of the GitHub edition as a bulleted list, since chapter titles carry their own numbers (toolkit 0.23.1) |
| 1.0.4 | December 2026 | Worked cases: each worked example developed as a case on the companion DocForge site ends with a link to it, the case index table links each case, and the cover and header link the site; all generated from `xrefs.lock.json` (toolkit 0.31.0) |
| 1.0.5 | December 2026 | Reading site: the home page opens with the shared full-width hero of the library (title, subtitle, author, edition, licence, Start reading and the downloads) and one card per part of the book; the chapters and the content are unchanged (toolkit 0.36.0) |
| 1.0.6 | December 2026 | Security trilogy: each chapter’s Further Reading lists, section by section, the chapters of the *Security Architecture Handbook*, the *Secure Software Delivery Handbook* and the *Detection and Incident Response Handbook* that develop the topic, with links to them; the content is otherwise unchanged (toolkit 0.37.0) |
| 1.1.0 | December 2026 | Artificial intelligence across the book: Sections <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec_5_4_3">5.4.3</a>, <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec_6_3_5">6.3.5</a>, <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec_12_3_4">12.3.4</a>, <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec_17_3_4">17.3.4</a>, <a href="../chapters/ch18-enterprise-architecture-governance.md#sec_18_5_4">18.5.4</a>, 19.2.5 and 21.4.4 connect their topic to AI systems and agents; <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-enterprise-ai">Chapter 22</a> adds agents to the AI inventory and to the risk tiering, and names the AI security frameworks (OWASP Top 10 for LLM and for Agentic Applications, ETSI EN 304 223, NIST SP 800-218A) with links to the *Security Architecture Handbook* and the *Software Architecture Handbook* (toolkit 0.42.0) |
| 1.2.0 | December 2026 | Chapter review: every chapter closes with Key Takeaways and five Review Questions, each naming the section that answers it, before Further Reading, which moves one number on; References grow from 104 to 111 entries with current editions (*Team Topologies*, 2nd ed.; *Cloud FinOps*, 2nd ed.) and new works on facilitating decisions, data systems, platform engineering, architecture modernization, architecture metrics, AI engineering and the DORA 2025 report (standard profile 1.2.0, toolkit 0.43.0) |
| 1.9.0 | December 2026 | On the web, Reference Cards listed right after the Overview in Study this book, with a box on the Overview, a link to each chapter’s card from the study pages, an index and a full-screen button under each card (toolkit 0.51.0) |
| 1.10.0 | December 2026 | Market examples and new subjects: <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a> adds AI assistants and agents as sales channels, <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a> digital product passports, and <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">Chapter 12</a> data spaces. Chapters <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-modelling-repository">5</a> and <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">14</a> add dated tables of market examples, each with an explanation: repository tools, cloud adoption frameworks and sovereign cloud offerings; <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a> adds the end of switching charges under the Data Act. Products are named only in these tables, as examples and not recommendations. <a href="../appendices/appendix-g-standards-frameworks-and-good-practices.md#sec_app_g">Appendix G</a>, the glossary and the references follow, and the link lock moves to the current editions of the other books. |
| 1.11.1 | December 2026 | Corrections after the review of 29 December 2026: the impact tolerances now rest on NIS2 continuity duties and board choices, the store count includes the 40 acquired stores, and the companion books’ checkout is placed in a separate retailer. <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-enterprise-ai">Chapter 22</a> adds AI Act Article 50 dates and employer duties, <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">Chapter 12</a> names open contract specifications and fixes two cross-references, and four figures match their text. |
| 1.12.0 | January 2027 | Figures and study edition: the 131 figures share the library’s book look (grey boxes, one blue key box, bold titles over grey detail, about 9 pt text, boxes fitted to their text); 54 figures that only repeated headings now carry the reference retailer’s facts from their sections, ten are drawn as DiagramForge types such as bars, funnels, cycles, steps and before-after, and the ADM and retail capability map are redrawn. One full-page reference card per chapter. The 26 chapter tables are numbered and captioned. <a href="../appendices/appendix-f-decision-catalog.md#sec_app_f">Appendix F</a> is generated from the chapters and <a href="../appendices/appendix-g-standards-frameworks-and-good-practices.md#sec_app_g">Appendix G</a> links 27 more standards to the library. <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-worked-example">Section 14.6</a> says that only the replenishment service moved in the first wave. Origin seal on every release file (toolkit 0.54.0). |
| 1.11.0 | December 2026 | Shared library: the references, the further reading and the glossary are generated from the shared records of the handbook library, and the standards, laws and market products named in the text are linked to those records; items that named several works now list one work each. Every chapter was reviewed: <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a> and <a href="../appendices/appendix-g-standards-frameworks-and-good-practices.md#sec_app_g">Appendix G</a> name AI-Native SAFe (August 2026) as SAFe’s current version, and publication years follow the shared records, among them ArchiMate 3.2 in 2022 (toolkit 0.53.0). |
| 1.10.2 | December 2026 | Links to the data trilogy: <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a> opens with a paragraph on the three data handbooks, and the Further Reading of Chapters <a href="../chapters/ch01-enterprise-architecture-foundations.md#sec-enterprise-architecture-foundations">1</a>, <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">4</a>, <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-modelling-repository">5</a>, <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">10</a>, <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">12</a>, <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">13</a>, <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">14</a> and <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-enterprise-ai">22</a> lists the sections of the *Data Governance Handbook*, the *Data Architecture Handbook* and the *Data Engineering Handbook* that go deeper (28 links). The link lock is refreshed. No other text changes. |
| 1.10.1 | December 2026 | On the web, each chapter page offers the narrated video of the chapter, with captions, and its audio; the home page offers the overview video and audio and links the podcast. The text of the book is unchanged. |
| 1.8.0 | December 2026 | Links to the AI trilogy: <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-enterprise-ai">Chapter 22</a> opens with a paragraph on the three AI handbooks, and its Further Reading lists the sections of the *Enterprise AI Governance Handbook*, the *AI Systems Architecture Handbook* and the *AI Software Engineering Handbook* that develop its subject. |
| 1.7.0 | December 2026 | Reference cards gathered on one Reference Cards page at the end of the book (on the web, under Study this book), no longer inside the Introduction and each chapter, and without the boxes that repeated the chapter’s text (toolkit 0.50.0) |
| 1.6.0 | December 2026 | Learning inside the book: <a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">Appendix I</a>, Answers to the Review Questions (one short answer per review question, each restating the section it cites); a “Practice this chapter” box after each chapter’s Review Questions (with a QR code in the PDF, Word and EPUB editions); a “Study this book” section with an overview, practice by chapter (flashcards, quiz, mind map with its own control bar, guided tour and per-chapter downloads), reading paths by role, a final exam and the book’s flashcards as Anki and CSV downloads. No chapter text changes. |
| 1.5.0 | December 2026 | Reference cards redrawn: every card stands upright in every edition and is followed by its boxes as text (What it is, Key Takeaways and When to Use This Chapter; for the book card, the Objectives and where to start), and a box that does not fit moves whole to the next page; in Word the card is drawn with native shapes and text boxes laid out as in the PDF, so every word can be searched and edited; the book card prints at the full text width (toolkit 0.48.0) |
| 1.4.2 | December 2026 | Corrections of facts that disagreed between chapters: the stock view serves order orchestration, one of the five differentiating capabilities (<a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-investment-worked-example">17.6</a>, <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-transformation-worked-example">19.6</a>, <a href="../appendices/appendix-a-worked-cases.md#sec_a_2">A.2</a>); the uncited principle was replaced, so the set stayed at ten (<a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>); 84% of orders from the single stock view is reached six months after full rollout (<a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-information-worked-example">10.8</a>, <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-investment-worked-example">17.6</a>, <a href="../appendices/appendix-a-worked-cases.md#sec_a_2">A.2</a>); the finance cutover was planned for the start of a quarter and moved by one month (<a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-transformation-worked-example">19.6</a>) |
| 1.4.1 | December 2026 | Web reference cards sit on the page colour: the light card no longer draws a white background of its own; PDF and Word are unchanged (toolkit 0.46.0) |
| 1.4.0 | December 2026 | Reference cards: the Introduction opens the book with a card of its parts and chapters, and every chapter has a card after “When to Use This Chapter” (one of nine shapes chosen from what the chapter holds, such as its worked example, review checklist, options compared, main table, sections as steps, levels or the cycle of its Key Takeaway), each quoting the chapter word for word; in the PDF and Word editions each card has a page of its own (toolkit 0.45.0) |
| 1.3.0 | December 2026 | Tables edition: 23 new comparison tables, one per chapter, set the main options, frameworks, roles and forums of each chapter side by side (tables grow from 152 to 175); toolkit 0.44.0: on a phone, the table of contents opens on the left |
| 1.0.1 | December 2026 | Correction: <a href="../chapters/ch08-business-capability-modelling.md#fig-8-3">Figure 8.3</a> and <a href="../appendices/appendix-c-reference-models-and-viewpoints.md#tbl-c-2">Table C.2</a> showed 13 level 1 capabilities while the text gives 12; Strategy Management and Enterprise Risk and Compliance are shown as one level 1 capability, Strategy, Risk and Compliance |
| 1.0.0 | December 2026 | First edition, approved by the author and maintainer after review of the pre-releases: the content of 0.1.0-rc.3 with Chapters <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-transformation-modernization">19</a> and <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainable-responsible-ea">23</a> expanded |
| 0.1.0-rc.3 | December 2026 | Pre-release for review: references to the *Software Architecture Handbook* point to its exact sections, the glossary link follows its <a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">Appendix I</a>, and nine sections add references to the implementation in the *Solutions* and *Software Architecture Handbooks* |
| 0.1.0-rc.2 | December 2026 | Review fixes: the framework crosswalk in <a href="../appendices/appendix-c-reference-models-and-viewpoints.md#sec_app_c">Appendix C</a> split into <a href="../appendices/appendix-c-reference-models-and-viewpoints.md#tbl-c-7">Table C.7</a> and <a href="../appendices/appendix-c-reference-models-and-viewpoints.md#tbl-c-8">Table C.8</a> so that it fits the page; new <a href="../appendices/appendix-g-standards-frameworks-and-good-practices.md#sec_app_g">Appendix G</a>, Standards, Frameworks and Good Practices; the glossary becomes <a href="../appendices/appendix-h-glossary.md#sec_app_h">Appendix H</a> |
| 0.1.0-rc.1 | December 2026 | First complete draft, prepared as a pre-release for review: front matter, Chapters <a href="../chapters/ch01-enterprise-architecture-foundations.md#sec-enterprise-architecture-foundations">1</a>–<a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainable-responsible-ea">23</a> in five parts, Conclusions, Appendices <a href="../appendices/appendix-a-worked-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-g-standards-frameworks-and-good-practices.md#sec_app_g">G</a> and References, written to the standard handbook profile with the omnichannel retailer reference scenario that operates the checkout of the companion books |



Section and chapter numbers in this history follow the current numbering, so each reference leads to the content it describes.

<a id="B_sec_maintenance_and_contrib_3ec98f394d"></a>

#### Maintenance and Contributions

The handbook follows a single-maintainer model: the maintainer is the author and final approver of all changes. Substantive changes, including the maintainer’s own, also require an independent review record before approval; the reviewer must not be the author.

- **Minor corrections** — typographical errors, broken references, formatting — are integrated directly.
- **Substantive changes**, including the maintainer’s own, are published as proposals open for comments and independently reviewed before approval.
- **Contributions** from other architects and practitioners are welcome as proposals with a short rationale and supporting sources. Contributions are accepted under the same CC BY-SA 4.0 license.

Each release is recorded in the version history. A minor version adds or corrects content without changing the structure; a major version changes the structure or the reference scenario. Statements that depend on an external standard, framework or regulation name it and its version, so that they can be rechecked when it changes. Regulations cited in this handbook, such as the EU AI Act and the Corporate Sustainability Reporting Directive, were amended during 2026; the text reflects the amendments in force in December 2026.

<a id="B_sec_authenticity_of_this_ed_f96d9d071a"></a>

#### Authenticity of This Edition

Every file of a released edition (PDF, Word, EPUB, Markdown, the HTML and source archives and their checksums) carries an origin seal: a build-provenance attestation that GitHub records when the release workflow builds the file from the repository’s commit. The seal shows that the file came from the book’s repository and has not been changed since. To check a downloaded file, run `gh attestation verify book.pdf --repo cesarcastrocuba/handbook-enterprise-architecture` with the GitHub CLI; the checksums in `SHA256SUMS.txt` check the bytes without it. The seal proves origin and integrity; it is not a legal signature and does not restrict copying, which the licence below allows.

<a id="B_sec_license_and_usage_notic_7443dd232c"></a>

#### License and Usage Notice

© 2026 Franz César Castro Cuba. This work is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0): it may be shared and adapted, including commercially, provided that appropriate credit is given and adaptations are distributed under the same license. License text: creativecommons.org/licenses/by-sa/4.0. Code samples and build scripts in the repository are licensed under the MIT License.

This handbook is a professional reference, not legal, regulatory, financial or contractual advice. Numeric targets and examples are illustrative. Standards, frameworks, bodies of knowledge and product names cited are the property of their respective owners and appear only as labelled examples. TOGAF and ArchiMate are registered trademarks of The Open Group; COBIT is a trademark of ISACA; ITIL is a registered trademark of PeopleCert; SAFe is a registered trademark of Scaled Agile, Inc.

---

[Contents](../../README.md) · [Introduction](introduction.md) →
