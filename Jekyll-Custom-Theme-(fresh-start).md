

> # Installing Jekyll on Windows
> Quote Source: _https://jekyllrb.com/docs/windows/#installing-jekyll_
> 
> ***
> 
> The easiest way to run Jekyll is by using the [RubyInstaller](https://rubyinstaller.org/) for Windows.
> 
> ## Installation via RubyInstaller
> 
> [RubyInstaller](https://rubyinstaller.org/) is a self-contained Windows-based installer that includes the Ruby language, an
> execution environment, important documentation, and more. We only cover RubyInstaller-2.4 and
> newer here, older versions need to [install the Devkit](https://github.com/oneclick/rubyinstaller/wiki/Development-Kit)
> manually.
> 
> 1. Download and Install a **Ruby+Devkit** version from [RubyInstaller Downloads](https://rubyinstaller.org/downloads/). Use
> default
> options for installation.
> 2. Open a new command prompt window from the start menu, so that changes to the `PATH`
> environment variable becomes effective. Install Jekyll and Bundler via:
> `gem install jekyll bundler`
> 3. Check if Jekyll installed properly: `jekyll -v`
> 
> * _**This Quote has been taken from** https://jekyllrb.com/docs/windows/#installing-jekyll_
> ___
> 
> # Creating a gem-based theme
> 
> If you’re a Jekyll theme developer (rather than just a consumer of themes), you can package up
> your theme in RubyGems and allow users to install it through Bundler.
> 
> If you’re unfamiliar with creating Ruby gems, don’t worry. Jekyll will help you scaffold a new theme
> with the `new-theme` command. Run `jekyll new-theme` with the theme name as an argument.
