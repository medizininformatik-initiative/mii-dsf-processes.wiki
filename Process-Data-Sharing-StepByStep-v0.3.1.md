## Centralized Analysis (Project VHF-MI-2-zentral):

**Prerequisites:**
* The FDPG initiated the DSF process for data-sharing.

**Steps:**
1. Execute the provided [Data Selection, Extraction, Pseudonymisation and Bundleing Script](https://github.com/medizininformatik-initiative/Projectathon7-VHF-DataExtraction) using the following [Configuration Options](https://github.com/medizininformatik-initiative/Projectathon7-VHF-DataExtraction#configuration-options) in the `.env` file:
    * Use the the option `--storebundle` for the parameter `MII_DATA_EXTRACTION_STORE_BUNDLE`.
    * Use `VHF-MI-2-zentral` as project identifier for the parameter `MII_DATA_EXTRACTION_PROJ_IDENT`.
    * Use your DSF Organization identifier for the parameter `MII_DATA_EXTRACTION_ORG_IDENT`.
    * Make sure that `MII_DATA_EXTRACTION_FHIR_BASE_URL` corresponds to the data-sharing process configuration option [`DE_MEDIZININFORMATIK_INITIATIVE_KDS_FHIR_SERVER_BASE_URL`](https://github.com/medizininformatik-initiative/mii-dsf-processes/wiki/Process-Data-Sharing-Configuration-v0.3.1#de_medizininformatik_initiative_kds_fhir_server_base_url).
2. Execute the steps to [Release Data by Answering a Manual User Task](https://github.com/medizininformatik-initiative/mii-dsf-processes/wiki/Process-Data-Sharing-Start-v0.3.1#dic-release-data-by-answering-a-manual-user-task) on your DSF FHIR server via web browser.

## Decentralyzed Analysis (Projects VHF-MI-dezentral, WE-STORM): 

**Prerequisites:**
* The FDPG initiated the DSF process for data-sharing.
* Successfully executed R-Scripts
  * [VHF-MI-dezentral: R-scripts (retrieval and analysis)](https://github.com/medizininformatik-initiative/Projectathon7-VHF#vhf-mi-dezentral) of the `VHF-MI-dezentral` project, leading to a results-folder (`outputGlobal`) that should be transmitted.
  * [WE-STORM: R scripts](https://github.com/medizininformatik-initiative/Projectathon6-miracum1) of the `WE-STORM` project, leading to a results-folder (`results`) that should be transmitted.

**Steps:**
1. Create a ZIP file of the results-folder, e.g. using the command `zip -r /path/to/results-folder.zip /path/to/results-folder`.
2. Create a Base64 representation of the results-folder ZIP file, e.g. using the command `base64 /path/to/results-folder.zip`.
3. [Prepare your KDS FHIR store](https://github.com/medizininformatik-initiative/mii-dsf-processes/wiki/Process-Data-Sharing-Start-v0.3.1#dic-prepare-kds-fhir-store-before-answering-a-manual-user-task) by customizing the provided Bundle template:
    * Add the Base64 representation to the corresponding placeholder.
    * Replace all other remaining placeholders.
    * Upload the prepared Bundle to your KDS FHIR store, whose base-URL corresponds to the data-sharing process configuration option [`DE_MEDIZININFORMATIK_INITIATIVE_KDS_FHIR_SERVER_BASE_URL`](https://github.com/medizininformatik-initiative/mii-dsf-processes/wiki/Process-Data-Sharing-Configuration-v0.3.1#de_medizininformatik_initiative_kds_fhir_server_base_url).
5. Execute the steps to [Release Data by Answering a Manual User Task](https://github.com/medizininformatik-initiative/mii-dsf-processes/wiki/Process-Data-Sharing-Start-v0.3.1#dic-release-data-by-answering-a-manual-user-task) on your DSF FHIR server via web browser.
