# Finance::Quote Installation

Since Finance::Quote is a Perl module, before it can be installed the system must have Perl and a few related Perl tools installed.

## Is Perl Installed
Follow the steps for your operating system below to check if Perl is installed. If Perl is installed skip to [Is CPAN Installed](#is-cpan-installed) checking if CPAN is installed.

### Linux
### Mac OSX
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

