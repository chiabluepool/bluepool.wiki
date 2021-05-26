If you are using command line make sure that you are in venv that was created inside the Bluepool directory. 
```
cd bluepool
. ./activate
```

# Quick start steps:

## 1) Create an account

Go to https://www.bluepool.io and create an account using your email address.

## 2) Install GUI or CLI

Download or build a Bluepool client.
Build instructions:[Build Instructions](https://github.com/chiabluepool/bluepool/wiki/Install)   
Mac Download:[Download](https://bluepooldownloads.s3.amazonaws.com/Bluepool-0.1.dev25.dmg)   
Windows Download:[Download](https://bluepooldownloads.s3.amazonaws.com/Bluepool.exe)    

## 3) Log in
### GUI instructions:   
Enter email and password when prompted in the GUI.
### CLI instructions:   
If you are using CLI edit the config.yaml file which is located at ~/.chia/bluepool/config/config.yaml and change
```
username: NULL
password: NULL
```
to
```
username: your email
password: your password
```
## 4) Create Plots
CLI instructions:   
Chia plots command is pre-set to plot to correct pool key, so you can use `chia plots create` the same way you did before.   
Make sure you are in Bluepool venv! (`. ./activate` inside Bluepool directory)
```
chia plots create -k 32 -b 4000 -u 128 -n 10 -t /work_folder -d /destination_folder
```

## 4) Start harvester (If using CLI)
CLI instructions:
```
cd bluepool
. ./activate
chia start harvester
```
GUI harvester start automatically when you log into your account using GUI
## 5) That's it! 
Once first plot is created harvester will start farming it and you are pooling!   
Good luck and have a great day!

