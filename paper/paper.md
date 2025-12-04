---
title: 'Docker Image Builder: A Robust Method for Constructing Docker Images for Reproducible Research'
tags:
  - Docker
  - reproducible research
  - computational environments
  - bioinformatics
  - containers
authors:
  - name: Robert Bruccoleri
    orcid: 0009-0001-5687-4554
    affiliation: 1
  - name: Mark Russo
    orcid: 0000-0002-5403-3989
    affiliation: 2
  - name: Andrew Smith
    orcid: 0009-0009-6515-1671
    corresponding: true
    affiliation: 3
  - name: Scott D. Chasalow
    orcid: 0000-0003-1513-0249
    affiliation: 3
affiliations:
  - name: Congenomics, LLC
    index: 1
  - name: The College of New Jersey, Department of Computer Science, 2000 Pennington Rd, Ewing, NJ 08618
    index: 2
  - name: Informatics & Predictive Sciences, Bristol Myers Squibb, PO Box 4000, Princeton NJ 08543
    index: 3
date: 25 April 2025
bibliography: paper.bib
---

# Summary

To ensure computational analyses can be reproduced, researchers must preserve all components of their work, including source code, data inputs, results, execution logs, and environment configurations. Docker images provide an ideal solution for packaging these computational environments. They allow for isolating, capturing, reusing and sharing the computational environment. This is essential for computational analysis, where differences in software versions or system packages can affect reproducibility. Capturing a reproducible environment is especially important in large-scale analyses that require numerous tools and software packages in multiple programming languages. Supporting the development and maintenance of large, complex images can be an effective way for teams to share a consistent, controlled environment while reducing the time and expertise required to ensure reproducibility. While Docker works well for (and was originally intended for) packaging a single application, assembling large, complex images using Docker alone can become intractable. Building complex Docker images in a single Dockerfile can lead to increased build times, difficulty in debugging, and maintenance challenges for future updates. At Bristol Myers Squibb, we have developed a systematic method for building these large-scale, complex Docker images that has proven useful for our large team of computational scientists. Using a series of configuration files and Linux scripts, our method iteratively builds a large image by assembling Dockerfiles in stages, which enables caching, debugging, and modular assembly of components. Our method also enables compilation of source code directly in the image and supports mounting of external read-only files for decreased image size. Finally, the configuration files capture the process used to generate the image to ensure that images themselves can be easily reconstructed and updated.

# Statement of Need

Capturing the environment of a computational analysis is important for ensuring the analysis can be subsequently reproduced across computing platforms. Reproducible research (RR) is particularly important in the biomedical setting, where it may be required for regulatory audits or peer-reviewed publications. In scientific programming, numerous language-specific tools have emerged to aid in the reproduction of an analysis. Renv [@renv], for the R programming language, and uv [@uv], for python, are two popular solutions that use "lockfiles" to isolate and record package versions and installation sources. While these are excellent solutions for software packages used within each language, they can fail to capture other important aspects of the computational environment such as system-level dependencies. Users must still manage the installation of the languages, such as R or python, along with relevant integrated development environments (IDEs) such as RStudio [@rstudio; @rcore], JupyterLab [@python; @jupyter], or Visual Studio Code [@vscode]. These solutions rarely support cross-language reproducibility. ReproZip [@reprozip] is another tool that supports reproducible research by packing all artifacts of an analysis together, but it could be unwieldy for truly large-scale analyses that might require very large datasets or have external dependencies.

For mitigating these limitations, Docker [@docker] is an excellent solution. Docker is a platform for isolating an application from the infrastructure on which it operates. A simple, declarative Dockerfile is a recipe recording the steps required to create a computational environment. Docker uses this file to build a distributable and reusable image. Docker containers, or instances of these images, are used to run and develop tools in a consistent environment, isolated from other software installed on the host system.

At Bristol Myers Squibb (BMS), we provide customized, rich programming environments implemented as Docker images for a bioinformatics analyst staff of approximately 60 scientists. These environments are based on the Ubuntu Linux operating system, support R and python, and support some of the most popular IDEs for data science, including RStudio, Visual Studio Code, JupyterLab, and Jupyter Notebooks. These environments can be run on their own or through data science tools such as the proprietary Domino Data Lab platform or the open-source Locker platform [@locker]. We construct new images periodically to update existing packages and support new tools, based on the evolving needs of the bioinformatics analysts.

As BMS' environments grew in complexity, the limitations of using a single Dockerfile or even a set of static Dockerfiles became more evident. Dockerfiles lack the features supported by traditional programming languages such as loops, conditional statements, functions, and subroutines. The limited number of commands and lack of programming structure made the Dockerfiles difficult to maintain. Furthermore, Dockerfiles lack sophisticated error handling, an essential feature for debugging complex images with many dependencies.

Our Docker Image Builder implementation addresses two main challenges. First, building images by compiling source code from scratch typically results in lengthy build times, with developers waiting through the full compilation process to test even minor changes. Second, our Docker images exceeded 30GB in size, causing significant startup delays when users tried to run containers. These challenges severely reduced efficiency of both development and use of Docker images. To address these issues, we developed a system of configuration files and Linux shell scripts to programmatically assemble multiple intermediate Dockerfiles and progressively build Docker images. This approach enables developers to debug each step independently without recompiling the entire codebase. It also preserves compiled source code from successful steps, eliminating unnecessary recompilation. Furthermore, we separated the read-only compiled code into a mountable file hierarchy that can be accessed via NFS or local filesystem links, significantly reducing the size of and thus startup time for the Docker image.

# Implementation

Our image building method uses a hierarchy of Linux shell scripts to dynamically construct Dockerfiles and build images in a stepwise fashion. At the highest level, a master build script coordinates the execution sequence of several subsidiary Linux shell scripts. Configuration files are used to set global variables, specify package installation requirements, and define output directories for the compiled files and artifacts. The master script consists of three step types: local_run, docker_build, and docker_run. The local_run step executes shell scripts directly on the host system, such as performing prebuild checks to ensure sufficient disk space. The docker_build step uses Linux shell scripts to generate Dockerfiles that define image layers - for instance, creating the initial image layer that sets up users and permissions. The docker_run step executes Linux shell scripts within the Docker container to install packages and software from source code, as demonstrated by the installation of Python and R interpreters. The user can remove lines to control which shell scripts are executed in the master build script.

Dynamic construction of a Dockerfile offers several advantages over a static Dockerfile, including improved error reporting, modular assembly of installation steps, and compilation of source code. Error reporting is managed by both the master build script and the subsidiary scripts. The master build script checks the subsidiary scripts for errors and includes detailed logs to facilitate debugging. Similarly, the subsidiary scripts test for success or failure at each step to ensure all processes are executed as expected.

For source code compilation, we use the "--prefix" option in subsidiary shell scripts to control installation locations relative to an environment variable named "BUILD_PREFIX". This approach provides two deployment options. In a Standard Image, we mount the BUILD_PREFIX directory as an external volume during runtime, keeping data science packages outside the Docker image itself, which significantly reduces the image size. The necessary software is accessed from this mounted directory when the container runs. Alternatively, in a Self-Contained Image, we copy the BUILD_PREFIX directory and all installed packages directly into the Docker image. While larger in size, this approach does not require mounting external volumes. This separation of data science software from the core operating system components maintains consistency across multiple build steps and provides flexibility in deployment configurations.

## Building an image

Before starting the build process, users must configure their environment through two scripts: 'setup.sh' and 'build_setup.sh' (Figure 1). These configuration scripts allow users to set essential parameters, including the 'BUILD_PREFIX' environment variable, and specify desired versions of core components like R and Python. Users can also define build locations, log-file destinations, and other critical parameters through these scripts.

![Summary of Docker Image Builder architecture.\label{fig:architecture}](figure1.png)

The build process begins with 'generate_build.sh', which executes '/build_scripts/generate_master_build_script.sh'. This master script has two main functions: it creates a standard Dockerfile header and generates an output script containing the build steps. Users can customize their build by editing 'generate_master_build_script.sh' to select which steps to include or exclude. Here the user will see the three step types discussed above: local_run, docker_build, and docker_run. These customizations must be made before running 'generate_build.sh'.

The resulting output script, "go_build.sh", contains the complete sequence of steps required for Docker image construction in the appropriate order. This script manages image naming conventions, directory mount paths, and other essential variables. Its modular nature enables users to execute either the complete build process or individual steps, facilitating debugging operations. This incremental approach allows users to resume from a previous image state after debugging, eliminating the need to restart the entire build process.

The final two steps in "go_build.sh" establish the framework for creating a Self-Contained Image. The Standard Image references software in external volumes through a mount path. Self-Contained Images incorporate these files directly within the image itself. The penultimate step copies requisite files to the "efs_production_dir", while the final step generates a script for Self-Contained Image creation. By default, the build process stops here. The user can then execute "build_self_contained_image.sh", which employs rsync [@rsync] to transfer files into the image in batches and creates the final Self-Contained Image.

Given that each step produces a new Docker image, cleanup scripts are provided and executed to remove intermediate images after step completion. A separate cleanup script exists for Self-Contained Image construction. The intermediate images of Self-Contained Images must be removed in a specific sequence due to their build dependencies, and the clean-up script manages this process.

The file structure of Docker Image Builder comprises three primary directories. The "build_scripts" directory contains scripts essential for basic image construction, which are copied to the "efs_cache_dir" for use during the build process. The "efs_cache_dir" directory is named by appending "_cache" to the 'BUILD_PREFIX'. The scripts in this location also serve as templates for users implementing additional custom build steps. Multiple build system examples, including CMAKE and source-based builds, are provided in "build_scripts/efs" to demonstrate how the system works and as a starting point for creating custom images.

The "config_files" directory houses "setup.sh", "build_setup.sh", and a subdirectory containing default R package installation lists. Users may modify these lists to customize the R packages installed. A build script for R package installation uses the "pak" [@pak] and "remotes" [@remotes] R packages to find the appropriate package dependencies and install them in the correct order. Additionally, "rpkg_config.sh" enables the specification of user-specific repositories (e.g. for internal, self-created packages) or those not available through standard repositories such as CRAN [@rcore], GitHub [@github], or Bioconductor [@bioconductor].

The "local_cache" directory contains three subdirectories. The "linux" subdirectory is particularly significant, as it stores the public key, which must be named "id_rsa.pub". This key allows for secure, password-less authentication when using the image within other systems. Here the build process will also save a docker "start" script that sets the user & various supervisord [@supervisor] configuration files for different IDEs.

## Customizing an image

By default, this system builds a Docker image based on Ubuntu 22.04 that includes Python 3.10.6, R 4.4.2, and four IDEs: RStudio, Jupyter, JupyterLab, and Visual Studio Code. It also includes a predefined set of R packages. Users can customize the image by modifying the Python version to any of the tested versions (2.7.18, 3.8.12, 3.9.10, or 3.10.2) in 'setup.sh'. For R customization, users must update both the version number in 'setup.sh' and the corresponding download URL in 'build_setup.sh'. Versions of R prior to 4.4.2 have been tested successfully. While the Ubuntu version can be modified in 'generate_master_build_script.sh', this has not been tested. Lastly, the list of pre-installed R packages can be changed if desired to better reflect the user's personal package preferences.

Users can also extend the image by installing additional software using custom installation scripts. The 'build_scripts/efs' directory contains several example scripts named "BUILD_*" that demonstrate different installation methods, including using CMAKE and building from source. To incorporate custom software installations into the build process, users need to create their installation scripts following these examples and add them as steps in 'generate_master_build_script.sh'.

# Conclusion

Our hierarchical build system addresses several key challenges in maintaining complex Docker environments for research. By separating the build process into modular, configurable steps and implementing sophisticated error handling, we've created a more maintainable and productive solution for managing computational environments. The system's ability to preserve compiled artifacts and mount them externally has significantly reduced both build times and image sizes, while maintaining reproducibility. This approach has proven particularly valuable at BMS, where it supports a large scientific computing environment serving scientists across multiple programming languages and IDEs.

The framework we've developed has broader implications for reproducible research in biomedical settings. By providing a structured approach to environment management that spans multiple programming languages and tools, our system helps bridge the gap between language-specific solutions and system-level dependencies.

# Acknowledgements

The authors acknowledge the contributions of consultants from Vindhya Data Science.

# References
