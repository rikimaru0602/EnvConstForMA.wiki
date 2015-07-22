Welcome to the Environmental Construction for MA wiki!  
以下に、勉強会初回参加のための環境構築の項目と構築を支援するリンクを示します。  
[全員]  
①以下をすべてインストール  
1. Sublime text 3  
参考URL --> http://qiita.com/lunatea/items/53f4adcc6ea3f316e781  
**【注意】Package Controlのインストールだけでいいです。**    
2. Eclipse for Scala  
参考URL --> http://scala-ide.org/download/sdk.html  

②以下のすべてのアカウントを作成  
1. AWS  [リンク](http://aws.amazon.com/jp/)  
2. GitHub（このサイト！！）  
3. DockerHub  [リンク](https://hub.docker.com/account/signup/)  
4. chatworks  [リンク](http://www.chatwork.com/ja/)  

[Macの方]  
以下をすべてインストール  
1. BetterTouchTool　　[リンク](http://www.bettertouchtool.net/)    
2. XtraFinder  [リンク](https://www.trankynam.com/xtrafinder/)  

以上  

***
* 当日にダウンロード＆インストールするもの（事前には何もしないでください） 
 * [sbt](http://www.scala-sbt.org/0.13/tutorial/ja/)  
 * [mongoDB](https://www.mongodb.org/)
 * [Mongo Management Studio](http://www.litixsoft.de/english/mms/)  
 * ソースツリー(モダンアーキテクチャのメンバーのみ)   

 * [VirtualBox](https://www.virtualbox.org/wiki/Downloads)  
 * [Vagrant](https://www.vagrantup.com/downloads.html)  
 * [Lift](http://liftweb.net/download)  
 * [CoreOS AMI](https://console.aws.amazon.com/ec2/home?region=ap-northeast-1#launchAmi=ami-22d27b22)  

***

`val c = Counter.where(_.c > 0).orderDesc(_.c).get()`  
`var k = 1`  
  c match {
    case Some(in) =>
      Counter.createRecord.c(in.c.get + 1).save(true); k = in.c.get + 1
    case None => Counter.createRecord.c(1).save(true)
  }

  // replace the contents of the element with id "time" with the date
  def howdy = "#time *" #> (date.map(_.toString) + "  counter:" + k.toString() )