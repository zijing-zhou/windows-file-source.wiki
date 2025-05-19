# Overview

This tool is designed to collect, analyze, and trace files involved in the Windows installation process. Its primary objective is to automate the download of the latest Windows installation image, deploy it in a virtual machine, and extract all files from both the installation media and the virtual machine disk during the installation process for comparative analysis. The tool implemented in Python, designed to run exclusively on Windows 10 or later.

## Key Capabilities
Automated Deployment: Automatically downloads the latest Windows installation ISO and deploys it into a virtualized environment.
File Extraction & Tracking: Extracts all files from the installation media and virtual machine disk, enabling file-level comparison and tracking.
Installation Footprint Analysis: Identifies which files are introduced during installation or update, including their source, method of acquisition, and exact time of creation or modification.

## Use Cases
System Security Assurance: Verifies that the system remains in a secure state throughout installation and update processes.
Patch Validation: Ensures all Windows updates and patches have been applied completely and correctly.
System Optimization: Provides insights for system footprint reduction by identifying non-essential components introduced during setup.

# Requirement 

## 1. About ISO File

1.1 Set ISO file path

1.2 Mount an ISO file as a virtual drive/partition

1.3 Unmount the virtual drive created from the ISO file

1.4 Compute the SHA hash of the ISO file

# Design

## 2. IsoMounter Class

2.1 set_iso_path function

2.2 mount function
Mount an ISO file as a virtual drive/partition

2.3 unmount function
Unmount the virtual drive created from the ISO file

2.4 get_iso_sha
Compute the SHA hash of the ISO file

