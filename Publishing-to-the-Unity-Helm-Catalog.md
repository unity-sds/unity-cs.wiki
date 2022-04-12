# Introduction

To use the helm chart in a non development environment the helm chart needs to be published to our Unity Helm repository. This ensures that it will be available for others and also for our core Terraform deployment functionality. The Helm repository is a web service that maintains the current versions of each Helm chart.

# Adding your Chart to the Repository

To add the Chart to the repository is very simple. First fork or clone the following repository:

https://github.com/unity-sds/unity-helm-repository

Then copy your Chart folder into the charts directory within this repository. Next submit a Pull Request on a development branch into the main branch of the repository with your chart located within the charts folder. 

Once this PR has been approved it will then trigger a build of the chart repository and make the chart available publicly. 

For verification you should then see your chart available on in the index.yaml file here: https://github.com/unity-sds/unity-helm-repository/blob/gh-pages/index.yaml