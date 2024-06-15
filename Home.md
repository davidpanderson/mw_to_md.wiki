I developed this script to convert a particular MW wiki (the BOINC user's manual)
to Github markdown format.
It may require some tweaking to work for you.
If you make a general improvement, please submit a PR.

The script starts with a specified page in the MW wiki
and recursively follows internal links,
converting the pages it finds.
Thus it skips old unreferenced pages in the MW wiki.

Assumptions:
* You have a working Mediawiki wiki, possibly including image files.
* You have a Github wiki, with images stored in a directory **images/**.
Clone this wiki to, say, **~/repo.wiki**.

To do the conversion:

* Make a directory, say **~/mw_convert**, with subdirectories **mw**, **md**, **all_images**, and **images**.
* Copy the script (**mw_to_md.php**) to this directory.
* Edit these lines in the script:

      $mw_base_url = 'https://boinc.berkeley.edu/w';
          // URL of the MW wiki
      $root_file = 'User_manual';
          // name of root MW file
      $img_base_url = 'https://github.com/BOINC/boinc/wiki/images';
          // base URL for images in the MD wiki

* Copy the image files from the MW wiki:

      cd ~/mediawiki/images
      cp */*/*.png */*/*.jpg ~/mw_convert/all_images

* Run the script:

      cd ~/mw_convert
      /bin/rm md/* mw/*
      php mw_to_md.php > out

Check **out** for error messages.

This fetches MW files and puts them in **mw/**.
It converts them to Markdown and stores them
in **md/** with **.md** filename extensions.
It also creates a script **copy_images** that
copies referenced image files from **all_images/** to **images/**.
Run this:

      source copy_images

* Copy the .md files to the MD repo:

      /bin/cp md/*.md ~/repo.wiki

* Copy the image files to the MD repo:

      /bin/cp images/* ~/repo.wiki/images

* Add files

      cd ~/repo.wiki
      git add images/* *.md

* Commit and push

      git commit
      git push

* Go to the Github wiki and check the pages.

You may have to make minor changes to your MW files
to get the script to work:

* Resolve REDIRECTS
* In some cases [ characters are incorrectly interpreted as links, and you must change them.