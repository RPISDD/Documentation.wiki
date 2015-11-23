1. Fire up a Fedora 22 machine running node v.4.2.1, gulp v.3.9.0, bower v.1.6.5, OpenSSL 1.0.1k-fips 8 Jan 2015, and npm v.1.3.6
2. Perform a recursive git clone of https://github.com/RPISDD/TimeCloud.git (`git clone --recursive https://github.com/RPISDD/TimeCloud.git`)
3. `cd TimeCloud/StaticWeb`
4. `sh setup.sh` and type sudo password
5. `gulp`
6. `cd ..` Note: you should now be in the TimeCloud directory
7. `openssl genrsa -out rsa 2048 && openssl rsa -in rsa -pubout > rsa.pub`
8. `npm install && node main.js`
9. Open Google Chrome and visit `http://localhost:5000`