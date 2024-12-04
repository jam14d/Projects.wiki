# Setting Up Cellpose on Ubuntu 18.04 with Python 3.6
This guide walks you through setting up Cellpose using Python 3.6 on Ubuntu 18.04.

## Prerequisites
Ubuntu 18.04 with Python 3.6 installed (default for this version of Ubuntu).
Administrator (sudo) access.

# Step 1: Update System Packages
Ensure your system is up to date to avoid compatibility issues:

<br>`sudo apt update`</br>
<br>`sudo apt upgrade`</br>

# Step 2: Install python3-venv and pip
Install the necessary tools for creating and managing Python virtual environments:


`sudo apt install python3-venv python3-pip`

## Verify the installation:


`python3 --version`
<br>`pip3 --version`</br>

# Step 3: Create a Virtual Environment
A virtual environment helps isolate dependencies for your project.

## Create the virtual environment:

`python3 -m venv cellpose_env`

## Activate the virtual environment:


`source cellpose_env/bin/activate`

When activated, your terminal prompt should display the name of the virtual environment (e.g., (cellpose_env)).

# Step 4: Upgrade Pip
Upgrade pip within the virtual environment to ensure you can install the latest packages:


`pip install --upgrade pip`

# Step 5: Install Cellpose
Install the Cellpose package:


`pip install cellpose`

# Step 6: Verify Installation
To confirm that Cellpose is installed correctly, run:


`cellpose --help`

If the command outputs usage instructions for Cellpose, the installation was successful.

# Notes
Reactivating the Virtual Environment:
Each time you want to use Cellpose, activate the environment:


`source cellpose_env/bin/activate`

## Exiting the Virtual Environment:
When done, deactivate the environment:

`deactivate`
