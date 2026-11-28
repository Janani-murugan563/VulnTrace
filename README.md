# 🛡️ VulnTrace
### Intelligent C++ Code Vulnerability Detection, Analysis & Correction System

**VulnVision AI** is an intelligent code security analysis platform designed to identify, analyze, explain, and demonstrate vulnerabilities in C++ programs.

The system combines **Static Application Security Testing (SAST)** and **Dynamic Application Security Testing (DAST)** to detect potential security weaknesses and help developers understand how vulnerabilities occur and how to fix them.

Unlike traditional vulnerability scanners that simply display error messages, VulnVision AI focuses on making cybersecurity understandable, especially for beginner-level C++ programmers, through line-by-line explanations, visual vulnerability mapping, and corrected code suggestions.

---

## 🚀 Project Overview

VulnVision AI provides an interactive environment where users can:

- Submit and analyze C++ source code.
- Identify potential memory and code vulnerabilities.
- Perform static and dynamic security analysis.
- Detect and classify security weaknesses.
- Understand vulnerable statements through line-by-line explanations.
- Visualize vulnerability locations and execution flow.
- View corrected code with clear comparisons.
- Learn secure coding practices through understandable feedback.

---

## 🎯 Key Objectives

- Detect vulnerabilities in C++ programs.
- Combine SAST and DAST for comprehensive analysis.
- Explain technical security issues in beginner-friendly language.
- Visualize vulnerable code statements and their corrections.
- Demonstrate how vulnerabilities affect program execution.
- Encourage secure coding practices among developers.

---

## ⚙️ System Architecture – 7 Phases

| Phase | Module | Description |
|---|---|---|
| Phase 1 | User Interface | Interactive code editor and analysis dashboard |
| Phase 2 | Backend Integration | API-based communication and code processing |
| Phase 3 | SAST Engine | Static source-code vulnerability analysis |
| Phase 4 | DAST Engine | Dynamic execution and runtime vulnerability testing |
| Phase 5 | Vulnerability Correlation | Combining and correlating security findings |
| Phase 6 | Explanation & Correction | Line-by-line explanations and corrected code |
| Phase 7 | Visualization & Reporting | Vulnerability maps, results, and security reports |

---

## 🔍 Core Features

### 1. Static Application Security Testing (SAST)
- Analyzes source code without executing it.
- Identifies potentially unsafe functions and coding patterns.
- Detects suspicious memory operations and coding weaknesses.

### 2. Dynamic Application Security Testing (DAST)
- Executes controlled test programs.
- Uses runtime instrumentation and sanitizers.
- Identifies runtime errors and memory-related issues.

### 3. Vulnerability Detection
Focuses on identifying issues such as:

- Buffer Overflow
- Use-After-Free
- Double Free
- Memory Leaks
- Null Pointer Dereferencing
- Out-of-Bounds Access

### 4. Intelligent Code Explanation
- Explains vulnerable statements individually.
- Provides beginner-friendly descriptions.
- Identifies why a statement is unsafe.
- Suggests safer alternatives.

### 5. Visual Vulnerability Mapping
- Highlights vulnerable code lines.
- Displays corrected statements.
- Provides visual comparisons between vulnerable and secure code.
- Helps users understand the impact of security weaknesses.

### 6. Code Correction
- Displays corrected code.
- Explains the reason for each correction.
- Encourages secure programming practices.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, FastAPI |
| Programming Language Analysis | C++ |
| Compiler | GCC / G++ |
| Static Analysis | SAST |
| Dynamic Analysis | DAST |
| Runtime Testing | AddressSanitizer, UndefinedBehaviorSanitizer |
| API Communication | REST API |

---

## 🔄 System Workflow

1. User enters C++ source code.
2. The frontend sends the code to the backend.
3. The SAST engine analyzes the source code.
4. The DAST engine performs controlled runtime testing.
5. Security findings are correlated.
6. Vulnerabilities are classified and explained.
7. Corrected code and visual analysis are presented to the user.

---

## 💻 Installation and Execution

### Prerequisites
- Python 3.10+
- GCC / G++ compiler
- Visual Studio Code
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/VulnVision-AI.git
cd VulnVision-AI
```

### Step 2: Create Virtual Environment

```bash
python -m venv .venv
```

### Step 3: Activate Environment

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Run the Backend

```bash
uvicorn app.main:app --reload
```

### Step 6: Open API Documentation

```text
http://127.0.0.1:8000/docs
```

Open the frontend using the project's configured frontend entry point.

---

## 📊 Expected Output

The system provides:

- Vulnerability detection results.
- SAST and DAST analysis reports.
- Vulnerability severity and classification.
- Line-by-line code explanations.
- Vulnerable and corrected code comparison.
- Visual vulnerability mapping.
- Secure coding recommendations.

---

## 🎓 Target Users

- Beginner C++ programmers.
- Computer Science and Engineering students.
- Cybersecurity learners.
- Software developers.
- Secure coding researchers.

---

## 🌟 Project Highlights

- Combined Static and Dynamic Security Analysis.
- Beginner-Friendly Vulnerability Explanations.
- Visual Code Vulnerability Mapping.
- Automated Code Correction Suggestions.
- Controlled Runtime Vulnerability Demonstration.
- Seven-Phase Modular Architecture.

---

## 🔮 Future Enhancements

- Machine Learning-Based Vulnerability Classification.
- Explainable AI Integration.
- Support for additional programming languages.
- Advanced vulnerability prediction.
- Interactive execution-flow visualization.
- Detailed downloadable security reports.

---

## 👩‍💻 Project Information

**Project Name:** VulnVision AI  
**Domain:** Artificial Intelligence & Cybersecurity  
**Primary Language:** C++  
**Analysis Methods:** SAST and DAST  
**Architecture:** Seven-Phase Modular System

---

### 🔐 Making Code Security Understandable.

**VulnVision AI – Detect. Explain. Visualize. Secure.**
