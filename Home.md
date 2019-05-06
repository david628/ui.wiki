<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta name="theme-color" content="#000000" />
    <link rel="manifest" href="%PUBLIC_URL%/manifest.json" />
    <title>前端学习路线</title>
    <style type="text/css">
      table {
        width: 100%;
        height: 100%;
        border: 1px solid #ddd;
      }
      table thead th {
        padding: 10px;
        border-right: 1px solid #ddd;
        border-bottom: 1px solid #ddd;
        text-align: center;
        background: #eee;
      }
      table td {
        padding: 10px;
        border-right: 1px solid #ddd;
        border-bottom: 1px solid #ddd;
      }
    </style>
  </head>
  <body>
    <table border="0" cellpadding="0" cellspacing="0">
      <thead>
        <tr>
          <th width="200px">学习大纲</th>
          <th>学习内容</th>
          <th width="200px">学习计划</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td rowspan="3">主流框架</td>
          <td>react (jsx语法、生命周期、事件绑定this指向和传参的几种方式、单向数据绑定、组件间通信)</td>
          <td>7天</td>
        </tr>
        <tr>
          <td>react-router</td>
          <td>2天</td>
        </tr>
        <tr>
          <td>redux</td>
          <td>1天</td>
        </tr>
        <tr>
          <td rowspan="11">JavaScript</td>
          <td>JS数据类型</td>
          <td>0.5天</td>
        </tr>
        <tr>
          <td>闭包、作用域、原型链</td>
          <td>1天</td>
        </tr>
        <tr>
          <td>对象、函数、类与类的继承</td>
          <td>1天</td>
        </tr>
        <tr>
          <td>事件</td>
          <td>1天</td>
        </tr>
        <tr>
          <td>Promise</td>
          <td>1天</td>
        </tr>
        <tr>
          <td>JS同步、JS异步与事件循环原理（ Event Loop ）</td>
          <td>1天</td>
        </tr>
        <tr>
          <td>ES6内容</td>
          <td>3天</td>
        </tr>
        <tr>
          <td>函数节流、函数抖动</td>
          <td>0.5天</td>
        </tr>
        <tr>
          <td>Postmessage、Worker</td>
          <td>1天</td>
        </tr>
        <tr>
          <td>跨域、页面之间通信</td>
          <td>1天</td>
        </tr>
        <tr>
          <td>web安全（SQL注入、跨站脚本攻击XSS、跨站请求伪造CSRF）</td>
          <td>0.5天</td>
        </tr>
        <tr>
          <td rowspan="2">CSS</td>
          <td>盒子模型</td>
          <td>0.5天</td>
        </tr>
        <tr>
          <td>BFC</td>
          <td>0.5天</td>
        </tr>
        <tr>
          <td>前端工程化</td>
          <td>Webpack</td>
          <td>3天</td>
        </tr>
        <tr>
          <td>WebGL基础</td>
          <td>Three.js、着色器</td>
          <td>15天</td>
        </tr>
        <tr>
          <td>node</td>
          <td>Koa2框架、websocket</td>
          <td>30天</td>
        </tr>
      </tbody>
    </table>
  </body>
</html>
