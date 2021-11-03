## **External Plans**
### *External Viewing Plans*
#### Goals:
Implement easily accessible methods for people to view gathered data.

#### Options:
- Introduce dedicate phone application for specifically streaming chamber data
- Could potentially add configuration options on the phone app

<br>

### *Server Plans*
#### Goals:
Implement a server system for specific chamber communication and automated updating of chambers.

#### Options:
- Implement functionality for a pseudo database on the server, where individual chambers can log data related to general functionality. Have functionality to allow chambers to view nearby chamber log data to inform decision making
- Connect server functionality to app


## **Planned Chamber Modifications**

### *Plastic Chamber Modifications*
#### Goals:
Maximise chamber flotation and minimise likelihood of tipping.

#### Options:
- Increase pool noodle size
    - Should assist in lifting the chamber with the extra buoyancy. Extra buoyancy may assist with preventing strong winds from tipping the device

<br>

### *Solar Modifications*
#### Goals:
Maximise charging capabilities of solar power system whilst maintaining reasonable size factor to prevent "sail" effects.

#### Options:
- 2x 10W panels:
  - Utilise current mounting, attach to box and tub top
  - Side mounting for lower profile
  - Panel on top (internal logger mounting only)
- 4x 10W panel:
  - Panel for each side, attached similar to above
  - Could assist making a function wind shield for all sides
- ~~Flexible Panel~~
  - ~~Wrap panel around outside of tub, increase chance of receiving sun and decrease profile~~
  - *Not a feasible option, output of the flexible panel is too low.*

<br>

### *Sensor Modifications*:
#### Goals:
Isolate sensor unit from logger to decrease points of failure by removing water and condensation ingress and to increase ease of repair or modification.

#### Options:
- Custom 3D printed sensor box for the SCD30 and Methane
- 3 separate sealed "viewing" windows for the methane sensor, SCD30 temp/humid, and C02 apeture
- Grommet or epoxy / silicon based seals

<br>

### *Logging Box Modifications*:
#### Goals:
Improve overall device functionality, maximise internal housing space, provide features for ease of use and testing and remove points of failure inside and outside logger housing.

#### Options:
- Custom 3D printed box, minimise surface area for wind and only expose solar panels and antenna
- Multi single cell battery array using 18650s
- Thermister and better fuel-gauge
- Add external ports hidden and sealed single screw lid
  - Power switch
  - USB-C port (include splitter for MPPT and MKRNB1500)
  - SD slot
- Better fuel gauge for 10Ah - 20Ah battery
- External pump and valve for venting
- Higher quality valves and grommets

<br>

### *PCB Modifications*:
#### Goals:
Reduce PCB size while maximising functionality. Add systems for future proofing, plug and play adaptability and ease of repair / debugging.

#### Options:
- Introduce hysteresis chip to prevent excessive battery draining that prevents chambers from waking up if solar charging is weak
- Add watchdog chip that supervises arudino operation via pin levels, watchdog can then set GPIO on Arduino for boot-loader to check on wake up
- Create dedicated PCB using headers
- Reduce PCB to fit within half of the logger box
- Replace timer circuit with dedicated multi functional RTC
- Backup battery for RTC
- Replace SD logger with SD slot
- Combine RTC, motor driver, fuel gauge and solar joiner circuit into small dedicated circuit separate from GPS, Arduino, and SD slot

<br>


### *Planned Code Modifications*:
#### Goals:
Add code future proofing for ease of modification. Convert all modules into libraries to allow for plug and play adaptability.

#### Options:
- Use our own server
- Download updates from the previously mentioned server
- Add improved logging to push data, logging and errors to the server
- Create pseudo kernel panic system with backup goto functionality to avoid device freezing or stalling
- Utilise Arduino file system and SD card to implement windows like save states. If an update fails for whatever reason, the device is capable of resetting to a known functional iteration 
- HTTP to include logging
- Add data point for RTC backup battery voltage
- Use of 3G/4G for downloading and installation of new firmware
- Turn everything into a library / module
- Use an array of modules and poll each individually, could be considered for future module use
- FreeRTOS.
