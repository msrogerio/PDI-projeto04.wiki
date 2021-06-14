# Project 4 - PDI
## (Frequency domain filtering)
<br>
(1) Define some low-pass, high-pass, reject band, band pass filter. Choose some of them. <br>
(1.1) Apply to three images that have the need to filter the frequency for some application. Test and comment.<br>
(2) Define notch filter. <br>
(2.1) Apply on the image to the side to remove the Moiré effect.<br>

--
<br>
### Installation
<br>
MatLab installation followed the requirements stated on the official download site. 
https://www.mathworks.com/support/requirements/matlab-system-requirements.html <br>

--
<br>
### Functions used:
`close all`  - closes all figures whose handles are visible. _(https://www.mathworks.com/help/matlab/ref/close.html?searchHighlight=close%20all&s_tid=srchtitle#d123e174909)_<br>
`clear`  - removes all variables from the current workspace, releasing them from system memory. _(https://www.mathworks.com/help/matlab/ref/clear.html?searchHighlight=clear&s_tid=srchtitle)_<br>
`clc` - Clear Command Window. _(https://www.mathworks.com/help/matlab/ref/clc.html?searchHighlight=clc&s_tid=srchtitle)_<br>
`imread()` - Read image from graphics file. _(https://www.mathworks.com/help/matlab/ref/imread.html?searchHighlight=imread&s_tid=srchtitle)_<br>
`figure` - Create figure window. _(https://www.mathworks.com/help/matlab/ref/figure.html?searchHighlight=figure&s_tid=srchtitle)_<br>
`subplot()` - Create axes in tiled positions. _(https://www.mathworks.com/help/matlab/ref/subplot.html?searchHighlight=subplot&s_tid=srchtitle)_<br>
`imshow()` - Display image. _(https://www.mathworks.com/help/images/ref/imshow.html?searchHighlight=imshow&s_tid=srchtitle)_<br>
`title()` - Add title. _(mathworks.com/help/matlab/ref/title.html?searchHighlight=title&s_tid=srchtitle)_<br>
`rgb2gray()` - Convert RGB image or colormap to grayscale. _(https://www.mathworks.com/help/matlab/ref/rgb2gray.html?searchHighlight=rgb2gray&s_tid=srchtitle)_<br>
`imhist()` - Histogram of image data. _(https://www.mathworks.com/help/images/ref/imhist.html?searchHighlight=imhist&s_tid=srchtitle)_<br>
`imcomplement()` - Complement image. _(https://www.mathworks.com/help/images/ref/imcomplement.html?searchHighlight=imcomplement&s_tid=srchtitle)_<br>
`imadjust()` - Adjust image intensity values or color map. _(https://www.mathworks.com/help/images/ref/imadjust.html?searchHighlight=imadjust&s_tid=srchtitle)_<br>
`im2uint8()` - Convert image to 8-bit unsigned integers. _(https://www.mathworks.com/help/images/ref/im2uint8.html?searchHighlight=im2uint8&s_tid=srchtitle)_<br>
`mat2gray()` - Convert matrix to grayscale image. _(https://www.mathworks.com/help/images/ref/mat2gray.html?searchHighlight=mat2gray&s_tid=srchtitle)_<br>
`double()` - Double-precision arrays. _(https://www.mathworks.com/help/matlab/ref/double.html?s_tid=doc_ta)_<br>
`log()` - Natural logarithm. _(https://www.mathworks.com/help/matlab/ref/log.html?searchHighlight=log&s_tid=srchtitle)_<br>
`histeq()` - Enhance contrast using histogram equalization. _(https://www.mathworks.com/help/images/ref/histeq.html?searchHighlight=histeq&s_tid=srchtitle)_<br>
`uint8()` - 8-bit unsigned integer arrays. _(https://www.mathworks.com/help/matlab/ref/uint8.html?searchHighlight=uint8&s_tid=srchtitle)_<br>
`ones()` - Create array of all ones. _(https://www.mathworks.com/help/matlab/ref/ones.html?searchHighlight=ones&s_tid=srchtitle)_<br>
`imfilter()` - N-D filtering of multidimensional images. _(https://www.mathworks.com/help/images/ref/imfilter.html?searchHighlight=imfilter&s_tid=srchtitle)_<br>

--
### Useful commands:
Generation of the pdf report: <br>
`publish(“name_project.m”, "pdf")`<br>

--
<br> 
### References
GONZALEZ, R. C., WOODS, R. E. Processamento de Imagens Digitais. Editora Edgard Blucher, ISBN São Paulo, 2000. <br>
Support MathWorks, 2021. Disponível em: https://www.mathworks.com/help/. Acesso em: 13 de jun. de 2021. <br>
