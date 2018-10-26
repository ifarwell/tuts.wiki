| <img alt="rad" width= "60" height="60" src="https://lh3.googleusercontent.com/-q7din6jPhAo/AAAAAAAAAAI/AAAAAAAAA1Y/6eu5hD5DpcU/s60-p-rw-no-il/photo.jpg"></img> | <h2>Hello, World.</h2>
--- | ---
---
### Setup a Linux Environment
- [ ] Install Ubuntu 16.0.4 VM - [VirtualBox]
  - [ ] USB Support
  - [ ] Shared Folder (between Win10 & VM)
  - [ ] [QZ Tray]

  <h5><i>NOTES: When you are creating the virtual machine name, I highly recommend placing (64-bit) at the end of the name. You may end up having both a 32-bit and a 64-bit Ubuntu 16.0.4 virtual machine, and adopting this naming convention has helped me</i></h5>

  <h5><i>Take a snapshot of the virtual machine when it is powered on for the first time. This will allow you to rollback the machine to a clean state for testing in the future.</i></h5>
---
### Install a WAMP Stack
- [ ] Install [wampserver] ([ref guide here])
  - [ ] Load [local host]
  - [ ] Copy the demo folder to the root directory
  - [ ] Test the [sample demo]


[VirtualBox]: https://www.virtualbox.org/ "Click Me!"
[QZ Tray]: https://qz.io/wiki/install-dependencies#ubuntu
[wampserver]: http://www.wampserver.com/en/
[ref guide here]: https://www.shaileshjha.com/how-to-install-wamp-server-on-windows-10/
[local host]: http://localhost/
[sample demo]:  http://localhost/demo/sample.html