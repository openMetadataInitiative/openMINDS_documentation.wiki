**Note**: This is a draft for text to be added to the ReadTheDocs documentation pages

# openMINDS pipelines.

 openMINDS pipelines are specialised branches within a subset of the repositories in the openMetadataInitiative organization. The purpose of these branches is to build an up-to-date version of schemas or derived schema representations. Pipelines are triggered by a set of GitHub Actions workflows whose job it is to ensure the continual synchronization of interdependent repositories. 

  We’ll first outline the different repository types in the  openMetadataInitiative organization before we describe the existing workflows and the pipeline branches in more detail.

## Repository types

 There are three types of repositories in the Open Metadata Initiative Organization:
1. "Module" repositories
2. "Central" repository
3. "Target" repositories

### Module Repositories

These repositories represent individual openMINDS metadata models, for example [openMINDS_core](https://github.com/openMetadataInitiative/openMINDS_core) or [openMINDS_SANDS](https://github.com/openMetadataInitiative/openMINDS_SANDS). It also includes the [openMINDS_instances](https://github.com/openMetadataInitiative/openMINDS_instances) repository which is not a model, but a collection of controlled metadata instances of schemas from the various openMINDS models.   Development of openMINDS schemas (and instances) will happen on these module repositories, and any suggestion for a schema modification should happen through a Pull Request to the respective repository.

### Central repository.  
The _central_ ([openMINDS](https://github.com/openMetadataInitiative/openMINDS)) repository contains schemas for all the openMINDS models in the omi.json format. These schemas are extended and “resolved” [link to description of the tpl.json and omi.json formats] variants of the schema templates found in the respective _module_ repositories. The _central_ repository should be considered the ground truth for schemas.  

### Target repositories
_Target_ repositories are repositories that depends on the ground truth schemas in the _central_ repository. Examples includes the openMINDS_Python, openMINDS_MATLAB, openMINDS_Java and openMINDS_documentation. These repositories should be updated whenever changes are made to the ground truth schemas, i.e the _central_ [openMINDS](https://github.com/openMetadataInitiative/openMINDS) repository,

## Repository dependencies.
  The _central_ repository depends on each of the _module_ repositories, and the _target_ repositories all depends on the _central_ repository. Once any of the _module_ repositories have a new commit (push), they trigger the build process of _central_ which aggregates the information across all of those _modules_ and merges them in a single (versioned) view. Once this is done, the _target_ build pipelines are triggered to then consume the centrally provided information to build their "language-specific" products.

## Overview of Workflows 
There are currently two types of GitHub Actions workflows, `openMINDS_upstream`, and `build`

### openMINDS_upstream ( module repositories )

  Each of the module repositories has a workflow called `openMINDS_upstream`. This workflow is triggered whenever something is pushed to the respective repository (todo: mention version branches), and it has a single job which is to trigger the the build pipeline of the _central_ repository. An example of such a workflow is found [here](https://github.com/openMetadataInitiative/openMINDS_core/blob/e873947bd8cae1de08aebd3ecc59a1c81d218cb3/.github/workflows/openMINDS_upstream.yml)

### openMINDS_upstream (central repository)
When a push is made on the `main` branch of the _central_ **openMINDS** repository, the _central_ `openMINDS_upstream` workflow is triggered. This workflow has a single job which is to trigger the `build` workflow of each of the _target_ repositories.

Suggestion: rename `openMINDS_upstream` of _central_ repo to `openMINDS_trigger_targets`

### Build (central and target repositories)
 The _central_ repository (openMINDS) and the _target_ repositories have a branch called `pipeline` that contains the `build` workflow and the build routines for that repository. When the `build` workflow is triggered, the build routines will execute and the built product is pushed to the `main` branch of the respective repository.

## Workflow example flow
Let's say a modification of a schema in the core model is pushed onto [openMINDS_core](https://github.com/openMetadataInitiative/openMINDS_core). This will trigger the following series of workflows:
1. The `openMINDS_upstream` workflow of the **openMINDS_core** repository is triggered, which in turns triggers the `build` workflow of the _central_ **openMINDS** repository’s `pipeline` branch.
2. The `build` workflow of the _central_ repository executes and pushes an updated version onto the `main` branch
3. The `openMINDS_upstream` workflow of the _central_ repository is triggered, which in turns triggers the `build` workflows of each of the _target_ repositories.
4. The `build` workflows of the _target_ repositories execute and the changes are pushed onto the `main` repository branches.  

The result of this series of workflows is that both the _central_ and the _target_ repositories are updated with the latest change from the core model.

## For target repository developers

1. All _target_ repositories should have a `pipeline` branch which responsibility is to build schema representations from the ground-truth schemas of the _central_ repository. At the moment the best way to get started is to explore the pipeline branches of one or more existing _target_ repositories.
2. The [`openMINDS_upstream.yml`](https://github.com/openMetadataInitiative/openMINDS/blob/main/.github/workflows/openMINDS_upstream.yml) of the _central_ **openMINDS** repository must be updated to trigger the `build` workflow on the `pipeline` branch of the _target_ repository  

## For model / module repository developers

There must be an `openMINDS_upstream` workflow (todo: add link to example from one of the module repositories) 