## 基础数据类型
- 基础类型
- 复合类型
    - 数组
    - 结构体
- 引用类型
    - 指针
    - 切片
    - 字典
    - 函数
    - 通道
- 接口类型

## 数字
### 浮点数
    优先使用float64。float32的有效bit位只有23个，其它的bit位用于指数和符号；当整数大于23bit能表达的范围时，float32的表示将出现误差。

    如果一个函数返回的浮点数结果可能失败，最好的做法是用单独的标志报告失败，像这样
    ```go
    func compute() (value float64, ok bool) {
    // ...
    if failed {
        return 0, false
    }
    return result, true
    }
    ```
## 接口
- 保存了`nil`具体值的接口其自身并不为`nil`