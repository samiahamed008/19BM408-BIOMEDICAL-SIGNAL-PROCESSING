# ECG Signal Analysis and QRS Detection using MATLAB
# AIM:

To analyze an ECG signal and detect QRS complexes using MATLAB.

# THEORY:

Electrocardiography (ECG) is a diagnostic technique used to measure the electrical activity of the heart. The ECG signal is generated due to the depolarization and repolarization of cardiac muscle cells during each heartbeat.
A typical ECG waveform consists of several components:

•	P wave – atrial depolarization

•	QRS complex – ventricular depolarization

•	T wave – ventricular repolarization

Among these components, the QRS complex has the highest amplitude and is the most significant feature used for detecting heart rate and cardiac abnormalities.
ECG signals are often affected by noise such as:

•	baseline wander

•	muscle noise

•	power-line interference (50 Hz)

Signal processing techniques are used to filter noise and extract useful features from ECG signals. One important technique is QRS detection, which identifies the location of ventricular depolarization peaks.
MATLAB provides functions such as findpeaks() that help detect QRS complexes automatically. Detecting QRS peaks allows biomedical engineers and doctors to calculate heart rate and identify arrhythmias.

# ALGORITHM :
1.	Load ECG signal data.
2.	Define the sampling frequency.
3.	Plot the ECG signal waveform.
4.	Apply a threshold-based method to detect QRS peaks.
5.	Mark the detected peaks on the ECG signal.
6.	Display the result.

# MATLAB CODE :

<img width="720" height="1280" alt="WhatsApp Image 2026-12-18 at 8 31 27 PM" src="https://github.com/user-attachments/assets/07839ba5-6e87-4f75-827a-e3e337131b4a" />


<img width="720" height="1280" alt="WhatsApp Image 2026-12-18 at 8 31 27 PM (1)" src="https://github.com/user-attachments/assets/768f9118-eb43-4287-8930-d4a6d587980a" />


# OUTPUT GRAPH :

<img width="720" height="1280" alt="WhatsApp Image 2026-12-18 at 8 31 26 PM (1)" src="https://github.com/user-attachments/assets/c6a9c924-b0d3-4c18-8b3f-5fb43555f8a0" />


# RESULT :
The ECG signal was analyzed and QRS complexes were successfully detected using MATLAB.

