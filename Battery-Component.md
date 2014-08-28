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