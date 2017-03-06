![Logo](http://i.imgur.com/k0H7uwA.png)

1. [[What is Open Drone Monitoring?|https://github.com/RReivax/ODM/wiki#what-is-open-drone-monitoring]]
2. [[Why use Open Drone Monitoring?|https://github.com/RReivax/ODM/wiki/Home/_edit#why-use-open-drone-monitoring]]
3. [[How does Open Drone Monitoring work?|https://github.com/RReivax/ODM/wiki#how-does-open-drone-monitoring-work]]
3. [[Examples of Applications|https://github.com/RReivax/ODM/wiki#examples-of-applications]]

## What is Open Drone Monitoring?
Open Drone Monitoring (O.D.M.) is an **open source software** aiming to:
+ Gather **real time data** about multiple flying drones,
+ Run rather costly algorithms/operations on this data **simultaneously**.

It works along with a **plugin** for the open source software [**Mission Planer**](http://ardupilot.org/planner/).
This plugin transmits real time data about the drone tracked by Mission Planer to a **specified destination**.

Connecting **multiple plugins** to O.D.M. allows to run simultaneously interesting algorithms/operations on **large drone data sets**.

## Why use Open Drone Monitoring?
O.D.M. was designed to allow you to **focus on the important**: the algorithms/operations you want to run on the data.

We implemented the **basic software layer** (Receiver/Dispenser) that handles:
+ The communication with the plugins (connection and reception),
+ The generation of a shared real time data set.

You don't have to bother with this part! If you want to know more details about the software, take a look at [[this section|https://github.com/RReivax/ODM/wiki#how-does-open-drone-monitoring-work]].

Every **application** that needs real time drone positioning data can easily be added on top of the basic layer.

![Schema 1](http://i.imgur.com/087BQ4U.png)

## How does Open Drone Monitoring work?

![Schema 2](http://i.imgur.com/XS3pztp.png)

## Examples of Applications
###Database historic

###Dynamic web map