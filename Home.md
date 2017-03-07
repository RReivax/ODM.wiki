**/!\ Project still in development: First version coming 10/03/2017**

![Logo](http://i.imgur.com/k0H7uwA.png)

1. [[What is Open Drone Monitoring?|https://github.com/RReivax/ODM/wiki#what-is-open-drone-monitoring]]
2. [[Why use Open Drone Monitoring?|https://github.com/RReivax/ODM/wiki#why-use-open-drone-monitoring]]
3. [[How does Open Drone Monitoring work?|https://github.com/RReivax/ODM/wiki#how-does-open-drone-monitoring-work]]
3. [[Examples of Applications|https://github.com/RReivax/ODM/wiki#examples-of-applications]]

## What is Open Drone Monitoring?
Open Drone Monitoring (ODM) is an **open source software** under [GNU Lesser General Public License](https://www.gnu.org/licenses/lgpl-3.0.en.html) coded with [**Qt**](https://www.qt.io/).

It aims to:
+ Gather **real time data** about multiple flying drones,
+ Run rather costly algorithms/operations on this data **simultaneously**.

It works along with a **plugin** for the open source software [**Mission Planer**](http://ardupilot.org/planner/).
This plugin transmits real time data about the drone tracked by Mission Planer to a **specified destination**.

Connecting **multiple plugins** to ODM allows to run simultaneously interesting algorithms/operations on **large drone data sets**.

## Why use Open Drone Monitoring?
ODM was designed to allow you to **focus on the important**: the algorithms/operations you want to run on the data.

We implemented the **basic software layer** (Receiver/Dispenser) that handles:
+ The communication with the plugins (connection and reception),
+ The generation of a shared real time data set.

You don't have to bother with this part! If you want to know more details about the software, take a look at [[this section|https://github.com/RReivax/ODM/wiki#how-does-open-drone-monitoring-work]].

Every **application** that needs real time drone positioning data can easily be added on top of the basic layer. If you want to create your own application, you can follow [this tutorial](https://github.com/RReivax/ODM/wiki/Implement-your-Application!).

![Schema 1](http://i.imgur.com/087BQ4U.png)

## How does Open Drone Monitoring work?
Here is a diagram about how the software works in details:

![Schema 2](http://i.imgur.com/vI0vz93.png)

Multiple **threads** run simultaneously in ODM: a Receiver, a Controller, a Dispenser and several Applications. The data is processed as follow:

1. ODM receives the drone data in **JSON** format. The **Receiver** handles the necessary sockets and the storage of the data in stacks (one stack/drone).
2. The Receiver sends the **top data set** of each stack to the Dispenser as a [**QVector**](http://doc.qt.io/qt-5/qvector.html) of [**QJsonObjects**](http://doc.qt.io/qt-5/qjsonobject.html).    The **Controller** is just here to ensure good coordination between the different threads.
3. The **Dispenser** updates the [**QVector**](http://doc.qt.io/qt-5/qvector.html) of [**QVariantMap**](https://doc.qt.io/qt-5/qvariant.html#QVariantMap-typedef) **state** that corresponds to the **most recent data** available about every drone.
4. Every **Application** can update its local copy of **state** to run every operation needed locally.

## Examples of Applications
###Database historic

Accessing the **state** QVector will give you the last konwn position of each UAV.
####But what if I want to work on a trajectory spread over time?
This simple application allows you to save the state of **state** at the frequency you want in a MySQL database. Thanks to that you will be able to have all the trajectoy of one UAV, or the postition of all the UAV at a precise moment, in one single query.
This application will need you to install **MySQL** on your server, and create a db named **odm_db**.
You are able to configure the connecting inforamtion of your SQL server in the app_sv_bdd.h file.


###Dynamic web map
This application uses the app_jsonStream class that connects to a web server and sends the drones states. This repository's example uses a simple node.js server and a map that locates the drones using their name, latitude and longitude.