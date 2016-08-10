| Project DKT |        |
| ------------- |:-------------:| 
| Version | 0.3 | 
| Expected Date of Release | 10.08.2016 | 
| Final Date of Release | 10.08.2016 | 

## Table of Contents  
[Planning of the Release](#planning)  
[Description](#description)  
[Definition of specifications](#specifications)  
[Maven Artifacts](#artifacts)  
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

This is the third release of code in the DKT project. The main goal of this third release is to add some new services and to add features to the currently available services.

<a name="specifications"/>
### Definition of specifications
The specifications for this release are divided into two types: related to new services and related to available services.

* Improvements on available systems: 
 * DKTCommon: adding functionality for handling NIF collection (i.e. adding more annotation types)
 * e-NLP: bug fixing and error messages improvements. Adding usage logging.
 * e-Clustering: bug fixing and error messages improvements. Adding usage logging.
 * e-SMT: adding new language pairs, improved accuracy, document translation, and functionalities for tokenisation and casing. 
 * e-Sesame: adding more tests and solving some bugs with input parameter values. Error messages improvement and usage logging.

* Generation of new services:
 * e-Feedback: increasing the scope of allowed interactions to several other services.
 * DocumentStorage: Initial release with collection and document management (in NIF format).

<a name="artifacts"/>
## Maven Artifcats Version

| Service       |   Maven Artifact  | 
| ------------- |:-----------------:|
| GroupId   | de.dkt     | 
| Version   | 0.3 |
| ArtifactId   | DKTCommon |
|    | e-NLP |
|    | e-Clustering |
|    | e-SMT |
|    | e-Logging |
|    | e-Sesame |
|    | DocumentStorage |
|    | DktBrokerStandalone |

<a name="future"/>
## Future Releases

|               |   Next Release  | 
| ------------- |:-------------:|
| Version     | 0.4 | 
| Date        | 05.10.2016 |



