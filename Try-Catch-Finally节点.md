该节点会注册3个分支：

1. try分支：正常的业务逻辑，如果有异常，则不会向下执行，直接跳转到catch分支；
2. catch分支：处理异常，可以有多个分支，根据不同的异常类型来处理，例如一个分支用来处理NullPointerException，一个分支用来处理IllegalArgumentException；
3. finally分支，最终执行分支，无论是否有异常，最终都会执行该分支上的节点。
