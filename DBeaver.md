To integrate in DBeaver, first, you need to add the Paradox driver:

First, go to menu: `Database -> Driver Manager`

![Driver Manager menu](DBeaver/1.png)

Then choose the `New` option to add the new driver

![New option](DBeaver/2.png)



In driver information windows, set:

* **Driver name: ** `Paradox`
* **Class name:** `com.googlecode.paradox.Driver`
* **URL Template** `{database}`
* **Check the options:** `Embedded`, `No authentication` and `Allow Empty Password`.

![Driver information](DBeaver/3.png)



Now, go to `Libraries` tab and select `Add Artifact` (you can add a file if you wish). 

![Libraries tab](DBeaver/4.png)



In the opened artifact window, set the values:

* **Group Id:** com.googlecode.paradoxdriver
* **Artifact Id:** paradoxdriver
* **Version:** LATEST

![Artifact window](DBeaver/5.png)



Confirm everything and its done for the driver. To use it, go to the new connection dialog (menu `Database -> New Database Connection`) and choose the `Paradox` on it.

![Driver Manager menu](DBeaver/6.png)



In the connection settings, inform the paradox file directory in `Database/Schema` and finish.

![Driver Manager menu](DBeaver/7.png)



If you choose the `Add Artifact` in driver configuration, the DBeaver may ask you to download it. Just confirm it in `Download` option.

![Driver Manager menu](DBeaver/8.png)



Now you can use it as usually. 

![Driver Manager menu](DBeaver/9.png)



Note: *In this version, the DBeaver can't see the tables, but it works and this behavior will be fixed in the next version.*