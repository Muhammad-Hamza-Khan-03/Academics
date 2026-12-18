# FAST-NUCES BS Data Science Study Material: Notes, Labs, Assignments and Past Papers (Semesters IV to VIII)

A collection of course material from my BS in Data Science at FAST-NUCES (National University of Computer and Emerging Sciences), Lahore campus. It covers semesters IV to VIII: lecture slides, lab code, assignments with solutions, mid-term and final past papers, and Jupyter notebooks. It is meant to help FAST students and anyone self-studying these subjects find worked examples and past exam questions in one place.

**Topics:** FAST-NUCES, FAST Lahore, BS Data Science, past papers, lab manuals, lecture slides, database systems, SQL, big data, MapReduce, mrjob, data warehousing, business intelligence, data analysis and visualization, design and analysis of algorithms, operating systems, C programming, artificial intelligence, minimax, data mining, perceptron, customer churn prediction, natural language processing, parallel and distributed computing, OpenMP, MPI, pthreads, cloud computing, computer networks, information security, generative AI, web programming, Jupyter notebooks, Python.

## How it is organised

```mermaid
flowchart LR
    R[FAST-NUCES/] --> S4[Semester IV]
    R --> S5[Semester V]
    R --> S6[semester VI]
    R --> S7[semester VII]
    R --> S8[semester VIII]
    S4 --> C[Course folder]
    S5 --> C
    S6 --> C
    S7 --> C
    S8 --> C
    C --> SL[Slides / lecture notes]
    C --> LB[Labs and code]
    C --> AS[Assignments]
    C --> PP[Past papers<br/>Mid 1, Mid 2, Final]
```

Each course folder is split by exam period where that helps (for example `MID 1`, `MID 2`, `After MID2`).

## Courses

| Semester | Course | What you will find |
|---|---|---|
| IV | Advanced Statistics | Slides (including non-parametric tests), assignment |
| IV | Big Data | Python labs, MapReduce with `mrjob`, clustering on Mall Customers data, assignment |
| IV | Databases | Lecture notes and slides, practice problems, past papers |
| V | Data Analysis and Visualization | Jupyter notebooks, labs, assignments |
| V | Data Warehousing and Business Intelligence | Slides by exam period, past papers |
| V | Design and Analysis of Algorithms | Slides, assignments with solutions, past papers |
| V | Operating Systems | C code and labs, slides, past papers |
| V | Technical and Business Writing | Slides, past papers |
| VI | Artificial Intelligence | Code labs (including minimax), slides |
| VI | Data Mining | Labs (including a perceptron), telecom customer churn EDA and prediction notebook, assignments |
| VI | Natural Language Processing | Four assignments as notebooks, slides, past papers |
| VI | Parallel and Distributed Computing | C and C++ code with OpenMP, MPI and pthreads, assignments, slides |
| VI | Sociology | Slides and notes |
| VII | Cloud Computing | Slides by exam period, quizzes |
| VII | Computer Networks | Assignments, labs with solutions, past papers |
| VII | Information Security | Assignments, material after Mid 2 |
| VII | Professional Practices in IT | Course material |
| VIII | Generative AI | Assignments (including MNIST EDA), lectures |
| VIII | Web Programming | Assignment, lecture slides |
| VIII | Entrepreneurship, International Relations | Course material |

In total there are about 2,000 files: mostly PDFs, Word and PowerPoint files, about 60 Jupyter notebooks and about 130 C and C++ source files.

## How to use it

The repository is about 2 GB. To download only one course instead of everything, use a sparse checkout:

```bash
git clone --filter=blob:none --sparse https://github.com/Muhammad-Hamza-Khan-03/academics.git
cd academics
git sparse-checkout set "FAST-NUCES/semester VI/Parallel Distributed Computing"
```

Notebooks open in Jupyter, VS Code or Google Colab. C programs with OpenMP build with `gcc -fopenmp file.c`; MPI programs build with `mpicc` and run with `mpirun -np 4 ./a.out`.

## Notes

- Slides, books and past papers belong to their original authors and to FAST-NUCES. They are shared here for study only.
- My own work is in the labs, code and assignment solutions. Use it to learn, not to submit as your own.
- Folder names are kept as they were during the degree, including some spelling mistakes, so existing links keep working.

## Author

Muhammad Hamza Khan, Full-Stack AI Engineer, Lahore, Pakistan · [Portfolio](https://muhammadhamzakhan.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/muhammadhamzakhan/) · [GitHub](https://github.com/Muhammad-Hamza-Khan-03)
