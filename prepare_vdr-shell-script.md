# prepare_vdr.sh
to get and execute script could use
```
# wget https://github.com/armando-basile/vdr-scripts/raw/master/prepare_vdr.sh
# chmod 775 prepare_vdr.sh
# ./prepare_vdr.sh
```

This script setup VDR environment from scratch and prepare this for building. You should set some parameters editing script:
* **VDRVER**: version of VDR that want to get
* **VDRBOX_FOLDER**: folder name under root file system where script place all files and folders required
* **VDRUSER**: os user that you use to start windows manager and VDR

Prepare VDR to use follow plugins:
* softhddevice
* skin-nopacity
* tvguide
* femon
* loadepg
* dvbapi

Create also VDR config file system under /etc/vdr and /usr/local/share/vdr (if folders don't exists)

Get channels logos collection and place it under /usr/local/share/vdr/plugins/skinnopacity/logos folder

