1. Open CASA and cd into the directory with the dirty image you have produced and open the viewer()
![fig48](https://github.com/BHianca/VLA/blob/main/wiki-files/Slide48.png)

2. We need to select the dirty image raster from the previous steps
![fig49](https://github.com/BHianca/VLA/blob/main/wiki-files/Slide49.png)

3. Going to have to really zoom in on areas where there are side-lobe artifacts. Those radiating features from bright sources are what we want to eliminate, so in order to do so we need to tell clean() what is real emission and what to ignore in our FOV.
![fig50](https://github.com/BHianca/VLA/blob/main/wiki-files/Slide50.png)

4. This double lobed radio galaxy like feature is a good place to start in the upper right. Zoom in even more so that we can just see the emission from a small concentrated source.
![fig51](https://github.com/BHianca/VLA/blob/main/wiki-files/Slide51.png)

5. When you are zoomed in like this, we are going to draw a polygon around the real source emission. Use the draw polygon region tool around.
![fig52](https://github.com/BHianca/VLA/blob/main/wiki-files/Slide52.png)

![fig53](https://github.com/BHianca/VLA/blob/main/wiki-files/Slide53.png)

6. Do this for all of the sources in your FOV. Then export the regions as a file.
![fig54](https://github.com/BHianca/VLA/blob/main/wiki-files/Slide54.png)

7. Now tget tclean() from before and add some options. We are going to increase the iterations to 100000. We are also going to reference the region file we made and set a noise floor for cleaning. 
![fig55](https://github.com/BHianca/VLA/blob/main/wiki-files/Slide55.png)

![fig56](https://github.com/BHianca/VLA/blob/main/wiki-files/Slide56.png)

![fig57](https://github.com/BHianca/VLA/blob/main/wiki-files/Slide57.png)

8. Here is what cleaning a dirty image looks like when finished. The same power color scaling was used but note how the artifacts are no longer visible.
![fig58](https://github.com/BHianca/VLA/blob/main/wiki-files/Slide58.png)