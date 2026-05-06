<div align="center">

# 🔐 Minicrypt Clique

### *An Interactive Cryptography Laboratory*

**CS8.401 · Principles of Information Security**

[![Python](https://img.shields.io/badge/Python-3.11+-3776ab?logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.135-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-19-61dafb?logo=react&logoColor=white)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178c6?logo=typescript&logoColor=white)](https://typescriptlang.org)
[![TailwindCSS](https://img.shields.io/badge/Tailwind-v4-38bdf8?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)

---

*20 programming assignments. Every one with a live in-browser demo and a LaTeX-rendered security spec — from one-way functions all the way to Yao's two-party computation.*

</div>

---

## 🧠 What Is This?

**Minicrypt Clique** is a full-stack interactive cryptography dashboard built as a companion to the *Principles of Information Security* (CS8.401) course. It turns theoretical cryptography into something you can **touch, break, and explore**.

The project takes its name from **Impagliazzo's Minicrypt** — a world in which one-way functions exist but public-key cryptography doesn't. In Minicrypt, all symmetric-cryptography primitives are *equivalent*: from any one of them, you can construct all the others. This dashboard visualises and simulates that entire equivalence clique, gate by gate, bit by bit.

```
OWF ⟺ PRG ⟺ PRF ⟺ SKE ⟺ MAC ⟺ CRHF
```

Each of the 20 programming assignments (PA#0 – PA#20) implements a cryptographic primitive or protocol from scratch in Python, exposes it through a FastAPI backend, and presents it through an interactive React frontend — complete with live demos, step-by-step protocol traces, and formal LaTeX security specifications.

---

## 🗺️ The Cryptographic Journey

The assignments are organised into five thematic parts:

### Part 1 — Symmetric Foundations
| PA | Topic | What It Explores |
|---|---|---|
| **PA#0** | Minicrypt Scaffolding | Interactive data-flow explorer: pick any two primitives (OWF, PRG, PRF, SKE, MAC, CRHF) and watch the reduction happen live with real key/message bytes |
| **PA#1** | OWF + HILL PRG | One-Way Functions from AES; Pseudo-Random Generator via the HILL / Goldreich–Levin theorem; NIST randomness tests (monobit, runs, serial) |
| **PA#2** | AES PRP + GGM PRF | AES as a Pseudo-Random Permutation; the GGM binary-tree construction building a PRF from a PRG |
| **PA#3** | CPA-Secure SKE | IND-CPA game simulator; CPA-secure encryption (`c = (r, F_k(r) ⊕ m)`) vs. a deliberately broken deterministic version |
| **PA#4** | Modes of Operation | Animated block-by-block trace of CBC, OFB, and CTR modes; bit-flip malleability attack; IV-reuse vulnerability demo |
| **PA#5** | MAC Forge + Length Extension | EUF-CMA game with 50 oracle signing pairs; CBC-MAC vs. PRF-MAC; length-extension attack on naïve `H(k ‖ m)` |

### Part 2 — Hash Functions & Collision Resistance
| PA | Topic | What It Explores |
|---|---|---|
| **PA#6** | CCA Security & Malleability | Encrypt-then-MAC vs. CPA-only encryption; live bit-flip demo showing `⊥` vs. corrupted plaintext |
| **PA#7** | Merkle–Damgård | Chain-state viewer for a toy MD hash (8-byte blocks, 4-byte state); MD strengthening & padding |
| **PA#8** | DLP-based CRHF | Discrete-Log-based collision-resistant hash function; birthday-bound collision hunt on a 16-bit toy group |
| **PA#9** | Birthday Attack | Probabilistic collision search on a configurable *n*-bit hash; live probability chart |
| **PA#10** | HMAC & Length Extension | Side-by-side comparison of naïve `H(k ‖ m)` vs. HMAC; shows why HMAC defeats length extension |

### Part 3 — Number Theory & Public-Key Foundations
| PA | Topic | What It Explores |
|---|---|---|
| **PA#11** | Diffie–Hellman | Key exchange in a safe-prime group; Eve's MITM attack; brute-force CDH on toy parameters |
| **PA#12** | RSA & PKCS#1 v1.5 | Textbook RSA determinism (same message → same ciphertext); PKCS#1 v1.5 randomised padding; 512-bit key generation |
| **PA#13** | Miller–Rabin | Round-by-round primality test trace; confidence vs. rounds analysis |
| **PA#14** | CRT & Håstad's Attack | Chinese Remainder Theorem solver; Håstad's broadcast attack on textbook RSA with `e=3` across three recipients; PKCS padding as a countermeasure |

### Part 4 — Public-Key Encryption & Signatures
| PA | Topic | What It Explores |
|---|---|---|
| **PA#15** | OAEP / RSA Signatures | Hash-then-sign with DLP hash; raw vs. proper RSA signatures; verify step-by-step |
| **PA#16** | ElGamal | ElGamal encryption/decryption over a cyclic group; IND-CPA security |
| **PA#17** | Schnorr / CCA-Secure ElGamal | Encrypt-then-Sign for CCA security; contrast with plain ElGamal; signature verification on ciphertext |

### Part 5 — Secure Multi-Party Computation
| PA | Topic | What It Explores |
|---|---|---|
| **PA#18** | Oblivious Transfer | 1-of-2 OT via ElGamal; step-by-step protocol log; "cheat attempt" showing the wrong key decrypts garbage |
| **PA#19** | Secure AND Gate | OT-based secure AND computation; privacy proof — Alice never learns Bob's bit, Bob never learns Alice's input beyond the result |
| **PA#20** | Yao's Millionaires' Problem | Full 8-bit comparison circuit (AND, XOR, NOT gates); gate-by-gate evaluation trace; OT count analysis per circuit type |

---

## ✨ Key Features

- **🔬 Live Interactive Demos** — Every single assignment comes with a browser-based widget. Change inputs, click buttons, and watch the cryptographic machinery respond in real time.

- **📐 LaTeX Security Specs** — Formal security definitions, game-based proofs, and theorem statements are rendered directly in the UI using KaTeX — no PDFs needed.

- **🕸️ Minicrypt Clique Explorer (PA#0)** — An interactive graph where you can select any two primitives and trace the full reduction chain: which functions get called, what bytes go in, what bytes come out.

- **🔒 Attack Simulators** — Don't just learn defences — run the attacks:
  - Bit-flip malleability on CBC/CTR
  - MAC length-extension on `H(k ‖ m)`
  - Håstad's broadcast attack on textbook RSA
  - DH MITM interception
  - Birthday-bound collision search
  - OT "cheat" attempt

- **📊 Randomness Testing** — PA#1 runs NIST SP 800-22 tests (monobit, runs, serial) on PRG output live.

- **🎨 Gruvbox-themed UI** — Dark, developer-friendly aesthetic built with Tailwind v4, Radix UI components, and Framer Motion animations.

---

## 🏗️ Architecture

```
Minicrypt-Clique/
├── backend/
│   ├── main.py              # FastAPI app — all 20+ API routes
│   └── core/
│       ├── pa0.py           # Minicrypt chain builder/reducer
│       ├── pa1.py           # OWF, PRG (HILL), randomness tests
│       ├── pa2.py           # AES PRP, GGM PRF
│       ├── pa3.py           # CPA-secure SKE
│       ├── pa4.py           # CBC / OFB / CTR modes
│       ├── pa5.py           # CBC-MAC, EUF-CMA game
│       ├── pa6.py           # Encrypt-then-MAC (CCA)
│       ├── pa7.py           # Merkle–Damgård hash
│       ├── pa8.py           # DLP-based CRHF
│       ├── pa9.py           # Birthday attack
│       ├── pa10.py          # HMAC
│       ├── pa11.py          # Safe-prime groups, DH, GroupElement
│       ├── pa12.py          # RSA, PKCS#1 v1.5
│       ├── pa13.py          # Miller–Rabin primality
│       ├── pa14.py          # CRT, Håstad's attack
│       ├── pa15.py          # RSA signatures
│       ├── pa16.py          # ElGamal encryption & signing
│       ├── pa17.py          # CCA-secure ElGamal (Schnorr sig)
│       ├── pa18.py          # 1-of-2 Oblivious Transfer
│       ├── pa19.py          # OT-based Secure AND
│       └── pa20.py          # Yao's Millionaires' circuit
└── frontend/
    ├── src/
    │   ├── routes/
    │   │   ├── index.tsx       # Dashboard home + Clique diagram
    │   │   ├── clique.tsx      # PA#0 Minicrypt Explorer
    │   │   ├── assignments.tsx # Assignment catalogue
    │   │   └── pa.$n.tsx       # Dynamic per-PA page
    │   ├── components/         # Radix UI + shadcn/ui components
    │   └── lib/pa-data.ts      # PA metadata registry
    └── package.json
```

**Backend:** Python 3.11 · FastAPI · Pydantic v2 · Uvicorn  
**Frontend:** React 19 · TypeScript 5.8 · TanStack Router · Vite 7 · Tailwind CSS v4 · Framer Motion · KaTeX · Recharts

---

## 🚀 Running Locally

### Prerequisites
- Python 3.11+
- Node.js 18+ and [Bun](https://bun.sh)

### 1. Start the Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

The API will be live at `http://localhost:8000`. You can explore all endpoints at `http://localhost:8000/docs`.

### 2. Start the Frontend

```bash
cd frontend
bun install
bun run dev
```

Open `http://localhost:5173` in your browser.

> **Note:** The frontend proxies `/api/*` requests to the backend. Both must be running simultaneously for the interactive demos to work.

---

## 🧩 How It Connects

Each PA follows the same pattern:

```
User Input (browser widget)
        ↓
  React Component  (frontend/src/routes/pa.$n.tsx)
        ↓  POST /api/paN/...
  FastAPI Route    (backend/main.py)
        ↓  calls
  Core Module      (backend/core/paN.py)
        ↓  returns JSON
  Live Demo Update (frontend renders result)
```

The core modules are **pure Python** — no external crypto libraries are used for the cryptographic primitives themselves. Everything (AES, safe-prime generation, Miller–Rabin, ElGamal, OT) is implemented from scratch to make the algorithms fully transparent and educational.

---

## 📚 Concepts Covered

| Concept | Where |
|---|---|
| Computationally-bounded adversaries & negligible functions | PA#1 |
| The HILL theorem & hardcore predicates | PA#1 |
| PRG → PRF via the GGM tree | PA#2 |
| IND-CPA / IND-CCA security games | PA#3, PA#6 |
| Semantic security & mode selection | PA#4 |
| EUF-CMA & MAC existential unforgeability | PA#5 |
| Collision resistance & birthday paradox | PA#8, PA#9 |
| HMAC & length-extension resistance | PA#10 |
| Discrete logarithm problem (DLP) | PA#8, PA#11, PA#16 |
| CDH / DDH assumptions | PA#11 |
| RSA trapdoor & PKCS#1 v1.5 | PA#12 |
| Primality testing (Miller–Rabin) | PA#13 |
| CRT & Håstad's low-exponent attack | PA#14 |
| Hash-then-sign paradigm | PA#15 |
| ElGamal IND-CPA & CCA lift via signature | PA#16, PA#17 |
| 1-of-2 Oblivious Transfer | PA#18 |
| Secure function evaluation (AND gate) | PA#19 |
| Garbled circuits & Yao's protocol | PA#20 |

---

## 🔭 What This Project Explores

This project sits at the intersection of **pedagogy and practice**. The central research questions it tries to answer through hands-on demonstration are:

1. **Are all symmetric primitives really equivalent?** The Minicrypt Clique explorer (PA#0) lets you pick any two primitives and trace the full reduction — not just abstractly, but with actual bytes flowing through each construction.

2. **Where does security break down?** Each attack module (length extension, bit-flip, Håstad, MITM, birthday attack) shows *exactly* the moment a weaker scheme fails, and *why* the stronger one doesn't.

3. **How does multi-party computation achieve privacy without a trusted third party?** PA#18–20 build from scratch: OT → secure AND → full comparison circuit, showing that two parties can compute a joint function while each learning nothing beyond the output.

4. **What does "semantically secure" mean in practice?** The IND-CPA and IND-CCA game simulators (PA#3, PA#6) let you play the adversary — submit ciphertexts, attempt forgeries, and see the formal security definition play out interactively.

---

## 📖 OT Count Analysis (PA#20)

The Yao's Millionaires circuit requires OT invocations proportional to the number of AND gates (each AND gate needs one OT call):

| Circuit | AND gates / OTs required |
|---|---|
| Bit addition (*n* bits) | `3n − 2` |
| Equality test (*n* bits) | `n − 1` |
| Millionaires' problem (*n* bits) | `4n − 3` |

For the 8-bit comparison in PA#20, this means **29 OT invocations** — each one a full ElGamal key-generation and encryption cycle.

---

## 🤝 Course Context

This project was built as part of **CS8.401 — Principles of Information Security** (Spring semester). The course follows a constructive approach to cryptography: instead of treating primitives as black boxes, every reduction is proved and then *implemented*, so students can watch the theory become executable code.

---

<div align="center">

*Built with curiosity, caffeine, and a healthy fear of insecure randomness.*

**CS8.401 · Principles of Information Security · Interactive Edition**

</div>
