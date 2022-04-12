To use the helm chart in a non development environment the helm chart needs to be published to our Unity helm repository.

To do that fork or clone the following repository:

https://github.com/unity-sds/unity-helm-repository

Next submit a Pull Request on a development branch into the main branch of the repository with your chart located within the charts folder. Once this PR has been approved it will then trigger a build of the chart repository and make the chart available publicly. For verification you should then see your chart available on in the index.yaml file here: https://github.com/unity-sds/unity-helm-repository/blob/gh-pages/index.yaml