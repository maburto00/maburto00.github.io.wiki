# How to setup Jekyll in Mac OS

Following the instructions on [1].
1. Install Jekyll [2]
   1. Install command line tools. 
      - `xcode-select --install`
   2. Install Ruby (already installed in Mac OS Catalina)
   3. Install Jekyll 
      -  `gem install --user-install bundler jekyll`
   4. Get Ruby version
      - `ruby -v`
      - ruby 2.6.3p62 (2019-04-16 revision 67580) [universal.x86_64-darwin19] 
   5. Append to path substituting X.X with your version
      - `echo 'export PATH="$HOME/.gem/ruby/X.X.0/bin:$PATH"' >> ~/.bash_profile`
      - `echo 'export PATH="$HOME/.gem/ruby/2.6.0/bin:$PATH"' >> ~/.bash_profile`
   6. Install gems with bundle
      - `cd Documents/GitHub/maburto00.github.io/`
      - `bundle install`
2. Test Jekyll
   1. Change to blog repo
      - `cd Documents/GitHub/maburto00.github.io/`
   2. Run Jekyll 
      - `bundle exec jekyll serve`

References:
1. [Testing your GitHub Pages site locally with Jekyll](https://docs.github.com/en/github/working-with-github-pages/testing-your-github-pages-site-locally-with-jekyll)
2. [Jekyll on macOS](https://jekyllrb.com/docs/installation/macos/)
