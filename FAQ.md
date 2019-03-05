1.) Can we assume the spacing of the antenna elements is half the wavelength? If not, may we have some information about the array geometry?
- Yes it is, half a wavelength for the frequency 1.25GHz in both directions (all are horizontal polarized). Antenna geometry is as follows the first 8 indices for the channel estimates are the upper antennas and the other 8 are the lower antennas. As a description:

                                          1  2  3  4  5  6  7  8
                                          9 10 11 12 13 14 15 16

For a figure, see the flyer.


2.) Is the phase that each oscillator introduces to the signal is the same for all the oscillators?
- All antennas are feed by only one clock source, which is the same for the oscilloscope. Offsets through clock line lengths are estimated (auto-coherent) and were removed per antenna. Short answer: Yes. 
 As a hint: We have the same length for all clock lengths on the board, but as the clock is cascaded you have the phase constant for one board only (if you do not correct it).

3.) In which order are provided elements in the channel vector "h_Estimated" related to subcarrier indices?
- 1 to 511, -512 to 0.

4.) What does the testing data consist of?
- It consists of 2000 h_Estimated channels with their corresponding positions and SNRs.  Keep in mind: The test data is shuffled.

5.) Where is the origin of the data set?
 -The origin of the data set is the tachymeter, which was standing in the corner.

6.) What was the transmitting antenna?
 - A dipole matching the polarization of the array.


