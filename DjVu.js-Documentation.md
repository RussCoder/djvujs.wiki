Currently, the following parts of the DjVu format are implemented and supported.

**Codecs:**

* **IW44 codec** (Wavelet transform of an image). Both decoding and encoding parts are implemented. Although there is one issue - it's not clear how to scale different layers when they are encoded in different resolutions (and correspondingly have different sizes). Now it's scaled just through duplicating pixels (when we scale an image up). The result is good (in my opinion) but tests say that it's an erroneous way of scaling, since the library creates the image which is different from the image created by the WinDjView program (it's hard to differ both images with the naked eye, but it's so when you make a pixel-to-pixel comparison). 

* **ZP codec** (eventual coding of bit stream). The codec is fully implemented. 

* **BZZ codec** (coding of arbitrary byte strings). It is implemented in terms of encoding as well as in terms of decoding, but there may be some issues concerned with encoding of large volume of data (it must be split into parts, but as far as I remember now it's encoded at once).

* **JB2 codec** (coding of black-white images and symbols). It is implemented only in terms of decoding, and even not fully. There are 2-3 record types that haven't been supported yet, since I don't have suitable djvu documents, which contains such records. 

**Chunks that aren't supported at all:**:

* ANTa and ANTz - annotations. 
* TXTa and TXTz - text information. 
* NAVM - bookmark information.
* FORM:THUM and TH44 - thumbnails.
* BGjp and FGjp - jpeg encoded images
* Smmr - G4 encoded mask. 

All other chunks are supported, more or less, considering the limitations that arise due to the incomplete implementation of the codecs.  