`#include <iostream>
#include <chrono>
#include <vector>
#include <list>
#include <map>
#include <random>
#include <iomanip>
#include <cassert>
#include <numeric>
#include <algorithm>

// 你的内存池头文件
#include "pool.h"
using namespace xzh;

// ==================== 测试对象定义 ====================

// 极小型 (4字节)
struct TinyObject {
    char data[4];
    TinyObject() { data[0] = 'T'; }
};

// 小型 (8字节)
struct SmallObject {
    int id;
    char data[4];
    SmallObject() : id(0) { data[0] = 'S'; }
};

// 中型 (32字节)
struct MediumObject {
    int id;
    float value;
    char data[20];
    MediumObject() : id(0), value(0.0f) {}
};

// 较大型 (64字节)
struct LargeObject {
    int id;
    double value;
    char data[48];
    LargeObject() : id(0), value(0.0) {}
};

// 边界型 (128字节，刚好在管理边界)
struct BoundaryObject {
    char data[128];
    BoundaryObject() { data[0] = 'B'; }
};

// 超大对象 (256字节，超过管理范围)
struct HugeObject {
    char data[256];
    HugeObject() { data[0] = 'H'; }
};

// 复杂对象
struct ComplexObject {
    std::vector<int> vec;
    std::string str;
    int id;
    ComplexObject() : vec(5, 42), str("test"), id(0) {}
};

// ==================== 内存统计 ====================

#ifdef _WIN32
#include <windows.h>
#include <psapi.h>

size_t GetCurrentMemoryUsage() {
    PROCESS_MEMORY_COUNTERS pmc;
    if (GetProcessMemoryInfo(GetCurrentProcess(), &pmc, sizeof(pmc))) {
        return pmc.WorkingSetSize;
    }
    return 0;
}
#else
#include <sys/resource.h>

size_t GetCurrentMemoryUsage() {
    struct rusage usage;
    getrusage(RUSAGE_SELF, &usage);
    return usage.ru_maxrss * 1024;
}
#endif

// ==================== 测试类 ====================

class ComprehensiveTest {
public:
    struct TestResult {
        std::string name;
        long long sys_time_ms;
        long long pool_time_ms;
        double speedup;
        size_t sys_memory_delta;
        size_t pool_memory_delta;
    };

    // 1. 基础吞吐量测试（不同大小对象）
    static void TestThroughput() {
        std::cout << "\n" << std::string(60, '=') << "\n";
        std::cout << "1. 基础吞吐量测试 (100万次分配+释放)\n";
        std::cout << std::string(60, '=') << "\n";

        const int COUNT = 1000000;

        auto test_size = [&](const char* name, size_t size, int count) {
            // 系统版本
            auto start = std::chrono::high_resolution_clock::now();
            std::vector<void*> sys_ptrs;
            sys_ptrs.reserve(count);
            for (int i = 0; i < count; ++i) {
                sys_ptrs.push_back(malloc(size));
            }
            for (auto p : sys_ptrs) free(p);
            auto sys_time = std::chrono::duration_cast<std::chrono::milliseconds>(
                std::chrono::high_resolution_clock::now() - start).count();

            // 内存池版本
            start = std::chrono::high_resolution_clock::now();
            std::vector<xzh::Data<char>*> pool_ptrs;
            pool_ptrs.reserve(count);
            for (int i = 0; i < count; ++i) {
                // 直接使用 Malloc/Free 测试原始内存池性能
                void* p = Malloc(size);
                pool_ptrs.push_back((xzh::Data<char>*)p);
            }
            for (auto p : pool_ptrs) Free(p, size);
            auto pool_time = std::chrono::duration_cast<std::chrono::milliseconds>(
                std::chrono::high_resolution_clock::now() - start).count();

            double speedup = (double)sys_time / pool_time;
            std::cout << std::left << std::setw(20) << name
                << "大小: " << std::setw(6) << size << "字节 | "
                << "系统: " << std::setw(5) << sys_time << "ms | "
                << "内存池: " << std::setw(5) << pool_time << "ms | "
                << "加速: " << std::fixed << std::setprecision(2) << speedup << "x\n";
            };

        test_size("TinyObject", sizeof(TinyObject), COUNT);
        test_size("SmallObject", sizeof(SmallObject), COUNT);
        test_size("MediumObject", sizeof(MediumObject), COUNT);
        test_size("LargeObject", sizeof(LargeObject), COUNT);
        test_size("BoundaryObject", sizeof(BoundaryObject), COUNT);
        test_size("HugeObject", sizeof(HugeObject), COUNT);
    }

    // 2. 对象池测试（使用 PoolNew/PoolDelete）
    static void TestObjectPool() {
        std::cout << "\n" << std::string(60, '=') << "\n";
        std::cout << "2. 对象池测试 (50万次 PoolNew/PoolDelete)\n";
        std::cout << std::string(60, '=') << "\n";

        const int COUNT = 500000;

        auto test_type = [&](const char* name, int count) {
            // 系统版本
            auto start = std::chrono::high_resolution_clock::now();
            std::vector<SmallObject*> sys_ptrs;
            sys_ptrs.reserve(count);
            for (int i = 0; i < count; ++i) {
                sys_ptrs.push_back(new SmallObject());
            }
            for (auto p : sys_ptrs) delete p;
            auto sys_time = std::chrono::duration_cast<std::chrono::milliseconds>(
                std::chrono::high_resolution_clock::now() - start).count();

            // 内存池版本
            start = std::chrono::high_resolution_clock::now();
            std::vector<xzh::Data<SmallObject>*> pool_ptrs;
            pool_ptrs.reserve(count);
            for (int i = 0; i < count; ++i) {
                pool_ptrs.push_back(xzh::PoolNew(DataType(SmallObject)));
            }
            for (auto p : pool_ptrs) xzh::PoolDelete(p);
            auto pool_time = std::chrono::duration_cast<std::chrono::milliseconds>(
                std::chrono::high_resolution_clock::now() - start).count();

            double speedup = (double)sys_time / pool_time;
            std::cout << std::left << std::setw(25) << name
                << "系统: " << std::setw(5) << sys_time << "ms | "
                << "内存池: " << std::setw(5) << pool_time << "ms | "
                << "加速: " << std::fixed << std::setprecision(2) << speedup << "x\n";
            };

        test_type("SmallObject PoolNew/Delete", COUNT);
    }

    // 3. 批量分配测试
    static void TestBatchAllocation() {
        std::cout << "\n" << std::string(60, '=') << "\n";
        std::cout << "3. 批量分配测试 (每次100个，共1000批次)\n";
        std::cout << std::string(60, '=') << "\n";

        const int BATCH_SIZE = 100;
        const int BATCH_COUNT = 1000;
        const int TOTAL = BATCH_SIZE * BATCH_COUNT;

        // 系统版本
        auto start = std::chrono::high_resolution_clock::now();
        for (int i = 0; i < BATCH_COUNT; ++i) {
            std::vector<SmallObject*> batch;
            batch.reserve(BATCH_SIZE);
            for (int j = 0; j < BATCH_SIZE; ++j) {
                batch.push_back(new SmallObject());
            }
            for (auto p : batch) delete p;
        }
        auto sys_time = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::high_resolution_clock::now() - start).count();

        // 内存池版本
        start = std::chrono::high_resolution_clock::now();
        for (int i = 0; i < BATCH_COUNT; ++i) {
            std::vector<xzh::Data<SmallObject>*> batch;
            batch.reserve(BATCH_SIZE);
            for (int j = 0; j < BATCH_SIZE; ++j) {
                batch.push_back(xzh::PoolNew(DataType(SmallObject)));
            }
            for (auto p : batch) xzh::PoolDelete(p);
        }
        auto pool_time = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::high_resolution_clock::now() - start).count();

        std::cout << "总分配次数: " << TOTAL << "\n";
        std::cout << "系统: " << sys_time << " ms\n";
        std::cout << "内存池: " << pool_time << " ms\n";
        std::cout << "加速比: " << std::fixed << std::setprecision(2)
            << (double)sys_time / pool_time << "x\n";
    }

    // 4. 碎片化压力测试 (修复版)
    static void TestFragmentation() {
        std::cout << "\n" << std::string(60, '=') << "\n";
        std::cout << "4. 碎片化压力测试 (随机大小分配释放)\n";
        std::cout << std::string(60, '=') << "\n";

        const int OPERATIONS = 100000;
        std::random_device rd;
        std::mt19937 gen(rd());
        std::uniform_int_distribution<> size_dist(0, 3);
        std::uniform_int_distribution<> free_dist(0, 99);

        size_t sizes[] = { 8, 32, 64, 128 };

        // 系统版本
        size_t mem_before = GetCurrentMemoryUsage();
        std::vector<void*> sys_ptrs;
        std::vector<size_t> sys_sizes;  // ✅ 记录每个指针的大小
        sys_ptrs.reserve(OPERATIONS / 2);
        sys_sizes.reserve(OPERATIONS / 2);

        for (int i = 0; i < OPERATIONS; ++i) {
            int idx = size_dist(gen);
            size_t size = sizes[idx];
            void* p = malloc(size);
            sys_ptrs.push_back(p);
            sys_sizes.push_back(size);

            if (sys_ptrs.size() > 1000 && free_dist(gen) < 30) {
                int free_idx = free_dist(gen) % sys_ptrs.size();
                free(sys_ptrs[free_idx]);
                sys_ptrs[free_idx] = sys_ptrs.back();
                sys_ptrs.pop_back();
                sys_sizes[free_idx] = sys_sizes.back();
                sys_sizes.pop_back();
            }
        }
        for (size_t i = 0; i < sys_ptrs.size(); ++i) {
            free(sys_ptrs[i]);
        }
        size_t mem_after = GetCurrentMemoryUsage();

        // 内存池版本
        size_t pool_mem_before = GetCurrentMemoryUsage();
        std::vector<void*> pool_ptrs;
        std::vector<size_t> pool_sizes;  // ✅ 记录每个指针的大小
        pool_ptrs.reserve(OPERATIONS / 2);
        pool_sizes.reserve(OPERATIONS / 2);

        for (int i = 0; i < OPERATIONS; ++i) {
            int idx = size_dist(gen);
            size_t size = sizes[idx];
            void* p = Malloc(size);
            pool_ptrs.push_back(p);
            pool_sizes.push_back(size);

            if (pool_ptrs.size() > 1000 && free_dist(gen) < 30) {
                int free_idx = free_dist(gen) % pool_ptrs.size();
                Free(pool_ptrs[free_idx], pool_sizes[free_idx]);  // ✅ 使用正确的大小
                pool_ptrs[free_idx] = pool_ptrs.back();
                pool_ptrs.pop_back();
                pool_sizes[free_idx] = pool_sizes.back();
                pool_sizes.pop_back();
            }
        }
        for (size_t i = 0; i < pool_ptrs.size(); ++i) {
            Free(pool_ptrs[i], pool_sizes[i]);  // ✅ 使用正确的大小
        }
        size_t pool_mem_after = GetCurrentMemoryUsage();

        std::cout << "操作次数: " << OPERATIONS << "\n";
        std::cout << "系统 内存变化: " << (mem_after - mem_before) / 1024 << " KB\n";
        std::cout << "内存池 内存变化: " << (pool_mem_after - pool_mem_before) / 1024 << " KB\n";
    }

    // 5. pool_ptr 完整功能测试
    static void TestPoolPtr() {
        std::cout << "\n" << std::string(60, '=') << "\n";
        std::cout << "5. pool_ptr 智能指针功能测试\n";
        std::cout << std::string(60, '=') << "\n";

        // 创建对象
        auto data = xzh::PoolNew(DataType(MediumObject));
        xzh::pool_ptr<MediumObject> ptr(data);

        // 测试箭头操作符
        ptr->id = 12345;
        ptr->value = 3.14159f;
        std::cout << "✓ ptr->id = " << ptr->id << "\n";
        std::cout << "✓ ptr->value = " << ptr->value << "\n";

        // 测试解引用
        (*ptr).id = 54321;
        std::cout << "✓ (*ptr).id = " << (*ptr).id << "\n";

        // 测试拷贝构造
        xzh::pool_ptr<MediumObject> ptr2(data);
        std::cout << "✓ 拷贝构造成功\n";

        // 测试赋值
        xzh::pool_ptr<MediumObject> ptr3;
        ptr3 = data;
        std::cout << "✓ 赋值成功\n";

        // 测试比较
        if (ptr == ptr2 && ptr2 == ptr3) {
            std::cout << "✓ 相等比较正确\n";
        }

        // 测试释放
        xzh::PoolDelete(ptr);
        std::cout << "✓ 释放成功\n";
    }


    // 6. 不同对象类型测试
    static void TestDifferentTypes() {
        std::cout << "\n" << std::string(60, '=') << "\n";
        std::cout << "6. 不同对象类型测试\n";
        std::cout << std::string(60, '=') << "\n";

        // int 类型
        auto int_data = xzh::PoolNew(DataType(int));
        xzh::pool_ptr<int> int_ptr(int_data);
        *int_ptr = 100;
        std::cout << "✓ int: " << *int_ptr << "\n";
        xzh::PoolDelete(int_ptr);

        // double 类型
        auto double_data = xzh::PoolNew(DataType(double));
        xzh::pool_ptr<double> double_ptr(double_data);
        *double_ptr = 3.14159;
        std::cout << "✓ double: " << *double_ptr << "\n";
        xzh::PoolDelete(double_ptr);

        // 复杂类型
        auto complex_data = xzh::PoolNew(DataType(ComplexObject));
        xzh::pool_ptr<ComplexObject> complex_ptr(complex_data);
        complex_ptr->id = 999;
        complex_ptr->vec.push_back(100);
        complex_ptr->str = "hello";
        std::cout << "✓ ComplexObject: id=" << complex_ptr->id
            << ", vec.size()=" << complex_ptr->vec.size()
            << ", str=" << complex_ptr->str << "\n";
        xzh::PoolDelete(complex_ptr);
    }
};

// ==================== 主函数 ====================

int main() {
    std::cout << "\n";
    std::cout << "╔════════════════════════════════════════════════════════════╗\n";
    std::cout << "║           XZH Memory Pool - Comprehensive Test            ║\n";
    std::cout << "║                    Release Mode Performance               ║\n";
    std::cout << "╚════════════════════════════════════════════════════════════╝\n";

    try {
        ComprehensiveTest::TestThroughput();
        ComprehensiveTest::TestObjectPool();
        ComprehensiveTest::TestBatchAllocation();
        ComprehensiveTest::TestFragmentation();
        ComprehensiveTest::TestPoolPtr();
        ComprehensiveTest::TestDifferentTypes();

        std::cout << "\n" << std::string(60, '=') << "\n";
        std::cout << "                    所有测试完成！                        \n";
        std::cout << std::string(60, '=') << "\n";

    }
    catch (const std::exception& e) {
        std::cerr << "错误: " << e.what() << std::endl;
        return 1;
    }

    return 0;
}


`