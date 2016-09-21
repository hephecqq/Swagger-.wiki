1.
 添加配置 添加一个ApplicationInitializer类,用于配置DispatchServlet启动.
2.
 在工程下的resources文件夹下新建一个spring的文件夹,并新建一个dispatcher-servlet.xml的spring mvc的配置文件.
3.
 添加一个SwaggerConfig类,用于配置Swagger接口的说明
4.
 新建Controller
5.
 为了能让Swagger能够扫描Spring mvc中定义的Controller,我们需要在mvc配置文件里定义扫描的路径和相关的bean
6.
 添加Swagger ui(在github上下载SwaggerUI项目)将dist下所有的内容拷贝到本地项目apidoc/web下面
7.
 打开目录下的index.html文件，找到代码片段url = "http://petstore.swagger.io/v2/swagger.json";修改为“/apidoc/v2/api-docs”
