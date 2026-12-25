PART=10F202
DFP_VERSION=PIC10-12Fxxx_DFP.1.10.193

XC8_VERSION=v4.00
SRC=../mplab.X/main.c

BUILD_DIR=build
OUTPUT=$(PART).hex

XC8_URL=https://ww1.microchip.com/downloads/aemDocuments/documents/DEV/ProductDocuments/SoftwareTools
XC8_ARCHIVE=xc8-$(XC8_VERSION)-full-install-linux-x64.tar.xz

DFP_URL=https://packs.download.microchip.com
DFP_ARCHIVE=Microchip.$(DFP_VERSION).atpack

all: build

veryclean: clean
	rm -Rf $(XC8_ARCHIVE) $(DFP_ARCHIVE)

clean:
	rm -Rf dfp xc8-$(XC8_VERSION) $(BUILD_DIR)

$(XC8_ARCHIVE):
	curl -LO $(XC8_URL)/$(XC8_ARCHIVE)

$(DFP_ARCHIVE):
	curl -LO $(DFP_URL)/$(DFP_ARCHIVE)

xc8-$(XC8_VERSION): $(XC8_ARCHIVE)
	tar xf xc8-$(XC8_VERSION)-full-install-linux-x64.tar.xz

dfp: $(DFP_ARCHIVE)
	unzip -q -o -d dfp $(DFP_ARCHIVE)

build: $(BUILD_DIR)/$(PART).elf

$(BUILD_DIR)/$(PART).elf: xc8-$(XC8_VERSION) dfp $(SRC)
	mkdir -p $(BUILD_DIR)
	xc8-$(XC8_VERSION)/bin/xc8-cc -mcpu=$(PART) -mdfp=dfp/xc8 -mno-osccal -o $(BUILD_DIR)/$(PART).elf $(SRC)

publish: build
	cp -v $(BUILD_DIR)/$(PART).hex ../pic10f202-production.hex
