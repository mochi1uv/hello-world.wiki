This is how I removed r-base 3.4 and install R 3.6 "Action of the Toes" on my computer (OS info below).
> Release Linux Mint 19.2 Tina 64-bit \
> Kernel Linux 4.15.0-54-generic x86_64 \
> MATE 1.22.0

* For the latest RStudio release [https://rstudio.com/products/rstudio/download-server/debian-ubuntu/](https://rstudio.com/products/rstudio/download-server/debian-ubuntu/)

* For the latest R --keyserver, check here [https://cran.r-project.org/bin/linux/ubuntu/](https://cran.r-project.org/bin/linux/ubuntu/)

## Open Terminal (Ctrl + Alt + T)

Copy and Paste these:
```
sudo add-apt-repository "deb https://cloud.r-project.org/bin/linux/ubuntu bionic-cran35/"
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E298A3A825C0D65DFD57CBB651716619E084DAB9
sudo apt-get update
sudo apt-get install r-base r-base-dev
```