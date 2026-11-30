---
date_created: 2026-11-29
date_modified: 2026-11-30
cf_last_run: 2026-11-30T01:35:36.590Z
cf_last_run_model: Perplexity sonar-pro
---

[openRSD - Create, Store and Share Rich Skill Descriptors (RSDs) | Edalex](https://www.edalex.com/openrsd/)

https://youtu.be/GKM39AQjDno?si=C-uf3tpSbGFpJV47

[roverwolf/rsd-respec: Rich Skill Descriptor Standards Implementation Recommendations](https://github.com/roverwolf/rsd-respec)


# Defining and Describing Rich Skill Descriptors

![Conceptual diagram showing a Rich Skill Descriptor connecting a skill statement, context, proficiency, evidence, taxonomy alignment, keywords, and labor-market applications](https://cdn.searchenginejournal.com/wp-content/uploads/2024/03/extending-your-schema-markup-from-rich-results-to-a-knowledge-graph-805-1440x810.png)

_Rich Skill Descriptors turn vague skill labels into structured, contextual records that people and machines can interpret._

A **Rich Skill Descriptor** (RSD) is a metadata package that defines a skill through its name, skill statement, category, contextual information, keywords, and related classification data. [^3oc0sj] RSDs are intended to be both human- and machine-readable, enabling skills to move across education, workforce, credentialing, and talent systems. [^3oc0sj] [^oddc5e] Their central purpose is to explain not only **which** skill a person has, but also how it is applied, at what level, and with what evidence. [^aj32p6] [^oddc5e]

```mermaid
flowchart TD
    S["Skill label"] --> D["Rich Skill Descriptor"]
    C["Context"] --> D
    P["Proficiency"] --> D
    E["Evidence"] --> D
    D --> T["Taxonomy alignment"]
    D --> J["Job and learning systems"]
    D --> A["AI interpretation"]
```

## Uses in Context

- **Skills taxonomies:** RSDs provide standardized, contextual definitions that allow skills taxonomies to be cross-walked and integrated across systems. [^3oc0sj]
- **Job descriptions:** Employers can tag job descriptions with RSDs to express required capabilities at competency and performance levels. [^oddc5e]
- **Digital credentials:** RSDs add structured metadata to credentials, including the skill, proficiency level, evidence base, and application context. [^aj32p6]
- **Learning pathways:** When RSDs connect skills to learning resources, knowledge graphs can help identify gaps and assemble personalized learning pathways. [^qg8f6i]
- **Talent search:** RSDs help AI systems distinguish between superficial keyword matches and demonstrated capability in a particular context. [^aj32p6] [^igum9i]
- **Skills literacy:** Rich descriptions help individuals articulate capabilities more precisely than broad labels such as “communication.” [^dk1yxh]

# History of Use

## Origins

- The available sources identify RSDs as an emerging component of open, interoperable skills infrastructure rather than as a long-established academic theory. The World Economic Forum defines them as “metadata package[s] that provide[] a standardized definition of a skill, including the context in which the skill is applied.” [^3oc0sj]
- The concept is associated with open skills standards and machine-readable workforce data, including the Open Skills Network, Open Skills Management Tooling, 1EdTech CASE, W3C-related tooling, and the Credential Transparency Description Language ecosystem. [^14q66b] [^qg8f6i]
- Current documentation presents RSDs primarily as a practical interoperability pattern: a common representation that can connect skill frameworks, credentials, job descriptions, learning outcomes, and labor-market data. [^3oc0sj] [^qg8f6i] [^oddc5e]

## Evolution

- **Early skills-framework phase:** Skills were commonly represented as short labels or taxonomy entries; newer RSD approaches expanded these into contextual metadata packages containing definitions, categories, keywords, and relationships. [^3oc0sj] [^dk1yxh]
- **Interoperability phase:** RSDs became associated with open-data systems designed to make skills portable across education and employment platforms. [^3oc0sj] [^14q66b] [^qg8f6i]
- **AI-mediated phase:** Recent applications emphasize machine interpretation, evidence, proficiency, and contextual matching so that AI can evaluate capability rather than simply count keyword occurrences. [^aj32p6] [^0q2b6v] [^igum9i]

# Best Real-World Examples

- [World Economic Forum Global Skills Taxonomy Adoption Toolkit](https://www3.weforum.org/docs/WEF_Global_Skills_Taxonomy_Adoption_Toolkit_2025.pdf) — defines RSDs as contextual, human- and machine-readable metadata packages for skills-taxonomy integration. [^3oc0sj]
- [Open Skills Network and Open Skills Management Tooling](https://www.1works.ai/bharat-works) — represents RSDs as open, structured skill metadata intended to support interoperability. [^14q66b]
- [Reach University Digital Credentials Playbook](https://reach.edu/hubfs/Digital%20Credentials%20Playbook%20Reach%20University.pdf?hsLang) — applies RSDs to employer requirements, job descriptions, competencies, and digital credentials. [^oddc5e]
- [Learner Studio Future Tech Stack](https://learnerstudio.org/wp-content/uploads/2025/10/Learner-Studio-The-Future-Tech-Stack-Reimagining-Requirements-for-Learner-Centered-Futures.pdf) — connects RSDs with knowledge graphs, learning resources, and personalized pathways. [^qg8f6i]
- [KIC Framework Builder](https://knowledgeinnovation.eu/2025/12/05/digcomp-3-0-meets-machine-readable-innovation-kics-framework-builder-bridges-the-gap/) — maps the European DigComp 3.0 framework to an RSD schema. [^rpnu57]
- [Blocksure Skills Database](https://www.blocksure.com.au/skills-database.html) — describes RSDs as quality-assured, human- and machine-readable skill records aligned with major standards. [^ah7h77]

# Case Studies

The **Reach University Digital Credentials Playbook** illustrates an employer-centered use of RSDs. In its example, an employer identifies industry standards and skill descriptors, revises a cybersecurity analyst job description, and tags the role with RSDs. [^oddc5e] The resulting description is intended to capture more than a job title: it expresses the relevant skills, competency levels, and contextual meaning in a searchable, machine-readable form. [^oddc5e] This shows how RSDs can translate employer language into data that learning and credential systems can use.

The **World Economic Forum skills-taxonomy toolkit** presents RSDs as an integration mechanism across otherwise different taxonomies. It describes RSDs as metadata packages that support cross-walking skills taxonomies and enable smoother integration across systems. [^3oc0sj] The significance is architectural: rather than forcing every organization to adopt one taxonomy, a shared descriptor format can preserve contextual information while linking equivalent or related skills.

The **Learner Studio model** extends RSDs into adaptive learning infrastructure. Its discussion connects rich metadata with knowledge graphs that link learning resources to the skills they develop, allowing systems to analyze learner gaps and assemble personalized pathways. [^qg8f6i] In this model, the descriptor becomes an active connection between a competency, evidence of learning, and the resources that can develop it, demonstrating how RSDs can support continuous movement between education and work. [^qg8f6i]


***

# Sources

[^3oc0sj]: [www3.weforum.org](https://www3.weforum.org/). [Global Skills Taxonomy Adoption Toolkit: Defining a Common Skills...](https://www3.weforum.org/docs/WEF_Global_Skills_Taxonomy_Adoption_Toolkit_2025.pdf). Updated: 2026, Nov 16. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^ah7h77]: [blocksure.com.au](https://www.blocksure.com.au/). [Skills Database & OSMT - Blocksure](https://www.blocksure.com.au/skills-database.html). Updated: 2026, Oct 10. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^aj32p6]: 2026, Feb 25. [linkedin.com](https://www.linkedin.com/). [Talent Sourcing Resurgence: Recruiters Seek Human Skills - LinkedIn](https://www.linkedin.com/posts/vanessaraath_something-unexpected-is-happening-in-2026-activity-7432308002671599617-RS97). Updated: 2026, Sep 15. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^rpnu57]: 2025, Dec 05. [knowledgeinnovation.eu](https://knowledgeinnovation.eu/). [DigComp 3.0 meets machine-readable innovation: KIC's ...](https://knowledgeinnovation.eu/2025/12/05/digcomp-3-0-meets-machine-readable-innovation-kics-framework-builder-bridges-the-gap/). Updated: 2026, Oct 11. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^14q66b]: [1works.ai](https://www.1works.ai/). [Bharat Works - 1Works](https://www.1works.ai/bharat-works). Updated: 2026, Oct 16. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^dk1yxh]: 2026, Mar 16. [xwendyp.substack.com](https://xwendyp.substack.com/). [The Next Literacy We Need: Skills Literacy - Lifelong Learning Edge](https://xwendyp.substack.com/p/the-next-literacy-we-need-skills). Updated: 2026, Jun 13. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^qg8f6i]: [learnerstudio.org](https://learnerstudio.org/). [\[PDF\] The Future Tech Stack: Reimagining Requirements for Learner ...](https://learnerstudio.org/wp-content/uploads/2025/10/Learner-Studio-The-Future-Tech-Stack-Reimagining-Requirements-for-Learner-Centered-Futures.pdf). Updated: 2026, Jul 15. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^0q2b6v]: 2026, Jun 18. [linkedin.com](https://www.linkedin.com/). [Training Packages Are Broken. It's Time to Build a Machine ...](https://www.linkedin.com/pulse/training-packages-broken-its-time-build-workforce-michael-staal-izfpc). Updated: 2026, Jul 16. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^oddc5e]: [reach.edu](https://reach.edu/). [A PROJECT LEADER'S PLAYBOOK](https://reach.edu/hubfs/Digital%20Credentials%20Playbook%20Reach%20University.pdf?hsLang). Updated: 2026, Oct 17. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^igum9i]: 2026, Mar 10. [linkedin.com](https://www.linkedin.com/). [AI in Job Search: Catching Up on the Latest Trends | Douglas ...](https://www.linkedin.com/posts/douglascollegecdp_navigating-the-world-of-ai-enabled-job-search-activity-7437195718127280130-yTNw). Updated: 2026, May 07. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
