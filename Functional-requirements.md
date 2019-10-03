Functional requirements
The app should use the bibliographic descriptions of publications found in e-catalogue ESTER or Database of Estonian National Bibliography in order to calculate the copyright expiration date.
The application must control and validate the bibliographic record, if there is sufficient amount of data available in order to calculate the copyright expiration date. 
If the the app detects sufficient amount of data, the app must calculate the copyright expiration date.
The date will be calculated based on the data available in bibliographic records that are compiled only for a monographic items.
Monographic items are: books, sheet music, maps, video recordings, audio recordings, manuscripts, etc., everything that is published as an individual item that could be considered a work as a whole.
The app must ignore following publication types: 
periodicals (newspapers, journals, serials), 
personal archives 
ephemera, 
for it is not possible to calculate the date of such publication types.
In case the app is not able to calculate the date, it must show a human readable message which is predefined by the Admin.
While the app is working it must be possible to debug how the calculation was done.
In case the bibliographic record of a publication already includes information about the copyright,  such as “Public Domain” or “Orphan Work”, the app should not start to calculate the expiration date for it has already arrived or the status has been identified.
