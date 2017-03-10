# Getting involved

Don't ask, just do. Follow the issues, add issues, enjoy and thank you for your interest. 


# Getting a specific directory
As you will note, everything is lumped in together, data and all, mostly for easy running and playing. However for devs, this is not ideal. For those devs, if you haven't already installed git, you should probably [learn](http://learngitbranching.js.org/). 

Needless to say, to prevent a lot of running around, I am going to provide the information here:

[Stack Overflow](http://stackoverflow.com/questions/600079/how-do-i-clone-a-subdirectory-only-of-a-git-repository/13738951#13738951)

#Checking out the Experimental Branch

The experimental branch is the unstable version, it's not guaranteed to work or even compile and it's where much testing is done. 

# Coding

## Style
To our knowledge no thought has been given to style until now and it shows. Primarily style should follow the Allman/Ansi style, this style is often more familiar to newer programmers, typically more readable and further guards against some of the most common mistakes a programmer may make. 

While this won't (for now) be religiously enforced, it is a good idea to keep it in mind. 

## Development Flow

 1. Identify the problem and propose a solution.
 2. Clone/pull/fetch Experimental/Master depending on your needs (the source code that you are working from)
 3. Create and check out a new branch. 
 4. Implement your solution. 
 5. Ensure code meets style needs (Many beautifiers out there that will do this for you).
 6. Push to own branch. 
 7. Test/Compile
 8. Confirm that all "Debugging code" have been removed (Avoid the use of Macros, if they have to be used, comment)
 9. Submit pull request. 
 10. Code will be reviewed/tested for compilation, style and basic testing. 
 11. If approved code will be merged with the experimental branch. 

This isn't an exact science there will obviously be exceptions, this is an open source project after all. These are really expectations rather than "rules". Hopefully following this development flow will help us catch more bugs/errors and prevent broken code from being merged. 

# Designing / Image Editing

You may have found that you cannot open all of the files flat out, the files are not necessarily buggy, they have just been edited in a specific way. In this case they need a "DDS" plug-in. Gimp needs to have this installed. On linux distributions it can simply be installed from the main repositories as "gimp-dds". 

To save an image, it requires following a simple process after installing gimp-dds. 
 
 1. Save a copy of the original image in its original file type. 
 2. "Export As" a copy of the original image in the .dds file type
 3. Use an appropriate "compression" ([more information](https://wiki.vega-strike.org/Development:Graphics_Requirements))
 4. Export
 5. Rename the resulting file from "image_name.dss" to "image_name.image" (or if appropriate) "texture_name.texture"