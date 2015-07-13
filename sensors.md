# Sensors

In the summer of 2015, the sun shone and the race box got really hot. The Fit PC on which Startline runs is hidden out of the way, in a space with no ventilation. Perhaps unsurprisingly, stuff stopped working. The remediation was to fit a vent so that the hot air from the Fit PC can escape into the race box. We are hoping that this will be enough to keep the system stable.

To monitor the Fit PC temperature, we installed two packages

    lm-sensors
    sensord

After installing lm-sensors, we ran sensors-detect and chose all the default options. This allows us to run

    sensors

from the command line.

The sensord package writes the output of sensors to /var/log/syslog periodically. This allows us to view historical temperatures and see what happens when the race box gets hot.