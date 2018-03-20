# Welcome to the install Sopcast Player in kalilinux wiki!

### Cum instalezi Sopcast Player în Kali Linux 2018

 2018, instalare, Kali Linux, player, sopcast 

source: [https://kalilinuxro.blogspot.com/2018/03/cum-instalezi-sopcast-player-in-kali.html](https://kalilinuxro.blogspot.com/2018/03/cum-instalezi-sopcast-player-in-kali.html)

# Cum instalezi Sopcast Player in Kali Linux 2018

(how to install sopcast player in kali linux)

Instalare Sopcast Player on Kali Linux 2018
Atenție!!!! Tutorialul este pentru varianta Sopcast architecture i386.
Daca doriți sa instalați pe architecture x64 trebuie sa rulați mai întâi de toate următoarea comanda:

**dpkg --add-architecture i386**


## Pasul 1


Prima data deschideti in terminal cu un editor text (leafpad,vim,gedit etc) fisierul cu repository Kali Linux(sources.list) si adaugati cele 2 surse care vor face sa functioneze Sopcast Player.

 **leafpad /etc/apt/sources.list**

![leafpad /etc/apt/sources.list](https://3.bp.blogspot.com/-7syPJTZAj1g/WrCkERbx97I/AAAAAAAAAiM/05u-yWWEnEccXyH88RBVXUCNwWv4bS8WQCLcBGAs/s1600/sopcastinkalilinux11.png)

Adaugati cele doua surse si salvati

**deb http://ppa.launchpad.net/linuxthebest.net/sopcast/ubuntu xenial main **

**deb-src http://ppa.launchpad.net/linuxthebest.net/sopcast/ubuntu xenial main**

## Pasul 2

Faceti update
Tastati in terminal:
                ** apt-get update**

![apt-get update](https://4.bp.blogspot.com/-0PDED0mTf6s/WrCbQApAyTI/AAAAAAAAAhI/iSPGdLJuAGY_4BdbSjFtq2nHBE9nfVrtQCEwYBhgL/s1600/sopcastinlinux5.png)
 
## Pasul 3

Daca va apare urmatoarea eroare :

**NO_PUBKEY 7ABBE47DB570F8A1** trebuie sa adaugati cheia publica in registrul kali linux
root@kalilinuxro:~# apt-get update
Get:1 http://ppa.launchpad.net/linuxthebest.net/sopcast/ubuntu xenial InRelease [18.1 kB]
Err:1 http://ppa.launchpad.net/linuxthebest.net/sopcast/ubuntu xenial InRelease
  The following signatures couldn't be verified because the public key is not available: NO_PUBKEY 7ABBE47DB570F8A1
Get:2 http://kali.mirror.garr.it/mirrors/kali kali-rolling InRelease [30.5 kB]
Hit:3 https://wavebox.pro/dl/client/repo ia32/ InRelease       
Reading package lists... Done                                                  
W: GPG error: http://ppa.launchpad.net/linuxthebest.net/sopcast/ubuntu xenial InRelease: The following signatures couldn't be verified because the public key is not available: NO_PUBKEY 7ABBE47DB570F8A1
E: The repository 'http://ppa.launchpad.net/linuxthebest.net/sopcast/ubuntu xenial InRelease' is not signed.
N: Updating from such a repository can't be done securely, and is therefore disabled by default.
N: See apt-secure(8) manpage for repository creation and user configuration details.

## Pasul 4

Adaugati cheia publica in registrul kali linux
Tastati in terminal urmatoarea comanda: 

**sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 7ABBE47DB570F8A**1

![sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 7ABBE47DB570F8A1](https://3.bp.blogspot.com/-9ZD1lrK4VXw/WrCaYVaOw0I/AAAAAAAAAg4/JObYfPX6-tUJMPIlmGPoy_EF2f54MG64wCLcBGAs/s1600/socastinlinux3.png)


sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 7ABBE47DB570F8A1								

## Pasul 5

Faceti update

**apt-get update**

![sudo apt-get update](https://4.bp.blogspot.com/-0PDED0mTf6s/WrCbQApAyTI/AAAAAAAAAhI/iSPGdLJuAGY_4BdbSjFtq2nHBE9nfVrtQCEwYBhgL/s1600/sopcastinlinux5.png)
 
## Pasul 6

**sudo add-apt-repository ppa:linuxthebest.net/sopcast**

![sudo add-apt-repository ppa:linuxthebest.net/sopcast](https://1.bp.blogspot.com/-6298HZL-KFY/WrCcGs0gjQI/AAAAAAAAAhQ/sd-XPlLmLIsL2eCWqJgDVkbCdaj08CRzwCLcBGAs/s1600/sopcastinlinux6.png)

## Pasul 7

Din nou faceți update

![update](https://4.bp.blogspot.com/-0PDED0mTf6s/WrCbQApAyTI/AAAAAAAAAhI/iSPGdLJuAGY_4BdbSjFtq2nHBE9nfVrtQCEwYBhgL/s1600/sopcastinlinux5.png)
 	
**apt-get update**

## Pasul 8

Instalați Sopcast Player

**apt-get install sopcast-player**

![apt-get install sopcast-player](https://2.bp.blogspot.com/-VczZO9JNdhk/WrCdBAuRorI/AAAAAAAAAhc/dpBazTAOjwITq8aDFu09i5fhHVE_R8cHQCLcBGAs/s1600/sopcastinlinux7.png)	
		

## Pasul 9

Deschideti Sopcast Player 
 																																																									
![open sopcast player](https://4.bp.blogspot.com/-CQsjADb4A9E/WrCghyIxdFI/AAAAAAAAAh0/qnIxXG3frmcys-IaeWP4ZSS4wZBUhC7kgCLcBGAs/s1600/sopcastinlinux9.png)

## Pasul 10 

  Daca ati urmat corect pasii de instalare ar trebui sa puteti viziona canalele preferate.

![sopcast player run in debian](https://3.bp.blogspot.com/-z9XCTiRs9Tk/WrCiEJaPdCI/AAAAAAAAAiA/3sxLLwd414o2mYBRzN3vtQHsZQ74g0JsQCLcBGAs/s1600/sopcastinlinux8.png)

Suplimentar:
Daca doriti sa adaugati canale romanesti Mergeti in Menu-ul de sus in Sopcast in:

**Edit->Preferences->Channel Guide si in fereastra Channel Guide Url adăugați următoarea adresa:**

**http://tvdot.tk/sopcast.xml **
