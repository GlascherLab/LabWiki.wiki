Computational notebooks are a great tool to keep ideas and concrete procedures for analyses, the corresponding code, and the resulting figures together in a single document. They are a combination of Markdown text and code block that can be executed with a specific kernel (or interpreter, e.g. Python, R, Julia, bash, Perl etc.) and which generate text or figures as output. I a way, this is THE tool for a research diary that can document the thought process of a project and the steps that resulted from this process.

# Jupyter notebooks

Jupyter notebooks (from Julia, Python, R) are probably the most established computational notebooks. They run in a browser and consists of different blocks (code blocks and text blocks) and they use a specific kernel (e.g. Python) for interpreting and executing the code blocks. There are meta-packages that allow switching between interpreters within a single notebook (Script of Scripts (SoS)). However, until about 2023 Jupyter notebooks could not run MATLAB code, but that year Mathworks released the [jupyter-matlab-proxy](https://github.com/mathworks/jupyter-matlab-proxy) that enables Jupyter to use an existing MATLAB installation for running MATLAB code.

## Installation of MATLAB kernel

The installation procedure is quite simple in a Python environment and described in the [project's](https://github.com/mathworks/jupyter-matlab-proxy) README file. However, there are a few suggestions and tips that will ease the installation process.

1. MATLAB has to be installed and the folder containing the executable binary has to found on the system path. On MacOS, MATLAB is installed in the `/Applications` folder and the binary is located in the <MATLABROOT>/bin folder (e.g. ´/Applications/MATLAB_R2024a.app/bin`). To include it on the system path, you need to edit your shell startup configuration (e.g. $HOME/.bashrc) and include the following line:
```
export PATH="$PATH:/Applications/MATLAB_R2024a.app/bin"
```
This will append the MATLAB folder to the existing system path without overwriting it. Once the change in startup file (.bashrc) has been made, you need close the Terminal and restart it for the change to take effect. You can test if MATLAB is found on the system path by typing `which matlab` in a Terminal. This should tell you the full path to the MATLAB binary.

2. Importantly, do not use the most recent MATLAB version, but rather the last one (of even older). In my case this is R2024a (instead of R2024b). If you use the lastest version, you might encounter some problems when logging into MATLAB with your Mathworks account. I found that R2024a works on my 
