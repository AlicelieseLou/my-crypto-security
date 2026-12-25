<div align="center">

# 🔐 My Crypto Security

### Learn cryptography by trying it — encrypt, decrypt, and see every step

An interactive web app for exploring classic cryptography algorithms, with step-by-step calculations for both symmetric and asymmetric encryption.

![Next.js](https://img.shields.io/badge/Next.js-15.3.5-000000?style=flat-square&logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**🌐 [Live Demo](https://my-crypto-security-web.vercel.app/)**

</div>

---

## ✨ Features

- **🔍 Searchable Algorithm Catalog** — Browse and filter cryptography algorithms by name or description from the home page.
- **🔤 Caesar Cipher** (`/symmetric/caesar-cipher`) — Encrypt and decrypt text with a numeric shift. Letter case is preserved and non-letters are left unchanged, with a step-by-step transformation table for every character.
- **🔑 ElGamal** (`/asymmetric/el-gamal`) — Encrypt and decrypt with your own prime `p`, generator `g`, private key `x`, and ephemeral key `k`. The public key `y = g^x mod p` is computed for you, and each character's ciphertext pair `(a, b)` is shown with its calculation steps.
- **📋 Copy & Download** — Copy any result to the clipboard or download it as a `.txt` file.
- **🌙 Dark UI** — A clean, dark-themed interface built with shadcn/ui-style components and Lucide icons.
- **💻 100% Client-Side** — No backend, database, or account needed; every calculation runs in your browser.

## 🧮 Algorithms

| Algorithm | Type | Route | What you can do |
| :--- | :--- | :--- | :--- |
| Caesar Cipher | Symmetric | `/symmetric/caesar-cipher` | Shift-based encryption/decryption with per-character steps |
| ElGamal | Asymmetric | `/asymmetric/el-gamal` | Public-key encryption/decryption with custom parameters |

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| Framework | Next.js 15.3.5 (App Router, Turbopack) |
| UI Library | React 19 |
| Language | TypeScript 5 |
| Styling | Tailwind CSS v4 |
| Components | shadcn/ui-style primitives (Radix UI) |
| Icons | Lucide React |

## 🗂️ Project Structure

```text
my-crypto-security/
├── app/
│   ├── page.tsx                              # Home: searchable algorithm catalog
│   ├── layout.tsx                            # Root layout, header & footer
│   └── (algorithms)/
│       ├── symmetric/caesar-cipher/          # Caesar Cipher page
│       └── asymmetric/el-gamal/              # ElGamal page
├── components/
│   ├── algorithm-card.tsx
│   ├── layout/                               # Header, footer
│   └── ui/                                   # Button, card, input, tabs, …
├── data/
│   └── algorithms.tsx                        # Algorithm catalog data
├── utilities/algorithms/
│   ├── symmetric/caesar-cipher-utils.ts      # Caesar encrypt/decrypt logic
│   └── asymmetric/el-gamal-utils.ts          # ElGamal encrypt/decrypt logic
├── lib/ · types/ · public/
└── package.json
```

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (current LTS recommended) and npm

### Run locally

```bash
# Clone the repository
git clone https://github.com/AlicelieseLou/my-crypto-security.git
cd my-crypto-security

# Install dependencies
npm install

# Start the development server (Turbopack)
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Other scripts

```bash
npm run build   # Production build
npm start       # Run the production build
npm run lint    # Lint the codebase
```

No environment variables or database setup are required.

## ⚠️ Educational Use Only

This project is built for **learning cryptography**. The Caesar Cipher offers no real security, and textbook ElGamal with small, user-chosen parameters is not safe for protecting real data. Please don't use it to encrypt anything sensitive — use well-established libraries and standards (such as AES and modern public-key schemes) for real-world applications.

## 📄 License

For educational purposes.

---

<div align="center">

Built by [Wilson Leonardo](https://github.com/AlicelieseLou) to make cryptography easier to learn 🇮🇩

</div>
