## remove driver

some cases, driver is already installed but not work properly.  
maybe there are multiple driver in ubuntu, this case remove installed driver all.  

```shell
sudo apt purge nvidia-*
# my case, remove lib together
sudo apt purge libnvidia-*

# autoremove
sudo apt autoremove
```

## install gpu

```shell
# check device list first, device is attached or not
sudo lshw -C display

# use `ubuntu-drivers` command
# devices and recommended driver list
sudo ubuntu-drivers devices
# auto install
sudo ubuntu-drivers autoinstall

# check driver is installed
sudo nvidia-smi
```

### Read more

- tistory [CUDA-ERROR-nvidia-smi-has-failed-because-it-couldnt-communicate-with-the-nvidia-driver](https://rain-bow.tistory.com/entry/CUDA-ERROR-nvidia-smi-has-failed-because-it-couldnt-communicate-with-the-nvidia-driver)
- stack exchange[how-to-list-all-installed-packages](https://askubuntu.com/questions/17823/how-to-list-all-installed-packages?newreg=34f1ceb5b18b4eeb8c1fdd396d0b0a8c)
- murhabazi [install-nvidia-driver](https://www.murhabazi.com/install-nvidia-driver)
- gist [install_nvidia_driver](https://gist.github.com/espoirMur/65cec3d67e0a96e270860c9c276ab9fa)