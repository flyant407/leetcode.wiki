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

- 下图中input没有使用compute_root来调度，所以可以一边取值一边计算input_16的值
![9](images/halide/schedule01.png)

- 这种调度在计算blur_x时是y轴在最内存的；存在上面分析的性能问题
![10](images/halide/schedule02.png)


- 采用如下默认的调度策略后，解决了访问row-major图像的性能问题后，性能提升13倍
![11](images/halide/schedule03.png)
![12](images/halide/schedule04.png)
![13](images/halide/schedule05.png)

- 但是如果默认什么调度策略都不用，则整个计算是inline的，blur_x,blur_y, input_16都没有了，性能更好
![14](images/halide/schedule06.png)

- 使用`vectorize`优化后性能有30x的提升；在下面的代码中使内循环每次计算32个像素点；设置为32，是因为avx-512的vector寄存器位宽是512bit即64byte也就是32个fp16；**这里就体现出了schedule是有跟硬件相关的**，halide会自动的根据支持的硬件架构来选择后端的指令和数据对其方式；这个调度策略中在做padding和convert的时候会有shift inwards和overlap；但是考虑到这个是vectorize的，一次执行31或者32个数效率是一样的，但是如果写一个branch出来反而会损耗性能，所以这里不新增分支
![15](images/halide/vectorize.png)
- 目前使用的优化里面都没有使用到`locality`，使用`tile`来实现`locality`;在下面的调度策略中，使用`tile`自动的将result的计算由x和y两重循环变成y,x,yi,xi四重循环，对于xi和yi内层循环的大小由`tile`指定为xi=128，yi=24；对于这个tile大小的选择是根据多次实验得出的较优的结果。单独的`tile`是没有效果的；这里结合了`compute_at`：把producing func loop嵌入到consuming func loop中；如下的处理中可以使input_16,blur_x,result的计算都能并行起来；其中用到的buffer，也是halide自身申请的stack；
![16](images/halide/compute_at_tile.png)

- 在上面调度策略的基础上增加parallel的策略，可以得到更好的性能
![17](images/halide/parallel.png)

## Automatic scheduling
找一个合适的schedule更像是一个艺术而不是科学工程，并不需要开发者拥有很多的专业知识去判断哪些schedule更好；所以可以定义一个scheduling的搜索空间；使用auto-scheduling技术遍历整个搜索空间找到最优的scheduling；如下是已经有的一些auto-scheduling的技术；这些都是出自论文的名字；其中Li2018是目前仅有的支持gpu的，Adams2019后续有计划支持gpu;
![18](images/halide/auto-scheduling01.png)

- 下面是admas2019自动搜索的结果，可以看出来，性能已经比较好了
![18](images/halide/adams2019.png)

## Halide backend
Halide 依赖LLVM的基础设施；Halide Algorithm和Halide Schedule组合生成Halide IR；Halide IR经过pass变换之后转换成LLVM IR（即LLVM bitcode），然后编译成向量化的x86或者arm 代码，或者是graphs of cuda kernels
![19](images/halide/backend.png)

## Halide frontend
![20](images/halide/frontend.png)
## Halide runtime
### JIT
![21](images/halide/jit.png)
- 使用JIT方式的实际工程代码如下：
![22](images/halide/workingjit01.png)
其中`result.compile_jit()`会invoke llvm，然后在`result.realize()`中实际运行编译的pipeline
### AOT
![23](images/halide/aot.png)
![24](images/halide/workingaot.png)
其中`HALIDE_REGISTER_GENERATOR(Blur, blur)`用来将classname和function name进行注册，使后面的main函数可以直接调用function name：blur
### cmake
![25](images/halide/buildcommand.png)
![26](images/halide/cmake.png)
### runtime
- 核心思想就是可以用户自己替换；qualcomm在其hexagon dsp的sdk中有提供一个版本比较老的Halide
![27](images/halide/runtime.png)
## Overall
Halide 10.0.0版本包含有adams2019
![28](images/halide/overall.png)

## questions
- halide 是为image写的，但是现在已经支持machine leaning和科学计算
- aot方式是在embedded设备中是将genrator生成的binary shipped到device中
- Halide前段不支持c，但是genrator生成的代码可以在c app中使用
## Referance
[cppcon-halide](https://www.bilibili.com/video/BV1YA411J7Pe?p=18)
![29](images/halide/referance01.png)

[roi](https://stackoverflow.com/questions/63362148/is-there-a-way-to-specifiy-a-halide-computation-that-operates-on-quartets-of-pix)