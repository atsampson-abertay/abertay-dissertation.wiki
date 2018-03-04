 



##### Table of Contents  
[Directory structure](#directory-structure)  
It is a good practice to keep your project LaTeX files in a separate directory, away from all other dependencies. Directory structure helps to keep the project workflow clean.  

[Installing Perl](#installing-perl)  
A significant number of auxiliary scripts distributed with MiKTeX and TeX Live are written in Perl. One of such is texcount, that we will use to generate our the word count statistics.  

[Compiler Parameters](#compiler-parameters)  

## Directory structure

1. Navigate to your project directory with git bash or command line
```no-highlight
cd path/to/your-project-directory
```

2. Clone abertay-dissertation repository from GitHub

```no-highlight
git clone https://github.com/atsampson-abertay/abertay-dissertation.git
```

3. Create directory for your dissertation files. Your directory structure should 

>:file_folder: _your-project-directory_  
> &nbsp;&nbsp; '- :file_folder: abertay-dissertation  
> &nbsp;&nbsp; '- :file_folder: _your-dissertation_  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; '- :page_facing_up: _your-main.tex_


## Installing Perl

Download and istall Perl from this <a href="https://www.activestate.com/activeperl/downloads" target="_blank">website</a>.

To test that you have installed Perl correctly, open command line and type 

```no-highlight
perl -v
```

You should see something like this:

```no-highlight
>>perl -v

This is perl 5, version 24, subversion 3 (v5.24.3) built for MSWin32-x64-multi-t
hread
(with 1 registered patch, see perl -V for more detail)

Copyright 1987-2017, Larry Wall

Binary build 2404 [404865] provided by ActiveState http://www.ActiveState.com
Built Dec 11 2017 11:09:26

Perl may be copied only under the terms of either the Artistic License or the
GNU General Public License, which may be found in the Perl 5 source kit.

Complete documentation for Perl, including FAQ lists, should be found on
this system using "man perl" or "perldoc perl".  If you have access to the
Internet, point your browser at http://www.perl.org/, the Perl Home Page.

```





## Compiler Parameters





