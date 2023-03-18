# <QFuture> AND <QtConcurrent>
## QtConcurrent::run 相关问题
当使用函数
`QFuture<T> future = QtConcurrent::run([&]() {
    //code here
});`时
1. lambda表达式的捕获引用可以改变类的成员变量的值
1. future可以返回任意类型的值
1. run方法的线程不可以销毁，只能通过isFinished,isStarted 等方法获得状态
1. Cancel需要手动，但是isCanceled状态同时也是isFinished状态，不会获取不到状态

***
当定义函数`void fucn(arg1,arg2,arg3)`
如此使用函数`QFuture<T> future = QtConcurrent::run([&]() {
    fucn(...);
    fucn(...);
});`时
1. 倘若采取future.waitForFinished方法，可以获得期望结果
1. 若等函数结束，不进行waitForFinished，在其他函数内直接获得结果，则下排fucn执行有误，不知道为啥
1. 解决方案为拆分future1，future2。future2先pause，等future1执行完在resume
