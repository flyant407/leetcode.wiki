## parallelism
### Redundant work
- **Loading a value** from memory sometimes **slower than re-computing it**
- This is especially true when vectorizing

### Locality
- if you just wrote a value to memory, you should try to use it quickly, **while it's still in cache**

> 对于如下两个有数据依赖的task，可以采用如下的方式，先计算完task1然后再计算task2
![1](images/halide/locality01.png)
> 也可以按如下的方式在内部交叉切片计算，但是此时仍然没有办法进行并行计算，依然是task1_01->task2_01->task1_02->task2_02->...
![2](images/halide/locality02.png)
> 对于有两个cpu的硬件，可以采用以下的方式，每个cpu多计算红色个点，来使两个cpu上的计算独立，形成并行计算
![3](images/halide/tradingoff01.png)

- 为什么像OpenCV这样的libraries不能实现parallism这样的优化？
> 因为这些库只能优化写好的kernel代码，但是每个task的kernel task计算完之后依然要把数据存到ddr上，下一个task再从ddr上取数据，这种依然是效率不高的串行方式

## running example
- 对一张输入的图做blur，某个像素点的值是其上下左右相邻的3x3个像素点的平均值；可以按照先行后列的方式来做，考虑到处理后图像的大小不变需要补边，即extend boundary流程，总流程如下：
![4](images/halide/blur01.png)

```c++
template<typename T> struct Image<T> {
    Image(int w, int h);
    int width();//获取宽度
    int height();//获取高度
    T& operator()(int s, int y);//给点(s,t)赋值
private:
    std::vector<T> data;
    int w;
    int h;
}

const  Image<uint8_t> &in;

// 补边：用边缘像素补边
Image<uint16_t> in16(in.width() + 2, in.height() + 2);
for (int x = 0; x < in16.width(); x++)
    for (int y = 0; y < in16.height(); y++)
        in16(x,y) = in(clamp(x,0,in.width()-1), clamp(y,0,in.height()-1))

```

整体过程如下：
![5](images/halide/blur02.png)

- 如果image是row-major存储的话，上面`blur_x`的计算过程，每一个点都可能要跨cpu mem的cache line，会造成性能非常差，那么改变一下计算的顺序，按照行优先来计算可以显著的提高性能(100ms->8ms)；
![6](images/halide/row-major.png)
![7](images/halide/blur_x01.png)

## Algorithm
只是用来描述what to compute，没有边界限制，没有循环或者访问顺序
- `func` 是一个数组到值的映射，但是不确定边界；在halide中定义的`func`只是单纯的定义，是一个placeholder
```c++
Func input
//这里 input/input_16/x/y都是占位符，没有实际的值
input_16(x,y) = cast<uint16_t>(input(clamp(x,0,input.width() - 1),
clamp(y,0,input.height() - 1)));

```
![8](images/halide/algorithm01.png)

## Schedule
用来描述How to compute，主要是声明对loop 的一些转换操作，即compute里面的func是怎么计算的，前提是要保证计算的正确性；主要是tiling inline parallelism vectorize

- compute_root()：halide需要在其他的计算读取该func的结果之前，计算该func中所有的值，然后将他们存储在一个大的数组中；
- reorder(y,x):设置循环的顺序为：y为内层循环，x为外层循环

下图中input没有使用compute_root来调度，所以可以一边取值一边计算input_16的值
![9](images/halide/schedule01.png)

这种调度在计算blur_x时是y轴在最内存的；存在上面分析的性能问题
![10](images/halide/schedule02.png)


采用如下默认的调度策略后，解决了访问row-major图像的性能问题后，性能提升13倍
![11](images/halide/schedule03.png)
![12](images/halide/schedule04.png)
![13](images/halide/schedule05.png)

但是如果默认什么调度策略都不用，则整个计算是inline的，blur_x,blur_y, input_16都没有了，性能更好
![14](images/halide/schedule06.png)

## Referance
[cppcon-halide](https://www.bilibili.com/video/BV1YA411J7Pe?p=18)