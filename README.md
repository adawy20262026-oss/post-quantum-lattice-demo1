# 🔐 Post-Quantum Lattice Cryptography Demo

> **A practical Python implementation demonstrating the mathematical intuition behind lattice-based post-quantum cryptography.**

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Educational](https://img.shields.io/badge/Purpose-Educational-success)
![Post-Quantum](https://img.shields.io/badge/Post--Quantum-Cryptography-purple)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📖 Overview

This project provides a simple educational implementation of **lattice-based cryptography**, one of the leading foundations of modern **Post-Quantum Cryptography (PQC)**.

Unlike RSA or Elliptic Curve Cryptography, lattice-based systems rely on difficult mathematical problems that are believed to remain secure even against quantum computers.

The objective of this repository is **education**, helping students and software engineers understand the mathematical intuition before studying production-grade algorithms such as **CRYSTALS-Kyber**.

---

## ✨ Features

- ✅ Simple Python implementation
- ✅ Vector operations
- ✅ Private lattice basis
- ✅ Public lattice basis
- ✅ Shared secret simulation
- ✅ Beginner-friendly code
- ✅ Well documented

---

## 📂 Project Structure

```text
post-quantum-lattice-demo1/

│── lattice_demo.py
│── README.md
│── LICENSE
│── requirements.txt
```

---

## 🧮 Mathematical Idea

The implementation demonstrates four fundamental concepts:

1. Generate a private lattice basis.
2. Transform it into a public lattice.
3. Generate a shared secret.
4. Show why recovering the private basis is computationally difficult.

Although the implementation uses only two-dimensional vectors, the same mathematical principles extend to high-dimensional lattices used in modern post-quantum cryptography.

---

## 🚀 Running the Project

Clone the repository:

```bash
git clone https://github.com/adawy20262026-oss/post-quantum-lattice-demo1.git
```

Go to the project directory:

```bash
cd post-quantum-lattice-demo1
```

Run:

```bash
python lattice_demo.py
```

No external packages are required.

---

## 📸 Example Output

```text
Private Basis

v1 = [1, 0]
v2 = [0, 1]

Public Basis

[51, 73]

Shared Secret

[7242, 10366]
```

---

## ⚠ Disclaimer

This repository **does not implement**:

- CRYSTALS-Kyber
- NTRU
- Falcon
- Dilithium

It is **only an educational demonstration** designed to explain the mathematical intuition behind lattice-based cryptography.

---

## 🎯 Learning Objectives

After completing this project you should understand:

- Vector arithmetic
- Linear combinations
- Lattice basis
- Public vs Private basis
- Shared secret generation
- The intuition behind post-quantum cryptography

---

## 📚 Recommended Background

A basic understanding of:

- Python
- Linear Algebra
- Vectors
- Matrices

is recommended.

---

## 🌍 Related Topics

- Scientific Python
- Applied Mathematics
- Numerical Methods
- Cybersecurity
- Cryptography
- Quantum Computing
- Post-Quantum Cryptography

---

## 👨‍💻 Author

**Ahmed Adawy**

Computational Nuclear Engineer

Scientific Python Developer

AI Engineering

Technical Writer

---

## 🌐 Connect

- GitHub  
  https://github.com/adawy20262026-oss

- Medium  
  https://medium.com/@anasahmedadawy

- DEV Community  
  https://dev.to/ahmedadawy625

- Hashnode  
  https://hashnode.com/@ai-architecture

- Substack  
  https://adawy2026.substack.com

- Leanpub  
  https://leanpub.com/u/anas-ahmedadawy

- LinkedIn  
  https://www.linkedin.com/in/ahmed-adawy-41a4ba321

---

## ⭐ Support

If you found this repository useful,

⭐ Star the repository

🍴 Fork it

📢 Share it

---

> **"Understanding the mathematics is the first step. Building the software is where engineering truly begins."**
