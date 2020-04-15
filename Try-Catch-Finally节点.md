## 介绍

Try-Catch-Finally 节点的功能与代码中的功能一致，这里则以分支来执行，该节点会注册3个分支：

1. try分支：正常的业务逻辑，如果有异常，则不会向下执行，直接跳转到catch分支；
2. catch分支：处理异常，可以有多个分支，根据不同的异常类型来处理，例如一个分支用来处理NullPointerException，一个分支用来处理IllegalArgumentException；
3. finally分支，最终执行分支，无论是否有异常，最终都会执行该分支上的节点。

流程如下：

![](https://raw.githubusercontent.com/wiki/sangjian/process-control/images/try-catch-finallyFlowChart.jpg)

## 使用示例

```java
@Test
public void testTryCatchFinally() throws Exception {
    ProcessDefinition<String> definition = new DefaultProcessDefinition<>();
    // 注册try分支
    definition.addProcessNodes(Nodes.newTry(new TryNode1(), new TryNode2())
        // 注册catch分支
        // 这里可以根据不同的Exception注册多次
        .catchOn(Exception.class, new CatchNode1(), new CatchNode2())
        // 注册finally分支
        .doFinally(new FinallyNode1(), new FinallyNode2()));

    ProcessInstance<String> instance = new DefaultProcessInstance<>(definition);
    Context context = Contexts.newContext();
    Key<Integer> key = Contexts.newKey("k", int.class);
    context.put(key, 1);

    instance.execute(context);
}
```

这里的 try、catch 和 finally 分支的block都是互相隔离的，如果在分支内部使用block来设置变量，在其他的分支是不可见的。例如在try分支中通过 `context.getBlock().put()` 方法设置了一个变量，在 catch 和 finally 分支是不可见的。