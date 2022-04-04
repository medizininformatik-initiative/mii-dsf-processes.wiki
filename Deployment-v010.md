# Projectathon Process Data Transfer: Deployment v0.1.0

- To deploy the process-plugin, add the [mii-process-projectathon-data-transfer-0.1.0.tar.gz](https://github.com/medizininformatik-initiative/mii-dsf-processes/releases/download/v0.1.0/mii-process-projectathon-data-transfer-0.1.0.tar.gz) file to the `/opt/bpe/process` configuration folder of your DSF BPE instance
- This process-plugin requires a [hapi-fhir-client-5.1.0.jar](https://repo1.maven.org/maven2/ca/uhn/hapi/fhir/hapi-fhir-client/5.1.0/hapi-fhir-client-5.1.0.jar) to be installed as a regular DSF BPE plugin (add to `/opt/bpe/plugin` configuration folder)
- Unpack the *mii-process-projectathon-data-transfer-0.1.0.tar.gz* file using the command: `sudo tar --same-owner -zxvf mii-process-projectathon-data-transfer-0.1.0.tar.gz`
- Delete the  *mii-process-projectathon-data-transfer-0.1.0.tar.gz* file from `/opt/bpe/process` 

Transaction-Bundles with example DocumentReference and Binary-Resources can be found here: [MII Bundle-Resources](https://github.com/medizininformatik-initiative/mii-dsf-processes/tree/main/mii-dsf-process-projectathon-data-transfer/src/test/resources/fhir/Bundle). 

Example Task-Resources to start the **send** process can be found here: [MII Task-Resources](https://github.com/medizininformatik-initiative/mii-dsf-processes/tree/main/mii-dsf-process-projectathon-data-transfer/src/test/resources/fhir/Task). 