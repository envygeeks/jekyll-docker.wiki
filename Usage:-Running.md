It should be relatively easy to run Jekyll Docker as long as you have Docker of some kind installed (be it Native-Beta for non-Linux platforms, Native on Linux or via Docker-Machine/Boot2Docker).  By default ***if you do not provide a command then it will default to `jekyll --help`.***

## On Native Docker

```sh
docker run --rm --label=jekyll --volume=$(pwd):/srv/jekyll \
  -it -p 127.0.0.1:4000:4000 jekyll/jekyll jekyll serve
```

## On Docker-Machine / Docker-Toolbox

```sh
docker run --rm --label=jekyll --volume=$(pwd):/srv/jekyll \
  -it -p $(docker-machine ip `docker-machine active`):4000:4000 \
    jekyll/jekyll jekyll serve
```

## Caveats

* If you are on Windows or OS X using Docker-Machine or Boot2Docker you will need to `--force_polling` or send the environment variable `POLLING=true` because there is no built-in support for NTFS/HFS notify events to inotify and the verse, you'll be on two different file systems so only the basic API's are implemented. ***This also applies to docker-machine which either uses boot2docker or is like-it.***