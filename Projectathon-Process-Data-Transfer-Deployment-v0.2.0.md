The process can be deployed by dropping and unpacking the [mii-dsf-process-projectathon-data-transfer-0.2.0.tar.gz](https://github.com/medizininformatik-initiative/mii-dsf-processes/releases/download/v0.2.0/mii-dsf-process-projectathon-data-transfer-0.2.0.tar.gz) into the the DSF BPE folder `/opt/bpe/process`. The release notes of the process version 0.2.0 can be found [here](https://github.com/medizininformatik-initiative/mii-dsf-processes/releases/tag/v0.2.0).


## Prerequisites

- Add the [mii-dsf-processes-kds-client-0.2.0.tar.gz](https://github.com/medizininformatik-initiative/mii-dsf-processes/releases/download/v0.2.0/mii-dsf-processes-kds-client-0.2.0.tar.gz) to the DSF BPE folder `/opt/bpe/plugin` and unpack it. Make sure the unpacked folder is readable by the bpe user or group, for example by unpacking the `.tar.gz` file executing:  
    ```
    sudo tar --same-owner -zxvf mii-dsf-processes-kds-client-0.2.0.tar.gz
    ```
- The command above is expected to create a folder with two files:
    ```
    /opt/bpe/plugin/mii-dsf-processes-kds-client-0.2.0/
    /opt/bpe/plugin/mii-dsf-processes-kds-client-0.2.0/mii-dsf-processes-kds-client-0.2.0.jar
    /opt/bpe/plugin/mii-dsf-processes-kds-client-0.2.0/hapi-fhir-client-5.1.0.jar
    ```
- Delete the  *mii-dsf-processes-kds-client-0.2.0.tar.gz* file from DSF BPE folder `/opt/bpe/process`. 


## Deployment

- Add the [mii-dsf-process-projectathon-data-transfer-0.2.0.tar.gz](https://github.com/medizininformatik-initiative/mii-dsf-processes/releases/download/v0.2.0/mii-dsf-process-projectathon-data-transfer-0.2.0.tar.gz) to the DSF BPE folder `/opt/bpe/process` and unpack it. Make sure the unpacked folder is readable by the bpe user or group, for example by unpacking the `.tar.gz` file executing:  
    ```
    sudo tar --same-owner -zxvf mii-dsf-process-projectathon-data-transfer-0.2.0.tar.gz
    ```
- The command above is expected to create a folder with two files:
    ```
    /opt/bpe/process/mii-dsf-process-projectathon-data-transfer-0.2.0/
    /opt/bpe/process/mii-dsf-process-projectathon-data-transfer-0.2.0/mii-dsf-process-projectathon-data-transfer-0.2.0.jar
    /opt/bpe/process/mii-dsf-process-projectathon-data-transfer-0.2.0/tika-core-2.3.0.jar
    ```
- Delete the  *mii-dsf-process-projectathon-data-transfer-0.2.0.tar.gz* file from DSF BPE folder `/opt/bpe/process`. 


## Configuration 

- The configuration of the process is described [here](Projectathon-Process-Data-Transfer-Configuration-v0.2.0).


## Starting the process

- Transaction-Bundles with example DocumentReference and Binary-Resources can be found here: [MII Bundle-Resources](https://github.com/medizininformatik-initiative/mii-dsf-processes/tree/main/mii-dsf-process-projectathon-data-transfer/src/test/resources/fhir/Bundle). 
- Example Task-Resources to start the **send** process can be found here: [MII Task-Resources](https://github.com/medizininformatik-initiative/mii-dsf-processes/tree/main/mii-dsf-process-projectathon-data-transfer/src/test/resources/fhir/Task). 