Modern motherboard and laptop UEFI have a feature called Secure Boot where the hardware will not allow you to run kernels or even install modules for these Kernels unless they've been signed by a recognized entity such as Canonical. This is an excellent security feature which will protect you from malicious unsigned kernels or modules but it is inconvenient when one is trying to install custom kernels or modules compiled from source. 

Luckily as the owner of the machine, you are able to install your own keys and sign with them. In this tutorial, I will show you how to sign your own modules and install the keys on your machine. 

I would recommend you do this in an offline environment and that you not store the keys on the machine you're trying to protect or that you shred them after installing them and the signing is finished. Keeping the keys around will weaken Secure Boot in the event that a malicious party gets their hands on it.

**Step 1: Make the Key**
```
openssl req -new -x509 -newkey rsa:2048 -keyout MOK.priv -outform DER -out MOK.der -nodes -days 36500 -subj "/CN=PUT YOU DESCRIPTION HERE/"
keydir=$(pwd)
```

**Step 2: Register the Key for Secure Boot**
`sudo mokutil --import MOK.der`
(enter PW - doesn't have to be your sudo PW, remember it or note it down, reboot is required to install key)

**Step 3: Build the Douane DKMS module**
```
git clone https://github.com/Douane/douane-dkms
cd douane-dkms
make #instead of sudo make dkms

```
**Step 4: Sign the Douane DKMS modules**
```
#if you've rebooted, be sure to redifine keydir.
sudo /usr/src/linux-headers-$(uname -r)/scripts/sign-file sha256 $keydir/MOK.priv $keydir/MOK.der douane.ko
```
Put key away somewhere safe. Alternatively, you can just shred it and repeat step 1 and step 2 everytime you want to sign something.


**Step 5: Install signed module** (do this after you've rebooted and installed the key)
```
cd douane-dkms
sudo make install 
```

