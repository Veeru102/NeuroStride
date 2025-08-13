# NeuroStride
**A smart knee brace designed to reduce fall risk in individuals with Multiple Sclerosis (MS).**

Developed in collaboration with Preetam Jukalkar and Aryan Sahu.


## Description
NeuroStride is a wearable rehabilitation device that combines a Raspberry Pi, TENS technology, and custom gait detection algorithms to deliver targeted peroneal nerve stimulation.  
The system detects walking patterns in real time, triggers stimulation only when needed, and adapts over time using stride data stored in Firebase Realtime Database.  



## Running this Repository

sensor_alignment.py: works as a logger to save alignment movement data for later use (saves to sensor_alignment.csv)

sensor_data.py: works as a logger for general purposes (saves to sense_log.csv)

average_detection.py: uses data produced by sensor_alignment.py to find the average values used in stride detection (saves to average_value.txt)

stride_detection.py: decides when to fire device through average value method and vector method

order of execution: sensor_alignment.py, average_detection.py, stride_detection.py



