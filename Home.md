[ngchat](https://github.com/uekiwg/ngchat/wiki) と連携するCloud Functions 

* 環境構築 
1. CLIを利用してプロジェクトを作成  
`cd C:\wg\GitHub\ngchat-func`  
`firebase init`  
  [functions] ※「ngchat-func」と入力  

* 依存ライブラリインストール  
`cd functions`  
`npm install --save express`  
  
* ローカル環境でデバッグ  
`firebase serve --only functions`  
  
* Firebaseへデプロイ   
`firebase deploy --only functions`  
動作確認  
`https://us-central1-ngchat-fc121.cloudfunctions.net/timestamp`  
  
`firebase functions:config:get`  

