Welcome to the lilachop wiki!

# Creating a Blog Post in Terminal

## Setting up the post 

1. Go into the */Users/Huckleberry/Source/lilachop* directory.  This is the top-level source directory.
2. Run `cvs up` 
3. Go into the *data* directory 
4. Create *postNNN*, where the *NNN* is a number higher than the last post, e.g., *post001* then *post002*
5. Run `cvs add postNNN` for the new directory.
6. Go into the *postNNN* directory.
7. Create your file called *postNNN.md*.  **Remember: this is the name of the URL.  If it's different from the directory name, it'll be confusing for you to find the file later, if you want to change it.**
8. At some point, run `cvs add postNNN.md`.
9. When you want to connect the file to the build, add the full path *postNNN/postNNN.md* to the *GNUmakefile* in the top-level source directory.
10. To see your changes, from the top-level source directory run `make installwww`.  It will put everything in */Users/Huckleberry/Source/lilachop*.  Point your browser to there.
11. From the top-level directory, run `cvs commit` to push your changes to the server.

You can run the CVS commands whenever you want; but if you're going to leave and come back to your work later, it's best to have them checked in.  They need to be in that order, however---first add the directory, then the file, then commit.

You can run `make clean` whenever you want from the top-level source directory.  It will tidy everything up, but it's not necessary (ever).