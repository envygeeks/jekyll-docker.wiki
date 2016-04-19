# Gemfiles and Gem Installation

If you provide a `Gemfile` and that `Gemfile` has a `Git(hub)` dependency we can quickly detect with a Regexp we will default to installing with `bundler` (already provided,) so that we do not break anything that you are trying to accomplish. Otherwise we will do a global install on your behalf (via `gem -g`) so all commands work as normal without `bundle`.  When we install gems we first try to install without any system dependencies assuming you have a few pure Ruby Jekyll gems and then if that fails we will go through and do an `apk` install dependencies for you and try again and if that all fails we will try one last time just to make sure there wasn't an IO error.

# Bundler CLI arguments

Upstream `envygeeks/docker` supports arguments for `bundler` through `BUNDLE_ARGS` and you can also continue to use any normal `bundle` environment variables (such as `BUNDLE_WITHOUT`.) The `BUNDLE_ARGS` environment variable is attached to and treated just like any other arguments so you would do `BUNDLE_ARGS=--stuff`.