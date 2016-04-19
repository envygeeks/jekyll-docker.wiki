# Jekyll Docker Images

Jekyll Docker is a full featured Alpine based Docker image that provides an isolated Jekyll instance with the latest version of Jekyll and a bunch of nice stuff to make your life easier when working with Jekyll in both production and development.

The `jekyll/jekyll:pages`, and `jekyll/builder:pages` tags try to be as close to Github pages as possible, without changing much, there might be some differences and if there are please do file a ticket and they will be corrected if possible... remember not all things can be corrected because sometimes it will just diverge way too much.

## Building Our Images

You can build our images or any specific tag of an image with `bundle exec docker-template build` or `bundle exec docker-template build repo:tag`, yes it's that simple to build our images even if it looks complicated it's not.

## Contributing

* Fork the current repo; `bundle install`
* `opts.yml` and `repos/*/opts.yml` holds the version, gems and most everything.
* If you are updating to the latest version of Jekyll, the version tables at the top.
* Build all the tags with `bundle exec docker-template build jekyll` or tag `docker-template build repo:tag`
* Ensure that your intended changes work as they're supposed to and `docker-template build`
* Ship a pull request if you wish to have it reviewed for all users!

[pygments.rb]: https://github.com/tmm1/pygments.rb
[jekyll-sitemap]: https://github.com/jekyll/jekyll-sitemap
[jekyll-coffeescript]: https://github.com/jekyll/jekyll-coffeescript
[jekyll-sass-converter]: https://github.com/jekyll/jekyll-sass-converter
[jekyll-redirect-from]: https://github.com/jekyll/jekyll-redirect-from
[jekyll-mentions]: https://github.com/jekyll/jekyll-mentions
[jekyll-compose]: https://github.com/jekyll/jekyll-compose
[jekyll-feed]: https://github.com/jekyll/jekyll-feed
[rdiscount]: https://github.com/davidfstr/rdiscount
[redcarpet]: https://github.com/vmg/redcarpet
[kramdown]: https://github.com/gettalong/kramdown
[jemoji]: https://github.com/jekyll/jemoji
[redcloth]: https://github.com/jgarber/redcloth
[maruku]: https://github.com/bhollis/maruku
[html-proofer]: https://github.com/gjtorikian/html-proofer