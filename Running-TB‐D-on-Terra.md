> [!NOTE]  
> This documentation assumes you're familiar with the basics of Terra and already have a billing project set up. Terra has a great documentation website if you need more information about the system overall.

## Deciding how you will be running your samples
TB-D is technically two workflows: myco and Tree Nine. How you decide to run myco *in particular* will determine how to set up your Terra workspace. You can run it so that every sample gets one instance of the entire myco workflow (one-workflow-per-sample), or you can run myco so that every sample shares the same instance of a myco workflow (one-workflow-many-samples).

In simple terms:
* If you are using [a Terra data table](https://support.terra.bio/hc/en-us/articles/360025758392-Managing-data-with-tables) where every row represents one sample, you're gonna want to run myco one-workflow-per-sample
* If are NOT using a Terra data table, it will probably be easier to run myco one-workflow-many-samples, **but see caveats below**
* TBCalNet uses one-workflow-per-sample for myco

Tree Nine should always be run as one-workflow-many-samples, otherwise you'll get one phylogenetic tree per sample, which isn't particularly helpful.

> [!CAUTION]
> **Running myco one-workflow-many-samples is great for some uses cases, but it does not scale well on Terra.**  
> myco handles one-workflow-many-samples using [scattered tasks](https://github.com/openwdl/wdl/blob/legacy/versions/1.0/SPEC.md#scatter), which means every sample gets *multiple* virtual machines (one for decontamination, one for variant calling, etc). Every VM requires Terra, Google Cloud Compute, Google Cloud Storage, GitHub, _and_ DockerHub to play nicely with each other, or else it will crash. The more virtual machines Google will be spinning up, the more likely your *entire* workflow will crash due to an intermittent issue with *one* VM. [Call cacheing](https://support.terra.bio/hc/en-us/articles/360047664872-Call-caching-How-it-works-and-when-to-use-it) will soften this blow, but it is still a pain in the neck to deal with, as these crashes often do not happen "fail fast." Additionally, Terra's "Job Manager" UI struggles to load workflows that handle more than ~4000 VMs which can make diagnosing issues a little tricker. **As a general rule-of-thumb, we recommended to only run myco via one-workflow-many-samples in batches of up to 1000 samples at once.**   
>   
> In other words, learn from our mistakes: If you're running several thousand samples, please seriously consider using a data table and running one-workflow-per-sample instead. That way, intermittent VM issues with only crash a single workflow instance. 

## Setting up your workspace
Ensure your data is located in either:
 * Your workspace's Google bucket (recommended)
 * A different Google bucket that you have sufficient permissions to access (acceptable, but if that other bucket is also a Terra workspace, be aware of how [Authorization Domains](https://support.terra.bio/hc/en-us/articles/360026775691-Overview-Managing-access-to-controlled-data-with-Authorization-Domains) may affect permissions) 

### One-Workflow-Many-Samples
You can import TB-D directly as-is. This will run myco and Tree Nine in direct succession.

### One-Workflow-Per-Sample
* Import [myco_raw from Dockstore](https://dockstore.org/workflows/github.com/aofarrel/myco/myco_raw)
* Import [Tree Nine from Dockstore](https://dockstore.org/workflows/github.com/aofarrel/tree_nine/tree_nine)
* Create a Terra data table for your samples, where each row represents one sample. There will need to at least one column containing URIs of the sample's FASTQ files.
  * It's okay if you have separate columns for read 1 and read 2, just as long as **all** samples on the data table use the **same** columns

## Selecting a version
Workflows from Dockstore are kept in sync with GitHub, even after you have imported the workflow. Using the dropdown menu in Terra's UI, you can select any branch or GitHub release of the workflow in question.

![terra dropdown menu version select](https://raw.githubusercontent.com/aofarrel/TB-D/refs/heads/main/find_terra_version.png)

It's recommended to select whatever the latest GitHub release is for your workflows:
* myco: https://github.com/aofarrel/myco/releases
* Tree Nine:  https://github.com/aofarrel/tree_nine/releases

> [!NOTE]  
> Thanks to Dockstore's integration with Terra and GitHub, whenever I release a new version or create a new branch, that will also appear in Terra with about 5 minutes walltime, even if you imported the workflow *before* I made the new version/branch. However, this does also mean that if you're running on `main`, the contents of `main` could change at any time -- which is why I recommend you use the latest GitHub release instead of `main`.


## Inputting your samples

### TB-D SRA (technically, myco_sra), one-workflow-per-sample
Your data table column that lists a string accession will be entered as the accession field.

### TB-D raw (technically, myco_raw), one-workflow-per-sample
Your data table's fastq column(s) will be entered as the required fastq field. For example, if you separate columns for read 1 and read 2 called r1 and r2 respectively, you'd simply enter `[[this.r1, this.r2]]`

### TB-D SRA, one-workflow-many-samples
Input a newline delimited text file of NBCI SRA sample accessions. Both SAME/SAMN/SAMD and SRS/ERS/DRS accession formats are supported. Numeric accession formats will work, but aren't recommended due to ambiguity.

### TB-D raw, one-workflow-many-samples
You will be directly inputting sample URIs into Terra's Workflow UI as a nested list, where every inner list represents one sample's paired-end fastqs (multi-lane is acceptable as long as the total number of fastqs is divisible by two and there is a clear "read 1" and "read 2"). For example:
```
[["gs://foo_1.fq", "gs://foo_2.fq"], ["gs://bar_1.fq", "gs://bar_2.fq"]]
```
...is interpreted as there being two samples, `foo` and `bar`.






