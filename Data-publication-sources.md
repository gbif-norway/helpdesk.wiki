MUSIT is a museum and herbarium collection management system currently used by most academic institutions in Norway. MUSIT datasets are on the main ipt (ipt.gbif.no) and are published regularly (daily, weekly or monthly). The MUSIT developers created some Oracle database views for each collection, which the main IPT connects to directly. This requires the ojdbc8 driver, present in this branch https://github.com/gbif-norway/ipt-s3/pull/4/files.

Corema is another collection management system, used by the DNA bank at NHM, UiO. It creates ready mapped darwin core text files which are copied to the IPT [TODO]

Ad hoc datasets should be archived directly into Zenodo. 
* The metadata published to GBIF should link to the Zenodo archive, and the Zenodo archive should link back to the DOI provided to the dataset by GBIF. 
* Add any datasets archived to the GBIF-Norway group.
* Use the helpdesk@gbif.no account to upload datasets so they are not linked to your personal account. 
* NB! New versions of source data updated in the IPT should also be updated in Zenodo

Note that in order for a dataset to import into **Artskart** the project name should be in datasetName. You will also need to manually notify Artsdatabanken that a new dataset has been added which should be included in Artskart, although this is supposed to be automated in the future.