## Documentation Style
* [Markdown HowTo](https://guides.github.com/features/mastering-markdown/)

## Python
### Project Layout
```
    .
    ├── main.py                 # Entry point
    ├── src                     # Source files
    │   └── ... .py             # File names should be lowercase 
    ├── requirements.txt        # List of packages to be installed using (pip install -r requirements.txt)
    ├── README.md               # Overview of the project
    └── Dockerfile              # For building docker images
```

### Source File Guide
* Используем пробелы
* Оставляем комменты к функциям и сложным участкам кода
* Оборачиваем в классы везде где возможно
* Используем простые и понятные имена для переменных, функций и классов (максимально интуитивные наименования)
