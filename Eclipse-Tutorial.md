1. Create a new Java Project in Eclipse. Name it whatever you want the final name to be. We'll call it "ProPPR"
1. Close the project (right-click and "Close Project")
1. Go to a shell and clone a fresh copy of the git repo, but call it 'tmp':

    `$ git clone https://github.com/TeamCohen/ProPPR.git tmp`

1. Check out the most recent branch (`srw2.0` as of June 2015):

    `$ cd tmp/`  
    `$ git checkout srw2.0`

1. Copy the Eclipse dotfiles into your fresh checkout:

     `$ cp ~/workspace/ProPPR/.project tmp/`  
     `$ cp ~/workspace/ProPPR/.classpath tmp/`  
     `$ cp -r ~/workspace/ProPPR/.settings tmp/`  

1. Delete the directory created by Eclipse:

    `$ rm -rf ~/workspace/ProPPR`

1. Move the git directory over top of where the Eclipse directory used to be:

    `$ mv tmp ~/workspace/ProPPR`

1. Go to Eclipse and open the project. You should see the ProPPR source tree.
1. Finish setting up the classpath in Eclipse:
    * Select all the .jar files in lib/ and add them to the build path
    * Remove src as a source directory
    * Add src/java/main as a source directory
    * Add src/java/test as a source directory