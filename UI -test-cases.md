# UI Test Cases – SauceDemo Login Page

## TC-01 Valid login

**Precondition:** Login page is open

**Steps:**
1. Enter valid username
2. Enter valid password
3. Click Login

**Expected Result:**
- User is redirected to products page


## TC-02 Invalid password

**Precondition:** Login page is open

**Steps:**
1. Enter valid username
2. Enter invalid password
3. Click Login

**Expected Result:**
- Error message is displayed
- User is not logged in


## TC-03 Empty fields

**Precondition:** Login page is open

**Steps:**
1. Leave username empty
2. Leave password empty
3. Click Login

**Expected Result:**
- Validation error is displayed


## TC-04 Only username

**Precondition:** Login page is open

**Steps:**
1. Enter username
2. Leave password empty
3. Click Login

**Expected Result:**
- Error message is displayed


## TC-05 Button behavior

**Precondition:** Login page is open

**Steps:**
1. Click Login multiple times

**Expected Result:**
- System handles request correctly
- No multiple logins occur