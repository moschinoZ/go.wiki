1.import “fmt”有用的包一定要倒入，没有用的一定不要导入
可以取别名eg：import io “fmt” 还有省略调用 import . “fmt”（这种方法最好不要使用）
2.可见性规则：
在调用包里的函数时一定要这样的结构：包.方法（这里的方法还有属性一定是要大写的）
在go中定义私有方法私有属性时首字母小写，共有属性首字母大写，例如在导入其他的包时调用方法
还有属性一定要大写！！！！

3.变量定义： var 变量名 类型；var 变量名 = 1（类型推断） ；a：=3
默认情况下不赋值为0不是空，bool类型为False
常量定义：const PI = 3.14
结构声明： type a struct{}
接口声明：type b interface{}

4.在main函数中一定要有main包，同理在main包一定要有main函数func main（）{}
main函数中没有参数也没有返回值
5.内置关键字25个都是小写
6.在导入包进行变量定义时都可以使用组eg：const（pi = 3.14）
7.go中bool只有True False 不可以用数字来代替，python可以
8.go中没有double，分为float32和float64
9.类型别名
type（ size int32
      rune  int32）在使用变量定义时就可以使用var b size
10._忽略。不显示