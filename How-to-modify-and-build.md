You can modify _hs.asm_

# But to build...

Install NASM and copy nasm.exe or linux, I don't know. to project directory and type this command.
`nasm -o hs.bin -f hs.asm`

If you use _Linux_ paste this command into terminal (cd into project directory) 
or if you use _Windows_ use msys2.

`dd if=/dev/zero of=floppy.img bs=512 count=2880`
This will make a file called floppy.img. This will
be the disk.

`dd if=hs.bin of=floppy.img conv=notrunc`
It will insert the os into the drive.

Now you can run it on Virtualbox, Vmware and qemu or even a real computer!
**In virtualbox**
![dos ou3hueqojs  Running  - Oracle VM VirtualBox 13_09_2024 08_59_05](https://github.com/user-attachments/assets/555a6ebf-2768-4684-937b-e4af18e94c1a)
![dos ou3hueqojs  Running  - Oracle VM VirtualBox 13_09_2024 09_01_32](https://github.com/user-attachments/assets/160903b6-1bf1-4673-825b-d7bf2012f8c7)