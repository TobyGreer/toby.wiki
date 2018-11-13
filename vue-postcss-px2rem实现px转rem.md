1. 安装 lib-flexible postcss-px2rem postcss  postcss-loader
1. webpack.base.conf.js以下配置
const webpack = require('webpack')
* module添加
plugins: [
    new webpack.LoaderOptionsPlugin({
      vue: {
        postcss: [require('postcss-px2rem')({remUnit: 37.5, propWhiteList: []})]
      },
    })
  ],
* rules添加
{
        test: /\.(css|less|scss)(\?.*)?$/,
        loader: 'style-loader!css-loader!postcss-loader'
}
3. 在main.jsimport 'lib-flexible/flexible'重新启动，配置生效

* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * 
在rules添加这段会导致项目报错，去掉则恢复正常；所以这段是不需要的
{
        test: /\.(css|less|scss)(\?.*)?$/,
        loader: 'style-loader!css-loader!postcss-loader'
}