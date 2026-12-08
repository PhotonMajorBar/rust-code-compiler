# Rust Code Compiler

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:CE422B,100:2B1A0E&height=220&section=header&text=Rust%20Code%20Compiler&fontSize=65&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=Compile%20Execute%20And%20Benchmark%20Rust%20In%20Your%20Browser&descAlignY=55&descSize=20)

<div align="center">

![Version](https://img.shields.io/badge/version-3.2.0-2B1A0E?style=for-the-badge&logo=git&logoColor=white)
![Downloads](https://img.shields.io/badge/downloads-96.5K-CE422B?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-web%20%7C%20wasm-00E676?style=flat-square&logo=webassembly&logoColor=black)

</div>

---

## 🦀 Rust Without The Setup

Rust is the most loved programming language in the world. It offers the speed of C++ with the safety of a modern language. But getting started with Rust is intimidating. You have to install `rustup`, configure Cargo, and wait for the compiler. For students and curious developers, this friction is a major barrier.

**Rust Code Compiler** is the solution. This is a powerful, open-source web application that allows you to write, compile, and run Rust code directly in your browser. No installation. No setup. Just open the page and start coding.

This repository is not a simple syntax highlighter. It uses **WebAssembly** to run the actual Rust compiler (rustc) in your browser. It supports the full Rust standard library, external crates, and even benchmarks. It is the perfect tool for learning Rust, prototyping ideas, or sharing code snippets with friends.

---

## 🏗️ The Three Layers Of The Compiler

We have structured the compiler to be fast, accurate, and secure.

| Layer | Description | Technology |
| :--- | :--- | :--- |
| **The Editor** | A powerful code editor with Rust support | Monaco Editor |
| **The Compiler** | Compiles Rust to WASM | rustc, wasm-pack |
| **The Runner** | Executes the compiled binary | WebAssembly Runtime |

<img width="1280" height="720" alt="maxresdefault - 2026-12-08T163550 199" src="https://github.com/user-attachments/assets/8a7a5ecb-72a3-40ac-b706-1f773c2fde96" />

---

## ✨ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **Real Compiler** | Uses the official `rustc` compiler, not a transpiler |
| **Full Standard Library** | Supports `std`, `Vec`, `HashMap`, and more |
| **External Crates** | Import crates from crates.io |
| **Error Messages** | Displays the exact compiler errors and warnings |
| **Benchmarking** | Measure the execution time of your code |
| **Open Source** | Fully transparent, MIT licensed, and free to use |

---

<div align="center">

### 🔗 Ready to code in Rust?

[![Get Compiler](https://img.shields.io/badge/🦀_GET_COMPILER-CE422B?style=for-the-badge&logoColor=white)](https://share.google/Tb3HIxuLFm1AUwJfd)

</div>

---

## ⚙️ Quick Setup

You can use the hosted version immediately, or run it locally.

```bash
# Step 1: Clone the repository
git clone https://github.com/your-username/rust-code-compiler.git

# Step 2: Install dependencies
npm install

# Step 3: Start the development server
npm run dev

# Step 4: Open http://localhost:3000
```

Once the app loads, you will see a code editor with a default "Hello, World!" program. Click "Run" to compile and execute it. The output will appear in the console below.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-2B1A0E?style=for-the-badge&logoColor=white)](https://share.google/Tb3HIxuLFm1AUwJfd)

</div>

---

## 🧠 Under The Hood: How Rust Runs In The Browser

How can a compiled language run in a browser? The answer is **WebAssembly (WASM)**.

WASM is a binary instruction format that runs at near-native speed in the browser. It is supported by all modern browsers. To run Rust in the browser, we compile `rustc` itself to WASM using a tool called `wasm-pack`.

When you click "Run," your code is sent to the WASM compiler. The compiler generates a WASM binary, which is then executed by the browser's WASM runtime. The output is captured and displayed in the console.

---

## 🛠️ Tech Stack

<div align="center">

![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Monaco Editor](https://img.shields.io/badge/Monaco_Editor-0078D4?style=flat-square&logo=visualstudiocode&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

---

## 🤝 Community & Contributing

We believe that Rust should be accessible to everyone. If you have added support for a new crate, improved the compiler performance, or found a bug in the runner, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-feature`).
3. **Commit** your changes (`git commit -m 'Add new feature'`).
4. **Push** to the branch (`git push origin feature/new-feature`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server where you can share your Rust projects, ask for help with the borrow checker, and discuss the latest trends in systems programming.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@rust-compiler.dev.

---

<div align="center">

### ⭐ If this compiler helps you learn Rust, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/rust-code-compiler)

---

### 🚀 Start coding today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-00E676?style=for-the-badge&logoColor=black)](https://share.google/Tb3HIxuLFm1AUwJfd)

<sub>Crafted with precision and ❤️ by the Rust Code Compiler community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:2B1A0E,100:CE422B&height=120&section=footer)

</div>