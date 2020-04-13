## 简介

Block表示一个节点在执行时所在的范围，条件节点和分组节点在执行时，会创建一个 `Block`，在业务逻辑中可以通过 `context.getBlock()` 来获取当前的 `Block`。主要功能：

1. 上下文隔离：用于对不同的范围进行上下文隔离，比如一组节点中的变量无需注册到流程上下文中，可以用Block来进行隔离，这样分组内部所使用的变量不会注册到流程上下文中，但在分组内部可以通过Block来共享。
2. 流程中断：提供了类似代码中的 `break` 和 `continue` 操作，如果当前的范围在条件节点中（可能当前范围不是条件节点，但上层是条件节点的范围），那么可以通过 `break` 或 `continue` 操作来控制流程的执行。

## 使用说明

### 上下文隔离

Block可以和Context类似，都可以存放流程变量，当流程执行到指定区块，例如 if或while节点时，这时可以通过Block使在区块内部共享的变量与全局的Context中的变量进行隔离，在Block中新增或者删除变量，不会影响Context中的流程变量。

Block可以通过Context来获取：

```java
Block block = context.getBlock();
```

使用示例：

```java
public class TestBlockNode1 extends AbstractExecutableNode {

    @Override
    protected ProcessStatus doExecute(Context context) throws Exception {
        // 获取当前Block
        Block block = context.getBlock();
        Key<Integer> key = Contexts.newKey("k", int.class);
        int k = block.get(key, 0);
        logger.info("before put, k in Block: {}", k);
        // 设置当前Block的变量k
        block.put(key, 100);
        logger.info("after put, k in Block: {}", block.get(key));
        return ProcessStatus.PROCEED;
    }
}

public class TestBlockNode2 extends AbstractExecutableNode {

    @Override
    protected ProcessStatus doExecute(Context context) throws Exception {
        // 获取当前Block
        Block block = context.getBlock();
        Key<Integer> key = Contexts.newKey("k", int.class);
        int k = block.get(key, 0);
        logger.info("before put, k in Block: {}", k);
        // 设置当前Block的变量k
        block.put(key, 200);
        logger.info("after put, k in Block: {}", block.get(key));
        return ProcessStatus.PROCEED;
    }
}


@Test
public void testContextBlockIsolate() throws Exception {
    ProcessDefinition<Void> definition = new DefaultProcessDefinition<>();
    definition.addProcessNode(new TestBlockNode1(), new TestBlockNode2());

    ProcessInstance<Void> instance = new DefaultProcessInstance<>(definition);
    Context context = Contexts.newContext();
    Key<Integer> key = Contexts.newKey("k", int.class);
    // 设置Context中的变量k为50
    context.put(key, 50);
    instance.execute(context);
    logger.info("after execute, k in Context: {}", context.get(key));
}
```
运行结果如下：

```
19:55:09.718 [main] INFO cn.ideabuffer.process.core.test.nodes.TestBlockNode1 - before put, k in Block: 0
19:55:09.723 [main] INFO cn.ideabuffer.process.core.test.nodes.TestBlockNode1 - after put, k in Block: 100
19:55:09.724 [main] INFO cn.ideabuffer.process.core.test.nodes.TestBlockNode2 - before put, k in Block: 100
19:55:09.724 [main] INFO cn.ideabuffer.process.core.test.nodes.TestBlockNode2 - after put, k in Block: 200
19:55:09.818 [main] INFO cn.ideabuffer.process.core.test.BlockTest - after execute, k in Context:50
```

### 流程中断

流程中断类似于Java中的break和continue，用于在循环流程中跳出或继续，这与Java中的for循环或while循环的原理一致，同样的，也可以支持嵌套中断，例如在While节点中包含If节点，可以在If节点中进行中断。

以While节点为例，假设While循环中有3个节点，满足条件会依次执行：

1. 如果在第二个节点进行了break，则不会执行第三个节点，循环终止；
2. 如果在第二个节点进行了continue，则不会执行第三个节点，循环继续判断是否满足循环条件，若满足则从第一个节点开始执行，否则退出循环。

下面是Block的几个流程中断的方法：

* allowBreak()：判断当前节点是否允许break，如果当前Block在while循环中，或者上层Block有while循环，则返回true，否则返回false；
* allowContinue()：判断当前节点是否允许continue，如果当前Block在while循环中，或者上层Block有while循环，则返回true，否则返回false；
* doBreak()：执行break操作；
* doContinue()：执行continue操作。

下面是一个Continue中断的例子，这里每个节点的功能都一样，判断当前Block的变量k是否等于5，如果等于5，则continue：

```java

public class TestWhileContinueNode1 extends AbstractExecutableNode {
    @Override
    public ProcessStatus doExecute(Context context) throws Exception {
        Block block = context.getBlock();
        Key<Integer> key = Contexts.newKey("k", int.class);
        int k = block.get(key, 0);
        block.put(key, ++k);
        logger.info("k = " + k);
        if (k == 5 && block.allowContinue()) {
            block.put(key, 1);
            block.doContinue();
        }
        Thread.sleep(1000);
        return ProcessStatus.PROCEED;
    }
}

@Test
public void testWhileContinue() throws Exception {
    ProcessDefinition<String> definition = new DefaultProcessDefinition<>();
    TestWhileRule rule = new TestWhileRule();
    definition.addWhile(Nodes.newWhile(rule)
        .then(new TestWhileContinueNode1(), new TestWhileContinueNode2(),
            new TestWhileContinueNode3()));
    ProcessInstance<String> instance = new DefaultProcessInstance<>(definition);
    Context context = Contexts.newContext();

    instance.execute(context);
}
```

```java
10:13:12.827 [main] INFO cn.ideabuffer.process.core.test.nodes.whiles.TestWhileContinueNode1 - k = 1
10:13:13.832 [main] INFO cn.ideabuffer.process.core.test.nodes.whiles.TestWhileContinueNode2 - k = 2
10:13:14.836 [main] INFO cn.ideabuffer.process.core.test.nodes.whiles.TestWhileContinueNode3 - k = 3
10:13:15.840 [main] INFO cn.ideabuffer.process.core.test.nodes.whiles.TestWhileContinueNode1 - k = 4
10:13:16.844 [main] INFO cn.ideabuffer.process.core.test.nodes.whiles.TestWhileContinueNode2 - k = 5
10:13:17.848 [main] INFO cn.ideabuffer.process.core.test.nodes.whiles.TestWhileContinueNode1 - k = 2
10:13:18.853 [main] INFO cn.ideabuffer.process.core.test.nodes.whiles.TestWhileContinueNode2 - k = 3
10:13:19.857 [main] INFO cn.ideabuffer.process.core.test.nodes.whiles.TestWhileContinueNode3 - k = 4
10:13:20.860 [main] INFO cn.ideabuffer.process.core.test.nodes.whiles.TestWhileContinueNode1 - k = 5
10:13:21.865 [main] INFO cn.ideabuffer.process.core.test.nodes.whiles.TestWhileContinueNode1 - k = 2
10:13:22.868 [main] INFO cn.ideabuffer.process.core.test.nodes.whiles.TestWhileContinueNode2 - k = 3
10:13:23.870 [main] INFO cn.ideabuffer.process.core.test.nodes.whiles.TestWhileContinueNode3 - k = 4
10:13:24.874 [main] INFO cn.ideabuffer.process.core.test.nodes.whiles.TestWhileContinueNode1 - k = 5
10:13:25.879 [main] INFO cn.ideabuffer.process.core.test.nodes.whiles.TestWhileContinueNode1 - k = 2
...
```

从结果可以看出，在第二次执行到TestWhileContinueNode2节点时，这时k=5，进行continue操作，下个执行节点变成了TestWhileContinueNode1节点，然后继续执行。

下面是一个Break中断的例子，这里每个节点的功能都一样，判断当前Block的变量k是否等于5，如果等于5，则break：

```java
public class TestWhileBreakNode1 extends AbstractExecutableNode {
    @Override
    public ProcessStatus doExecute(Context context) throws Exception {
        Block block = context.getBlock();
        Key<Integer> key = Contexts.newKey("k", int.class);
        int k = block.get(key, 0);
        block.put(key, ++k);
        logger.info("k = " + k);
        if (k == 5 && block.allowBreak()) {
            block.put(key, 1);
            block.doBreak();
        }
        Thread.sleep(1000);
        return ProcessStatus.PROCEED;
    }
}

@Test
public void testWhileBreak() throws Exception {
    ProcessDefinition<String> definition = new DefaultProcessDefinition<>();
    TestWhileRule rule = new TestWhileRule();
    definition.addWhile(Nodes.newWhile(rule)
        .then(new TestWhileBreakNode1(), new TestWhileBreakNode2(),
            new TestWhileBreakNode3()));
    ProcessInstance<String> instance = new DefaultProcessInstance<>(definition);
    Context context = Contexts.newContext();

    instance.execute(context);
}
```

```
11:21:05.258 [main] INFO cn.ideabuffer.process.core.test.nodes.whiles.TestWhileBreakNode1 - k = 1
11:21:06.265 [main] INFO cn.ideabuffer.process.core.test.nodes.whiles.TestWhileBreakNode2 - k = 2
11:21:07.268 [main] INFO cn.ideabuffer.process.core.test.nodes.whiles.TestWhileBreakNode3 - k = 3
11:21:08.273 [main] INFO cn.ideabuffer.process.core.test.nodes.whiles.TestWhileBreakNode1 - k = 4
11:21:09.277 [main] INFO cn.ideabuffer.process.core.test.nodes.whiles.TestWhileBreakNode2 - k = 5
```

从结果可以看出，在第二次执行到TestWhileBreakNode2节点时，这时k=5，进行break操作，跳出循环。

注意：不要在异步节点中使用流程中断。