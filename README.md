# UPI Payment Manager

A lightweight centralized payment management application designed to manage user details and initiate UPI payments through Google Pay (GPay).

The application stores user information locally in JSON files, displays registered users in a list, and generates UPI payment links to make collecting payments easier.

📱 Application Overview

The application provides a simple interface to manage users and collect payments using UPI.

Users can be added to a centralized list with their name, mobile number, and UPI ID. When selecting a user, the application generates a UPI payment link and opens Google Pay to complete the payment.

Payment records are maintained separately in a JSON file, organized by date and indexed for easier searching.

✨ Features
User Management
Add new users.
Search existing users.
Delete user records.
Store user name, mobile number, and UPI ID.
UPI Payment Integration
Generate UPI payment links.
Open Google Pay using the generated UPI link.
Scan QR codes to initiate payments.
Enter payment amounts.
Payment Management
Store payment records in payments.json.
Organize payment history by date.
Generate unique payment IDs.
Maintain indexes for searching payment records.
View previous payment records.
Local JSON Storage
No external database required.
User information stored in data.json.
Payment information stored in payments.json.
🖥️ Application Interface

The application provides a simple interface with the following options:

Option	Description
SEARCH	Search for existing users
ADD	Add a new user
DELETE	Delete a user
PAST	View previous payment records
SCAN	Scan a UPI QR code
PAY	Initiate a UPI payment
📂 Project Data Structure

The application uses two JSON files to store information.

text
project/
│
├── data.json
├── payments.json
└── README.md

1. data.json

This file stores registered user information.

Example:

json
{
    "000": {
        "id": "ede",
        "name": "arun"
    }
}


Field description:

Field	Description
000	User's mobile number / unique user key
id	User's UPI ID
name	User's name

Each user is stored using their mobile number as the JSON key.

2. payments.json

This file stores payment records and searchable indexes.

Example:

json
{
    "payments": {
        "2026-12-28": {
            "P001": {
                "t": "10:28:52",
                "a": 1,
                "n": "arun",
                "p": "000",
                "u": "ede",
                "d": ""
            }
        }
    },
    "indexes": {
        "n": {
            "arun": [
                "P001"
            ]
        },
        "p": {
            "000": [
                "P001"
            ]
        },
        "u": {
            "ede": [
                "P001"
            ]
        }
    }
}


Payment record fields:

Field	Description
P001	Unique payment record ID
t	Payment time
a	Payment amount
n	User name
p	User mobile number
u	User UPI ID
d	Additional payment data

Indexes:

The indexes object maintains references to payment records using:

n – Search payments by user name.
p – Search payments by mobile number.
u – Search payments by UPI ID.

This makes it easier to retrieve payment history without scanning every payment record.

🔄 How It Works
Add users with their name, mobile number, and UPI ID.
User information is saved in data.json.
Registered users are displayed in the application.
Select a user from the list.
Enter the payment amount.
Generate a UPI payment link.
Open Google Pay to complete the payment.
Store the associated payment record in payments.json.
Payment records are organized by date and indexed for future searches.
💾 Data Storage

This application uses JSON-based local storage instead of a traditional database.

Advantages:

Simple data structure.
Easy to read and modify.
No database server required.
Portable data files.
Easy backup and restoration.
🔐 Important Notes
Keep data.json and payments.json backed up to avoid losing records.
UPI IDs and mobile numbers should be handled carefully.
Opening Google Pay through a UPI link does not, by itself, verify that a payment was successful.
Payment records should be treated as initiated or locally recorded transactions unless actual payment confirmation is independently verified.
Protect the JSON files from unauthorized access.
🚀 Future Improvements
Automatic payment verification.
Payment success and failure tracking.
Export payment history to CSV or Excel.
Daily and monthly payment reports.
Cloud synchronization.
Backup and restore functionality.
Improved user search and payment analytics.
🤝 Contributing

Contributions, suggestions, and improvements are welcome!

Feel free to fork this repository and submit a pull request.

📄 License

Choose and add an appropriate open-source license before distributing this project.

A simple centralized solution for managing users and initiating UPI payments through Google Pay.
