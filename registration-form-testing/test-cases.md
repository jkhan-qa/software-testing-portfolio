
# Registration Form – Test Cases

## Project Overview
**Project:** Registration Form Testing  
**Tester:** J. Khan  
**Testing Type:** Manual Functional Testing  
**Module:** User Registration  

## Objective
To verify that the registration form accepts valid information and displays appropriate validation messages for invalid or missing information.

## Test Cases

### TC-01: Valid Registration
**Steps:**
1. Open the registration page.
2. Enter a valid name.
3. Enter a valid email.
4. Enter a valid password.
5. Confirm the password.
6. Click Register.

**Expected Result:** Registration should complete successfully.

**Status:** 
**Actual Result:** The form accepted the entered information and displayed a successful submission confirmation with a summary of the submitted data.

**Status:** PASSED

**Evidence:** Screenshot of the successful submission confirmation.


---

### TC-02: Empty Registration Form
**Steps:**
1. Open the registration page.
2. Leave all fields empty.
3. Click Register.

**Expected Result:** Required field validation messages should appear.

**Status:** 
**Actual Result:** The form displayed red validation borders and warning icons for required fields. Submission was prevented.

**Status:** PASSED

**Evidence:** Screenshot of the form showing validation indicators and blocked submission.


---

### TC-03: Invalid Email Address
**Steps:**
1. Enter a valid name.
2. Enter an invalid email address.
3. Complete the remaining fields.
4. Click Register.

**Expected Result:** An appropriate email validation message should appear.

**Status:** Not Run

---

### TC-04: Password Mismatch
**Steps:**
1. Enter valid registration details.
2. Enter a password.
3. Enter a different password in Confirm Password.
4. Click Register.

**Expected Result:** An error message should inform the user that passwords do not match.

**Status:** Not Run

---

### TC-05: Missing Confirm Password
**Steps:**
1. Complete all required fields.
2. Enter a password.
3. Leave Confirm Password empty.
4. Click Register.

**Expected Result:** An error message should request password confirmation. Registration should not proceed.

**Status:** Not Run

---

### TC-06: Missing Name
**Steps:**
1. Leave the name field empty.
2. Complete all other required fields.
3. Click Register.

**Expected Result:** A validation message should request the name.

**Status:** Not Run

---

### TC-07: Missing Email
**Steps:**
1. Enter a valid name.
2. Leave the email field empty.
3. Complete the remaining fields.
4. Click Register.

**Expected Result:** A validation message should request the email address.

**Status:** Not Run

---

### TC-08: Password Field Security
**Steps:**
1. Open the registration page.
2. Enter a password.

**Expected Result:** Password characters should be hidden or masked.

**Status:** Not Run

---

### TC-09: Duplicate Email Address
**Steps:**
1. Enter an email address already registered.
2. Complete the remaining required fields.
3. Click Register.

**Expected Result:** The system should display an appropriate duplicate email message.

**Status:** Not Run

---

### TC-10: Password Visibility
**Steps:**
1. Enter a password.
2. Click the Show Password option, if available.

**Expected Result:** The password should become visible when the option is enabled.

**Status:** Not Run

---

## Testing Summary

**Total Test Cases:** 10  
**Executed:** 0  
**Passed:** 0  
**Failed:** 0  
**Not Run:** 10

Note: These are planned test cases. Actual results will be recorded after execution on a suitable test application.
