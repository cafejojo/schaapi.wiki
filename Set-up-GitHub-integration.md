WIP

Convert app private key to correct format using:
```
openssl pkcs8 -topk8 -inform PEM -outform DER -in private-key.pem  -nocrypt > pkcs8_key
```