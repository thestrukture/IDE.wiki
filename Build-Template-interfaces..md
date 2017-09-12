# Build template interfaces

![step1](https://github.com/cheikhshift/Gopher-Sauce/raw/gh-pages/docs/docs/41.png)
1. Click on `Interfaces` within your project tree.

# Save
![step2](https://github.com/cheikhshift/Gopher-Sauce/raw/gh-pages/docs/docs/42.png)
1. Click on the yellow save button or use (ctrl-s | cmd-s)

# Controls
![step3](https://github.com/cheikhshift/Gopher-Sauce/raw/gh-pages/docs/docs/43.png)
1. Multi-purpose text field. Text used to search for an interface and new interface name.
![step4](https://github.com/cheikhshift/Gopher-Sauce/raw/gh-pages/docs/docs/44.png)
2. Click on the button with the `+` (plus) symbol to create a new interface ( with multi-purpose field filled).
![step1](https://github.com/cheikhshift/Gopher-Sauce/raw/gh-pages/docs/docs/45.png)
3. Click on the button with search symbol to search for an interface ( with multi-purpose field filled). You can always use (ctrl-f | cmd-f)

### About structs tag
The `<struct/>` tag will declare a new Go interface within within your generated Go src.
#### Attributes
- name - The name of this structure
- Innerxml - Struct field declarations.

The example below declares a Go struct named DemoGos with a sub structure called DemoChild. The struct DemoGos has attributes SomeAttr and Child. 


Whenever this interface is initialized within a template (`{{ $var := Struct_name }}`), these variables are accessible as that interface's properties.

	<gos>
		...
			<struct name="DemoChild">
				SomeOtherAttr string
			</struct>
			<struct name="DemoGos">
				SomeAttr string
				Child *DemoChild
			</struct>
		...
	</gos>

Template init with prior example : `{{ $var := DemoGos }}`