# phpDocumentor Documentation Tool
## Installation Process
### Follow the steps here to install phpDoc: [Installation Process](https://docs.phpdoc.org/guide/getting-started/installing.html#installation)

# How to Use
### Follow the steps shown here to learn how to generate documentation from php source codes using the phpDoc documentation tool: [How to use](https://docs.phpdoc.org/guide/getting-started/generating-documentation.html#generating-documentation)

## Source Code Documentation Example(implemented with Model, Controller and Routes):
### Source Code(review Model):
```
/**
 * @typedef {Object} Doctor
 * @property {mongoose.Types.ObjectId} doctor_id - The unique identifier for the doctor.
 * @property {string} name - The full name of the doctor.
 * @property {string} department - The department to which the doctor belongs.
 * @property {string} degree - The academic qualifications of the doctor.
 * @property {string} specialization - The medical specialization of the doctor.
 */

/**
 * Schema representing a doctor in the system.
 * @type {mongoose.Schema<Doctor>}
 */
const doctorSchema = new mongoose.Schema({
  /**
   * The unique identifier for the doctor.
   * @type {mongoose.Schema.Types.ObjectId}
   * @required
   */
  doctor_id: {
    type: mongoose.Schema.Types.ObjectId,
    required: true,
    auto: true,
  },

  /**
   * The full name of the doctor.
   * @type {string}
   * @required
   */
  name: {
    type: String,
    required: true,
  },

  /**
   * The department to which the doctor belongs.
   * @type {string}
   * @required
   */
  department: {
    type: String,
    required: true,
  },

  /**
   * The academic qualifications of the doctor.
   * @type {string}
   * @required
   */
  degree: {
    type: String,
    required: true,
  },

  /**
   * The medical specialization of the doctor.
   * @type {string}
   * @required
   */
  specialization: {
    type: String,
    required: true,
  },
});

/**
 * Doctor model for interacting with doctors in the database.
 * @type {mongoose.Model<Doctor>}
 */
const Doctor = mongoose.model('Doctor', doctorSchema);

export default Doctor;

```

### Source Code(review Controller):
```
/**
 * @typedef {Object} PatientPage
 * @property {string} background_image - Path to the background image for the page.
 * @property {string} container_style - CSS styles for the container and form elements.
 * @property {string} bootstrap_css - URL of the Bootstrap CSS framework.
 * @property {string} popper_js - URL of the Popper.js library.
 * @property {string} bootstrap_js - URL of the Bootstrap JavaScript library.
 */

/**
 * Patient Registration Page
 * @type {PHP Script}
 */

/**
 * Starts a session to maintain user login state.
 * @function session_start
 */
session_start();

/**
 * Ensures only logged-in admin users can access the page.
 * @condition If the session is not valid or user type is not "Admin".
 * @redirect {login.php}
 */
if (!isset($_SESSION["loggedin"]) || $_SESSION["loggedin"] !== true || $_SESSION["user_type"] != "Admin") {
    $message = "Require Admin Access";
    echo "<script>
    alert('$message');
    window.location.href='login.php';
    </script>";
    exit;
}

/**
 * Enables error reporting for debugging purposes.
 * @global
 */
error_reporting(E_ALL);
ini_set('display_errors', 1);

/**
 * Handles form submission for patient registration.
 * @event POST.submit
 */
if (isset($_POST['submit'])) {
    include "connect.php";

    /**
     * Escapes user input to prevent SQL injection.
     * @method mysqli_real_escape_string
     */
    $Patient_ID = mysqli_real_escape_string($conn, $_POST['Patient_ID']);
    $Patient_Name = mysqli_real_escape_string($conn, $_POST['Patient_Name']);
    $Patient_Age = mysqli_real_escape_string($conn, $_POST['Patient_Age']);
    $Patient_Gender = mysqli_real_escape_string($conn, $_POST['Patient_Gender']);
    $Patient_Contact_Number = mysqli_real_escape_string($conn, $_POST['Patient_Contact_Number']);
    $Doctor_ID = mysqli_real_escape_string($conn, $_POST['Doctor_ID']);
    $Admission_ID = mysqli_real_escape_string($conn, $_POST['Admission_ID']);

    /**
     * Inserts the new patient record into the database.
     * @table patient
     */
    $sql = "INSERT INTO patient (Patient_ID, Patient_Name, Patient_Age, Patient_Gender, Patient_Contact_Number, Doctor_ID, Admission_ID) 
            VALUES ('$Patient_ID', '$Patient_Name', '$Patient_Age', '$Patient_Gender', '$Patient_Contact_Number', '$Doctor_ID', '$Admission_ID')";

    /**
     * Redirects to the patient list page upon successful insertion.
     * @redirect {patient.php}
     * @error Logs any SQL query errors.
     */
    if (mysqli_query($conn, $sql)) {
        header('Location: patient.php');
        exit();
    } else {
        echo 'Query error: ' . mysqli_error($conn);
    }
}

/**
 * Includes the header file for consistent page layout.
 * @includes {header.php}
 */
include("header.php");

?>

/**
 * Links the Bootstrap CSS framework for styling.
 * @link {https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css}
 */
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css">

/**
 * Styles for the patient registration page.
 * @style
 * @property {string} background_image URL of the page's background image.
 * @property {string} container_color Light background with opacity.
 * @property {string} container_padding Padding of 20px.
 * @property {string} container_border Styling for the border and card layout.
 */
<body style="background-image: url(img/patientprofile.jpeg);background-size: cover;background-repeat: no-repeat;">
    <div class="container p-5 my-5 bg-light opacity-100 border-info card h-100 border border-5">
        <h3 class="text-center">Register New Patient</h3>
        <div class="w-50 mx-auto p-3 border text-center border-info card h-100 border border-2">
            <form method="POST" action="">
                <div class="mb-3">
                    <label for="Patient_ID" class="form-label">Patient ID</label>
                    <input type="number" class="form-control" name="Patient_ID" required>
                </div>
                <div class="mb-3">
                    <label for="Patient_Name" class="form-label">Patient Name</label>
                    <input type="text" class="form-control" name="Patient_Name" required>
                </div>
                <div class="mb-3">
                    <label for="Patient_Age" class="form-label">Patient Age</label>
                    <input type="number" class="form-control" name="Patient_Age" required>
                </div>
                <div class="mb-3">
                    <label for="Patient_Gender" class="form-label">Patient Gender</label>
                    <input type="text" class="form-control" name="Patient_Gender" required>
                </div>
                <div class="mb-3">
                    <label for="Patient_Contact_Number" class="form-label">Patient Contact Number</label>
                    <input type="number" class="form-control" name="Patient_Contact_Number" required>
                </div>
                <div class="mb-3">
                    <label for="Doctor_ID" class="form-label">Doctor ID</label>
                    <input type="number" class="form-control" name="Doctor_ID" required>
                </div>
                <div class="mb-3">
                    <label for="Admission_ID" class="form-label">Admission ID</label>
                    <input type="number" class="form-control" name="Admission_ID" required>
                </div>
                <button type="submit" name="submit" value="Submit" class="btn btn-primary">Submit</button>
            </form>
        </div>
    </div>

/**
 * Includes the Popper.js library for Bootstrap functionality.
 * @link {https://cdn.jsdelivr.net/npm/@popperjs/core@2.11.8/dist/umd/popper.min.js}
 */
<script src="https://cdn.jsdelivr.net/npm/@popperjs/core@2.11.8/dist/umd/popper.min.js" 
        integrity="sha384-oBqDVmMz4fnFO9gybBYC0j1A6rHgTTT7Jc0K0JA2Q8ujG5fGiiZh6E5F/n0KhD6L" 
        crossorigin="anonymous"></script>

/**
 * Includes the Bootstrap JavaScript framework for interactivity.
 * @link {https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.min.js}
 */
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.min.js" 
        integrity="sha384-pprn3073KE6tl6vrKNv7OQAdhv24lWZ6O1AqP2aJ/jSkpzT9HfmgJ7A91t6Gevu" 
        crossorigin="anonymous"></script>
</body>
</html>

```

### Source Code(review Routes):
```
/**
 * @typedef {Object} HospitalPage
 * @property {string} background_image - Path to the background image for the page.
 * @property {string} container_style - CSS styles for the container element.
 * @property {string} bootstrap_css - URL of the Bootstrap CSS framework.
 * @property {string} popper_js - URL of the Popper.js library.
 * @property {string} bootstrap_js - URL of the Bootstrap JavaScript library.
 */

/**
 * Hospital Information Page
 * @type {PHP Script}
 */

/**
 * Includes the database connection file.
 * @includes {connect.php}
 */
include("connect.php");

/**
 * Includes the header file for the webpage layout.
 * @includes {header.php}
 */
include("header.php");

/**
 * Links the Bootstrap CSS framework for styling.
 * @link {https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css}
 */
?>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css">

/**
 * Styles for the hospital page.
 * @style
 * @property {string} background_image URL of the page's background image.
 * @property {string} background_size 'cover' for full coverage of the page.
 * @property {string} background_position 'center' for proper alignment.
 * @property {string} container_color White background with opacity.
 * @property {string} container_padding Padding of 20px.
 * @property {string} container_border_radius Rounded corners for aesthetic design.
 */
<style>
    body {
        background-image: url('img/hospitalback.jpeg'); /* Background image path */
        background-size: cover;
        background-position: center;
        background-repeat: no-repeat;
        height: 100vh;
        margin: 0;
        padding: 0;
    }
    .container {
        background-color: rgba(255, 255, 255, 0.8); /* White background with opacity */
        padding: 20px;
        border-radius: 10px;
    }
</style>

/**
 * Includes the Popper.js library for Bootstrap functionality.
 * @link {https://cdn.jsdelivr.net/npm/@popperjs/core@2.11.8/dist/umd/popper.min.js}
 */
<script src="https://cdn.jsdelivr.net/npm/@popperjs/core@2.11.8/dist/umd/popper.min.js" 
        integrity="sha384-oBqDVmMz4fnFO9gybBYC0j1A6rHgTTT7Jc0K0JA2Q8ujG5fGiiZh6E5F/n0KhD6L" 
        crossorigin="anonymous"></script>

/**
 * Includes the Bootstrap JavaScript framework for interactivity.
 * @link {https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.min.js}
 */
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.min.js" 
        integrity="sha384-pprn3073KE6tl6vrKNv7OQAdhv24lWZ6O1AqP2aJ/jSkpzT9HfmgJ7A91t6Gevu" 
        crossorigin="anonymous"></script>

```
![image](https://github.com/user-attachments/assets/26161ac7-4cae-4779-925f-ac6d3a30d436)

