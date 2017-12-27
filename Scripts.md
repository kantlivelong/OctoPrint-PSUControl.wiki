## TPLink Smart Plug
This guide assumes you are using OctoPi. Adapt accordingly.

1. Execute the following commands:
```
# Create a directory to store the scripts
mkdir ~/.octoprint/tplink

# Change to the new directory
cd ~/.octoprint/tplink

# Download the required script files
wget "https://raw.githubusercontent.com/kantlivelong/OctoPrint-PSUControl/tplink/extra/scripts/tplink_smartplug/tplink-smartplug_wrapper.sh"
wget "https://raw.githubusercontent.com/softScheck/tplink-smartplug/master/tplink-smartplug.py"

# Set the execute bit on the scripts
chmod +x tplink-smartplug_wrapper.sh
chmod +x tplink-smartplug.py

# Get the absolute path for tplink-smartplug_wrapper.sh (Save the result for the steps below)
readlink -f tplink-smartplug_wrapper.sh
```

2. Navigate to OctoPrint -> Settings -> PSU Control

3. Set *Switching* to **System Command**

4. Set *On System Command* to:
```
/absolute/path/to/tplink-smartplug_wrapper.sh PLUG_IP_HERE on
```

5. Set *Off System Command* to:
```
/absolute/path/to/tplink-smartplug_wrapper.sh PLUG_IP_HERE off
```
6. Set *Sensing Method* to **System Command**
7. Set *Sensing System Command* to:
```
/absolute/path/to/tplink-smartplug_wrapper.sh PLUG_IP_HERE sense
```
