Welcome to the EBS-project_team-1 wiki!

# **CALCULATOR OF THE COPYRIGHT EXPIRATION DATE**

### ## Introduction
National Libraries are considered an authoritative institutions in the context of collecting and preserving the cultural heritage of a particular country. That brings a large number of tasks upon the Library, among which there is also a need to find out the date when the term of the protection of copyright of a work would expire. Regarding the National Library of Estonia, such need is derived from the digitization projects as well as from customer inquiries. To meet the needs, it requires the library to undertake a task to calculate the copyright expiration date. 

Usually, the calculation is based on the metadata that is available in the bibliographic records either in [Estonian National Bibliography](http://erb.nlib.ee) or [E-catalogue ESTER](http://www.ester.ee). However, sometimes additional research is being done. The results of the research are recorded in the bibliographic data in the Estonian National Bibliography as well in e-catalogue ESTER. Results of calculation will be recorded in the digital archive of the National Library. If the request to calculate such date was received from the customer, the Library will just reply reporting back a specific date (in case it was able to figure it out). 
Currently this is completely manual process. To save time and money, the Library has planned to create a helping toolkit for its personnel which task would be to help calculating the estimated copyright expiry dates. 
This tool could also be used as a market research tool by the publishers in order to find out which works are going to be free from copyright restrictions and might be published again.

### Software Requirements Specification (SRS)
The goal of the calculator is to automatically calculate the date when the term of copyright of the work will expire and the work will be made freely available for the public. 

The calculator must: 
validate upon the request if the description of the work has sufficient amount of data available in order to calculate the date when the term of protection of copyright expires;
calculate the date when the term of protection of copyright expires according to specific rules and algorithms (in case the required data is available);
deliver a result and show the date when the term of protection of copyright will expire. If the data is not sufficient the calculator should deliver a relevant message.
