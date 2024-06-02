# Build/Deploy Documentation
## Clone
First, the project needs to be downloaded to your local machine. You can clone the repository from [Github](https://github.com/amosproj/amos2024ss06-health-ai-framework) either by using an HTTPS or SSH link.

### HTTPS Link
```bash
git clone https://github.com/amosproj/amos2024ss06-health-ai-framework.git
```


### SSH Link
```bash
git clone git@github.com:amosproj/amos2024ss06-health-ai-framework.git
```

## Build Process
Our project uses [Python 3.10](https://www.python.org/downloads/) as a prerequisite.
Because we use python, there is no building. We utilise the package and dependency
manager called [PDM](https://pdm-project.org/en/latest/). To install the manager, create a virtual environment and download the needed dependencies, you can use the following commands:

```bash
# Install pdm 
pip install pdm
# Install the dependencies in a virtual environment
pdm install
```

All project dependencies are stored in a file [pyproject.toml](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/). The file also describes which particular versions of each library are used.
Our [toml file](https://github.com/amosproj/amos2024ss06-health-ai-framework/blob/main/pyproject.toml) also defines scripts that can be run with [PDM](https://pdm-project.org/en/latest/). More detailed information about different components can be found in the design documentation. For example you can run the config and orchestrator components with: 

```bash
pdm build-config
pdm run-orchestrator
```

## Deploy
After [cloning](#clone) the repository, if you want to run the project in a container instead of on your local machine, you can set it up  with the container tool [Singularity](https://apptainer.org/) (now called Apptainer).

```bash
# Build the Singularity container
singularity build Apptainer.sif Apptainer.def
# Opens a shell within the container to interact with its environment
singularity shell Apptainer.sif
```

In the shell, run the build commands from the previous section about [building](#build-process).
