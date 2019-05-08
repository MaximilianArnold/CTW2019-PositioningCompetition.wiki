See 8. as this one is new

0.) How to download Files in Terminal of GDrive

Take the FileID- of the link e.g. 1Ldk7Kz178Q7r6J7PwhIvVj_GIQUEoTls and create the following Bash Script

`#!/bin/bash`

`fileid="1Ldk7Kz178Q7r6J7PwhIvVj_GIQUEoTls"`

`filename="MyFile.csv"`

`curl -c ./cookie -s -L "https://drive.google.com/uc?export=download&id=${fileid}" > /dev/null`

`curl -Lb ./cookie "https://drive.google.com/uc?export=download&confirm=`awk '/download/ {print $NF}' ./cookie`&id=${fileid}" -o ${filename}`


chmod +x on it and run it. Thanks goes to 
https://stackoverflow.com/questions/48133080/how-to-download-a-google-drive-url-via-curl-or-wget/48133859


1.) Can we assume the spacing of the antenna elements is half the wavelength? If not, may we have some information about the array geometry?
- Yes it is, half a wavelength for the frequency 1.25GHz in both directions (all are horizontal polarized). Antenna geometry is as follows the first 8 indices for the channel estimates are the upper antennas and the other 8 are the lower antennas. As a description:

                                          1  2  3  4  5  6  7  8
                                          9 10 11 12 13 14 15 16

For a figure, see the flyer. Antenna X, Y, Z = (3.5,-3.15,1.8)m Center Antenna.


2.) Is the phase that each oscillator introduces to the signal is the same for all the oscillators?
- All antennas are feed by only one clock source, which is the same for the oscilloscope. Offsets through clock line lengths are estimated (auto-coherent) and were removed per antenna. 



3.) In which order are provided elements in the channel vector "h_Estimated" related to subcarrier indices?
- 1 to 511, -512 to 0.

4.) What does the testing data consist of?
- It consists of 2000 h_Estimated channels with their corresponding positions and SNRs.  Keep in mind: The test data is shuffled. The evaluation will be over the mean squared error.

5.) Where is the origin of the data set?
- The origin of the data set is the tachymeter, which was standing in the corner.

6.) What was the transmitting antenna?
 - A dipole matching the polarization of the array.

7.) Output Data Format:
You will get two files with channels and for each channel a position in x,y should be given in any format you like 
(Dat, Mat, Np.Array,..) . I would prefer np.array or mat. They should be named exactly as the channel files just with
h_Estimated replaced by r_Position.

8.) Thanks to one group's feedback that has been  working with the data using classic signal processing techniques, we have improved the carrier frequency offset (CFO) compensation of the raw data, so that spatial consistency with respect to carrier phase is (more) strictly achieved. 

To use the new data, it is easiest to download  the updated data set (only h_Estimated needs to be updated, the corresponding position index is still the same)

Mat:  https://drive.google.com/open?id=1zMHtrTjr9Uf08Jh2yo24ufsyi-9iQfFD
Npy: https://drive.google.com/open?id=1Uv4Ys-jJCtsiBgl5w7YYASyAmh8_lT7d

Optionally, you may use the previous data set, and use a "phase fine-tuning file", 

Mat: https://drive.google.com/open?id=1AafcU5kr-tm8LIzXZ0slNaOu_QkXohUI
whatever is easier for your setup.

Interestingly, the neural network-based approaches still work quite well with the residual CFO.
We hope that this even further improves your results, as we now have a rough CFO-compensated and a  fine CFO-compensated data set and sorry for any confusion this may have caused with, particularly, the classic schemes. 




