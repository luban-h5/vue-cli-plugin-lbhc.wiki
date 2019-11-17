## 自定义组件的入口文件：`index.vue`
* 即打包时候，这个文件是入口文件，即 `webapck` 中的 `entry`

> 运行 `npm run build`，`index.vue` 或 `index.js` 编译成 `index.umd.js` -> 发布到 npm 上

> 如果 入口文件是 `index.js`，需要修改下组件的 `package.json` 中的 `build` 命令，即：

```bash
"build": "vue-cli-service build --target lib --name index ./src/component/index.vue",
修改为：
"build": "vue-cli-service build --target lib --name index ./src/component/index.js",
```

* 如果需要 **自定义属性编辑器** ，可以在同级别目录新建 `editor.vue` 或者 `editor.js`
> 运行 `npm run build`，`editor.vue` 或 `editor.js` 编译成 `editor.umd.js` -> 发布到 npm 上

## 如何加载
```js
function loadComponent(`component@version`) {
  return new Promise((resolve, reject) => {
    var script = document.createElement ("script");
    script.onload = resolve
    script.type = "text/javascript";
    script.src = `https://cdn.jsdelivr.net/npm/component@version/index.umd.js`;
    document.getElementsByTagName("head")[0].appendChild(script);
  })
}
```

通过 loadComponent(component@version) 来加载自定义组件

  1. 原理是：[jsdelivr](https://github.com/jsdelivr/jsdelivr) 为所有发布到 npm 上的 public package 提供了免费 CDN 服务
  2. 格式：https://cdn.jsdelivr.net/npm/package@version/file
  3. 以加载 jQuery v3.2.1 为例：https://cdn.jsdelivr.net/npm/jquery@3.2.1/dist/jquery.min.js
  4. 回到鲁班的自定义组件中
      * 假设我们的组件名为：@luban-h5/lbp-slide(鲁班官方提供的轮播图组件)
      * 如果该组件包含了 index.vue、editor.vue，
      * 那么我们访问：https://cdn.jsdelivr.net/npm/@luban-h5/lbp-slide@0.0.1/dist/ ，
          会看到
          * 组件入口：  index.umd.js
          * 编辑器入口：editor.umd.js
      * CDN 地址
          * 入口 CDN 地址：https://cdn.jsdelivr.net/npm/@luban-h5/lbp-slide@0.0.1/dist/index.umd.js
          * 编辑器 CDN 地址：https://cdn.jsdelivr.net/npm/@luban-h5/lbp-slide@0.0.1/dist/editor.umd.js

## 参考资料
1. jsDelivr 官方文档：https://github.com/jsdelivr/jsdelivr
> jsDelivr can instantly serve any file from any npm package in the public registry.

   
