# Simulation results

## 1. Impedance
<p align="center">
    <img width="100%" src="https://github.com/HyperloopUPV-H8/antenna-H10/wiki/img/results/impedance.png">
</p>

Our desired impedance is 50 $\Omega$ as all standard coaxial ports work with that impedance.
Our antenna shows an almost constant impedance across different frequencies, being extremely close to 50 $\Omega$ at 5.775 GHz.

# 2. S-Parameter
<p align="center">
    <img width="100%" src="https://github.com/HyperloopUPV-H8/antenna-H10/wiki/img/results/s-parameter.png">
</p>

The S$\scriptstyle 11$ parameter shows really good results, with the key points being:
Centre frequency (5.775 GHz): -46.57 dB
Points of -10 dB: 5.728 GHz $\Leftrightarrow$ 5.820 GHz

A value of -46.57 dB shows excellent impedance matching, as it means that 99.98% of power is delivered to the antenna, so there is virtually no reflection.

The points of -10 dB give us a bandwidth of 92 MHz, more than enough to cover the 155 Wifi band (80 MHz). Also, these points are nearly symmetric around 5.775 GHz, confirming the antenna is well centered

## 3. Directivity
<p align="center">
    <img width="100%" src="https://github.com/HyperloopUPV-H8/antenna-H10/wiki/img/results/directivity.png">
</p>

Here we can see the 1D plot of the farfield radiation pattern created by the antenna. As we can expect, the patch antenna has high directivity.

This pattern shows one big main lobe with a 30 degree deviation from the normal as a result of the direct feeding and a weaker (undesired) back lobe.

The main lobe has a directivity of 7.13 dB with an angular width (-3dB) of 85.2 degrees. On the other hand, the side lobe level is -16.5 dB, which means the side lobe is 16.5 dB weaker than the main lobe.

A directivity of 7.13 dB is a good result, falling within the expected range of directivities (6-8 dB).
The angular width of these types of antenna is tipycally between 60-90 degrees, so ours is on the wider side. In case of needing a narrower beam the antenna could be optimized further or changed.
The back lobe is a common but undesired feature of patch antennas. In our case, a side lobe level of -16.5 dB is a moderate result, with excellent results being lower than -20 dB.

Here is a 3D plot of the radiaton pattern:
<p align="center">
    <img width="100%" src="https://github.com/HyperloopUPV-H8/antenna-H10/wiki/img/results/farfield.png">
</p>