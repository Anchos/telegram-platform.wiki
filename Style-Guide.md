## Project layout

    .
    ├── main.py                 # Entry point
    ├── src                     # Source files
    │   └── ... .py             # File names should be lowercase 
    ├── requirements.txt        # List of packages to be installed using (pip install -r requirements.txt)
    ├── README.md               # Overview of the project
    └── Dockerfile              # For building docker images

## Source File Guide

* **Используем только TABы**

* Оставляйте комменты

Include these lines at the top of every source file:

    #!/usr/bin/env python3
    # -*- coding: utf-8 -*-

* Оборачивайте в классы везде где возможно.

* Используйте нормальные имена для переменных, функций и классов.