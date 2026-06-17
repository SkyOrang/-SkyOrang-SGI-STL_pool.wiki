库中主要包含以下内容：

(1)内存池函数：

PoolNew //申请相应空间，并调用其默认构造函数

PoolMalloc //只是申请相应空间

PoolDelete //释放相应空间，并调用其析构函数

PoolFree //只是释放相应空间

(2)函数宏

DataType //适用于一般情况，配合相应内存池函数使用

ADataType //适用于数组的情况，配合相应内存池函数使用

SDataType //适用于没有默认构造函数的情况，配合相应内存池函数使用

(3)pool_ptr系列类

pool_ptr<T,xzh::Normal> //适用于申请和释放一般对象的情况

pool_ptr<T,xzh::Array> //适用于申请和释放数组对象的情况

pool_ptr<T,xzh::Special> //适用于申请和释放没有默认构造函数对象的情况

注：pool_ptr可以省略第2个模板参数，默认是Normal，如果是其他特殊情况则需要显式写出

(4)pool_ptr系列类内置函数声明

//以pool_ptr<T,xzh::Normal>为例

pool_ptr();

pool_ptr(Data* data);

pool_ptr<T, IsSpecial>& operator=(Data* data);

bool operator==(const pool_ptr<T, IsSpecial>& ptr);

bool operator!=(const pool_ptr<T, IsSpecial>& ptr);

T& operator*();//解引用

T* operator->();//访问所指向目标值的成员

Data* GetData() const;

T* GetPtr(); //获取原生指针
