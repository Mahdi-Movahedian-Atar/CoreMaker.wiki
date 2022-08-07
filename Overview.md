This is the the overview of the whole project.

# Overall Map
![Overall Map](https://user-images.githubusercontent.com/110589825/183289787-5e536d10-b5b0-4855-a994-75ebda9e5ddf.jpg)
## How CoreMaker Works

CoreMaker is made up of multiple packages with all placed into a multilevel hierarchy. Each package can only use packages that are located above the package in the same level or pakegaes in the previous levels.

Editor level may use all other packages but not each other. 

Note: all packages have their own assembly.

# How to expand CoreMaker

To expand CoreMaker, you want to make a new package.

1. Your package must follow the structure stated above.
2. Your package must have its own assembly.
3. If your package is an editor package, make sure to only select the Editor platform.

Note: Make Sure to know the duties of your package and do not over expand.