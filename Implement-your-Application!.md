This page will give you the basic steps to integrate your own application within Open Drone Monitoring!

## What is an application?

An application is a thread dedicated program which can process either **real time data** or **saved data**.

It can be developed according to two manners: loop treatment repeat forever (like saving data each seconds), or one pass program (analysing the path of a UAV after its flight).

## How is build the appliction?

Your application herits of the virtual application class, and therefore must follow some rules to be controllable.

The methods you have to implement are :
+ initApp()
+ defAppType()
+ loopFct()
+ closeApp()

![Schema 1](http://i.imgur.com/_______)
### initApp()
initApp will be the first function called, its role is to initialize the coponent and check if everything is ready to run. If yes, it shall return true the let the application continue.

### defAppType()
defAppType returns a boolean saying if the application has a loop treatment architecture or not.

### loopFct()
loopFct is the function called in loop. Since the loop is already set in the Application class, you shoudln't put any endless loop inside (Ex: while(!quitMyApp){...}).
The loopFct can still terminate itself by returning a false boolean, or will be stoped by the user from the CLI.

### closeApp()
In any case of closing (self requested, or ordered), closeApp is the function called before your application's end. Do your data saving, closing others apps here. If everything go well, return true and the thread will softly exit, if not, false and it will hardly terminate. 

## How to integrate your application?

You want to creat the application: **myApp**

After creating your **myApp.cpp** and **myApp.h**, and puted them with the others source files, you will need to connect your application thread to the controller.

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

Register your app in the launchAll method if you want it to be automaticly launch at the server start:
    **appmyApp.start();**


3. In the **processCommand**:

In this method you will configure the iteraction threw the CLI with your application and the user.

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
