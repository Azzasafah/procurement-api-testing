# QA Portfolio — Backend Procurement API Testing

API Testing portfolio menggunakan Postman untuk menguji Backend Procurement System berbasis REST API.
Portfolio ini mencakup automation testing, positive & negative testing, response validation, authentication testing, workflow procurement, serta reporting menggunakan Newman.

---

## 📌 Project Overview

Project ini dibuat untuk mendemonstrasikan kemampuan:

* API Testing
* Automation Testing
* Postman Collection Management
* Environment Management
* Response Assertion
* Authentication & Authorization Testing
* CRUD API Testing
* Workflow Testing
* Newman CLI Reporting

Collection ini menguji berbagai endpoint Procurement System seperti:

* Authentication
* User Management
* Department
* Vendor
* Stock
* Procurement Request
* Procurement Order
* Reporting API

Berdasarkan collection Postman yang diupload 

---

# 🛠 Tech Stack

* Postman
* Newman
* JavaScript (Postman Test Scripts)
* REST API
* JSON
* HTML Reporter

---

# 📂 Project Structure

```txt
qa-procurement-portfolio/
├── collections/
│   └── QA Portfolio - Backend Procurement.postman_collection.json
│
├── environments/
│   └── local.postman_environment.json
│
├── reports/
│   ├── html/
│   │   └── newman-report.html
│   │
│   └── json/
│       └── newman-report.json
│
├── docs/
│   ├── test-plan.md
│   └── bug-report-template.md
│
└── README.md
```

---

# ✅ Testing Coverage

## 🔐 Authentication Testing

* Login Valid
* Login Invalid Password
* Login Empty Email
* Register User
* Duplicate Email Validation
* Get Current User
* Unauthorized Access
* Logout Testing

---

## 👤 User Management Testing

* Get All Users
* Get User By ID
* Create User
* Update User
* Update Role
* Delete User
* Invalid Role Validation
* Unauthorized Testing

---

## 🏢 Department Testing

* Get All Departments
* Get Department By ID
* Create Department
* Update Department
* Delete Department
* Validation Testing

---

## 🏪 Vendor Testing

* Get All Vendors
* Get Vendor By ID
* Create Vendor
* Update Vendor
* Delete Vendor
* Invalid Email Validation

---

## 📦 Stock Testing

* Get All Stocks
* Get Stock By ID
* Quantity Validation
* Data Type Validation

---

## 📑 Procurement Request Workflow

* Create Request
* Submit Request
* Approve Request
* Reject Request
* Procurement Process
* Status Validation
* Business Workflow Validation

---

## 📊 Reporting API Testing

* Dashboard Summary
* Average Lead Time
* Category Per Month
* Manager Authorization Testing

---

# 🧪 Assertion Examples

Collection ini menggunakan assertion seperti:

```javascript
pm.response.to.have.status(200);

pm.expect(pm.response.responseTime)
    .to.be.below(3000);

pm.expect(jsonData.result)
    .to.have.property('status');
```

Diambil dari test scripts pada collection Postman 

---

# 🚀 Running with Newman

## Install Newman

```bash
npm install -g newman
```

## Install HTML Reporter

```bash
npm install -g newman-reporter-htmlextra
```

---

## Run Collection

### Git Bash

```bash
newman run "collections/QA Portfolio - Backend Procurement.postman_collection.json" \
-e "environments/local.postman_environment.json" \
-r cli,htmlextra,json \
--reporter-htmlextra-export "reports/html/newman-report.html" \
--reporter-json-export "reports/json/newman-report.json"
```

---

# 📈 Newman Report

Collection mendukung:

* CLI Report
* JSON Report
* HTML Dashboard Report

Contoh:

```txt
Total Requests : 60
Total Assertions : 161
```

---

# 🔒 Environment Variables

Environment digunakan untuk menyimpan:

* Base URL
* Access Token
* User ID
* Vendor ID
* Department ID
* Request ID

Contoh variable:

```json
{
  "key": "baseUrl",
  "value": "http://localhost:8000"
}
```

---

# 🎯 QA Skills Demonstrated

* API Automation Testing
* REST API Validation
* CRUD Testing
* Positive & Negative Testing
* Authorization Testing
* Workflow Testing
* Response Schema Validation
* Test Assertion
* Test Documentation
* Automation Reporting
* Environment Configuration

---

# 📷 Sample Report

HTML report generated using Newman Reporter:

```txt
reports/html/newman-report.html
```

---

# 👨‍💻 Author

QA Portfolio Project - Muhammad Hafizh Azzasafah
Backend Procurement API Testing
Created for QA Engineer Portfolio Demonstration
