# Autolykos CUDA-miner
This article describes how to compile and configure the Ergo external miner on a Windows 10 (64 bit) PC.

In summary, the following high-level steps are needed:
1. Install the necessary software.
2. Download and compile the source code of the miner.
3. Run a full Ergo node.
4. Configure and run the Ergo miner.

## Install the necessary software
To perform the steps, you must have a PC with a compatible GPU and Windows 10 (64 bit) installed.

1. Install MS Visual Studio 2017 with the C++ toolchain [(link)](https://visualstudio.microsoft.com/vs/older-downloads/). After installation, ensure that the directory containing `cl.exe` from the installation is in your path. Usually, this will be a folder like:

   `C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC\Tools\MSVC\14.16.27023\bin\Hostx64\x64\`

2. Install the CUDA toolkit from Nvidia [(link)](https://developer.nvidia.com/cuda-downloads).
2. Build libcurl from sources with Visual Studio toolchain [(instructions)](https://medium.com/@chuy.max/compile-libcurl-on-windows-with-visual-studio-2017-x64-and-ssl-winssl-cff41ac7971d). You will need [`Windows Git`](https://git-scm.com/download/win) to be installed before this step. Note the directory where the binaries are generated. Call this the **libcurl directory**. As an example, this could be:

   `<libcurl_src_folder>\builds\libcurl-vc-x64-release-dll-ipv6-sspi-winssl\bin\`

3. Download the [`Win64 OpenSSL v1.0.2` installer](https://slproweb.com/products/Win32OpenSSL.html) from slproweb.com and run it. The download should be named `Win64 OpenSSL v1.0.2`, where `x` is any letter. 
Note the directory where the binaries are installed. Call this the **OpenSSL directory**. As an example, this could be:

   `C:\OpenSSL-Win64`

## Download and compile the miner

1. Clone the repository (or download the zip) from  
2. Edit the `secp256k1/buildwin.cmd` file in the folder where the miner source is located. 
   Change `OPENSSL_DIR` to point to **OpenSSL directory** and `LIBCURL_DIR` to point to **libcurl directory**. 
   Optionally change `CUDA_COMPUTE_ARCH` to GPU code architecture.
3. Find the location of `vcvars64.bat` script from the Visual Studio installation. It should be in a folder like: 
   `VISUAL_STUDIO_INSTALL_DIRECTORY\VC\Auxiliary\Build`. 
4. Run `cmd.exe` and in the command prompt, run `vcvars64.bat`. 
5. In the command prompt, change directory to `<miner_src_folder>\secp256k1` and run `buildwin.cmd`
7. If everything goes well then `miner.exe` should be present in `secp256k1` directory.

## Download the Ergo node binary

Refer to [this article](https://github.com/ergoplatform/ergo/wiki/Set-up-a-full-node/_edit) for instructions on downloading and running a full Ergo node. In summary, download the latest [release jar](https://github.com/ergoplatform/ergo/releases/) (or compile it yourself from source). 

## Run (Windows 64-bit)

- Create a config.json file in miner directory with following structure:
`{ "seed" : "seedstring", "node" : "https://127.0.0.1", "keepPrehash" : false }`

If your seed mnemonic string is protected by password, add option `"seedPass": "yourpassword"` to your configuration.

The mode of execution with `keepPrehash` option:
1. `true` -- enable total unfinalized prehashes array (5GiB) reusage. ( Should only be used if your CUDA devices have >= 8GiB memory)
2. `false` -- prehash recalculation for each block. (For CUDA devices with >= 3GiB memory)

To change CUDA devices available to the miner change environment variable `CUDA_VISIBLE_DEVICES` , for example ` set CUDA_VISIBLE_DEVICES="0,1" `
