This article describes how to compile and configure the Ergo external miner on a Windows 10 (64 bit) PC.

In summary, the following high-level steps are needed:
1. Install the necessary software.
2. Download and compile the source code of the miner.
3. Run a full Ergo node.
4. Run the Ergo miner.

## Prerequisites 
* Windows 10 64 Bit (tested on Professional edition)
* Nvidia graphics card installed and recognized (tested on GTX 1660 and 1070)

## Install the necessary software
To perform the steps, you must have a PC with a compatible GPU and Windows 10 (64 bit) installed.

1. Install MS Visual Studio 2017 with the C++ toolchain [(link)](https://visualstudio.microsoft.com/vs/older-downloads/). After installation, ensure that the directory containing `cl.exe` from the installation is in your path. Usually, this will be a folder like:

   `C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC\Tools\MSVC\14.16.27023\bin\Hostx64\x64\`

   You can find this folder by opening a command prompt in `C:\` and issuing the command `dir /a/s/b cl.exe`.

   **Note:** This was tested on MS Visual Studio 2017. Later or earlier versions may not work. 
2. Install the CUDA toolkit from Nvidia [(link)](https://developer.nvidia.com/cuda-downloads).
3. Build libcurl from sources with Visual Studio toolchain [(instructions)](https://medium.com/@chuy.max/compile-libcurl-on-windows-with-visual-studio-2017-x64-and-ssl-winssl-cff41ac7971d). You will need [`Windows Git`](https://git-scm.com/download/win) to be installed before this step. Note the root folder of the Git repository where you cloned. Call this the **libcurl directory**. As an example, this could be:

   `c:\users\someuser\Downdloads\curl`

4. Download the [`Win64 OpenSSL v1.0.2` installer](https://slproweb.com/products/Win32OpenSSL.html) from slproweb.com and run it. The download should be named `Win64 OpenSSL v1.0.2x`, where `x` is any letter. 
Note the directory where the binaries are installed. Call this the **OpenSSL directory**. As an example, this could be:

   `C:\OpenSSL-Win64`
   
   **Note:** Win64 OpenSSL v1.1.x is **will not work**.

## Download and compile the miner

The commands below must be run in a `cmd` shell that was opened *after* the CUDA toolkit was installed so that `nvcc.exe` is in the path. 

1. Clone the [miner source repository](https://github.com/ergoplatform/Autolykos-GPU-miner.git).
2. Edit the `secp256k1/winbuild.cmd` file in the folder where the miner source is located. 
   Change `OPENSSL_DIR` to point to **OpenSSL directory** and `LIBCURL_DIR` to point to **libcurl directory**. 
   Optionally change `CUDA_COMPUTE_ARCH` to GPU code architecture.
3. Find the location of `vcvars64.bat` script from the Visual Studio installation. It should be in a folder like: 
   `VISUAL_STUDIO_INSTALL_DIRECTORY\VC\Auxiliary\Build`. 
4. Run `cmd.exe` and in the command prompt, run `vcvars64.bat`. 
5. In the command prompt, change directory to `<miner_src_folder>\secp256k1` and run `winbuild.cmd`
7. If everything goes well then `miner.exe` should be present in `secp256k1` directory.

## Run a full Ergo node

Refer to [this article](https://github.com/ergoplatform/ergo/wiki/Set-up-a-full-node/_edit) for instructions on downloading and running a full Ergo node. In summary, the steps are as follows: 

1. Download the latest [release jar](https://github.com/ergoplatform/ergo/releases/) (or compile it yourself from source). 
2. Edit the configuration file to have the following: 
   ```
   ergo.mining.mining = true
   ergo.mining.useExternalMiner = true
   ```
3. [Configure the REST API](https://github.com/ergoplatform/ergo/wiki/Ergo-REST-API#setting-an-api-key) by adding the API key hash.
4. [Initialize the wallet](https://github.com/ergoplatform/ergo/wiki/Wallet-documentation#using-the-wallet-for-the-first-time) and note down the **mnemonic sentence** returned by the API. This will be needed in the next step. 
5. [Run the node](https://github.com/ergoplatform/ergo/wiki/Set-up-a-full-node#running-the-ergo-node) and let it sync. 

## Run the Ergo miner
In the following, **miner directory** is the folder containing `miner.exe`. Before continuing, please ensure that your Ergo full node is configured and running. 

1. Copy the `libcurl.dll` file from **libcurl directory** to **miner directory**.
2. Create a file `config.json` in **miner directory** having the following structure:
   ```
   {
     "seed" : "replace with your mnemonic sentence", 
     "node" : "https://127.0.0.1", 
     "keepPrehash" : false
   }
   ```

   If your mnemonic sentence is protected by password, then add an option `"seedPass": "your_password"` to the configuration.

   The mode of execution with `keepPrehash` option:
    1. `true` -- Enable total unfinalized prehashes array (5GiB) reuse. ( Should only be used if your CUDA devices have >= 8GiB memory)
    2. `false` -- Prehash recalculation for each block. (For CUDA devices with >= 3GiB memory)

   To change CUDA devices available to the miner change environment variable `CUDA_VISIBLE_DEVICES`, for example ` set CUDA_VISIBLE_DEVICES="0,1" `
3. Unlock the wallet of the Ergo node [using the REST API](https://github.com/ergoplatform/ergo/wiki/Wallet-documentation#unlocking-the-wallet).
4. Run the miner using `miner.exe config.json`.