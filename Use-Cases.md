
![image](https://github.com/user-attachments/assets/9dc81d8d-ba5f-43f2-bb80-202148bca47c)

This use case diagram describes the functionality of a "Synagogue Web" system. The diagram shows three main actors interacting with the system: User, Admin, and Payment System. Additionally, there's a Firestore Database connected to the system. Here's a breakdown of the use cases:

## User interactions:
   - Find prayers' time
   - Access general information
   - Contact (which includes the option to copy contact details)
   - Donate money (which can be done by scanning QR code or using a payment system)

## Admin interactions:
   - Update information (which includes filling a form and identity verification)

## Payment System:
   - Interacts with the "use payment system" function for donations

## Firestore Database:
   - Connected to the overall system, likely storing and retrieving data for various functions

## Conclution
The system is designed for members of a synagogue to access information, make donations, and for administrators to update content.
It incorporates both informational and transactional features, with a focus on ease of use (e.g., QR code for donations) and security (identity verification for admins).
