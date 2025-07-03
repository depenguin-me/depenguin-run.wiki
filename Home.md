Welcome to the wiki page for the depenguin.me install script!

This is the documentation home for multiple repositories of this organisation.

* [depenguin.me run script](https://github.com/depenguin-me/depenguin-run)
* [custom mfsBSD ISO to install FreeBSD-14.3](https://github.com/depenguin-me/depenguin-builder)
* [ansible playbook to install from rescue system](https://github.com/depenguin-me/depenguinme-ansible)

## Suggested Goals
Create a viable solution for professional applications, to install an operating system, via short shell command.

At this stage it means installing FreeBSD-14.3 via a dedicated server rescue system, by using qemu to load a custom mfsBSD installer.

## Contributing
Contributions are welcome.

If you want to make changes to the depenguin.me script, to improve support for more server platforms, please open a pull request for the [depenguin-run repo](https://github.com/depenguin-me/depenguin-run/).

If you want to provide more options to a user once the script has run (and user logged into mfsbsd via ssh on port 1022) then please open a pull request for the [depenguin-builder repo](https://github.com/depenguin-me/depenguin-builder).

## Pull Request Approval Process
Updates to supported servers list need only a single maintainer to sign off. 

Changes to [depenguin-builder repo](https://github.com/depenguin-me/depenguin-builder) or the [depenguin-run repo](https://github.com/depenguin-me/depenguin-run/) need to be tested as per QA process on the project wiki, and sign off is preferably required from a minimum of two maintainers. Issues must be checked for relevance, along with other pull requests.

Testing of images must be done completely, that is, full install test with the QA release for the PR, then full install test once a production image is live. 

When issues have cropped up, someone cut corners and didn't do the testing.

Changes to [depenguinme-ansible](https://github.com/depenguin-me/depenguinme-ansible) need to be tested and signed off by at least one maintainer.

## Depenguin.me style guide

### Inline quoting
This is an `inline quote`.

Source:

    This is an `inline quote`.

### Regular blockquoting
This is regular text.

    This is quoted text with 4 spaces
    This is quoted text with 4 spaces on another line
    This is quoted text with 4 spaces on another

Source:

    This is regular text.

        This is quoted text with 4 spaces
        This is quoted text with 4 spaces on another line
        This is quoted text with 4 spaces on another

### File Format Quirks
* New lines at end of file: https://thoughtbot.com/blog/no-newline-at-end-of-file

### Shell script execution
Shell scripts
* without arguments/flags should run default parameters, or output help text.
* with incorrect arguments/flags should output help text

SSH authentication, ports, keys
* should be configured in `~/.ssh/config` for a host, not the script
* a script should refer to an SSH host or path only

### Shellscript Style Guides
* https://google.github.io/styleguide/shellguide.html
* https://docs.freebsd.org/en/articles/rc-scripting/