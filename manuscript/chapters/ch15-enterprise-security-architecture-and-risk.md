← [14. Cloud and Platform Strategy](ch14-cloud-and-platform-strategy.md) · [Contents](../../README.md) · [16. Gap Analysis, Roadmaps and Transition Architectures](ch16-gap-analysis-roadmaps-and-transition-architectures.md) →

<a id="sec-enterprise-security-risk"></a>

# 15. Enterprise Security Architecture and Risk

Security at enterprise level is not the sum of secure solutions. It is a set of enterprise decisions: which risks the enterprise accepts, which security services it provides to every solution, how it controls access across thousands of identities, how it shows compliance with many overlapping obligations and how it keeps important business services running through disruption. Enterprise architecture contributes the structure — the models, mappings and roadmaps — that connects these decisions to the business and to the technology estate. This chapter explains security architecture frameworks, the link between enterprise risk management and architecture, zero trust as an enterprise strategy, identity as an enterprise capability, control frameworks and compliance mapping, and operational resilience. It closes Part III. The security of individual solutions and of code is covered in the companion books.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Security investment is driven by the latest incident or audit finding rather than by risk.
> - The enterprise must comply with several overlapping standards and regulations.
> - Remote work, cloud and partners have made the network perimeter meaningless.
> - Identities for employees, customers, partners and machines are managed in separate silos.
> - A regulator asks how important business services would continue through severe disruption.

> [!TIP]
>
> ### Key Takeaway
>
> Derive security from business risk, provide it as shared enterprise services and platforms, control access by identity and context rather than by network location, map every obligation to one common set of controls with automated evidence, and design important business services to stay within their impact tolerances.

<a id="sec-sabsa"></a>

## 15.1 Security Architecture Frameworks: SABSA

Security architecture frameworks give structure to the design of enterprise security, connecting business requirements to the security services and mechanisms that meet them. SABSA is the most widely used framework built specifically for this purpose. <a href="#fig-15-1">Figure 15.1</a> shows the layers of the SABSA architecture.



<a id="fig-15-1"></a>

![The layers of the SABSA architecture](../../assets/diagrams/rendered/ch15-sabsa.png)

*Figure 15.1: The layers of the SABSA architecture*



<a id="sec_15_1_1"></a>

### 15.1.1 The SABSA Framework

**Definition.** SABSA (Sherwood Applied Business Security Architecture), described by John Sherwood, Andrew Clark and David Lynas in *Enterprise Security Architecture: A Business-Driven Approach*, is a framework and method for developing risk-driven security architectures that trace every security mechanism to a business requirement.

**Purpose.** SABSA ensures that security investment serves the business and that each control can be justified by the risk it treats.

**What it includes.** A matrix of six layers — contextual, conceptual, logical, physical, component and service management — against six questions: what, why, how, who, where and when. A lifecycle of strategy and planning, design, implementation, and management and measurement. Traceability from business drivers through to components and back.

**Why it is needed.** Security architectures built from product catalogues or control lists can be complete and still miss what the business needs to protect. SABSA starts from the business.

<a id="sec_15_1_2"></a>

### 15.1.2 Business Attributes Profiling

**Definition.** Business attributes profiling, a core SABSA technique, describes what the business needs from its systems as a set of attributes — such as available, confidential, accurate, auditable or compliant — each with a definition and a measurable target.

**Purpose.** It gives security architects a business-language specification of requirements that can be traced to controls and measured.

**What it includes.** A taxonomy of attributes grouped into categories such as user, management, operational, risk management, legal and regulatory, technical strategy and business strategy attributes. A profile per business service or domain that selects and prioritizes attributes. Metrics and targets for each selected attribute.

**Why it is needed.** “Make it secure” cannot be designed or tested. A profile that says the order service must be available 99.9% of the time, protect cardholder data and keep auditable records of price changes can.

<a id="sec_15_1_3"></a>

### 15.1.3 Integrating Security with the Enterprise Architecture Framework

**Definition.** Integration means using one repository, one metamodel and one set of viewpoints for security and enterprise architecture, with security concerns as a cross-cutting dimension rather than a separate architecture.

**Purpose.** It avoids a parallel security architecture that describes the same applications and data in different terms.

**What it includes.** Security attributes and classifications as attributes of repository elements (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>). Security viewpoints, such as trust boundaries and data flows of classified data. The <span data-source="togaf-10-fundamental-content">TOGAF</span> Series Guide on security architecture, which maps security concerns to the ADM phases (<a href="ch03-enterprise-architecture-frameworks.md#sec-enterprise-architecture-frameworks">Chapter 3</a>). Joint review of target states and roadmaps by enterprise and security architects.

**Why it is needed.** When security architects maintain their own diagrams and inventories, the two architectures diverge, and security reviews start from information that is out of date.

<a id="sec_15_1_4"></a>

### 15.1.4 Security Services as Enterprise Capabilities

**Definition.** Enterprise security services are the reusable security capabilities the enterprise provides to every solution: identity and access, key and secrets management, logging and detection, vulnerability management, data protection and secure connectivity.

**Purpose.** Providing them centrally, through platforms and paved roads (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>), makes good security the default and frees solution teams from rebuilding it.

**What it includes.** A catalogue of security services with owners, service levels and integration patterns. Logical services from the SABSA logical layer mapped to physical mechanisms and components. Inclusion in landing zones and developer platforms (<a href="ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a>). Measures of adoption.

**Why it is needed.** Every team implementing its own logging, encryption and access control produces inconsistent and often weak results. Shared services raise the floor.

<a id="sec_15_1_5"></a>

### 15.1.5 Security Architecture Roles

**Definition.** Security architecture roles divide responsibility between enterprise security architects, who set direction and shared services, and solution and software architects, who apply them in designs.

**Purpose.** Clear roles let security expertise scale across many teams.

**What it includes.** Enterprise security architects within or closely linked to the architecture practice (<a href="ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">Chapter 2</a>). Security champions in product teams. Security reviews proportionate to risk, integrated with architecture reviews (<a href="ch18-enterprise-architecture-governance.md#sec-ea-governance">Chapter 18</a>). Threat modelling as a shared practice, as described by Izar Tarandach and Matthew Coles in *Threat Modeling: A Practical Guide for Development Teams*.

**Why it is needed.** A central security team that reviews every design becomes a bottleneck, and one that reviews none leaves teams without guidance. Distributed roles with central direction scale.

**Example.** The reference retailer used SABSA’s business attributes profiling for its six important business services. The profile for online ordering selected availability, integrity of orders and prices, confidentiality of customer and payment data, and auditability, each with a target. Its security services catalogue listed eight shared services, all provided through the landing zone and developer platform.

> [!WARNING]
>
> ### Common Pitfall
>
> A security architecture made of products. The architecture is a diagram of security tools — firewalls, endpoint protection, a security information and event management system — with no link to what the business needs to protect. Start from business attributes and risks, and place tools where they serve them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to structure security architecture.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | SABSA integrated with the EA repository | Mature practice; regulated sector | Traceable, business-driven; requires trained architects |
> | Control-framework-driven (for example NIST CSF) | Compliance is the main driver | Recognized by auditors; may lack business traceability |
> | Threat-driven, solution by solution | Small enterprise; few shared services | Practical; inconsistent at enterprise level |

<a id="sec-enterprise-risk-management"></a>

## 15.2 Enterprise Risk Management and Architecture

Enterprise risk management (ERM) is how the enterprise identifies, assesses and treats the risks that could affect its objectives. Architecture contributes in two directions: it provides the structure that shows where risks sit, and it is itself a major means of treating them. <a href="#fig-15-2">Figure 15.2</a> traces the path from risk appetite to architecture treatment.



<a id="fig-15-2"></a>

![From risk appetite to architecture treatment](../../assets/diagrams/rendered/ch15-risk.png)

*Figure 15.2: From risk appetite to architecture treatment*



<a id="sec_15_2_1"></a>

### 15.2.1 ISO 31000 and Risk Management Basics

**Definition.** <span data-source="iso-31000">ISO 31000:2018</span> provides principles, a framework and a process for managing risk in any organization: establishing scope and context, identifying, analysing and evaluating risks, treating them, and monitoring, reviewing, communicating and recording.

**Purpose.** It gives a common language and process for risk across the enterprise, including technology and information risks.

**What it includes.** Principles such as integration, structure, customization and continual improvement. A framework of leadership and commitment, integration, design, implementation, evaluation and improvement. The risk process. Related standards such as ISO/IEC 27005 for information security risk.

**Why it is needed.** Technology risks managed in a separate language from business risks do not reach the board in a form it can compare with other risks.

<a id="sec_15_2_2"></a>

### 15.2.2 Risk Appetite and Tolerances

**Definition.** Risk appetite is the amount and type of risk the enterprise is willing to pursue or retain to achieve its objectives, and tolerances are the measurable limits that express it.

**Purpose.** Appetite and tolerances let architects and risk owners decide which risks to treat, which to accept and how much to invest.

**What it includes.** Board-approved appetite statements for categories such as cyber, technology resilience, data protection and third-party risk. Measurable tolerances, such as maximum acceptable downtime for important business services or maximum time to patch critical vulnerabilities. Escalation when a risk exceeds tolerance.

**Why it is needed.** Without stated appetite, every security investment is debated from first principles, and decisions depend on who argues most forcefully.

<a id="sec_15_2_3"></a>

### 15.2.3 Architecture Views of Risk

**Definition.** Architecture views of risk link risks in the enterprise risk register to the capabilities, business services, applications, data and suppliers in the repository.

**Purpose.** They show where risks concentrate, which business services they threaten and how a change in the architecture alters the risk profile.

**What it includes.** Risk attributes on repository elements: criticality, data classification, vulnerabilities, technology support status and supplier risk. Heat maps of risk by capability or business service. Aggregations, such as all important business services depending on an unsupported technology. Before-and-after risk views for roadmap options.

**Why it is needed.** Risk registers list risks; they do not show how risks combine through dependencies. Architecture views reveal compound risks, such as several critical services relying on one supplier.

<a id="sec_15_2_4"></a>

### 15.2.4 Architecture as Risk Treatment

**Definition.** Architecture as risk treatment uses architecture decisions — redundancy, segmentation, simplification, replacement, standardization — to reduce risks to within tolerance.

**Purpose.** Many of the most effective risk treatments are architectural, and they are more durable than procedural controls.

**What it includes.** Risk reduction as an explicit benefit in business cases (<a href="ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>). Roadmap items whose main purpose is risk reduction, such as retiring unsupported technology or removing single points of failure. Recording of residual risk after treatment, accepted by the risk owner.

**Why it is needed.** Procedural controls added to weak architectures are expensive and fragile. Changing the architecture often removes the risk instead of managing it.

<a id="sec_15_2_5"></a>

### 15.2.5 Third-Party and Supply Chain Risk

**Definition.** Third-party risk is the exposure created by dependence on suppliers, service providers and their own suppliers, including cloud providers, SaaS vendors and software components.

**Purpose.** Most enterprises now depend on hundreds of third parties for critical functions, and regulators expect this dependence to be managed.

**What it includes.** A supplier inventory linked to applications and business services (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>). Tiering by criticality. Due diligence and contract requirements for security, resilience, audit and exit. Monitoring of supplier incidents and changes. Concentration analysis (<a href="ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a>). The software supply chain controls of <a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>.

**Why it is needed.** A supplier’s breach or outage is the enterprise’s problem in the eyes of its customers and regulators. Architecture shows which suppliers matter most and why.

**Example.** The reference retailer’s board approved risk appetite statements for cyber, technology resilience and third-party risk. The architecture practice linked the 61 technology risks in the enterprise risk register to repository elements, which showed that three of the top ten risks concerned the ERP and its interfaces and that two critical suppliers supported four important business services each.

> [!WARNING]
>
> ### Common Pitfall
>
> Technology risk registers disconnected from the enterprise model. Risks are described in prose — “legacy systems may fail” — and cannot be traced to the services they threaten or to the roadmap items that treat them. Link each risk to repository elements and to its treatment.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to treat a significant technology risk.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Architectural change | Risk is structural and long-lived | Durable reduction; investment and time |
> | Additional controls | Architecture change not feasible soon | Faster; ongoing cost and residual weakness |
> | Formal acceptance within appetite | Risk within tolerance or treatment cost disproportionate | No cost now; must be reviewed and reported |

<a id="sec-zero-trust"></a>

## 15.3 Zero Trust as an Enterprise Strategy

Zero trust replaces the assumption that anything inside the network is trustworthy with continuous verification of every access request based on identity, device and context. At enterprise level, it is a multi-year strategy that touches identity, networks, devices, applications and data. <a href="#fig-15-3">Figure 15.3</a> shows the zero trust pillars and the policy decision.



<a id="fig-15-3"></a>

![Zero trust pillars and the policy decision](../../assets/diagrams/rendered/ch15-zero-trust.png)

*Figure 15.3: Zero trust pillars and the policy decision*



<a id="sec_15_3_1"></a>

### 15.3.1 Zero Trust Principles

**Definition.** Zero trust, as defined in NIST Special Publication 800-207, is a set of principles in which no implicit trust is granted to assets or users based on their network location or ownership; authentication and authorization are performed for each session before access to a resource.

**Purpose.** It addresses a world in which users, devices, applications and data are spread across offices, homes, stores, clouds and partners, and the network perimeter no longer marks the boundary of trust.

**What it includes.** Per-request access decisions using identity, device health and context. Least privilege. Assuming breach and limiting the blast radius. Continuous monitoring. A policy decision point and enforcement points close to resources. Razi Rais and colleagues’ *Zero Trust Networks* describes the architectural patterns in detail.

**Why it is needed.** Most serious breaches involve attackers moving laterally after an initial compromise. Zero trust limits that movement.

<a id="sec_15_3_2"></a>

### 15.3.2 Maturity Models and Pillars

**Definition.** Zero trust maturity models, such as the Cybersecurity and Infrastructure Security Agency’s <span data-source="cisa-zero-trust-maturity-model-2">Zero Trust Maturity Model</span>, describe progress across pillars — identity, devices, networks, applications and workloads, and data — and stages from traditional to optimal.

**Purpose.** They help the enterprise assess its starting point and plan progress pillar by pillar.

**What it includes.** An assessment of each pillar’s current stage. Cross-cutting capabilities: visibility and analytics, automation and orchestration, and governance. Target stages by date. Links to the roadmap.

**Why it is needed.** Zero trust is too broad to implement at once. A maturity model turns it into a sequence of achievable steps with visible progress.

<a id="sec_15_3_3"></a>

### 15.3.3 Planning the Zero Trust Journey

**Definition.** A zero trust roadmap sequences changes across pillars, starting with those that reduce the most risk for the least disruption.

**Purpose.** It makes zero trust a managed programme rather than a slogan.

**What it includes.** Typical early steps: strong authentication for all users, especially privileged ones; device health checks for access to sensitive applications; replacing network-level remote access with application-level access. Later steps: segmentation of workloads, workload identity, data-centric protection. Prioritization by the important business services and sensitive data in the repository.

**Why it is needed.** Zero trust initiatives that start with large network redesigns stall. Those that start with identity and remote access show value quickly.

<a id="sec_15_3_4"></a>

### 15.3.4 Zero Trust for Operational Sites

**Definition.** Zero trust for operational sites applies the principles to stores, warehouses and other sites with shared devices, operational technology and intermittent connectivity.

**Purpose.** Sites often have the weakest controls and the most devices, and they are frequent entry points for attackers.

**What it includes.** Device identity and health for shared devices, such as point-of-sale terminals and handheld scanners. Segmentation of payment systems, operational technology and guest networks. Local enforcement that continues when connections to central services fail. Standard site profiles (<a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>).

**Why it is needed.** Applying zero trust only to office users and cloud workloads leaves the largest attack surface untouched.

<a id="sec_15_3_5"></a>

### 15.3.5 Measuring Zero Trust Progress

**Definition.** Zero trust measures track the adoption of controls across pillars and their effect on risk.

**Purpose.** They show the board and regulators whether the strategy is reducing exposure.

**What it includes.** Share of users with phishing-resistant authentication. Share of applications behind identity-aware access. Share of devices with health attestation. Number of flat network segments remaining. Mean time to detect and contain lateral movement in exercises.

**Why it is needed.** Zero trust programmes run for years; without measures, they lose momentum and funding.

**Example.** The reference retailer assessed its pillars against the maturity model and found identity and networks at the traditional stage. The first two years of its roadmap introduced phishing-resistant authentication for all employees, replaced the virtual private network with application-level access for office staff and segmented payment terminals in the stores from all other store systems. The segmentation covered 180 stores, then 220 after the acquired stores joined in 2026.

> [!WARNING]
>
> ### Common Pitfall
>
> Buying zero trust as a product. A vendor’s product is installed and declared to be zero trust, while identities, devices and data remain unmanaged. Treat zero trust as an architecture strategy across pillars, in which products are components.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where to start the zero trust journey.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Identity and remote access first | Most enterprises | Fast risk reduction; network changes deferred |
> | Segmentation of critical systems first | High-value systems exposed on flat networks | Limits blast radius; complex network work |
> | Data-centric protection first | Data loss is the main risk | Protects data wherever it goes; classification effort |

<a id="sec-identity-capability"></a>

## 15.4 Identity as an Enterprise Capability

Identity is the foundation of zero trust, of access control and of customer experience. At enterprise level, it must be treated as one capability covering employees, customers, partners and machines, with shared services, governance and data. <a href="#fig-15-4">Figure 15.4</a> shows the identity populations and the enterprise identity capability.



<a id="fig-15-4"></a>

![Identity populations and the enterprise identity capability](../../assets/diagrams/rendered/ch15-identity.png)

*Figure 15.4: Identity populations and the enterprise identity capability*



<a id="sec_15_4_1"></a>

### 15.4.1 Identity Populations

**Definition.** Identity populations are the distinct groups whose identities the enterprise manages: workforce, customers, partners and machines, including services, workloads and software agents.

**Purpose.** Each population has different requirements, volumes and risks, and the architecture must serve each while sharing what can be shared.

**What it includes.** Workforce identity: lifecycle from hire to leave, roles and privileged access. Customer identity: registration, consent, social login, account recovery and fraud prevention at large scale. Partner identity: federation with partner organizations and delegated administration. Machine identity: credentials for services and workloads, certificates and keys, increasingly the largest population.

**Why it is needed.** Enterprises that manage populations in separate, unconnected systems duplicate effort and leave gaps, such as former employees who keep partner portal access.

<a id="sec_15_4_2"></a>

### 15.4.2 Identity Lifecycle and Governance

**Definition.** Identity governance manages the lifecycle of identities and their entitlements — joiners, movers and leavers — and periodically verifies that access remains appropriate.

**Purpose.** It ensures that people and systems have the access they need and no more, which is the basis of least privilege.

**What it includes.** Authoritative sources for identity data, such as the human resources system for employees. Automated provisioning and deprovisioning. Role models and access requests with approvals. Periodic access reviews. Privileged access management with just-in-time elevation. Separation of duties rules for sensitive processes, such as price changes and refunds.

**Why it is needed.** Excess access accumulates silently as people change roles. Governance removes it before it is abused.

<a id="sec_15_4_3"></a>

### 15.4.3 Authentication and Authorization Services

**Definition.** Enterprise authentication and authorization services verify identities and decide access for applications through shared, standards-based services.

**Purpose.** Shared services give consistent security and user experience and let applications delegate these functions instead of building them.

**What it includes.** Single sign-on using standard protocols such as OpenID Connect and SAML. Phishing-resistant multi-factor authentication. Centralized policy for coarse-grained authorization, with fine-grained decisions in applications or policy engines. Token and session standards. Integration patterns published as paved roads.

**Why it is needed.** Applications with their own login and access logic are inconsistent, hard to audit and frequently vulnerable.

<a id="sec_15_4_4"></a>

### 15.4.4 Customer Identity

**Definition.** Customer identity and access management (CIAM) provides registration, authentication, profile, consent and preference management for customers across channels.

**Purpose.** It supports both security and the consistent customer experience of omnichannel strategies: one identity recognized in the app, the web, the store and the call centre.

**What it includes.** One customer identity across channels, linked to the customer master data registry (<a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>). Consent and preference management as shared services. Account protection against takeover. Privacy controls and data subject rights. Scalability for peaks.

**Why it is needed.** Separate customer accounts per channel frustrate customers and fragment data. Customer identity is a business capability, not only a security one.

<a id="sec_15_4_5"></a>

### 15.4.5 Machine and Workload Identity

**Definition.** Machine and workload identity gives services, workloads, devices and software agents verifiable identities with short-lived credentials, instead of shared secrets embedded in code or configuration.

**Purpose.** It extends zero trust to service-to-service communication and reduces the risk of leaked credentials.

**What it includes.** Workload identity provided by platforms, such as cloud workload identities and service mesh certificates. Secrets management for remaining secrets, with rotation. Device identity for store and warehouse devices. Identity for AI agents acting on behalf of users, with scoped, auditable permissions (<a href="ch22-enterprise-ai-strategy-and-governance.md#sec-enterprise-ai">Chapter 22</a>).

**Why it is needed.** Long-lived credentials in code and configuration are among the most common causes of cloud breaches. Machine identities with short-lived credentials remove them.

**Example.** The reference retailer consolidated three workforce directories into one after the acquisition, introduced quarterly access reviews for the 23 important-service applications and moved customers to a single identity across web, app and loyalty, linked to the customer registry of <a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>. Workload identities replaced shared database passwords in the paved roads of <a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>.

> [!WARNING]
>
> ### Common Pitfall
>
> Treating identity as an infrastructure tool. The directory is owned by infrastructure, customer identity by marketing and machine identity by nobody, and no one sees the whole. Manage identity as one enterprise capability with an owner and a roadmap.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to organize identity services.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One identity platform with separate tenants per population | Most enterprises | Shared governance and skills; isolation between populations |
> | Separate platforms per population, common governance | Very different scale or regulatory needs | Fit per population; integration effort |
> | Application-managed identities | Not recommended beyond legacy cases | No central effort; inconsistent and risky |

Identity and authentication design for a solution, including protocols and token handling, is covered in the [*Solutions Architecture Handbook*, Section 13.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_2).

<a id="sec-control-frameworks"></a>

## 15.5 Control Frameworks and Compliance Mapping

Enterprises face many overlapping security and compliance obligations: international standards, national regulations, sector rules and customer contracts. Mapping them to one common set of controls, with automated evidence, is how architecture keeps compliance manageable. <a href="#fig-15-5">Figure 15.5</a> shows the obligations mapped to common controls and evidence.



<a id="fig-15-5"></a>

![Obligations mapped to common controls and evidence](../../assets/diagrams/rendered/ch15-controls.png)

*Figure 15.5: Obligations mapped to common controls and evidence*



<a id="sec_15_5_1"></a>

### 15.5.1 Main Security Control Frameworks

**Definition.** Security control frameworks are published sets of security outcomes or controls against which organizations design and assess their security programmes.

**Purpose.** They provide recognized structures for security management and a shared language with auditors, customers and regulators.

**What it includes.** The <span data-source="nist-csf-2">NIST Cybersecurity Framework 2.0</span> (2024), with six functions: govern, identify, protect, detect, respond and recover. <span data-source="iso-iec-27001">ISO/IEC 27001:2022</span>, which specifies an information security management system, and its Annex A of 93 controls in four themes: organizational, people, physical and technological. The CIS Critical Security Controls as a prioritized set of technical safeguards. Sector standards such as the Payment Card Industry Data Security Standard (PCI DSS) version 4.0 for card data.

The main frameworks differ in purpose and structure, which is why a common control framework maps them to one catalogue.

<a id="tbl-15-1"></a>



Table 15.1: Security frameworks compared

| Framework | Publisher | Structure | Typical use |
|:---|:---|:---|:---|
| NIST Cybersecurity Framework 2.0 (2024) | NIST | Six functions: govern, identify, protect, detect, respond, recover | Board-level outcomes and maturity profiles |
| ISO/IEC 27001:2022 | ISO and IEC | Management system requirements and Annex A of 93 controls in four themes | Certifiable information security management |
| CIS Critical Security Controls | Center for Internet Security | Prioritized technical safeguards | Sequencing technical controls |
| PCI DSS version 4.0 | PCI Security Standards Council | Requirements for environments that handle card data | Card payment scope, such as store terminals |



**Why it is needed.** Most enterprises must align with several of these at once. Knowing their structure lets architects design controls that satisfy many at the same time.

<a id="sec_15_5_2"></a>

### 15.5.2 The Common Control Framework

**Definition.** A common control framework is the enterprise’s own set of controls, each mapped to the requirements of every obligation it satisfies, so that one control implementation serves many standards.

**Purpose.** It avoids implementing and evidencing the same control separately for each standard.

**What it includes.** A control catalogue with owners and implementation descriptions. Mappings from each control to the clauses of every applicable framework, regulation and contract. Links from controls to the guardrails, platforms and processes that implement them, and to the repository elements in scope. Published mappings between frameworks as a starting point.

**Why it is needed.** Without a common framework, each audit generates its own evidence requests, and teams answer the same questions many times.

<a id="sec_15_5_3"></a>

### 15.5.3 Scoping and Segmentation

**Definition.** Scoping determines which systems, data and processes each obligation applies to; segmentation designs the architecture to keep that scope as small as possible.

**Purpose.** Smaller scope means fewer systems that must meet the strictest controls, lower cost and lower risk.

**What it includes.** Data classification and flows from the repository to identify where regulated data is stored, processed and transmitted. Architectural measures that reduce scope, such as tokenization of payment cards, isolation of regulated workloads and outsourcing to certified providers. Scope views maintained in the repository.

**Why it is needed.** An unsegmented architecture puts the whole estate in scope of the strictest obligation. Good architecture is the cheapest compliance control.

<a id="sec_15_5_4"></a>

### 15.5.4 Continuous Compliance and Evidence

**Definition.** Continuous compliance collects evidence of control operation automatically and continuously from platforms, guardrails and tools, rather than through periodic manual collection.

**Purpose.** It reduces audit effort, finds control failures as they occur and gives management a current view of compliance.

**What it includes.** Evidence sources: policy-as-code evaluations (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>), cloud configuration scans, identity governance reports, vulnerability management data and change records. Dashboards by control and obligation. Alerts when a control fails. Retention of evidence for audit.

**Why it is needed.** Point-in-time audits show that controls worked on the day of the audit. Continuous evidence shows that they work every day.

<a id="sec_15_5_5"></a>

### 15.5.5 The Regulatory Landscape at Enterprise Level

**Definition.** The regulatory landscape is the set of laws and regulations that impose security, resilience and data obligations on the enterprise, which vary by jurisdiction and sector.

**Purpose.** Enterprise architecture maintains the view of which obligations apply to which parts of the estate and how they change over time.

**What it includes.** A register of applicable regulations, such as data protection laws, network and information security rules, sector-specific resilience regulations and product security regulations, linked to controls and repository elements. A watch process with the legal and compliance functions (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>). Impact analyses for new regulations.

**Why it is needed.** New regulations often have architectural consequences — for incident reporting, third-party management or resilience testing — that take years to implement. Early analysis provides the lead time.

**Example.** The reference retailer’s common control framework had 142 controls mapped to <span data-source="iso-iec-27001">ISO/IEC 27001</span>, PCI DSS, the applicable data protection laws and <span data-source="eu-directive-2022-2555">NIS2</span>. Tokenization of card data at the payment provider kept the order services out of most PCI DSS scope, which was limited to the payment terminals in stores and the tokenization interface. Evidence for 61% of controls was collected automatically.

> [!WARNING]
>
> ### Common Pitfall
>
> One compliance programme per standard. Separate teams prepare for each audit with their own spreadsheets and evidence, and engineering teams answer the same questions repeatedly. Build one common control framework and map every standard to it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the anchor for the common control framework.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | <span data-source="iso-iec-27001">ISO/IEC 27001</span> Annex A | Certification is required or valued | Recognized internationally; management system overhead |
> | <span data-source="nist-csf-2">NIST CSF 2.0</span> | Outcome-oriented programme; board reporting | Clear structure for governance; less prescriptive |
> | Sector framework (for example PCI DSS) | One dominant sector obligation | Direct compliance; may not cover the wider estate |

The regulatory and compliance landscape from the solution perspective is summarized in the [*Solutions Architecture Handbook*, Section 8.4](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch08-architecture-frameworks-methods-and-standards.md#sec_8_4).

<a id="sec-operational-resilience"></a>

## 15.6 Operational Resilience and Continuity

Operational resilience is the ability of the enterprise to prevent, adapt to, respond to, recover from and learn from operational disruption, keeping important business services within tolerable limits. It combines business continuity, disaster recovery, cyber resilience and third-party management, and it is increasingly a regulatory obligation. <a href="#fig-15-6">Figure 15.6</a> shows the operational resilience cycle.



<a id="fig-15-6"></a>

![The operational resilience cycle](../../assets/diagrams/rendered/ch15-resilience.png)

*Figure 15.6: The operational resilience cycle*



<a id="sec_15_6_1"></a>

### 15.6.1 Important Business Services and Impact Tolerances

**Definition.** Important business services are the services the enterprise provides to customers or the market whose disruption would cause intolerable harm; impact tolerances are the maximum levels of disruption, such as duration or volume, that each service may suffer.

**Purpose.** They shift resilience from systems to services: the question becomes whether customers can still be served, not whether a server is running.

**What it includes.** A list of important business services agreed by the board. For each, an impact tolerance expressed as maximum disruption time or data loss, and the harm it prevents. Links to the value streams and capabilities that deliver the service (Chapters <a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">8</a> and <a href="ch09-value-streams-processes-and-organization.md#sec-value-streams-processes-organization">9</a>). Regular review.

**Why it is needed.** Recovery targets set per system rarely add up to an acceptable outcome for the customer. Service-level tolerances provide the business target that system designs must meet.

<a id="sec_15_6_2"></a>

### 15.6.2 Mapping Service Dependencies

**Definition.** Dependency mapping identifies the people, processes, information, technology, facilities and suppliers each important business service depends on.

**Purpose.** It reveals single points of failure and concentration risks that threaten tolerances.

**What it includes.** Mapping from each service to value stream stages, processes, applications, interfaces, infrastructure, locations and suppliers, generated from the repository (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>). Views of shared dependencies across services. Identification of dependencies with no alternative.

**Why it is needed.** Resilience plans built without complete mapping fail on the dependency nobody knew about. The repository makes mapping repeatable and current.

<a id="sec_15_6_3"></a>

### 15.6.3 Business Continuity and Disaster Recovery

**Definition.** Business continuity management, specified in <span data-source="iso-22301">ISO 22301:2019</span>, plans how the enterprise continues critical activities during disruption; disaster recovery restores technology services after a failure.

**Purpose.** Together they provide the response capability that keeps services within tolerance when prevention fails.

**What it includes.** Business impact analysis with recovery time and recovery point objectives derived from impact tolerances. Continuity plans with manual workarounds, such as offline store sales. Disaster recovery designs using the resilience tiers of <a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>. Crisis management and communication. Regular exercises.

**Why it is needed.** Disruptions will happen. The difference between an incident and a crisis is whether a tested response exists.

<a id="sec_15_6_4"></a>

### 15.6.4 Scenario Testing

**Definition.** Scenario testing assesses whether important business services can remain within impact tolerances in severe but plausible scenarios, such as the loss of a data centre, a cloud region, a critical supplier or systems after a ransomware attack.

**Purpose.** It provides evidence, to the board and regulators, of the enterprise’s actual ability to stay within tolerance, and it identifies vulnerabilities to remediate.

**What it includes.** A scenario library covering technology, cyber, supplier, people and facility disruptions. Tabletop exercises and technical tests, including failover and restoration from backups. Recording of results against tolerances. Remediation plans placed on the roadmap (<a href="ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a>).

**Why it is needed.** Plans that have not been tested are assumptions. Scenario testing turns them into evidence and reveals the gaps that planning missed.

<a id="sec_15_6_5"></a>

### 15.6.5 Cyber Resilience and Recovery

**Definition.** Cyber resilience is the ability to continue and recover operations after a cyber attack, including attacks designed to destroy data and backups.

**Purpose.** Ransomware and destructive attacks can disable all systems at once, a scenario that traditional disaster recovery does not cover.

**What it includes.** Immutable and isolated backups. Clean-room recovery environments. Recovery sequences that restore identity, network and core services first. Tested restoration times for important services. Response playbooks shared with crisis management.

**Why it is needed.** Many enterprises discover during an attack that their backups are reachable by the attacker or take weeks to restore. Designing for cyber recovery addresses this before it is needed.

<a id="sec_15_6_6"></a>

### 15.6.6 Resilience Governance and Reporting

**Definition.** Resilience governance is the set of roles, forums and reports through which the board and senior management own important business services, approve impact tolerances and track whether the enterprise can stay within them.

**Purpose.** It turns resilience from a technical property of systems into an accountable business outcome, with a named owner for each important service and a regular, evidence-based view of the gaps.

**What it includes.** A named accountable executive for each important business service. A self-assessment document, refreshed at least yearly, that records the service maps, tolerances, scenario results and open vulnerabilities. A resilience forum that brings together service owners, the chief architect, the head of security and the risk function. Reporting that links each open vulnerability to a remediation initiative on the roadmap, with a date and an owner. Escalation rules for when a change, an acquisition or a supplier event moves a service outside its tolerance.

**Why it is needed.** Regulators increasingly expect boards to show that they understand and own resilience, not that IT has a disaster recovery plan. Without governance, scenario test findings sit in reports while investment goes elsewhere. The architecture practice contributes the service maps and the transition architectures that close the gaps; governance makes sure those gaps are funded and closed in order of risk rather than in order of convenience.

**Example.** The reference retailer’s board agreed six important business services: online ordering, store sales and payment, click and collect, customer refunds, store replenishment and supplier payment. Online ordering had an impact tolerance of four hours and store sales of two hours, supported by offline point-of-sale operation. The first scenario tests found nine vulnerabilities, including the seven important-service applications that ran only in one data centre (<a href="ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a>).

> [!WARNING]
>
> ### Common Pitfall
>
> Resilience as a disaster recovery document. Recovery plans exist per system, but nobody has tested whether the service as a whole recovers within tolerance. Map services end to end and test them against severe scenarios.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to meet an impact tolerance.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Technical redundancy (multi-zone, multi-region) | Short tolerance; technology is the main dependency | Fast recovery; ongoing cost |
> | Manual or degraded operation | Business can continue in reduced form | Lower cost; requires trained staff and procedures |
> | Alternative supplier or channel | Third-party dependency dominates | Reduces concentration; contract and integration cost |

<a id="sec-security-worked-example"></a>

## 15.7 Worked Example — Operational Resilience for Important Business Services

*In practice:* NIS2 continuity duties (Article 21) applied to the reference retailer as an important entity, because it provides an online marketplace. To meet them, the board chose to identify important business services and set an impact tolerance for each. The programme had two years to map dependencies, test against severe but plausible scenarios and remediate vulnerabilities. The chief architect, the chief information security officer and the head of risk were asked to lead the work jointly.

**Context and constraints.** The repository held the 150 applications, the interfaces and the hosting portfolio. The data centre exit (<a href="ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a>) and the ERP replacement were planned. The board had approved risk appetite statements. The team had no dedicated budget in the first year beyond existing roadmaps.

**Step 1 — Services and tolerances.** Workshops with business owners identified six important business services. Tolerances were set from customer harm: for example, four hours for online ordering and two hours for store sales.

**Step 2 — Mapping.** The layered resilience view (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>) traced each service through 23 applications, interfaces, infrastructure, locations and 17 suppliers.

**Step 3 — Scenarios.** Twelve severe but plausible scenarios were defined, including loss of the primary data centre, a cloud region outage, ransomware encrypting store systems, failure of the payment provider and loss of the main distribution centre.

**Step 4 — Testing.** Tabletop exercises covered all twelve scenarios; technical tests covered failover of the order services and restoration of store systems from isolated backups.

**Step 5 — Remediation.** Nine vulnerabilities were found and placed on the roadmap: the single data centre dependency of seven applications, the absence of a second payment provider, store systems without offline replenishment, and others.

**Alternatives considered.** Treating each application’s disaster recovery plan as sufficient was rejected, because the plans did not cover suppliers or manual workarounds. A full multi-region redesign of all 23 applications was also rejected as disproportionate; resilience tiers were assigned by service tolerance.

**Failure scenario.** In the ransomware tabletop, the team discovered that the backup system’s administrator accounts used the same directory as the store systems, so an attacker who compromised the directory could delete the backups. Backup administration was moved to a separate identity domain with immutable storage before the technical test.

**Outcome.** Within eighteen months, seven of the nine vulnerabilities were remediated, mainly through the first data centre exit wave and a second payment provider. A repeated test of online ordering recovered within the four-hour tolerance.

<a id="tbl-15-2"></a>



Table 15.2: Reference retailer security and resilience facts

| Fact | Value |
|:---|:---|
| Important business services | 6 (online ordering, store sales and payment, click and collect, customer refunds, store replenishment, supplier payment) |
| Impact tolerances | Online ordering 4 hours; store sales 2 hours (with offline POS) |
| Applications supporting important services | 23 |
| Suppliers mapped | 17 |
| Scenarios | 12 severe but plausible |
| Vulnerabilities found / remediated in 18 months | 9 / 7 |
| Technology risks linked to the repository | 61 |
| Common control framework | 142 controls; 61% with automated evidence |
| Shared security services | 8 |



> [!NOTE]
>
> ### Review Checklist — Enterprise Security Architecture and Risk
>
> - Security requirements are expressed as business attributes with measurable targets.
> - Security architecture uses the same repository and metamodel as enterprise architecture.
> - Shared security services are catalogued and provided through platforms and paved roads.
> - Risk appetite and tolerances are approved by the board and used in architecture decisions.
> - Technology risks are linked to repository elements and to their treatments.
> - Third-party dependencies are tiered and linked to business services.
> - A zero trust roadmap sequences changes across pillars with measured progress.
> - Operational sites are included in the zero trust strategy.
> - Workforce, customer, partner and machine identities are managed as one capability.
> - Access is governed through lifecycle automation, reviews and privileged access management.
> - A common control framework maps every obligation to shared controls.
> - Architecture minimizes compliance scope through segmentation and tokenization.
> - Evidence of control operation is collected automatically where possible.
> - Important business services have impact tolerances, dependency maps and scenario tests.
> - Backups and recovery are designed for destructive cyber attacks.

<a id="sec_15_8"></a>

## 15.8 Chapter Review

<a id="sec_15_8_1"></a>

### 15.8.1 Key Takeaways

- Enterprise security architecture structures controls from business attributes, for example with SABSA integrated into the EA repository.
- A significant technology risk is treated by architectural change, additional controls or formal acceptance within the risk appetite.
- Zero trust is an enterprise strategy delivered in steps, starting with identity, segmentation or data protection.
- Identity is an enterprise capability, with one governed platform for each population of users and workloads.
- A common control framework anchored on one standard maps once to many compliance obligations.
- Operational resilience sets an impact tolerance for each important business service and meets it with redundancy, degraded operation or an alternative supplier.

<a id="sec_15_8_2"></a>

### 15.8.2 Review Questions

1.  How can security architecture be structured, and what does SABSA add when integrated with the EA repository (<a href="#sec-sabsa">Section 15.1</a>)?
2.  When should a significant technology risk be treated by architectural change rather than additional controls or acceptance (<a href="#sec-enterprise-risk-management">Section 15.2</a>)?
3.  Where should a zero trust journey start, and what decides the order (<a href="#sec-zero-trust">Section 15.3</a>)?
4.  Which standard should anchor a common control framework, and how does one mapping serve several obligations (<a href="#sec-control-frameworks">Section 15.5</a>)?
5.  In the operational resilience example, why were application disaster recovery plans not enough, and what did the ransomware tabletop reveal about the backups (<a href="#sec-security-worked-example">Section 15.7</a>)?

<a id="sec_15_9"></a>

## 15.9 Further Reading

<!-- library:further-reading ch15 -->

- Sherwood, J., Clark, A. and Lynas, D. *Enterprise Security Architecture: A Business-Driven Approach*. CRC Press, 2005. The SABSA framework.
- National Institute of Standards and Technology. *The NIST Cybersecurity Framework (CSF) 2.0*. NIST CSWP 29, 2024. Govern, identify, protect, detect, respond and recover.
- Rose, S., Borchert, O., Mitchell, S. and Connelly, S. *Zero Trust Architecture*. NIST Special Publication 800-207. National Institute of Standards and Technology, 2020. Zero trust principles and deployment models.
- Cybersecurity and Infrastructure Security Agency. *Zero Trust Maturity Model*, Version 2.0, 2023.
- ISO/IEC 27001:2022. *Information Security, Cybersecurity and Privacy Protection — Information Security Management Systems — Requirements*. Information security management systems: requirements.
- ISO 31000:2018. *Risk Management — Guidelines*.
- ISO 22301:2019. *Security and Resilience — Business Continuity Management Systems — Requirements*, with Amendment 1:2024 (climate action changes). Business continuity management systems: requirements.
- Regulation (EU) 2022/2554 on digital operational resilience for the financial sector (DORA). An example of resilience regulation for financial entities and their ICT providers.
- Rais, R., Morillo, C., Gilman, E. and Barth, D. *Zero Trust Networks: Building Secure Systems in Untrusted Networks*, 2nd ed. O’Reilly, 2024. Designing networks and systems under zero trust.
- Tarandach, I. and Coles, M. J. *Threat Modeling: A Practical Guide for Development Teams*. O’Reilly, 2020. Threat modelling practice for development teams.
- The Open Group. *TOGAF Series Guide: Integrating Risk and Security within a TOGAF Enterprise Architecture*. Risk and security within the Architecture Development Method.

<!-- /library -->

- *Solutions Architecture Handbook*, [Chapter 13](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md): security architecture for a solution.
- *Software Architecture Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch18-secure-software-design.md): secure software design inside a system.
- This chapter in the security trilogy: *Security Architecture Handbook*, [Section 1.2, Security at Enterprise, Solution and Software Level](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch01-security-architecture-foundations.md#sec-security-three-levels).
- Section 15.1 in the security trilogy: *Security Architecture Handbook*, [Chapter 3, Security Frameworks and Reference Architectures](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks).
- Section 15.2 in the security trilogy: *Security Architecture Handbook*, [Chapter 4, Security Risk Engineering](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch04-security-risk-engineering.md#sec-security-risk-engineering) and [Chapter 19, Third-Party and Ecosystem Security](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem); *Secure Software Delivery Handbook*, [Section 11.3, Frameworks: SLSA, NIST SP 800-161 and SP 800-204D](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch11-software-supply-chain-threats.md#sec-supply-chain-frameworks).
- Section 15.4 in the security trilogy: *Security Architecture Handbook*, [Chapter 6, Identity Architecture](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch06-identity-architecture.md#sec-identity-architecture), [Chapter 8, Customer and Partner Identity](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch08-customer-and-partner-identity.md#sec-customer-partner-identity) and [Chapter 9, Workload and Machine Identity](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch09-workload-and-machine-identity.md#sec-workload-machine-identity).
- Section 15.5 in the security trilogy: *Security Architecture Handbook*, [Chapter 3, Security Frameworks and Reference Architectures](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks), [Section 5.3, Control Catalogues and Common Control Frameworks](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch05-security-requirements-and-control-design.md#sec-control-catalogues) and [Chapter 22, Security Governance, Compliance and Regulation](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation); *Secure Software Delivery Handbook*, [Chapter 20, Vulnerability Management for Software](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch20-vulnerability-management-for-software.md#sec-vulnerability-management) and [Section 22.1, Mapping Delivery Controls to Standards](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch22-compliance-and-assurance-for-delivery.md#sec-control-mapping); *Detection and Incident Response Handbook*, [Chapter 18, Regulatory Notification and Reporting](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch18-regulatory-notification.md#sec-regulatory-notification) and [Chapter 22, Measuring Detection and Response](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch22-measuring-detection-response.md#sec-measuring-detection-response).
- Section 15.6 in the security trilogy: *Security Architecture Handbook*, [Chapter 21, Cyber Resilience Architecture](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture); *Detection and Incident Response Handbook*, [Chapter 1, Detection and Response Foundations](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch01-detection-and-response-foundations.md#sec-detection-response-foundations), [Section 3.3, A Threat Profile for Retail](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch03-cyber-threat-intelligence.md#sec-cti-retail-threat-profile), [Section 4.1, Policy and Plan](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch04-incident-response-readiness.md#sec-ir-policy-plan), [Chapter 15, Containment, Eradication and Recovery](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery), [Chapter 16, Incident Playbooks](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch16-incident-playbooks.md#sec-incident-playbooks), [Chapter 17, Crisis Management and Communication](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch17-crisis-management-communication.md#sec-crisis-management) and [Chapter 20, Exercises and Adversary Emulation](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch20-exercises-adversary-emulation.md#sec-exercises-emulation).

---

← [14. Cloud and Platform Strategy](ch14-cloud-and-platform-strategy.md) · [Contents](../../README.md) · [16. Gap Analysis, Roadmaps and Transition Architectures](ch16-gap-analysis-roadmaps-and-transition-architectures.md) →
