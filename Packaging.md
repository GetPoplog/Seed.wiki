# DEBs
DEBs are built for Ubuntu and Debian. The packaging files are located in `packaging/deb/`.


# RPMs
RPMs are built for CentOS, RHEL, Fedora, and OpenSUSE. The packaging file is located in `packaging/rpm/poplog.spec.tmpl`, this is first run through a preprocessor to inject the current version number before being used to build an RPM.

## Further info
* [DEB required files](https://www.debian.org/doc/manuals/maint-guide/dreq.en.html)
* [RPM packaging guide](https://rpm-packaging-guide.github.io/) (check this out if you're not familiar with building RPMs)
* [RPM Guide: An introduction to package management](https://jfearn.fedorapeople.org/en-US/RPM/4/html/RPM_Guide/index.html) (another comprehensive guide on packaging for RPM)
* [RPM macro syntax](https://docs.fedoraproject.org/en-US/Fedora_Draft_Documentation/0.1/html-single/RPM_Guide/index.html) (Fedora's RPM guide has quite good info on different macros)
* [RPM dist macros for RHEL/CentOS/Fedora](https://docs.fedoraproject.org/en-US/packaging-guidelines/DistTag/) (macros for conditioning on distribution version)
* [RPM dist macros for OpenSUSE](https://en.opensuse.org/openSUSE:Build_Service_cross_distribution_howto#Detect_a_distribution_flavor_for_special_code) (macros for conditioning on distribution version)

# Open Build System

The Open Build System (OBS) is used to build `.rpm` and `.deb` poplog packages for a variety of distributions. After these have been built, OBS also hosts them for users to download via a repository server.

For users, check out the [instructions for installing from a repo](https://software.opensuse.org/download.html?project=home:willprice&package=poplog).

For developers, check out the [repo](https://build.opensuse.org/package/show/home:willprice/poplog).


## Further info
- [OBS manual](https://openbuildservice.org/help/manuals/obs-user-guide/) (a good starting point)
- [OBS wiki pages](https://en.opensuse.org/Category:Build_Service) (a list of many wiki pages for OBS related things)
- [OBS wiki: Debian build info](https://en.opensuse.org/openSUSE:Build_Service_Debian_builds) (info on how OBS builds deb packages)
- [OBS wiki: AppImage build info](https://en.opensuse.org/openSUSE:Build_Service_AppImage_builds) (info on how to build AppImages on OBS)
- [OBS source code](https://github.com/openSUSE/obs-build) (if you need to see exactly what OBS is doing)
- [AppImage docs: building on OBS](https://docs.appimage.org/packaging-guide/hosted-services/opensuse-build-service.html) and [Build Service AppImage Builds](https://en.opensuse.org/openSUSE:Build_Service_AppImage_builds)