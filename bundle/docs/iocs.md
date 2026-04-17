# IOC

以下 IOC 默认已去活化。

## 1. 域名

- `jul[.]lanrenboy[.]com`
- `rk[.]dongybt[.]com`
- `lanrenboy[.]com`
- `dongybt[.]com`

## 2. URL / 路径

- `hxxps://jul[.]lanrenboy[.]com/`
- `hxxps://rk[.]dongybt[.]com/`
- `hxxps://rk[.]dongybt[.]com/step_in/`
- `hxxps://rk[.]dongybt[.]com/step_code/`
- `hxxps://rk[.]dongybt[.]com/step_code_fail/`
- `hxxps://rk[.]dongybt[.]com/step_phone/`
- `hxxps://rk[.]dongybt[.]com/step_msg/`
- `hxxps://rk[.]dongybt[.]com/step_load/`
- `hxxps://rk[.]dongybt[.]com/step_ok/`
- `hxxps://rk[.]dongybt[.]com/step_err/`
- `hxxps://rk[.]dongybt[.]com/step_in_fail/`
- `hxxps://rk[.]dongybt[.]com/app/data.js`
- `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5`

## 3. IP

- `38.175.196.215` - 样本站宿主
- `154.17.18.111` - 本次研究使用的代理出口

## 4. 标题 / 诱饵文案

- `首页`
- `学生资料`
- `登录`
- `当前文档过大，需要登录QQ才能查看`
- `身份验证`
- `验证码已通过短信发送给您`
- `手机号验证`
- `验证中请稍后`
- `输入支付密码核实身份`
- `文档加载中...`
- `文档更新中`

## 5. 代码关键字

- `sessionStorage.casename='QQ'`
- `ds('sv', { user: u, pass: p })`
- `ds('sv',{phone:u})`
- `ds('sv',{code:code})`
- `ds('sv', {a2: $('#code').val()})`
- `rs({pn:'code'})`
- `readyJump: "https://docs.qq.com/"`
- `EcCensus`
- `../app/data.php`
- `../app/cess/index.php?id=5`
- `xu83[.]shop/ak05/WeChat/pay1.asp`

## 6. Cookie / 服务端痕迹

- `PHPSESSID`
- `Server: nginx`

## 7. 建议检索方式

### SIEM / 日志平台

- 域名精确匹配
- TLS SNI 匹配
- URL 路径匹配 `step_in`, `step_code`, `step_phone`, `step_msg`
- 关键文案与脚本关键字联合检索

### 邮件 / IM / 社交平台

- “学生资料”
- “院校通告.xlsx”
- “文档过大，需要登录QQ才能查看”

### Web 资源检索

- `sessionStorage.casename='QQ'`
- `EcCensus v11`
- `readyJump https://docs.qq.com`
- `输入支付密码核实身份`
