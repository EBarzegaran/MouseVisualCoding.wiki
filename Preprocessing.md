The following preprocessing steps are applied on the downloaded LFP files:

* RF mapping based on Gabors condition

* Epoching of data: Based on trial labels, we epoch the data

* Bipolar re-referencing: To reduce volume conductance effect

* Downsampling of the LFP signal: For computational and storage purposes

* Make CSD plot based on Flashes condition to indicate sink and sources and the laminar labels

* Export the data in Matlab or other formats