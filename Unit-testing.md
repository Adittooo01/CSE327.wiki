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

?>```



<img width="441" alt="Screenshot 2024-12-03 at 2 42 25 AM" src="https://github.com/user-attachments/assets/9c7a4fc4-c8d1-4331-99ad-19da0bcf5a00">


