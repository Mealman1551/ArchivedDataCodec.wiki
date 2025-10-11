# How to install and use on Linux <img src="https://upload.wikimedia.org/wikipedia/commons/3/35/Tux.svg" alt="Linux" width="25"/>

## Requirements
- A Modern Linux distro with at least glibc 2.31


# Installation

---
## Tarball

1. Donwload the tarball

You can download the tarball here: [Download](https://gitlab.com/adc-project/tars/-/raw/main/adc.tar.xz?inline=false)

2. Unpack the tarball

3. run `install.sh`

4. type
```bash
adc
```
in the terminal to use ADC

---

ADC Portable tarball: [Download](https://gitlab.com/adc-project/adclinux/-/raw/main/bin.tar.xz?ref_type=heads&inline=false)

## Command

Dependencies:
1. Wget
2. xz-utils

```bash
mkdir -p ~/adc-temp \
  && cd ~/adc-temp \
  && wget -O adc.tar.xz "https://gitlab.com/adc-project/tars/-/raw/main/adc.tar.xz?inline=false" \
  && tar -xJf adc.tar.xz \
  && sudo ./install.sh \
  && cd ~ \
  && rm -rf ~/adc-temp

```



---
## Legacy:

> [!Note]
> The Git clone way is being phased out on october 17 2025, the legacy tarball (ADC Portable) is still downloadable.

ADC Portable tarball: [Download](https://gitlab.com/adc-project/adclinux/-/raw/main/bin.tar.xz?ref_type=heads&inline=false)


if you prefer Git(phased out):

1. Install Git:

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
  <summary>SLE & openSUSE</summary>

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
 
 

2. Clone the repository:
    ```bash
    git clone https://gitlab.com/adc-project/adclinux.git
    ```
3. Navigate to the project directory:
    ```bash
    cd ~/adclinux
    ```
4. Extract the binary and dependecies:
    ```bash
    tar xf bin.tar.xz
    ```
<!-- 5. Make it executable:
    ```
    chmod +x adc.bin
    ```-->

5. Run the script:
    ```bash
    ./adc.bin
    ```



## Remove ADC

You can remove ADC by deleting the git repo or running `remove.sh`

or via command

```bash
wget -qO- "https://gitlab.com/adc-project/bash/-/raw/main/remove.sh" | bash
```


###### &copy; 2025 Mealman1551