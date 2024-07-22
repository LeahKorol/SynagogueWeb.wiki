![use_case](https://github.com/user-attachments/assets/7efc4eba-db22-4674-94cc-eec157d85ee7)

This use case diagram describes the functionality of a "Synagogue Web" system. The diagram shows three main actors interacting with the system: User, Admin, and Payment System. Additionally, there's a Firestore Database connected to the system. Here's a breakdown of the use cases:

## Access Information
### Name
Access Information
### Brief Description 
The user views the information on the website.
### Actor
User
### Preconditions
None. Everyone can see the website.
### Basic Flow
* Enter the website.
* Navigate to the requested information section.
* The information is retrieved from Firebase and displayed.

## Contact
### Name
Contact
### Brief Description 
The user contacts the synagogue.
### Actor
User
### Preconditions
None. Everyone can see the website.
### Basic Flow
* Enter the website.
* Navigate to the contact information section.
* The contact information is retrieved from Firebase and displayed.
* Copy the details and contact the synagogue.

## Donate Money
### Name
Donate Money
### Brief Description 
The user donates money by scanning a QR code or using a payment system.
### Actor
User
### Preconditions
None. Everyone can see the website.
### Basic Flow
* Enter the website.
* Navigate to the donation information section.
* The information is retrieved from Firebase and displayed.
* Scan the QR code or use the provided donation details to make a bank transfer.

## Update Information
### Name
Update Information
### Brief Description 
The admin updates information in various sections on the website.
### Actor
Admin
### Preconditions
The admin is logged in.
The identification is via email & password
### Basic Flow
* Enter 'admin entry'.
* Choose the form related to the information to be updated.
* The current information from the Firebase database is displayed.
* Write, add, or delete the information.
* The new information is stored in Firebase.

## Conclution
The system is designed for members of a synagogue to access information, make donations, and for administrators to update content.
It incorporates both informational and transactional features, with a focus on ease of use (e.g., QR code for donations) and security (identity verification for admins).
