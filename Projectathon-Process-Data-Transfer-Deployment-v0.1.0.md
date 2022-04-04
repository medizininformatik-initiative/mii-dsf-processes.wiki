The process can be deployed by dropping and unpacking the [mii-process-projectathon-data-transfer-0.1.0.tar.gz](https://github.com/medizininformatik-initiative/mii-dsf-processes/releases/download/v0.1.0/mii-process-projectathon-data-transfer-0.1.0.tar.gz) into the the DSF BPE folder `/opt/bpe/process`. The release notes of the process version 0.1.0 can be found [here](https://github.com/medizininformatik-initiative/mii-dsf-processes/releases/tag/v0.1.0).


## Prerequisites

- The [hapi-fhir-client-5.1.0.jar](https://repo1.maven.org/maven2/ca/uhn/hapi/fhir/hapi-fhir-client/5.1.0/hapi-fhir-client-5.1.0.jar) has to be installed as a regular DSF BPE plugin by dropping the `.jar` file into the folder `/opt/bpe/plugin`. Make sure the file is readable by the bpe user or group, for example by executing:  
    ```
    sudo chmod 440 hapi-fhir-client-5.1.0.jar
    sudo chown root:bpe hapi-fhir-client-5.1.0.jar
    ```


## Deployment

- Add the [mii-process-projectathon-data-transfer-0.1.0.tar.gz](https://github.com/medizininformatik-initiative/mii-dsf-processes/releases/download/v0.1.0/mii-process-projectathon-data-transfer-0.1.0.tar.gz) to the DSF BPE folder `/opt/bpe/process` and unpack it. Make sure the unpacked folder is readable by the bpe user or group, for example by unpacking the `.tar.gz` file executing:  
    ```
    sudo tar --same-owner -zxvf mii-process-projectathon-data-transfer-0.1.0.tar.gz
    ```
- Delete the  *mii-process-projectathon-data-transfer-0.1.0.tar.gz* file from DSF BPE folder `/opt/bpe/process`. 


## Configuration 

- The configuration of the process is described [here](https://github.com/medizininformatik-initiative/mii-dsf-processes/wiki/Projectathon-Process-Data-Transfer-Configuration-v0.1.0).


## Staring the process

- Transaction-Bundles with example DocumentReference and Binary-Resources can be found here: [MII Bundle-Resources](https://github.com/medizininformatik-initiative/mii-dsf-processes/tree/main/mii-dsf-process-projectathon-data-transfer/src/test/resources/fhir/Bundle). 
- Example Task-Resources to start the **send** process can be found here: [MII Task-Resources](https://github.com/medizininformatik-initiative/mii-dsf-processes/tree/main/mii-dsf-process-projectathon-data-transfer/src/test/resources/fhir/Task). 