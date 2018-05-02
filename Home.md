## Creating a new Miniconda tarball
This uses bzip2 compression.
```shell
tar -cjf miniconda-distro.tar.gz -C /opt/tools/miniconda3/ .
```

Unzipping:
```shell
sudo tar -xjC $install_dir -f miniconda-distro.tar.gz 
```