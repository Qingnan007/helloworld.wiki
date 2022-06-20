Python __str__() 方法

def __str__(self):
	return '(%s, %s)' % (str(self.x), str(self.y))
    
    
### 当使用print输出对象的时候，只要自己定义了__str__(self)方法，那么就会打印从在这个方法中return的数据
### __str__方法需要返回一个字符串，当做这个对象的描写
