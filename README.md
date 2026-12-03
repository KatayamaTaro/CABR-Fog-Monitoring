# CABR Fog Monitoring

This project holds the R scripts used to clean and combine data from the four fog monitoring stations at Cabrillo National Monument (CABR). It takes the raw files downloaded from the stations and turns them into **one clean CSV file** with every station in it, then makes a set of diagnostic plots from that file.

You do not need to be an expert in GitHub or R to use this. If you follow the steps below in order, you should be able to go from "I have never seen this project" to "I have the combined fog data file" in about 30 minutes.

---

## Contents

1. [What is in this project](#1-what-is-in-this-project)
2. [A two minute intro to GitHub](#2-a-two-minute-intro-to-github)
3. [One time setup](#3-one-time-setup)
4. [Get a copy of the project](#4-get-a-copy-of-the-project)
5. [Add the data](#5-add-the-data)
6. [Run the scripts](#6-run-the-scripts)
7. [Adding new data after a station download](#7-adding-new-data-after-a-station-download)
8. [Saving your changes back to GitHub](#8-saving-your-changes-back-to-github)
9. [Troubleshooting](#9-troubleshooting)
10. [Notes about the data](#10-notes-about-the-data)

---

## 1. What is in this project

### The stations

| Code | Station name | Instruments |
|------|--------------|-------------|
| EB | Event Bluff | Campbell Scientific CR800 logger + Davis Vantage Pro (weewx) |
| TP | Tidepool | Campbell Scientific CR800 logger + Davis Vantage Pro (weewx) |
| NN | New New | Campbell Scientific CR800 logger |
| SB | Spicy Bunker | Campbell Scientific CR800 logger |

The two letter code matters: it is how the scripts know which station a file belongs to.

### The files

```
CABR-Fog-Monitoring/
├── CABR-Fog-Monitoring.Rproj     <- double click this to open the project in RStudio
├── README.md                     <- this file
├── Data/                         <- NOT on GitHub, you add this yourself (see Step 5)
│   ├── RAW/                      <- raw station downloads go here
│   └── PROCESSED/                <- the scripts write their output here
├── Plots/                        <- figures (mgr_*.png from Manager_Analysis.Rmd) and tables/
├── Reports/                      <- local report drafts (NOT on GitHub, ignored by Git)
└── Scripts/
    ├── Combine_fog_data.Rmd      <- MAIN SCRIPT: raw files in, one combined CSV out
    ├── Diagnostic_Plots.Rmd      <- plots and summaries of the combined CSV
    ├── Manager_Analysis.Rmd      <- analyses for the 2022-2026 report (fog calendar, moisture budget,
    │                                fog cooling/VPD, zero-inflated hurdle models)
    ├── clean_dat_weewx_file.Rmd  <- optional: converts single .dat files to .csv
    ├── Combine fog files.Rmd     <- OLD version, kept for reference only
    └── Diagnostic Plots.Rmd      <- OLD version, kept for reference only
```

### Which scripts do I actually run?

Only two, in this order:

1. **`Combine_fog_data.Rmd`** reads every raw file in `Data/RAW/`, cleans it, converts units so all stations match, and saves `Data/PROCESSED/all_fog_station_data.csv`. You do **not** need to edit file names inside this script. It finds the files on its own.
2. **`Diagnostic_Plots.Rmd`** reads that combined CSV and makes summary tables and plots so you can check the data looks right.

`clean_dat_weewx_file.Rmd` was the first step of the old workflow. The new `Combine_fog_data.Rmd` reads the raw `.dat` files directly, so you no longer need to run it. It is still useful if you just want a single `.dat` file turned into a `.csv` to look at in Excel.

The two files with spaces in their names (`Combine fog files.Rmd` and `Diagnostic Plots.Rmd`) are the older, manual versions. Do not use them unless you are comparing results.

---

## 2. A two minute intro to GitHub

If you already know Git and GitHub, skip to Step 3.

- **GitHub** is a website that stores code and keeps a history of every change. Think of it as a shared folder with a built in "track changes".
- A **repository** (or "repo") is one project's folder on GitHub. This project's repo is https://github.com/KatayamaTaro/CABR-Fog-Monitoring
- **Cloning** means downloading a copy of the repo to your computer that stays linked to GitHub, so you can get updates later.
- **Pulling** means downloading the latest changes from GitHub to your copy.
- **Committing** means saving a snapshot of your changes with a short note about what you did.
- **Pushing** means uploading your commits to GitHub so others can see them.

You only need to clone once. After that, you pull to get updates, and (if you are allowed to edit the project) commit and push to share your changes.

**Important:** the fog data itself is **not** stored on GitHub. GitHub only holds the scripts. The data lives in the park's files and you add it to your copy yourself (Step 5).

---

## 3. One time setup

Do these once per computer. If you are on a government computer and cannot install software, ask IT to install R, RStudio, and GitHub Desktop for you.

### 3a. Install R

R is the programming language the scripts are written in.

1. Go to https://cran.r-project.org/
2. Click the download link for your operating system (Windows or macOS).
3. On Windows, click **base**, then the download link at the top. On a Mac, pick the installer that matches your computer (Apple silicon or Intel).
4. Run the installer and accept the default options.

### 3b. Install RStudio

RStudio is the program you will actually open. It makes R much easier to use.

1. Go to https://posit.co/download/rstudio-desktop/
2. Download and install **RStudio Desktop** (the free version). Install R first.

### 3c. Install GitHub Desktop (recommended for beginners)

GitHub Desktop lets you clone, pull, commit and push by clicking buttons instead of typing commands.

1. Go to https://desktop.github.com/ and install it.
2. Open it and sign in with your GitHub account. If you do not have one, make a free account at https://github.com/signup

> If you only need to run the scripts once and never get updates, you can skip GitHub Desktop and use the "Download ZIP" option in Step 4.

### 3d. Install the R packages

Packages are add-ons for R. The scripts need a few of them.

1. Open RStudio.
2. Find the **Console** pane (usually bottom left, with a `>` prompt).
3. Copy and paste this line into the Console and press **Enter**:

   ```r
   install.packages(c("tidyverse", "lubridate", "gridExtra", "rmarkdown", "glmmTMB", "emmeans"))
   ```

4. Wait until the `>` prompt comes back. This can take a few minutes. Red text that says "downloading" or "installing" is normal. Only worry if you see the word **Error**.

You only need to do this once per computer (and again after a major R update).

---

## 4. Get a copy of the project

Pick **one** of these options.

### Option A: GitHub Desktop (recommended)

1. Open GitHub Desktop.
2. Click **File > Clone repository**.
3. Click the **URL** tab and paste:
   `https://github.com/KatayamaTaro/CABR-Fog-Monitoring`
4. Under **Local path**, choose where to save it (for example your Documents folder). Avoid putting it inside OneDrive or another syncing folder if you can, since syncing can lock files while R is using them.
5. Click **Clone**.

### Option B: Download a ZIP (no GitHub account needed)

1. Go to https://github.com/KatayamaTaro/CABR-Fog-Monitoring
2. Click the green **Code** button, then **Download ZIP**.
3. Unzip the file somewhere easy to find (right click > **Extract All** on Windows).

With a ZIP you get a one time copy. To get later updates you have to download a new ZIP.

### Option C: Command line (if you already use Git)

```bash
git clone https://github.com/KatayamaTaro/CABR-Fog-Monitoring.git
```

---

## 5. Add the data

The scripts expect the data in a folder called `Data` inside the project folder. Because the data is not on GitHub, you need to create this folder and copy the files in.

1. Open the project folder on your computer (the one that contains `CABR-Fog-Monitoring.Rproj`).
2. Create a new folder called **`Data`** (capital D).
3. Inside `Data`, create two folders: **`RAW`** and **`PROCESSED`** (all capitals).
4. Copy the raw station downloads into `Data/RAW/`. Ask the CABR biologist where the current raw files are stored.

Your folder should now look like this:

```
CABR-Fog-Monitoring/
├── CABR-Fog-Monitoring.Rproj
├── Data/
│   ├── RAW/
│   │   ├── 20230119_CR800Series_FogTable_TP.dat
│   │   ├── 20230526_CR800Series_FogTable_EB.dat
│   │   ├── ... (more .dat files)
│   │   ├── 20261014weewx_EB.csv
│   │   └── 20261014weewx_TP.csv
│   └── PROCESSED/        (can start empty)
└── Scripts/
```

### File naming rules (this is the most common source of problems)

The scripts find files by their names, so the names must follow these patterns.

**CR800 logger files** (all four stations):

```
YYYYMMDD_CR800Series_FogTable_XX.dat
```

- `YYYYMMDD` is the download date, for example `20250818`.
- `XX` is the station code: `EB`, `TP`, `NN`, or `SB`.
- The underscore after the date is optional (`20250818CR800Series_...` also works).
- Upper or lower case does not matter (`FogTable`, `Fogtable` are both fine).

**weewx files** (Event Bluff and Tidepool only):

```
YYYYMMDDweewx_XX.csv      or      YYYYMMDD_weewx_XX.csv
```

- `XX` is `EB` or `TP`.
- If there are several weewx files for a station, the script automatically uses **only** the one with the **newest date** in its name and ignores the older ones. Make sure your newest weewx export covers the whole time period you want in the combined file.

Any `.dat` file that does not match the pattern is skipped, and the script prints a warning listing the skipped file names so you can rename them.

---

## 6. Run the scripts

### 6a. Open the project the right way

**Always open the project by double clicking `CABR-Fog-Monitoring.Rproj`** (or in RStudio, **File > Open Project...** and pick that file).

This matters because it sets R's "working directory" to the project folder, which is how the scripts find `Data/RAW/`. If you open a `.Rmd` file directly instead, R may look in the wrong place and you will get "cannot open file" errors.

You can tell it worked if the top right corner of RStudio says **CABR-Fog-Monitoring**.

### 6b. Make the combined data file

1. In the **Files** pane (bottom right), click the `Scripts` folder, then click **`Combine_fog_data.Rmd`** to open it.
2. Run the whole script with **Run > Run All** in the top right of the script window (keyboard: `Ctrl + Alt + R` on Windows, `Cmd + Option + R` on Mac).
3. Watch the Console. You should see:
   - a small table showing how many files were found for each station,
   - messages like `EB: joining weewx file 20261014weewx_EB.csv`,
   - a summary table with the number of rows and the first and last date for each station,
   - a `0` for the duplicate check. If that number is not 0, something is off; see Troubleshooting.
4. When it finishes, the new file is at **`Data/PROCESSED/all_fog_station_data.csv`**. You can open it in Excel to look at it.

The script rebuilds this file from scratch every time from whatever is in `Data/RAW/`, so it is safe to run as often as you like.

### 6c. Make the diagnostic plots

1. Open **`Scripts/Diagnostic_Plots.Rmd`**.
2. Use **Run > Run All** again.
3. The plots appear in the **Plots** pane (bottom right). Use the arrows in that pane to flip through them.

The settings at the top of the script (for example the fog leaf wetness threshold, `fog_threshold_mV`) can be changed there if needed.

### 6d. Make the report analyses

Open **`Scripts/Manager_Analysis.Rmd`** and use **Run > Run All**. It takes a few minutes (the models are the slow part). Figures are saved to `Plots/` with an `mgr_` prefix and summary tables to `Plots/tables/`. These feed the report draft, which is kept locally (`Reports/` is ignored by Git). Settings such as the fog threshold, the dry-season months and the leaf wetness calibration slope are in the Settings chunk at the top.

### 6e. (Optional) Knitting to an HTML report

The **Knit** button turns a script into an HTML report. If you want to knit, first click the small arrow next to **Knit**, choose **Knit Directory > Project Directory**, and then click **Knit**. Without that change, knitting looks for the `Data` folder inside `Scripts/` and fails.

---

## 7. Adding new data after a station download

This is the routine you will repeat each time the stations are downloaded.

1. **Get updates first.** In GitHub Desktop, select this repository and click **Fetch origin**, then **Pull origin** if it appears. (ZIP users: skip this.)
2. Copy the new `.dat` files into `Data/RAW/`. Check the names follow the rules in Step 5. Leave the older `.dat` files where they are; they are all needed to build the full record, and overlapping dates are handled automatically.
3. Copy the newest weewx exports for EB and TP into `Data/RAW/`.
4. Open the project (`CABR-Fog-Monitoring.Rproj`) and run `Combine_fog_data.Rmd` (Run All).
5. Check the summary table: the `last_date` for each station should now match the new download date.
6. Run `Diagnostic_Plots.Rmd` and look over the plots for anything strange (sudden jumps, flat lines, missing stretches).

You do **not** need to edit any code for a normal download.

### When would I need to edit the code?

Only in the **Settings** chunk near the top of `Combine_fog_data.Rmd`, and only if:

- a station is added, removed or renamed (edit `stations`),
- a new station gets a weewx weather station (add it to `weewx_tz`),
- the data or output folder moves (edit `raw_dir`, `out_dir`, or `out_file`).

---

## 8. Saving your changes back to GitHub

Only needed if you changed a **script** and want to share it. Data files are never uploaded (the `Data/` folder is ignored by Git on purpose). You need to be added as a collaborator on the repo to push; ask the repo owner.

Using GitHub Desktop:

1. Open GitHub Desktop. Your changed files are listed on the left.
2. In the **Summary** box at the bottom left, type a short note, for example `Change fog threshold to 300 mV`.
3. Click **Commit to main**.
4. Click **Push origin** at the top.

Tip: pull before you start editing (Step 7, point 1) so you are working on the latest version and avoid conflicts.

---

## 9. Troubleshooting

| What you see | What it usually means | What to do |
|---|---|---|
| `there is no package called 'tidyverse'` (or another package) | The package is not installed | Run the `install.packages(...)` line from Step 3d |
| `cannot open file './Data/...': No such file or directory` | R is looking in the wrong folder, or the `Data` folders are missing | Open the project with the `.Rproj` file (Step 6a). Check that `Data/RAW` and `Data/PROCESSED` exist and are spelled exactly like that |
| The file count table is missing a station, or shows 0 files | No file names matched for that station | Check the file names against the rules in Step 5 |
| Warning: `Ignoring .dat files that do not match a known site/naming pattern` | Some `.dat` files have unexpected names | Rename the listed files to match the pattern, then run again |
| `EB: no weewx file found, CR800 data only` | No weewx file for that station in `Data/RAW/` | Add the latest weewx export, named like `20261014weewx_EB.csv` |
| Duplicate check is not 0 | Two rows exist for the same station, date and time | Tell the project owner; this should not happen |
| Knit fails but Run All works | Knit is using the wrong folder | See Step 6d |
| Code that ran yesterday now errors | Your copy may be out of date | Pull the latest version (Step 7, point 1) |

Still stuck? Copy the full error message from the Console and send it, along with which script and which step, to the project owner.

---

## 10. Notes about the data

- **Output columns.** The combined file has one row per station per 10 minute record. The first columns are `Station`, `date` and `time`, followed by the sensor columns (for example `AirT_C_Avg`, `RH_Avg`, `Rain_mm_Tot`, `WS_ms_Avg`, `BP_mbar_Avg`, and the leaf wetness columns such as `LWmV_17ft_Avg`).
- **Units are standardized.** The weewx (Davis) data is converted to match the CR800 units: rain from inches to mm, wind speed from mph to m/s, temperature from °F to °C, and pressure from inHg to mbar.
- **CR800 data wins.** At EB and TP, where both instruments record the same measurement, the CR800 value is kept and the weewx value is only used to fill gaps.
- **Overlapping downloads.** Each new download repeats some older records. The script keeps one row per station, date and time, so overlaps do not create duplicates.
- **Time.** Times are local time. CR800 times are taken as recorded by the logger clock, and weewx times (stored by weewx as UNIX timestamps) are converted to US/Pacific so the two line up.
- **Dropped columns.** For New New and Spicy Bunker, a set of extra CR800 columns (solar, lightning, tilt, standard deviations and similar) is removed. The full list is in the Settings chunk of `Combine_fog_data.Rmd` under `cr800_drop_cols`.

### Authors

Taro Katayama and Brent Wilder, Cabrillo National Monument, National Park Service.
