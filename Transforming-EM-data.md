This page describes how to transform EM data downloaded from the COSEM project using transformations we provide.

### Summary
* [`transformEmCos7`](https://github.com/janelia-cosem/cosem-lm-em-registration/blob/master/scripts/cos7/transformEmCos7) transforms the COS7 dataset (provide link when available)
* [`transformEmTcellroi2`](https://github.com/janelia-cosem/cosem-lm-em-registration/blob/master/scripts/tcell_roi2/transformEmTcellroi2)  transforms the TCellRoi2 dataset (provide link when available)
* [`transformEmTcellroi9`](https://github.com/janelia-cosem/cosem-lm-em-registration/blob/master/scripts/tcell_roi9/transformEmTcellroi9)  transforms the TCellRoi9 dataset (provide link when available)

### Requirements
* Sufficient memory (hard-disk) space to store the result.  
  * (This will vary from dataset to dataset, but can be substantial.)

### Recommendations 
* An [Apache Spark](https://spark.apache.org/) computer cluster.
  * Or a powerful workstation with many compute cores

## Datasets

### COS7
The EM data for the COS7 dataset can be transformed using the [`transformEmCos7`](https://github.com/janelia-cosem/cosem-lm-em-registration/blob/master/scripts/cos7/transformEmCos7) script.  Example usage:
```
./transformEmCos7 "cos7_data.n5" "/volumes/raw" "/volumes/raw_transformed" "cos7_transform.n5"
```
where
* `cos7_data.n5` is a directory holding the image data to be transformed
* `/volumes/raw` is the sub-directory of the image data to be transformed
* `/volumes/raw_transformed` is the sub-directory that will hold the result
* `cos7_transform.n5` is the directory holding the transformation for the cos7 cell
  * and should contain a dataset (sub-directory) `fwd`

### TCell ROI2
The EM data for the TCell ROI2 dataset can be transformed using the [`transformEmTcellroi2`](https://github.com/janelia-cosem/cosem-lm-em-registration/blob/master/scripts/tcell_roi2/transformEmTcellroi2) script.  Example usage:
```
./transformEmTcellroi2 "tcellRoi2_data.n5" "/volumes/raw" "/volumes/raw_transformed"
```
where
* `tcellRoi2_data.n5` is a directory holding the image data to be transformed
* `/volumes/raw` is the sub-directory of the image data to be transformed
* `/volumes/raw_transformed` is the sub-directory that will hold the result

### TCell ROI9
The EM data for the TCell ROI2 dataset can be transformed using the [`transformEmTcellroi9`](https://github.com/janelia-cosem/cosem-lm-em-registration/blob/master/scripts/tcell_roi9/transformEmTcellroi9) script.  Example usage:
```
./transformEmTcellroi9 "tcellRoi9_data.n5" "/volumes/raw" "/volumes/raw_transformed" "tcellRoi9_transform.n5"
```
where
* `tcellRoi9_data.n5` is a directory holding the image data to be transformed
* `/volumes/raw` is the sub-directory of the image data to be transformed
* `/volumes/raw_transformed` is the sub-directory that will hold the result
* `tcellRoi9_transform.n5` is the directory holding the transformation for the cos7 cell
  * and should contain a dataset (sub-directory) `fwd`
