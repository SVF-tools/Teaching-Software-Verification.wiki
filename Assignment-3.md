## Assignment-3 folder layout
```
$tree Assignment-3
├── Assignment-3.cpp
├── Assignment-3.h
├── CMakeLists.txt
├── Test3.cpp

```

```
$tree python
├── Assignment-3
   └── Assignment-3.py
```

Make sure to [switch your program to `assign-3`](https://github.com/SVF-tools/Teaching-Software-Verification/wiki/Installation-of-Docker,-VSCode-and-its-extensions#21-switching-programs) before coding. For python user, you can set `"program": "${workspaceFolder}/python/Assignment-3/Assignment-3.py"` in `launch.json`.

## 1. Assignment 3 task
1. Implement methods from `Z3ExampleMgr::test1()` to `Z3ExampleMgr::test7()` in class `Z3ExampleMgr` in [`Assignment-3.cpp`](https://github.com/SVF-tools/Teaching-Software-Verification/blob/main/Assignment-3/Assignment-3.cpp#L92-L369).
Or for Python user, impelment methods from `Z3Mgr.test1()` to `Z3Mgr.test10()` in [`Assignment-3.py`](https://github.com/SVF-tools/Teaching-Software-Verification/blob/main/python/Assignment-3/Assignment-3.py#L173-L523)

2. Pass the test without any assertion by [`Test3.cpp`](https://github.com/SVF-tools/Teaching-Software-Verification/blob/main/Assignment-3/Test3.cpp). For Python user, pass the tests in the `__main__` function.

3. Submit `Assignment-3.cpp` or `Assignment-3.py` to canvas.  Your implementation will be evaluated against our 10 internal tests. You will get the full marks if your code can pass them all. We have provided `Z3ExampleMgr::test0()` in `Test3.cpp` or `Assignment-3.py` as an example to help get started. 

#### *You will be working on `Assignment-3.cpp` only and there is **NO** need to modify other files under the Assignment-3 folder
SVF Z3Mgr APIs to help with your implementation [SVF Z3Mgr API](https://github.com/SVF-tools/Teaching-Software-Verification/wiki/Z3-API) or [SVF Z3Mgr Python API](https://github.com/SVF-tools/Teaching-Software-Verification/wiki/Z3-API-Python)

## 2. visualize ICFG and Debugging
Visualize ICFG by following [here](https://github.com/SVF-tools/Teaching-Software-Verification/wiki/SVFIR#4-visualize-icfg-and-pag)

You can debug by printing all the values of all expressions using `printExprValues()` method in [`Z3ExampleMgr`](https://github.com/SVF-tools/Teaching-Software-Verification/blob/main/Assignment-3/Assignment-3.h) class.

