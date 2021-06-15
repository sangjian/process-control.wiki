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
public class TestBlockProcessor1 implements StatusProcessor {

    private final Logger logger = LoggerFactory.getLogger(this.getClass());

    @NotNull
    @Override
    public ProcessStatus process(@NotNull Context context) throws Exception {
        // 获取当前Block
        Block block = context.getBlock();
        Key<Integer> key = Contexts.newKey("k", int.class);
        int k = block.get(key, 0);
        logger.info("before put, k in Block: {}", k);
        // 设置当前Block的变量k
        block.put(key, 100);
        logger.info("after put, k in Block: {}", block.get(key));
        return ProcessStatus.proceed();
    }
}

public class TestBlockProcessor2 implements StatusProcessor {

    private final Logger logger = LoggerFactory.getLogger(this.getClass());

    @NotNull
    @Override
    public ProcessStatus process(@NotNull Context context) throws Exception {
        // 获取当前Block
        Block block = context.getBlock();
        Key<Integer> key = Contexts.newKey("k", int.class);
        int k = block.get(key, 0);
        logger.info("before put, k in Block: {}", k);
        // 设置当前Block的变量k
        block.put(key, 200);
        logger.info("after put, k in Block: {}", block.get(key));
        return ProcessStatus.proceed();
    }
}


@Test
    public void testContextBlockIsolate() throws Exception {
        ProcessDefinition<Void> definition = new DefaultProcessDefinition<>();
        definition.addProcessNodes(new ProcessNode<>(new TestBlockProcessor1()), new ProcessNode<>(new TestBlockProcessor2()));

        ProcessInstance<Void> instance = definition.newInstance();
        Context context = Contexts.newContext();
        Key<Integer> key = Contexts.newKey("k", int.class);
        context.put(key, 50);
        // 创建新的block，实现block与congtext隔离
        Context wrapper = Contexts.wrap(context, new BlockFacade(new InnerBlock(context.getBlock())));
        instance.execute(wrapper);
        // Processor操作block不影响context
        assertEquals(50, (int)context.get(key));
        logger.info("after execute, k in Context:{}", context.get(key));
    }
```
运行结果如下：

```
13:52:22.753 [main] INFO cn.ideabuffer.process.core.test.nodes.TestBlockProcessor1 - before put, k in Block: 50
13:52:22.757 [main] INFO cn.ideabuffer.process.core.test.nodes.TestBlockProcessor1 - after put, k in Block: 100
13:52:22.757 [main] INFO cn.ideabuffer.process.core.test.nodes.TestBlockProcessor2 - before put, k in Block: 100
13:52:22.757 [main] INFO cn.ideabuffer.process.core.test.nodes.TestBlockProcessor2 - after put, k in Block: 200
13:52:22.764 [main] INFO cn.ideabuffer.process.core.test.BlockTest - after execute, k in Context:50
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

下面是一个Continue中断的例子：

```java

/**
 * <pre>{@code
 *
 * // k < 10 并且总执行次数 < 10
 * while(k < 10 && counter.getAndIncrement() < 10) {
 *      // node1
 *      {
 *          // node1执行次数
 *          processor1Counter.incrementAndGet();
 *          ++k;
 *          if (k == 5) {
 *              // continue次数
 *              continueCounter.getAndIncrement();
 *              continue;
 *         }
 *      }
 *      // node2
 *      {
 *          // node2执行次数
 *          processor2Counter.incrementAndGet();
 *          if (k > processor2MaxK.get()) {
 *              // node2执行最大的k
 *              processor2MaxK.set(k);
 *          }
 *      }
 * }
 * }
 * </pre>
 *
 */
@Test
public void testWhileContinue() throws Exception {
    ProcessDefinition<String> definition = new DefaultProcessDefinition<>();
    Key<Integer> key = Contexts.newKey("k", int.class);
    // 整体循环计数器
    AtomicInteger counter = new AtomicInteger();
    // continue操作次数
    AtomicInteger continueCounter = new AtomicInteger();
    // processor1中的执行计数
    AtomicInteger processor1Counter = new AtomicInteger();
    // processor2中的执行计数
    AtomicInteger processor2Counter = new AtomicInteger();
    // processor2中的k的最大值
    AtomicInteger processor2MaxK = new AtomicInteger();

    Rule rule = context -> {
        LOGGER.info("in rule k={}, counter:{}", context.getBlock().get(key, 0), counter.get());
        return context.getBlock().get(key, 0) < 10 && counter.getAndIncrement() < 10;
    };
    definition.addWhile(Nodes.newWhile(rule)
        .then(
            ProcessNodeBuilder.<ProcessStatus>newBuilder()
                .by(context -> {
                    processor1Counter.incrementAndGet();
                    Block block = context.getBlock();
                    int k = block.get(key, 0);
                    LOGGER.info("in node1 k={}", k);
                    block.put(key, ++k);
                    if (k == 5 && block.allowContinue()) {
                        LOGGER.info("in node1 k == 5, continued");
                        continueCounter.getAndIncrement();
                        block.put(key, 0);
                        block.doContinue();
                    }
                    return ProcessStatus.proceed();
                }).build(),
            ProcessNodeBuilder.<ProcessStatus>newBuilder()
                .by(context -> {
                    processor2Counter.incrementAndGet();
                    Block block = context.getBlock();
                    int k = block.get(key, 0);
                    if (k > processor2MaxK.get()) {
                        processor2MaxK.set(k);
                    }
                    LOGGER.info("in node2 k={}, processor2MaxK:{}", k, processor2MaxK);
                    return ProcessStatus.proceed();
                }).build()
        )
    );
    ProcessInstance<String> instance = definition.newInstance();

    Context context = Contexts.newContext();

    instance.execute(context);

    assertEquals(2, continueCounter.get());
    // k为5的时候进行continue，所以processor2中的k不可能大于4
    assertEquals(4, processor2MaxK.get());
    // processor1节点每次都会执行
    assertEquals(10, processor1Counter.get());
    // 两次k为5，所以只有8次进到processor2
    assertEquals(8, processor2Counter.get());
}
```

```java
23:14:51.695 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in rule k=0, counter:0
23:14:51.705 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in node1 k=0
23:14:51.707 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in node2 k=1, processor2MaxK:1
23:14:51.707 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in rule k=1, counter:1
23:14:51.707 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in node1 k=1
23:14:51.707 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in node2 k=2, processor2MaxK:2
23:14:51.707 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in rule k=2, counter:2
23:14:51.707 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in node1 k=2
23:14:51.707 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in node2 k=3, processor2MaxK:3
23:14:51.707 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in rule k=3, counter:3
23:14:51.707 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in node1 k=3
23:14:51.707 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in node2 k=4, processor2MaxK:4
23:14:51.707 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in rule k=4, counter:4
23:14:51.707 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in node1 k=4
23:14:51.707 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in node1 k == 5, continued
23:14:51.707 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in rule k=0, counter:5
23:14:51.707 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in node1 k=0
23:14:51.707 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in node2 k=1, processor2MaxK:4
23:14:51.707 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in rule k=1, counter:6
23:14:51.707 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in node1 k=1
23:14:51.707 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in node2 k=2, processor2MaxK:4
23:14:51.707 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in rule k=2, counter:7
23:14:51.707 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in node1 k=2
23:14:51.707 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in node2 k=3, processor2MaxK:4
23:14:51.708 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in rule k=3, counter:8
23:14:51.708 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in node1 k=3
23:14:51.708 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in node2 k=4, processor2MaxK:4
23:14:51.708 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in rule k=4, counter:9
23:14:51.708 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in node1 k=4
23:14:51.708 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in node1 k == 5, continued
23:14:51.708 [main] INFO cn.ideabuffer.process.core.test.ProcessInstanceTest - in rule k=0, counter:10
```

从结果可以看出，在第15行时，这时k=5，进行continue操作，下个执行节点变成了node1节点，然后继续执行。

下面是一个Break中断的例子，这里在执行第二个节点时进行break，也就是说节点3不会执行：

```java
/**
 * <pre>
 *     {@code
 *     while(k < 10) {
 *          // node1
 *          {
 *              // node1执行标记
 *              processor1Flag.set(true);
 *              k++;
 *          }
 *          // node2
 *          {
 *              // node2执行标记
 *              processor2Flag.set(true);
 *              k++;
 *              break;
 *          }
 *          // node3
 *          {
 *              // node3执行标记
 *              processor3Flag.set(true);
 *          }
 *
 *     }
 *
 *     }
 * </pre>
 * @throws Exception
 */
@Test
public void testWhileBreak() throws Exception {
    ProcessDefinition<String> definition = new DefaultProcessDefinition<>();
    Key<Integer> key = Contexts.newKey("k", int.class);
    Rule rule = context -> context.get(key, 0) < 10;
    AtomicBoolean processor1Flag = new AtomicBoolean();
    AtomicBoolean processor2Flag = new AtomicBoolean();
    AtomicBoolean processor3Flag = new AtomicBoolean();
    AtomicBoolean breakFlag = new AtomicBoolean();

    // 循环分支包含3个节点，前两个节点每次对k进行加1，第二个节点进行break
    definition.addWhile(Nodes.newWhile(rule, key)
        .then(ProcessNodeBuilder.<ProcessStatus>newBuilder().by(context -> {
                processor1Flag.set(true);
                context.put(key, context.get(key, 0) + 1);
                return ProcessStatus.proceed();
            }).readableKeys(key).writableKeys(key).build(),
            ProcessNodeBuilder.<ProcessStatus>newBuilder().by(context -> {
                processor2Flag.set(true);
                context.put(key, context.get(key, 0) + 1);
                if (context.getBlock().allowBreak()) {
                    breakFlag.set(true);
                    context.getBlock().doBreak();
                }
                return ProcessStatus.proceed();
            }).readableKeys(key).writableKeys(key).build(),
            ProcessNodeBuilder.<ProcessStatus>newBuilder().by(context -> {
                processor3Flag.set(true);
                return ProcessStatus.proceed();
            }).build()));
    ProcessInstance<String> instance = definition.newInstance();
    Context context = Contexts.newContext();

    instance.execute(context);

    // 执行processor1标志
    assertTrue(processor1Flag.get());
    // 执行processor2标志
    assertTrue(processor2Flag.get());
    // 执行break标志
    assertTrue(breakFlag.get());
    // 执行processor3标志
    assertFalse(processor3Flag.get());
    // 对k的累加结果
    assertEquals(2, (int)context.get(key));

}
```

注意：不要在异步节点中使用流程中断。