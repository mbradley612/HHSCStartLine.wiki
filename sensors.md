In the summer of 2015, the sun shone and the race box got really hot. The Fit PC on which Startline runs is hidden out of the way, in a space with no ventilation. Perhaps unsurprisingly, stuff stopped working. The remediation was to fit a vent so that the hot air from the Fit PC can escape into the race box. We are hoping that this will be enough to keep the system stable.

To monitor the Fit PC temperature, we installed two packages

    lm-sensors
    sensord

After installing lm-sensors, we ran sensors-detect and chose all the default options. sensors-detect reported the following:

    Driver `f71882fg':
    * ISA bus, address 0x295
    Chip `Fintek F71808E Super IO Sensors' (confidence: 9)

    Driver `coretemp':
    * Chip `Intel digital thermal sensor' (confidence: 9)

    To load everything that is needed, add this to /etc/modules:
    #----cut here----
    # Chip drivers
    coretemp
    f71882fg
    #----cut here----
    If you have some drivers built into your kernel, the list above will
    contain too many modules. Skip the appropriate ones!



This allows us to run

    sensors

from the command line.

The sensord package writes the output of sensors to /var/log/syslog periodically. This allows us to view historical temperatures and see what happens when the race box gets hot.