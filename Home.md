/**
 * 处理网络请求，timeout 是网络请求超时之后返回，默认 10s 可自行修改
 * @param params
 */
function requestHandle(params) {
  try {
    return Promise.race([
      fetchPromise(params),
      new Promise((resolve, reject) => {
        setTimeout(() => {
          reject(new Error('网络状况不太好，再刷新一次？'))
        }, TIMEOUT)
      })
    ])
  } catch (error) {
    [console](javascript:volid(0)).log(error)
  }
}

export default {
  post: function (url, params) {
    return requestHandle({
      method: 'post',
      url: url,
      data: params
    })
  },
  get: function (url, params) {
    return requestHandle({
      method: 'get',
      url: queryString(url, params)
    })
  },
  put: function (url, params) {
    return requestHandle({
      method: 'put',
      url: url,
      data: params
    })
  }
  // 如果，method 您需要更多类型，可自行添加更多方法；
}
v-model 双向绑定的原理是什么？
