# The ADCManager

The ADCManager is used for starting the PRU firmware and receiving its read values from the ADC. After receiving the values, it propagates them to the BeagleQueue.

## Events

### Used events

The following [BeagleQueue](https://github.com/BeagleBoom/BeagleQueue) events are used in this part of the project

| Event      | Direction | Parameters                                                   | Purpose                                                      |
| ---------- | --------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| ADC_VALUES | Outgoing  | List of GPIO indexes and values.<br />e.g. for ADC2 (tone 12) and GPIO6 (`false`):<br />`2,12,6,0` | Sending the ADC- and GPIO-values to the BeagleQueue. [BeagleAudio](https://github.com/BeagleBoom/BeagleAudio) application can receive the values and manipulate a given Sample. |
| ADC_START  | Incoming  | None                                                         | Start the receiving / reading of ADC values from the PRU.    |
| ADC_STOP   | Incoming  | None                                                         | Stop the receiving / reading of ADC values from the PRU.     |


