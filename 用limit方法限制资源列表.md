#### controller下写限制有问题么？
&emsp;&emsp;超级管理员、供应商都有'查看合同'的权限，当访问他们合同列表页面时应该返回哪些合同呢？原来我们在controller中经常写的代码如下：

    def index
      @contracts = if current_user.is_admin?
                     Contract.all
                   elsif current_user.is_purchaser?
                     Contract.where(purchaser: current_user.purchaser)
                   elsif current_user.is_supplier?
                     Contract.where(purchaser: current_user.supplier)
                   else
                     Contract.none
                   end
    end

&emsp;&emsp;这样写出来的代码，在controller中显得非常笼长混乱，并且在这个controller中的多个action或者跨controller的@contracts的获取，都不能复用这段代码。


#### limit方法
&emsp;&emsp;can_play的`limit`方法解决了个问题。在resources.rb文件中写入如下代码：

	# resource.rb
	class Resources
		include CanPlay
		
		group Contract do |klass|
			limit do
				if user.is_admin?
					klass.all
				elsif user.is_purchaser?
					klass.where(purchaser: user.purchaser)
				elsif user.is_supplier?
					klass.where(supplier: user.supplier)
                                end
			end
		
		end
	
	end
	
&emsp;&emsp;由此在controller下原有的隆长代码可以改为：

    def index
    	@contracts = play_resources.contracts
    end	
    
&emsp;&emsp;在play_resources对象上自动生成了contracts方法。返回的值则是resource文件中，contracts这个group的limit代码块下返回的内容（和原有的controller中的‘if else
’代码块返回的值相同）。

&emsp;&emsp;在resource.rb文件中的`group`方法是什么作用呢？它是一个用于对资源做分组的宏。group方法可以仅接一个类或模型，在其后再接一个代码块，并把刚才传给group的类或模型，传给这个代码块。也就是在此处`klass`形参指向的是Contract类。group就像是一个容器，在它代码块内部的limit方法以及之后将介绍的collection、member方法，指向的资源都是当前这个group的klass。并且在前端给角色赋予权限时，我们需要将权限根据资源分组，否则不同资源下可能会出现很多同名的权限了。所以group必不可少。

&emsp;&emsp;在group的代码块内，limit又起了什么作用呢？limit方法其实是可以带一个参数的，只不过默认是可以不带的，不带时，默人的参数就是`klass.to_s.pluralize`后的值，有命名空间的klass，如'Backend::Contract'，产生的名称会是backend_contracts，而此处的名称是'contracts'。limit方法会在controller和view下的对象,`play_resources`下产生动态的方法，如此处方法名是'contracts'。它返回的对象是传入的limit的代码块，动态调用的值。所谓动态调用，也就是每个前端到来的request，limit后的代码块都会执行一遍。


&emsp;&emsp;在limit的代码块内，有个user变量，是注入的变量，在此处没有显式的定义。它指向的是当前用户，也就是常说的current_user。
#### 写多个limit，而且还能带参数？
&emsp;&emsp;在group下并不是说只能有一个limit语句，其实可以有无数个limit语句。

	# resource.rb
	class Resources
		include CanPlay
		
		group Contract do |klass|
			limit do
				if user.is_admin?
					klass.all
				elsif user.is_purchaser?
					klass.where(purchaser: user.purchaser)
				elsif user.is_supplier?
					klass.where(supplier: user.supplier)
				end
			end
			
			# limit 方法是可以带名称。
			limit :contract_for_admin do 
				if user.is_admin?
					klass.all
				else
					klass.none
				end
			end
			
			# limit方法的代码块也是可以带参数的。
			limit :contract_in_subpackage do |supackage|
				if user.is_admin?
					klass.where(subpackage: subpackage)
				elsif user.is_purchaser?
					klass.where(purchaser: user.purchaser).where(subpackage: subpackage)
				elsif user.is_supplier?
					klass.where(supplier: user.supplier).where(subpackage: subpackage)
				end
			end
		end
	
	end


&emsp;&emsp;这里面每个limit都会在play_resources下生成一个方法。而其中'contract_in_subpackage'的代码块传入了形参，这样我们在controller中的调用也是可以传入参数的，代码如下：。


    def index
    	@subpackage
      	@contracts = play_resources.contract_in_subpackage(@subpackage)
    end	



