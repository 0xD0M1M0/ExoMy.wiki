# Testing
Sometime experimenting with code, html, etc is needed.
Copy paste your snipped into the wiki and check the preview there instead of commiting and pushing every time.

# Hidden Comment
Use the following syntax:
```<!-- TODO: Add a picture of the tablet GUI -->```

To make it look like this:
<!-- TODO: This is a comment that nobody will see -->

# Refer to File or Path
Use the following syntax to refer to files and paths:
```
*```ExoMy/ExoMy Release vx.x.x/BoM/PI_ExoMy_Purchasing_BoM.xlsx```*
```

To make it look like this: *```ExoMy/ExoMy Release vx.x.x/BoM/PI_ExoMy_Purchasing_BoM.xlsx```*


# Refer to Section
Be aware that this methode does NOT work in the preview. It does however work on the deployed wiki. 
GitHub wiki does NOT care about folders. So the text file can be in a folder or not, it always has to referenced JUST by it's name.

[This links to a subsection...](Assembly-Instructions#Chassis)
[[This also links to a subsection...|Assembly-Instructions#Chassis]]

[[This links to a page...|Assembly-Instructions]]
[And so does this.](Assembly-Instructions)

# Embed an image the right way
Use a / in front of the link to make it absolute in regards to the .md file. Use a line brake above the included image as the image appears next to the text.
[[/images/beauty_shots/edu_assembly/DSC05713.jpg]]

In this case the formating is fine. In this case the formating is fine. In this case the formating is fine. In this case the formating is fine oh so fine, so fine.

[[/images/beauty_shots/edu_assembly/DSC05713.jpg]]

# Include a picture and change its width
<img src="https://github.com/esa-prl/ExoMy/wiki/images/beauty_shots/edu_assembly/DSC05713.jpg" width="400">

# Enumerate titles
This tool might break the section references mentioned above! (Use https://github.com/A4Vision/enumerate-markdown to enumerate titles at the end.)

# Include PDF
NOT WORKING IN GITHUB WIKI
<object data="http://yoursite.com/the.pdf" type="application/pdf" width="700px" height="700px">
    <embed src="http://yoursite.com/the.pdf">
        <p>This browser does not support PDFs. Please download the PDF to view it: <a href="http://yoursite.com/the.pdf">Download PDF</a>.</p>
    </embed>
</object>


<object data="https://arxiv.org/pdf/1608.07249.pdf" type="application/pdf" width="700px" height="700px">
    <embed src="https://arxiv.org/pdf/1608.07249.pdf">
        <p>This browser does not support PDFs. Please download the PDF to view it: <a href="https://arxiv.org/pdf/1608.07249.pdf">Download PDF</a>.</p>
    </embed>
</object>
