If you provide a `.apk` file inside of your root we will detect it and install those dependencies inside of the image for you and attempt to be smart about running it all the time, in that we `diff` the `Gemfile` and if `diff` says there is a difference we will install and if there is no difference we will not install them unless there is a `gem` or `bundle` error, and if there is then we will try to install common dependencies plus what's inside of your `.apk` file before trying to install gems again.  You can search for and see all the packages that Alpine Linux currently supports at https://pkgs.alpinelinux.org.

## `.apk` file format.

The format for the `.apk` file is one package per line.  So if you wish to install say "openssh" you would have a `.apk` file that looks like:

```text
openssh
```