# Access & edit template pipelines

![step1](https://github.com/cheikhshift/Gopher-Sauce/raw/gh-pages/docs/docs/86.png)
1. Click on `Template pipelines` within your project tree.

# Save
![step2](https://github.com/cheikhshift/Gopher-Sauce/raw/gh-pages/docs/docs/88.png)
1. Click on the yellow save button or use (ctrl-s | cmd-s)

# Controls
![step3](https://github.com/cheikhshift/Gopher-Sauce/raw/gh-pages/docs/docs/87.png)
1. Multi-purpose text field. Text used to search for a Pipeline and new pipeline name.
![step4](https://github.com/cheikhshift/Gopher-Sauce/raw/gh-pages/docs/docs/89.png)
2. Click on the button with the `+` (plus) symbol to create a new pipeline ( with multi-purpose field filled).
![step1](https://github.com/cheikhshift/Gopher-Sauce/raw/gh-pages/docs/docs/90.png)
3. Click on the button with search symbol to search for a pipeline ( with multi-purpose field filled). You can always use (ctrl-f | cmd-f)

## About `method` tag.
Template pipeline.

### XML Attributes

	name - Specifies the name of the function. Please keep in mind that usage of this function outside of templates requires the `net_` added to name because GoS appends that prefix to avoid any method redeclaration. If you desire to write methods for strict usage outside of template files we recommend writing a normal Go package and importing it with the `<import/>` tag or creating another Go file within your project directory.
	
	return - The return type of the function. Ie: string,bool or a custom struct `DemoGos` 
	var - This is a comma delimited string of the variables you wish this function to have. Say we need a function that has two parameters `param1 string, param2 string` it will be declared `param1,param2`. Before using the variable make sure its type is defined within the method. For example to log `param1` the call would be `fmt.Println(param1.(string))`
	
	autoface - GoS has the capability of taking methods declared within objects and look for the corresponding method name, and create a Go function to mutate the corresponding object with the matching method. This feature is enabled by default to disable it for a method and have it not converted as a method to mutate an object set the attribute to false.
	limit - This is a comma delimited string to specify the object types this function will work with, if linked. For example to limit a function to DemoGos and myDemoObject this attribute will be set to `DemoGos,myDemoObject` 
	object - If this method is linked to an object this specifies the local name of the object within the function. By default it is `object`
	**InnerXml - This contains your method declarations. GoS will wrap up the inner xml data with your method attributes to create a Go func

	

Test case : Send email pipeline. The variables set in the var tag need their type declared during use. The example below we will declare a function that sends emails and returns a `bool`.		

		<gos>
			...
				<methods>
					<method name="sendEmail" var="to,from" return="bool">
					    go fmt.Println("Send Email -> " + to.(string) + " ->" + from.(string))
						return true
				</method>
				...
			</methods>
			...
		</gos>
		... Output by GoS :  
		//Generated template method
		func net_sendEmail(args ...interface{}) bool

Now we will create a template class that will output a Bootstrap alert if an email is sent and an error if not. 
Note the usage of the Pipe call although "from" is not an object and send email is not an object method.

	{{ if "from" | sendEmail "to" }}
			    {{Bootstrap_alert /{`Strong`:`Success`,`Type`:`success`, `Text` : `Email Sent`}/ }}
	{{else}}
		       {{Bootstrap_alert /{`Strong`:`Error`,`Type`:`danger`, `Text` : `Please Login`}/ }}
	{{end}}
	
Do not let the `|` scare you (known as pipe),  in our case the function parameter `"from"` becomes the last parameter of the function call and ones following the method name the first parameters, ordered in the way they are inputted. hence : `LastParam | functionName param1 param2... `.
Another way to invoke your function is  :
	
		{{if sendEmail "to" "from" }}
			  {{Bootstrap_alert /{`Strong`:`Success`,`Type`:`success`, `Text` : `Email Sent`}/ }}
		{{end}}


That Easy!!!!!!