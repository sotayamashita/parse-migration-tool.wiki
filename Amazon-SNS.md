> It is Note in development which is written in Japanese. 

Amazon SNS への parse 移行の CLI は [Migrating from Parse Push to Amazon SNS](http://mobile.awsblog.com/post/Tx3NE69QDHI7LJK/Migrating-from-Parse-Push-to-Amazon-SNS) のページからダウンロードできる `SNSImportTool.jar` の中での処理を参考にして作成しました。以下はその時のメモになります：

```java
// SNSImportTool.class

this.globalTopicArn = sns.createTopic(this.resourcePrefix + "_" + this.globalTopicName).getTopicArn();
this.arnPrefix = ("arn:aws:sns:" + this.region + ":" + this.globalTopicArn.split(":")[4]);


```