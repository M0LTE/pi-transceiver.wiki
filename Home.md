Welcome to the pi-transceiver wiki!

# Goals
* To build an accessibly priced, integrated, portable 2m SSB transceiver, with controls on the front and connectors on the back.
* To release a reproducible reference design that anyone can build to use for themselves
* Not to try to solve everything up front, but instead build a minimally viable product and add features through iteration
* To work in the open with collaborators

# Bill of Materials
* Raspberry Pi 4
* Official 7" touchscreen
* LimeSDR Mini
* 13.8V DC input
* No keyboard / mouse input, everything through the touchscreen
* G4DDK band-pass filter on TX
* Gain block
* RA35H1516M 40W PA
* USB for audio input / output

# Software
* Transceiver as GNU Radio flow graph
* Custom rig controller service
** C# .NET 6 worker service
* Custom UI running on the 7" touchscreen
** HTML5 + WebSockets -> rig controller service (SignalR)
** Boot straight into Chromium in kiosk (full screen) mode

# V.next:
* Full duplex cross band VHF/UHF operation for LEO satellites
** Doppler correction
** Pass prediction, rotator control
* Integrated WSJT-X modes
* Integrated logger / integration
* GPS
* Hardware tuning knob
* Integrated LiFePO4 battery
* Tolerate 18V DC input - drill batteries
* Tolerate abrupt power off
* Waterfall
* USB host / TS-2000 emulation / expose USB audio
* Back end for hamlib / rigctld
* FM
* FreeDV