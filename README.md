# project-1
#image slideshow by using python

from itertools import cycle
from PIL import Image, ImageTk
import tkinter as tk 

root = tk.Tk()
root.title("Image slideshow viewer")

# list of image paths
image_paths = [
r"E:\project images\samplepic1.jpg",
r"E:\project images\samplepic2.jpg",
r"E:\project images\samplepic3.jpg",
r"E:\project images\samplepic4.jpg",
r"E:\project images\samplepic5.jpg",

]
    

# resize the images to 1080 * 1080
image_size = (1080, 1080)
images = [Image.open(path).resize(image_size) for path in image_paths]
photo_images = [ImageTk.PhotoImage(image) for image in images]

label = tk.Label(root)
label.pack()

# cycle through images
slideshow = cycle(photo_images)

def update_image():
    photo_image = next(slideshow)  
    label.config(image=photo_image)
    label.image = photo_image      
    root.after(3000, update_image)  

def start_slideshow():
    update_image()

play_button = tk.Button(root, text='Play Slideshow', command=start_slideshow)
play_button.pack()

root.mainloop()
