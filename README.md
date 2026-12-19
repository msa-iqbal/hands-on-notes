# Hands-On Notes

A practical knowledge base for **software development, engineering, DevOps, cloud, security, and everyday technical work**.

### 🖆 Table of Contents

| # | Category | Purpose | # | Category | Purpose |
|---:|---|---|---:|---|---|
| 00 | [Index](./docs/00-index/00-master.md) | Main index | 11 | [Architecture](./docs/11-architecture/README.md) | System design |
| 01 | [Core](./docs/01-core/README.md) | Fundamental concepts | 12 | [Algorithms](./docs/12-algorithms/README.md) | Logic and problem solving |
| 02 | [Languages](./docs/02-languages/README.md) | Programming languages | 13 | [Security](./docs/13-security/README.md) | Digital security |
| 03 | [Web](./docs/03-web/README.md) | Web technologies | 14 | [Tools](./docs/14-tools/README.md) | Developer tools |
| 04 | [Frontend](./docs/04-frontend/README.md) | User interfaces | 15 | [Mobile](./docs/15-mobile/README.md) | Mobile applications |
| 05 | [Backend](./docs/05-backend/README.md) | Server-side development | 16 | [Snippets](./docs/16-snippets/README.md) | Reusable code |
| 06 | [Database](./docs/06-database/README.md) | Data storage | 17 | [Recipes](./docs/17-recipes/README.md) | Practical how-to guides |
| 07 | [OS](./docs/07-os/README.md) | Operating systems | 18 | [Troubleshooting](./docs/18-troubleshooting/README.md) | Problem solving |
| 08 | [DevOps](./docs/08-devops/README.md) | Deployment and operations | 19 | [Reference](./docs/19-reference/README.md) | Quick references |
| 09 | [Cloud](./docs/09-cloud/README.md) | Cloud services | 20 | [Resources](./docs/20-resources/README.md) | Learning materials |
| 10 | [Engineering](./docs/10-engineering/README.md) | Software engineering practices | | | |

### 🖆 Master Index

**[Explore the Complete Repository Index →](./docs/00-index/00-master.md)**

The master index provides the complete directory structure, individual notes, and learning progress tracking.

### 🖆 Repository Structure

```mermaid
flowchart TB
    A(["<b>HANDS-ON-NOTES</b>"])

    A --> F
    A --> D
    A --> I
    A --> P
    A --> K

    subgraph F["<br/>FOUNDATIONS"]
        direction TB
        N00["Index"]
        N01["Core"]
        N02["Languages"]
        N12["Algorithms"]
    end

    subgraph D["<br/>SOFTWARE <br/>DEVELOPMENT"]
        direction TB
        N03["Web"]
        N04["Frontend"]
        N05["Backend"]
        N06["Database"]
        N15["Mobile"]
    end

    subgraph I["<br/>SYSTEMS & <br/>INFRASTRUCTURE"]
        direction TB
        N07["Operating Systems"]
        N08["DevOps"]
        N09["Cloud"]
        N13["Security"]
    end

    subgraph P["<br/>ENGINEERING & <br/>TOOLING"]
        direction TB
        N10["Engineering"]
        N11["Architecture"]
        N14["Tools"]
    end

    subgraph K["<br/>KNOWLEDGE & <br/>RESOURCES"]
        direction TB
        N16["Snippets"]
        N17["Recipes"]
        N18["Troubleshooting"]
        N19["Reference"]
        N20["Resources"]
    end

    F --> Z1
    D --> Z1
    I --> Z2
    P --> Z2
    K --> Z3

    Z1(["LEARN"])
    Z2(["BUILD"])
    Z3(["PRACTICE"])

    %% Node Classes
    classDef root fill:#0F172A,stroke:#64748B,color:#E0F2FE,stroke-width:1px
    classDef foundation fill:#172B3A,stroke:#38BDF8,color:#E0F2FE,stroke-width:1px
    classDef development fill:#202344,stroke:#818CF8,color:#E0E7FF,stroke-width:1px
    classDef infrastructure fill:#302719,stroke:#F59E0B,color:#FEF3C7,stroke-width:1px
    classDef engineering fill:#123038,stroke:#2DD4BF,color:#CCFBF1,stroke-width:1px
    classDef knowledge fill:#2B1D3B,stroke:#C084FC,color:#F3E8FF,stroke-width:1px
    classDef finish fill:#0F172A,stroke:#64748B,color:#E0F2FE,stroke-width:1px

    class A root
    class N00,N01,N02,N12 foundation
    class N03,N04,N05,N06,N15 development
    class N07,N08,N09,N13 infrastructure
    class N10,N11,N14 engineering
    class N16,N17,N18,N19,N20 knowledge
    class Z1,Z2,Z3 finish

    %% Group Containers
    style F fill:#0B1924,stroke:#38BDF8,stroke-width:1px
    style D fill:#15172E,stroke:#818CF8,stroke-width:1px
    style I fill:#211B12,stroke:#F59E0B,stroke-width:1px
    style P fill:#0C2529,stroke:#2DD4BF,stroke-width:1px
    style K fill:#21172D,stroke:#C084FC,stroke-width:1px

    %% Connections
    linkStyle default stroke:#64748B,stroke-width:1.5px
```

### 🖆 Note Philosophy

Notes should be:

* **Practical** — Focus on real-world applications.
* **Clear** — Keep explanations simple and understandable.
* **Searchable** — Use meaningful titles and consistent organization.
* **Reusable** — Include examples, commands, and solutions that can be applied again.
* **Maintainable** — Keep content organized and easy to update.

Avoid unnecessary duplication.

> **One topic → One primary home.**

The same technology may appear in multiple sections when the **context or purpose is different**.

### 🖆 Philosophy

This is not a copy of official documentation. It is a personal **hands-on knowledge base** focused on practical understanding, implementation, problem-solving, and long-term knowledge retention.

The goal is to turn knowledge into reusable experience.

```text
Learn → Build → Debug → Fix → Document → Reuse
```

> **Learn it. Use it. Fix it. Document it. Remember it.**

### 🖆 License

See the [LICENSE](./LICENSE) file for licensing information.
