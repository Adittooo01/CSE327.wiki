[Coding standard.pdf](https://github.com/user-attachments/files/17485660/Coding.standard.pdf)
# 1. Introduction
In software development, coding standards refer to a set of guidelines and best practices that define how code should be written, formatted, and organized. These standards ensure consistency, maintainability, and readability across the codebase, particularly when multiple developers collaborate on a project.
# 2. Naming Conventions
## 2.1 Variable names
1. Variables should be named using snakeCase.
2. Descriptive and meaningful names should be used.
3. Avoid single-letter variable names.
```
$doctor_name = mysqli_real_escape_string($conn, $_POST['Doctor_Name']);
$department_id = mysqli_real_escape_string($conn, $_POST['Department_ID']);
```
## 2.2 Constants
* Contants will be written in camelcase.
```
$maxbed=300;
```

