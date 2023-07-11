## Target Host
The IP or domain of the machine running vMix

## Target Port
This is the vMix TCP port, NOT the Web Interface port.

vMix listens to TCP connections on port 8099, and so in most cases this should be left as 8099. If you're connecting to a remote vMix machine and using Port Address Translation then ensure whatever port you're connected to is routed to port 8099 on the vMix machine.

## Log Connection Errors
By default if the module is unable to connect to the target Host:Port it will retry until it can establish a connection. Disabling this config option will prevent those repeated connection errors from appearing in the log.

## API Polling Interval
This is how fast Companion will request API data from vMix. The faster this happens the more responsive feedbacks and variables will be to update.

Larger vMix productions with a large number of inputs can result in a lot of data, all of which has to be processed and update feedbacks/variables so on embedded devices such as Raspberry Pi's, or older machines running Companion, it is recommend to use a slower polling interval.

## Linear Vol Scale
When disabled feedbacks will use the volume value provided by vMix's API directly, so for example if a bus was set to -23dB this will show as around 5 as much like the vMix UI it will show 5% volume.

If this is enabled it will instead return the linear value which will be equivalent to the position of the slider on the volume bar. Using the example a bus set to -23 dB, with this config option enabled it will use 48 as the value for that bus as the slider is 48% of the way along that bus.

## Shift Separator
This config option is used in [Button Shifting](Button-Shifting). This allows each button to have multiple specified action/feedback values that differ depending on the current shift state.

A full example is shown on the Button Shifting page.

## Prv/Prgm Blink
When enabled if you have Preview or Program feedback that is active, but on a different shift layer on a button to what is currently showing, it will cause the feedback to blink. When the shift state is changed so that the active feedback is on the current shift layer it will stop blinking.

When disabled you will not see Preview or Program feedback at all unless it's on the current shift layer.

## Layer Routing Blink
This config option acts the same as the previous Prv/Prgm Blink option, except for feedback indicating currently selected Input / Layer / Input routed to Layer.

## Input Variables by Name
When enabled all Input variables will have auto-complete suggestions, and be in the Variables list, as using Input Names. These variables will still be usable even if hidden from auto-complete and the variable list.

## Input Variables by Number
When enabled all Input variables will have auto-complete suggestions, and be in the Variables list, as using Input Number. These variables will still be usable even if hidden from auto-complete and the variable list.

## Input Variables by GUID
When enabled all Input variables will have auto-complete suggestions, and be in the Variables list, as using Input GUID. These variables will still be usable even if hidden from auto-complete and the variable list.

## Limit Input Variable Types
When enabled this will limit the number of variables being processed by not only hiding the previously disabled input types from auto-complete and the Variables list, but also disable them from being used altogether.

Enabling this can improve performance, but will reduce what instance variables are available so ensure you only disable the variable types you do not wish to use.
