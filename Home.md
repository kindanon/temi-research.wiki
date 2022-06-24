## Background
 
This github exists to document the progress of developing custom applications & functional use cases for a temi robot.

Most the the code in the repo was developed with the intent of adding new functionality to temi to better fit the desired use cases.  There are four main applications hosted here.
- A React.js Webpage to host a UI pointing at a Database containing sample ford vehicle data & images
- An Express.js Webserver that hosts the webpage & an api pointing to the Database
- A React Native application that runs directly on the temi to display the UI 
- A React Native bridge, an experiment in controlling the temi robot directly through the custom UI by using a React Native bridge to link to the temi SDK

Additionally, this wiki provides a guide on how the use cases where setup through temis UIs 

## Getting Started

### Initial setup

Initial temi setup is simple, just follow the prompts on the screen.  Afterwards you will need to download the temi mobile app.  This app can be used to customize & control the temi robot, and is needed to sign in to temi center, where most of the customization controls are located.  Once in temi center most customization will be through the use of sequences & UI tweaks.  The links can be found in the links section.

### Developing custom applications 

To get started developing custom apps for temi, you will need to setup an android workspace.  Once you have android studio installed you can connect to temi by navigating to the developer setting on the robot, and enabling connections.  You can then use ADB to connect to temi from your workspace & run applications on the robot.  At present temi only supports android 6, which may require you to install older versions of gradle especially if you plan on using the temi sample SDK.  The link to the SDK & the documentation can be found in the links section.

## Use Cases

### Dealership Customer Engagement 

For this use case temi will be present in dealerships & will engage customers by showing them around showroom floor vehicles & talking about their selling points.

For this use case you will need to access to the space where temi will be present & temi center.  You will also need the text of what you would like temi too say.

This use cases makes use of several of temis native functionalities.
- mapping & navigating abilities
- action sequences 
- text to speech
- facial recognition (used to approach/greet people)

Once you have access to the space, you can lead temi around to map out the area.  On the robots screen, you can drop pins as checkpoints that temi can navigate too.  Once temi has mapped out the space, boot up temi center and import the map, from here you can add more pins, and set temis orientation when navigating to those pins.  You can add buttons to the homescreen, and upload images to customize those buttons.  You can also create sequences with text, which temi will both display & speak out loud.  By setting a homescreen buttons to start a sequence you can have temi navigate to specified points around the showroom vehicle, and talk about features customers may be interested in.

### Ford Campus Guide

For this use case temi will be setup to act as a guide to various points inside a Ford campus, such as meeting rooms or a cafeteria.

Once again you need access to the space & temi center, and this use case will make use of temis mapping & navigating abilities

Just like above, once you have access to the space you can lead temi around to map out the area, and drop pins for future navigation.  Using temi center you can add buttons to the homescreen so that users can select the area they would like guidance too.


### Ford Campus Security

For this use case temi will be setup to patrol Ford campuses to aid security in keeping an eye on various points of interest.

Again, this use case requires access to the space & temi center, but temi center will also need to be made available to the security team.

This use cases makes use of several of temis native functionalities.
- mapping & navigating abilities
- action sequences + scheduler
- telepresence video calling

This use case is mostly the same as the above examples.  After mapping the space temi can be assigned locations to visit on a scedule, and when there, the security team can use temi center to remotely view the area through temis camera.  If needed they can also take control and personally navigate the temi to areas of interest.

## Links

- [temi website](https://www.robotemi.com/) - The main storefront for purchasing temi robots

- [temi SDK github/documentation](https://github.com/robotemi/sdk) - Github containing the temi android SDK & the documentation for it

- [temi center](https://center.robotemi.com/) - Web utility for controlling/customizing the appearance & actions of temi

- [temi apps](https://www.robotemi.com/apps/) - Mobile phone application download link, (iOS & Android) 

- [React Native documentation](https://reactnative.dev/docs/getting-started) 

- [React documentation](https://reactjs.org/docs/getting-started.html)