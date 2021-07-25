# Introduction to Masking

Similar to most image editing tools, Kantai3D Online Editor offers masking features.

There are in total 256 masks supported. They are with ID #0 to #255.

Every pixel in the image is assigned to one mask ID.

In a blank depth map, all pixels are assigned to mask ID #0 at the beginning.


**It is STRONGLY RECOMMENDED to build all the masks BEFORE drawing depth on a new CG.**


# Select and unselect masks

When a mask is checked, the depth of all pixels of the that mask become editable.

![image](https://user-images.githubusercontent.com/11514317/126902242-be92c594-630c-46e9-a439-f8382852d63d.png)

You can check any number of masks at the same time. You are not limited to edit on one area at a time.


At the beginning, all 256 masks are checked, which means you are able to edit the whole image.


## Select All and Unselect All

on the button there are buttons to help to select or unselect all 256 masks with one click.

![image](https://user-images.githubusercontent.com/11514317/126902383-20288e4e-6717-4dbc-b4d1-283fc33f9f84.png)

If 256 masks are too many in the list. You can also use the filter button to hide masks without any pixel.

# Mask indicator

When some masks are unchecked, the pixels belonging to them will have a red color effect in the viewport.

Your drawing action will have no effect on the disabled area.

![image](https://user-images.githubusercontent.com/11514317/126902466-200ded15-7dc2-4078-8563-3222f4acdb31.png)

# Peak Mask ID

You can hold Shift or Alt key to quickly peak the mask ID of the pixel where you cursor is currently pointing.

![image](https://user-images.githubusercontent.com/11514317/126903141-8fa335e2-39f2-4707-9390-46950f18c8ce.png)


# Edit mask assignment
Click the pen button of a mask. Then you will enter mask editing mode.

When you draw on the image, the area your brush touches will by assigned to the mask you chose.

![image](https://user-images.githubusercontent.com/11514317/126902082-4ac39469-2d76-4c82-a0fa-2e4e856b74e8.png)


Once finished, click the tick button to exit mask editing mode.

![image](https://user-images.githubusercontent.com/11514317/126902131-d231e531-48a0-4685-843c-d2e1918cd887.png)



# For advanced user

The mask assignment data is stored inside the depth map PNG (24 bit color).

The mask ID is actually the Green value of a pixel.

You can actually build the masks of an image in any other drawing programs and then import it into Kantai3D Online Editor.
It is especially useful if you know how to use Quick selection tool and  Magic Wand tool in Photoshop.


Simply create a new image with same size of the Base Image, select your areas, paint the mask areas with different level of green color, and save as 24 bit PNG.


p.s. It is important **NOT** to use any Anti-alias or smoothing features in drawing programs when painting Green color. Otherwise, the mask ID near the edges of a mask area will be in a mess

