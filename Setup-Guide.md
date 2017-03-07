# Tools Required

* Power cable (*needs to be more descriptive*)
* AVRISP mkII compatible device for flashing the bootloader. For example: https://www.amazon.com/Compatible-AVRISP-System-Programmer-interface/dp/B00C7VV6E4
* Micro-USB cable

# Steps

## 1. Powering the Wagman

First, connect the power cable to the Wagman as seen in the following diagram.

![Power Diagram](https://github.com/waggle-sensor/wagman/blob/master/v3/qa_testing/design_dev_tests/Wagman_Initialization/resources/power_connect.jpg)

## 2. Flashing the Bootloader

Next, connect the AVRISP device to the Wagman as seen in the following diagram.

![AVRISP Diagram](https://github.com/waggle-sensor/wagman/blob/master/v3/qa_testing/design_dev_tests/Wagman_Initialization/resources/avrisp_connect.jpg)

Now, go to the `v3/bootloader/src/caterina` directory in the wagman repo and run `installbl`.

If this process was successful, you should see the following output. You can
disconnect the AVRISP at this point.

## 3. Flashing the firmware

Finally, connect the micro-USB to the Wagman as seen in the following diagram.

(*Insert USB Diagram*)

Now, go to the `v3/Wagman` directory in the wagman repo and run `program-wagman.sh name-of-port` where `name-of-port` is name of the device serial port. (*This needs to be improved or setup to be auto-detected.*)

If this process was successful, you should see the following output. You can
disconnect the micro USB cable at this point.

At this point, you've successfully setup a Wagman device which can be used in a
node!