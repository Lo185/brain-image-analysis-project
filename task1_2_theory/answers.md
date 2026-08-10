# Task 1: Sampling and Fourier Transformation

## 1.1 Maximum theoretical frequencies (6 pts)

The theoretical maximum spatial frequencies $$f_{u_{max}}$$ and $$f_{v_{max}}$$ that can be represented without 
aliasing, based on the sampling rates provided. This can be solved using the **Nyquist-Shannon sampling 
theorem**, which states that the maximum representable frequency is half the sampling frequency.

$$f_s \geq 2 f_{max}$$

Given sampling rates of 20 points/mm (x-direction) and 10 points/mm (y-direction):

$$f_{u_{max}} = \frac{f_{s,x}}{2} = \frac{20}{2} = 10 \text{ cycles/mm}$$

$$f_{v_{max}} = \frac{f_{s,y}}{2} = \frac{10}{2} = 5 \text{ cycles/mm}$$


## 1.2 Minimum memory requirements (2 pts)

1024 distinguishable values requires:

$$\lceil \log_2(1024) \rceil = 10 \text{ bits per channel}$$

Since conventional systems store data byte-aligned, 10 bits rounds up to
**16 bits (2 bytes) per channel**. For an RGB image (3 channels):

$$3 \times 16 = 48 \text{ bits} = 6 \text{ bytes per pixel}$$

**Format:** a 48-bit-per-pixel RGB image (16 bits per channel), e.g. a
16-bit-per-channel TIFF or PNG — standard 8-bit formats cannot represent
1024 levels per channel.


## 1.3 Number of representable colors (2pts)
Since there are 1024 potential values per color channel, there are as many color representations as the 
number of value combinations. 

With 1024 levels per channel across 3 independent channels:

$$1024^3 = (2^{10})^3 = 2^{30} \approx 1.07 \text{ billion colors represented with the quantization we chose.}$$
