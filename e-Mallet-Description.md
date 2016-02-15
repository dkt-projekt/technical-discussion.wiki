## Building

### Requirements

* Java >= 1.8
* Maven
* Git

### Compile

    cd e-Mallet
    mvn clean install    

## Usage

### Training Models

To train a model for document classification or topic modelling, the following parameters have to be set:

- `input` This is the input data if the `informat` is defined as `PLAINTEXT`.
- `i` This is the input data if the `input` has been not provided.
- `informat` This is the format of the input data. It can be `TURTLE`, `RDF` or `PLAINTEXT`.
- `f` This is the informat if the `informat` has been not provided.
- `outformat` This is the format the output will be provided in. It can be `TURTLE` or `RDF`.
- `o` This is the output format if the `outformat` has been not provided.
- `preffix` This is the .
- `p` This is the preffix if the `preffix` has been not provided.
- `acceptHeader` This is the .
- `contentTypeHeader` This is the .
- `trainDataFile` This is the file containing labeled documents in CSV format.
- `language` Currently supported: `de`, `en`.
- `modelName` this must be an existing model name. 
- `modelPath` is the location of the model inside the execution filepath (NOTE: will be further studieed to allow it only for testing purposes). 
- `analysis` "topicmodelling" for modelling topics or "classification" for performing document classification.


To train a model, you need to have format specific file. The file is a CSV file separated by spaces where each line is a sample document:

`Id Label Text`

. E.g.:
`dddd`
`dddd`

With an annotated file in the correct format, you can train a model using the following command:

`curl -v -d @C:\location_of_annotated_training_file.txt "http://server_url_goes_here/e-mallet/trainModel?trainingData=C:\location_of_annotated_file.txt&analysis=ner&language=en&modelName=dummyModelName" -H "Content-Type:"`


### Document classification and topic modelling

To classify documents or model topics in new input, the following parameters are required:
- `input` This is the input data if the `informat` is defined as `PLAINTEXT`.
- `i` This is the input data if the `input` has been not provided.
- `informat` This is the format of the input data. It can be `TURTLE`, `RDF` or `PLAINTEXT`.
- `f` This is the informat if the `informat` has been not provided.
- `outformat` This is the format the output will be provided in. It can be `TURTLE` or `RDF`.
- `o` This is the output format if the `outformat` has been not provided.
- `preffix` This is the .
- `p` This is the preffix if the `preffix` has been not provided.
- `acceptHeader` This is the .
- `contentTypeHeader` This is the .
- `language` Currently supported: `de`, `en`.
- `modelName` this must be an existing model name. 
- `modelPath` [OPTIONAL] is the location of the model inside the execution filepath (NOTE: will be further studieed to allow it only for testing purposes). 
- `analysis` "topicmodelling" for modelling topics or "classification" for performing document classification.

You can annotate a file using the following command:

`curl -v -d @C:\location_of_input_file.txt "http://server_url_goes_here/e-mallet/analyzeText?input=&informat=&outformat=&preffix=&analysis=classification&language=de&modelName=" -H "Content-Type:"`
