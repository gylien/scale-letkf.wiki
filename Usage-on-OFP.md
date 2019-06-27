## Usage on Oakforest-PACS

### Compile SCALE

* **Set environment variables**
 ```ShellSession

 ```

* **Compile SCALE-RM**
 ```ShellSession
$ export SCALE_SYS=K
$ export AGGRESSIVE=T
$ cd scale/scale-rm/src
$ make  # 'make -j 8' for parallel compiling using 8 threads
 ```

It uses configuration files in `scale/sysdep/`.

See [SCALE users Guide](http://r-ccs-climate.riken.jp/scale/doc/scale_users_guide.v5.2.5.pdf) for more details.

### To compile SCALE-LETKF

* **Link or copy the configuration file**
 ```ShellSession
$ cd scale/letkf/scale
$ ln -s arch/configure.user.K configure.user  # Note the file name change
 ```

* **Compile all LETKF programs**
 ```ShellSession
$ make
 ```

Example configuration files are in `scale/letkf/scale/arch/`.