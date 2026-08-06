# Google Mobile Services
This repository provides extracted Google Mobile Services (GMS) files from Google Pixel devices.

## Usage
To integrate GMS into your build, inherit the provided configuration file in your makefile by adding the following line:
```
$(call inherit-product-if-exists, vendor/gms/config.mk)
```

## Informations
```
Extracted from: google/mustang/mustang:16/BP4A.260205.001.C1/14624707:user/release-keys