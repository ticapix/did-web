
openssl req -x509 -newkey rsa -keyout key.pem -out cert.pem -days 365 -nodes -subj "/CN=localhost"

openssl x509 -in cert.pem -pubkey

et

https://www.authgear.com/tools/jwk-generator
