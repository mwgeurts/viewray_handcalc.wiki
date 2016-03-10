The following sections detail the use cases software requirements specifications for the ViewRay Secondary Dose Calculation tool.  Each use case is assigned a letter ID and describes the rationale, intended users, preconditions, a step by step sequence of events, and the software tool version where this use case was introduced.  

Software requirements are classified into three categories: user interface, functional, and non-functional.  Non-functional requirements are further broken down into three additional types: performance, compatibility and documentation.  Each interface and functional requirement is traced to a specific use case and step within the course of events and is provided a four character ID, where the first character is a letter indicating the requirement type and the final three are an incremental number.

Performance requirements may reference _modern hardware_.  This refers to a typical base-level configuration of a business desktop or laptop computer, which would include a 64-bit operating system, 4 GB of RAM, and Intel Core i5 processor at minimum.  Refer to the [[Unit Testing]] page for details on the system configuration used to verify these requirements.

To determine which requirements apply to a given software version, trace the requirement back to the Use Case using the referenced Use Case letter ID and note the version.  It is implied that all specifications attached to Use Cases that include the statement _and forward_ will continue to be applied to the current and all future versions of the application.

## Contents

* [Use Cases](#use-cases)
* [User Interface Requirements](#user-interface-requirements)
* [Functional Requirements](#functional-requirements)
* [Performance Requirements](#performance-requirements)
* [Compatibility Requirements](#compatibility-requirements)
* [Documentation Requirements](#documentation-requirements)

## Use Cases

| ID | A |
|----|---|
| Summary | Calculate beam on time for a fixed conformal field |
| Rationale | This is the first primary use case for this application, where the user knows the input parameters for a secondary dose calculation (dose, depth, SSD, etc.) and is looking to calculate the beam on time for a given source strength.  |
| Users | Medical physicist |
| Preconditions | The tool has tabulated TPR, Scp, and other reference data  |
| Course of Events | <ol><li>The user calls CalculateBeamTime() with the provided input parameters as arguments<li>The tool calculates and returns the beam on time as a structure</ol> |
| Version | 1.0.0 and forward |

| ID | B |
|----|---|
| Summary | Extract secondary dose calculation input parameters from a plan text report and compute the beam on time |
| Rationale | To automate the secondary dose check process, the tool should be capable of extracting the necessary input parameters from a text plan report and re-calculate the beam on time for all fixed conformal beams for comparison to the planned beam time.  |
| Users | Medical physicist |
| Preconditions | The user has generated a plan text report for a fixed conformal plan  |
| Course of Events | <ol><li>The user browses to and selects a plan text file to load<li>The tool extracts relevant dose calculation parameters for each beam<li>The tool displays the relevant parameters and re-calculated beam on time<li>The tool computes and displays the difference between planned and re-calculated time</ol> |
| Version | 1.0.0 and forward |

| ID | C |
|----|---|
| Summary | Extract secondary dose calculation parameters from a PDF report |
| Rationale | As an extension to Use Case C, the tool should be capable of extracting the same parameters from a PDF plan report |
| Users | Medical physicist |
| Preconditions | The user has generated a PDF text report for a fixed conformal plan  |
| Course of Events | <ol><li>The user browses to and selects a plan PDF file to load<li>The tool extracts relevant dose calculation parameters for each beam</ol> |
| Version | 1.0.0 and forward |

| ID | D |
|----|---|
| Summary | Generate report for secondary dose calculation |
| Rationale | Following Use Cases B and C, the user should be able to generate a report that documents the secondary calculation that can be saved in the patient's EMR |
| Users | Medical physicist |
| Preconditions | The user has loaded a plan report into the tool and re-calculated the beam on time  |
| Course of Events | <ol><li>The user clicks a button to print the plan report<li>The tool creates a PDF report containing the patient and machine information and calculation results for each beam<li>The PDF report opens using the default system application</ol> |
| Version | 1.0.0 and forward |

| ID | E |
|----|---|
| Summary | Calculate decay-corrected time to compare to delivery time |
| Rationale | Although the primary use case of the application is to check the planned beam on time, a secondary use case is to use the tool to verify that the (decay corrected) delivery beam on times are also consistent with the secondary check |
| Users | Medical physicist |
| Preconditions | The user has loaded a plan report into the tool and re-calculated the beam on time  |
| Course of Events | <ol><li>The tool loads source calibration information from a plan or source calibration report<li>The tool displays the source calibration parameters<li>The tool uses the source calibration parameters to decay correct each calculated beam on time to the current time<li>The tool displays the decay corrected time</ol> |
| Version | 1.0.0 and forward |

## User Interface Requirements

| ID | Case | Step | Requirement |
|----|------|------|-------------|
| U001 | B | 3 | A graphical user interface shall open when the user executes HandCalcUI |
| U002 | B | 3 | The interface shall include a table for displaying patient information |
| U003 | E | 2 | The interface shall include a table for displaying source calibration information |
| U004 | B | 3 | The interface shall include a table for displaying beam information |
| U005 | B | 1 | The interface shall include a button to __Browse__ for a plan report |


## Functional Requirements

| ID | Case | Step | Requirement |
|----|------|------|-------------|


## Performance Requirements

| ID | Case | Step | Requirement |
|----|------|------|-------------|


## Compatibility Requirements

| ID | Case | Step | Requirement |
|----|------|------|-------------|


## Documentation Requirements

| ID | Case | Step | Requirement |
|----|------|------|-------------|
| D001 | A | 1 | Documentation shall be provided to describe how to install the application |