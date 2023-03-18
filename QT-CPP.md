# QFuture和QtConcurrent相关问题
当使用函数
``` c++
QFuture<T> future = QtConcurrent::run([&]() {
    //code here
});
```
1. lambda表达式的捕获引用可以改变类的成员变量的值
1. future可以返回任意类型的值
1. run方法的线程不可以销毁，只能通过isFinished,isStarted 等方法获得状态
1. Cancel需要手动，但是isCanceled状态同时也是isFinished状态，不会获取不到状态

***
当定义函数`void fucn(arg1,arg2,arg3)`
如此使用函数
``` c++
QFuture<T> future = QtConcurrent::run([&]() {
    fucn(...);
    fucn(...);
});
```
1. 倘若采取future.waitForFinished方法，可以获得期望结果
1. 若等函数结束，不进行waitForFinished，在其他函数内直接获得结果，则下排fucn执行有误，不知道为啥
1. 解决方案为拆分future1，future2。future2先pause，等future1执行完在resume

# QT读取大图片速度慢问题
QT读取Image或者Pixmap，当图片比较大时，速度很慢，会阻塞主进程。
> 解决方案：需要缩放的图片
``` c++
QImageReader imgReader;
imgReader.setFileName(path);
imgReader.setAutoTransform(true);
QSize imgSize = imgReader.size();
QSize targetScaledSize = imgSize.scaled(size,Qt::KeepAspectRatio);//不需缩放则省略
imgReader.setScaledSize(targetScaledSize);//不需缩放则省略
pic->setPixmap(QPixmap::fromImageReader(&imgReader));
```
# QT多线程创建控件
1. 比如QList<QLabel>,可以先将QLabel绑定在主线程创建的QList上；
1. 然后再其他线程队QLabel进行操作，即可避免无法跨线程绑定parent问题。