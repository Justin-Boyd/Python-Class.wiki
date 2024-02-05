# Overview

## Python for Security

* Can be used for security purposes
* Dedicated libraries are constantly being developed.
* Flexible security measures

## Information Gathering

* Critical Information
  * Identifying the relevant information and knowing how to leverage it

* Log Parsing
  * Extraction of specific information from logs without the use of third parties

## Forensic Tools

* Finding Evidence
  * Every compromised system or suspicious activity leaves some kind of evidence behind.

* Data Analysis
  * Python can help analyze data, locate evidence faster, and determine conclusions based on the evidence.

## Automation

* Efficiency
  * Performing a procedure with minimal human assistance

* SIEM Integration
  * Used for process automation in SIEM systems

## ARP Spoof

* MAC address impersonation
* Manipulating data in an ARP table
* Commonly used in On-Path attacks
* Identified by MAC address duplication

## ARP Spoof Detector

* Automated detection script
* Identifies if a machine is under attack
* The project that follows involves building an ARP Spoof detector.

# Project Requirements

## Before You Start

* Read the story before starting.
* Divide the objective into smaller goals.
* Write a workplan before starting.
* Combine the different goals into a working script.
* It is recommended to verify the output of the code at each and every step.

## The Story

* The HackRS company suspects an On-Path attack on multiple stations is under way.
* Verify if a station is being ARP Spoofed.
* Use Python to perform the verification.
* The script should check if the current machine is under an On-Path attack via ARP Spoof.

# Project Steps

## ARP Table Extraction

* The ARP table can be accessed via the OS library.
* Its lines should be extracted and saved.

## Address Dictionary Creation

* Filter the extracted data and save it to a dictionary for easy use.

## Duplication Check

* Check if a MAC address exists more than once in the system.
* If so, a notification should be printed.

## Logging

* The program must log ARP Spoofing activity by creating a log file that includes time-related data (when the activity occurred, for how long, etc.).

## Correct Functionality

* Make sure the program is divided into functions, the variables have logical names, and the program has an overall logical flow.
* The program must be executed only if the main file is run.