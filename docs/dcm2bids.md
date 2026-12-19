# DICOM to BIDS Conversion (Dcm2bids)

!!! note "dcm2bids3"
    This page describes the conversion process using dcm2bids3. It is highly recommended to update your workflow to use this dcm2bids version.

Read: [Dcm2bids 3 documentation page](https://unfmontreal.github.io/Dcm2Bids/latest/)

Watch: [Dcm2bids CDNI tutorial recording](https://drive.google.com/drive/folders/1OgyqFfpqp3qWg4OJzY9ADTwV26j8fJYf) 

`Dcm2bids` is a tool to convert data from DICOM format into proper [Brain Imaging Data Structure (BIDS).](https://bids-specification.readthedocs.io/en/stable/)

`dcm2bids` requires a configuration file specifically tailored to the contents of the JSON “sidecar” files that contain metadata for the image files. The config file is a way to uniquely identify each file that needs to be converted.

* Example section: 

```
{
    "descriptions": [
        {
            "datatype": "anat",
            "suffix": "T1w",
            "custom_entities": "run-01",
            "criteria": {
                "SidecarFilename": "007_*",
                "SeriesDescription": "ABCD_T1w_MPR"
            }
        }
    ]
}
```
    
* Above is an example of a description field, which describes an acquisition, in this case a T1-weighted image. 
    
* The `datatype` field is mandatory for any acquisition. It is a functional group that will define different types of data: func, dwi, fmap, anat, meg, and beh.
    
* The `suffix` is also mandatory. It describes the modality of the acquisition, such as `T1w`, `T2w`, `dwi`, `epi`, or `bold`.

* The `custom_entities` section allows you to add additional information about the run, such as a run number, acquisition label (i.e. `acq-dwi`), or direction (i.e. `dir-PA`)
    
* The `criteria` section is used to match unique identifiers in the sidecar files with values entered in the section. `SeriesDescription` will find any file that contains the specified value. In this example, `SeriesDescription` is looking for any file that contains ABCD_T1w_MPR somewhere in the file name. It is also looking for `SidecarFilename` fields that starts with 007_, which is the series number in the DICOM folders.

* To view these fields in the DICOM metadata, you can use `dcmdump` on any .dcm file (on MSI, first `module load dcmtk`)

## cdniproc Helper Scripts

For CDNI's in-house scripts to automate the conversion process, see the [cdniproc](cdniproc.md) page.

Please note that the previous lab-standard version of dcm2bids used was 2.1.9. For more information you can read the [Dcm2bids 2.1.9 documentation page.](https://unfmontreal.github.io/Dcm2Bids/2.1.9/)

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
