# Gain Calibration
**Densil Cabrera and Daniel Jimenez, May 2014 (for AARAE release 2)**  

## What is calibration
In acoustic measurements using a microphone it is common to use a microphone calibrator, which fits onto a measurement microphone to produce a known sound pressure level. Often calibrators produce a sound pressure level of about 94dB (or 1 Pa), or 114 dB (10Pa). Usually a calibrator will produce a tone, most commonly at 1kHz (sometimes at 250Hz). This calibration tone can be recorded or measured by the measurement system (e.g. AARAE), so that the measurement system can correctly interpret subsequent recordings or measurements that were made with the same equipment setup (including the input and analysis gain structure). Hence, the recording of a calibration tone of a known sound pressure level allows us to measure sound pressure level of anything else so long as the measurement system does not change. (In some circumstances, known changes can be made to the measurement system subsequent to calibration, such as a gain increase of 10dB, and knowledge of the change still permits interpretation of sound pressure level.)  

## Overview of calibration in AARAE
**System gain calibration (at the recording stage)**  
- In this approach, a calibration tone is used to determine a calibration offset that characterises the gain of the recording/measurement system. Use this approach if you wish to make new recordings using a measurement microphone (with calibrator)  

**Calibration of audio that has been loaded into AARAE**  
- In this approach, prerecorded audio can be calibrated using a pre-­‐recorded calibration tone. However, there are variants of this approach that do not necessarily need a calibration tone (depending on the aim of the calibration procedure). Use this approach if you are analysing pre-­‐recorded audio (or using other software to make recordings, with subsequent analysis in AARAE). This method may also be the more useful when a large number of channels need to be calibrated  

AARAE audio objects have a field called ".cal" which contains gain values in decibels (one for each audio channel). The ".cal" value defines the relationship between the audio wave’s amplitude "a" and its level in decibels "L". The process of calibrating in AARAE involves setting the value of the ".cal" field for each channel. If ".cal" is set appropriately for a sound recording, the value of "L" in the following equation can be sound pressure level.  

