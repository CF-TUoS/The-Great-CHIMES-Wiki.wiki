## Photodiodes

A photodiode (PD) is a semiconductor which utilizes the photoelectric effect to generate a current when photons with a sufficient energy level interact with the device, where the energy of a given photon is dependent on its wavelength. 
The relationship between photon energy and wavelength is E = hc/λ, where E is the photon energy, h is Planck’s constant, c is the speed of light, and λ is wavelength. 
When a photon with an energy level equal to or greater than the semiconductor’s band-gap interacts with the device an electron-hole pair is created, generating a photocurrent proportional to the number of incident photons.

PDs can operate in one of two modes, photovoltaic and photoconductive, where photoconductive mode refers to when the device is biased by an external voltage source. Adding a reverse bias voltage to a PD can provide several benefits, such as a decrease in the junction capacitance and therefore allowing faster operation. However, the external voltage also contributes to the detector noise and generates a small dark current due to the created electric field “sweeping” thermally generated carriers across the band gap. 
Consequently, the dark current is also heavily temperature-dependent and can become a significant source of noise in precision applications, limiting the measurement resolution of the system. 

Similar to other types of diodes, PDs also have a maximum reverse bias voltage they can withstand before they begin to conduct large reverse leakage currents. Exceeding this breakdown voltage causes large reverse currents to flow if not externally limited, and can damage the device if not properly controlled.

## APDs

An avalanche photodiode (APD) is an extension of the basic photodiode structure which allows for internal gain through a process called impact ionization. When a photon creates an electron-hole pair in an APD that is reverse biased below its breakdown voltage, the strong electric field within the device’s multiplication region causes the electron-hole pair to collide with other atoms in the lattice. These collisions cause more electron-hole pairs to be generated which can in turn collide with other atoms, resulting in a cascade effect where a single photon can generate multiple electron-hole pairs. 
Increasing the electric field strength, either by increasing the bias voltage or adapting the internal device structure, increases the number of internal collisions per incident photon and results in a higher device gain, with a gain of 10−100 times achievable with Silicon APDs.

When the applied bias voltage exceeds the breakdown voltage of an APD the device is said to be operating in Geiger Mode rather than Linear Mode. Due to the intensity of the electric field within the device, impact ionization events are frequent enough to be self-sustaining once a single photon creates an electron-hole pair. Devices intended to operate in this manner are often referred to as single photon detectors as the output becomes quickly saturated once a single photon is detected.

## SPADs

A Single Photon Avalanche Diode (SPAD) consists of one or more APDs operating in Geiger Mode with additional protection circuitry to detect a single incident photon on the detector. Unlike when a photon interacts with an APD operating in its Linear Mode, the higher bias voltage causes a full avalanche breakdown, resulting in the output becoming saturated and generating a single output “pulse”. 
Whilst SPADs can provide a faster response time than conventional APDs, additional quenching
and control circuitry is needed to “reset” the detector before another photon can be detected. The quenching circuitry can be as simple as a passive resistor, as shown in the figure below, or include more complex active switching systems utilizing Field Effect Transistor (FET) or CMOS logic. Passive quenching systems are simpler to implement but generally have a longer quenching time and thus limit the maximum response rate of the device.

<img width="527" height="240" alt="Passive SPAD Quenching Circuit" src="https://github.com/user-attachments/assets/b580e4ea-5c8f-4ff3-b41f-0e79b7d23ef7" />