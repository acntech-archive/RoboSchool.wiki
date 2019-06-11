#Welcome to the RoboSchool wiki!

## Learning material

### Tutorial for Docker

This tutorial covers all material used in this repo
https://docker-curriculum.com/

### RL school

Github to RL school with learning material and docker environment for development
https://github.com/yandexdataschool/Practical_RL


## Rules for development in this project:

The development folder structure is based on the cookiecutter structure:
https://drivendata.github.io/cookiecutter-data-science/

### Data is immutable: 
Don't ever manipulate or manually change the raw data. The raw data should be included in the .gitignore file since it does not require source control.

### Notebooks are for exploration and communication
Jupyter notebooks shouldbe used for quick experimentation and exploration, making show-cases or communicating experience, tutorials or similar. This is because notebooks are challenging for source control.

### Develop in the environment
To be able to reproduce the results across several developers the computational environment has to be consistent. Docker is setup for this purpose.

More info