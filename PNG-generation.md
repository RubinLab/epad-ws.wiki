> The 16 bit grayscale pixel values are calculated. 
> Then the high 8 bit is stored at r (red) and the lower is stored in g (green). blue and alpha irrelevant.
> The pixel value 26 is converted to grayscale value 32794 with high bits 128 and low 26. 
> The grayscale value 32794 is returned when you ask for raw value in GUI.
> I wrote a bitwise conversion to go back to actual value and used that in SUV calculation. 


