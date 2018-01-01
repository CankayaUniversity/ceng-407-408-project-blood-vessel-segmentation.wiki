# Table of Contents

[LIST OF FIGURES](https://github.com/CankayaUniversity/ceng-407-408-project-blood-vessel-segmentation/wiki/Software-Requirements-Specification#list-of-figures)  
	
[LIST OF TABLES](https://github.com/CankayaUniversity/ceng-407-408-project-blood-vessel-segmentation/wiki/Software-Requirements-Specification#list-of-tables)  
## 1. [INTRODUCTION](https://github.com/CankayaUniversity/ceng-407-408-project-blood-vessel-segmentation/wiki/Software-Requirements-Specification#1-introduction-1)  
	
**1.1** Purpose  
	
**1.2** Scope of Project  
	
**1.2.1** Benefits  
	
**1.3** Glossary  
		
**1.4** Overview of the Document  
	
## 2. [OVERALL DESCRIPTION](https://github.com/CankayaUniversity/ceng-407-408-project-blood-vessel-segmentation/wiki/Software-Requirements-Specification#2-overall-description-1)   
	
**2.1** Product Perspective	  

**2.3** User Characteristics  
	
**2.3** Constraints  
	
**2.4** Risks  
	
**2.5** Assumptions  
	
## 3. [REQUIREMENTS](https://github.com/CankayaUniversity/ceng-407-408-project-blood-vessel-segmentation/wiki/Software-Requirements-Specification#3-requirements-1)  
	
**3.1** Specific Requirements  
 	
**3.1.1** User Interfaces  
	
**3.1.2** Hardware Interfaces  
	
**3.1.3** Software Interfaces  
	
**3.1.4** Communications Interfaces  
	
**3.2** Functional Requirements  
	
**3.3** Software System Attributes 
	
**3.3.1** Performance  
	
**3.3.2** Availability  
  
**3.3.3** Security  
  
**3.3.4** Portability  
  
**3.3.5** Usability  
	
**3.3.6** Scalability  
  
**3.3.7** Ease of Use  
  
## 4. [UML ANALYSIS MODEL](https://github.com/CankayaUniversity/ceng-407-408-project-blood-vessel-segmentation/wiki/Software-Requirements-Specification#4-uml-analysis-model-1)  
 	
**4.1** Use Cases  
	
**4.1.1** Actors  
	
**4.1.2** Stakeholders  
	
**4.1.3** Use Case Diagram  
	
**4.1.3.1** Brief Description of Use Case Diagram  
	
**4.1.4** Use Case Descriptions  
	
**4.2** State chart Diagrams  
  
## 5. [REFERENCES](https://github.com/CankayaUniversity/ceng-407-408-project-blood-vessel-segmentation/wiki/Software-Requirements-Specification#5-references-1)  
























## List of Figures  

Figure 4.1.1. Obstruction Detection System Use Case Diagram  
  
Figure 4.2.1. Obstruction Detection State Chart Diagram  

## List of Tables  
  
Table 1.3.1 Glossary of SRS  

Table 4.1.1. Upload Image Use Case Description  
	
Table 4.1.2. Click Find Congestion Button Use Case Description  
	
Table 4.1.3. Customize Markings Use Case Description  
	
Table 4.1.4. Save Results Use Case Description  
	




















## 1. INTRODUCTION  
  
This document provides detailed information about the requirements of obstructions detection system software. It will explain the purpose and features of the proposed method, the working principles of this method and the general information about the difference of the proposed method from previous studies. This document is intended for both stakeholders and developers who are working on such work.  
  
### 1.1 Purpose  

This project's main purpose is to find congestions inside vessels in eye angiographic images therefore, primary objective is to reduce the effort spent by the doctor to detect eye diseases.  
 
The main motivation for the ophthalmologist to use this software is to allow the software to interpret the image much more quickly with immense accuracy and precision to reduce the time spent on a single patient so that the doctor can deal with more patients in the same time.
 
### 1.2 Scope of the Project  

This software system will be an Obstruction Detection System for an ophthalmologist. This system will be designed to maximize the ophthalmologist’s productivity by providing tools to assist in automating the congestion detection process inside retinal vessels, which would otherwise have to be performed manually. By maximizing the ophthalmologist’s work efficiency and production the system will meet the ophthalmologist’s needs while remaining easy to understand and use. More specifically, the system is designed to automatically identify obstructions however, in case of any possible error, the ophthalmologist is also asked to provide a feedback about the congestion spots that system has already found.  
   
### 1.2.1 Benefits  

Thanks to this software, the ophthalmologist can diagnose multiple patients in the time needed to diagnose a single patient. In addition, early and more accurate diagnosis will prevent the disease to advance any further thus, it may even save some from going blind.  

### 1.3 Glossary  
| Term  | Definition |
| ------------- | ------------- |
| Fundus Image  | Fundus photographs are visual records which document the current ophthalmoscopic appearance of a patient's retina [2].  |
| Ophthalmologist  | Doctor who specialized in eye and sight care.  |  
| Fluorescein  | Chemical used for enhancing the brightness of the vessels.  |  
| SRS  | Software requirements specification.  |  
| Obstruction  | Congestion resulting eye strokes.  |  
| Stakeholder  | People with any interest in project’s outcome.  |  
| Diagnose  | Identify the nature of the medical condition.  |  
  
**Table 1.3.1 Glossary of SRS**  

### 1.4 Overview of the Document  

The rest of this paper is organized as follows:  

Section 2 describes the definition, specification of the project and properties of the method and its application for users who use the system and read the document. The constraints and risks of this method are mentioned. Section 3 is mainly written for developers of this system and describes in technical terms the details of the requirements of this system. Section 4 describes the specifications of actors and stakeholders and their interactions with the developed method are presented. The functions used by the user in order to use the project software and the tasks of these functions are described.
  
## 2. OVERALL DESCRIPTION  

### 2.1 Product Perspective  

The software described in this SRS allows the doctor mark congestions inside the veins by a specified geometrical shape and color in order to see them easily. After the software done its marking process, doctor can choose between two diagnosis option which are diagnose the disease himself/herself or letting the software to interpret the situation. Software will have pre-prepared results for certain values. Those result outputs are diagnostics collected from doctors prior to the development phase of the software. By selecting automatic diagnosis option, doctor can either accept the result or make changes on it. Either way, he/she accelerates the process of diagnosis.  

### 2.2 User Characteristics  

Expectation from the users who read the document should have knowledge about the concepts related to image processing and in the eye area in medical science.  

Expectation from the users who use the system should have knowledge about the topics and concepts related to medical science. That is, the user is expected to be an ophthalmologist.
  

### 2.3 Constraints  

Type of the image to be processed is a constraint for this software. Image needs to be in DICOM standards as most of the medical images share this standard.  

This software is also constrained by the capacity of the storage of computer the software is running on as the software allows ophthalmologist to save results.

### 2.4 Risks  

While transferring the fundus image into the software, image quality may be reduced or can pick unwanted noise. Both will cause software to interpret the fundus image with poor accuracy. Software may mark spots without any congestion occurring or miss spots where the congestion actually exists.  

### 2.5 Assumptions   

The accuracy and precision percentage of the software finding the congestion spots in the veins in fundus images will be in direct proportion to the quality of the photograph and also automatic diagnosis computed by this software will be generating outputs as similar as ones that the doctor himself/herself does.  
 
## 3. REQUIREMENTS  

### 3.1 Specific Requirements  

### 3.1.1 User Interfaces  

The only UI shown in this project is the main form divided into sub parts which are:  
*	Upper horizontal menu including file operations (upload/save).  
*	Division where the pre or post processed image is shown.  
*	Result division for output and diagnosis to be shown.  
*	Toolbar to allow user to select marking shape and color of the congestion.  
*	Checkbox to indicate whether diagnose operation will be automatic or manual.  

### 3.1.2 Hardware Interfaces  

No hardware interfaces needed to run this software however, fundus camera is recommended and required for gathering retinal images with maximum quality thence software will run on its maximum efficiency.  

### 3.1.3 Software Interfaces  

Software presented in this SRS does not need any other software interface than the operating system itself.  

### 3.1.4 Communications Interfaces  
  
No internet connection is required to run this software thus there will not be any communication interfaces.  

### 3.2 Functional Requirements  
| Requirements  | Descriptions |
| ------------- | ------------- |
| FR01  | User shall be able to upload fundus images to the software.  |
| FR02  | User shall be able to change color and geometrical shape of the marks.  |  
| FR03  | User shall be able to save processed image to specific location with specified name along with the results formatted in a .txt file.  |  

### 3.3 Non-Functional Requirements  

### 3.3.1 Performance  
| Requirements  | Descriptions |
| ------------- | ------------- |
*	Segmentation process shall take no more than 5 minutes.  
*	Accuracy percentage of the output image shall be higher than %60. 
 
### 3.3.2 Usability  
 | Requirements  | Descriptions |
| ------------- | ------------- |
| U01  | Software shall accept image formats of .jpg and .png  |
| U02  | Software shall be able to maintain any size of image.  | 



## 4. UML ANALYSIS MODEL   
 
### 4.1 Use Cases  

### 4.1.1 Actor(s)  

**User:** User is a person who uploads the images in the form necessary for segmentation of the system developed for blood vessel segmentation. User can perform any necessary operations according to the function of the button by selecting any of the accessible features or buttons in the system, such as segmenting the image or showing results obtained and recording these results.  

### 4.1.2 Stakeholder(s)  

**Project Advisor:** The project advisor is responsible for delivering the project on time and on a given budget. They usually work together and guide the team that develops the project so that the goals in the project can be fulfilled correctly.  

The Project Manager's goals are;
* 	To follow the project and check if it is done as requested.
* 	To ensure that the risks and problems are properly handled.
* 	Working with the group to motivate them and give the necessary support.  

**Project Development Team:** It is a team of people who design the project given by the project advisor according to the desired characteristics and who play an active role in the project by working together within the project.  

The Project Development Team's goals are;
* 	To make the project timely and correctly.
* 	To be able to complete the project in accordance with the quality and rules as much as possible.
* 	To obtain high accuracy and low computational time as segmentation results.  

**Doctor:**  Doctor is the person who wants the project and will use it after the project is done. It is the person who guides to the project development team with project advisor about the necessary progresses of the project and how the project should be.  

The Doctor’s goals are;
* 	To use provided method and software for better and faster disease diagnosis.  

### 4.1.3 Use Case Diagram  

Figure 1 presents a use case diagram for the subject blood vessel segmentation system. The system shows the operations that end users can perform.  
![](https://drive.google.com/uc?id=1malBzgz5csM97AcA4eueOEbWFrSxaNyo)
 
**Figure 1 Blood Vessel Segmentation System Use Case Diagram**
### 4.1.3.1 Brief Description of Use Case Diagram  

After opening the software, the process begins with the "Upload Photo" use case. This is the step where user uploads the image into the software to start segmentation process. After the image is loaded, user will start the segmentation process. Clicking the "Segment" button will trigger the segmentation method to start and generate couple of detailed images which are either binarized or normalized. The use case "Show Results" will now allow the user to see segmented image and its accuracy or specificity results. With the results the user can decide if the segmented image is useful for his/her diagnosis or not. "Save Results" use case allows user to save the output image to specific location.  

### 4.1.4 Use Case Descriptions  
| Use Case  | Upload Photo |
| ------------- | ------------- |
| Primary Actor  | User  |
| Goal In Context  | Loading the image into the software to be processed.  |  
| Preconditions  | None  | 
| Trigger  | None  |
| Scenario  | User selects an angiographic image that belongs to a patient and loads it into the software to be processed.  | 
| Exceptions  | Wrong format or poor quality image is selected to load.  |  

**Table 1 Upload Photo Use Case Description**  

| Use Case  | Click Segment Button |
| ------------- | ------------- |
| Primary Actor  | User  |
| Goal In Context  | Start segmentation process.  |  
| Preconditions  | An angiographic image shall be loaded into the software.  | 
| Trigger  | User clicking the "Segment" button.  |
| Scenario  | User wants to see segmentation results.  | 
| Exceptions  | None  |  
  

**Table 2 Click Segment Button Use Case Description**  

| Use Case  | Show Results |
| ------------- | ------------- |
| Primary Actor  | User  |
| Goal In Context  | Viewing the segmentation results such as accuracy and specificity.  |  
| Preconditions  | None  | 
| Trigger  | User clicking the "Show Results" button.  |
| Scenario  | User wants to view results and diagnose the state of the patient.  | 
| Exceptions  | Process failure due to poor quality of the image.  |  
   
**Table 3 Show Results Use Case Description**  

| Use Case  | Save Results |
| ------------- | ------------- |
| Primary Actor  | User  |
| Goal In Context  | Saving the output image.  |  
| Preconditions  | Success of the segmentation process.  | 
| Trigger  | User clicking the "Save" button.  |
| Scenario  |User wants to save output image to diagnose later or for any achieving purpose.  | 
| Exceptions  | Low memory to save output image on host computer.  |  

**Table 4 Save Results Use Case Description**  

## 4.2 Activity Diagrams  

### 4.2.1 Class Descriptions  

//To do  

### 4.3 State Chart Diagrams  

//To do
