There are a few steps to the release process currently (which may be automated down the line)

1. Edit the `VERSION` file.
1. Edit `packaging/deb/changelog` and add a new entry for the next release (see the [debian packaging guide](https://www.debian.org/doc/manuals/maint-guide/dreq.en.html#changelog) for details).
2. Edit `packaging/rpm/poplog.spec` using a text editor to update the `Version` field and also add the changelog into the `%changelog` (see the [rpm packaging guide](https://docs.fedoraproject.org/en-US/Fedora_Draft_Documentation/0.1/html/Packagers_Guide/sect-Packagers_Guide-Creating_a_Basic_Spec_File.html) for details).
3. Run `make github-release`.