vue3+vite+ts在接口上的使用

1. 在view文件夹内写好这部分vue模块文件，使用async=>await的函数结构，完成请求访问。

2. 在network路径下，定义caseList类型接口，使用函数时，为其指定类型
![alt text](ALL_img/image.png)

3. 即应有两个接口数据，一个负责传递参数的类型，一个负责列表本身的数据类型

4. 接口类型可以用<>形式，表面对象类型
