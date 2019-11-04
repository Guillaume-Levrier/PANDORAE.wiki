## Users

Some, if not most, PANDORÆ `types` support local dataset download and/or upload. 

To download the dataset that is currently being displayed in a type, click on the bottom-left `source` text. It will open a "save as" dialog box, which will enable you to save the raw JSON dataset that is being used by this visualisation.

To upload a dataset to SYSTEM, go to the FLUX "LOCAL" tab and select the dataset. If you are not a developer, it is strongly recommended to limit dataset upload to datasets that was previously downloaded from one of PANDORÆ's types, and preferably from the same version of PANDORÆ. 

The PANDORÆ local dataset download/upload has been built for collaboration and reproducibility purpose. The same PANDORÆ dataset uploaded in the same PANDORÆ version should lead to the exact same result.

## Developers

While it is technically possible to upload your own hand-crafted JSON files to PANDORÆ following its data nomenclature (see [db.js](https://github.com/Guillaume-Levrier/PANDORAE/blob/master/js/db.js), you will be doing this at your own risk. Some of the native JS and/or D3 functions might behave erraticly if your dataset isn't crystal-clear.


