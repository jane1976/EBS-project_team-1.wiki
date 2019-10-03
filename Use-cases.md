**USE CASE 1**
* ID: CALC-1
* Title: Searching a work
* Description: Customer searches for a book, Estonian translation of a work Romeo and Juliet by W. Shakespeare.
* Actors: User (customer); System
* Preconditions: none
* Path: 
1. User opens a web browser and types in a URL of e-catalogue ESTER: www.ester.ee.
1. User searches for the title from the catalogue until he/she founds the record of the work he/she is interested in.
1. User opens the bibliographic record by clicking on the link. The bibliographic record with the summary information will be opened.

***

**USE CASE 2**
* ID: CALC-2
* Title: Validating the request
* Short description: Customer wants to know when the copyright expiration date will arrive of this particular Estonian translation of a work Romeo and Juliet by W. Shakespeare.
* Actors: User (customer); System
* Preconditions: Customer has found the work he/she is interested in from the e-catalogue ESTER or from the Estonian National Bibliography. He/she has opened the bibliographic record of the work in his/her web browser to see a description of this work.
* Path: 
1. The user will press the button “View rights”.
1. This will trigger the application to start the job.
1. The application will connect to the Sierra REST API by sending a record ID.
1. Sierra _REST API will connect the Sierra Postgre SQL database to request and fetch the data from the requested record.
1. The app validates the record and its data content: (a) whether the record has all the necessary data elements available in the record (described in RULES-4), or, (b) whether the record is missing some important data elements (described in RULES-4).
1. If the data content is not sufficient, the app will launch a Calculator user interface. 
1. The app will send a message to the user interface along with the basic information about the work the validation was done. The message text is: _Due to lack of data, it is not possible to calculate the estimated copyright expiration date._