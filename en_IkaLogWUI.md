# IkaLog WebUI

IkaLog WebUI is Web Browser-based console for IkaLog. 


## How to try it

* Checkout dev branch.
* Create IkaConfig.py.

```
INPUT_SOURCE='ui'
OUTPUT_PLUGINS.append('RESTAPIServer')
OUTPUT_ARGS['RESTAPIServer'] = {'bind_addr': '0.0.0.0'}
```

* Run IkaLog with --keep_alive option.
* You should see RESTAPIServer(not web console) at localhost:8.8.8.8
* Get ikalog-web-ui-dev repo from https://github.com/fetus-hina/ikalog-webui-dev
* Browse ikalog-webui-dev/index.html
