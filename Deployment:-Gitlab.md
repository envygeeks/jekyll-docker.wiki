Jekyll Docker includes a builder repo with a set of tags that all provide extra stuff like: `bash`, `openssh-client`, `rsync`, and `lftp`.  As well, it excludes some unnecessary stuff like `nginx`.

## `.gitlab-ci.yml`

```yaml
image: jekyll/builder:latest
build and deploy:
  tags:
    - docker
  
  script:
    - jekyll build --destination /tmp/build
    - htmlproof /tmp/build --empty-alt-ignore
    - LFTP_REMOTE_PATH=builds/$(basename $CI_PROJECT_DIR)/${CI_BUILD_REF_NAME//[!a-zA-Z0-9-]/}
    - LFTP_REMOTE_PATH=${LFTP_REMOTE_PATH,,} lftp $LFTP_CONNECT_URL -e "set sftp:auto-confirm yes
    - mirror -R --delete /tmp/build $LFTP_REMOTE_PATH
    - bye
```

Don't forgot to configure Secret Variable `LFTP_CONNECT_URL` in your project settings like this: `sftp://user:password@ftp.example.com` You can also use other protocols supported by `lftp`, or use other tools like `rsync` (which supports SSH.)
