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
## 2.3 Function names
* Function names should follow camelCase convention.
* Use descriptive names to indicate the purpose of the function.
```
function printTable($sql, $con){
    if($sql){
        $result = mysqli_query($con, $sql);
```
## 2.4 Class names
1. Class names should be written in PascalCase.
2. Use descriptive names that indicate the purpose of the class.
```
connect.php
```
# 3. Indentation
1. Class names should be written in PascalCase.
2. Use descriptive names that indicate the purpose of the class.
```
if ($row = $result->fetch_assoc()) {
            echo "<tr>";
            foreach($row as $col => $val)
            {
                echo "<th> $col </th>";
                //echo "Column name: $col, Column Value: $val<br>";
            }
            echo "</tr></thead>";
        }
```
# 4. Spacing
1. Place a space between operators, assignments, and their operands.
2. Consistent spacing should be used for clarity and readability.
```
if(!isset($_SESSION["loggedin"]) || $_SESSION["loggedin"] !== true)
```
# 5. Include
1. No spacing when importing a class
```
include("connect.php");
```
# 6. Brackets
1. Use brackets with single space within all in/else conditions
```
if (isset($_POST['delete'])) {
    $id_to_delete = mysqli_real_escape_string($conn, $_POST['id_to_delete']);
    $sql = "DELETE FROM installment WHERE Installment_ID = $id_to_delete";

    if (mysqli_query($conn, $sql)) {
        header('Location: installment.php');
        exit();
    } else {
        echo 'Query error: ' . mysqli_error($conn);
    }
}
```
# 7. Error
1. Error message should be clear with proper spacing.
```
 echo 'Query error: ' . mysqli_error($conn);
```