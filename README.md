# HomeAssistant-240VAC-Current-Monitoring
Home Assistant yaml code with KiCad files (Schematic and PCB)

LEGAL DISCLAIMER!!!!
DANGEROUS HIGH VOLTAGES ARE CONNECTED TO THIS CIRCUIT. DO NOT REPLICATE IF YOU DO NOT KNOW HOW TO HANDLE LETHAL AC VOLTAGES.

This KiCad project shows the circuit diagram for 220-240VAC current monitoring (typically in the range of 0-5A) for loads such as computers, fridges and freezers.

In South Africa we "use to" have Utility power supply problems where power would be cut daily ranging from 2hours to 8hours per day depending on the Stage of Load Shedding.
This forced people to adopt renewable power (solar panels, Inverters and Li-Ion batteries)

I Built this project to monitor a load such as a fridge, that allowed me to remotely (from Home Assistant) switch the load On/Off depending on the available battery power during the night. (Load balancing and monitoring)

I have spent years trying various ways of measuring Line Currents via a Current Transformer to be used with Arduino's or ESP's. Some worked but it had lots of components. Some just failed outright (lessons learnt)

This project is built to fit inside a plastic container with a power plug (something like this ... https://www.gelmar.co.za/switched-socket-2-x-3pin-extension-box-pvc-4x4.html)
This allowed me to have the PCB in the container and the whole thing was portable. Just plug the lead into the wall socket, and the load was plugged into the socket in the box. 
I have quite a few WiFi Access Points throughout my house to connecting to the WiFi anywhere inside the house is not a problem.

The Current CT op-amp circuit needs to be calibrated. I have an inline power meter with my test socket, and can read the AC Current (Amp) and the Load (Watt) that the device under test is consuming.
I normally try to adjust the Op-amp output to read 100mV for each 1Amp of current consumed by the load. The reason for this is to have a safety margin, in case somebody plugs in a HEAVY load, and the consumed current reaches 10A or more. This will generate a signal of only 1V feeding into the ESP, which is still safe for the ESP.

The ESP8266 D1 mini yaml code also needs to be calibrated, as it seem to have it's own internal voltage divider circuit somewhere inside. I you apply a input voltage signal of around 3.3V, the reading of the mV signal on Home Assistant would only read 1V. The calibration procedure is commented in the yaml file.
