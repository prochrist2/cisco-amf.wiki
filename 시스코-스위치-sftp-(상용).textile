sjcc01Spine-M1# copy sftp://admin@128.1.11.3/sftp/R21.13.7.P4.bin /
Enter vrf (If no input, current vrf 'default' is considered): 

Cisco Systems QvPC-DI Intelligent Mobile Gateway
admin@128.1.11.3's password: 
sftp> progress 
Progress meter enabled
sftp> get   /sftp/R21.13.7.P4.bin  /bootflash/R21.13.7.P4.bin 
/sftp/R21.13.7.P4.bin                                                                                                                                     100%  156MB   2.2MB/s   01:11    
sftp> exit 
Copy complete, now saving to disk (please wait)...
Copy complete.
sjcc01Spine-M1# dir /
       4096    Sep 27 00:55:30 2018  .rpmstore/
       4096    Sep 27 01:09:45 2018  .swtam/
    2097228    Nov 19 20:27:56 2018  20181116_063530_poap_30260_1.log
     133247    Nov 19 20:48:08 2018  20181116_063530_poap_30260_2.log
    1048644    Nov 16 18:10:18 2018  20181116_063530_poap_30260_init.log
    2097191    Nov 21 15:12:25 2018  20181119_140452_poap_30279_1.log
     696014    Nov 21 18:40:45 2018  20181119_140452_poap_30279_2.log
    1048644    Nov 20 01:39:51 2018  20181119_140452_poap_30279_init.log
       8563    Feb 12 00:55:04 2019  20190212.cfg
       8791    Apr 11 20:45:01 2019  20190411.cfg
  163192832    Aug 07 23:01:29 2019  R21.13.7.P4.bin
        592    Sep 27 01:04:51 2018  bios_daemon.dbg
       4096    Sep 27 00:57:41 2018  home/
        337    Sep 27 01:06:16 2018  license_FDO22380LKV_6.lic
     175269    Dec 22 00:09:49 2018  lldpd-1.0.1-1.el7.x86_64.rpm
       4096    Sep 27 00:58:33 2018  lost+found/
  148698726    Sep 27 00:57:38 2018  n9000-epld.7.0.3.I7.3.img
  962771456    Sep 27 00:57:20 2018  nxos.7.0.3.I7.3.bin
          0    Nov 22 03:53:22 2018  platform-sdk.cmd
       4096    Sep 27 01:10:09 2018  scripts/
       4096    Sep 27 01:09:49 2018  virtual-instance/

Usage for bootflash://sup-local
 1677127680 bytes used
52043415552 bytes free
53720543232 bytes total

sjcc01Spine-M1#  copy /R21.13.7.P4.bin sftp://admin@172.21.45.181/root/AMF
Enter vrf (If no input, current vrf 'default' is considered): management

@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that a host key has just been changed.
The fingerprint for the ECDSA key sent by the remote host is
SHA256:99kqjyn2MkNI1m495ArEfTv36ZsTil/7ZxsqkdWWCSE.
Please contact your system administrator.
Add correct host key in /var/home/admin/.ssh/known_hosts to get rid of this message.
Offending ECDSA key in /var/home/admin/.ssh/known_hosts:1
ECDSA host key for 172.21.45.181 has changed and you have requested strict checking.
Host key verification failed.
Couldn't read packet: Connection reset by peer
sjcc01Spine-M1# clear ssh hosts 
sjcc01Spine-M1#  copy /R21.13.7.P4.bin sftp://admin@172.21.45.181/root/AMF
Enter vrf (If no input, current vrf 'default' is considered): management

The authenticity of host '172.21.45.181 (172.21.45.181)' can't be established.
ECDSA key fingerprint is SHA256:99kqjyn2MkNI1m495ArEfTv36ZsTil/7ZxsqkdWWCSE.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '172.21.45.181' (ECDSA) to the list of known hosts.
admin@172.21.45.181's password: 
Permission denied, please try again.
admin@172.21.45.181's password: 
^C
sjcc01Spine-M1#  copy /R21.13.7.P4.bin sftp://root@172.21.45.181/root/AMF
Enter vrf (If no input, current vrf 'default' is considered): management

root@172.21.45.181's password: 
Connected to 172.21.45.181.
sftp> put  /bootflash/R21.13.7.P4.bin  /root/AMF 
Uploading /bootflash/R21.13.7.P4.bin to /root/AMF/R21.13.7.P4.bin
/bootflash/R21.13.7.P4.bin   