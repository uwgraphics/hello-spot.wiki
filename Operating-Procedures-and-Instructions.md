**Operating Procedures (OPs) must be performed every time the robot is used. Operating Instructions (OIs) describe individual actions that may be needed as part of an OP.**

# OI 1 - Spot Basic Information
Spot is a quadrupedal robot produced by Boston Dynamics. It comes with a large amount of out-of-box functionality, allowing us to focus less on basic operation and more on advanced applications and new sensors. The following section provides a basic overview of the robot and its characteristics. 

## OI 1.1 - Anatomy
### OI 1.2 - Basic Diagram and Terminology
### OI 1.3 - Pinch Points and Hazards
1. Pinch Point Diagram - Main Body
![image](https://github.com/uwgraphics/hello-spot/assets/124805046/d0e156c0-81a4-4a30-bd22-2f091934e649)

## OI 1.2 - Indicators
# OP 2 - Startup Procedures
Derived from Reference (a)

⚠ **CAUTION** ⚠ Do NOT operate Spot with less than two people present. This robot is not human-safe and can cause injury if improperly operated.

⚠ **CAUTION** ⚠ Only lift Spot with two people. The combined robot-arm assembly weighs nearly 90 pounds and is not ergonomic.

⚠ **CAUTION** ⚠ Only operate Spot in a controlled space to prevent bystander interaction.
## OP 2.1 - Before Startup
1.	Perform pre-startup inspection of the robot. This should include inspection of all robot body panels, inspection of cameras, and inspection of the battery and battery compartment. If arm is installed on Spot, check that all joints and the manipulator/gripper assembly show no signs of visible damage.
2.	If nothing appears abnormal, proceed to the remaining startup steps. If any abnormalities are found, correct them before proceeding. 
3.	Make an entry in the Spot Usage Log per OI 8.1. 
4.	Unplug the robot from Ethernet, power, and any other connections and properly reinstall port covers.
5.	Ensure all bystanders are aware the robot is being activated. If necessary, cordon off an area for the robot to operate in.

## OP 2.2 - Startup Instructions 
1. To power on the robot:
    1. If battery is not installed in the robot, install per OI 5.1.1.
    2. If battery is installed in the robot, ensure that the robot is disconnected from the power cable.
    3. Check battery charge by using the State of Charge button on the battery or battery level indication on the robot controller to ensure that the robot has enough charge for operation. If battery charge is below 40%, remove the battery per OI 5.1.2 and charge it before using the robot.

        ![image](https://github.com/uwgraphics/hello-spot/assets/124805046/f8cfd0c3-ea59-4510-9163-88adc6b77052)
![image](https://github.com/uwgraphics/hello-spot/assets/124805046/ad68ef4b-2be2-49ff-a44e-ab98343c1759)
    4. Press and hold the power button for two seconds. The fans should turn on and spin loudly for approximately two minutes while Spot's computers and WiFi network are booting. 

2. Once the lights on the front of the robot are flashing rainbow and fans ramp down, connect the controller as follows:
    1. Power on the controller and open the Spot app.
    2. Select the appropriate network to control the robot. See OI 6 for network configuration information.
    3. Select the Spot from the list of available WiFi networks. The Spot should appear as (INSERT NAME HERE).
    4. Enter the user name and password:
       1. Username: TBD
       2. Password: TBD
    5. Select "Observe" or "Power On" on the controller.
3. Enable motor power by pressing the motor lockout button on the rear of the robot. Ensure any bystanders are clear of the robot and operators are attentive. Spot could now move unexpectedly and is considered an active robot.
4. Once the motor lockout button is flashing red, turn motor power on using the tablet.
    1. Select the power icon, then slide the motor power toggle to 'on'. The button will flash faster, then turn solid red. This indicates that motors are fully powered on and the robot is ready for use. 
    
        ![image](https://github.com/uwgraphics/hello-spot/assets/124805046/e6a72621-fd70-48a2-a12e-41cc61e37319)

# OP 3 - Shutdown Procedure
Derived from Reference (a)

⚠ **CAUTION** ⚠ Do NOT operate Spot with less than two people present. This robot is not human-safe and can cause injury if improperly operated.

⚠ **CAUTION** ⚠ Only lift Spot with two people. The combined robot-arm assembly weighs nearly 90 pounds and is not ergonomic.
## OP 3.1 - Shutdown Instructions
1. Walk Spot to charging, storage, or transport location.  Always walk Spot instead of carrying it whenever possible. 
2. Place arm into the 'Stow' pose per Reference (b).
3. Using the controller, have Spot sit and power off motors.

    ![image](https://github.com/uwgraphics/hello-spot/assets/124805046/9c66ce7e-ad13-42bd-9d1b-d9cc56829f85)

4. Engage the motor lockout button. The button should turn from slowly flashing red to solid blue.
5. Power off the robot by pressing and holding the power button for two seconds.
6. Select controller's Disconnect option.
7. If robot is being stored:
    1. If robot will not be stored with battery installed, remove the battery per OI 5.1.2 and place battery into charger.
    2. If robot will be stored with battery installed, plug robot into power source.
8. If robot is being transported, proceed per relevant section of OI 4.

# OI 4 - Transport and Handling Procedures
## OI 4.1: Lifting Spot
Developed from Reference (f)

⚠ **CAUTION** ⚠ Only lift Spot with two people. The combined robot-arm assembly weighs nearly 90 pounds and is not ergonomic.

⚠ **CAUTION** ⚠ Only lift Spot with its legs if lifting with the integrated handles is not possible.

⚠ **CAUTION** ⚠ Spot's integrated handles are located near pinch points in the robot's hip joints. Proceed with caution when using handles to avoid injury.

1. If robot is being lifted with its integrated handles:
    1. Power off robot per OP 3.1.
    2. Ensure robot is in the 'Sit' position on a stable surface.
    3. As a pair, reach down and grab the fabric handles at the robot's hips. Handles should be grabbed with a closed fist to avoid pinch points at hips  as described in OI 1.3. 

    ![image](https://github.com/uwgraphics/hello-spot/assets/124805046/095d2b93-cabe-44d0-b53f-797449206547)

    4. As a pair, lift with knees and move Spot as needed. Be sure to communicate with lifting partner to avoid damage to robot. See below for an example of a good lift. 
    ![rtaImage](https://github.com/uwgraphics/hello-spot/assets/124805046/96ab3bd8-630f-472c-8589-0713f046810b)
    5. Carefully place the robot down on the new surface and release handles. 
2. If robot is being lifted by its legs:
    1. Ensure robot is on its back, with legs folded.
    2. Carefully fold out robot's legs to their full length. Avoid pinch points at knee and hip joints as described in OI 1.3. 
    3. Grip legs just below the foot with a closed fist.
    4. As a pair, lift with knees and move Spot as needed. Be sure to communicate with lifting partner to avoid damage to robot. See below for an example of a good lift.
    ![rtaImage](https://github.com/uwgraphics/hello-spot/assets/124805046/8b45a5ac-593b-4694-b0c0-9d3b8bff4d6a)
    3. Fold legs back into position once lift is complete. 
    4. If necessary, roll robot onto its belly using safe rolling per OI 4.2.1.
## OI 4.2 - Rolling Spot
Developed from Reference (f) and Reference (c)

⚠ **CAUTION** ⚠ Robot cannot be rolled if Spot Arm is installed. Rolling the robot with the Spot Arm installed will result in damage and potential loss of operator authorization.
### OI 4.2.1 Safe Rolling
### OI 4.2.2 Rolling using Robot Controller
## OI 4.3 Transporting Spot
### OI 4.3.1 Transporting Spot Within the Computer Sciences Building
### OI 4.3.2 Transporting Spot Over Longer Distances
# OI 5 - Maintenance Procedures
## OI 5.1 - Installing and Removing Battery
Derived from Reference (b)

### OI 5.1.1 - Installing Battery
1. Ensure robot is powered off, sitting, and safe. 
1. Check State of Charge button on the battery. If charge is below 40% (2 bars), charge battery before installing.

    ![image](https://github.com/uwgraphics/hello-spot/assets/124805046/f8cfd0c3-ea59-4510-9163-88adc6b77052)
![image](https://github.com/uwgraphics/hello-spot/assets/124805046/ad68ef4b-2be2-49ff-a44e-ab98343c1759)

2. If the arm is installed on the robot, remove it per OI 5.2.2.
3. Roll the robot onto its back using safe rolling per OI 4.2.1.
        
    ![image](https://github.com/uwgraphics/hello-spot/assets/124805046/cbfb3154-2e0c-4778-b3ba-52948a0fcab4)

4. Slide the end of the battery opposite the carrying handle into the rear of the battery compartment, and then latch the handle. Ensure the handle is properly latched.

    ![image](https://github.com/uwgraphics/hello-spot/assets/124805046/7b288747-1bc5-4aa4-a4df-a9354b50485d)

5. Roll the robot back over, again using safe rolling per OI 4.2.1.

### OI 5.1.2 - Removing Battery
1. Ensure robot is powered off, sitting, and safe. 
2. If the arm is installed on the robot, remove it per OI 5.2.2.
3. Roll the robot onto its back using safe rolling per OI 4.2.1.
        
    ![image](https://github.com/uwgraphics/hello-spot/assets/124805046/cbfb3154-2e0c-4778-b3ba-52948a0fcab4)

4. Unlatch the battery handle and pull the battery out of the robot.

    ![image](https://github.com/uwgraphics/hello-spot/assets/124805046/7b288747-1bc5-4aa4-a4df-a9354b50485d)

5. Roll the robot back over, again using safe rolling per OI 4.2.1.

### OI 5.1.3 - Hot Swapping Battery
## OI 5.2 - Installing and Removing Spot Arm
### OI 5.2.1 - Installing Spot Arm
### OI 5.2.2 - Removing Spot Arm
## OI 5.4 - Preventative Maintenance
# OI 6 - Network Configuration
Derived from Reference (e)
## OI 6.1 - Connecting Directly to Spot
### OI 6.1.1 - Direct WiFi - Access Point Mode
1. Power on Spot per OP 2.
2. Go to your computer’s WiFi settings, and select Spot’s WiFi access point from the list.
3. Log in to the WiFi network using the following credentials:
    1. Username: TBD
    2. Password: TBD
4. Use a Chromium web browser to navigate to Spot’s IP: https://192.168.80.3/
5. Select ‘Advanced’ then ‘Proceed’ on the Spot Admin Console page that appears.
6. Log in with the admin credentials:
    1. Username: TBD
    2. Password: TBD
### OI 6.1.2 - Direct Ethernet
This mode is faster than WiFi, and should be used for transferring large files. An Ethernet cable is kept in LOCATION TBD.
1. Power on Spot per OP 2.
2. Connect one end of an Ethernet cable to the robot’s rear Ethernet port, and the other end to your computer.
3. Manually set the IPV4 network adapter setting to share the same subnet as Spot. 
    1. Set the static IPv4 address to 10.0.0.X, where X can be any number between 1 and 254.
    2. Set the IPv4 subnet mask to 255.255.255.0 
4. Apply the settings.
    1. Ping the robot’s IP address (10.0.0.3) 
    2. If the ping fails, double check the Ethernet address information by connecting with WiFi and examining the Ethernet tab in ADMIN CONSOLE > Network Setup
5. Use a Chromium web browser to navigate to Spot’s IP: https://192.168.80.3/
6. Select ‘Advanced’ then ‘Proceed’ on the Spot Admin Console page that appears.
7. Log in with the admin credentials:
    1. Username: TBD
    2. Password: TBD
## OI 6.2 - Network Configuration

### OI 6.2.1 - Connect Spot to a wired network
1. Access the Spot Admin Console through the WiFi address per instructions above.
2. Go to Network Setup > Ethernet
3. Toggle on ‘Enable DHCP’ or enter a static address.
    1. Ensure that a DHCP reservation using Spot’s MAC address has been set up with DoIT.
4. Set the DNS Nameserver to 8.8.8.8 (Google DNS)
5. Enable ‘Is Current Default Route’.
6. Select APPLY and confirm. A green confirmation box at the top of the page will appear, indicating that settings have applied.

### OI 6.2.2 - Connect Spot to a shared WiFi network (Client Mode)
Note: Spot has 4 internal IP networks. To avoid routing conflicts, the robot should not join an Ethernet or WiFi network in the following subnets:
* 192.168.0.0/24
* 192.168.50.0/24
* 192.168.80.0/24
* 192.168.1.0/24
1. If using a computer:
    1. Access the Spot Admin Console through the Ethernet address per OI 6.1.2.
    2. Go to Network Setup > WiFi
    3. Change the WiFi Network Type from Access Point to Client Mode (Note: Spot's WiFi access point will no longer be available).
    4. Enter network name and password for the desired network.
    3. Toggle on ‘Enable DHCP’ or enter a static address.
    4. Ensure that a DHCP reservation using Spot’s MAC address has been set up with DoIT.
    5. Set the DNS Nameserver to 8.8.8.8 (Google DNS)
    6. Enable ‘Is Current Default Route’.
    7. Select APPLY and confirm. A green confirmation box at the top of the page will appear, indicating that settings have applied.
    8. Refresh the browser page and scroll down. Note the IPv4 address, Route Prefix, and Gateway.
    9. The IP address can now be used to connect wirelessly over the shared network.
2. If using a tablet:
    1. Select ADD NEW ROBOT.
    2. Select the same WiFi network as Spot.
    3. Select + ADD ROBOT to add a robot by IP address.
    4. Enter the robot's IP address assigned by the shared network if using DHCP or the static address of Spot if not.
### OI 6.2.3 - Switch from Client Mode to AP Mode
1. If using the Admin Console:
    1. Access the Admin Console through the Ethernet address per OI 6.1.2.
    2. Go to Network Setup > WiFi
    3. Change the WiFi Network Type from Client Mode to Access Point Mode.
    4. Select Apply, then Confirm.

2. If using the Motor Lockout Button (i.e. if you are in-person with the robot and Client and Ethernet settings have been misconfigured):
    1. Position Spot to be sitting down with motors powered off.
    2. Cycle the robot's Motor Lockout button three times for a total of six button presses:
        1. The red light on the Motor Power button must fully turn on/off between each press.
        2. Be sure to press the Motor Lockout button as shown below and not the Power Button.
        ![image](https://github.com/uwgraphics/hello-spot/assets/124805046/af714a3a-02c5-4abd-9b56-deff99e6a7f3)
# OI 7 - Spot Arm Procedures

# OI 8 - Administrative Items
## OI 8.1 - Filling out Spot Usage Log 


# References:
Reference (a): [Spot St6.1.2artup/Shutdown Procedures](https://support.bostondynamics.com/s/article/Startup-Procedure)

Reference (b): [Introduction to the Spot Battery and Charger](https://support.bostondynamics.com/s/article/Introduction-to-the-Spot-battery-and-charger)

Reference (c): [Safe Rolling](https://support.bostondynamics.com/s/article/Safely-Handling-Spot#SafeRolling)

Reference (d): [Spot Arm Information for Use](https://d3cjkvgbik1jtv.cloudfront.net/Spot+IFU/spot_arm_information_for_use_EN_v1.0.pdf)

Reference (e): [Spot Network Setup](https://support.bostondynamics.com/s/article/Spot-network-setup)

Reference (f): [Preparing for Spot and Safe Handling:](https://support.bostondynamics.com/s/article/Safely-Handling-Spot#SafeUnboxing)