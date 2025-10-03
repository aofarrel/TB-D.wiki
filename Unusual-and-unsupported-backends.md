TB-D's requirements are relatively simple in theory -- Docker and some kind of WDL executor -- but we've been asked about some edge cases, so here's all you need to know.

## OS
* Mac OS: Yes
* Basically any Linux distro: Yes
* Windows (including [WSL](https://learn.microsoft.com/en-us/windows/wsl/about)): Not tested, not supported, but miiiiight work depending on how the WDL executor is set up
* FreeBSD/OpenBSD: No, due to lack of Docker support

## Architecture 
* x86: Yes
* ARM (including Apple Silicon): Not tested, but should work provided you set up Docker correctly

## Backends
* Your laptop: To a limited degree -- miniwdl is recommended over Cromwell for this use case
  * Small batches have successfully run through a 2019 Macbook Pro (6 cores, Intel, 16 GB mem)
  * If you must use Cromwell locally, modify the configuration file's `concurrent-task-limit` to `1`
    * This greatly reduces the likelihood of tasks getting [sigkilled](https://specificlanguages.com/posts/2022-07/14-exit-code-137/)
    * This also helps prevent a bug where Cromwell causes Docker to behave strangely and/or be unable to spin up new containers -- if you do get this bug, you will need to restart Docker Engine
* GCP: Yes
* Terra: Yes (this is GCP under the hood)
* Amazon: Not tested, but should work if you set it up correctly
* An HPC: Depends on the specifics of the HPC

## WDL Executors
* miniwdl: Yes
* Cromwell: Yes
* Dockstore CLI: Yes (this is Cromwell under the hood)
* Toil: Not tested

## Docker alternatives (Podman, rootless Docker, Singularity, etc)
This isn't recommended nor supported.

#### But my institute's HPC doesn't allow Docker :-(
Consider the following:
* Setting up your WDL executor to use Singularity instead of Docker (we know at least one person got myco to work this way)
* Asking for help in the OpenWDL Slack
* Running TB-D on a local computer
* Bribing your sysadmin

