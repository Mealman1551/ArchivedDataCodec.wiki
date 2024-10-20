# How to install and use on Linux <img src="https://upload.wikimedia.org/wikipedia/commons/3/35/Tux.svg" alt="Linux" width="25"/>

# There are 2 installation methods:
1. [Terminal method](https://github.com/Mealman1551/ADC/wiki/Linux-installation/_edit#terminal-requires-python3)
2. [Windows setup using Wine](https://github.com/Mealman1551/ADC/wiki/Linux-installation/_edit#wine-installation)

***

# Terminal

## Step 1. Install Git:
    ```bash
    sudo apt install git

## Step 2. Clone the repository:
    ```bash
    git clone https://github.com/Mealman1551/adc.git
    ```
## Step 3. Navigate to the project directory:
    ```bash
    cd ~/adc/Linux-release
    ```
## Step 4. Admin rights:
    ```bash
    chmod +x adc1.1
    ```
## Step 5. Run the script:
    ```bash
    ./adc1.1
    ```
ADC Script Hash 256 should be: `F4B350056C23EE7624A7CEACC1050C3F76886B754D282923578CBEE1E88E941A`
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