gitlab container registry? ==?

> **solved**:

> only through project entry in the gitlab repo:
> https://gitlab.com/pflegende/dockerexploration-subproject2github/container_registry
> container registry "inner" help akak **user guide**: https://gitlab.com/help/user/packages/container_registry/index


https://gitlab.com/gitlab-org/container-registry

but not available (only "trial", also with login):

https://about.gitlab.com/blog/2016/05/23/gitlab-container-registry/

Why?

max be "upgrade in gitLab" (this was in the intro)

https://docs.gitlab.com/ee/user/packages/container_registry/index.html

***

### pull

https://help.github.com/en/packages/using-github-packages-with-your-projects-ecosystem/configuring-docker-for-use-with-github-packages

Installing a package

You can use the docker pull command to install a docker image from GitHub Packages, replacing OWNER with the name of the user or organization account that owns the repository, REPOSITORY with the name of the repository containing your project, IMAGE_NAME with name of the package or image, TAG_NAME with tag for the image you want to install. Because upper case letters aren't supported, you must use lowercase letters for the repository owner even if the GitHub user or organization name contains uppercase letters.

`$ docker pull docker.pkg.github.com/OWNER/REPOSITORY/IMAGE_NAME:TAG_NAME`

Note: You must pull the image using IMAGE_NAME:VERSION and not using IMAGE_NAME:SHA.

->

https://help.github.com/en/packages/using-github-packages-with-your-projects-ecosystem

docker:
https://help.github.com/en/packages/using-github-packages-with-your-projects-ecosystem/configuring-docker-for-use-with-github-packages

### howto for container file ; NOT image ???


***

https://help.github.com/en/packages/using-github-packages-with-your-projects-ecosystem/configuring-docker-for-use-with-github-packages#publishing-a-package

Using the Docker image ID, tag the docker image, replacing OWNER with the name of the user or organization account that owns the repository, REPOSITORY with the name of the repository containing your project, IMAGE_NAME with name of the package or image, and VERSION with package version at build time.

$ docker tag IMAGE_ID docker.pkg.github.com/OWNER/REPOSITORY/IMAGE_NAME:VERSION

If you haven't already built a docker image for the package, build the image, replacing OWNER with the name of the user or organization account that owns the repository, REPOSITORY with the name of the repository containing your project, IMAGE_NAME with name of the package or image, VERSION with package version at build time, and PATH to the image if it isn't in the current working directory.

$ docker build -t docker.pkg.github.com/OWNER/REPOSITORY/IMAGE_NAME:VERSION PATH

Publish the image to GitHub Packages.

$ docker push docker.pkg.github.com/OWNER/REPOSITORY/IMAGE_NAME:VERSION