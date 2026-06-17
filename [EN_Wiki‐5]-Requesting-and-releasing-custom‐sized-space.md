If you want to be like C and let the programmer decide the number of bytes for the allocated memory space, then you can achieve this effect by using pool_ptr<char, Array>: 

#include"pool.h"

int main()

{

    // (1) Request memory 

    xzh::pool_ptr<A, Array> ptr = xzh::PoolMalloc(ADataType(char), 4);  // This way, the space is allocated. Each character occupies one byte. Just specify the required number of bytes. 

    int* pr=(int*)(ptr.GetPtr()); // Obtain the native pointer 

    *pr=2; // Assignment 

    // (3) Release memory 

    xzh::PoolFree(ptr); // Release space 

    return 0;

}