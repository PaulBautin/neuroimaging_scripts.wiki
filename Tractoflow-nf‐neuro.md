Steps to install and run nf-neuro tractoflow processing with singularity containers:

***


1. Clone nf-neuro repo locally:
```
git clone https://github.com/scilus/nf-neuro.git
cd nf-neuro
```
2. Create data folder in repository and put whole subject folder of interest into data folder (following MICA convention):
```
mkdir data
```

3. Create nextflow.config file in repo and copy paste the following code:
```
profiles {
    docker {
        docker.enabled          = true
        conda.enabled           = false
        singularity.enabled     = false
        podman.enabled          = false
        shifter.enabled         = false
        charliecloud.enabled    = false
        apptainer.enabled       = false
        docker.runOptions       = '-u $(id -u):$(id -g)'
    }
    singularity {
        singularity.enabled    = true
        singularity.autoMounts = true
        conda.enabled          = false
        docker.enabled         = false
        podman.enabled         = false
        shifter.enabled        = false
        charliecloud.enabled   = false
        apptainer.enabled      = false
    }
}

manifest {
    name            = 'scilus/nf-neuro-tutorial'
    description     = """nf-neuro-tutorial is a Nextflow pipeline for processing neuroimaging data."""
    version         = '0.1dev'
}

params.input      = false
params.output     = 'result'
includeConfig './subworkflows/nf-neuro/tractoflow/nextflow.config'

process {

    publishDir = { "${params.output}/$meta.id/${task.process.replaceAll(':', '-')}" }

}
``` 

4. Create main.nf file in repo and copy paste the following code:
```
#!/usr/bin/env nextflow

include { TRACTOFLOW } from './subworkflows/nf-neuro/tractoflow/main'

process ConcatenateDWI {
    tag "${meta.id}"

    container "${ workflow.containerEngine == 'singularity' && !task.ext.singularity_pull_docker_container ?
    "https://scil.usherbrooke.ca/containers/scilus_latest.sif":
    "scilus/scilus:latest"}"

    input:
    tuple val(meta), path(dwis), path(bvals), path(bvecs)

    output:
    tuple val(meta), path("*__concatenated_dwi.nii.gz"), path("*__concatenated_dwi.bval"), path("*__concatenated_dwi.bvec")

    script:
    """
    scil_dwi_concatenate.py \\
        ${meta.id}__concatenated_dwi.nii.gz ${meta.id}__concatenated_dwi.bval ${meta.id}__concatenated_dwi.bvec \\
        --in_dwis ${dwis} \\
        --in_bvals ${bvals} \\
        --in_bvecs ${bvecs} \\
    """
}

    workflow get_data {
        main:
            if ( !params.input ) {
                log.info "You must provide an input directory containing all images using:"
                log.info ""
                log.info "    --input=/path/to/[input]   Input directory containing your subjects"
                log.info "                        |"
                log.info "                        ├-- S1"
                log.info "                        |    └-- ses-01"
                log.info "                        |    |    ├-- anat"
                log.info "                        |    |    |   |--*t1.nii.gz"
                log.info "                        |    |    |--dwi"
                log.info "                        |    |    |   |--*dwi.nii.gz"
                log.info "                        |    |    |   ├-- *dwi.bval"
                log.info "                        |    |    |   └-- *dwi.bvec"
                log.info "                        |    |    |   └-- *dir-PA_dwi.nii.gz"
                log.info "                        |    |    |   ├-- *dir-PA_dwi.bval"
                log.info "                        |    |    |   └-- *dir-PA_dwi.bvec"
                log.info "                        |    └-- ses-02"
                log.info "                        └-- S2"
                error "Please resubmit your command with the previous file structure."
            }

            input = file(params.input)
            // ** Loading DWI files. ** //
            dwi_channel = Channel.fromFilePairs("$input/**/**/dwi/*dwi.{nii.gz,bval,bvec}", size: 3, flat: true)
                { it.parent.parent.parent.name + "_" + it.parent.parent.name} // Set the subject filename as subjectID + '_' + session.
                .map{ sid, bvals, bvecs, dwi -> [ [id: sid], dwi, bvals, bvecs ] } // Reordering the inputs.
            grouped_dwi = dwi_channel
                .groupTuple(by: 0)
                .map{ sid, dwi, bvals, bvecs -> [ sid, dwi, bvals, bvecs ] }
            concatenated_dwi = ConcatenateDWI(grouped_dwi)
            // ** Loading T1 file. ** //
            t1_channel = Channel.fromFilePairs("$input/**/**/anat/*T1w.nii.gz", size: 1, flat: true)
                { it.parent.parent.parent.name + "_" + it.parent.parent.name } // Set the subject filename as subjectID + '_' + session.
                .map{ sid, t1 -> [ [id: sid], t1 ] }
            // ** Loading rev file. ** //
            rev_channel = Channel.fromFilePairs("$input/**/**/dwi/*dir-PA_dwi.{nii.gz,bval,bvec}", size: 3, flat: true)
                { it.parent.parent.parent.name + "_" + it.parent.parent.name} // Set the subject filename as subjectID + '_' + session.
                .map{ sid, rev_bvals, rev_bvecs, rev_dwi -> [ [id: sid], rev_dwi, rev_bvals, rev_bvecs ] } // Reordering the inputs.

        emit:
            dwi = concatenated_dwi
            anat = t1_channel
            rev = rev_channel
            bet_template = Channel.fromPath("${input}/T_template0.nii.gz")
            bet_probability = Channel.fromPath("${input}/T_template0_BrainCerebellumProbabilityMask.nii.gz")
    }

    workflow {
        // ** Now call your input workflow to fetch your files ** //
        data = get_data()
        data.bet_probability.view()
        TRACTOFLOW(
            data.dwi,
            data.anat,
            Channel.empty(),
            data.rev,
            Channel.empty(),
            Channel.empty(),
            Channel.empty(),
            Channel.empty(),
            data.bet_template,
            data.bet_probability,
            Channel.empty()
        )
    }
```

5. Modify lines in file 'nf_neuro/subworkflows/nf-neuro/tractoflow/nextflow.config'
```
preproc_t1_run_synthbet                         = true
preproc_t1_run_ants_bet                         = false
```

6. Add singularity containers in SINGULARITY_CACHEDIR (10-20 min) -- modify SINGULARITY_CACHEDIR folder path
```
SINGULARITY_CACHEDIR=/local_raid/data/pbautin/container/singularity_cache/cache
singularity pull $SINGULARITY_CACHEDIR/scil.usherbrooke.ca-containers-scilus_latest.sif docker://scilus/scilus:latest
singularity pull $SINGULARITY_CACHEDIR/scil.usherbrooke.ca-containers-scilus_2.0.2.sif docker://scilus/scilus:2.0.2 
```

7. Run command from the repository -- modify NXF_SINGULARITY_CACHEDIR, SINGULARITY_CACHEDIR, TMPDIR folder paths
```
NXF_SINGULARITY_CACHEDIR=/local_raid/data/pbautin/container/singularity_cache/cache \\
SINGULARITY_CACHEDIR=/local_raid/data/pbautin/container/singularity_cache/cache \\
TMPDIR=/local_raid/data/pbautin/software/nf-neuro/result/sub-003_ses-01/tmp  \\
nextflow run main.nf --input data -profile singularity -resume
```
