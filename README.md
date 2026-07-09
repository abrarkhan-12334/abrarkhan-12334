from pathlib import Path

content = """# Abrar Khan

Computer Science student with a strong interest in software development, problem solving, and AI.  
I enjoy building my skills across programming, systems, databases, and machine learning.

## About Me
- **Name:** Abrar Khan
- **Field:** Computer Science
- **Focus Areas:** Programming, Data Structures, Operating Systems, Databases, Machine Learning, and Deep Learning

## Skills
- **C++**
- **Data Structures**
- **Operating Systems**
- **Database Systems**
- **Python**
- **Machine Learning**
- **Deep Learning**

## Current Goals
- Strengthen problem-solving and software engineering skills
- Build practical projects in machine learning and deep learning
- Improve knowledge of system design, databases, and operating systems
- Contribute to meaningful technical projects

## Connect
Feel free to explore my work and projects here on GitHub.
"""

path = Path("/mnt/data/README.md")
path.write_text(content, encoding="utf-8")
print(f"Saved to {path}")
