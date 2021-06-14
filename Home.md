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
`double()` - Double-precision arrays. _(https://www.mathworks.com/help/matlab/ref/double.html?s_tid=doc_ta)_<br>
`log()` - Natural logarithm. _(https://www.mathworks.com/help/matlab/ref/log.html?searchHighlight=log&s_tid=srchtitle)_<br>
`ones()` - Create array of all ones. _(https://www.mathworks.com/help/matlab/ref/ones.html?searchHighlight=ones&s_tid=srchtitle)_<br>
`fft2()`- 2-D fast Fourier transform. _(https://www.mathworks.com/help/matlab/ref/fft2.html?s_tid=srchtitle)_<br>
`fftshift()`- Shift zero-frequency component to center of spectrum. _(https://www.mathworks.com/help/matlab/ref/fftshift.html?searchHighlight=fftshift&s_tid=srchtitle)_<br>
`linspace()`- Generate linearly spaced vector. _(https://www.mathworks.com/help/matlab/ref/linspace.html?searchHighlight=linspace&s_tid=srchtitle)_<br>
`meshgrid()`- 2-D and 3-D grids. _(https://www.mathworks.com/help/matlab/ref/meshgrid.html?searchHighlight=meshgrid&s_tid=srchtitle)_<br>
`sqrt()`- Square root. _(https://www.mathworks.com/help/matlab/ref/sqrt.html?searchHighlight=sqrt&s_tid=srchtitle)_<br>
`exp()`- Exponential. _(https://www.mathworks.com/help/matlab/ref/exp.html?searchHighlight=exp&s_tid=srchtitle)_<br>
`surf()`- Surface plot. _(https://www.mathworks.com/help/matlab/ref/surf.html?searchHighlight=surf&s_tid=srchtitle)_<br>
`shading`- Set color shading properties. _(https://www.mathworks.com/help/matlab/ref/shading.html?searchHighlight=shading%20interp&s_tid=srchtitle)_<br>
`interp`- 1-D data interpolation (table lookup). _(https://www.mathworks.com/help/matlab/ref/interp1.html?searchHighlight=interp&s_tid=srchtitle)_<br>
`axis`- Set axis limits and aspect ratios. _(https://www.mathworks.com/help/matlab/ref/axis.html?searchHighlight=axis&s_tid=srchtitle)_<br>
`abs()`-  Absolute value and complex magnitude. _(https://www.mathworks.com/help/matlab/ref/abs.html?searchHighlight=abs&s_tid=srchtitle)_<br>
`floor()`- Round toward negative infinity. _(https://www.mathworks.com/help/matlab/ref/floor.html?searchHighlight=floor&s_tid=srchtitle)_<br>
`()`- . _()_<br>


--
### Useful commands:
Generation of the pdf report: <br>
`publish(“name_project.m”, "pdf")`<br>

--
<br> 
### References
GONZALEZ, R. C., WOODS, R. E. Processamento de Imagens Digitais. Editora Edgard Blucher, ISBN São Paulo, 2000. <br>
Support MathWorks, 2021. Disponível em: https://www.mathworks.com/help/. Acesso em: 25 de jun. de 2021. <br>
Txh, Q. R. and Ilowurv, V. ([S.d.]). Filtros Compostos e Adaptativos. p. 1–20.<br>
