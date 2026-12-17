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
| Version | 1.0.6 |
| Status | Released |
| Date | December 2026 |
| Language | English |
| License | Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) |
| Scope | The Enterprise Architect Role, Chapters <a href="../chapters/ch01-enterprise-architecture-foundations.md#sec-enterprise-architecture-foundations">1</a>–<a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainable-responsible-ea">23</a>, Conclusions, Appendices <a href="../appendices/appendix-a-worked-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-h-glossary.md#sec_app_h">H</a> and References |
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
| 1.0.1 | December 2026 | Correction: <a href="../chapters/ch08-business-capability-modelling.md#fig-8-3">Figure 8.3</a> and <a href="../appendices/appendix-c-reference-models-and-viewpoints.md#tbl-c-2">Table C.2</a> showed 13 level 1 capabilities while the text gives 12; Strategy Management and Enterprise Risk and Compliance are shown as one level 1 capability, Strategy, Risk and Compliance |
| 1.0.0 | December 2026 | First edition, approved by the author and maintainer after review of the pre-releases: the content of 0.1.0-rc.3 with Chapters <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-transformation-modernization">19</a> and <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainable-responsible-ea">23</a> expanded |
| 0.1.0-rc.3 | December 2026 | Pre-release for review: references to the *Software Architecture Handbook* point to its exact sections, the glossary link follows its Appendix I, and nine sections add references to the implementation in the *Solutions* and *Software Architecture Handbooks* |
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

<a id="B_sec_license_and_usage_notic_7443dd232c"></a>

#### License and Usage Notice

© 2026 Franz César Castro Cuba. This work is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0): it may be shared and adapted, including commercially, provided that appropriate credit is given and adaptations are distributed under the same license. License text: creativecommons.org/licenses/by-sa/4.0. Code samples and build scripts in the repository are licensed under the MIT License.

This handbook is a professional reference, not legal, regulatory, financial or contractual advice. Numeric targets and examples are illustrative. Standards, frameworks, bodies of knowledge and product names cited are the property of their respective owners and appear only as labelled examples. TOGAF and ArchiMate are registered trademarks of The Open Group; COBIT is a trademark of ISACA; ITIL is a registered trademark of PeopleCert; SAFe is a registered trademark of Scaled Agile, Inc.

---

[Contents](../../README.md) · [Introduction](introduction.md) →
