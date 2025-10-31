> [!NOTE]  
> This documentation assumes you're familiar with the basics of Terra and already have a billing project set up. Terra has a great documentation website if you need more information about the system overall.

## Setting up your workspace
* Import [myco_raw from Dockstore](https://dockstore.org/workflows/github.com/aofarrel/myco/myco_raw)
* Import [Tree Nine from Dockstore](https://dockstore.org/workflows/github.com/aofarrel/tree_nine/tree_nine)
* Ensure your data is located in either:
  * Your workspace's Google bucket (recommended)
  * A different Google bucket that you have sufficient permissions to access (acceptable, but if that other bucket is also a Terra workspace, be aware of how [Authorization Domains](https://support.terra.bio/hc/en-us/articles/360026775691-Overview-Managing-access-to-controlled-data-with-Authorization-Domains) may affect permissions) 
* [optional] Create a Terra data table for your samples, where each row represents one sample. There will need to at least one column containing URIs of the sample's FASTQ files.
  * It's okay if you have separate columns for read 1 and read 2, just as long as **all** samples on the data table use the **same** columns

## Selecting a version
Workflows from Dockstore are kept in sync with GitHub, even after you have imported the workflow. Using the dropdown menu in Terra's UI, you can select any branch or GitHub release of the workflow in question.

![terra dropdown menu version select](https://raw.githubusercontent.com/aofarrel/TB-D/refs/heads/main/find_terra_version.png)

It's recommended to select whatever the latest GitHub release is for your workflows:
* myco: https://github.com/aofarrel/myco/releases
* Tree Nine:  https://github.com/aofarrel/tree_nine/releases

> [!NOTE]  
> Thanks to Dockstore's integration with Terra and GitHub, whenever I release a new version or create a new branch, that will also appear in Terra with about 5 minutes walltime, even if you imported the workflow *before* I made the new version/branch. However, this does also mean that if you're running on `main`, the contents of `main` could change at any time -- which is why I recommend you use the latest GitHub release instead of `main`.


