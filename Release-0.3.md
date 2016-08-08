| Project DKT |        |
| ------------- |:-------------:| 
| Version | 0.3 | 
| Expected Date of Release | 10.08.2016 | 
| Final Date of Release | XX.XX.XXXX | 

## Table of Contents  
[Planning of the Release](#planning)  
[Description](#description)  
[Definition of specifications](#specifications)  
[Implementation slot](#implementation)  
[Testing slot](#testing)  
[Future Releases](#future)  


<a name="planning"/>
## Planning of the Release

| Task          | Starting Date | Ending Date  |
| ------------- |:-------------:| ------------:|
| Definition of specifications     | 16.06.2016 | 07.07.2016 |
| Implementation      | 07.07.2016      |   03.08.2016 |
| Testing | 03.08.2016      |    10.08.2016 |

<a name="description"/>
## Description of the Release

This is the third release of code in the DKT project. The main goal of this third release is to add some new services to go on increasing the capabilities of the project and the improvement of the currently available services.

<a name="specifications"/>
### Definition of specifications
The specifications for this release are divided into two types: related to new services and related to available services.

* Improvements on available systems: 
 * Allow linking of entities as separate step (as is possible in freme ner) DONE 
 * Handle DBPedia timeouts gracefully DONE 
 * Delete models from the code (jar) and use another way of distributing the models. STATUS? 
 * DKTCommon: adding functionality for handling Network File Management. STATUS?
* Generation of new services:
 * Triple Storage
 * e-Feedback: just in case we have time enough to implement it. If not, it will be let for the 0.3 version because there is no rush in this part.
 * e-Asynchronous: service that allows batch processing of big sets of files in background processes.

<a name="implementation"/>
### Implementation slot
This section is going to be filled as long as the implementation of the different system is accomplished.

* DKTCommon
 * Adding functionality for handling network files.
 * Adding JUnit tests for user authentication.
* Sesame
 * Triple Storage service that allows the generation, management, deletion and addition of new elements to existing semantic storages.
* e-Feedback
 * Name has changed to e-Logging because now it registers more than just feedback information.
 * We have added the functionality to log also the usage of the services that partners does.
 * Working with databases and files. Files only for testing purposes, but implemented in case it is nedeed.
* e-Asynchronous
 * service that allows batch processing of big sets of files in background processes.

<a name="testing"/>
### Testing slot

The concrete tests will be described next:
@TODO

* e-Feedback
 * Name has changed to e-Logging because now it registers more than just feedback information.
 * We have added the functionality to log also the usage of the services that partners does.
 * Working with databases and files. Files only for testing purposes, but implemented in case it is needed.
* e-Asynchronous


<a name="future"/>
## Future Releases

|               |   Future Release  | 
| ------------- |:-------------:|
| Version     | 0.4 | 
| Date        | 05.10.2016 |



