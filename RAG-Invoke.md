```
#!lambda {account:'320877393516', region: 'us-west-2', role:'speedrun-rag-invoke', functionName:'BedrockRustStack-textgeneratorB33949D6-jUmvoCrxcTwz'}
{
  "prompt": ~~~question=Question {type:'textarea', transform:"JSON.stringify(value)"}~~~
}
---output---
Question: ${question}
Output:
${$.msg}
```