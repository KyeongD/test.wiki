# issuing certificates
### 1. docker 실행  
    docker run -it bc/cert-issuer:1.0 bash  
![run](https://user-images.githubusercontent.com/44947647/49421249-6edd7480-f7d2-11e8-8317-18bc4d5a48f5.JPG)  
명령어를 수행하여 docker를 실행한 모습이다.

### 2. issuing address  
    issuer=`bitcoin-cli getnewaddress`  
    sed -i.bak "s/<issuing-address>/$issuer/g" /etc/cert-issuer/conf.ini  
    bitcoin-cli dumpprivkey $issuer > /etc/cert-issuer/pk_issuer.txt  
    ![01](https://user-images.githubusercontent.com/44947647/49421366-db587380-f7d2-11e8-9a07-92882f3879fb.JPG)

### 3. issuing certificates  
    `cp /cert-issuer/examples/data-testnet/unsigned_certificates/3bc1a96a-3501-46ed-8f75-49612bbac257.json /etc/cert-issuer/data/unsigned_certificates/`  
    `cp <cert-issuer-home>/data/unsigned_certificates/<your-cert-guid>.json /etc/cert-issuer/data/unsigned_certificates/`  
    # 위의 명령어는 unsigned certificate를 이용하여 비트코인을 생성할 수 있게 해준다.  
![image](https://user-images.githubusercontent.com/44947647/49421445-443feb80-f7d3-11e8-87d7-f672f04614fa.png)
