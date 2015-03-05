To add custom `gem`'s to your `jekyll` `docker` image you can either use `bundle`r system install (through `sudo` -- `bundle` will handle this automatically) or you can `gem install`... alternatively you can just fork the image into your own image.

## Bundler System Install

```sh
docker run --name jekyll -p 127.0.0.1:4000:4000 \
  -v $(pwd):/srv/jekyll -dt jekyll/jekyll:ubuntu-stable
docker exec jekyll bundle install --system
docker exec jekyll jekyll s
```

## Gem Install

```sh
docker run --name jekyll -p 127.0.0.1:4000:4000 \
  -v $(pwd):/srv/jekyll -dt jekyll/jekyll:ubuntu-stable
docker exec jekyll sudo -u root gem install <mygem>
docker exec jekyll s
```

## Using a custom (forked) image.

***Dockerfile***
```dockerfile
FROM jekyll/jekyll:ubuntu-stable
RUN gem install <mygem> && \
  rm -rf /opt/jekyll/lib/ruby/gems/2.2.0/cache/* && \
  gem clean
```