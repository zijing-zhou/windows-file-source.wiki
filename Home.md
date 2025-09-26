# Overview

This tool is designed to collect, analyze, and trace files involved in the Windows installation process. Its primary objective is to automate the download of the latest Windows installation image, deploy it in a virtual machine, and extract all files from both the installation media and the virtual machine disk during the installation process for comparative analysis. The tool implemented in Python, designed to run exclusively on Windows 10 or later.

## Key Capabilities
Automated Deployment: Automatically downloads the latest Windows installation ISO and deploys it into a virtualized environment.
File Extraction & Tracking: Extracts all files from the installation media and virtual machine disk, enabling file-level comparison and tracking.
Installation Footprint Analysis: Identifies which files are introduced during installation or update, including their source, method of acquisition, and exact time of creation or modification.

## Considerations Regarding Software Licensing
Considering that Windows system copyrights are protected by applicable laws, this project will prioritize using Windows Evaluation editions and strictly limit the validity period of virtual machines to within 90 days. For comparative analysis, unactivated official versions will also be used for short-term evaluation.

## Use Cases
System Security Assurance: Verifies that the system remains in a secure state throughout installation and update processes.
Patch Validation: Ensures all Windows updates and patches have been applied completely and correctly.
System Optimization: Provides insights for system footprint reduction by identifying non-essential components introduced during setup.

# Requirement 

## R1. About ISO File

R1.1 Set ISO file path

R1.2 Mount an ISO file as a virtual drive/partition

R1.3 Unmount the virtual drive created from the ISO file

R1.4 Compute the SHA hash of the ISO file

# Design

## D1. IsoMounter Class

D1.1 set_iso_path function

Set ISO file path

D1.2 mount function

Mount an ISO file as a virtual drive/partition

D1.3 unmount function

Unmount the virtual drive created from the ISO file

D1.4 get_iso_sha

Compute the SHA hash of the ISO file


# Install

‌Download the SDK‌ from the official VirtualBox website, ensuring compatibility with your system version.
‌Run the installation command‌ (e.g., for Python):
.\VirtualBoxSDK-7.2.2-170484\sdk\installer\python>python vboxapisetup.py install



