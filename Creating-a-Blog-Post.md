Welcome to the lilachop wiki!

# Creating a Blog Post in Terminal

## Setting up the post 

1. Go into the */Users/Huckleberry/Source/lilachop* directory.  This is the top-level source directory.
2. Run `cvs up` 
3. Go into the *data* directory: `cd data`.
4. Create *postNNN*, where the *NNN* is a number higher than the last post, e.g., *post001* then *post002*: `mkdir postNNN`.
5. Run `cvs add postNNN` for the new directory.  You can do this from anywhere, e.g., `cvs add data/postNNN` from the top-level source directory.
6. Go into the *postNNN* directory: `cd postNNN`.
7. Create your file called *postNNN.md*.  **Remember: this is the name of the URL.  If it's different from the directory name, it'll be confusing for you to find the file later, if you want to change it.**
8. Edit the file with `vim`, do whatever you want.
9. Run `aspell [-H] -c -l en_GB postNNN.md`to spell check
10. At some point, run `cvs add postNNN.md` from within the *postNNN* directory.  Or run it from anywhere else, pointing to the file, e.g., `cvs add data/postNNN/postNNN.md`.
11. When you want to connect the file to the build, add the full path *postNNN/postNNN.md* to the *GNUmakefile* in the top-level source directory.  You'll need to add to the `MDS` variable.  It will look like:

        MDS = data/post001/post001.md \
              data/post002/post002.md

    Add yours to the end of the list.  Make sure each file before has the trailing slash with no white-space following it.  I know that's confusing.  If it's too much, we can simplify that step out.
12. To see your changes, from the top-level source directory run `make installwww`.  It will put everything in *file:///Users/Huckleberry/Source/lilachop/build/index.html*.  Point your browser to there.
13. From the top-level directory, first run `make clean` then run `cvs commit` to push your changes to the server.
14. `SSH pluto`and then `cd checkedout/lilachop`
15. Run `cvs up``
16. Run `doas gmake installwww``

You can run the CVS commands whenever you want; but if you're going to leave and come back to your work later, it's best to have them checked in.  They need to be in that order, however---first add the directory, then the file, then commit.

You can run `make clean` whenever you want from the top-level source directory.  It will tidy everything up, but it's not necessary (ever).

## Images

If you add images, put them in your blog posting directory (*data/postNNN* like above).  The name you give the file will be the name you include in your Markdown.  For example, if your image is *data/postNNN/postNNN.jpg*, the link you'll need to use in your Markdown file is to *postNNN.jpg*.

Once you add an image to the blog posting directory, at some point add it to CVS:

    cvs add -kb postNNN.jpg

The **-kb** just means that it's a **b**inary file.  You can run the add command anywhere, e.g., `cvs add -kb data/postNNN/postNNN.jpg`.  As usual, make sure that you run `cvs commit` at some point afterward to note the addition.

## Some other useful commands

`set tw =72`and `gq + down tab`keeps everything in a set width.

`cvs -q up | grep '?'`prints everything *not* in CVS

## TROUBLESHOOTING
* Try running `make clean` and `cvs up` from top level directory before anything else. 
* Did you add the article to the GNUmake file? Did you run CVS commit GNUmakefile from the lilachop directory?
* Did add the thumbnails or html file to CVS? (If you forgot to remove the thumbnails before running CVS commit, run `rm article042a.thumb.jpg ; cvs remove article042a.thumb.jpg`for all the thumbnails you accidentally added.)
* Check the date of the article if it does not appear in the index
* Try running `xmllint article0##.xml` and check if there are unescaped &amp; or other characters.
