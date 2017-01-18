| Project DKT |        |
| ------------- |:-------------:| 
| Version | 0.5 | 
| Expected Date of Release | 18.01.2017 | 
| Final Date of Release | xxx | 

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
| Definition of specifications     | 03.11.2016 | 16.11.2016 |
| Implementation      | 09.11.2016      |   11.01.2017 |
| Testing | 11.12.2016      |    18.01.2017 |

<a name="description"/>
## Description of the Release

This is the fifth release of code in the DKT project. The main goal of this fifth release is to go a step further and add new services that combine basic functionalities such as Hypertext Linking or Semantic Storytelling. Besides, it will add some features to the currently available services.

<a name="specifications"/>
### Definition of specifications
The specifications for this release are divided into two types: related to new services and related to available services.

* Generation of new services:
 * ???Timelining: service that will allow the generation of a timelined result based on a collection of documents. It will include the ability to make a fine grained timeline that includes from documents to individual entities.
 * Semantic Storytelling: only a first approach (baseline) will be include, but will have the functionality to generate semantic stories based on the semantic information of the NIF documents.

* Improvements on available systems: 
 * enabled setting the prefix (as a parameter) at various endpoints for individual documents
 * adding taIdentRef property to coref annotations (as requested in f2f meeting)
 * adding `output-mode` parameter to e-nlp/suggestEntityCandidates endpoint to return NIF instead of list of terms (see https://github.com/dkt-projekt/e-NLP/blob/master/README.md)


<a name="artifacts"/>
## Maven Artifacts Version

| Service       |   Maven Artifact  | 
| ------------- |:-----------------:|
| GroupId       |   de.dkt          | 
| Version       |   0.5             |
| ArtifactId    |  DKTCommon    |
|               |  e-Lucene   |
|               |  e-NLP   |
|               |  e-SentimentAnalysis   |
|               |  e-CorefResolution   |
|               |  e-ParrotLinkedData |
|               |  e-Feedback   |
|               |  DataBackend |
|               |  e-SemanticStorytelling |
|               |  e-Clustering   |


## Not Done Maven Artifacts Version

| Service       |  Not done Maven Artifacts  | 
| ------------- |:-----------------:|
| GroupId       |   de.dkt          | 
| Version       |   0.5             |
| ArtifactId    |      |
|               |  DocumentStorage |
|               |  e-SMT   |
|               |  e-Summarization   |
|               |   DKTBrokerStandAlone  |


<a name="future"/>
## Future Releases

|               |   Next Release  | 
| ------------- |:-------------:|
| Version     | 0.6 | 
| Date        | 15.03.2017 |

