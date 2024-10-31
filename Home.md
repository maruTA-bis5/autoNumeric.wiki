681-trialブランチからビルドしたもの: 
[dist.tar.gz](https://github.com/user-attachments/files/16870433/dist.tar.gz)  
※681じゃなくて673では?

PrimeFaces 12.0.0 Showcaseに適用してみたもの: https://8.gigafile.nu/1213-d1c6aff9cc2a7acf67f398aa55ccf098c  
それっぽく動いているように見えるけど、確定をEnterではなく変換候補クリックで行うとフォーマットされない・・・

onKeyPress -> processCharacterInsertionがfalseになっていることでフォーマットされていないように思う

PrimeFacesへのパッチ方法: dist.tar.gz内の`autoNumeric.js`をprimefaces/src/main/resources/META-INF/resources/primefaces/inputnumber/0-autonumeric.jsに上書きし、最終行のコメントを削除してから`mvn package`

モンキーパッチとして使用するなら、↑から`inputNumber.js`を取り出せばOK