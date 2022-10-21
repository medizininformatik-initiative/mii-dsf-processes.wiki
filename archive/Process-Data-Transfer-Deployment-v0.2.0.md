The process can be deployed by dropping and unpacking the [mii-dsf-process-projectathon-data-transfer-0.2.0.jar](https://github.com/medizininformatik-initiative/mii-dsf-processes/releases/download/v0.2.0/mii-dsf-process-projectathon-data-transfer-0.2.0.jar) into the the DSF BPE folder `/opt/bpe/process`. The release notes of the process version 0.2.0 can be found [here](https://github.com/medizininformatik-initiative/mii-dsf-processes/releases/tag/v0.2.0).


## Prerequisites

- DSF installation of version 0.7.0 or higher. A link to an installation guide of the DSF can be found in the release notes.
- The [hapi-fhir-client-5.1.0.jar](https://repo1.maven.org/maven2/ca/uhn/hapi/fhir/hapi-fhir-client/5.1.0/hapi-fhir-client-5.1.0.jar) has to be installed as a regular DSF BPE plugin by dropping the `.jar` file into the folder `/opt/bpe/plugin`. Make sure the file is readable by the bpe user or group, for example by executing:  
    ```
    sudo chmod 440 hapi-fhir-client-5.1.0.jar
    sudo chown root:bpe hapi-fhir-client-5.1.0.jar
    ``` 


## Deployment 

- Add the [mii-dsf-process-projectathon-data-transfer-0.2.0.jar](https://github.com/medizininformatik-initiative/mii-dsf-processes/releases/download/v0.2.0/mii-dsf-process-projectathon-data-transfer-0.2.0.jar) to the DSF BPE folder `/opt/bpe/process`. Make sure the process is readable by the bpe user or group, for example by executing:  
    ```
    sudo chmod 440 mii-dsf-process-report-0.2.0.jar
    sudo chown root:bpe mii-dsf-process-report-0.2.0.jar
    ```
- Modify the process exclude config in `/opt/bpe/docker-compose.yml`:
    - **DIC:**
    ```diff
    @@ -50,3 +50,3 @@
           ORG_HIGHMED_DSF_BPE_PROCESS_EXCLUDED: |
    -        medizininformatik-initiativede_dataReceive/0.1.0
    +        medizininformatik-initiativede_dataReceive/0.2.0
    ```
    - **COS:**
    ```diff
    @@ -50,3 +50,3 @@
           ORG_HIGHMED_DSF_BPE_PROCESS_EXCLUDED: |
    -        medizininformatik-initiativede_dataSend/0.1.0
    +        medizininformatik-initiativede_dataSend/0.2.0
    ```

    _Additional processes may be listed in your process exclude config._


## Configuration 

- The configuration of the process is described [here](Process-Projectathon-Data-Transfer-Configuration-v0.2.0).


## Starting the process

- Transaction Bundles with example DocumentReference and Binary Resources can be found here: [Projectathon Data Transfer Bundle Resources](https://github.com/medizininformatik-initiative/mii-dsf-processes/tree/main/mii-dsf-process-projectathon-data-transfer/src/test/resources/fhir/Bundle). 
- Example Task Resources to start the **send** process can be found here: [Projectathon Data Transfer Task Resources](https://github.com/medizininformatik-initiative/mii-dsf-processes/tree/main/mii-dsf-process-projectathon-data-transfer/src/test/resources/fhir/Task). 