I looked at the Responsive layout and found that it won't work on it's own, it only calls the correct layout (desktop, tablet, or mobile) based on the screen size. So I still think RelativeLayout, not ScatterLayout is the way to go. For me ScatterLayout has caused problems when dragging, dropping, etc because the layout itself resizes and even moves, throwing off everything.  

Either way the Relative or ScatterLayout will only be used for the design screen where plants are dragged and the visual design is made. I think the best choice for the overarching layout would be a GridLayout or a BoxLayout (less flexible). 

Then we will create 3 seperate layouts for mobile, tablet and desktop (first desktop, then mobile, and lastly tablet) and use ResponsiveLayout to choose which is appropriate. 

On screens where we will be scrolling through lots of widgets, like a database view, we will use some kind of RecycleView layout or RefreshLayout. 


***That being said, if RelativeLayout is used, we'll have to figure out how to manage the window resizing issue with the trees moving independently.