# How to install and use on Linux <img src="https://upload.wikimedia.org/wikipedia/commons/3/35/Tux.svg" alt="Linux" width="25"/>

## Requirements
- A Linux distro
- Python3
- Tkinter

# There are 2 installation methods:
1. [Terminal method](https://github.com/Mealman1551/ADC/wiki/Linux-installation/_edit#terminal-requires-python3)
2. [Windows setup using Wine](https://github.com/Mealman1551/ADC/wiki/Linux-installation/_edit#wine-installation)

***

# Terminal

## Step 1. Install Git:

<details>
  <summary>Debian (Ubuntu, Mint etc.)</summary>

  ```bash
  sudo apt update
  sudo apt install git
  ```
</details>

<details>
  <summary>Fedora</summary>

  ```bash
  sudo dnf install git
  ```
</details>

<details>
  <summary>CentOS (RHEL)</summary>

  ```bash
  sudo yum install git
  ```

  **for CentOS 8+ en RHEL 8+ (with dnf):**
  ```bash
  sudo dnf install git
  ```
</details>

<details>
  <summary>openSUSE</summary>

  ```bash
  sudo zypper install git
  ```
</details>

<details>
  <summary>Arch Linux</summary>

  ```bash
  sudo pacman -S git
  ```
</details>

<details>
  <summary>Alpine Linux</summary>

  ```bash
  sudo apk add git
  ```
</details>

<details>
  <summary>Gentoo</summary>

  ```bash
  sudo emerge --ask dev-vcs/git
  ```
</details>

<details>
  <summary>Void Linux</summary>

  ```bash
  sudo xbps-install -S git
  ```
  </details>

  <details>
  <summary>Snap</summary>

  ```bash
  sudo snap install git --classic
  ```
  </details>

 <details>
  <summary>Flatpak</summary>

  ```bash
  sudo flatpak install flathub com.git.Git
  ```
  </details>
 
 

## Step 2. Clone the repository:

    git clone https://github.com/Mealman1551/adc.git

## Step 3. Navigate to the project directory:

    cd ~/adc/Linux-release

## Step 4. Admin rights:

    chmod +x adc1.1

## Step 5. Run the script:

    ./adc1.1

ADC Script Hash 256 should be: `F4B350056C23EE7624A7CEACC1050C3F76886B754D282923578CBEE1E88E941A`
***

# Wine installation

## Step 1: Install the Setup.exe: [Setup.exe](https://github.com/Mealman1551/ADC/releases/tag/ADC_Archiver_v1.1.0)

## Step 2: Update all packages
    sudo {distro install command} update

## Step 3: Install Wine64
    sudo apt install wine64

## Step 4: Install Wine32
    sudo apt install wine32

## Step 5: Wine {path to the ADC Archiver setup.exe}

***

###  _**Now you are using ADC Archiver!**_