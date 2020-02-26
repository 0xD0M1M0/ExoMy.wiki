# Testing
Sometime experimenting with code, html, etc is needed.
Copy paste your snipped into the wiki and check the preview there instead of commiting and pushing every time.

# Unrendered Comment
<!-- TODO: Add a picture of the tablet GUI -->

# Refer to Section
Be aware that this methode does NOT work in the preview. It does however work on the deployed wiki. 
[sub-section](../wiki/Assembly-Instructions#Chassis)

# Include a relative image
Use a / in front of the link to make it absolute in regards to the .md file.
[[/images/beauty_shots/edu_assembly/DSC05713.jpg]]

# Include a picture and set its width
<img src="https://github.com/esa-prl/ExoMy/wiki/images/beauty_shots/edu_assembly/DSC05713.jpg" width="400">

# Enumerate titlespicture
This tool might break the section references mentioned above! (Use https://github.com/A4Vision/enumerate-markdown to enumerate titles at the end.)

# Include PDF
NOT TESTED
<object data="http://yoursite.com/the.pdf" type="application/pdf" width="700px" height="700px">
    <embed src="http://yoursite.com/the.pdf">
        <p>This browser does not support PDFs. Please download the PDF to view it: <a href="http://yoursite.com/the.pdf">Download PDF</a>.</p>
    </embed>
</object>
