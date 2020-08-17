# THREE-CustomShaderMaterial
This library offers one class that needs to be instantiated with appropriate options.

### *CustomShaderMaterial*: Class
Creates an instance of CustomShaderMaterial.
``` lang-js
const CSM = new CustomShaderMaterial({...options});
```
| Options | Type | Description |
| ------ | ------ | ------ |
| baseMaterial | String | The type of base material to extend. Must be one from exported TYPES object. |
| vShader | Array<String> | Index 0 must be the code to be injected within main as a String. Index 1, the code to be injected outside main, i.e. Functions, uniforms, varyings and global variables. |
| uniforms | Array<Object> | An Array of objects containing custom uniforms to be passed to the shader. |
| options | Object | An Object describing various [ShaderMaterial](https://threejs.org/docs/index.html#api/en/materials/ShaderMaterial) specific options. |

