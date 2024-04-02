# Power Supply 

The original design of the PCB used the power sourced from the USB supply, as it was assumed that the 2.5 W provided by the basic USB 2.0 specification would be sufficient for our needs. However, as it turns out, we added far more power-hungry integrated circuits into our design. This was not anticipated, and thus we had to change the design of the power supply subsystem to accept an external DC supply, which will allow us to get up to 10 W from a 5V 2A centre-positive AC adapter, which is a very common specification. 

This design decision was made in large part due to the necessity of creating a dual –15V to +15V rail for the various operational amplifiers present in the design – the most power-hungry of which will be the ones that make up the 3-amp Howland voltage controlled current source. We opted to use a XP Power IA0515D DC-DC converter for this purpose.  

# Raspberry Pi RP2040 and Supporting Electronics 

The Raspberry Pi RP2040 was chosen due to its low cost, wide support, copious IO, and large feature set. We have used this microprocessor for other designs in the past and found it to be a very flexible option, without the complexities of other microcontrollers that we have used in the past, such as Microchip PIC16 and STM STM32 microcontrollers. As there are members of the team who have no experience working with embedded systems, the RP2040’s support for CircuitPython and MicroPython made it a very good choice. 

# Direct Digital Synthesis and Amplification 

The DDS signal block is largely based on the schematics given by Analog Devices for the AD9106-EBZ evaluation board of the AD9106.  

# Clock Generation and Distribution 

The datasheet for the Analog Devices AD9106 DDS suggests the use of several Analog Devices clock generator ICs that are ideal for clocking the AD9106. Out of these, the AD9512 was chosen as it contains enough clock outputs and is simpler to use than the AD9511. One quirk of this chip is that outputs 0-2 use LVPECL outputs while 3-4 use LVDS. This is not a problem, but it requires us to use a different topography. Outputs 0-3 are used to clock the 4 AD9106 ICs, while 4 is connected to a header for debug purposes. The input clock to the AD9511 will be a single ended clock generated internally by the RP2040’s PLL, connected with a 50 Ohm terminating resistor and a 0.1u AC coupling capacitor. 

# Voltage Controlled Current Source (VCCS) 

The VCCS used in the reference implementation used a three-amp Howland architecture. Dr. Murari suggested that we consider the use of a single amp Howland amplifier as a potential alternative. Basic circuit simulations of reference Howland designs suggest that the output voltage of their op-amps exceed that of the voltage rails we were originally using for the op-amps. Reference designs found online, in Texas Instruments application notes, and in the example EIT device all use higher voltage rails to supply the VCC and VSS terminals of the op amps. This necessitates the inclusion of a 5V to –15V/+15V DC-DC converter, raising the power supply requirements of the design.  

The three-amp Howland architecture was chosen based on its inclusion in the example EIT device referenced below, since we are limited in our ability to test the simpler one-amplifier topography. We are also relatively risk-adverse as the cost of the prototype has risen sharply during its development. We will likely be unable to produce more than a few prototypes, meaning that we would like to keep the number of revisions to a minimum. 

The OPA37 used in the reference design is approaching its end of life. The OPA4228 is a suitable replacement and contains 4 channels. This reduces the complexity of the design and saves board space. 

# Output Capture 

The example EIT device we have been referencing uses a lock-in style filter and amplification stage to eliminate wide-band noise from the signal captured from the electrodes. Specifically, it uses the Analog Devices AD630 balanced modulator/demodulator to perform this task. While this chip is not inexpensive, the quality of the EIT reconstruction is strongly dependent on the quality of the captured signal. This kind of lock-in filter is used extensively in biomedical instrumentation, so there is a wide body of research and reference material that we can utilize. 

The INA217 instrumentation amplifier from Texas Instruments is a very well-known and proven instrumentation amplifier that has been used in medical devices for quite a while. There is a more modern alternative called the INA849 which has better specifications, but it seems to be far more expensive on Digikey, Mouser, and JLCPCB.  

The paper accompanying the example EIT device mentions that a 14-bit ADC would be a good choice to capture the final amplified differential voltage from the electrodes. This exceeds the specification of the ADC that is integrated onboard the RP2040 (12 bits), so another ADC must be chosen. The speed of this ADC is not overly important, but it must be relatively precise and easy to use. Since most of the ICs being used in our design interface with SPI, it would be advantageous to use an ADC that does as well.  

# Mux Control 

Most of the analog 16:1 muxes on the market seem to be controlled with a parallel interface (4-bits). To save GPIOs on the microcontroller, we can resort to using a shift register to simplify the topography. This is convenient, since a 16-bit shift register will be able to accommodate all the muxes with no wasted pins. If we don’t do this, we will have to use at least 16 pins on the RP2040 solely to control the muxes, which is not practical as we need many of them to act as chip selects for the various SPI devices on the board. 16-bit shift registers are not common. However, two 8-bit shift registers may be daisy-chained to provide the same functionality. Alternatively, two 8-bit shift registers may be used separately – one to mux the current source/sink and one to mux the voltage 1 and 2 sense pins. I2C would be an appropriate interface for these shift registers, as we can save 2 pins on the RP2040 (SDL and SCLK vs 2 CS, SCLK, MOSI). 

There will be four muxes. These will mux the current source, current sink, and voltage sense 1 and 2 pins to accommodate the EIT and make it so that we have the most flexible implementation possible. In this configuration we will be able to perform adjacent mode and polar mode EIT, which are the two most common methods and the ones which are officially supported by pyEIT. In the future, the device will also be able to accommodate more esoteric EIT measurement modes, such as diagonal mode. 

The DG506A 16:1 mux used in the reference design has variants manufactured by multiple different manufacturers. The one used in the design is from Analog Devices, the ADG506A. This mux is of an old design and has a relatively large on-resistance of about 150 to 200 Ohms. There are also stock issues associated with sourcing older ICs that are being manufactured anymore. Instead, the next-generation mux SN74HC595 from Texas Instruments will be used.  This mux also has the advantage of having better on resistance.

# Future Changes

Possible future design changes are listed below in no particular order, based on experience learning KiCAD and general PCB design during this capstone project.

* The large number of resistors and capacitors could be alleviated by using resistor network ICs instead.
* Using smaller SMD passives would make it much easier to lay them out, especially for ICs with many power pins such as the AD9512.
* Check the PCB manufacturer specifications BEFORE you start the PCB design. Do NOT just use the default values!
* The +-15 volt rail is actually too wide for the ADA4817 op-amp, so we pivoted to using the regular 0-5 volt supply instead. In the future, it would be better to use another DC-DC converter for this purpose, maybe one from the same family, like the IA0305D.
* Due to a design oversight, the user must toggle a physical switch on the board to switch between EIT generation and AWG on port 1. This can be alleviated in the future with a software switch.
* If the AWG part is eliminated, the expensive AD9512, AD9106, and ADA4817-2 chips can be eliminated from the design, dramatically reducing board size/cost and component count.
* If the EIT part is eliminated, the expensive INA849, AD630, AD1406 chips can be eliminated from the design, dramatically reducing board size/cost and component count.
* It would have been much better to make multiple revisions of the board, scaling up its capabilities as we go. This would have allowed us to identify manufacturing bottlenecks earlier and would have allowed us to start work on the hardware implementation much sooner.
  * Manufacturing headaches were one of the major pain points in our project!

# References 

An open-source and easily replicable hardware for Electrical Impedance Tomography 

https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9058698/ 

 

Analog Devices Incorporated: AD9106 Evaluation board schematics 

https://www.analog.com/en/products/ad9106.html 

 

Burr Brown: IMPLEMENTATION AND APPLICATIONS OF CURRENT SOURCES AND CURRENT RECEIVERS 

https://www.ti.com/lit/an/sboa046/sboa046.pdf 

 

Texas Instruments: AN-1515 A Comprehensive Study of the Howland Current Pump 

https://www.ti.com/lit/an/snoa474a/snoa474a.pdf  

 

J. Anudev; I. Jacob Raglend, IEEE: Analytical study of howland current source model 

https://ieeexplore.ieee.org/document/6203843 

 

Altium: The Right PCB Grounding Design Will Reduced Mixed-Signal EMI 

https://resources.altium.com/p/how-reduce-emi-mixed-signal-systems-using-proper-pcb-ground-designs 

 

Maier, Emrys – Texas Instruments: Designing with Shift Registers 

https://www.ti.com/lit/an/scea117/scea117.pdf  

 

Edward Mullins, Ian Williams, Giuseppe Lo Voi, Raphael Puzio, Texas Instruments: How to Properly Configure Unused Operational Amplifiers 

https://www.ti.com/lit/ab/sboa204a/sboa204a.pdf 

 