<div align="center">

<img src="./header.svg" alt="El Hassen Mohamed — Statistics & Data Engineering" width="100%" />

<p>
  <a href="#architectural-philosophy">Philosophy</a> &nbsp;·&nbsp;
  <a href="#end-to-end-data-lifecycle">Data Lifecycle</a> &nbsp;·&nbsp;
  <a href="#technical-stack">Tech Stack</a> &nbsp;·&nbsp;
  <a href="#engineering-standards">Standards</a> &nbsp;·&nbsp;
  <a href="#featured-projects">Projects</a>
</p>

<p>
  <a href="https://www.linkedin.com/in/el-hassen-mohamed-49bab23ab"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-El_Hassen_Mohamed-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://github.com/Melhassen?tab=repositories"><img alt="GitHub Repositories" src="https://img.shields.io/badge/GitHub-Repositories-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
</p>

</div>

---

## Architectural Philosophy

I work on the full path from raw data to defensible conclusions: ingestion, modeling, and inference. A result is only as trustworthy as the pipeline and the assumptions beneath it.

- **Pipelines are products.** They are versioned, containerized, observable, and re-runnable, not one-off scripts.
- **Statistics is a design constraint.** Sampling, distributions, and uncertainty shape how data is collected and modeled, not only how it is analyzed.
- **Simple, composable primitives first.** Unix tooling and SQL carry a surprising amount of production work. Heavier systems earn their place by solving a real constraint.
- **Reproducibility is a feature.** The same inputs, code, and environment should produce the same outputs.

---

## End-to-End Data Lifecycle

```mermaid
flowchart LR
    subgraph SRC["Sources"]
        A1[Files / CSV / Logs]
        A2[APIs / Databases]
        A3[Event Streams]
    end

    subgraph ING["Ingestion"]
        B1[Bash / Unix Tooling]
        B2[Python]
        B3[Apache NiFi]
        B4[Apache Kafka]
    end

    subgraph WH["Storage & Modeling"]
        C1[(PostgreSQL<br/>Staging)]
        C2[dbt + SQL<br/>Transformations]
        C3[(Dimensional<br/>Warehouse)]
    end

    subgraph INF["Statistical Inference"]
        D1[pandas / NumPy]
        D2[SciPy / statsmodels]
        D3[scikit-learn]
    end

    subgraph OUT["Delivery"]
        E1[KPIs & Cohorts]
        E2[Forecasts & Tests]
        E3[Power BI / Metabase]
    end

    A1 --> B1
    A2 --> B2
    A2 --> B3
    A3 --> B4
    B1 --> C1
    B2 --> C1
    B3 --> C1
    B4 --> C1
    C1 --> C2 --> C3
    C3 --> D1 --> D2 --> E2
    D1 --> D3 --> E2
    C3 --> E1 --> E3
    E2 --> E3

    ORCH{{Apache Airflow · orchestration}} -.-> ING
    ORCH -.-> WH
    ORCH -.-> INF
```

<sub>Orchestrated with Airflow, packaged with Docker, version-controlled with Git.</sub>

---

## Technical Stack

### Core Stack & Tools

<p align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" alt="Python" width="38" height="38" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" width="38" height="38" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/apacheairflow/apacheairflow-original.svg" alt="Apache Airflow" width="38" height="38" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/apachekafka/apachekafka-original.svg" alt="Apache Kafka" width="38" height="38" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/apachespark/apachespark-original.svg" alt="Apache Spark" width="38" height="38" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pandas/pandas-original.svg" alt="pandas" width="38" height="38" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/numpy/numpy-original.svg" alt="NumPy" width="38" height="38" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/scikitlearn/scikitlearn-original.svg" alt="scikit-learn" width="38" height="38" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jupyter/jupyter-original.svg" alt="Jupyter" width="38" height="38" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" alt="Docker" width="38" height="38" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linux/linux-original.svg" alt="Linux" width="38" height="38" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/bash/bash-original.svg" alt="Bash" width="38" height="38" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" alt="Git" width="38" height="38" />
</p>

### Layered Stack

<table>
  <tr>
    <td width="220"><b>Data Engineering<br/>& Pipelines</b></td>
    <td>
      <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
      <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" />
      <img alt="dbt" src="https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white" />
      <img alt="Apache Airflow" src="https://img.shields.io/badge/Apache_Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white" />
      <img alt="Apache Kafka" src="https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white" />
      <img alt="Apache Spark" src="https://img.shields.io/badge/Apache_Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" />
      <img alt="Apache NiFi" src="https://img.shields.io/badge/Apache_NiFi-728E9B?style=for-the-badge&logo=apache&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td><b>Statistics, Data Science<br/>& BI</b></td>
    <td>
      <img alt="pandas" src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
      <img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
      <img alt="SciPy" src="https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white" />
      <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
      <img alt="Power BI" src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
    </td>
  </tr>
  <tr>
    <td><b>Infrastructure<br/>& Workflows</b></td>
    <td>
      <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
      <img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
      <img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
    </td>
  </tr>
</table>

<details>
<summary><b>Capability map</b></summary>

| Domain | Scope |
| :--- | :--- |
| **Data Engineering & Integration** | End-to-end ETL/ELT, dimensional warehousing, batch and streaming pipelines |
| **Statistics & Data Science** | Statistical inference, time-series forecasting, hypothesis testing, probabilistic and ML modeling |
| **Analytics & BI** | KPI architecture, cohort and retention analysis, exploratory data analysis, automated reporting (`SQL`, `Power BI`, `Metabase`) |
| **Infrastructure & Ops** | Containerized environments, Unix/Linux data processing, version-controlled workflows |

</details>

---

## Engineering Standards

| Standard | In practice |
| :--- | :--- |
| **Idempotent** | Re-running a pipeline on the same input yields the same state, with no duplicates and no drift |
| **Validated** | Schema and quality checks sit at the boundary between ingestion and modeling |
| **Reproducible** | Containerized environments and pinned dependencies, tracked in Git |
| **Statistically sound** | Assumptions stated, uncertainty quantified, conclusions scoped to the evidence |
| **Documented** | A reader can rebuild the system from the repository alone |

---

## Featured Projects

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Melhassen/unix-data-engineering-pipelines">unix-data-engineering-pipelines</a></h3>
      <p>Automated data ingestion, transformation, and shell-driven ETL workflows built on Unix/Linux principles.</p>
      <p>
        <kbd>Bash</kbd> <kbd>Linux</kbd> <kbd>ETL</kbd> <kbd>Automation</kbd>
      </p>
      <details>
        <summary><b>Pipeline stages</b></summary>
        <p><code>Raw Files / Logs</code> &rarr; <code>Shell Extraction</code> &rarr; <code>Schema &amp; Row Validation</code> &rarr; <code>Normalized Output</code></p>
      </details>
      <br/>
      <a href="https://github.com/Melhassen/unix-data-engineering-pipelines">View repository &rarr;</a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Melhassen/mauritanian-langs">mauritanian-langs</a></h3>
      <p>Data exploration, processing, and computational analysis focused on Mauritanian linguistic datasets.</p>
      <p>
        <kbd>Data Exploration</kbd> <kbd>Processing</kbd> <kbd>Computational Linguistics</kbd>
      </p>
      <details>
        <summary><b>Analytical workflow</b></summary>
        <p><code>Text Corpus Ingestion</code> &rarr; <code>Cleaning &amp; Tokenization</code> &rarr; <code>Statistical Distribution Analysis</code></p>
      </details>
      <br/>
      <a href="https://github.com/Melhassen/mauritanian-langs">View repository &rarr;</a>
    </td>
  </tr>
</table>

---

<div align="center">

<p><b>Open to conversations on data engineering, statistical modeling, and analytics.</b></p>

<p>
  <a href="https://www.linkedin.com/in/el-hassen-mohamed-49bab23ab">Connect on LinkedIn</a>
</p>

</div>
