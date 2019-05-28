Welcome to the embci_unit_test wiki!

## .travis.ymlでの設定内容

language: python
python:
    - "2.7"

sudo: false
cache:
    directories:
        - "~/.platformio"

install:
    # - pip install -U platformio
    # Use development version of PlatformIO 3.2 (temporary)
    - pip install -U https://github.com/platformio/platformio/archive/develop.zip


script:
    - echo "Run desktop (native) tests on Travis.CI Linux machine"
    - platformio test -e native

#    - echo "List remote devices"
#    - platformio remote device list

#    - echo "Run embedded test on remote devices (Arduino Uno and NodeMCU ESP8266)"
#    - platformio remote test -e uno -e nodemcu
