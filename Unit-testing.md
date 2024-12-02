# Unit Test

## For unit testing we used procedural PHP in VS Code

<img width="852" alt="Screenshot 2024-12-03 at 2 40 08 AM" src="https://github.com/user-attachments/assets/a2ea535c-d97e-465c-bbd6-3e7011f5948e">

## Test Code For Admin User

```<?php
if (session_status() === PHP_SESSION_NONE) {
    session_start();
}

include(__DIR__ . "/../connect.php");
// Include your actual database connection file

// Test: Database Connection
if ($conn) {
    echo "Database connection test: PASSED<br>";
} else {
    echo "Database connection test: FAILED<br>";
}
session_start();

if ($_SESSION["user_type"] === "Admin") {
    echo "Admin UI visibility test: PASSED<br>";
} else {
    echo "Admin UI visibility test: FAILED<br>";
}

?>
```

<img width="441" alt="Screenshot 2024-12-03 at 2 42 25 AM" src="https://github.com/user-attachments/assets/992decaa-6d06-4333-b9d3-80499c920ccb">

## Test Code For Doctor User

```
<?php
if (session_status() === PHP_SESSION_NONE) {
    session_start();
}

include(__DIR__ . "/../connect.php");
// Include your actual database connection file

// Test: Database Connection
if ($conn) {
    echo "Database connection test: PASSED<br>";
} else {
    echo "Database connection test: FAILED<br>";
}
session_start();

if ($_SESSION["user_type"] === "Doctor") {
    echo "Doctor UI visibility test: PASSED<br>";
} else {
    echo "Doctor UI visibility test: FAILED<br>";
}

?>
```
<img width="441" alt="Screenshot 2024-12-03 at 2 48 47 AM" src="https://github.com/user-attachments/assets/80ff9e39-ac21-4bc2-9bab-2f60158d4bed">

## Test Code For Nurse User

```
<?php
if (session_status() === PHP_SESSION_NONE) {
    session_start();
}

include(__DIR__ . "/../connect.php");
// Include your actual database connection file

// Test: Database Connection
if ($conn) {
    echo "Database connection test: PASSED<br>";
} else {
    echo "Database connection test: FAILED<br>";
}
session_start();

if ($_SESSION["user_type"] === "Nurse") {
    echo "Nurse UI visibility test: PASSED<br>";
} else {
    echo "Nurse UI visibility test: FAILED<br>";
}

?>
```
<img width="441" alt="Screenshot 2024-12-03 at 2 48 47 AM" src="https://github.com/user-attachments/assets/86f1bd78-3ec9-4c05-a0ee-1d664d3b3840">

## Test Code For Patient User
```
<?php
if (session_status() === PHP_SESSION_NONE) {
    session_start();
}

include(__DIR__ . "/../connect.php");
// Include your actual database connection file

// Test: Database Connection
if ($conn) {
    echo "Database connection test: PASSED<br>";
} else {
    echo "Database connection test: FAILED<br>";
}
session_start();

if ($_SESSION["user_type"] === "Patient") {
    echo "Patient UI visibility test: PASSED<br>";
} else {
    echo "Patient UI visibility test: FAILED<br>";
}

?>
```
<img width="441" alt="Screenshot 2024-12-03 at 2 48 47 AM" src="https://github.com/user-attachments/assets/9496fb05-f02e-4e5c-97c3-d386478da6c4">





