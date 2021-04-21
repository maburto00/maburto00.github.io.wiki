# Welcome to the maburto00.github.io wiki!

This wiki will be used to document the instructions to setup this blog (GitHub pages, Jekyll, etc). Other things should go as posts in my blog.

## Run jekyll locally on Windows:
1. Run from Windows Start "Start command prompt with ruby"
2. Change directory
    - cd Documents\Github\maburto00.github.io
3. Run Jekyll
    - bundle exec jekyll serve
    - bundle exec jekyll server --drafts 
4. Open page in browser:
    - http://127.0.0.1:4000/

## Post categories:
- personal
- japanese
- research
- hobby

## Sample set (inspiration for my own blog)
* https://annargrs.github.io
* http://amid.fish/ 
* https://jacobbuckman.com/
* https://www.math.ucla.edu/~fei.feng/experience.html
* https://www.zlatanajanovic.com/research/
* http://jafermarq.com/research/ (using same template)
* https://sotets.uk/
* https://www.cs.mcgill.ca/~jpineau/
* https://www.comp.nus.edu.sg/~anarayan/
* https://hal.elte.hu/flocking/wiki/public/en/projects
* http://www.marcgbellemare.info
* https://riashatislam.com
* https://www.peterhenderson.co
* http://vincent.francois-l.be/
* http://itslab.csce.kyushu-u.ac.jp/~vargas/profile.php
* https://sites.google.com/view/milab/kazushi
* https://fredhohman.com/
* https://www.itakeshi.net/

## How to setup Jekyll in Windows

## How to setup Jekyll in Ubuntu
## How to make changes in Windows
1. Run GitHub Desktop, fetch changes
2. Open VisualStudio Code, and open folder for Project
3. Open "Start Command Prompot with Ruby" and execute:
4. bundle exec jekyll serve

Setup Jekyll on GitHub
1. Install Jekyll on Windows[1]
  a. Download Ruby Installer [2]
  b. Install Ruby Installer with default options.``
  c. Execute in a new prompt: gem install jekyll bundler
2. Test site locally
a. Run from Windows Start "Start command prompt with ruby"
b. Change directory to repository parent folder: cd Documents\Github\
c. (if not yet created) Create and setup blog
i. Create: jekyll new blog
ii. Edit Gemfile to work with github-pages (follow the instructions inside file)
d. Change directory to site repository: cd maburto00.github.io 
e. Build and publish site locally: bundle exec jekyll serve (add --drafts for drafts)
f. Open site on browser: 
	http://127.0.0.1:4000	

References:
	1. Jekyll on Windows. https://jekyllrb.com/docs/installation/windows/
	2. RubyInstaller. Downloads. https://rubyinstaller.org/downloads/
	• https://help.github.com/en/github/working-with-github-pages/creating-a-github-pages-site-with-jekyll
	• https://www.youtube.com/playlist?list=PLLAZ4kZ9dFpOPV5C5Ay0pHaa0RJFhcmcB
	• https://jekyllrb.com/docs/

## How to upload post
## How to setup favicon