**Non-functional Requirements**
1) The application must send a task to the calculator after the user has found a description of a work either in the Estonian National Bibliography or e-catalogue ESTER.
2) The application must use the Sierra REST API in order to send queries and get the data from the database.
3) Results must be delivered on a web-application in the form of human-readable date as well as in an xml if M2M queries are being handled, or in a form of text if the app is not able to calculate the date.
4) The application can be integrated with different systems which use or support following data formats: MARC21, marc21xml, marcxml. 
5) The application must use the predefined rules.
6) The application must log all the tasks received and results delivered anonymously.
7) The data about inquiries must be stored for 3 years. 
8) All preferences, also algorithms and rules must be configurable by the administrator of the application without charge.
9) The application must be reliable; its performance should be stable.
10) The application must response at least 90% of time during the period of 365 days. The downtime of the system cannot be longer than 4 hours per week in total. 
11) The application must run fast and smooth assuming that the connected systems are working.
12) The application must work in most common web-browsers (e.g., Internet Explorer, Mozilla Firefox, Google Chrome, Safari - at least up to three latest versions), as well as smartphones and tablets operating on Android or iOS without requiring any kind of special customization or software development.
13) Application must use UTF-8 for character encoding.
