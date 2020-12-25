# 2020/12/25

cmakeコマンドが全然上手く行かなくて、色々試した結果、以下で上手くいった。
なんとも…。

```
cmake -DCMAKE_C_COMPILER=cc -DCMAKE_CXX_COMPILER=c++ CMakeLists.txt
```