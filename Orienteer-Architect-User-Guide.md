**Orienteer Architect** - is Orietneer's module which allow yout to create database schema with graphical editor.

### Installation
1. Go to tab `Artifacts`.
![Tab "Artifacts"](https://i.imgur.com/7lk29YH.png)
2. Download module with artifactId `orienteer-architect`.
![Module 'orienteer-architect'](https://i.imgur.com/ArBCnsX.png)
3. Reload Orienteer. After Orienteer reloads you will see new class `ODataModel`. This class which allows creating schema with graphical editor.
!["ODataModel"](https://i.imgur.com/dorY84e.png)
***

### Create new data model
1. Click `Browse class` in class `ODataModel`
2. Set name and description of your data model.
You will see something as this:
![Orienteer Architect document](https://i.imgur.com/3J3CpsC.png)
***

### Managing classes
1. For create new class you can:
* Drag the icon ![Class icon](https://i.imgur.com/a2GUU20.png) to edit area.
* Click right mouse button. You will see this menu: ![Menu](https://i.imgur.com/KaS03Yf.png)
* Double click in empty edit area.

After one of this action you will see modal window for creating new class:
![Modal window for creating new class](https://i.imgur.com/D4NndDl.png)

Enter class name if your name is invalid you will see error message.
After class succesfully created you will empty class:
![Empty class](https://i.imgur.com/ilf6NzN.png)

This class exists only in editor, not in database. For create this class in database you must click on button 
`Apply Changes`

2. For add classes which exists in database you can:
* Drag icon ![Database icon](https://i.imgur.com/SbpY459.png) to edit area

* Click on right mouse button ![Menu](https://i.imgur.com/KaS03Yf.png) and choose "Add exists classes" in popup menu.

After one of this actions you will see modal window with exists classes:
![Exists classes](https://i.imgur.com/TLlFTNn.png)

Choose some classes and click on button `Add class(es)`. After this actions you can see that classes which already exists in database have different color that classes which do not exists in database:

![Exists and non exists classes](https://i.imgur.com/1FoBbed.png)

***

### Managing properties
1. For create new property you can:
* Drag icon ![Property icon](https://i.imgur.com/HH045Un.png) to edit area.
* Double click on class
* Hiver cursor and click rigth mouse button. After this action you will see: 

![Class popup menu](https://i.imgur.com/bJWcXKK.png)
Click on `Add property` action.

After one of this actions you will see: 

![Create property modal window](https://i.imgur.com/H8AbAIt.png)

You must enter name and type of new property. After succesfull property creating you will see class with property:

![Class with property](https://i.imgur.com/wo0Nnm7.png)

2. For property managing in class you can:
* Click on left icon in property and you will see edit property window.
* Click on right icon in property and you will remove property from class.
3. For change properties order in class you must drag and drop property. And change it's order.

***

### Class inheritance
For inherit one class from other class you must do this actions:
Hover mouse cursor on icon ![Inherit icon](https://i.imgur.com/uXcmRLi.png) (this icon will be visible after you hover mouse on class) and drag this icon to another class which will be parent of this class.
In result you will see something like this:

![Inherited classes](https://i.imgur.com/dmUfdyc.png)

***

### Saving editor state
For save editor state you must click on button ![Save data model button](https://i.imgur.com/WiRjICg.png)

***

### Write editor changes to database
For write editor changes to database you must click on button ![Apply editor changes button](https://i.imgur.com/hA3xtO3.png)

***

### Use fullscreen mode
For use fullscreen mode you must click `F11` or click `Maximize` in widget menu:

 ![Widget menu](https://i.imgur.com/QMRN3x1.png)