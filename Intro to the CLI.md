## What is a CLI
- Command-line interface
- The interface you use to configure Cisco devices
- GUI (Graphical User Interface)
-![[Pasted image 20261128221430.png]]

![[Pasted image 20261128221528.png]]

Terminal Emulator (PuTTy)
![[Pasted image 20261128221547.png]]
Configure the serial line:
- Speed(baud): 9600
- Data bits: 8
- Stop bits 1
- Parity: None
- Flow control: None


## User Exec Mode
- Default restricted command-line level you enter upon connecting to a a cisco IOS device.
- Router> 
- Switch>
- User EXEC mode is very limited
- User can look at some things, but can't make any changes to the configuration
- Also called 'user mode'
- Router>enable

## Privileged EXEC Mode
```
Router>enable
Router#
```
=> privileged EXEC mode

- Provides complete access to view the device's configuration, restart the device, etc.
- Cannot change the configuration, but can change the time on the device, save the configuration file, etc.

c
![[Pasted image 20261128222147.png]]

## Cisco IOS CLI
![[Pasted image 20261128222236.png]]
Autocomplete if pressed tab


## Global Configuration Mode
```
Router>enable
Router#configure terminal
Router(config)#
```

```
Router>enable
Router#con?
configure connect
Router#conf t?
terminal
Router#conf t
Router(config) #
```

## Enable Password
```
Router(config)#enable password?
password

Router(config)#enable password ?

Router(config)#enable password CCNA ?
Router(config)#enable password CCNA

```
Passwords are case-sensitive

![[Pasted image 20261128222810.png]]

## Running-config / startup-config
- There are two separate configuration files kept on the device at once
- **Running-config** = the current, active configuration file on the device. As you enter commands in the CLI, you edit the active configuration
- Startup-config = the configuration file that will be loaded upon restart of the device
![[Pasted image 20261128223004.png]]


![[Pasted image 20261128223017.png]]

## Service Password-Encryption
![[Pasted image 20261128223155.png]]

## More secure method compared to using Service Password-Encryption => Enable Secret
![[Pasted image 20261128223344.png]]


## Canceling Commands
- Using the no command
![[Pasted image 20261128223419.png]]

![[Pasted image 20261128223455.png]]

## Modes Review
![[Pasted image 20261128223523.png]]

## Command Review
![[Pasted image 20261128223541.png]]

![[Pasted image 20261128223557.png]]![[Pasted image 20261128223605.png]]![[Pasted image 20261128223615.png]]