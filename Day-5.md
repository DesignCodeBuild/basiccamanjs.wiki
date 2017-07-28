# Style your buttons

It's easy to style buttons that are written like, `<button>click me</button>`. As you know, you just add something like `button {background-color:#ff0000; padding:10px; border-radius: 8px;}` to your stylesheet or style header. 

But what if you want to style the form buttons? It's a little more complicated because you can't target `<form> <input>`. So, we have to do a workaround. Basically, we make the `input` invisible with opacity:0 and create a dummy `<div>` under it that looks like a button.

Adjust your form code to look like this:
`<form action="filters.php" method="post" enctype="multipart/form-data"> . 
     <div id="uploadbtn"> . 
      <input type="file" name="fileToUpload" id="fileToUpload"> . 
      <div class="uploadlabel">Upload Image</div> . 
    </div> . 
    <!--input type="submit" value="Upload Image" name="submit" /--> . 
  </form> . 
`



# Create a rotating photo full-screen background:

Find some large (minimum width 1900px) files for your background images, and add them to a folder you will now create inside your images folder called "backgrounds" on your server.

Download <a href="https://raw.githubusercontent.com/DesignCodeBuild/basiccamanjs/master/rotate.php" target="_blank">this file</a> to your computer, and also upload it to the "backgrounds" folder. 

Add this to the bottom of the page where you want your background image to appear:

`<img src="http path to your images/rotate.php" class="full-screen-background-image" alt="rotating background">`

Add this to your CSS:

`.full-screen-background-image { . 
    display: block;  
    min-width: 1920px;  
    height: 1200px;  
    position: fixed;  
    top: 0;  
    right: 0; 
    margin: 0 auto;  
    z-index: -1;  
} . `