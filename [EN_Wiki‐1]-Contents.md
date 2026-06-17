The main contents in the library are as follows: 

(1) Memory Pool Function: 

PoolNew // Allocate the corresponding space and call its default constructor 

PoolMalloc // Just allocates the corresponding space 

PoolDelete // Release the corresponding space and call its destructor 

PoolFree // Just frees up the corresponding space 

(2) Function Macro 

DataType // Applicable in general cases and used in conjunction with corresponding memory pool functions 

ADataType // Applicable to array situations, used in conjunction with corresponding memory pool functions 

SDataType // Applicable in cases where there is no default constructor. Used in conjunction with the corresponding memory pool functions. 

(3) pool_ptr series of classes 

pool_ptr<T, xzh::Normal> // Suitable for situations where normal objects are allocated and deallocated 

pool_ptr<T, xzh::Array> // applicable for situations where array objects are allocated and deallocated 

pool_ptr<T, xzh::Special> // Suitable for situations where objects without default constructors need to be allocated and deallocated 

Note: The pool_ptr can omit the second template parameter. The default value is Normal. If it is for other special cases, it is necessary to explicitly specify it. 

(4) Declaration of built-in functions for the pool_ptr series of classes 

// Take the example of pool_ptr<T, xzh::Normal> 

pool_ptr();

pool_ptr(Data* data);

pool_ptr<T, IsSpecial>& operator=(Data* data);

bool operator==(const pool_ptr<T, IsSpecial>& ptr);

bool operator! =(const pool_ptr<T, IsSpecial>& ptr);

T& operator*(); // Dereference 

T* operator->(); // Access the members of the target value pointed to by the access operation 

Data* GetData() const;

T* GetPtr(); // Obtain the native pointer 