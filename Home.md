681-trialブランチからビルドしたもの: 
[dist.tar.gz](https://github.com/user-attachments/files/16870433/dist.tar.gz)

PrimeFaces 12.0.0 Showcaseに適用してみたもの: https://8.gigafile.nu/0909-b7bb37d0c32f84157ecd95f73a8f9f227  
それっぽく動いているように見えるけど、確定をEnterではなく変換候補クリックで行うとフォーマットされない・・・

PrimeFacesへのパッチ方法: dist.tar.gz内の`autoNumeric.js`をprimefaces/src/main/resources/META-INF/resources/primefaces/inputnumber/0-autonumeric.jsに上書きし、最終行のコメントを削除してから`mvn package`