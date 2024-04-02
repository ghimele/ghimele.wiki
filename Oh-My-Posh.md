# Oh My Posh

Oh My Posh is a custom prompt engine for any shell that has the ability to adjust the prompt string with a function or variable.

This guide explains how to configure my personalization of Oh My Posh.

Check the [Oh My Posh website https://ohmyposh.dev/](https://ohmyposh.dev/) for more information.

# Installation

## Install the latest version of the software
Install the latest version for your system by running the following command:

    curl -s https://ohmyposh.dev/install.sh | sudo bash -s

Change the permission to oh-my-posh folder

    sudo chmod +x /usr/local/bin/oh-my-posh

## Install the CascadiaCode font 

    sudo /usr/local/bin/oh-my-posh font install CascadiaCode

## Download the ghimele theme

    curl -s https://raw.githubusercontent.com/ghimele/shell-config/main/oh-my-posh-theme/ghimele.omp.json > ghimele.omp.json

## Update the bash prompt

    echo " " >> ./.bash_profile
    echo 'eval "$(oh-my-posh init bash --config ./ghimele.omp.json)"' >> ./.bash_profile


## 📝 Note

>Iniside the [Shell config repo](https://github.com/ghimele/shell-config/tree/main) there are scripts created for different shells 