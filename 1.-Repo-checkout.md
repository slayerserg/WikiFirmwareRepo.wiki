# Cloning repo with submodules

In order to clone firmware repos with all submodule dependencies use following commands:

    git clone --recurse-submodules git@github.com:SmartyCo/FirmwareFormulaWheel.git
    git clone --recurse-submodules git@github.com:SmartyCo/FirmwarePedals.git
    git clone --recurse-submodules git@github.com:SmartyCo/FirmwareWheelBase.git

# Initializing submodules in an existing repo

If a repo clone was made without submodules initializing ('Deps' folder is empty or absent) it's possible to init and update submodules with:

    git submodule init 
    git submodule update 