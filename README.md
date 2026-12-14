------------------------------------------------------------------------

editor: markdown: wrap: 72 ---

# A Cold Case

Check the project requirements for what should go into this file.

### What is this GitHub repository all about?

This repository is about understanding the differences of area and elevation of glaciers across North america.
We do this by utilizing multiple kinds of visualizations to help understand the relationships and produce hypotheses using scientific context and evidence as to why these changes are occuring.

### What software (with the version numbers) need to be installed to run the code contained in this GitHub repository, eg, R version 4.4.3+ and RStudio 2024.12.1 Build 563?

R-Studio Version: 2026.11.0+203

### What steps need to be taken to run the code contained in this GitHub repository? Think about the steps you did at the beginning of the semester to prepare your machine for class.

**1. Update OS**

- Make sure your operating system is up-to-date because some of the programs you will be asked to install below will only run on the latest version of your operating system. To do so check this Apple macOS webpage or this Microsoft Windows webpage.

**2. Install/Update Git Git is a software to keep track of the version history of your code.**

- If you are on a Microsoft Windows machine, install git from https://git-scm.com/downloads.

- If you are on an Apple macOS machine, launch Terminal (How?) → type git --version → hit Enter.
  There are 3 possible outcomes here:

- If the terminal returns the git version, you are all set.

- If the terminal prompts you to install XCode → say Yes and follow the instructions which will take a while then type the command again.

- If the terminal returns an error message and does not prompt you to install XCode, install git from git-scm.com/downloads.
  For a short tutorial about the basics of Git, see this README file (html)

**3. Create GitHub Account**

- GitHub is a cloud service like Google Drive and Apple iCloud built specifically to host and share code.
  If you don’t have a GitHub account, visit https://github.com/signup to create one.

- When creating your GitHub account: Make sure to have a professional short username–see the username advice by Jenny Bryan.

- Note that as a student you can sign up for a free GitHub Pro account which includes perks such as unlimited private repositories using https://github.com/education/students

**4. Install/Update GitHub Desktop**

- GitHub Desktop is a software to perform Git and GitHub commands using a graphical user interface. Install the latest version from https://desktop.github.com/

**5. Install/Update R**

- R is a set of tools to develop R scripts and applications. Install the latest version from https://cran.rstudio.com/

**6. Install/Update RStudio Desktop**

- RStudio Desktop is an environment to speedup development. Install the latest version from https://docs.posit.co/ide/user/#rstudio-ide-oss-downloads

**7. Modify RStudio Desktop Settings**

- To avoid potential problems down the road, you need to prevent RStudio from preserving the workspace between sessions as follows: open RStudio → from the Tools menu, select Global Options… → select General option from the left menu list if not selected, select the Basic tab from the top if not selected → under Workspace, uncheck “Restore .RData into workspace at startup” and for “Save workspace to .RDate on exit:” select “Never” → click Apply → click OK.

#### Cleaning Code:

```{r}
library(tidyverse)
library(dplyr)
library(readr)

alaska <- read.csv("data/raw/_alaska-attributes.csv")
arc_canN <- read.csv("data/raw/_arctic_canada_north-attributes.csv")
arc_canS <- read.csv("data/raw/_arctic_canada_south-attributes.csv")
gln_per <- read.csv("data/raw/_greenland_periphery-attributes.csv")
wCanUS <- read.csv("data/raw/_western_canada_usa-attributes.csv")

glaciers <- alaska |> 
  full_join(arc_canN) |> 
  full_join(arc_canS) |> 
  full_join(gln_per) |> 
  full_join(wCanUS) |> 
  mutate(center_longitude = cenlon,
         center_latitude = cenlat,
         minimum_elevation = zmin_m,
         maximum_elevation = zmax_m,
         median_elevation = zmed_m,
         mean_elevation = zmean_m,
         maximum_length = lmax_m) |> 
  select(-glims_id, -o1region, -o2region, -rgi_id, -anlys_id, -subm_id, -surge_type, -term_type, -conn_lvl, -primeclass, -glac_name, -src_date, -cenlon, -cenlat, -is_rgi6, -termlon, -termlat, -zmin_m, -zmax_m, -zmed_m, -zmean_m, -lmax_m, -dem_source)
write_csv(glaciers, "glaciers.csv")
```

### What does the expected output look like? You can use one or more screenshots of the main features.

![](images/clipboard-4273071910.png)
