# Specifications

## Product Requirements

The product requirements are defined above (and in the Wiki:[product requirements](https://wiki.erninet.ch/display/SWi/LiPo+Battery+and+Battery+Voltage+Surveillance))

## Technical Requirements
1. avoid to draw any current out of the battery unless the charging level is over the minimal threshold
2. get warned or take appropriate measures if certain thresholds are underrun by the battery voltage
3. Threshold Levels and their appropriate measures:
   * BATT_WARN_THRSHD, 6.5V, power alert on display
   * BATT_STOP_THRSHD, 6.3V, inhibit motor operation and switch display backlight off
   * BATT_SHUT_THRSHD, 6.1V, controller power down
4. Notifications shall be sent out on each threshold the battery voltage is falling below
5. the battery status shall be readable:
  * the current voltage
  * if the voltage is below the warning or the stop threshold level
  * optional: battery mileage
  * optional: battery charge cycles

## Design Specification
1. Events
  * Power up event (on startup, 0.5s delay after application started running); no battery voltage supervision shall be performed, unless this event has triggered
  * Periodically poll the voltage level, polling interval: 1 s
  * Change of the individual voltage sense factor in the inventory management data
  * optional: Power down interrupt
2. Processing
  * compare read voltage levels against the threshold values on each poll, consider a hysteresis of 0.2 V to recover from a certain state
  * perform the signal conversion
    * take into account the individual voltage sense factor stored in the inventory management
    * avoid reading from the inventory management data (EEPROM) on every signal conversion, read it from a cached value, rationale: reading from EEPROM has a high timing cost, since the EEPROM storage is a slow memory device
Page 52 of 59
    * store the last read value in order to detect changes, and optionally: to report trends
    * optional: recognize and count any battery charge process finished (after power up), based on inventory management data
3. Actions
 * Notification when the battery voltage value falls below any of the three threshold values
 * read the current individual voltage sense factor from the inventory management data on
   * power up (on startup)
    * on change notification
   * optional: store the last battery voltage value in the inventory management data on power down
   * optional: read the last battery voltage value from the inventory management data on power up
4. Status Information
 * the current battery voltage level shall be readable
 * the voltage level is good (above the BATT_WARN_THRSHD + hysteresis)
 * the voltage level reached warning state (below BATT_WARN_THRSHD)
 * the voltage level reached stop state (below BATT_STOP_THRSHD)
 * the voltage level reached shutdown state (below BATT_SHUT_THRSHD)
 * optional: present the charging cycles and the mileage of the battery

# Architecture

## Overview

The following class diagram shows the current Lintilla.Embedded application (git Tag: 2014-04-30_preHackSession-2014-04-30) together with the new to be designed Battery SW component.

![](https://raw.githubusercontent.com/wiki/ERNICommunity/lintilla-embedded/pictures/lintilla_battery_integration_classdiagram.png)

Mainly the application (Sketch) will call the API functions of the Battery component, either to send events or to get status information.

The Battery component on the other side sends out some notification callbacks through the adapter. The specific adapter method implementations by LintillaBatteryAdapter will then call the IVM or some global functions currently still implemented by the sketch.

The final solution will be achieved as soon as all these functions have been moved to dedicated components later on.

# Component Design

The proposed internal structure is shown by the following class diagram:
![](https://raw.githubusercontent.com/wiki/ERNICommunity/lintilla-embedded/pictures/battery_component_classdiagram.png)

Implement the classes based on this draft and based on the specifications above.

The following class descriptions list the responsibilities and collaborations of the classes to be implemented.

## Battery
* is the API class for the component
* creates an object of the type BatteryImpl
* allows to attach an application specific adapter object implementing the BatteryAdapter interface
* defines the event methods
  * startup
  * voltage sense factor changed
* defines the status request methods
  * get battery voltage
  * is below threshold xy
  * is battery ok
* all the methods are directly 'wired' with the corresponding methods of the BatteryImpl class

## BatteryImpl
* knows the object of an application specific BatteryAdapter implementation, if attached
* creates the poll timer, recurring, interval 1s
* creates the startup timer, non-recurring, 500ms
* defines BattPollTimerAdapter and BattStartupTimerAdapter classes inline
* injects an anonymous instance of BattPollTimerAdapter into poll timer
* injects an anonymous instance of BattStartupTimerAdapter into startup timer
* knows all threshold values, they will be initialized with default constants
* stores the voltage sense factor (cached from inventory management data)
* implements the event and status request methods, same signatures as defined in Battery API class
* performs battery status evaluation
  * on every poll timer event
  * do the signal conversion
  * according to the thresholds
* the polling timer is started as soon as the startup timer has expired
* the startup timer will be started on the startup event

## BatteryAdapter

* is a callback interface, all methods are pure virtual
* provides battery status notifications, according the thresholds
  * battery good
  * battery voltage below xy threshold
* provides voltage sense factor inventory management read request

The following more detailed class diagram gives you some hints for a possible implementation:
![](https://raw.githubusercontent.com/wiki/ERNICommunity/lintilla-embedded/pictures/battery_component_detailed_classdiagram.png)
