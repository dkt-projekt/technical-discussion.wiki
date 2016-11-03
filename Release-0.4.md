| Project DKT |        |
| ------------- |:-------------:| 
| Version | 0.4 | 
| Expected Date of Release | 05.10.2016 | 
| Final Date of Release | 02/03.11.2016 | 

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
| Definition of specifications     | 10.08.2016 | 24.08.2016 |
| Implementation      | 10.08.2016      |   28.09.2016 |
| Testing | 29.09.2016      |    05.10.2016 |
| Postponed | Due to DKT16      |    02/03.11.2016 |

<a name="description"/>
## Description of the Release

This is the fourth release of code in the DKT project. The main goal of this fourth release is to go a step further and add new services that combine basic functionalities such as Hypertext Linking or Semantic Storytelling. Besides, it will add some features to the currently available services.

<a name="specifications"/>
### Definition of specifications
The specifications for this release are divided into two types: related to new services and related to available services.

* Generation of new services:
 * e-Lucene: for allowing full-text document indexing and searching.
 * e-CorefResolution: annotation of coreference mentions in text.
 * e-Summarization: single-document summarisation in English, German, Spanish (1st version)

* Improvements on available systems: 
 * DKTCommon: Support for the increased number of different annotations offered by the individual endpoints.
 * e-NLP: Endpoint to suggest entity candidates in an uploaded text.
 * e-Clustering: adding the management of nif collections isntead of only accepting ARFF files.
 * e-SMT: improved models, cross-lingual alignments
 * e-Feedback: creating a new DDBB and storing more information related to interactions.
 * DocumentStorage: ??Adding Pipelining and Virtuoso storage.??
 * e-Sesame: It has not been released because the semantic / triple storage has been changed for a selfcontained virtuoso server.


<a name="artifacts"/>
## Maven Artifcats Version

| Service       |   Maven Artifact  | 
| ------------- |:-----------------:|
| GroupId       |   de.dkt          | 
| Version       |   0.4             |
| ArtifactId    | DKTCommon     |
|               |e-NLP|
|               |e-smt|
|               |e-CorefResolution|
|               |e-Clustering|
|               |e-lucene|
|               |e-feedback|
|               |e-summarisation|
|               |DocumentStorage|
|               |DktBroker-standalone|


<a name="future"/>
## Future Releases

|               |   Next Release  | 
| ------------- |:-------------:|
| Version     | 0.5 | 
| Date        | 28.12.2016 |

