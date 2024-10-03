# Image Properties

## Generic Properties
![grafik](https://github.com/meerk40t/meerk40t/assets/2670784/e521f077-6ec4-4464-a8d1-ae2e33c32ac8)

## Modification
![grafik](https://github.com/meerk40t/meerk40t/assets/2670784/f0331aa4-76a9-4291-b8b2-642f38642bcc)

## Vectorization
![grafik](https://github.com/meerk40t/meerk40t/assets/2670784/24f98e75-65ab-42f9-90c0-a9c3a6a6ac38)

## Resolution / DPI: what it really means
Every image has a dpi value associated to it, so how many dots / pixels come to one inch. This is a device specific indicator, as the internal resolutions of different laser devices differ.
Additionally a picture can come already with an indicator of what the intended resolution of an image should look like. Please note that you need to set the associated preference setting to allow this to happen, if the option is not set (or the image has no dpi info) then the resolution will be set to 96 dpi.
![grafik](https://github.com/user-attachments/assets/ee673e54-9d9e-4891-b116-322151d62576)

Let's take a picture with an 'intrinsic' (associated) dpi value of 96 dpi and 192x192 pixel size: 
![step1_transformed_682,66_682,66](https://github.com/user-attachments/assets/6fc75ba0-4c0c-4502-90c4-e79095822daa)

- The intention is that these 192 pixels would take up a space of 2 inches.
- On the scene, i.e. on the screen, that has intentionally a very high resolution to allow fine adjustments and be compatible with every device, a pixel of that 96 dpi image will be scaled up by 682 to end up at 682 internal units so that the image again ends up at 2 inches.
- If you look closely then you will see that the internal resolution that will be rendered for the scene on the device is roughly pixel equivalent - one pixel on the image will be represented as one black rectangle on the device - regardless whether the device would support a higher resolution. This is intentional to keep the image at the size that is given. 
![grafik](https://github.com/user-attachments/assets/e8c54af5-9675-46db-bb76-f2405a7f09b5)
The internal representation of the image to be burned looks like this:
![step1_transformed_682,66_682,66](https://github.com/user-attachments/assets/ad2c263b-ca22-4699-bc0d-88a88e8812bb)


This internal resolution is kept, so if we scale the image to roughly half the size, then an internal image that wille eventually to be burnt 
![grafik](https://github.com/user-attachments/assets/d17d8c48-728d-40dc-b27b-ca7fcd04f408)
![step1_transformed_682,66_682,66](https://github.com/user-attachments/assets/6b286620-3d87-4e11-934b-081ff0b645db)

- This credo of "size matters" is also used when we change the dpi value
- After the import we have a meerK40t peculiarity: size is more important than dpi! We take the size the picture should take
So an interim image will be created that is an equivalent of the intended dpi size:

![grafik](https://github.com/user-attachments/assets/4c391165-cc0e-493e-8ec3-b33d20198128)


- If we would assign a value of 500 to the image dpi, then we expect the picture to end up with roughly 0.4 inch. But the picture remains at the same size! Why? Well here we have a meerk40t specific: we expect the size of the picture to have precedence, so we scale down the image picture to 96 dpi (a rougher resolution) but increase the size of the