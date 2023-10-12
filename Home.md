## Welcome to the kelechang wiki!
#####  Spring IOC自动装配模式autowiremode（定义在BeanDefinition中）
> AUTOWIRE_NO :有了@autowired才自动装配，否则不会

> AUTOWIRE_BY_NAME :不需要@autowired 也会自动装配

> AUTOWIRE_BY_TYPE :不需要@autowired 也会自动装配

> AUTOWIRE_CONSTRUCTOR

如果你需要为所有的Bean配置相同的autowire属性，有个办法可以简化这一操作。
在根元素Beans上增加属性default-autowire="byType"。
<beans default-autowire="byType">