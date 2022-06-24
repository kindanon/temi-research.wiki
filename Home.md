## Background
 
This github exists to document the progress of developing custom applications & functional use cases for a temi robot.

Most the the code in the repo was developed with the intent of adding new functionality to temi to better fit the desired use cases.  There are four main applications hosted here.
- A React.js Webpage to host a UI pointing at a Database containing sample ford vehicle data & images
- An Express.js Webserver that hosts the webpage & an api pointing to the Database
- A React Native application that runs directly on the temi to display the UI 
- A React Native bridge, an experiment in controlling the temi robot directly through the custom UI by using a React Native bridge to link to the temi SDK

## Use Cases

### Dealership Customer Engagement 

 In this use case temi will be setup inside a dealership with the intent of engaging customers.  temi will be able to show customers to showroom floor vehicles & talk about their various selling points.  

### Ford Campus Guide

In this use case temi will be setup to act as a guide to various points inside a Ford campus, such as meeting rooms or a cafeteria.

### Ford Campus Security

In this use case temi will be setup to patrol Ford campuses to aid security in keeping an eye on various points of interest.

## Getting Started

### Initial setup

Initial temi setup is simple, just follow the props on the screen.  Afterwards you will need to download the temi mobile app.  This will can be used to customize & control the temi robot, and is needed to sign in to temi center, where most of the customization controls are located.  Once in temi center most customization will be through the use of sequences.

### Developing custom applications 

To get started developing custom apps for temi, you will need to setup an android workspace.  Once you have android studio you can connect to temi by navigating to the developer setting on the robot, and enabling connections.  You can then use ADB to connect from your workspace & push applications to run on the robot.

## Links

- [temi website](https://www.robotemi.com/) - The main storefront for purchasing temi robots

- [temi SDK github/documentation](https://github.com/robotemi/sdk) - Github containing the temi android SDK & the documentation for it

- [temi center](https://center.robotemi.com/) - Web utility for controlling/customizing the appearance & actions of temi

- [temi apps](https://www.robotemi.com/apps/) - Mobile phone application download link, (iOS & Android) 

- [React Native documentation](https://reactnative.dev/docs/getting-started) 

- [React documentation](https://reactjs.org/docs/getting-started.html)