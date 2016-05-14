These steps will get you up and running from a fresh Ubuntu 14.04 install

    sudo apt-get install git
    git clone https://github.com/torch/distro.git ~/torch --recursive
    cd ~/torch
    bash install-deps
    ./install.sh
    source ~/.bashrc
    sudo apt-get install libprotobuf-dev protobuf-compiler
    luarocks install loadcaffe
    luarocks install image
    luarocks install sys
    cd ~
    git clone https://github.com/Vaelek/neural-style.git
    cd neural-style
    bash models/download_models.sh