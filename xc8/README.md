# How to build

## Search for your DFP name and version

<https://packs.download.microchip.com/>

My device is `PIC10F202` so i get `Microchip.PIC10-12Fxxx_DFP.x.y.z.atpack` (whatever the x.y.z version)

Look up the name and update the variable at the top of the makefile

## Setup and compile

Prerequisites: `make`, `xc`, `unzip`.

```shell
make publish
```
