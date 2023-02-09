## Centralized Analysis (Project VHF-MI-2-zentral):

**Steps:**
1. Execute the provided [Data Selection, Extraction, Pseudonymisation and Bundleing Script](https://github.com/medizininformatik-initiative/Projectathon7-VHF-DataExtraction) with the the option `--storebundle`. Make sure to use `VHF-MI-2-zentral` as project identifier in the the `.env` configuration file for the parameter `MII_DATA_EXTRACTION_PROJ_IDENT`.
2. Execute the steps to [Release Data by Answering a Manual User Task](https://github.com/medizininformatik-initiative/mii-dsf-processes/wiki/Process-Data-Sharing-Start-v0.3.1#dic-release-data-by-answering-a-manual-user-task) on your DSF FHIR server via Web-Browser.

## Decentralyzed Analysis (Projects VHF-MI-dezentral / POLAR_DABI): 

**Prerequisites:**
* Successfully executed R scripts of a project leading to a results-folder that should be transmitted.

**Steps:**
1. Create a ZIP file of the results-folder, e.g. using the command `zip -r /path/to/results-folder.zip /path/to/results-folder`.
2. Create a Base64 representation of the results-folder ZIP file, e.g. using the command `base64 /path/to/results-folder.zip`.
3. [Prepare your KDS FHIR store](https://github.com/medizininformatik-initiative/mii-dsf-processes/wiki/Process-Data-Sharing-Start-v0.3.1#dic-prepare-kds-fhir-store-before-answering-a-manual-user-task) by customizing the provided Bundle Template. The steps include adding the Base64 representation to the corresponding placeholder, to replace all other remaining placeholders and to upload the prepared Bundle to your KDS FHIR store. 
5. Execute the steps to [Release Data by Answering a Manual User Task](https://github.com/medizininformatik-initiative/mii-dsf-processes/wiki/Process-Data-Sharing-Start-v0.3.1#dic-release-data-by-answering-a-manual-user-task) on your DSF FHIR server via Web-Browser.
