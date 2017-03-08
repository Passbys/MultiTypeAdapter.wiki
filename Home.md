# 优雅的实现 

我们的核心目的就是三个

避免类的类型检查与类型转型
增强Adapter的扩展性
增强Adapter的可维护性
前文提到了，当列表中类型增加或减少时Adapter中主要改动的就是getItemViewType、onCreateViewHolder、onBindViewHolder这三个方法，因此，我们就从这三个方法中开始着手。

Talk is cheap. Show me the code，围绕以上几点

当列表中增加类型时：

为该类型创建实现了Visitable接口的Model类
创建继承于BaseViewHolder的ViewHolder（与Model类对应）
为TypeFactory增加type方法（与Model类对应） ，同时TypeFactoryForList 实现该方法
为TypeFactoryForList增加与列表类型对应的资源ID参数
修改TypeFactoryForList 中的createViewHolder方法
可以看到，虽然Adapter中的代码量减少，但总体的代码量并没减少（可能还增多了），但是和好处比起来，增加一点代码量还是值得的

拓展性——Adapter并不关心不同的列表类型在列表中的位置，因此对于Adapter来说列表类型可以随意增加或减少，我们只需要维护好数据源即可。
可维护性——不同的列表类型由不同的ViewHolder维护，相互之间互不干扰；对类型的管理都在TypeFactoryForList 中，TypeFactoryForList 中的代码量少，代码简洁，维护成本低。
避免了类的类型检查与类型转型

[源代码地址](https://github.com/Passbys/MultiTypeAdapter)
