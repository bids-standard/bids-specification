# Diffusion derivatives

## Diffusion-based tractography

Tractography based on diffusion-weighted MRI data is stored as streamlines in
the [TRX file format](https://tee-ar-ex.github.io):

```Text
<pipeline_name>/
    sub-<label>/
        [ses-<label>/]
            <modality>/
                <source-entities>[_hemi-<label>][_space-<space>][_tract-<tract name>][_prop-<tracking method>]_tractogram.trx
                <source-entities>[_hemi-<label>][_space-<space>][_tract-<tract name>][_prop-<tracking method>]_tractogram.json
```

Where `tract` is the anatomical/structural entity that is being imaged
(see [Tract labels](#tract-labels)), and
`prop` identifies the tractography method used to generate the streamlines
(see [Tracking methods](#tracking-methods)).

For the most common case, a tractogram will be generated from some DWI data, so
<modality> will typically be “dwi”. In any case, the <modality> allows to
unequivocally identify the data type from which the tractogram originated.

For example:

```Text
    pyAFQ/
        sub-01/
            dwi/
                sub-01_space-MNI152NLin2009cAsym_tract-wholebrain_prop-eudx_tractogram.trx
                sub-01_space-MNI152NLin2009cAsym_tract-wholebrain_prop-eudx_tractogram.json
                sub-01_hemi-L_space-MNI152NLin2009cAsym_tract-ArcuateFasciculus_prop-eudx_tractogram.trx
                sub-01_hemi-L_space-MNI152NLin2009cAsym_tract-ArcuateFasciculus_prop-eudx_tractogram.json
```

The JSON sidecar accompanying the tractogram contains the following metadata
fields:

{{ MACROS___make_metadata_table(
    {
        "Name": ("OPTIONAL", "A human-readable name corresponding to the primary tractography algorithm and/or software used to generate the streamlines data."),
        "Description": ("OPTIONAL", "A longer description of the nature of the tractography experiment"),
        "URL": ("OPTIONAL", "A web link to a more exhaustive description of the process by which the tractography data were generated. This could be a reference to a journal article, software, software command, documentation, or pipeline description."),
        "TractDefinition": "RECOMMENDED if the `tract` entity is present and its label refers to a specific anatomical structure",
    }
) }}

The software, version and command used to generate the tractogram SHOULD be recorded
in the `GeneratedBy` field of `dataset_description.json`
(see [Derived dataset and pipeline description](../modality-agnostic-files/dataset-description.md#derived-dataset-and-pipeline-description)).
This specification does not define metadata for the individual steps of streamline reconstruction
(seeding, propagation, termination and acceptance criteria).

## Tract labels

The label of the `tract` entity is not restricted to a controlled vocabulary.
Different atlases and segmentation methods define the same named structure differently,
so a shared name does not by itself guarantee a shared definition.
The `TractDefinition` field identifies the atlas, template or segmentation method
that defines the structure named by the label
(for example, the [HCP-1065 Young Adult Fiber Templates](https://brain.labsolver.org/hcp_template.html)),
so that tractograms defined by the same atlas or method can be compared.
The label `wholebrain` is RECOMMENDED for whole-brain tractograms.

## Tracking methods

The `prop` entity uses a controlled vocabulary of tracking method abbreviations,
so that the same method is always given the same label:

| Label      | Tracking method                                            | Reference                                                                                                   |
| ---------- | ---------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `act`      | Anatomically-constrained tractography (ACT)                | [Smith et al., 2012](https://doi.org/10.1016/j.neuroimage.2012.06.005)                                      |
| `eudx`     | Euler Delta Crossings                                      | [Garyfallidis et al., 2014](https://doi.org/10.3389/fninf.2014.00008)                                       |
| `fact`     | Fiber assignment by continuous tracking (FACT)             | [Mori et al., 1999](https://doi.org/10.1002/1531-8249(199902)45:2%3C265::AID-ANA21%3E3.0.CO;2-3)            |
| `ifod`     | Integration over Fiber Orientation Distributions (iFOD)    | [Tournier et al., 2012](https://doi.org/10.1002/ima.22005); Tournier et al., Proc. ISMRM 2010, 1670 (iFOD2) |
| `sdstream` | Streamlines tractography based on Spherical Deconvolution  | [Tournier et al., 2012](https://doi.org/10.1002/ima.22005)                                                  |
| `tensor`   | Tensor-based tractography (deterministic or probabilistic) | [Basser et al., 2000](https://doi.org/10.1002/1522-2594(200010)44:4%3C625::AID-MRM17%3E3.0.CO;2-O)          |
| `pft`      | Particle Filtering Tractography (PFT)                      | [Girard et al., 2014](https://doi.org/10.1016/j.neuroimage.2014.04.074)                                     |
| `prob`     | Probabilistic tractography (direction sampled from a FOD)  | [Descoteaux et al., 2009](https://doi.org/10.1109/TMI.2008.2004424)                                         |
| `ptt`      | Parallel Transport Tractography (PTT)                      | [Aydogan and Shi, 2021](https://doi.org/10.1109/TMI.2020.3034038)                                           |
| `set`      | Surface-enhanced Tractography (SET)                        | [St-Onge et al., 2018](https://doi.org/10.1016/j.neuroimage.2017.12.036)                                    |

The full description of the method is provided through the `Name`, `Description` and `URL`
fields of the sidecar and the `GeneratedBy` field of `dataset_description.json`.
