---
title: "Coreus OSC"
description: "Android OSC controller"
tags: ["Android","Sensors", "Controllers"]
weight: 7
draft: false
date: 2020-08-20
logo : "coreusc"
---



Coreus is an OSC-based controller and sensor transmitter for android devices. It primarily specializes in working with Rhino/Grasshopper (available in [food4rhino](https://www.food4rhino.com/en/app/coreus)) though it is fully compatible with other OSC-support applications or devices.

#### Coreus Grasshopper

Coreus plugin is the native receiver for an android application with the same name. It can provide users with various components, though this plugin starts with just two components that are accessible for users. Unfortunately, this plugin has currently created for Windows users, and it may not work correctly for the Mac-OS version of Grasshopper.

.

![o](https://static.food4rhino.com/s3fs-public/users-files/amin-bahrami/app/screenshot_20211203-103322_coreus.jpg?LG8DYCM0ZavFK6M7xjLRA7b1X8krcl2m)
![o](https://static.food4rhino.com/s3fs-public/users-files/amin-bahrami/app/screenshot_20211203-103322_coreus_copy.jpg?ei2tZtHlq8ZICXI1cP4K3ppdgGsJt9VO)

.

Coreus Sensor: Listens to `port 50047` from the application for any activated sensors data with the bit rate set in the application
Coreus Controller: Listens to `port 50048` for any controllers the application provides like slider-box, text-box, touch-board, launchpad
Once the listener components receive the related OSC messages, the other component will be added. For example, as the first message from a device sends through a wifi network (with UDP protocol), the Coreus-Controller component will add a Touchboad component for that specific android device with its unique signature (by default, the IP address of the device).

Supported sensors are Light, Proximity, Gravity vector, Rotations (Azimuth, Pitch, Roll), Linear Acceleration which can be added or removed. For more technical details, refer to the application's help.

- Link at [Google Play Store](https://play.google.com/store/apps/details?id=net.helioripple.coreus)
- Direct link [Coreus.apk](/Files/SealView.apk)
