# 简介
若你Taro3开发小程序，需要接入GrowingIO SDK可以参考该文档

## 升级说明
SaaS SDK版本要在3.7.1及以上，CDP SDK版本要在3.2.0及以上

- 本次升级便处理了xpath不准确的问题，同时支持Taro3中自定义的冒泡事件管理
- **本次升级对之前的Taro3用户来说是破坏性的，需要对圈选的内容进行重新圈选**

## 如何使用

Taro3中可以使用React，Vue2，Vue3和Nerv进行项目开发，现阶段SDK仅支持React和Vue2这两种开发框架！以下是两种框架的使用方式。

### React

#### 配置babel插件

- 安装babel-plugin-setname插件 

```
npm install --dev babel-plugin-setname
```

- 修改taro3的babel配置
```
// babel.config.js
module.exports = {
  presets: [
    ['taro', {
      framework: 'react',
      ts: true,
      loose: false
    }]
  ],
  plugins: [
    [
      "babel-plugin-setname",
      {
        includes: ['src/pages'] // 插件作用的文件夹
      }
    ]
  ]
}
```

#### 集成SDK

按照官方文档的taro集成即可

```
import Taro from '@tarojs/taro'
import gio from './utils/sdk'

gio('init', 'projectid', 'wx111', {
  debug: true,
  version: '3.2.1',
  taro: Taro
})
```

### Vue

#### 集成SDK即可

类似taro集成，不同就是要把vue添加进去，如下
```
import Taro from '@tarojs/taro'
import Vue from 'vue'
import gio from './utils/sdk'

gio('init', 'projectid', 'wx111', {
  debug: true,
  version: '3.2.1',
  taro: {
    taro: Taro,
    vue: Vue   // 加入Vue
  }
})
```