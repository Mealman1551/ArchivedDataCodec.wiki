# How to install and use on Linux <img src="https://upload.wikimedia.org/wikipedia/commons/3/35/Tux.svg" alt="Linux" width="25"/>

# There are 3 installation methods:
1. [Linux executable](https://github.com/Mealman1551/ADC/wiki/Linux-installation/_edit#linux-executable)
2. [Terminal method (requires Python3)](https://github.com/Mealman1551/ADC/wiki/Linux-installation/_edit#terminal-requires-python3)
3. [Windows setup using Wine](https://github.com/Mealman1551/ADC/wiki/Linux-installation/_edit#wine-installation)

***

# Linux executable

## Step 1: Download the executable from here: [Direct Download](https://github.com/Mealman1551/ADC/raw/refs/heads/main/exec/adc1.1)

## Step 2: Make sure the file is runned on this way:
    chmod +x ./adc1.1

## Step 3: Right click the file and select "Run as program"

### Hash 256 must be: `f4b350056c23ee7624a7ceacc1050c3f76886b754d282923578cbee1e88e941a`

***

# Terminal (Requires Python3)

## Step 1: Install Git:
    sudo apt install git

## Step 2. Clone the repository:
    git clone https://github.com/Mealman1551/adc.git

## Step 3. Navigate to the project directory:
    cd ~/adc/Linux-release

## Step 4. Run the script:
    python3 "adc1.1.py"

***

# Wine installation

## Step 1: Install the Setup.exe: [Setup.exe](https://github.com/Mealman1551/ADC/releases/tag/ADC_Archiver_v1.1.0)

## Step 2: Update all packages
    sudo apt update

## Step 3: Install Wine64
    sudo apt install wine64

## Step 4: Install Wine32
    sudo apt install wine32

## Step 5: Wine {path to the ADC Archiver setup.exe}

***

###  _**Now you are using ADC Archiver!**_