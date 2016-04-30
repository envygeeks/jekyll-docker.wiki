Jekyll Docker has a whole host of helpers to help you work whatever way you might like.  By default it will globally install any gems it can unless it detects `git` or `path` (paths must be mounted by you, we can't mount them for you.)

- Use `$BUNDLE_ARGS` to send args to your Bundler...
- `bundle update/install/clean/cache` will force Bundler.
- Use `$FORCE_BUNDLE` to force the image to use Bundler 100% of the time.
- Use `$FORCE_CACHE` to force Bundler to cache to vendor/bundle.

***The detection of `BUNDLE_ARGS`, `FORCE_BUNDLER`, and `FORCE_CACHE` will force us to use Bundler 100% of the time instead of system gems.  This will significantly speed up your installs/builds.***