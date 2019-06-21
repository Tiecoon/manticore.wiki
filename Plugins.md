# Plugins

To implement a plugin that uses event callbacks

```Python
from manticore.core.plugin import Plugin

class CustomPlugin(Plugin):
	def will_run_callback(self):
		print("started running")
```

The full list of callbacks can be found [here](https://manticore.readthedocs.io/en/latest/plugins.html).
