[**Orbeon®**](http://www.orbeon.com) **Bridge** for [**GemStone/S®**](http://www.gemtalksystems.com) is an abstract name given to a group of **GemStone/S packages** that can interact with the **_Java Application_** **Orbeon Forms**.

**Orbeon Bridge** is the software that make possible the communication between a **Java Application** with a **Smalltalk Application**. 
A classic **Java Application** with a **Relational Database** interact with **GemStone/S Object Server** a pure object world.

The two main goals of **Orbeon Bridge** is to have a representation of **Orbeon Forms** in an **Object Database** rather than in **XML** and finally give the functionallity of a _**Workflow of Forms**_.

**Orbeon Bridge packages** have the following functionalities:
* Import Orbeon Form Definitions from MySQL DB (extensible to others db).
   - It creates from the XML Form Definition an object representation of the Form Definition.
* Import Orbeon Form Instances from MySQL DB (extensible to others db).
   - It creates from the XML Form Instance an object representation of the Form Instance.
* Process Orbeon Forms in XML format after being POST by the user.
   - Orbeon do a POST to a REST services and it is processed and added to GemStone/S object base.
* Synchronization between Orbeon MySQL Database and GemStone/S Object Database.

**Orbeon Bridge Workflow packages** have the following functionalities:
* Create Process Definition. A collection of transitions.
* Each Transition has an Start Form and End Form.
* Each form is an Orbeon Form.
* Create instances of a given Process Definition.
* Each transition can have:
   - Creation Conditions (form amount > 15000)
   - End Conditions (unused)
   - Role conditions (role='admin', form amount > 15000) (role='user', form amount <= 15000)
   - Expected Results
* Display Orbeon in a IFrame or in a different page (configurable by user).
* Backoffice and Frontoffice web applications.
* Import Orbeon Form Process from a [Bizagi](http://www.bizagi.com/en/bpm-suite/bpm-products/modeler) XPDL file.