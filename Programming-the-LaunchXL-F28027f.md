Welcome to the MotorController_Software wiki!

This software was developed in 2017 and hasn't changed since. This is primarily due to the complexity of the TI InstaSpin libraries and the learning curve of CodeComposerStudio.

The Motor controller software was developed from TI [InstaSpin Lab 05b](https://github.com/MissouriMRDT/MotorController_Software/blob/master/instaspin_labs.pdf), with parameters tuned for the NeuMotor 1907/3Y and modified to enable SCI communication (UART Serial) as specified in the [MotorWare HAL Tutorial](https://github.com/MissouriMRDT/MotorController_Software/blob/master/motorware_hal_tutorial.pdf).

# Programming
To flash the object file Lab05b.out onto the [LaunchXL-F28027f](https://www.digikey.com/product-detail/en/texas-instruments/LAUNCHXL-F28027F/296-37127-ND/4502825?utm_adgroup=xGeneral&slid=&gclid=EAIaIQobChMI-p3O6-iZ5QIVyEXVCh0jPQ_9EAAYASAAEgJTffD_BwE), follow the instructions below:

1. Download an Install [Ti GUIComposer v2](http://dev.ti.com/gc)
2. Set the LaunchXL switches to the flash configuration:
![Flash Mode](https://user-images.githubusercontent.com/31864022/66720057-56a88f80-edbd-11e9-8cc2-a260bd5ee65a.png)

3. Add jumpers to Pins JP1, JP2, and JP3 to power the Piccolo.
4. Move [proj_lab05b.out](https://github.com/MissouriMRDT/MotorController_Software/releases/download/2018/proj_lab05b.out) to "C:\ti\guicomposer\webapps\InstaSPIN_F2802xF_UNIVERSAL" and rename the file to "appProgram.out"
5. Plug the LaunchXL into your computer via USB
6. Check Device Manager to ensure LaunchXL is connected and identified [Add Image]
7. Run "C:\ti\guicomposer\webapps\InstaSPIN_F2802xF_UNIVERSAL\InstaSPIN_UNIVERSAL.exe". 
8. Re-set the switches back to the run configuration:
![Run Mode](https://user-images.githubusercontent.com/31864022/66720055-40023880-edbd-11e9-84e0-d572bf5df954.png)