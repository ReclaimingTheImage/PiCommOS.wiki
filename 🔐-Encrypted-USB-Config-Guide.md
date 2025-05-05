# Encrypted USB Config Guide

This guide walks you through how to set up your secure PiCommOS USB configuration.

1. Decrypt the config template:

    gpg -d usb_config_template.cfg.gpg > config.cfg

2. Edit with your values:

    username = geostone  
    vpn_type = wireguard  
    ...

3. Re-encrypt:

    gpg -c config.cfg

4. Copy to USB as `usb_config.gpg`
