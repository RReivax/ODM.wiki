This page will give you the basic steps to integrate your own application within Open Drone Monitoring!

## What is an application?

An application is a thread dedicated to processing **real time data**.

It can be developed regarding two approaches:
+ A loop application repeats a function forever (e.g. saving data each seconds),
+ A non-loop application is available to run its functions at any time (e.g. a costly function that would stop another thread for too much time).

## How is the application built?

Your application inherits of the virtual **odm::Application** class, and therefore must follow some rules to be controllable.

The methods you have to implement are :
+ initApp()
+ defAppType()
+ loopFct()
+ closeApp()

![Schema 1](http://i.imgur.com/4U6OCI3.png)
### initApp()
initApp() will be the first method called, its role is to initialize the component and check if everything is ready to run. If yes, it shall return true to let the application continue.

### defAppType()
defAppType() returns a boolean saying if the application has a loop treatment architecture or not.

### loopFct()
loopFct() is the method called in the loop (in case of a loop app). Since the loop is already set in the Application class, you shoudln't put any endless loop inside (e.g. while(!quitMyApp){...}).
You can terminate a loop application by returning a false in loopFct(). It can also be stopped by the user from the CLI.

### closeApp()
In any case of closing (self requested, or ordered in the CLI), closeApp() is the method called before your application's end. You can do data saving, and must close all sensibles components (e.g. sockets, asynchronous items) related to your app. If everything go well, return true and the thread will softly exit, if not, false and it will hardly terminate. 

## How to integrate your application?

You want to create the application: **myApp**.

After creating **myApp.cpp** and **myApp.h**, and putting them with the other source files, you will need to connect your application thread to the controller.

### Edit **controller.h**.

You have to include your application header **myApp.h**.
Then in the **private** section, declare your application as follow: 
    **app_myApp appmyApp;**

After that, connect a thread to your app by typing: **QThread appmyApp;**

### Edit **controller.cpp**.

1. In the **constructor**:

Start the thread : 
    **appmyApp.moveToThread(&appmyAppThread);**

Connect the signal to the slot: 
    **QObject::connect(&appdbSaveThread, SIGNAL(started()), &appdbSave, SLOT(launch()));**


2. In the **launchAll**:

Register your app in the launchAll() method if you want it to be automatically launch at the server start:
    **appmyApp.start();**


3. In the **processCommand**:

In this method you will configure the interaction threw the CLI with your application and the user.

        case MYAPP:
                if(l.size() >= 2){
                    switch (MetaEnum.keysToValue(l[1].toUpper().toLatin1())){
                        case START:
                            if(!appmyAppThread.isRunning()){
                                qDebug() << "Launching MYAPP...";
                                appmyAppThread.start();
                            }
                            else{
                                qDebug() << "MYAPPis already running.";
                            }
                        break;
                        case STOP:
                            if(appmyAppThread.isRunning() ){
                                qDebug() << "Stopping MYAPP...";
                                this->appmyAppThread.requestInterruption();
                            }
                            else{
                                qDebug() << "MYAPP is already down.";
                            }
                        break;

                        case RESTART:
                            if(appmyAppThread.isRunning() ){
                                qDebug() << "Stopping MAYAPP...";
                                this->appmyApp.closeApp();
                                this->appmyAppThread.quit();
                                qDebug() << "MYAPPstopped.";
                                qDebug() << "Launching MYAPP...";
                                this->appmyAppThread.start();
                            }
                            else{
                                qDebug() << "Launching MYAPP...";
                                appmyAppThread.start();
                            }
                        break;
                    }
                }
                else{
                    qDebug() << "Please specify an action (START, STOP, RESTART, SET <attribute> <value>); e.g. MAYAPP START";
                }
            break;
