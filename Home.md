Welcome to the springMongo wiki!
spring boot + spring mvc 时：application.properties  中配置的spring.mvc.view.prefix 只能访问根目录，不能访问二级及以下目录
解决办法：添加
`@configuration ApplicationConfigurerAdapter
@Bean
public InternalResourceViewResolver viewResolver() {
    InternalResourceViewResolver resolver = new InternalResourceViewResolver();
    resolver.setViewClass(org.springframework.web.servlet.view.JstlView.class);
    resolver.setPrefix("/WEB-INF/view/");
    resolver.setSuffix(".jsp");
    return resolver;
}`
``