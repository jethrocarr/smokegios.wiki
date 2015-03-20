# Installation

Installation is very simple and there are packages available for some distributions.


# Requirements

Smokegios requires the following non-standard Perl Modules:

1. [Nagios-Object](http://search.cpan.org/dist/Nagios-Object/)
2. [Log-Log4Perl](http://search.cpan.org/~mschilli/Log-Log4perl/)

Obviously Nagios & Smokeping are also required. ;-)


# Install from Tarball

Release Tarballs should be stable, open issues around any bugs found in them.

1. [Download an appropriate release from here](../../downloads/).
2. Unpack source
3. Follow instructions in doc/README.


# Install from RPM

Smokegios is packaged for RHEL/CentOS 5 & 6, you can download packages from the Amberdms/Jethro Carr repositories at http://repos.jethrocarr.com

You will need to enable the following repositories:

* amberdms-os
* amberdms-custom

Note that these repositories contain a number of RPMS including smokeping, nagios and many other programs - take care when enabling to make sure they do not clash with any other packages you have developed/installed.

You can do smart stuff like use includepkgs if you want to only obtain specific RPMs from my repos - however anything in amberdms-os, shouldn't clash with stock RHEL/CentOS packages.


# Install from Git
Git isn't normally broken, but there's no promises if checking out from trunk.

These are instructions on accessing the Smokegios [Git repository here](../../source/help/).


# Configure Smokeping 

Configure Smokeping as appropriate for your organisation. You need to set where smokegios will generate it's configuration output, by making sure the start and end comment lines are in the Targets definition section. 

For example:
<pre>
*** Targets ***

probe = FPing

menu = Top
title = Smokeping Monitoring
remark = Network performance and latency monitoring system for Jethro Carr's network.

### Smokegios Start ###
### Smokegios End ###
</pre>

Anything between the Smokegios headers will be replaced automatically, however no other parts of the file will be manipulated.