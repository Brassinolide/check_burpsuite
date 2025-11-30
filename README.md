# check_burpsuite

奇技淫巧检测BurpSuite

~~将黑壳从根源抹杀~~

示例nginx配置（check_burpsuite.example.com）：

```nginx
location / {
    add_header 'Access-Control-Allow-Origin' '*' always;
    return 204;
}
```

在线测试： https://crackme.net/tools/check_burpsuite/

原理： https://mp.weixin.qq.com/s/dv-d_5LN0Yjux_IcbRHvcg

![](./1.png)

![](./2.png)

