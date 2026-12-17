<nav class="site-nav" aria-label="Section navigation">
  <a href="#education">Education</a>
  <a href="#experience">Experience</a>
  <a href="#research">Research</a>
  <a href="#awards">Awards</a>
  <a href="#projects">Projects</a>
  <a href="#teaching">Teaching</a>
  <a href="#skills">Skills</a>
  <a href="#connect">Connect</a>
  <a class="nav-cv" href="assets/Amirsadra_Abdollahi_CV.pdf">CV (PDF)</a>
</nav>

Hi there, I'm **Amirsadra Abdollahi** 👋

I am a **Backend Developer** and **researcher** based in Montreal, QC, Canada. I am pursuing an M.Sc. in Electrical and Computer Engineering at McGill University, where I work on [Samoza](https://github.com/anrl/samoza), a spatial operating system for AI systems at the edge, in the Advanced Networking Research Lab.

<div class="cta-bar">
  <a class="cta-btn cta-btn-primary" href="assets/Amirsadra_Abdollahi_CV.pdf">📄 Download CV (PDF)</a>
  <a class="cta-btn" href="https://github.com/amirsadraabdollahi">GitHub</a>
  <a class="cta-btn" href="https://www.linkedin.com/in/amirsadra-abdollahi">LinkedIn</a>
  <a class="cta-btn" href="mailto:abdollahiamirsadra@gmail.com">Email</a>
</div>

<h2 id="education">🎓 Education</h2>

<div class="entry" markdown="1">

**McGill University** — M.Sc. in Electrical and Computer Engineering

<p class="entry-meta">Montreal, QC, Canada · Jan 2026 – Expected Graduation Jan 2028</p>

</div>

<div class="entry" markdown="1">

**Sharif University of Technology** — B.Sc. in Computer Engineering

<p class="entry-meta">Tehran, Iran · Sep 2019 – May 2024 · GPA: <strong>18.88/20</strong> (3.91/4.00)</p>

</div>

<h2 id="experience">💼 Work Experience</h2>

<div class="entry" markdown="1">

**Software Engineer Intern (Backend Developer)** at [DDMAL (Distributed Digital Music Archives & Libraries Lab)](https://ddmal.ca/)

<p class="entry-meta">Montreal, QC, Canada · May 2026 – Aug 2026</p>

* Led the lab's move of **11 production services** (Django, FastAPI, Next.js, Solr, Celery/RabbitMQ, PostgreSQL) from VMs and Docker Swarm to a **self-managed Kubernetes (k3s) cluster**. Wrote the manifests, staging environments, and GitHub Actions CI/CD, and switched traffic over through an Ansible-managed nginx edge router.
* Built **monitoring and alerting from scratch** (Prometheus, Grafana, and Alertmanager via Helm, 50+ alert rules, Slack alerts by severity, uptime and certificate checks on about 21 sites).
* Developed **[SESEMMI](https://sesemmi.linkedmusic.ca/)**, an LLM tool that turns plain-language questions into SPARQL queries over 14 linked music databases (Next.js/TypeScript, FastAPI, self-hosted Ollama on Kubernetes). It won the [NFDI4Culture HERMES Data Challenge "From Notes to Nodes" (2026)](assets/NFDI4Culture_CCP6_invitationAbdollahi.pdf).

</div>

<div class="entry" markdown="1">

**Software Engineer (Backend Developer)** at [Cafe Bazaar (Iranian Android App Store)](https://cafebazaar.ir)

<p class="entry-meta">Tehran, Iran · Jan 2022 – Dec 2025</p>

* Led end-to-end development of a high-throughput payment platform using **gRPC** and **REST APIs** in **Python**, handling thousands of daily transactions.
* Engineered a high-performance upgrade system supporting **3,000 requests per second** using **Kafka** and **Redis** for real-time communication and caching in **Go**.
* Designed and maintained a user loyalty system in **Python** with points, badges, and rewards.
* Led the development and release of a beta user application from **architectural design** through **implementation**, integrating multiple **microservices** and ensuring robust inter-service communication.
* Developed scalable web applications using **Django** and **Gin**, and optimized performance through **PostgreSQL** database design and management.
* Deployed services with **Docker**, **Kubernetes**, and **CI/CD pipelines**, and implemented monitoring and alerting with **Prometheus**, **Grafana**, and **Alertmanager**.

</div>

<h2 id="research">🔬 Research Experience</h2>

<div class="entry" markdown="1">

**Advanced Networking Research Lab** — Research Assistant

<p class="entry-meta">McGill University, Montreal, Canada · Sep 2026 – Present · Supervisor: <a href="https://cs.mcgill.ca/~maheswar/">Prof. Muthucumaru Maheswaran</a></p>

* **[Samoza](https://github.com/anrl/samoza): a spatial operating system for AI systems at the edge**
  * Built **mobility-handoff mechanisms** in Samoza's Go runtime and resource manager: topology pools shared per segment and reset in place, binding release that drains in-flight work and removes duplicate retries, signed capability tokens, and push signals (pool low, thrashing) to the resource manager.
  * Built an **analytical model** of mobility handoffs (gaps in guidance at region boundaries, maximum supported speeds, thrashing, queueing at the binder).

</div>

<div class="entry" markdown="1">

**Broadband Access Communications Lab** — Research Assistant

<p class="entry-meta">McGill University, Montreal, Canada · Jan 2026 – Sep 2026 · Supervisor: <a href="https://www.mcgill.ca/ece/tho-le-ngoc">Prof. Tho Le-Ngoc</a></p>

* **Using Diffusion Models on Predicting Communication Channels**
  * Benchmarked **zero-shot diffusion models** to identify optimal architectures, then developed a domain-specific pretrained model using OpenAI's improved-diffusion framework trained on a custom MATLAB-simulated wireless channel dataset.
  * Applied pretrained diffusion models as backbone networks for wireless channel prediction, enabling multi-task inference including **denoising**, **inpainting**, and **super-resolution**.

</div>

<div class="entry" markdown="1">

**WebAssembly Analysis and Testing Lab** — Remote Research Assistant

<p class="entry-meta">University of Southern California, Los Angeles, USA · Sep 2024 – Aug 2025 · Supervisor: <a href="https://weihang-wang.github.io/">Prof. Weihang Wang</a></p>

* **Towards Comprehensive WebAssembly Malware Detection:** Curated a large, diverse dataset spanning cryptojacking, keyloggers, malicious redirects, and obfuscated JavaScript malware, and designed a novel detection framework combining static and dynamic analysis with LLMs to target broad malware categories evading traditional JavaScript detectors.
* **Code Reasoning Abilities of LLMs:** Designed a novel evaluation framework with a fine-grained execution trace annotation system, a Perturbation Suite (loop unrolling, operator flips, code mutants), delta-state failure analysis, and self-correction protocols to evaluate step-by-step LLM reasoning.

</div>

<div class="entry" markdown="1">

**Intelligent Software Engineering (ISE) Lab** — Research Assistant

<p class="entry-meta">Sharif University of Technology, Tehran, Iran · Sep 2023 – May 2024 · Supervisor: <a href="http://ise.ce.sharif.ir/director/">Prof. Abbas Heydarnoori</a></p>

* **Generating Title for GitHub Issues:** Conducted research on automatic GitHub issue title generation in Python using **PyTorch** and **Pandas** across curated repository datasets, evaluating multiple LLMs and tokenizers.

</div>

<h2 id="awards">🏆 Honors &amp; Awards</h2>

<div class="award-highlight" markdown="1">

**Winner, NFDI4Culture HERMES Data Challenge "From Notes to Nodes" (2026)** — For **[SESEMMI](https://sesemmi.linkedmusic.ca/)**, an LLM tool that turns plain-language questions into SPARQL queries over 14 linked music databases, with a travel grant to the awards ceremony at the 6th Culture Community Plenary in Bochum, Germany (Nov 2026). · [Award Letter (PDF)](assets/NFDI4Culture_CCP6_invitationAbdollahi.pdf)

</div>

* **Ranked 121st in the Nation-Wide University Entrance Examination** — B.Sc. in Mathematics and Physics, among over 164,000 participants (2019, Iran).

<h2 id="projects">🚀 Academic Projects</h2>

* **Support Platform** *(Agile Software Development, Fall 2023)* — Scalable business onboarding and ticketing backend built with Django, PostgreSQL, Docker, and CI/CD using Scrum. · [Source Code](https://github.com/Agile-Poshtiban/backend)
* **Social Media Platform** *(Object-Oriented System Design, Spring 2023)* — Full-featured platform with channels, multimedia publishing, admin roles, and premium content payments designed with UML/UP using Django and PostgreSQL. · [Source Code](https://github.com/OOD-Ghasedak/Backend)
* **Secure Messenger** *(Data and Network Security, Spring 2023)* — Encrypted client-server messenger in Python over sockets using public/private key cryptography. · [Source Code](https://github.com/orgs/DNS-40441-SUT-Project/repositories)
* **Queue System Simulation** *(Computer Simulation, Spring 2023)* — Dynamic queue-based system simulator in Python modeling load balancing algorithms, queue counts, and arrival/service distributions. · [Source Code](https://github.com/amirsadraabdollahi/Simulation_Project)
* **File System Enhancement** *(Operating Systems, Fall 2022)* — Extended the ECS150 file system in C with a block cache for reads and writes and resolved file deletion/editing bugs. · [Source Code](https://github.com/amirsadraabdollahi/os-project-gp13)
* **Simplified Google Drive** *(Systems Analysis and Design, Fall 2022)* — Cloud storage backend built with Django and Docker supporting account management, multimedia uploads/downloads, and content sharing. · [Source Code](https://github.com/System-Design-and-Analysis-Course/Backend)
* **E-commerce Platform** *(Advanced Programming, Spring 2020)* — Multi-seller store platform with user-to-user messaging built in Java following MVC architecture. · [Source Code](https://github.com/AdvProg2020/Project_team-43)

<h2 id="teaching">👨‍🏫 Teaching Assistant Experience</h2>

* **Programming Languages**, [Prof. Izadi](https://sharif.edu/~izadi/) *(Fall 2023)*
* **Software Engineering**, Prof. Rivadeh *(Fall 2023)*
* **Systems Analysis and Design**, Prof. Aghamohammadi *(Fall 2023)*
* **Machine Learning**, [Prof. Sharifi-Zarchi](https://scholar.google.com/citations?user=GbJMZLIAAAAJ&hl=en) *(Fall 2022)*
* **Artificial Intelligence**, [Prof. Rohban](http://sharif.edu/~rohban/) *(Fall 2022, Spring 2022)*
* **Probability and Statistics**, [Prof. Najafi](https://scholar.google.com/citations?user=N_zYPC0AAAAJ&hl=en) *(Spring 2021)*
* **Advanced Programming**, [Prof. Fazli](http://sharif.edu/~fazli/) *(Fall 2020)*

<h2 id="skills">🛠️ Technical Proficiencies</h2>

<div class="skill-group">
  <div class="skill-group-label">Programming Languages</div>
  <div class="skill-pills">
    <span class="skill-pill">Python</span>
    <span class="skill-pill">Go</span>
    <span class="skill-pill">TypeScript</span>
    <span class="skill-pill">C</span>
    <span class="skill-pill">Java</span>
    <span class="skill-pill">SQL</span>
    <span class="skill-pill">SPARQL</span>
  </div>
</div>

<div class="skill-group">
  <div class="skill-group-label">Frameworks &amp; APIs</div>
  <div class="skill-pills">
    <span class="skill-pill">Django</span>
    <span class="skill-pill">FastAPI</span>
    <span class="skill-pill">Gin</span>
    <span class="skill-pill">Next.js</span>
    <span class="skill-pill">gRPC</span>
    <span class="skill-pill">REST APIs</span>
  </div>
</div>

<div class="skill-group">
  <div class="skill-group-label">Data, Messaging &amp; AI</div>
  <div class="skill-pills">
    <span class="skill-pill">PostgreSQL</span>
    <span class="skill-pill">Redis</span>
    <span class="skill-pill">Kafka</span>
    <span class="skill-pill">Celery</span>
    <span class="skill-pill">RabbitMQ</span>
    <span class="skill-pill">Apache Solr</span>
    <span class="skill-pill">PyTorch</span>
    <span class="skill-pill">Ollama / LLMs</span>
  </div>
</div>

<div class="skill-group">
  <div class="skill-group-label">Cloud, DevOps &amp; Observability</div>
  <div class="skill-pills">
    <span class="skill-pill">Kubernetes (k3s)</span>
    <span class="skill-pill">Docker</span>
    <span class="skill-pill">Helm</span>
    <span class="skill-pill">Ansible</span>
    <span class="skill-pill">Nginx</span>
    <span class="skill-pill">GitHub Actions</span>
    <span class="skill-pill">CI/CD Pipelines</span>
    <span class="skill-pill">Prometheus</span>
    <span class="skill-pill">Grafana</span>
    <span class="skill-pill">Alertmanager</span>
    <span class="skill-pill">Git</span>
  </div>
</div>

<h2 id="connect">📫 Connect</h2>

* **Email:** [abdollahiamirsadra@gmail.com](mailto:abdollahiamirsadra@gmail.com)
* **LinkedIn:** [linkedin.com/in/amirsadra-abdollahi](https://www.linkedin.com/in/amirsadra-abdollahi)
* **GitHub:** [github.com/amirsadraabdollahi](https://github.com/amirsadraabdollahi)
* **CV:** [Amirsadra_Abdollahi_CV.pdf](assets/Amirsadra_Abdollahi_CV.pdf)

<div class="site-footer">
  © Amirsadra Abdollahi · Montreal, QC, Canada
</div>
