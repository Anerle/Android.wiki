### Android使用KeyStore对数据进行加密
keystore除了可以用于Android APP的签名，还可以用于对数据加密。具体参见博文：
[Android使用KeyStore对数据进行加密](https://blog.csdn.net/u010123643/article/details/54632594)  
注：使用keystore，相当与相信Android的根密钥。自己也可以实现多级加密，此时相当于相信自己的根密钥。

### 几种加密算法的区别：
AES是对称加密，数度快，适合大量数据。有一个密钥。  
RSA是非对称加密，速度慢，只能处理少量数据。有公钥和私钥。  
一般是用RSA对AES的密钥加密。
