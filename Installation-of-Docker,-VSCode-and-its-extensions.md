# 0. Prerequisite: 
- [Install Docker](https://docs.docker.com/get-docker/)  
     - To know more about Docker - 12 mins video to understand Docker:[YouTube](https://www.youtube.com/watch?v=YFl2mCHdv24) [Bilibili](https://www.bilibili.com/video/BV12x411Y7D8?from=search&seid=9671876010358693359&spm_id_from=333.337.0.0)
     - If you have installation problems on Windows. Please refer to [windows-docker-problem-solutions](https://github.com/SVF-tools/Teaching-Software-Analysis/wiki/Windows-docker-installation)
- [Install VSCode](https://code.visualstudio.com/download)
     - For further using and learning VSCode - [Learn to code with VSCode](https://code.visualstudio.com/learn)
- If you are using M1-chip machine and need debug/step-in your machine, please refer to [GCP](https://github.com/SVF-tools/Teaching-Software-Analysis/wiki/Set-up-SVF-Teaching-using-Google-Computer-Platform-(GCP)#problem-debugging-with-the-m1-chip-does-not-work) and [M1-build](https://github.com/SVF-tools/Teaching-Software-Verification/wiki/Building-from-scratch) then follow this wiki later.
# 1. Working with VSCode in Docker containers

### 1.1 Install extensions in VSCode
##### *To install the extension, open the Extensions view (MAC: ⇧⌘X, Windows: Ctrl+Shift+X, Linux: Ctrl+Shift+X)

- Extension(1): Docker extension
  - Search for `docker` to filter results and select Docker extension authored by Microsoft.

[[https://raw.githubusercontent.com/charles32110/svfpic/main/installdockerext.png|width=400px]]

- Extension(2): Dev Containers extension
  - Search for `dev containers` to filter results and select extension authored by Microsoft.
<img width="400" alt="image" src="https://github.com/user-attachments/assets/a4ffbf8d-a030-4c8d-9efa-3d617dfd25e1" />

----
### 1.2 Pull the pre-built image in Docker hub
#### Step1: Enter the command in cmd or terminal (shortcut to open a terminal: Ctrl+`):    

Please check your machine's architecture and run one of the following commands to pull the image from Docker Hub:

- for x86_64: (x86 Windows Docker, Mac Intel, Linux x86_64)
`docker pull svftools/teaching-software-verification:latest`

- for arm64: (Mac M1, Linux arm64)
`docker pull svftools/teaching-software-verification:latest-arm64`

[[https://raw.githubusercontent.com/SVF-tools/Teaching-Software-Verification/images/dockerPull.png|width=400px]]

#### Step2: Create and run a container of the image: 

According to your machine's architecture, run one of the following commands to create and run a container of the image:

- x86_64: `docker run -itd svftools/teaching-software-verification:latest /bin/bash`

- Arm64: `docker run -itd svftools/teaching-software-verification:latest-arm64 /bin/bash`


[[https://raw.githubusercontent.com/SVF-tools/Teaching-Software-Verification/images/buildContainer.png|width=400px]]

#### For further reading and using Docker: [Build docker image of the Teaching-Software-Verification project using Dockerfile](https://github.com/SVF-tools/Teaching-Software-Analysis/wiki/Other-ways-to-build-docker-image-of-SVF-example-project) 

-----
### 1.3 Load Docker container in VSCode 

Right click the container item and select 'Attach to Visual Studio Code'

[[https://raw.githubusercontent.com/SVF-tools/Teaching-Software-Verification/images/openContainer.png|width=400px]]

#### If you can't see the working directory, please select `file -> open (folder)... ` then enter the `/home/SVF-tools/Teaching-Software-Verification`
[[https://raw.githubusercontent.com/SVF-tools/Teaching-Software-Verification/images/WorkingDir.png|width=400px]]

-----
### 1.4 Install/Enable C/C++ extension in container
#### - To install the extension, open the Extensions view (MAC: ⇧⌘X, Windows: Ctrl+Shift+X, Linux: Ctrl+Shift+X)
#### - Search for `C/C++ ` and select Docker extension authored by Microsoft.
[[https://raw.githubusercontent.com/charles32110/svfpic/main/installC:C++Ext.png|width=400px]]

-----
### 1.5 Install/Enable Python extension in container
#### - To install the extension, open the Extensions view (MAC: ⇧⌘X, Windows: Ctrl+Shift+X, Linux: Ctrl+Shift+X)
#### - Search for `Python` and select Docker extension authored by Microsoft.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/3d099c99-8419-478f-a41d-78ee39565104" />



----
# 2. Run and debug your program (C++)
- VSCode's built-in debugger helps your editing, compilation and debugging.
- SVF-Teaching has prepared configurations in [`launch.json`](https://github.com/SVF-tools/SVF-Teaching/edit/main/.vscode/launch.json) to  debug [hello.cpp](https://github.com/SVF-tools/SVF-Teaching/blob/main/HelloWorld/hello.cpp)
- Select `(gdb) Launch C++`
- Take a look at [this page](https://github.com/SVF-tools/Teaching-Software-Analysis/wiki/Troubleshooting-for-VSCode-configuration) which contains several troubleshooting when configuring VSCode debugging environment.
- More information [VSCode-debugging](https://code.visualstudio.com/docs/editor/debugging)

<img src="https://github.com/user-attachments/assets/f3af7134-2a57-4a3d-b28d-ae2a80200c42" alt="description" width="500"/>

<img src="https://github.com/user-attachments/assets/2f16cd79-90d7-494c-aff3-fbe887d99199" alt="description" width="500"/>


## 2.1 Switching programs

When working on different assignments, change the `"program"` field in [`launch.json`](https://github.com/SVF-tools/Teaching-Software-Verification/blob/main/.vscode/launch.json) (line 8). Values can be `assign-1` for Assignment 1, `assign-2` for Assignment 2, `assign-3` for Assignment 3, `assign-4` for Assignment 4, `hello` for the hello world program, and `codegraph` for the code graph project.

----
# 3. Run and debug your program (Python)
- Select `Launch Python Script`
- Check the `launch.json` file in the `.vscode` folder to see the configurations. 
```
        {
            "name": "Launch Python Script",
            "type": "python",
            "request": "launch",
            "program": "${workspaceFolder}/python/Assignment-1/Assignment-1.py",  # Script Path
            "console": "integratedTerminal",
            "cwd": "${workspaceFolder}", # working directory
            "args": [] # arguments
        }
```

<img src="https://github.com/user-attachments/assets/11c5e4e9-a02c-4c80-8629-8221514e07f0" alt="description" width="500"/>


## 3.1 Switching programs

When working on different assignments, change the `"program"` field in `launch.json` and check the `python` folder to
see the script. Values can be `${workspaceFolder}/python/Assignment-1/Assignment-1.py` for Assignment 1, or other scripts in the `python` folder.
