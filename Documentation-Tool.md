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

### Source Code(review Routes):