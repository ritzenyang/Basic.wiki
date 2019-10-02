### vituralBox 虛擬64-bit Debian (Linux)
* 安裝[VirtualBox](https://www.virtualbox.org/) 
* 下載 Debian 10 Buster [Server X64](https://www.osboxes.org/debian/) image Size: 352MB. 
  ```
  Username: osboxes
  Password: osboxes.org
  Root Account Password: osboxes.org
  ```
* 登入後做以下修改 
  * `passwd`
  * `vi /etc/ssh/sshd_config` 更改 `PermitRootLogin YES` 打開ROOT遠端登入
  * `vi /etc/apt/sources.list` 在所有 `deb cdrom` 的第一行加 `#`來關閉APT會從CD更新. 更多設定可參考[apt.html](https://debian-handbook.info/browse/zh-TW/stable/apt.html#id-1.9.10.7)
  * 執行 `atp update`
  * 按照 [Toolchain#64-bit-debian-linux](https://github.com/esp8266/esp8266-wiki/wiki/Toolchain#64-bit-debian-linux) 執行`apt-get install`失敗 , libc6-dev-amd64無法安裝.  網路上有在討論64bit OS直接安裝 `libc6-dev` 就好. 所以我改為 執行 `apt-get install git autoconf build-essential gperf bison flex texinfo libtool libncurses5-dev wget gawk libc6-dev python-serial libexpat-dev`
  
  

### 純WINDOWS
1. 安裝PYTHON 2.7.16 32bit [PYTHON 2.7.16 release](https://www.python.org/downloads/release/python-2716/) 到 `c:\Python27`
1. 安裝PIP [Python-&-pip-Windows-installation](https://github.com/BurntSushi/nfldb/wiki/Python-&-pip-Windows-installation)
  1. 搜尋 `環境變數` 或 `Environment Variables`
  1. 在**系統變數** 內 **新增** 變數名稱:PYTHON_HOME  變數值: `c:\Python27`.
  1. 在**系統變數** 內 **編輯** 變數: `Path` 在後面加入`;%PYTHON_HOME%\;%PYTHON_HOME%\Scripts\`
  1. 下載 [get-pip.py](https://bootstrap.pypa.io/get-pip.py) 後執行 `python.exe get-pip.py` 來安裝PIP. 安裝成功後會新增`c:\Python27\Scripts\pip.exe`
1. 安裝PYSERIAL []()
1. 安裝[git](https://git-scm.com/download/win)
1. 

### 用Cygwin在WINDOWS上模擬LINUX環境
1. 安裝 [cygwin](http://www.cygwin.com/) 
  * 選Devel->git autobuild autoconf automake 
  * 選Python->python27  python27-pip 
