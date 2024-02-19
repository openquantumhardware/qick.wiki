To auto test QICK or other software on an actual RFSoC board running a pynq linux kernel, we have installed the github runner software on a ZCU111.  This page outlines the steps taken to install and configure your own runner on a RFSoC board or pynq. 

## 1. Install github runner

To install the github runner, from the home page of the repository, navigate from the Actions tab to Runners (left menu) > New Runner (button) > New Self-hosted Runner (Button).  Here you'll find directions for installing the runner which depend on the operating system and architectures.  For RFSoC and pynq, choose Linux and Arm64.  This will then give the following instructions which should be executed from an ssh session on the board. 

Download
--------

`mkdir actions-runner && cd actions-runner`<br>
`curl -o actions-runner-linux-arm64-2.311.0.tar.gz -L https://github.com/actions/runner/releases/download/v2.311.0/actions-runner-linux-arm64-2.311.0.tar.gz`<br>
`tar xzf ./actions-runner-linux-arm64-2.311.0.tar.gz`<br>

Configuration
-------------
`./config.cmd --url https://github.com/openquantumhardware/qick --token {token}`<br>

While this configuration script runs, you can assign a custom tag to this machine which can be used on the github actions script to indicate that certain actions will be run on machines with this tag (which ever is available first). For the ZCU111, we used the tag `zcu111`.  




