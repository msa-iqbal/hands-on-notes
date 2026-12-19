# Hands-on Notes

> **Learn it. Use it. Fix it. Document it. Remember it.**

A practical knowledge base for **software development, engineering, DevOps, cloud, security, and everyday technical work**.

This repository contains notes, snippets, recipes, troubleshooting guides, references, and useful resources collected from learning and real-world work.

<!-- ![Hands-on-Notes](./docs/20-resources/05-assets/images/cover.jpeg) -->

```mermaid
flowchart TB
    A(["HANDS-ON-NOTES"])

    A --> F
    A --> D
    A --> I
    A --> P
    A --> K

    subgraph F["<br/> FOUNDATIONS"]
        direction TB
        N00["Index"]
        N01["Core"]
        N02["Languages"]
        N12["Algorithms"]
    end

    subgraph D["<br/> SOFTWARE DEVELOPMENT"]
        direction TB
        N03["Web"]
        N04["Frontend"]
        N05["Backend"]
        N06["Database"]
        N15["Mobile"]
    end

    subgraph I["<br/> SYSTEMS & INFRASTRUCTURE"]
        direction TB
        N07["OS"]
        N08["DevOps"]
        N09["Cloud"]
        N13["Security"]
    end

    subgraph P["<br/> ENGINEERING & TOOLING"]
        direction TB
        N10["Engineering"]
        N11["Architecture"]
        N14["Tools"]
    end

    subgraph K["<br/> KNOWLEDGE & RESOURCES"]
        direction TB
        N16["Snippets"]
        N17["Recipes"]
        N18["Troubleshooting"]
        N19["Reference"]
        N20["Resources"]
    end

    F --> Z
    D --> Z
    I --> Z
    P --> Z
    K --> Z

    Z(["LEARN · BUILD · PRACTICE"])

    classDef root fill:#071B35,stroke:#00D9FF,color:#FFFFFF,stroke-width:3px
    classDef foundation fill:#102D24,stroke:#4ADE80,color:#D1FAE5,stroke-width:2px
    classDef development fill:#171B3D,stroke:#818CF8,color:#E0E7FF,stroke-width:2px
    classDef infrastructure fill:#35230E,stroke:#FBBF24,color:#FEF3C7,stroke-width:2px
    classDef engineering fill:#092D40,stroke:#22D3EE,color:#CFFAFE,stroke-width:2px
    classDef knowledge fill:#301746,stroke:#C084FC,color:#F3E8FF,stroke-width:2px
    classDef finish fill:#12351F,stroke:#4ADE80,color:#FFFFFF,stroke-width:3px

    class A root
    class N00,N01,N02,N12 foundation
    class N03,N04,N05,N06,N15 development
    class N07,N08,N09,N13 infrastructure
    class N10,N11,N14 engineering
    class N16,N17,N18,N19,N20 knowledge
    class Z finish

    style F fill:#091D17,stroke:#4ADE80,stroke-width:2px
    style D fill:#10132B,stroke:#818CF8,stroke-width:2px
    style I fill:#251A0A,stroke:#FBBF24,stroke-width:2px
    style P fill:#071E2B,stroke:#22D3EE,stroke-width:2px
    style K fill:#21112E,stroke:#C084FC,stroke-width:2px
```

---

## Repository Structure

|   # | Category                                          | Purpose                                       |
| --: | ------------------------------------------------- | --------------------------------------------- |
|  00 | [Index](./docs/00-index/00-master.md)              | Master repository index                       |
|  01 | [Core](./docs/01-core/README.md)                       | Fundamental concepts and technologies         |
|  02 | [Languages](./docs/02-languages/README.md)             | Programming languages                         |
|  03 | [Web](./docs/03-web/README.md)                         | Web technologies and browser platform         |
|  04 | [Frontend](./docs/04-frontend/README.md)               | Frontend development                          |
|  05 | [Backend](./docs/05-backend/README.md)                 | Backend development and APIs                  |
|  06 | [Database](./docs/06-database/README.md)               | Databases and data management                 |
|  07 | [OS](./docs/07-os/README.md)                           | Operating systems and virtualization          |
|  08 | [DevOps](./docs/08-devops/README.md)                   | Containers, CI/CD, deployment, and operations |
|  09 | [Cloud](./docs/09-cloud/README.md)                     | Cloud platforms and services                  |
|  10 | [Engineering](./docs/10-engineering/README.md)         | Software engineering practices                |
|  11 | [Architecture](./docs/11-architecture/README.md)       | System and software architecture              |
|  12 | [Algorithms](./docs/12-algorithms/README.md)           | Algorithms and data structures                |
|  13 | [Security](./docs/13-security/README.md)               | Security and secure development               |
|  14 | [Tools](./docs/14-tools/README.md)                     | Developer and command-line tools              |
|  15 | [Mobile](./docs/15-mobile/README.md)                   | Mobile development                            |
|  16 | [Snippets](./docs/16-snippets/README.md)               | Small reusable code and commands              |
|  17 | [Recipes](./docs/17-recipes/README.md)                 | Step-by-step how-to guides                    |
|  18 | [Troubleshooting](./docs/18-troubleshooting/README.md) | Problems, diagnosis, and solutions            |
|  19 | [Reference](./docs/19-reference/README.md)             | Quick-reference information                   |
|  20 | [Resources](./docs/20-resources/README.md)             | Books, courses, docs, tools, and links        |

---

## Master Index

**[Open the complete repository index →](./docs/00-index/00-master.md)**

The index contains the full directory tree, individual notes, and progress tracking.

## Note Philosophy

Notes should be:

* Practical
* Clear
* Searchable
* Reusable
* Easy to maintain

Avoid unnecessary duplication.

> **One topic → one primary home.**

The same technology may appear in different sections when the **purpose is different**.

## Philosophy

This is not a copy of official documentation.

It is a personal **hands-on knowledge base** for things worth learning, using, fixing, and remembering.

```text
Learn → Build → Debug → Fix → Document → Reuse
```

## License

See the [LICENSE](./LICENSE) file for licensing information.
