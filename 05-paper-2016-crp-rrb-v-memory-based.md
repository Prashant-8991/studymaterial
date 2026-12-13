# IBPS RRB Officer Scale-II (IT Officer) — 2016 Paper
## CRP RRB-V · Exam held 2016 (memory-based)

> **Source:** BankExamsToday, "Questions asked in IBPS RRB (Scale II) IT Officers" — https://www.bankexamstoday.com/2016/11/questions-asked-in-ibps-rrb-scale-ii-it.html
> **Status:** This is the **longest memory-based IT recall list ever published for this exam** (29 items). The stems are candidates' recollections — wording is approximate, and this covers only the Professional Knowledge section (out of 240 questions). Expected answers below are standard subject-matter answers compiled for revision; **IBPS has never published an official key.**

---

## Part A — The 29 questions as recalled (verbatim stems)

1. NIC is used in which layer
2. Use of F5 key
3. Use of * in SQL
4. What is OBJECT ORIENTED PROGRAMMING
5. LRU algorithm used for
6. Why used NOS (NETWORKING) [Network Operating System]
7. One question about PROTOTYPE MODEL
8. Is SQL QUERY CASE SENSITIVE?
9. Range of CLASS A
10. IPsec use in which layer
11. Which one is BOTTOM UP SORTING
12. Questions about Foreign Key
13. Data Mining — 2 questions
14. One question about STACK
15. Cryptography is used for
16. Why use VNT [likely: VPN — transcription error]
17. Latest version of WAP
18. Security breach — Keylogger
19. SSL in which layer
20. One question about LINEAR DATA STRUCTURE
21. DATA STRUCTURE IN OPERATING SYSTEM (Tree)
22. Why use Digital signature — Data Confidential or authentication?
23. What is DATA MART
24. SECURITY ISSUES DEAL IN WHICH LAYER OF OSI MODEL
25. What is PPP LINK
26. What is MIRROR IN ORACLE?
27. One question about ARTIFICIAL INTELLIGENCE
28. Technology to track mobile location (GPRS IS NOT IN OPTION)
29. What is DATA PRUNING

---

## Part B — Expected answers & revision notes (grouped by domain)

### B1. Computer Networks (7 questions — highest weightage)

| # | Recall | Expected answer (standard) |
|---|---|---|
| 1 | NIC is used in which layer | **Data Link Layer (Layer 2)** — NIC burns-in the MAC address, frames data, does error detection |
| 9 | Range of Class A | **1.0.0.0 to 126.255.255.255** (theoretical 0–127; 127.* reserved for loopback) |
| 10 | IPsec use in which layer | **Network Layer (Layer 3)** — secures IP packets end-to-end between hosts/gateways |
| 19 | SSL in which layer | Commonly keyed **Session Layer** (works on top of TCP; protects application traffic). Some books map it to Presentation — in MCQ style, Session layer is the standard expected answer |
| 24 | Security issues deal in which layer of OSI model | **Every layer has its own security concern** (no single layer) — physical security at L1, port/MAC at L2, encryption/firewalls at L3–L4, authentication at L5–L7 |
| 25 | What is PPP link | **Point-to-Point Protocol** — data-link protocol for a direct link between two nodes; LCP establishes/configures/tests the link, NCP configures network-layer protocols (dial-up/WAN legacy) |
| 28 | Technology to track mobile location (GPRS not in option) | **GPS** (satellite-based); cell-tower triangulation is the network alternative |

### B2. DBMS, SQL & Data Warehousing (5 questions)

| # | Recall | Expected answer (standard) |
|---|---|---|
| 3 | Use of * in SQL | `SELECT * FROM table` — the asterisk **selects all columns** (unique usage of `COUNT(*)` counts all rows) |
| 8 | Is SQL query case sensitive? | **No** — SQL keywords are case-insensitive (`SELECT` = `select`). (Data values can be; some DBMSes make table/column names case-sensitive) |
| 12 | Foreign key | Column(s) that **reference the primary key of another table** to preserve referential integrity |
| 23 | What is DATA MART | **Department/subject-specific subset of a data warehouse** (e.g., loan-data mart for the loans department) |
| 26 | What is MIRROR in Oracle | A **duplicate copy** of database files/logs maintained on separate disks for redundancy & fast recovery (mirroring) |

### B3. Data Structures (3 questions)

| # | Recall | Expected answer (standard) |
|---|---|---|
| 11 | Which one is bottom-up sorting | Expected answer commonly **Merge Sort** (bottom-up/iterative variant builds sorted runs) — flagged as ambiguous in the recall community; know insertion-sort's "build sorted part" analogy too |
| 14 | One question about STACK | **LIFO (Last-In-First-Out) linear data structure** — push/pop at one end (top) |
| 20 | LINEAR DATA STRUCTURE | Elements arranged **sequentially, one after another**: array, linked list, stack, queue (vs non-linear: trees, graphs) |

### B4. Information Security (4 questions)

| # | Recall | Expected answer (standard) |
|---|---|---|
| 15 | Cryptography is used for | **Confidentiality** (encrypting data so only authorised parties can read it); also enables integrity & authentication |
| 18 | Security breach — Keylogger | **Malware that records every keystroke** to steal passwords/PINs — a spyware attack |
| 22 | Digital signature — confidentiality or authentication? | **Authentication** (plus integrity & non-repudiation). A digital signature does **not** provide confidentiality — you must encrypt separately |
| 16 | Why use VNT → VPN | **Virtual Private Network** — encrypted tunnel over a public network for secure remote access & confidentiality |

### B5. Operating Systems (2 questions)

| # | Recall | Expected answer (standard) |
|---|---|---|
| 5 | LRU algorithm used for | **Page replacement** in virtual memory (evict the page least recently used); also cache eviction |
| 21 | Data structure in OS (Tree) | OS uses trees for **hierarchical structures** — directory/file system hierarchy, process trees |

### B6. Programming / OOP (1 question)

| # | Recall | Expected answer (standard) |
|---|---|---|
| 4 | What is OOP | Programming paradigm built around **objects (data + methods)** and classes, with **encapsulation, inheritance, polymorphism, abstraction** (vs procedure-oriented programming) |

### B7. Software Engineering (1 question)

| # | Recall | Expected answer (standard) |
|---|---|---|
| 7 | Prototype model | SDLC model where a **quick working model (prototype) is built early** to clarify unclear requirements with stakeholders before full development |

### B8. Data Mining, AI & others (6 questions)

| # | Recall | Expected answer (standard) |
|---|---|---|
| 13 | Data Mining — 2 questions | Revise the tasks: **classification** (labelled prediction), **clustering** (unlabelled grouping), **association rules** (market-basket), regression, outlier detection |
| 17 | Latest version of WAP | **WAP 2.0** (XHTML-based; WAP 1.x used WML) |
| 27 | One question about AI | Intelligence exhibited by machines — ML, expert systems, NLP basics |
| 29 | What is DATA PRUNING | **Removing unwanted/redundant data** — preprocessing step in data mining to reduce dataset size & noise |
| 2 | Use of F5 key | **Refresh/reload** a document/web page (also starts a PowerPoint slideshow) — context-dependent recall |
| 6 | Why use NOS (Network OS) | **Share resources (files, printers) and manage users centrally** on a LAN — e.g., Windows Server, Novell NetWare |

---

## Part C — 10 revision questions you can build from this paper

(turn each real recall into a self-test before revision — answers from Part B)

1. At which OSI layer does a NIC operate, and what does it encapsulate data into?
2. What does `SELECT *` mean in SQL? Which aggregate function accepts `*`?
3. Which IP class has range 1–126, and how many network bits does it use?
4. IPsec vs SSL — which OSI layer does each secure at?
5. A digital signature gives integrity but not confidentiality — explain why (which key signs, which key verifies).
6. FIFO, LRU, OPT, Clock — which is realisable in practice and what is Belady's anomaly?
7. Define data mart vs data warehouse vs data lake.
8. Stack vs queue vs linked list — which are linear data structures, and what are their operations?
9. PPP: what do LCP and NCP each do?
10. What is the difference between a keylogger, a trojan and a virus?

---
*Sources: BankExamsToday memory-based recall list (Nov 2016). Expected answers are standard textbook answers assembled for revision — there is no official answer key; where the recall is ambiguous (e.g., "bottom-up sorting"), the ambiguity is flagged above.*
