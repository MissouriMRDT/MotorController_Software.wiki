Welcome to the MotorController_Software wiki!

This software was developed in 2017 and hasn't changed since. This is primarily due to the complexity of the TI InstaSpin libraries and the learning curve of CodeComposerStudio.

The Motor controller software was developed from TI [InstaSpin Lab 05b](https://github.com/MissouriMRDT/MotorController_Software/blob/master/instaspin_labs.pdf), with parameters tuned for the NeuMotor 1907/3Y and modified to enable SCI communication (UART Serial) as specified in the [MotorWare HAL Tutorial](https://github.com/MissouriMRDT/MotorController_Software/blob/master/motorware_hal_tutorial.pdf).

# Programming
To flash the object file Lab05b.out onto the [LaunchXL-F28027f](https://www.digikey.com/product-detail/en/texas-instruments/LAUNCHXL-F28027F/296-37127-ND/4502825?utm_adgroup=xGeneral&slid=&gclid=EAIaIQobChMI-p3O6-iZ5QIVyEXVCh0jPQ_9EAAYASAAEgJTffD_BwE), follow the instructions below:

1. Download an Install [Ti GUIComposer v2](http://dev.ti.com/gc)
2. Set the LaunchXL switches to the flash configuration:
     a. Serial Switch Off
     b. Boot Switch: 1-On; 2-On; 3-On

3. Move [proj_lab05b.out](https://github.com/MissouriMRDT/MotorController_Software/releases/download/2018/proj_lab05b.out) to "C:\ti\guicomposer\webapps\InstaSPIN_F2802xF_UNIVERSAL" and rename the file to "appProgram.out"
4. Run "C:\ti\guicomposer\webapps\InstaSPIN_F2802xF_UNIVERSAL\InstaSPIN_UNIVERSAL.exe". 
5. Re-set the switches back to the run configuration:
     a. Serial Switch Off
     b. Boot Switch: 1-On; 2-On; 3-Off