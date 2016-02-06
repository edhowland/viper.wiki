# Installation and Startup

This page describes installing Viper and setting it up to begin editing source codes.

## Installation

Installing Viper is, for now, installing the Viper source in some directory. Later,
we plan on providing a Ruby gem and perhaps a Docker image to make the installation more broad and multi-platform. At the moment,
it is assumed you have a Ruby runtime environmentand are familiar with installing products from source code.

### Prerequisites

You should have the following environment:

- POSIX-based OS, either Linux or BSD such as Mac OS/X.
- Ruby 2.x  installed.
- Bundler gem installed.
### Git

You should have git installed from your package manager, but this is not actually required to install and use Viper.
You can download a tarball of the current master branch and unpack it in some directory. However,
this page assumes you are a software developer and already using git for other projects. Most source for Ruby gems are hosted on GitHubso a Ruby developer
should already be using git and GitHub. 

Note: If you want to contribute to Viper development and adoption, a good place to start is to update
this document with more installation environments like Microsoft Windows, for example.

### Installation from GitHub

Follow this following instructions:

```
  $ git clone git@github.com:edhowland/viper.git
  $ cd viper
  $ bundle
```

Viper is installed!


## Startup

To see if Viper is properly installed with all dependencies:

```
  $ cd ./bin
  $ ./viper -v
Viper VIP Editor in Ruby
version 0.9.8

```

If all is well at this point, you should either add viper/bin to your PATH environment variable at startup (in your ~/.bashrc) or add an alias to viper/bin/viper.

### Command line options

```
  $ viper -h

Viper - Editor in Ruby for visually impaired programmers
-
    -c, --check-syntax               Check syntax of buffer when exiting
        --ro                         Treat file as Read-only
    -l, --line lineno                Gotos the lineno in the file
-
    -h, --help                       Displays this help
    -v, --version                    Displays the version of Viper

```

## Editing your first file

Now travel to your source code you directory you want to beging editing with Viper.
Use the 'viper' executable and give it a file:

```
  $ cd /path/to/src/project
  $ viper file.rb
```

Since Viper is an audio only editor, you will not hear anything at startup. NOTE: This is intentional.
To display the first line of the file.rb: Press Ctrl-L.
To hear up to 10 lines of the file: Press Ctrl-P.
To exit the editor: Press Ctrl-Q.

###### Continue to the next page in the sidebar.

^.