# Web Based DMBC – Design Document
Jared Cara, Vincent Acuesta, Genevieve Johnson, Taylor Miller-Ensminger

Dr. Putonti, Dr. Dong
## Overview
In the DMBC tool, developed by developed by Gao, Lin, and Dong a Bayes classifier is utilized to model microbial compositions using Dirichlet-multinomial distributions. This classifier shows great accuracy in classification and prediction in the context of identification of human disease. Prior machine learning implementations exist, including DMM models and random forest models, however they do not match the accuracy of the DMBC approach. Accessing this tool currently is free as a GitHub repository and the user to implement this tool using R for their own data sets. In order to make this tool more accessible, this project will make the tool available as a Python Flask web tool.

This implementation will make the tool much more user friendly and eliminate the need for users to be familiar with R and subsequently more accessible to the lay user. Our work will provide the user with a friendly GUI that is clear and easy to follow. Users will be able to select optimal parameters or use defaults defined by the program. Users can upload or select their own data sets for analysis using the DMBC tool and produce results that users will be able to use for their further analysis or conclusions. We intend to implement the DMBC tool through Python Flask with calls to the existing DMBC R package. 
## Context
Due to the growing research in the study of microbiomes across the human body and their functions in physiology, there is an increasing attention in their role in disease development and progression. Imbalances in microbiome composition is associated with many human diseases, including autoimmune diseases, inflammatory bowel diseases, and obesity, this in turn can be used as an indicator for diagnosing disease. Efficient and accurate identification of these microbiota conditions is a crucial step in this area of research. Current classification methods exist, including regression-based, support vector machines, random forest, and many other methods of classification. The issue with some of these current tools is the lack of ability to incorporate the probability of disease within the population into the model calculations. This can significantly affect the accuracy of diagnosis, so an implementation of Bayes classifiers can be a better method of prediction.

Prior Bayes classifier tools exist, however the first of which is not publicly available, the authors specified that further approaches could be important and likely an improvement on their work. This followed a multinomial model, which is unable to account for a highly variable data and improvements through Dirichlet-multinomial (DM) distributions can account for this extra variation. Developments of a Dirichlet-multinomial (DMM) model utilizes DM distributions from input data as parameters. An issue arises with this method where training sets must include all the microbiota taxa, this makes training sets increasingly large at the species level to be accurate. The development of a tool that solves the issues presented by naïve Bayes classifiers and the DMM models would allow for higher classification of microbiome conditions.

In the tool developed by Gao, Lin, and Dong, DM distributions combined with automatic feature selection were implemented to improve on previous Bayes classifier tools. In evaluating the success of the tool, the DMBC was compared against DMM and a random forest classifier in real-world microbiome data sets. This approach automatically selects a subset of taxa for training sets, in turn reduces the number of parameters in the classification, making an improvement over the DMM algorithm which considers all the taxa within the data set. An overview of the implementation can be seen in the figure below:

 IMAGE TO BE ADDED

To analyze the accuracy of the DMBC approach, irritable bowel syndrome (IBS) and nonalcoholic fatty liver diseases (NAFLD) microbiome datasets were used in comparison to the DMM and random forest classifiers. The improvements over these other models can be seen in the table below which can be seen as an increase in accuracy at both the genus and OTU level of identification.

 IMAGE TO BE ADDED

## Goals and non-goals
### Goals for our program
* Currently the DMBC is utilized by downloading the R program from the GitHub repository. We intent to make the tool accessible online
* A user should be able to upload data to the online tool for analysis
* The online tool should have an approachable GUI that allows for user data and personalized parameters, this would include:
	* A clear explanation of parameters
	* An understandable and easy to follow flow and direction
	* Default parameters in the case the user does not have preferences
	* The tool should produce results that users can understand and an explanation of the results.
### Non-goals
* Don’t change algorithm or what inputs are needed
* Implantation of the algorithm by calling the R functions in python rather than redeveloping the tool

## Milestones
To track progression, we will follow a series of milestones, this area may change as we continue to progress.

Week | Milestones and weekly plan
--------|--------
March 12 | Establish goals and outline
March 19 | Background information, introduction to Python flask, walk through of the DMBC GitHub project. Meeting with Dr. Dong to discuss topic and project needs.
March 26 (Initial presentation/ repo check 1) | Work on implementation of the current project into the flask tool
April 2 | Work on implementation of the current project into the flask tool, background to GUI start GUI work
April 9 (Repo check 2) | Finalize implementation as a flask tool and continue with GUI work
April 16 (Repo check 3) | Bug fixing and finalizing layout of online tool to maximize functionality and continuity.
April 23 | Bug fixing and preparation for final presentation and final documents
April 30 | Presentation and final due

## Proposed Solution	
This is an evolving section, we will continue to develop our planned solution as we explore the use of Python Flask and ways to integrate the existing R package. A typical user will view the DMBC web tool and be greeted by description of the tool and its use cases. There will be a dialog box for the user to select their data for analysis, as well as a description of the format the input data should be in. There will be several dialog boxes with dropdowns or entry fields for the user to select parameters to tailor the tool to their needs. Each parameter will have a description of the parameter and why they may want to adjust them, there will also be a default selected or a selection of defaults depending on the condition of their data. The user will then select a run box to start analysis of their data. The tool will give an error report if the user selects incorrect parameters or the data is not acceptable by the tool. We may implement an approximated completion time. When the results are completed, the page will display the results and perhaps a selection of graphs or charts generated by the tool. It will also specify where the results are located. A log will show the user what parameters they specified so if they wish to run the program again, they can tune an additional run to their needs.
