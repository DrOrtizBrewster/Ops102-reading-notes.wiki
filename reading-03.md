# My Reading Notes for Day 3

## Why It Matters
This topic matters as it relates to what I am studying in this module because understanding things like the boot sequence or the BIOS setup will allow for adequately diagnosing the first layer of defense. Some security issues can stem from problems in the hardware or operating system.

## Questions

### What is the BIOS?
* The BIOS is the first start-up program executed by the CPU when the computer system is switched on.
* BIOS - Basic Input Output System
* A system utility program loads the operating system when the computer is switched on.

### Use analogies from your previous background to explain what happens during the booting process?
The teacher begins their day by looking at school system messages, some from the main admin office. Like a CPU looking for instructions in RAM from BIOS. The teacher then prepares the classroom to ensure everything needed is there, like, chairs, whiteboards, and computers. The teacher ensures everything is in working order. Similar to the BIOS doing basic checks. The teacher then prepares the sequence of class preparation by retrieving lesson plans from the lesson plan book or digital downloads. Similar to the BIOS, looking for the operating system. Once a teacher is prepared, the teacher transfers the control to the students to begin their work.

## The Startup Sequence
* CPU starts and fetches instructions into RAM from BIOS, which is stored in ROM
* BIOS starts the monitor and keyboard, and does basic checks to make sure the computer is working properly. 
* BIOS starts boot sequence - looks for the operating system
* BIOS fetches OS from the hard drive and loads it into the RAM
* BIOS transfers control to the OS
[Source](https://www.futurelearn.com/info/courses/computer-systems/0/steps/53497)

### What is the “Power On Self Test”?
* Short for power on self-test, the POST is a test the computer must complete to verify all hardware is working properly before starting the remainder of the boot process. 
* The POST process checks computer hardware, like [RAM]
* If all hardware passes the POST, the computer continues the bootup process and may generate a single beep sound. If POST is unsuccessful, it generates a beep code to indicate the error encountered, and the computer will not boot up. 
* All POST errors relate to [hardware] issues with one of the components in the computer. 
* After successfully completing the POST, the BIOS then attempts to load the operating system (OS) into the main system memory RAM.
* The OS is located either on the internal hard disk attached to the computer system OR on the bootable OS disk in the CD ROM drive. 
* The BIOS will pass the control to the operating system once the OS is fully loaded into the memory.

### What is CMOS?
CMOS - Complementary metal-oxide-semiconductor
* Used to store the critical data used by the operating system during the booting process and holds the BIOS configuration for: Type of disk drives installed; System clock date and time; and Boot sequence.
* BIOS and CMOS work together during the booting process.
* CMOS is sometimes referred to as a Real-Time Clock (RTC).
* The CMOS is a Non-Volatile RAM (NVRAM) or CMOS RAM because it is powered by the CMOS battery when the system is switched off.

### What is the CMOS battery?
* CMOS battery's average life is five years.
* Located on the motherboard and typically next to the ROMBIOS Chip.
* A battery-powered semiconductor chip (memory).
* CMOS battery failure could result in the wrong date and time each time the system is powered off.
* It will show a Checksum Error if the battery is replaced or BIOS reset.
[Source](https://www.learncomputerscienceonline.com/bios/)

## Things I want to know more about
* The CPU's first job is to locate and initiate the process of loading the operating system every time the computer system is switched on. This is done with the help of a system utility program called BIOS. The BIOS also performs some initial diagnostic tests (POST) and initilizes the hardware during the booting process.
* The process of loading the computer operating system into the main memory RAM is referred to as the booting process.
* It is activated when the computer is powered on. A system utility software that is placed in a ROM chip (Read only) on the computer system motherboard as a firmware.
* Firmware is software that is embedded into a ROM chip. This protects the BIOS software from any virus attack or getting corrupted due to any changes.

* Its main job is to locate and load the operating system into the main system memory RAM.
* Both BIOS and CMOS work together to load the operating system. The CMOS is a small battery-powered RAM that retains the user settings and other data required during the booting process.
* During the booting process, BIOS needs information such as date, time and other information about user system settings preferences. This information is provided by CMOS.

Functions of ROMBIOS - BIOS is embedded on a ROM Chip, so commonly referred to as ROMBIOS.
* Starts when the user switches on the computer system.
* Check the power supply 
* Check essential internal components such as RAM and external peripheral devices are connected and working.
* Initiate the computer system booting sequence.
* Provide and load the initial basic set of device drivers.
* Locate the operating system and load it into the RAM.
* Hand over the system control to the operating system once the OS is fully loaded and operational.
[Source](https://www.learncomputerscienceonline.com/bios/)

BIOS and CMOS Setup Configuration
* Switch on the computer, and a message is displayed on your monitor to press a specified key to enter the BIOS menu.
* Example, <i> Press F1 to enter CMOS setup.</i>
* By accessing this CMOS utility program, the user can edit and modify the BIOS configuration settings.
* Things you can do here: configure hardware components, adjust CPU clocking speed, settings for system clock, and enabling or disabling the system components.

CMOS Setup
* Gives options for selecting which devices are potential boot devices and in which order booting from them will be attempted.

The Startup Sequence Components
* CPU - large chip
* RAM - Temporarily stores data while the computer is running - Volatile - Fast
* ROM - Read-only memory - Only contains data installed by the manufacturer. Stores BIOS - non-volatile - fast
* Hard drive/disk - primary storage device - non-volatile - slow - stores operating system
* BIOS - stored in the ROM - contains all basic code to control computer hardware like keyboard, mouse, and monitor.

ROM - Read-only memory
Non-volatile memory - hard-coded into the motherboard and cannot be altered or deleted - doesn't need power to run unlike RAM
Newer devices use flash memory instead.

HDD is like RAM but slower
SST better than HDD less likely to break

Malware - software specifically designed to disrupt, damage, or gain unauthorized access to a computer system.

What is a boot sector? A boot sector exists on an internal hard drive where an operating system like Windows is installed, as well as storage devices
