Welcome to the luch-request wiki!
## 说明
插件为了保证跨平台的通用性，会严格功能和uni-app request 的网站一致，有时候可能他的功能更新支持某个新特性，但是文档没有更新，这种情况，除非功能更新特别重要，否则，插件是否更新还是要取决于文档。


### 临时解决方案
插件导出的是一个 Class 类。可以使用继承来实现一些自定义特性，或者方法。举个栗子
```` js
/**
 * 原request 不能满足项目多content-type 需求，此处进行扩展
 * 注意：所有的content-type 都用小写
 */


import Request from '@/js_sdk/luch-request/luch-request/index.js'
// import {isPlainObject} from 'lodash-es'
import isPlainObject from 'lodash-es/isPlainObject'


export default class ExtendRequest extends Request {
  constructor(config = {}) {
    super(config);
  }

  /**
	 * @param {String} url - 请求地址  
	 * @param {Object} data - 请求参数
	 * @param {Object} config - 请求配置
	 */
  postForm (url, data, config = {}) {
    config.header = isPlainObject(config.header) ? config.header : {}
    config.header['content-type'] = 'application/x-www-form-urlencoded'
    return this.post(url, data, config)
  }

}

````