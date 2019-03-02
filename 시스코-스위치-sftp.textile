파일 업로드 : copy /qvpc-di-21.9.5.bin sftp://admin@128.1.3.3/flash/sftp
파일 다운로드 : copy scp://root@172.21.45.181/root/CISCO/99_5G/IMG/qvpc-di-21.9.5.bin /


sw1# copy scp://root:samsung@172.21.45.181/root/CISCO/99_5G/IMG/qvpc-di-21.9.5.bin /
Enter vrf (If no input, current vrf 'default' is considered): management
root@172.21.45.181's password: 
qvpc-di-21.9.5.bin                                                 100%  169MB  12.0MB/s   00:14    
Copy complete, now saving to disk (please wait)...
Copy complete.
sw1# 
sw1# 


sw1# copy /qvpc-di-21.9.5.bin sftp://admin@128.1.3.3/flash/sftp
Enter vrf (If no input, current vrf 'default' is considered): 

Cisco Systems QvPC-DI Intelligent Mobile Gateway
admin@128.1.3.3's password: 
Connected to 128.1.3.3.
sftp> put  /bootflash/qvpc-di-21.9.5.bin  /flash/sftp 
Uploading /bootflash/qvpc-di-21.9.5.bin to /flash/sftp
remote open("/flash/sftp"): No such file or directory
sftp> exit 
Copy complete, now saving to disk (please wait)...
Copy complete.
sw1# copy /qvpc-di-21.9.5.bin sftp://admin@128.1.3.3/sftp
Enter vrf (If no input, current vrf 'default' is considered): 

Cisco Systems QvPC-DI Intelligent Mobile Gateway
admin@128.1.3.3's password: 
Connected to 128.1.3.3.
sftp> put  /bootflash/qvpc-di-21.9.5.bin  /sftp 
Uploading /bootflash/qvpc-di-21.9.5.bin to /sftp/qvpc-di-21.9.5.bin
/bootflash/qvpc-di-21.9.5.bin                                                                                  100%  169MB  10.5MB/s   00:16    
sftp> exit 
Copy complete, now saving to disk (please wait)...
Copy complete.
sw1# 