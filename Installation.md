# Finance::Quote Installation

Since Finance::Quote is a Perl module, before it can be installed the system must have Perl and a few related Perl tools installed.

## Is Perl Installed
Follow the steps for your operating system below to check if Perl is installed. If Perl is installed skip to [Is CPAN Installed](#is-cpan-installed) checking if CPAN is installed.

### Linux
At the Linux command line execute "perl -v".

    bash:~$ perl -v

    This is perl 5, version 34, subversion 0 (v5.34.0) built for x86_64-linux-gnu-thread-multi
    (with 60 registered patches, see perl -V for more detail)
    
    Copyright 1987-2021, Larry Wall
    
    Perl may be copied only under the terms of either the Artistic License or the
    GNU General Public License, which may be found in the Perl 5 source kit.
    
    Complete documentation for Perl, including FAQ lists, should be found on
    this system using "man perl" or "perldoc perl".  If you have access to the
    Internet, point your browser at http://www.perl.org/, the Perl Home Page.

### Mac OSX
At the OSX command line execute "perl -v".

    zsh:~% perl -v

    This is perl 5, version 34, subversion 0 (v5.34.0) built for x86_64-linux-gnu-thread-multi
    (with 60 registered patches, see perl -V for more detail)
    
    Copyright 1987-2021, Larry Wall
    
    Perl may be copied only under the terms of either the Artistic License or the
    GNU General Public License, which may be found in the Perl 5 source kit.
    
    Complete documentation for Perl, including FAQ lists, should be found on
    this system using "man perl" or "perldoc perl".  If you have access to the
    Internet, point your browser at http://www.perl.org/, the Perl Home Page.

### Windows
From the Windows command prompt execute "perl -v".

    C:\Users\username>perl -v                                                                                                                                        
    This is perl 5, version 32, subversion 1 (v5.32.1) built for MSWin32-x64-multi-thread                                                                                                                                                           
    Copyright 1987-2021, Larry Wall                                                                                                                                 
    Perl may be copied only under the terms of either the Artistic License or the   GNU General Public License, which 
    may be found in the Perl 5 source kit.                                                                                        
    Complete documentation for Perl, including FAQ lists, should be found on        this system using "man perl" or 
    "perldoc perl".  If you have access to the      Internet, point your browser at http://www.perl.org/, the Perl 
    Home Page.

There are a few Windows Perl distributions. But the preferred distribution is Strawberry Perl. You can check the path of the Perl executable by executing "where perl". Typically Strawberry Perl is installed in C:\Strawberry\perl.

    C:\Users\username>where perl
    C:\Strawberry\perl\bin\perl.exe 


## Installing Perl
### Linux
Most users will be installing Perl using the operating system's package management utility. The different distributions (Ubuntu, Rocky, Fedora, etc.) not only have different package management systems, but name their packages differently (similar, but different). To simplify the Finance::Quote installation the steps to install CPAN will be included.
#### CentOS/RHEL
#### Debian/Ubuntu - `apt` (`apt-get` on older releases) is the default package management system on Debian and Ubuntu systems.
* `apt update`
* `apt -y install perl perl-doc` - On Debian/Ubuntu the CPAN module and `cpan` utility is installed as part of the Perl package.

### Mac OSX
### Windows
You can download Strawberry Perl from https://strawberryperl.com/.

If you are a GnuCash user, their program "Install Online Price Retrieval for GnuCash" will install both Strawberry Perl and the Finance::Quote module. Installation of Perl, Finance::Quote, and all its dependencies may take more than 10 or 15 minutes.

If you are using Perl and Finance::Quote for other projects you will want to download the installer https://github.com/StrawberryPerl/Perl-Dist-Strawberry/releases/download/SP_53822_64bit/strawberry-perl-5.38.2.2-64bit.msi. Once it is downloaded, double-click on the file in Windows Explorer. You will need Administrator privileges to install Strawberry Perl.

The Strawberry Perl installation includes the CPAN module and utility. You can skip to the [Install Finance::Quote](#install-financequote) steps.

## Is CPAN Installed
CPAN is a tool that makes installing Perl modules easier. It will automatically retrieve and install any modules that are prerequisites to module that one is installing. 

## Installing CPAN

## Install Finance::Quote
Typically Finance::Quote is installed using CPAN (`cpan`) or CPANminus (`cpanm`) on the command line.
On a Linux or Mac system the executable should be in `/usr/bin`, and therefore in a user's or root's PATH.

    cpan Finance::Quote
    # or
    cpanm Finance::Quote

On MS Windows sytems with Strawberry Perl installed, the commands should be:

    C:\Strawberry\perl\bin\cpan Finance::Quote
    # or
    C:\Strawberry\perl\bin\cpanm Finance::Quote

Installation may take a while as dependencies are also installed, some of which require compiling C/C++ code.

### Linux Install Addendum

While many of the standard Linux distributions (Ubuntu, Debian, Rocky Linux, etc) will have Finance::Quote available in their software repositories, the versions are typically not the current F::Q release and will not work. However, one can save time by installing the repository version. Doing this will also install most, if not all, the dependencies. With the repository version install, use `cpan` or `cpanm` to update Finance::Quote to the current version.

On Ubuntu the package is `libfinance-quote-perl`.

On Rocky Linux, CentOS, and RHEL, the package is