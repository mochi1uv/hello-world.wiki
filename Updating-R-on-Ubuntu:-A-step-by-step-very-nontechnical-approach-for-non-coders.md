## Disclaimers:
I assumed the readers of this page have little to no coding experience. So, please be patient. Also, I have no intent of using technical language but to communicate clearly. This guide is intended to remind me of the steps I took to get started with R. So, it might not be the most efficient approach, but it simply worked. 

## Checking if R-base exists in the system. 
Open `Terminal` and type in this: `~$ R --version`
Running the command above will show the base-r in the system.
> R version 3.4.4 (2018-03-15) -- "Someone to Lean On" \
> Copyright (C) 2018 The R Foundation for Statistical Computing \
> Platform: x86_64-pc-linux-gnu (64-bit) \

## Know about your Ubuntu distribution to choose which R-project is compatible.
Open `Settings`, choose `Details`, choose `About`. My system runs on a _Ubuntu 18 LTS_, I would choose the **Bionic Beaver (18.04;LTS)** key.
> Ubuntu 18.04.3 LTS \

## Choose the compatible R-project.
Based on your Ubuntu distribution, go on the official R-Project website to check, and choose the corresponding CRAN distribution. [https://cran.rstudio.com/bin/linux/ubuntu/README.html](https://cran.rstudio.com/bin/linux/ubuntu/README.html)

Back on `Terminal`, I copy-and-paste the code on the CRAN website
> deb https://cloud.r-project.org/bin/linux/ubuntu bionic-cran35/ \
> sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E298A3A825C0D65DFD57CBB651716619E084DAB9
> sudo apt-get update
> sudo apt-get install r-base r-base-dev

Voila! R is updated to the latest version. We can check by running this:
> R --version \
