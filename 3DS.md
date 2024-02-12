```bash
sudo apt update && sudo apt install -y
sudo apt install binutils-mips-linux-gnu bsdmainutils build-essential libaudiofile-dev pkg-config python3 wget unzip zlib1g-dev -y
```
```bash
wget https://apt.devkitpro.org/install-devkitpro-pacman
chmod +x ./install-devkitpro-pacman
sudo ./install-devkitpro-pacman
```

```bash
sudo dkp-pacman -Syu 3ds-dev --noconfirm
```

```bash
wget https://github.com/3DSGuy/Project_CTR/releases/download/makerom-v0.17/makerom-v0.17-ubuntu_x86_64.zip -O makerom.zip && echo 976c17a78617e157083a8e342836d35c47a45940f9d0209ee8fd210a81ba7bc0  makerom.zip | sha256sum --check && sudo unzip -d /opt/devkitpro/tools/bin/ makerom.zip && sudo chmod +x /opt/devkitpro/tools/bin/makerom
```

```bash
git clone https://github.com/mkst/sm64-port.git
```
`cp /mnt/c/temp/baserom.us.z64 ./`
```bash
export PATH="/opt/devkitpro/tools/bin/:~/sm64-port/tools:${PATH}"
export DEVKITPRO=/opt/devkitpro
export DEVKITARM=/opt/devkitpro/devkitARM
export DEVKITPPC=/opt/devkitpro/devkitPPC
```
```bash
make -j4 cia
```