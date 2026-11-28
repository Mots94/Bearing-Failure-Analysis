# Project Overview

One of the common challenges in manufacturing environments is the premature failure of integral machine components needed for essential function.  Ball bearings are one such component that will eventually fail, but it is not necessarily clear what the root cause of failure was.  Additionally, in instances of failure during machine production, downtime can be impactful to the operating company.  Therefore, prediction of bearings near failure is a valuable asset, as it can provide insight into improved preventative maintenance schedules.  This is especially true for machinery compnents which have varying environmental stresses placed upon them such as pressure and temperature.  A dataset of bearings in various states was utilized for this project to determine if a meaningful predictive model could be derived for the purpose of predicting failure prior to actual failure.  

# Dataset description

The dataset used for this project was originally created by researchers at the University of Ottawa.  The researchers collected sensor measurements on 20 bearing samples using a test rig to mount the bearings to a motor shaft.  The types of sensor data collected are vibration, acoustic, and temperature differential using an accelerometer, microphone, and thermocouples respectively.  The dataset consists of 60 .csv files, with each file representing a bearing sample in either a healthy, developing fault, or faulted state.  Each file utilizes a standard naming convention for descriptive labeling (i.e. "fault type-bearing sample number-bearing state").  Therefore, there are 20 files representing all 20 bearings in their healthy state.  The remaining 40 files are split evenly between developing fault and faulted states.  The table below was provided by the researchers to associate this naming convention to a bearing sample, fault type, and fault state. Leading letters H, I, O, B, and C represent the healthy, inner race fault, outer race fault, ball fault, and cage fault states respectively.  Each file represents a measurement period of 10 seconds with a measurement frequency of 42,000 Hz.  The granularity of this measurement lends itself well to identifying patterns in sensor data and potentially to developing a predictive model for bearing failure.

![Bearing_Dataset](images/Bearing_Dataset_Table.png)
# Workflow diagram

This project generally followed the workflow set out in the chart below.  Minor revisions were made to the workflow as more insight was gained during the course of the project.  For example, the original workflow did not include engineering of the target variable because it was not initially clear whether this was included in the dataset.  The data cleaning stage of the project indicated that this step was necessary, so it was included in the workflow diagram.
![Work_Flow](images/Bearing_Analysis_Project_Flow.png)
# Key visualizations
# Model comparison
# Results
