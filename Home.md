Nghttp2 demo Ducument
1.ubuntu install nghttp2 C library
website:    
http://www.linuxidc.com/Linux/2016-01/127588.htm
2. compile nghttp2/examples/libevent-client.c  and libevent-server.c
cd nghttp2/
cmake CmakeLists.txt
make
3. run libevent-server  need cert file and private key file
用下面这两个命令产生上述
cacert.pem
和
privkey.pem
文件：
openssl genrsa -out privkey.pem 2048
openssl req -new -x509 -key privkey.pem -out cacert.pem -days 1095
