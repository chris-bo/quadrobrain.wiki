
# USB Communication Commands

***
####
    Function                               Hex Code     Define in usbhandler.h       Reply

***

#### Check USB Connection:
    Resend received data                    0x01        USB_CMD_LOOP                 all received bytes
***

#### Monitor Status Class:    

    Send Status.h (old 8Bit format)         0x02        USB_CMD_SEND_STATUS_8BIT     status.h in 8Bit variables
    Send Status.h float values              0x03        USB_CMD_SEND_STATUS_FLOAT    status.h in float 
    Send Global Flag variable               0x04        USB_CMD_GLOBAL_FLAGS         4bytes with global flag variable


***

#### Configuring Quadrocopter:
  
    enter and leave config mode                 0xC0        USB_CMD_CONFIG_MODE       0xC0
    
    get configurable variables (float)          0xC1        USB_CMD_GET_CONFIG        config variables(float)
    update configurable variables (float)       0xC2        USB_CMD_UPDATE_CONFIG     0xC2
    save current config                         0xCE        USB_CMD_SAVE_CONFIG       0xCE then reset
    restore hardcoded config values             0xCF        USB_CMD_RESTORE_CONFIG    0xCF


##### Direct EEPROM access
   only working if you are in config mode

   Data Structure:
   `| USB_CMD | ADDR_MSB | ADDR_LSB | DATA ( MSB first ) |`
####
    read one byte                               0xC3        USB_CMD_READ_BYTE         read byte
    read two bytes                              0xC4        USB_CMD_READ_2BYTEs       read bytes (MSB first)
    read four bytes                             0xC5        USB_CMD_READ_4BYTEs       read bytes (MSB first)

    write one byte                              0xC6        USB_CMD_WRITE_BYTE        0xC6
    write two bytes                             0xC7        USB_CMD_WRITE_2BYTEs      0xC7
    write four bytes                            0xC8        USB_CMD_WRITE_4BYTEs      0xC8

***

#### Reset Quadrocopter

    reset                                        0xFF       USB_CMD_RESET             0xFF

