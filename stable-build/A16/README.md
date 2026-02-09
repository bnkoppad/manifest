## Android Release for Intel Edge Platforms

**Overview**  
This document provides release information, notes, and reference for Android on Intel Edge Platforms.   

**Important Notice**  
**Note:** This release is for testing and evaluation purposes only. _This is not intended for production use_.  

**What's Included**  
This document contains the necessary information about:  
 - Naming Convention 
 - Release Information  
 - Getting Started
 - Support

## Naming Convention

Releases are numbered and tagged according to the release version, timestamp, and the Android* dessert on which the release is based. The naming convention of a Edge BSP release tag is:

|Naming format| 
| ------ |  
|[Type]_[BSP].[Year].[Quarter].[Release Version]_A[Android Dessert] |

* The [Type] field specifies the type of the release package: ‘BM_BSP’ denotes a release for running Android in Baremetal (Native mode).  
* The [Year] field represents the Year when the agreed quality criteria were met.  
* The [Quarter] field represents the Quarter when the agreed quality criteria were met.  
* The [Release Version] field represents the Release version.  
* The [Android Dessert] field represents the version of Android dessert on which the release is based.  

**Example**:
|Release Tag|Comment|
|-----|----|
|BM_BSP_2026_Q1_V1_A16| Represents an Android 16 based BM release in 2026 Q1 version 1|

## Release Information

### Release Versions

| Release version | Android Version | Platform Supported |
| :--- | :---: | :--- |
|[BM_BSP_2026_Q1_V1_A16](#bm_bsp_2026_q1_v1_a16) | Android 16 | RPL-SR (i5-14500T) |


### Release Details  

### BM_BSP_2026_Q1_v1_A16

#### Manifest to use:  
BM_BSP_2026_Q1_V1_A16.xml

#### IFWI:  

| IFWI Document        | Document Link                                           |
|------------------------|----------------------------------------------------------|
| 13th Gen Intel® Core™ Processors and Intel® Core™ Processors (14th Gen) (Code named Raptor Lake -S/S Refresh) for Edge Platforms Reference UEFI BIOS/IFWI Version 6311_00 – IFWI Release Notes & Package                                    | i5-14500T        |

#### Platform supported:  

| Platform Family        | Supported SKUs                                           |
|------------------------|----------------------------------------------------------|
| Raptor Lake Refresh    | i5-14500T        |

#### Platform Features Supported:  

- RAM (32GB)
- Displays (USB Type-C, DP & eDP)
- Touch Enabled
- Audio – USB, Type-C and Onboard
- Storage (NVMe)
- Standard I/O - USB, Serial Ports
- Connectivity – Intel Wi-Fi 7 / BT 5.4, Wi-Fi 6 / BT 5.3
- USB Camera
- ADB over Ethernet
- Fast Boot / Secure Boot / AVB
- OTA Enabled


#### Known Issues
- Display brightness control is not functional on eDP 
- Screen flicker observed on Type-C touch display

## Getting Started

For detailed build and deployment instructions, please refer to the companion [Getting Started Guide](https://github.com/intel-innersource/os.android.edge.bsp.manifests/blob/a16/vertical/getting_started.md) which covers:  
 - System requirements and setup
 - Build environment configuration
 - Step-by-step build process
 - Loading and testing procedures  

## Support  
_This evaluation release is provided as-is for development and testing purposes. Please ensure you have the appropriate development environment and hardware before proceeding with the build and deployment process_.
