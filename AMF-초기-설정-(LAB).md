chassis key value core123!

save configuration /flash/CFG/20190825_TEST_AMF01.cfg -r

mkdir /flash/BIN

mkdir /flash/CFG

copy /sftp/R21.13.7.P4.bin /flash/BIN/R21.13.7.P4.bin

config

boot system priority 9 \
    image /flash/BIN/R21.13.7.P4.bin \
    config /flash/CFG/20190825_TEST_AMF01.cfg

end

file synchronize all 


