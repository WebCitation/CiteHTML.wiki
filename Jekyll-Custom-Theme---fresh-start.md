Installing Jekyll

The easiest way to run Jekyll is by using the RubyInstaller for Windows.

Installation via RubyInstaller

RubyInstaller is a self-contained Windows-based installer that includes the Ruby language, an
execution environment, important documentation, and more. We only cover RubyInstaller-2.4 and
newer here, older versions need to install the Devkit manually.

1. Download and Install a Ruby+Devkit version from RubyInstaller Downloads. Use default
options for installation.
2. Open a new command prompt window from the start menu, so that changes to the PATH
environment variable becomes effective. Install Jekyll and Bundler via:
gem install jekyll bundler
3. Check if Jekyll installed properly: jekyll -v