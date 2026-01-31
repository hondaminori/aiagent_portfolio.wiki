## AWSにおける環境の資料

構成図は以下にあります。  
[AWSにおける構成図(Canva)](https://www.canva.com/design/DAG_8fh6Jfs/jJ0ZjNzw6GWIpzmY6v0agg/edit?utm_content=DAG_8fh6Jfs&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

**ただし、現在の環境は変わっています！  **

ALBの料金が高すぎて、10日稼働しただけで25ドルとかになり、  
これではポートフォリオとして公開し続けられません。  

よってALBは破棄して、EC2をpublicサブネットに構築して直接公開しています。  
さらに**通常はEC2は止めているので、必要に応じて立ち上げる**というケチ稼働です。

