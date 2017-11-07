
//java开发工具 下载地址http://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/oxygenr

java的三种注释：// 单行, /*  */ 多行,/**  */多行
/*  */就是ctrl+shift+/     取消是 ctrl+shift+\
/** */最简单了，，打/**然后回车，就可以出来全部的了




/*
编写Java程序时，应注意以下几点：
每个java程序至少有一个主类（含main()方法的类，是程序开始执行的位置，类的入口点
Java是大小写敏感的
包名全部小写
所有的类类名的首字母应该大写。如果类名由若干单词组成，那么每个单词的首字母应该大写
所有的变量名/方法名都应该以小写字母开头。如果方法名含有若干单词，则后面的每个单词首字母大写
常量名全部大写
源文件名必须和类名相同。当保存文件的时候，你应该使用类名作为文件名保存,文件名的后缀为.java。（如果文件名和类名不相同则会导致编译错误）

所有命名规则必须遵循以下规则：
1)、名称只能由字母、数字、下划线、$符号组成
2)、不能以数字开头




pubilc(其他包的类或子类公共可见)>protected（同包其他类或子类可见>private（本类私有可见）
pubilc,protected ,private 修饰类，成员变量，成员方法（权限修饰符）
static  修饰方法，变量，常量  为共享方法和数据（静态修饰符）
void    修饰方法，表示方法无返回值（返回值修饰符）
final    修饰常量 在整个程序当中，只能被赋值一次一直不会改变，为所有的对象共享（常量修饰符）
abstract  修饰抽象类

在cmd中运行txt写的java程序：
javac.exe程序是用于编译java源代码,java.exe程序是用于执行后缀为class的代码
CLASSPATH可不配置，不影响运行

*/

//导入
import 包名.* //导入包中所有的类
import 包名.类名//导入包中指定类

//定义包
package 包名
//定义一个类
[权限修饰符] class 类名{}
//创建一个类并继承某类
public class 类名B extends/implements  类名A{}
//定义一个方法
权限修饰符[static] 返回值类型 方法名(参数类型 参数名){
    ...
    方法体
    ...
    return 返回值;
}



/*
java类有两种方法
一种是类方法就是用static修饰的（静态方法），类名.方法名的方式调用/实例.方法名的方式调用
一种是没有static修饰的方法（实例方法），实例.方法名的方式调用
*/

//返回值类型是某类的方法
public Arguments getDefaultParameters();设置可用参数及的默认值；
//参数类型是某类的方法
public void setupTest(JavaSamplerContext arg0)：每个线程测试前执行一次，做一些初始化工作；
//返回值类型是某类，参数类型是某类的方法
public SampleResult runTest(JavaSamplerContext arg0)：开始测试，从arg0参数可以获得参数值；
public void teardownTest(JavaSamplerContext arg0)：测试结束时调用；
