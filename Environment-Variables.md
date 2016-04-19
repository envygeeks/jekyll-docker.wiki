Currently Jekyll Docker supports many different environment variables.  These are as follows:

* `$FORCE_APK_INSTALL` - Force install `.apk` 100% of the time.
* `$BUNDLE_CACHE` - Cache and install to the vendor/bundle folder.
* `$POLLING` - Force polling with `--force_polling`.
* `$VERBOSE` - Enable `jekyll` `--verbose`.

## Custom Environment Variables

You can send your own custom environment variables to Jekyll Docker (for say a plugin or otherwise) with the `--env` or `-e` flag.  An example of this would be: `docker run --rm --env=VAR=val -it jekyll/docker:latest`