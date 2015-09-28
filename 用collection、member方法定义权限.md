&emsp;&emsp;group内的collection方法和member方法，都是权限控制方法，从他们的名字就能猜出他们有什么区别。collection方法是用于限制用户对某类资源的访问权限，member是用来限制用户对单个资源的访问权限。

#### Resource里

	class Resources
		include CanPlay
		
		group Contract do |klass|
			# 描述某个用户是否可以查看合同列表、创建合同。
		    collection [:list, :create] do
		      user.is_admin?
		    end
	
			# 描述某个用户是否可以查看、更新某个合同。
		    member :read do |obj|
		      if user.is_admin?
		        true
		      elsif user.role? '供应商'
		        obj.supplier.is? user.supplier
		      elsif user.role? '采购人'
		        obj.purchaser.is? user.purchaser
		      else
		        false
		      end
		    end
		
		end
	
	end
	
	
&emsp;&emsp;member方法的代码块可以带一个形参，指向某个Contract的对象。而collection方法，不带形参，直接控制用户对Contract这个类的访问权限。

&emsp;&emsp;两个方法的代码块内部都被注入了一个user变量，调用它，能直接访问当前用户，也就是current_user。他们可以接一个操作名称的数组或者单个操作名称，如`[:list, :create]`或者`:read`，操作的意义都是一样的，只不过传数组，can_play会帮我们对操作名称列表进行迭代定义，少写一些相同代码。如果list、create操作所带的代码块会不同，则需要拆开来写。

&emsp;&emsp;当rails加载Resources这个类之后，collection、member方法会给我生成'权限控制对象'。用can_play.resources可以返回所有resources的列表。该类对象的基本字段有name、behavour、klass等。其中name是名称。在Contract的group下`member :read `会生成name为read_contracts的对象，而behavour存储了紧随其后的代码块。每次在判断某用户是否有操作某对象或某类对象的权限时，都会调用到这些代码块。然而代码块并不是必须的，只有需要做更加精细的控制时，才需要加入代码块。


#### controller里
	
&emsp;&emsp;在controller里面，我们可以用cancancan的authorize！方法来限制权限，代码如下：

    def index
      authorize! :list, Contract
      @contracts = play_resources.contracts
    end
    
&emsp;&emsp;当代码运行至`authorize! :list, Contract`时，rails先判断current_user的当前角色在role_resources中是否有名`list_contracts`的权限，如果没有，则直接没有权限的错误。如果有，会继续调用之前定义的如下代码块：

	collection [:list, :create] do
      user.is_admin?
    end
   
&emsp;&emsp; 代码块中的user就是current_user。如果判断发现不是管理员，代码块返回了true，则权限验证通过，否则还是会抛出一个无权限访问的报错。也就是说现在权限的判断分成两步，首先在数据库存储的role_resources表层面，查看你这个角色是否被赋予了某个权限。接着还得看看代码块所写的详细限制是否能够通过。

&emsp;&emsp; collection方法描述的是用户对类资源的操作权限，例如查看合同列表。而member描述的是用户对单个资源的操作权限，如查看某个合同。在controller中的判断的写法也略有不同。对应collection写的是`authorize!(:list, Contract)`， 对应member写的是`authorize!(:list, @contract)`。对单个资源的操作权限的判断，controller中的代码如下：

    def show
      @contract = Contract.find_by(id: params[:id])
      authorize! :list, @contract
    end

&emsp;&emsp; 从此再也不用在controller中写无数前置过滤器，来过滤恶意访问。不用再acion中写无数判断，来判断用户的身份和和权限。一个`authorize`就可以搞定。
    