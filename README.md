# Hi, I'm Avantika Malik 👋

I'm a software developer who builds reliable, user-centered applications. This README highlights my GitHub activity and a structured, easy-to-scan Skills → Frameworks → Data/Patterns layout so you (or recruiters) can quickly see what I work with.

## 📊 GitHub Stats
<p align="left">
  <img alt="Avanti's GitHub stats" src="https://github-readme-stats.vercel.app/api?username=avantikamalik&show_icons=true&theme=tokyonight&count_private=true" />
  <img alt="Top Languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=avantikamalik&layout=compact&theme=tokyonight" />
</p>

## 🔥 Streak & Activity
<p align="left">
  <img alt="GitHub Streak" src="https://github-readme-streak-stats.herokuapp.com/?user=avantikamalik&theme=tokyonight" />
  <img alt="Activity Graph" src="https://activity-graph.herokuapp.com/graph?username=avantikamalik&theme=github" />
</p>

## ⏱️ Coding Time (WakaTime)
<p>
  <!-- Replace YOUR_WAKATIME_ID and YOUR_WAKATIME_STAT with your WakaTime share path after enabling sharing -->
  <img alt="WakaTime Stats" src="https://wakatime.com/share/@YOUR_WAKATIME_ID/YOUR_WAKATIME_STAT.svg" />
</p>

---

## 🛠 Skills Overview (grouped)

Languages
<p>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=java&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/HTML-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML" />
  <img src="https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS" />
</p>

Frontend
<p>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
</p>

Backend Frameworks
<p>
  <img src="https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask" />
</p>

Databases
<p>
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/SQL-2F4F4F?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQL" />
</p>

Tools & Platforms
<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
</p>

Data Science & Machine Learning
<p>
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow" />
  <img src="https://img.shields.io/badge/numpy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas" />
  <img src="https://img.shields.io/badge/matplotlib-11557C?style=for-the-badge&logo=matplotlib&logoColor=white" alt="matplotlib" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" alt="scikit-learn" />
</p>

---

## 🧩 Frameworks, key data structures & common patterns


- React (frontend)
  - Key concepts: Components (tree), Virtual DOM, Props & State, Hooks (useState, useEffect, useMemo), Context API
  - Typical data structures: Arrays/lists (rendering + keys), Objects (component props/state), Maps/Sets (lookup), Trees (component hierarchy)
  - Patterns: Presentational vs Container components, custom hooks, memoization for performance, lazy loading & code-splitting
  - Example: optimized large-list rendering using virtualization (react-window) + useMemo for derived data


- Django (Python web framework)
  - Key concepts: MTV (Model-Template-View), ORM, QuerySets (lazy)
  - Typical data structures: ORM model instances (objects), QuerySets (lazy collections), dicts/lists (forms & serializers), caches (dict-like)
  - Patterns: Class-based views, ModelForms, ORM optimizations (select_related / prefetch_related), signals
  - Example: use select_related/prefetch_related to reduce N+1 query problems

- FastAPI (modern, fast Python API)
  - Key concepts: ASGI, async endpoints, Pydantic models for validation
  - Typical data structures: Pydantic models (typed objects), dicts/lists for request/response, async iterators/streams
  - Patterns: dependency injection, async DB clients (Databases, SQLAlchemy async), background tasks
  - Example: fast JSON APIs with automatic validation & OpenAPI docs

- Databases
  - MongoDB (NoSQL, document)
    - Data model: Collections of documents (BSON), flexible schema
    - Common structures: nested documents, arrays, ObjectId references
    - Patterns: denormalization where reads are frequent, aggregation pipelines for analytics, proper indexing for queries
  - MySQL / SQL (relational)
    - Data model: Tables, rows, foreign keys, joins
    - Common structures: relational schemas, normalized tables, indexes, transactions
    - Patterns: use indexes for performance, use transactions for integrity, partitioning for large tables

- General Data Structures & Algorithms (applies across stacks)
  - Arrays, Linked Lists, Stacks, Queues, Hash Tables/Maps, Trees (BST, Trie), Graphs, Heaps
  - Common algorithmic patterns: two-pointers, sliding window, divide & conquer, BFS/DFS, dynamic programming
  - Example: implemented Trie for prefix search in a search feature; used priority queue for scheduling

- Tools & DevOps
  - Docker
    - Concepts: Images, containers, volumes, networks, multi-stage builds
    - Patterns: containerizing apps, multi-stage builds to reduce image size, compose for local dev
  - Jupyter
    - Concepts: Notebooks, interactive data exploration, kernels
    - Use cases: data analysis, prototyping ML models, sharing reproducible experiments
  - GitHub & GitHub Actions
    - Concepts: branching, PRs, CI/CD workflows
    - Patterns: use actions for linting/tests, build-and-deploy pipelines, protected branches + code review

---

## 📫 Contact

- Email: malikavantika97@gmail.com

