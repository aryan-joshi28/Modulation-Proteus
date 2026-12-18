# Modulation-Proteus
Simulations of Amplitude, Frequency and Phase Modulation techniques using analog components and displaying the waveforms on a digital oscilloscope on Proteus
# Amplitude Modulation

Amplitude Modulation is the process of encoding information of the low frequency message signal onto a high frequency carrier signal by changing the amplitude of the carrier signal according to the amplitude of the message signal, while keeping the frequency and phase constant. 

This project uses a 2N2222 NPN transistor and amplifies the difference between the message signal (applied at the emitter) and carrier signal (applied at the base). Due to the constantly changing the value of the sinusoidal message signal, the difference between the carrier and message signal changes, and so does the gain of the transistor. The amplitude of the modulated waveform hence increases at the positive peak of the message signal and decreases at the negative peak of the message signal.

# Freqeuncy Modulation

Frequency Modulation is the process of encoding information of the low frequency message signal onto a high frequency carrier signal by changing the frequency of the carrier signal according to the amplitude of the message signal, while keeping the amplitude and phase constant. 

This project uses a ICL8038, which is voltage controlled oscillator. The message signal is applied at pins 7 and 8 of the ICL 8038 while the carrier signal is generated using the timing capacitor and resistors ( nearly 3.3kHz). At the positive peak of the message signal, the charging rate of the internal capacitor increases and it compresses the the carrier wave, i.e. the frequency increases at the positive peak. At the negative peak of the message signal, the charging rate of the internal capacitor decreases and thus the frequency of the carrier signal decreases.

# Phase Modulation

Phase Modulation is the process of encoding information of the low frequency message signal onto a high frequency carrier signal by changing the phase of the carrier signal according to the amplitude of the message signal, while keeping the amplitude and frequency constant. 

This project uses TL081 Operational Amplifier. The message signal is pulsating wave between 0V and 5V, essentially a demonstration of Binary Phase Shift Keying, which is commonly used when there is need of phase modulation. When the message signal is at 5V, the pin 3 of the Op-Amp is grounded, and the Op-Amp acts as an inverting amplifier with a gain of -1. There is a 180 degree shift in the sine carrier wave at the output. When the message signal is at 0V, pin 3 of the Op-Amp is not grounded, and instead shorted to pin 2. Due to the high impedance of the TL081, no current flows through the two inputs, and the output is the same sinusoidal message signal with 0 degree phase shift.
