The following technologies are used in this project:

![](https://github.com/zijing-zhou/windows-file-source/blob/main/document/Technologies%20Diagram/technologies.jpg)

The original intention was merely to analyze the origins of files involved in the Windows installation process. In order to implement this concept, the following technologies were employed:

### About File

Retrieving file attributes on the Windows platform is required, including size, version, company name, and product name. In cases where the file is digitally signed, the signature details must also be collected.


### Download

The system must support file downloads using HTTP as well as magnet link (BitTorrent) protocols.

### HASH

To streamline data aggregation and analysis, the system performs concurrent hashing using SHA-1, SHA-256, and MD5 algorithms.

### ISO

Installation media are usually distributed as ISO images. To prevent any impact introduced by the extraction process, the ISO file should be mounted directly as a virtual optical drive. Additionally, hidden boot partitions and volume label information within the ISO must be extracted.

### VM

The system must support automated deployment of virtual machines, encompassing VM creation, installation execution, and automated shutdown. Oracle VirtualBox was chosen as the virtualization platform for this project.

Additionally, if this functionality proves feasible, we may conduct experiments involving periodic pauses during the Windows installation process in order to capture and analyze detailed installation stages.

### Database

To support data storage and statistical analysis, SQLite was selected as the database platform.

### Windows Installation Options

The goal is to track changes in installation files associated with various configuration options, specifically identifying which files are added or altered when additional options are enabled.

### Installation file structure

The data shows that a 5.3 GB Windows installation file comprises only 904 files, which are probably extracted during the installation process.
[Windows 10](https://github.com/zijing-zhou/windows-file-source/blob/main/datasets/windows%2010/zh-cn_windows_10_business_editions_version_21h1_updated_sep_2021_x64_dvd_023d42d3.csv)


