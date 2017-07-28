# Create a rotating photo full-screen background:

Find some large (minimum width 1900px) files for your background images, and add them to a folder you will now create inside your images folder called "backgrounds" on your server.

Download <a href="https://raw.githubusercontent.com/DesignCodeBuild/basiccamanjs/master/rotate.php">this file</a> to your computer, and also upload it to the "backgrounds" folder. 

Add this to the bottom of the page where you want your background image to appear:

`<img src="http path to your images/rotate.php" class="full-screen-background-image" alt="rotating background">`

Add this to your CSS:

`.full-screen-background-image {
    display: block;
    min-width: 1920px;
    height: 1200px;
    position: fixed;
    top: 0;
    right: 0;
    margin: 0 auto;
    z-index: -1;
}`