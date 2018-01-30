 ### SWAP Memory: 
Swap memory is like virtual memory. When RAM is out of order, OS can use SWAP memory as an additional RAM.

The correct way to think of SWAP memory is to think of it as RAM that exists on your hard drive. When your actual RAM gets full, memory that you don't need right now gets copied to the swap ram on your hard drive. When that memory is needed it is swapped (get it? swapped?) into main ram and that ram is copied into the swap ram. This allows the operating system to function as having more available ram than it actually has but incurs quite a severe performance penalty. It is always a good idea to have more ram :)

With 2GB of RAM it is preferred to provide 2GB of swap disk ram.

**Adding New SWAP Memory:**

https://www.digitalocean.com/community/tutorials/how-to-add-swap-on-ubuntu-14-04

**Increase SWAP Memory:**
1st make all SWAP off.
sudo swapoff -a
Then it's same as adding new SWAP memory.

https://www.digitalocean.com/community/questions/how-to-change-swap-size-on-ubuntu-14-04


Sometimes swapiness may need to be increased. By default it is 60.
https://sites.google.com/site/tipsandtricksforubuntu/system-tips/swappiness

https://askubuntu.com/questions/103915/how-do-i-configure-swappiness

### Permanent swap memory:

Need to write the settings in file
`echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab`


https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-16-04
swapiness is recommended to set to 10
# Swap memory is not being used. This will be discussed here.