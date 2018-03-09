# Overview
DMT Explore is an executable jar file that produces a tab delimited file containing all applications, versions and packages that have been delivered using the CAST Delivery Management Tool (DMT).  The tool is for reference purpose only and will NOT update any part of the deliver folder.  

## Target audience
This tool is to be used by the CAST CAST Delivery Specialist or onsite administrator. The user will need a working knowledge of the onsite CAST AIP environment.  

# Release History 
| Version  | Author | Description |
| ----- | -------------------- | --------- |
| 1.2 | Nevin Kaplan | Transferred from SVN |
|  |  |  |

# Use Cases
* Explore applications and packages that have been onboarded into CAST
* Reporting tool

# Compatibility
* CAST AIP Release: 8.0.x or better

# Installation Instructions
Download the [DMTExpore.jar](https://github.com/CAST-Extend/com.castsoftware.uc.DMTExplore/blob/master/target/DmtExplore.jar) file. 

# Usage 
DMT Explore is an executable jar file to run it 
1. Open a command prompt
1. Go to the folder containing it 
1. type:  java -jar DmtExplore.jar -dmtRoot <CAST Delivery Folder> -outputFile <output file name>
1. open the output file in excel

### Hint
The file is a standard tab delimited file so when it is opened in excel it should appear with 24 columns.  If it does not use the Text to Column option found in the excel Data ribbon. 

