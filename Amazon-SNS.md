> It is Note in development which is written in Japanese. 

Amazon SNS への parse 移行の CLI は [Migrating from Parse Push to Amazon SNS](http://mobile.awsblog.com/post/Tx3NE69QDHI7LJK/Migrating-from-Parse-Push-to-Amazon-SNS) のページからダウンロードできる `SNSImportTool.jar` の中での処理を参考にして作成しました。以下はその時のメモになります：

**Topic の作成（Parse でいうところの Channel）:**

```java
 for (int i = 0; i < j; i++)
        {
          SNSImportTool.ParseResults.Entry p = arrayOfEntry[i];
          for (String topicName : p.getChannels()) {
            if ((!parseTopics.containsKey(topicName)) && 
              (!topicName.equals("")))
            {
              String topicArn = sns.createTopic(this.resourcePrefix + "_" + topicName).getTopicArn();
              parseTopics.put(topicName, topicArn);
            }
          }
        }
        System.out.println("Created " + parseTopics.size() + " channel topics:");
}
```