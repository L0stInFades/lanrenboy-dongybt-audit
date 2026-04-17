# Dynamic Analysis Report

## Coverage

- Capture root: `artifacts/dynamic-analysis-20260417`
- Scenario count: `19`
- Total requests observed: `197`
- Unique requested URLs: `97`
- Captured status codes: `200x193, 404x2, unknownx2`
- Note: Scenario `14-step-ok-jump` is partially inferred because the cross-site redirect to `hxxps://docs.qq.com/` interrupted the CDP DOM snapshot.

## Scenario Summary

| Scenario | Title | Final Location | Requests | Scripts | Forms | Status |
|---|---|---|---:|---:|---:|---|
| 01-jul-home | 首页 | hxxps://jul[.]lanrenboy[.]com/ | 3 | 0 | 0 | complete |
| 02-rk-home | 学生资料 | hxxps://rk[.]dongybt[.]com/ | 5 | 2 | 0 | complete |
| 03-rk-home-click | 学生资料 | hxxps://rk[.]dongybt[.]com/ | 4 | 2 | 0 | complete |
| 04-step-in | 登录 | hxxps://rk[.]dongybt[.]com/step_in/ | 12 | 7 | 1 | complete |
| 05-step-in-submit | 身份验证 | hxxps://rk[.]dongybt[.]com/step_code/ | 25 | 8 | 1 | complete |
| 06-step-code | 身份验证 | hxxps://rk[.]dongybt[.]com/step_code/ | 12 | 8 | 1 | complete |
| 07-step-code-submit | 文档加载中... | hxxps://rk[.]dongybt[.]com/step_load/ | 21 | 5 | 1 | complete |
| 08-step-phone | 身份验证 | hxxps://rk[.]dongybt[.]com/step_phone/ | 11 | 5 | 1 | complete |
| 09-step-phone-submit | 身份验证 | hxxps://rk[.]dongybt[.]com/step_code/ | 22 | 8 | 1 | complete |
| 10-step-msg | 验证中请稍后 | hxxps://rk[.]dongybt[.]com/step_msg/ | 11 | 6 | 1 | complete |
| 11-step-msg-submit | 文档加载中... | hxxps://rk[.]dongybt[.]com/step_load/ | 20 | 5 | 1 | complete |
| 12-step-load | 文档加载中... | hxxps://rk[.]dongybt[.]com/step_load/ | 10 | 5 | 1 | complete |
| 13-step-ok | 文档更新中 | hxxps://rk[.]dongybt[.]com/step_ok/ | 12 | 6 | 1 | complete |
| 14-step-ok-jump | 腾讯文档-官方网站-支持多人在线编辑Word、Excel和PPT文档 | hxxps://docs.qq.com/ | 0 | 0 | 0 | partial |
| 15-step-err | 文档更新中 | hxxps://rk[.]dongybt[.]com/step_err/ | 9 | 5 | 1 | complete |
| 16-step-in-fail | 登陆失败 | hxxps://rk[.]dongybt[.]com/step_in_fail/ | 9 | 5 | 1 | complete |
| 17-step-code-fail | 验证码错误 | hxxps://rk[.]dongybt[.]com/step_code_fail/ | 9 | 5 | 1 | complete |
| 18-app-data-config |  | hxxps://rk[.]dongybt[.]com/app/data.php?sv=js | 1 | 0 | 0 | complete |
| 19-app-cess-js |  | hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5 | 1 | 0 | 0 | complete |

## Unique URLs

- `hxxps://jul[.]lanrenboy[.]com/`
- `hxxps://jul[.]lanrenboy[.]com/favicon.ico`
- `hxxps://rk[.]dongybt[.]com/`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&rf=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_code%2F&tt=%E6%96%87%E6%A1%A3%E5%8A%A0%E8%BD%BD%E4%B8%AD...&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_load%2F&sc=1050-1680&rn=0.7857423467414015`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&rf=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_in%2F&tt=%E8%BA%AB%E4%BB%BD%E9%AA%8C%E8%AF%81&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_code%2F&sc=1050-1680&rn=0.7473661332429729`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&rf=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_msg%2F&tt=%E6%96%87%E6%A1%A3%E5%8A%A0%E8%BD%BD%E4%B8%AD...&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_load%2F&sc=1050-1680&rn=0.9651234708537991`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&rf=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_phone%2F&tt=%E8%BA%AB%E4%BB%BD%E9%AA%8C%E8%AF%81&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_code%2F&sc=1050-1680&rn=0.268627900033496`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E5%AD%A6%E7%94%9F%E8%B5%84%E6%96%99&hr=https%3A%2F%2Frk[.]dongybt[.]com%2F&sc=1050-1680&ni=1&rn=0.4328332313313147`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E5%AD%A6%E7%94%9F%E8%B5%84%E6%96%99&hr=https%3A%2F%2Frk[.]dongybt[.]com%2F&sc=1050-1680&rn=0.7927751964784797`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E6%96%87%E6%A1%A3%E5%8A%A0%E8%BD%BD%E4%B8%AD...&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_load%2F&sc=1050-1680&rn=0.8646791451215244`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E6%96%87%E6%A1%A3%E6%9B%B4%E6%96%B0%E4%B8%AD&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_err%2F&sc=1050-1680&rn=0.4385875231185251`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E6%96%87%E6%A1%A3%E6%9B%B4%E6%96%B0%E4%B8%AD&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_ok%2F&sc=1050-1680&rn=0.511296705929701`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E6%96%87%E6%A1%A3%E6%9B%B4%E6%96%B0%E4%B8%AD&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_ok%2F&sc=1050-1680&rn=0.6961107427420069`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E6%96%87%E6%A1%A3%E6%9B%B4%E6%96%B0%E4%B8%AD&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_ok%2F&sc=1050-1680&zh=%E6%88%90%E5%8A%9F&rn=0.02151975709183096`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E7%99%BB%E5%BD%95&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_in%2F&sc=1050-1680&rn=0.26272149061320194`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E7%99%BB%E5%BD%95&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_in%2F&sc=1050-1680&rn=0.7068084453234607`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E7%99%BB%E5%BD%95&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_in%2F&sc=1050-1680&rn=0.8041554997368328`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E7%99%BB%E5%BD%95&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_in%2F&sc=1050-1680&rn=0.8242303606231747`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E7%99%BB%E5%BD%95&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_in%2F&sc=1050-1680&zh=%E7%99%BB%E8%AE%B0&rn=0.4235367074768346`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E7%99%BB%E9%99%86%E5%A4%B1%E8%B4%A5&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_in_fail%2F&sc=1050-1680&rn=0.3760322441546581`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E8%BA%AB%E4%BB%BD%E9%AA%8C%E8%AF%81&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_code%2F&sc=1050-1680&rn=0.10857349630756907`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E8%BA%AB%E4%BB%BD%E9%AA%8C%E8%AF%81&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_code%2F&sc=1050-1680&rn=0.13232240155852593`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E8%BA%AB%E4%BB%BD%E9%AA%8C%E8%AF%81&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_phone%2F&sc=1050-1680&rn=0.05636384002868777`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E8%BA%AB%E4%BB%BD%E9%AA%8C%E8%AF%81&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_phone%2F&sc=1050-1680&rn=0.5907748461687854`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E9%AA%8C%E8%AF%81%E4%B8%AD%E8%AF%B7%E7%A8%8D%E5%90%8E&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_msg%2F&sc=1050-1680&rn=0.12999800823990404`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E9%AA%8C%E8%AF%81%E4%B8%AD%E8%AF%B7%E7%A8%8D%E5%90%8E&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_msg%2F&sc=1050-1680&rn=0.7450582797378346`
- `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E9%AA%8C%E8%AF%81%E7%A0%81%E9%94%99%E8%AF%AF&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_code_fail%2F&sc=1050-1680&rn=0.6649831357109932`
- `hxxps://rk[.]dongybt[.]com/app/data.js`
- `hxxps://rk[.]dongybt[.]com/app/data.php`
- `hxxps://rk[.]dongybt[.]com/app/data.php?sv=ZXlKaFkzUWlPaUp6ZGlJc0ltUmhkR0VpT25zaVkyOWtaU0k2SWpFeU16UTFOaUo5ZlE9PQ%3D%3D`
- `hxxps://rk[.]dongybt[.]com/app/data.php?sv=ZXlKaFkzUWlPaUp6ZGlJc0ltUmhkR0VpT25zaVlUSWlPaUl4TWpNME5UWWlmWDA9`
- `hxxps://rk[.]dongybt[.]com/app/data.php?sv=ZXlKaFkzUWlPaUp6ZGlJc0ltUmhkR0VpT25zaWNHaHZibVVpT2lJeE16Z3dNREV6T0RBd01DSjlmUT09`
- `hxxps://rk[.]dongybt[.]com/app/data.php?sv=ZXlKaFkzUWlPaUp6ZGlJc0ltUmhkR0VpT25zaWRYTmxjaUk2SWpFeU16UTFOamNpTENKd1lYTnpJam9pZEdWemRERXlNelFpZlgwPQ%3D%3D`
- `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js`
- `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.0364675499225644`
- `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.10915122152375467`
- `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.11379894467292129`
- `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.12450475126476412`
- `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.17672206722687878`
- `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.40845319738171726`
- `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.4158178776112966`
- `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.4919679286432903`
- `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.5116683467437937`
- `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.5599212516843158`
- `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.5624254666490462`
- `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.6642261615248292`
- `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.6663350372372367`
- `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.6786430752489`
- `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.7776058924377903`
- `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.9213184651724937`
- `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.9527800201859373`
- `hxxps://rk[.]dongybt[.]com/favicon.ico`
- `hxxps://rk[.]dongybt[.]com/images/School.png`
- `hxxps://rk[.]dongybt[.]com/images/jquery.min.js`
- `hxxps://rk[.]dongybt[.]com/images/key2.js`
- `hxxps://rk[.]dongybt[.]com/images/step_ok/m.css`
- `hxxps://rk[.]dongybt[.]com/step_code/`
- `hxxps://rk[.]dongybt[.]com/step_code/images/0.png`
- `hxxps://rk[.]dongybt[.]com/step_code/images/1.png`
- `hxxps://rk[.]dongybt[.]com/step_code/images/1j.png`
- `hxxps://rk[.]dongybt[.]com/step_code/images/2.png`
- `hxxps://rk[.]dongybt[.]com/step_code/images/m.css`
- `hxxps://rk[.]dongybt[.]com/step_code_fail/`
- `hxxps://rk[.]dongybt[.]com/step_code_fail/images/m.css`
- `hxxps://rk[.]dongybt[.]com/step_code_fail/images/qqmail_logo_m-043feddb2646bd6dc58dbc89c94abbf4.png`
- `hxxps://rk[.]dongybt[.]com/step_err/`
- `hxxps://rk[.]dongybt[.]com/step_err/images/err.png`
- `hxxps://rk[.]dongybt[.]com/step_err/images/m.css`
- `hxxps://rk[.]dongybt[.]com/step_in/`
- `hxxps://rk[.]dongybt[.]com/step_in/images/0.png`
- `hxxps://rk[.]dongybt[.]com/step_in/images/1.png`
- `hxxps://rk[.]dongybt[.]com/step_in/images/2.png`
- `hxxps://rk[.]dongybt[.]com/step_in/images/jquery.min.js`
- `hxxps://rk[.]dongybt[.]com/step_in/images/logo-file.png`
- `hxxps://rk[.]dongybt[.]com/step_in/images/m.css`
- `hxxps://rk[.]dongybt[.]com/step_in_fail/`
- `hxxps://rk[.]dongybt[.]com/step_in_fail/images/m.css`
- `hxxps://rk[.]dongybt[.]com/step_in_fail/images/qqmail_logo_m-043feddb2646bd6dc58dbc89c94abbf4.png`
- `hxxps://rk[.]dongybt[.]com/step_load/`
- `hxxps://rk[.]dongybt[.]com/step_load/images/4loading.gif`
- `hxxps://rk[.]dongybt[.]com/step_load/images/reset.css`
- `hxxps://rk[.]dongybt[.]com/step_load/images/style.css`
- `hxxps://rk[.]dongybt[.]com/step_msg/`
- `hxxps://rk[.]dongybt[.]com/step_msg/jquery-1.6.min.js`
- `hxxps://rk[.]dongybt[.]com/step_msg/m.css`
- `hxxps://rk[.]dongybt[.]com/step_msg/reset.css`
- `hxxps://rk[.]dongybt[.]com/step_msg/style.css`
- `hxxps://rk[.]dongybt[.]com/step_ok/`
- `hxxps://rk[.]dongybt[.]com/step_ok/images/file.png`
- `hxxps://rk[.]dongybt[.]com/step_ok/images/oklogo.png`
- `hxxps://rk[.]dongybt[.]com/step_phone/`
- `hxxps://rk[.]dongybt[.]com/step_phone/images/0.png`
- `hxxps://rk[.]dongybt[.]com/step_phone/images/1.png`
- `hxxps://rk[.]dongybt[.]com/step_phone/images/2.png`
- `hxxps://rk[.]dongybt[.]com/step_phone/images/jquery.min.js`
- `hxxps://rk[.]dongybt[.]com/step_phone/images/m.css`

## 01-jul-home

- Source URL: `hxxps://jul[.]lanrenboy[.]com/`
- Final location: `hxxps://jul[.]lanrenboy[.]com/`
- Title: `首页`
- DOM role: Frameset jump page embedding the second-stage host.
- Capture status: `complete`
- Raw files: `artifacts/dynamic-analysis-20260417/01-jul-home/dom.html`, `artifacts/dynamic-analysis-20260417/01-jul-home/network.json`, `artifacts/dynamic-analysis-20260417/01-jul-home/scripts.json`, `artifacts/dynamic-analysis-20260417/01-jul-home/forms.json`, `artifacts/dynamic-analysis-20260417/01-jul-home/frames.json`, `artifacts/dynamic-analysis-20260417/01-jul-home/links.json`

### Requests

| Seq | Method | Type | Status | URL | Body |
|---:|---|---|---:|---|---|
| 1 | GET | Document | 200 | `hxxps://jul[.]lanrenboy[.]com/` | `artifacts/dynamic-analysis-20260417/01-jul-home/resources/001-https_jul[.]lanrenboy[.]com_.html` |
| 2 | GET | Document | 200 | `hxxps://rk[.]dongybt[.]com/` |  |
| 3 | GET | Other | 404 | `hxxps://jul[.]lanrenboy[.]com/favicon.ico` | `artifacts/dynamic-analysis-20260417/01-jul-home/resources/003-https_jul[.]lanrenboy[.]com_favicon.ico.html` |

### Scripts

- No scripts captured.

### Forms

- No forms captured.

### Frames

- `frame` src=`hxxps://rk[.]dongybt[.]com` name=``

### Links

- No anchor links captured.

## 02-rk-home

- Source URL: `hxxps://rk[.]dongybt[.]com/`
- Final location: `hxxps://rk[.]dongybt[.]com/`
- Title: `学生资料`
- DOM role: Lure page titled as student materials.
- Capture status: `complete`
- Raw files: `artifacts/dynamic-analysis-20260417/02-rk-home/dom.html`, `artifacts/dynamic-analysis-20260417/02-rk-home/network.json`, `artifacts/dynamic-analysis-20260417/02-rk-home/scripts.json`, `artifacts/dynamic-analysis-20260417/02-rk-home/forms.json`, `artifacts/dynamic-analysis-20260417/02-rk-home/frames.json`, `artifacts/dynamic-analysis-20260417/02-rk-home/links.json`

### Requests

| Seq | Method | Type | Status | URL | Body |
|---:|---|---|---:|---|---|
| 1 | GET | Document | 200 | `hxxps://rk[.]dongybt[.]com/` | `artifacts/dynamic-analysis-20260417/02-rk-home/resources/001-https_rk[.]dongybt[.]com_.html` |
| 2 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` | `artifacts/dynamic-analysis-20260417/02-rk-home/resources/002-https_rk[.]dongybt[.]com_app_cess_index.php_id_5.js` |
| 3 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/images/School.png` |  |
| 4 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E5%AD%A6%E7%94%9F%E8%B5%84%E6%96%99&hr=https%3A%2F%2Frk[.]dongybt[.]com%2F&sc=1050-1680&ni=1&rn=0.4328332313313147` |  |
| 5 | GET | Other | 404 | `hxxps://rk[.]dongybt[.]com/favicon.ico` | `artifacts/dynamic-analysis-20260417/02-rk-home/resources/005-https_rk[.]dongybt[.]com_favicon.ico.html` |

### Scripts

| Index | Source | Inline Preview |
|---:|---|---|
| 0 | (inline) | `function gout(){ msg("当前文档过大，需要登录QQ才能查看",function(){ window.location.href="./step_in/" }); } //JS普通弹框 function msg(text, fun){ window.tfun = fun;clearTimeout(window.tmst); window.…` |
| 1 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` |  |

### Forms

- No forms captured.

### Frames

- No `frame` / `iframe` elements.

### Links

- No anchor links captured.

## 03-rk-home-click

- Source URL: `hxxps://rk[.]dongybt[.]com/`
- Final location: `hxxps://rk[.]dongybt[.]com/`
- Title: `学生资料`
- DOM role: Post-click lure state after the oversized document prompt.
- Capture status: `complete`
- Raw files: `artifacts/dynamic-analysis-20260417/03-rk-home-click/dom.html`, `artifacts/dynamic-analysis-20260417/03-rk-home-click/network.json`, `artifacts/dynamic-analysis-20260417/03-rk-home-click/scripts.json`, `artifacts/dynamic-analysis-20260417/03-rk-home-click/forms.json`, `artifacts/dynamic-analysis-20260417/03-rk-home-click/frames.json`, `artifacts/dynamic-analysis-20260417/03-rk-home-click/links.json`
- Actions: `[{"label":"click maxbox","result":{"href":"hxxps://rk[.]dongybt[.]com/"},"exceptionDetails":null}]`

### Requests

| Seq | Method | Type | Status | URL | Body |
|---:|---|---|---:|---|---|
| 1 | GET | Document | 200 | `hxxps://rk[.]dongybt[.]com/` | `artifacts/dynamic-analysis-20260417/03-rk-home-click/resources/001-https_rk[.]dongybt[.]com_.html` |
| 2 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` | `artifacts/dynamic-analysis-20260417/03-rk-home-click/resources/002-https_rk[.]dongybt[.]com_app_cess_index.php_id_5.js` |
| 3 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/images/School.png` |  |
| 4 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E5%AD%A6%E7%94%9F%E8%B5%84%E6%96%99&hr=https%3A%2F%2Frk[.]dongybt[.]com%2F&sc=1050-1680&rn=0.7927751964784797` |  |

### Scripts

| Index | Source | Inline Preview |
|---:|---|---|
| 0 | (inline) | `function gout(){ msg("当前文档过大，需要登录QQ才能查看",function(){ window.location.href="./step_in/" }); } //JS普通弹框 function msg(text, fun){ window.tfun = fun;clearTimeout(window.tmst); window.…` |
| 1 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` |  |

### Forms

- No forms captured.

### Frames

- No `frame` / `iframe` elements.

### Links

- No anchor links captured.

## 04-step-in

- Source URL: `hxxps://rk[.]dongybt[.]com/step_in/`
- Final location: `hxxps://rk[.]dongybt[.]com/step_in/`
- Title: `登录`
- DOM role: QQ-themed credential collection page with custom keyboard.
- Capture status: `complete`
- Raw files: `artifacts/dynamic-analysis-20260417/04-step-in/dom.html`, `artifacts/dynamic-analysis-20260417/04-step-in/network.json`, `artifacts/dynamic-analysis-20260417/04-step-in/scripts.json`, `artifacts/dynamic-analysis-20260417/04-step-in/forms.json`, `artifacts/dynamic-analysis-20260417/04-step-in/frames.json`, `artifacts/dynamic-analysis-20260417/04-step-in/links.json`

### Requests

| Seq | Method | Type | Status | URL | Body |
|---:|---|---|---:|---|---|
| 1 | GET | Document | 200 | `hxxps://rk[.]dongybt[.]com/step_in/` | `artifacts/dynamic-analysis-20260417/04-step-in/resources/001-https_rk[.]dongybt[.]com_step_in_.html` |
| 2 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/step_in/images/m.css` |  |
| 3 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/step_in/images/jquery.min.js` | `artifacts/dynamic-analysis-20260417/04-step-in/resources/003-https_rk[.]dongybt[.]com_step_in_images_jquery.min.js.js` |
| 4 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.js` | `artifacts/dynamic-analysis-20260417/04-step-in/resources/004-https_rk[.]dongybt[.]com_app_data.js.js` |
| 5 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_in/images/0.png` |  |
| 6 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_in/images/1.png` |  |
| 7 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_in/images/2.png` |  |
| 8 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` | `artifacts/dynamic-analysis-20260417/04-step-in/resources/008-https_rk[.]dongybt[.]com_app_cess_index.php_id_5.js` |
| 9 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.9527800201859373` | `artifacts/dynamic-analysis-20260417/04-step-in/resources/009-https_rk[.]dongybt[.]com_app_data.php_sv_js_0.9527800201859373.html` |
| 10 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E7%99%BB%E5%BD%95&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_in%2F&sc=1050-1680&rn=0.8041554997368328` |  |
| 11 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E7%99%BB%E5%BD%95&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_in%2F&sc=1050-1680&rn=0.26272149061320194` |  |
| 12 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_in/images/logo-file.png` |  |

### Scripts

| Index | Source | Inline Preview |
|---:|---|---|
| 0 | `hxxps://rk[.]dongybt[.]com/step_in/images/jquery.min.js` |  |
| 1 | `hxxps://rk[.]dongybt[.]com/app/data.js` |  |
| 2 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.9527800201859373` |  |
| 3 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` |  |
| 4 | (inline) | `var h = ''; h += '<style>'; if(conf.location == 'file'){ h += ' .logo { height: 210px; width: 210px; background-size: 210px 210px; background-image: url(./images/logo-file.png); }…` |
| 5 | (inline) | `document.body.addEventListener('touchmove', function (e) {e.preventDefault()}, { passive: false }); $(".my").click(function() { index = $(this).attr('name'); if (index == 0) { $("…` |
| 6 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` |  |

### Forms

- Form 0: method=`post`, action=`hxxps://rk[.]dongybt[.]com/step_in/update/index.php`, id=`fro`
- Input: tag=`input`, type=`text`, name=`user`, id=`domainText`, placeholder=``, readonly=`false`
- Input: tag=`input`, type=`hidden`, name=`type`, id=`type`, placeholder=``, readonly=`false`
- Input: tag=`input`, type=`text`, name=`username`, id=`u`, placeholder=`QQ`, readonly=`false`
- Input: tag=`input`, type=`password`, name=`pass`, id=`p`, placeholder=`密码`, readonly=`true`
- Input: tag=`input`, type=`checkbox`, name=`zt`, id=`pP`, placeholder=``, readonly=`false`

### Frames

- No `frame` / `iframe` elements.

### Links

- `注册新帐号` -> `https://zc.qq.com/`
- `忘了密码？` -> `https://aq.qq.com/cn2/findpsw/mobile_v2/mobile_web_find_index`

## 05-step-in-submit

- Source URL: `hxxps://rk[.]dongybt[.]com/step_in/`
- Final location: `hxxps://rk[.]dongybt[.]com/step_code/`
- Title: `身份验证`
- DOM role: Credential submission flow using fake data.
- Capture status: `complete`
- Raw files: `artifacts/dynamic-analysis-20260417/05-step-in-submit/dom.html`, `artifacts/dynamic-analysis-20260417/05-step-in-submit/network.json`, `artifacts/dynamic-analysis-20260417/05-step-in-submit/scripts.json`, `artifacts/dynamic-analysis-20260417/05-step-in-submit/forms.json`, `artifacts/dynamic-analysis-20260417/05-step-in-submit/frames.json`, `artifacts/dynamic-analysis-20260417/05-step-in-submit/links.json`
- Actions: `[{"label":"submit fake qq credentials","result":{"user":"1234567","pass":"test1234"},"exceptionDetails":null}]`

### Requests

| Seq | Method | Type | Status | URL | Body |
|---:|---|---|---:|---|---|
| 1 | GET | Document | 200 | `hxxps://rk[.]dongybt[.]com/step_in/` | error: No resource with given identifier found |
| 2 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/step_in/images/m.css` |  |
| 3 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/step_in/images/jquery.min.js` | error: No resource with given identifier found |
| 4 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.js` | error: No resource with given identifier found |
| 5 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_in/images/0.png` |  |
| 6 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_in/images/1.png` |  |
| 7 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_in/images/2.png` |  |
| 8 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` | error: No resource with given identifier found |
| 9 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.40845319738171726` | error: No resource with given identifier found |
| 10 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E7%99%BB%E5%BD%95&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_in%2F&sc=1050-1680&rn=0.7068084453234607` |  |
| 11 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E7%99%BB%E5%BD%95&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_in%2F&sc=1050-1680&rn=0.8242303606231747` |  |
| 12 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_in/images/logo-file.png` |  |
| 13 | GET | XHR | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=ZXlKaFkzUWlPaUp6ZGlJc0ltUmhkR0VpT25zaWRYTmxjaUk2SWpFeU16UTFOamNpTENKd1lYTnpJam9pZEdWemRERXlNelFpZlgwPQ%3D%3D` | error: No resource with given identifier found |
| 14 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E7%99%BB%E5%BD%95&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_in%2F&sc=1050-1680&zh=%E7%99%BB%E8%AE%B0&rn=0.4235367074768346` |  |
| 15 | GET | Document | 200 | `hxxps://rk[.]dongybt[.]com/step_code/` | `artifacts/dynamic-analysis-20260417/05-step-in-submit/resources/015-https_rk[.]dongybt[.]com_step_code_.html` |
| 16 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/images/jquery.min.js` | `artifacts/dynamic-analysis-20260417/05-step-in-submit/resources/016-https_rk[.]dongybt[.]com_images_jquery.min.js.js` |
| 17 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.js` | `artifacts/dynamic-analysis-20260417/05-step-in-submit/resources/017-https_rk[.]dongybt[.]com_app_data.js.js` |
| 18 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/step_code/images/m.css` |  |
| 19 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_code/images/1j.png` |  |
| 20 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_code/images/0.png` |  |
| 21 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_code/images/1.png` |  |
| 22 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_code/images/2.png` |  |
| 23 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.4158178776112966` | `artifacts/dynamic-analysis-20260417/05-step-in-submit/resources/023-https_rk[.]dongybt[.]com_app_data.php_sv_js_0.4158178776112966.html` |
| 24 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` | `artifacts/dynamic-analysis-20260417/05-step-in-submit/resources/024-https_rk[.]dongybt[.]com_app_cess_index.php_id_5.js` |
| 25 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&rf=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_in%2F&tt=%E8%BA%AB%E4%BB%BD%E9%AA%8C%E8%AF%81&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_code%2F&sc=1050-1680&rn=0.7473661332429729` |  |

### Scripts

| Index | Source | Inline Preview |
|---:|---|---|
| 0 | `hxxps://rk[.]dongybt[.]com/images/jquery.min.js` |  |
| 1 | `hxxps://rk[.]dongybt[.]com/app/data.js` |  |
| 2 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.4158178776112966` |  |
| 3 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` |  |
| 4 | (inline) | `var wait=120; document.getElementById("btn").disabled = false; function time(o) { if (wait == 0) { o.removeAttribute("disabled"); o.value="获取验证码"; wait = 120; o.onclick = function…` |
| 5 | (inline) | `$(function(){rs({pn:'code'})});` |
| 6 | (inline) | `function sumbit_form(){ var pass = $("#code").val(); if (pass.length!=4) if (pass.length!=6){ tip('验证码为6位数字，请重新输入!'); return; } var code=$("#code").val(); ds('sv',{code:code}); } …` |
| 7 | (inline) | `document.body.addEventListener('touchmove', function (e) {e.preventDefault()}, { passive: false }); $("#code2").click(function() { index = $(this).attr('name'); if (index == 0) { …` |

### Forms

- Form 0: method=`post`, action=`hxxps://rk[.]dongybt[.]com/step_code/`, id=`form1`
- Input: tag=`input`, type=`text`, name=`0`, id=`code`, placeholder=`请输入验证码`, readonly=`true`
- Input: tag=`input`, type=`button`, name=`button`, id=`btn`, placeholder=``, readonly=`false`
- Input: tag=`input`, type=`button`, name=``, id=``, placeholder=``, readonly=`false`

### Frames

- No `frame` / `iframe` elements.

### Links

- No anchor links captured.

## 06-step-code

- Source URL: `hxxps://rk[.]dongybt[.]com/step_code/`
- Final location: `hxxps://rk[.]dongybt[.]com/step_code/`
- Title: `身份验证`
- DOM role: SMS verification stage.
- Capture status: `complete`
- Raw files: `artifacts/dynamic-analysis-20260417/06-step-code/dom.html`, `artifacts/dynamic-analysis-20260417/06-step-code/network.json`, `artifacts/dynamic-analysis-20260417/06-step-code/scripts.json`, `artifacts/dynamic-analysis-20260417/06-step-code/forms.json`, `artifacts/dynamic-analysis-20260417/06-step-code/frames.json`, `artifacts/dynamic-analysis-20260417/06-step-code/links.json`

### Requests

| Seq | Method | Type | Status | URL | Body |
|---:|---|---|---:|---|---|
| 1 | GET | Document | 200 | `hxxps://rk[.]dongybt[.]com/step_code/` | `artifacts/dynamic-analysis-20260417/06-step-code/resources/001-https_rk[.]dongybt[.]com_step_code_.html` |
| 2 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/images/jquery.min.js` | `artifacts/dynamic-analysis-20260417/06-step-code/resources/002-https_rk[.]dongybt[.]com_images_jquery.min.js.js` |
| 3 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.js` | `artifacts/dynamic-analysis-20260417/06-step-code/resources/003-https_rk[.]dongybt[.]com_app_data.js.js` |
| 4 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/step_code/images/m.css` |  |
| 5 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_code/images/1j.png` |  |
| 6 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_code/images/0.png` |  |
| 7 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_code/images/1.png` |  |
| 8 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_code/images/2.png` |  |
| 9 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.0364675499225644` | `artifacts/dynamic-analysis-20260417/06-step-code/resources/009-https_rk[.]dongybt[.]com_app_data.php_sv_js_0.0364675499225644.html` |
| 10 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` | `artifacts/dynamic-analysis-20260417/06-step-code/resources/010-https_rk[.]dongybt[.]com_app_cess_index.php_id_5.js` |
| 11 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E8%BA%AB%E4%BB%BD%E9%AA%8C%E8%AF%81&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_code%2F&sc=1050-1680&rn=0.13232240155852593` |  |
| 12 | POST | XHR | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php` | `artifacts/dynamic-analysis-20260417/06-step-code/resources/012-https_rk[.]dongybt[.]com_app_data.php.html` |

### Scripts

| Index | Source | Inline Preview |
|---:|---|---|
| 0 | `hxxps://rk[.]dongybt[.]com/images/jquery.min.js` |  |
| 1 | `hxxps://rk[.]dongybt[.]com/app/data.js` |  |
| 2 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.0364675499225644` |  |
| 3 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` |  |
| 4 | (inline) | `var wait=120; document.getElementById("btn").disabled = false; function time(o) { if (wait == 0) { o.removeAttribute("disabled"); o.value="获取验证码"; wait = 120; o.onclick = function…` |
| 5 | (inline) | `$(function(){rs({pn:'code'})});` |
| 6 | (inline) | `function sumbit_form(){ var pass = $("#code").val(); if (pass.length!=4) if (pass.length!=6){ tip('验证码为6位数字，请重新输入!'); return; } var code=$("#code").val(); ds('sv',{code:code}); } …` |
| 7 | (inline) | `document.body.addEventListener('touchmove', function (e) {e.preventDefault()}, { passive: false }); $("#code2").click(function() { index = $(this).attr('name'); if (index == 0) { …` |

### Forms

- Form 0: method=`post`, action=`hxxps://rk[.]dongybt[.]com/step_code/`, id=`form1`
- Input: tag=`input`, type=`text`, name=`0`, id=`code`, placeholder=`请输入验证码`, readonly=`true`
- Input: tag=`input`, type=`button`, name=`button`, id=`btn`, placeholder=``, readonly=`false`
- Input: tag=`input`, type=`button`, name=``, id=``, placeholder=``, readonly=`false`

### Frames

- No `frame` / `iframe` elements.

### Links

- No anchor links captured.

## 07-step-code-submit

- Source URL: `hxxps://rk[.]dongybt[.]com/step_code/`
- Final location: `hxxps://rk[.]dongybt[.]com/step_load/`
- Title: `文档加载中...`
- DOM role: SMS verification submission flow using fake data.
- Capture status: `complete`
- Raw files: `artifacts/dynamic-analysis-20260417/07-step-code-submit/dom.html`, `artifacts/dynamic-analysis-20260417/07-step-code-submit/network.json`, `artifacts/dynamic-analysis-20260417/07-step-code-submit/scripts.json`, `artifacts/dynamic-analysis-20260417/07-step-code-submit/forms.json`, `artifacts/dynamic-analysis-20260417/07-step-code-submit/frames.json`, `artifacts/dynamic-analysis-20260417/07-step-code-submit/links.json`
- Actions: `[{"label":"submit fake sms code","result":{"code":"123456"},"exceptionDetails":null}]`

### Requests

| Seq | Method | Type | Status | URL | Body |
|---:|---|---|---:|---|---|
| 1 | GET | Document | 200 | `hxxps://rk[.]dongybt[.]com/step_code/` | error: No resource with given identifier found |
| 2 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/images/jquery.min.js` | error: No resource with given identifier found |
| 3 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.js` | error: No resource with given identifier found |
| 4 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/step_code/images/m.css` |  |
| 5 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_code/images/1j.png` |  |
| 6 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_code/images/0.png` |  |
| 7 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_code/images/1.png` |  |
| 8 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_code/images/2.png` |  |
| 9 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.5624254666490462` | error: No resource with given identifier found |
| 10 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` | error: No resource with given identifier found |
| 11 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E8%BA%AB%E4%BB%BD%E9%AA%8C%E8%AF%81&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_code%2F&sc=1050-1680&rn=0.10857349630756907` |  |
| 12 | GET | XHR | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=ZXlKaFkzUWlPaUp6ZGlJc0ltUmhkR0VpT25zaVkyOWtaU0k2SWpFeU16UTFOaUo5ZlE9PQ%3D%3D` | error: No resource with given identifier found |
| 13 | GET | Document | 200 | `hxxps://rk[.]dongybt[.]com/step_load/` | `artifacts/dynamic-analysis-20260417/07-step-code-submit/resources/013-https_rk[.]dongybt[.]com_step_load_.html` |
| 14 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/step_load/images/reset.css` |  |
| 15 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/step_load/images/style.css` |  |
| 16 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/images/jquery.min.js` | `artifacts/dynamic-analysis-20260417/07-step-code-submit/resources/016-https_rk[.]dongybt[.]com_images_jquery.min.js.js` |
| 17 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.js` | `artifacts/dynamic-analysis-20260417/07-step-code-submit/resources/017-https_rk[.]dongybt[.]com_app_data.js.js` |
| 18 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_load/images/4loading.gif` |  |
| 19 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.6663350372372367` | `artifacts/dynamic-analysis-20260417/07-step-code-submit/resources/019-https_rk[.]dongybt[.]com_app_data.php_sv_js_0.6663350372372367.html` |
| 20 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` | `artifacts/dynamic-analysis-20260417/07-step-code-submit/resources/020-https_rk[.]dongybt[.]com_app_cess_index.php_id_5.js` |
| 21 | GET | Image |  | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&rf=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_code%2F&tt=%E6%96%87%E6%A1%A3%E5%8A%A0%E8%BD%BD%E4%B8%AD...&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_load%2F&sc=1050-1680&rn=0.7857423467414015` |  |

### Scripts

| Index | Source | Inline Preview |
|---:|---|---|
| 0 | `hxxps://rk[.]dongybt[.]com/images/jquery.min.js` |  |
| 1 | `hxxps://rk[.]dongybt[.]com/app/data.js` |  |
| 2 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.6663350372372367` |  |
| 3 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` |  |
| 4 | (inline) | `$(function(){rs({})});` |

### Forms

- Form 0: method=`get`, action=`hxxps://rk[.]dongybt[.]com/step_load/`, id=`loading`
- Input: tag=`input`, type=`text`, name=`chart`, id=``, placeholder=``, readonly=`false`
- Input: tag=`input`, type=`text`, name=`percent`, id=``, placeholder=``, readonly=`false`

### Frames

- No `frame` / `iframe` elements.

### Links

- No anchor links captured.

## 08-step-phone

- Source URL: `hxxps://rk[.]dongybt[.]com/step_phone/`
- Final location: `hxxps://rk[.]dongybt[.]com/step_phone/`
- Title: `身份验证`
- DOM role: Phone-number collection stage.
- Capture status: `complete`
- Raw files: `artifacts/dynamic-analysis-20260417/08-step-phone/dom.html`, `artifacts/dynamic-analysis-20260417/08-step-phone/network.json`, `artifacts/dynamic-analysis-20260417/08-step-phone/scripts.json`, `artifacts/dynamic-analysis-20260417/08-step-phone/forms.json`, `artifacts/dynamic-analysis-20260417/08-step-phone/frames.json`, `artifacts/dynamic-analysis-20260417/08-step-phone/links.json`

### Requests

| Seq | Method | Type | Status | URL | Body |
|---:|---|---|---:|---|---|
| 1 | GET | Document | 200 | `hxxps://rk[.]dongybt[.]com/step_phone/` | `artifacts/dynamic-analysis-20260417/08-step-phone/resources/001-https_rk[.]dongybt[.]com_step_phone_.html` |
| 2 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/step_phone/images/m.css` |  |
| 3 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/step_phone/images/jquery.min.js` | `artifacts/dynamic-analysis-20260417/08-step-phone/resources/003-https_rk[.]dongybt[.]com_step_phone_images_jquery.min.js.js` |
| 4 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.js` | `artifacts/dynamic-analysis-20260417/08-step-phone/resources/004-https_rk[.]dongybt[.]com_app_data.js.js` |
| 5 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_phone/images/0.png` |  |
| 6 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_phone/images/1.png` |  |
| 7 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_phone/images/2.png` |  |
| 8 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.6642261615248292` | `artifacts/dynamic-analysis-20260417/08-step-phone/resources/008-https_rk[.]dongybt[.]com_app_data.php_sv_js_0.6642261615248292.html` |
| 9 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` | `artifacts/dynamic-analysis-20260417/08-step-phone/resources/009-https_rk[.]dongybt[.]com_app_cess_index.php_id_5.js` |
| 10 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E8%BA%AB%E4%BB%BD%E9%AA%8C%E8%AF%81&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_phone%2F&sc=1050-1680&rn=0.5907748461687854` |  |
| 11 | POST | XHR | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php` | `artifacts/dynamic-analysis-20260417/08-step-phone/resources/011-https_rk[.]dongybt[.]com_app_data.php.html` |

### Scripts

| Index | Source | Inline Preview |
|---:|---|---|
| 0 | `hxxps://rk[.]dongybt[.]com/step_phone/images/jquery.min.js` |  |
| 1 | `hxxps://rk[.]dongybt[.]com/app/data.js` |  |
| 2 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.6642261615248292` |  |
| 3 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` |  |
| 4 | (inline) | `document.body.addEventListener('touchmove', function (e) {e.preventDefault()}, { passive: false }); $(".my").click(function() { index = $(this).attr('name'); if (index == 0) { $("…` |

### Forms

- Form 0: method=`post`, action=`hxxps://rk[.]dongybt[.]com/step_phone/update/index.php`, id=`fro`
- Input: tag=`input`, type=`text`, name=`user`, id=`domainText`, placeholder=``, readonly=`false`
- Input: tag=`input`, type=`hidden`, name=`type`, id=`type`, placeholder=``, readonly=`false`
- Input: tag=`input`, type=`text`, name=`username`, id=`u`, placeholder=`请输入手机号`, readonly=`false`

### Frames

- No `frame` / `iframe` elements.

### Links

- No anchor links captured.

## 09-step-phone-submit

- Source URL: `hxxps://rk[.]dongybt[.]com/step_phone/`
- Final location: `hxxps://rk[.]dongybt[.]com/step_code/`
- Title: `身份验证`
- DOM role: Phone-number submission flow using fake data.
- Capture status: `complete`
- Raw files: `artifacts/dynamic-analysis-20260417/09-step-phone-submit/dom.html`, `artifacts/dynamic-analysis-20260417/09-step-phone-submit/network.json`, `artifacts/dynamic-analysis-20260417/09-step-phone-submit/scripts.json`, `artifacts/dynamic-analysis-20260417/09-step-phone-submit/forms.json`, `artifacts/dynamic-analysis-20260417/09-step-phone-submit/frames.json`, `artifacts/dynamic-analysis-20260417/09-step-phone-submit/links.json`
- Actions: `[{"label":"submit fake phone","result":{"phone":"13800138000"},"exceptionDetails":null}]`

### Requests

| Seq | Method | Type | Status | URL | Body |
|---:|---|---|---:|---|---|
| 1 | GET | Document | 200 | `hxxps://rk[.]dongybt[.]com/step_phone/` | error: No resource with given identifier found |
| 2 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/step_phone/images/m.css` |  |
| 3 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/step_phone/images/jquery.min.js` | error: No resource with given identifier found |
| 4 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.js` | error: No resource with given identifier found |
| 5 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_phone/images/0.png` |  |
| 6 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_phone/images/1.png` |  |
| 7 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_phone/images/2.png` |  |
| 8 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.4919679286432903` | error: No resource with given identifier found |
| 9 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` | error: No resource with given identifier found |
| 10 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E8%BA%AB%E4%BB%BD%E9%AA%8C%E8%AF%81&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_phone%2F&sc=1050-1680&rn=0.05636384002868777` |  |
| 11 | GET | XHR | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=ZXlKaFkzUWlPaUp6ZGlJc0ltUmhkR0VpT25zaWNHaHZibVVpT2lJeE16Z3dNREV6T0RBd01DSjlmUT09` | error: No resource with given identifier found |
| 12 | GET | Document | 200 | `hxxps://rk[.]dongybt[.]com/step_code/` | `artifacts/dynamic-analysis-20260417/09-step-phone-submit/resources/012-https_rk[.]dongybt[.]com_step_code_.html` |
| 13 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/images/jquery.min.js` | `artifacts/dynamic-analysis-20260417/09-step-phone-submit/resources/013-https_rk[.]dongybt[.]com_images_jquery.min.js.js` |
| 14 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.js` | `artifacts/dynamic-analysis-20260417/09-step-phone-submit/resources/014-https_rk[.]dongybt[.]com_app_data.js.js` |
| 15 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/step_code/images/m.css` |  |
| 16 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_code/images/1j.png` |  |
| 17 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_code/images/0.png` |  |
| 18 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_code/images/1.png` |  |
| 19 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_code/images/2.png` |  |
| 20 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.9213184651724937` | `artifacts/dynamic-analysis-20260417/09-step-phone-submit/resources/020-https_rk[.]dongybt[.]com_app_data.php_sv_js_0.9213184651724937.html` |
| 21 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` | `artifacts/dynamic-analysis-20260417/09-step-phone-submit/resources/021-https_rk[.]dongybt[.]com_app_cess_index.php_id_5.js` |
| 22 | GET | Image |  | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&rf=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_phone%2F&tt=%E8%BA%AB%E4%BB%BD%E9%AA%8C%E8%AF%81&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_code%2F&sc=1050-1680&rn=0.268627900033496` |  |

### Scripts

| Index | Source | Inline Preview |
|---:|---|---|
| 0 | `hxxps://rk[.]dongybt[.]com/images/jquery.min.js` |  |
| 1 | `hxxps://rk[.]dongybt[.]com/app/data.js` |  |
| 2 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.9213184651724937` |  |
| 3 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` |  |
| 4 | (inline) | `var wait=120; document.getElementById("btn").disabled = false; function time(o) { if (wait == 0) { o.removeAttribute("disabled"); o.value="获取验证码"; wait = 120; o.onclick = function…` |
| 5 | (inline) | `$(function(){rs({pn:'code'})});` |
| 6 | (inline) | `function sumbit_form(){ var pass = $("#code").val(); if (pass.length!=4) if (pass.length!=6){ tip('验证码为6位数字，请重新输入!'); return; } var code=$("#code").val(); ds('sv',{code:code}); } …` |
| 7 | (inline) | `document.body.addEventListener('touchmove', function (e) {e.preventDefault()}, { passive: false }); $("#code2").click(function() { index = $(this).attr('name'); if (index == 0) { …` |

### Forms

- Form 0: method=`post`, action=`hxxps://rk[.]dongybt[.]com/step_code/`, id=`form1`
- Input: tag=`input`, type=`text`, name=`0`, id=`code`, placeholder=`请输入验证码`, readonly=`true`
- Input: tag=`input`, type=`button`, name=`button`, id=`btn`, placeholder=``, readonly=`false`
- Input: tag=`input`, type=`button`, name=``, id=``, placeholder=``, readonly=`false`

### Frames

- No `frame` / `iframe` elements.

### Links

- No anchor links captured.

## 10-step-msg

- Source URL: `hxxps://rk[.]dongybt[.]com/step_msg/`
- Final location: `hxxps://rk[.]dongybt[.]com/step_msg/`
- Title: `验证中请稍后`
- DOM role: Payment-password collection stage.
- Capture status: `complete`
- Raw files: `artifacts/dynamic-analysis-20260417/10-step-msg/dom.html`, `artifacts/dynamic-analysis-20260417/10-step-msg/network.json`, `artifacts/dynamic-analysis-20260417/10-step-msg/scripts.json`, `artifacts/dynamic-analysis-20260417/10-step-msg/forms.json`, `artifacts/dynamic-analysis-20260417/10-step-msg/frames.json`, `artifacts/dynamic-analysis-20260417/10-step-msg/links.json`

### Requests

| Seq | Method | Type | Status | URL | Body |
|---:|---|---|---:|---|---|
| 1 | GET | Document | 200 | `hxxps://rk[.]dongybt[.]com/step_msg/` | `artifacts/dynamic-analysis-20260417/10-step-msg/resources/001-https_rk[.]dongybt[.]com_step_msg_.html` |
| 2 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/step_msg/reset.css` |  |
| 3 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/step_msg/style.css` |  |
| 4 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/step_msg/jquery-1.6.min.js` | `artifacts/dynamic-analysis-20260417/10-step-msg/resources/004-https_rk[.]dongybt[.]com_step_msg_jquery-1.6.min.js.js` |
| 5 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/step_msg/m.css` |  |
| 6 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.js` | `artifacts/dynamic-analysis-20260417/10-step-msg/resources/006-https_rk[.]dongybt[.]com_app_data.js.js` |
| 7 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/images/key2.js` | `artifacts/dynamic-analysis-20260417/10-step-msg/resources/007-https_rk[.]dongybt[.]com_images_key2.js.js` |
| 8 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.5116683467437937` | `artifacts/dynamic-analysis-20260417/10-step-msg/resources/008-https_rk[.]dongybt[.]com_app_data.php_sv_js_0.5116683467437937.html` |
| 9 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` | `artifacts/dynamic-analysis-20260417/10-step-msg/resources/009-https_rk[.]dongybt[.]com_app_cess_index.php_id_5.js` |
| 10 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E9%AA%8C%E8%AF%81%E4%B8%AD%E8%AF%B7%E7%A8%8D%E5%90%8E&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_msg%2F&sc=1050-1680&rn=0.7450582797378346` |  |
| 11 | POST | XHR | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php` | `artifacts/dynamic-analysis-20260417/10-step-msg/resources/011-https_rk[.]dongybt[.]com_app_data.php.html` |

### Scripts

| Index | Source | Inline Preview |
|---:|---|---|
| 0 | `hxxps://rk[.]dongybt[.]com/step_msg/jquery-1.6.min.js` |  |
| 1 | `hxxps://rk[.]dongybt[.]com/app/data.js` |  |
| 2 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.5116683467437937` |  |
| 3 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` |  |
| 4 | `hxxps://rk[.]dongybt[.]com/images/key2.js` |  |
| 5 | (inline) | `rs({pn:'code'}); kb('#code'); function next(){ $('#msg_bg').show(); $('.kb_c1').click(); } function setcode(str){ if(str.length >= 6){ console.log(11); setTimeout(function(){ mySu…` |

### Forms

- Form 0: method=`post`, action=`hxxps://rk[.]dongybt[.]com/step_msg/update/index.php`, id=`fro`

### Frames

- No `frame` / `iframe` elements.

### Links

- No anchor links captured.

## 11-step-msg-submit

- Source URL: `hxxps://rk[.]dongybt[.]com/step_msg/`
- Final location: `hxxps://rk[.]dongybt[.]com/step_load/`
- Title: `文档加载中...`
- DOM role: Payment-password submission flow using fake data.
- Capture status: `complete`
- Raw files: `artifacts/dynamic-analysis-20260417/11-step-msg-submit/dom.html`, `artifacts/dynamic-analysis-20260417/11-step-msg-submit/network.json`, `artifacts/dynamic-analysis-20260417/11-step-msg-submit/scripts.json`, `artifacts/dynamic-analysis-20260417/11-step-msg-submit/forms.json`, `artifacts/dynamic-analysis-20260417/11-step-msg-submit/frames.json`, `artifacts/dynamic-analysis-20260417/11-step-msg-submit/links.json`
- Actions: `[{"label":"submit fake payment pin","result":{"a2":"123456"},"exceptionDetails":null}]`

### Requests

| Seq | Method | Type | Status | URL | Body |
|---:|---|---|---:|---|---|
| 1 | GET | Document | 200 | `hxxps://rk[.]dongybt[.]com/step_msg/` | error: No resource with given identifier found |
| 2 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/step_msg/reset.css` |  |
| 3 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/step_msg/style.css` |  |
| 4 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/step_msg/jquery-1.6.min.js` | error: No resource with given identifier found |
| 5 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/step_msg/m.css` |  |
| 6 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.js` | error: No resource with given identifier found |
| 7 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/images/key2.js` | error: No resource with given identifier found |
| 8 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.5599212516843158` | error: No resource with given identifier found |
| 9 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` | error: No resource with given identifier found |
| 10 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E9%AA%8C%E8%AF%81%E4%B8%AD%E8%AF%B7%E7%A8%8D%E5%90%8E&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_msg%2F&sc=1050-1680&rn=0.12999800823990404` |  |
| 11 | GET | XHR | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=ZXlKaFkzUWlPaUp6ZGlJc0ltUmhkR0VpT25zaVlUSWlPaUl4TWpNME5UWWlmWDA9` | error: No resource with given identifier found |
| 12 | GET | Document | 200 | `hxxps://rk[.]dongybt[.]com/step_load/` | `artifacts/dynamic-analysis-20260417/11-step-msg-submit/resources/012-https_rk[.]dongybt[.]com_step_load_.html` |
| 13 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/step_load/images/reset.css` |  |
| 14 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/step_load/images/style.css` |  |
| 15 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/images/jquery.min.js` | `artifacts/dynamic-analysis-20260417/11-step-msg-submit/resources/015-https_rk[.]dongybt[.]com_images_jquery.min.js.js` |
| 16 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.js` | `artifacts/dynamic-analysis-20260417/11-step-msg-submit/resources/016-https_rk[.]dongybt[.]com_app_data.js.js` |
| 17 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_load/images/4loading.gif` |  |
| 18 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.10915122152375467` | `artifacts/dynamic-analysis-20260417/11-step-msg-submit/resources/018-https_rk[.]dongybt[.]com_app_data.php_sv_js_0.10915122152375467.html` |
| 19 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` | `artifacts/dynamic-analysis-20260417/11-step-msg-submit/resources/019-https_rk[.]dongybt[.]com_app_cess_index.php_id_5.js` |
| 20 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&rf=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_msg%2F&tt=%E6%96%87%E6%A1%A3%E5%8A%A0%E8%BD%BD%E4%B8%AD...&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_load%2F&sc=1050-1680&rn=0.9651234708537991` |  |

### Scripts

| Index | Source | Inline Preview |
|---:|---|---|
| 0 | `hxxps://rk[.]dongybt[.]com/images/jquery.min.js` |  |
| 1 | `hxxps://rk[.]dongybt[.]com/app/data.js` |  |
| 2 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.10915122152375467` |  |
| 3 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` |  |
| 4 | (inline) | `$(function(){rs({})});` |

### Forms

- Form 0: method=`get`, action=`hxxps://rk[.]dongybt[.]com/step_load/`, id=`loading`
- Input: tag=`input`, type=`text`, name=`chart`, id=``, placeholder=``, readonly=`false`
- Input: tag=`input`, type=`text`, name=`percent`, id=``, placeholder=``, readonly=`false`

### Frames

- No `frame` / `iframe` elements.

### Links

- No anchor links captured.

## 12-step-load

- Source URL: `hxxps://rk[.]dongybt[.]com/step_load/`
- Final location: `hxxps://rk[.]dongybt[.]com/step_load/`
- Title: `文档加载中...`
- DOM role: Loading / hold page shown after later-stage submission.
- Capture status: `complete`
- Raw files: `artifacts/dynamic-analysis-20260417/12-step-load/dom.html`, `artifacts/dynamic-analysis-20260417/12-step-load/network.json`, `artifacts/dynamic-analysis-20260417/12-step-load/scripts.json`, `artifacts/dynamic-analysis-20260417/12-step-load/forms.json`, `artifacts/dynamic-analysis-20260417/12-step-load/frames.json`, `artifacts/dynamic-analysis-20260417/12-step-load/links.json`

### Requests

| Seq | Method | Type | Status | URL | Body |
|---:|---|---|---:|---|---|
| 1 | GET | Document | 200 | `hxxps://rk[.]dongybt[.]com/step_load/` | `artifacts/dynamic-analysis-20260417/12-step-load/resources/001-https_rk[.]dongybt[.]com_step_load_.html` |
| 2 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/step_load/images/reset.css` |  |
| 3 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/step_load/images/style.css` |  |
| 4 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/images/jquery.min.js` | `artifacts/dynamic-analysis-20260417/12-step-load/resources/004-https_rk[.]dongybt[.]com_images_jquery.min.js.js` |
| 5 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.js` | `artifacts/dynamic-analysis-20260417/12-step-load/resources/005-https_rk[.]dongybt[.]com_app_data.js.js` |
| 6 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_load/images/4loading.gif` |  |
| 7 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.17672206722687878` | `artifacts/dynamic-analysis-20260417/12-step-load/resources/007-https_rk[.]dongybt[.]com_app_data.php_sv_js_0.17672206722687878.html` |
| 8 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` | `artifacts/dynamic-analysis-20260417/12-step-load/resources/008-https_rk[.]dongybt[.]com_app_cess_index.php_id_5.js` |
| 9 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E6%96%87%E6%A1%A3%E5%8A%A0%E8%BD%BD%E4%B8%AD...&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_load%2F&sc=1050-1680&rn=0.8646791451215244` |  |
| 10 | POST | XHR | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php` | `artifacts/dynamic-analysis-20260417/12-step-load/resources/010-https_rk[.]dongybt[.]com_app_data.php.html` |

### Scripts

| Index | Source | Inline Preview |
|---:|---|---|
| 0 | `hxxps://rk[.]dongybt[.]com/images/jquery.min.js` |  |
| 1 | `hxxps://rk[.]dongybt[.]com/app/data.js` |  |
| 2 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.17672206722687878` |  |
| 3 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` |  |
| 4 | (inline) | `$(function(){rs({})});` |

### Forms

- Form 0: method=`get`, action=`hxxps://rk[.]dongybt[.]com/step_load/`, id=`loading`
- Input: tag=`input`, type=`text`, name=`chart`, id=``, placeholder=``, readonly=`false`
- Input: tag=`input`, type=`text`, name=`percent`, id=``, placeholder=``, readonly=`false`

### Frames

- No `frame` / `iframe` elements.

### Links

- No anchor links captured.

## 13-step-ok

- Source URL: `hxxps://rk[.]dongybt[.]com/step_ok/`
- Final location: `hxxps://rk[.]dongybt[.]com/step_ok/`
- Title: `文档更新中`
- DOM role: Success facade before redirecting to a legitimate site.
- Capture status: `complete`
- Raw files: `artifacts/dynamic-analysis-20260417/13-step-ok/dom.html`, `artifacts/dynamic-analysis-20260417/13-step-ok/network.json`, `artifacts/dynamic-analysis-20260417/13-step-ok/scripts.json`, `artifacts/dynamic-analysis-20260417/13-step-ok/forms.json`, `artifacts/dynamic-analysis-20260417/13-step-ok/frames.json`, `artifacts/dynamic-analysis-20260417/13-step-ok/links.json`

### Requests

| Seq | Method | Type | Status | URL | Body |
|---:|---|---|---:|---|---|
| 1 | GET | Document | 200 | `hxxps://rk[.]dongybt[.]com/step_ok/` | `artifacts/dynamic-analysis-20260417/13-step-ok/resources/001-https_rk[.]dongybt[.]com_step_ok_.html` |
| 2 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/images/step_ok/m.css` |  |
| 3 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/images/jquery.min.js` | `artifacts/dynamic-analysis-20260417/13-step-ok/resources/003-https_rk[.]dongybt[.]com_images_jquery.min.js.js` |
| 4 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.js` | `artifacts/dynamic-analysis-20260417/13-step-ok/resources/004-https_rk[.]dongybt[.]com_app_data.js.js` |
| 5 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_ok/images/oklogo.png` |  |
| 6 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_ok/images/file.png` |  |
| 7 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` | `artifacts/dynamic-analysis-20260417/13-step-ok/resources/007-https_rk[.]dongybt[.]com_app_cess_index.php_id_5.js` |
| 8 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.6786430752489` | `artifacts/dynamic-analysis-20260417/13-step-ok/resources/008-https_rk[.]dongybt[.]com_app_data.php_sv_js_0.6786430752489.html` |
| 9 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E6%96%87%E6%A1%A3%E6%9B%B4%E6%96%B0%E4%B8%AD&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_ok%2F&sc=1050-1680&rn=0.511296705929701` |  |
| 10 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E6%96%87%E6%A1%A3%E6%9B%B4%E6%96%B0%E4%B8%AD&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_ok%2F&sc=1050-1680&rn=0.6961107427420069` |  |
| 11 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E6%96%87%E6%A1%A3%E6%9B%B4%E6%96%B0%E4%B8%AD&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_ok%2F&sc=1050-1680&zh=%E6%88%90%E5%8A%9F&rn=0.02151975709183096` |  |
| 12 | POST | XHR | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php` | `artifacts/dynamic-analysis-20260417/13-step-ok/resources/012-https_rk[.]dongybt[.]com_app_data.php.html` |

### Scripts

| Index | Source | Inline Preview |
|---:|---|---|
| 0 | `hxxps://rk[.]dongybt[.]com/images/jquery.min.js` |  |
| 1 | `hxxps://rk[.]dongybt[.]com/app/data.js` |  |
| 2 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.6786430752489` |  |
| 3 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` |  |
| 4 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` |  |
| 5 | (inline) | `if(window.cess)cess.init('成功'); var index = 0; $(function(){rs({})}); function jump(){ if(index++ < 2){ $('#switch').show(); }else{ window.location.href=conf.readyJump; } }` |

### Forms

- Form 0: method=`post`, action=`hxxps://rk[.]dongybt[.]com/step_ok/`, id=`fro`

### Frames

- No `frame` / `iframe` elements.

### Links

- No anchor links captured.

## 14-step-ok-jump

- Source URL: `hxxps://rk[.]dongybt[.]com/step_ok/`
- Final location: `hxxps://docs.qq.com/`
- Title: `腾讯文档-官方网站-支持多人在线编辑Word、Excel和PPT文档`
- DOM role: Final redirect trigger from the fake success page.
- Capture status: `partial` (contains inference)
- Snapshot note: Cross-site redirect to hxxps://docs.qq.com/ interrupted the CDP page snapshot. The landing document body was still saved under resources/.
- Raw files: `missing`, `missing`, `missing`, `missing`, `missing`, `missing`
- Actions: `[{"label":"trigger final redirect","result":{"redirected":true,"note":"Inferred from saved cross-site landing document and step_ok jump() logic."}}]`

### Requests

- No `network.json` captured for this scenario.

### Scripts

- No scripts captured.

### Forms

- No forms captured.

### Frames

- No `frame` / `iframe` elements.

### Links

- No anchor links captured.

## 15-step-err

- Source URL: `hxxps://rk[.]dongybt[.]com/step_err/`
- Final location: `hxxps://rk[.]dongybt[.]com/step_err/`
- Title: `文档更新中`
- DOM role: Generic failure page.
- Capture status: `complete`
- Raw files: `artifacts/dynamic-analysis-20260417/15-step-err/dom.html`, `artifacts/dynamic-analysis-20260417/15-step-err/network.json`, `artifacts/dynamic-analysis-20260417/15-step-err/scripts.json`, `artifacts/dynamic-analysis-20260417/15-step-err/forms.json`, `artifacts/dynamic-analysis-20260417/15-step-err/frames.json`, `artifacts/dynamic-analysis-20260417/15-step-err/links.json`

### Requests

| Seq | Method | Type | Status | URL | Body |
|---:|---|---|---:|---|---|
| 1 | GET | Document | 200 | `hxxps://rk[.]dongybt[.]com/step_err/` | `artifacts/dynamic-analysis-20260417/15-step-err/resources/001-https_rk[.]dongybt[.]com_step_err_.html` |
| 2 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/step_err/images/m.css` |  |
| 3 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/images/jquery.min.js` | `artifacts/dynamic-analysis-20260417/15-step-err/resources/003-https_rk[.]dongybt[.]com_images_jquery.min.js.js` |
| 4 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.js` | `artifacts/dynamic-analysis-20260417/15-step-err/resources/004-https_rk[.]dongybt[.]com_app_data.js.js` |
| 5 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.7776058924377903` | `artifacts/dynamic-analysis-20260417/15-step-err/resources/005-https_rk[.]dongybt[.]com_app_data.php_sv_js_0.7776058924377903.html` |
| 6 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` | `artifacts/dynamic-analysis-20260417/15-step-err/resources/006-https_rk[.]dongybt[.]com_app_cess_index.php_id_5.js` |
| 7 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E6%96%87%E6%A1%A3%E6%9B%B4%E6%96%B0%E4%B8%AD&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_err%2F&sc=1050-1680&rn=0.4385875231185251` |  |
| 8 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_err/images/err.png` |  |
| 9 | POST | XHR | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php` | `artifacts/dynamic-analysis-20260417/15-step-err/resources/009-https_rk[.]dongybt[.]com_app_data.php.html` |

### Scripts

| Index | Source | Inline Preview |
|---:|---|---|
| 0 | `hxxps://rk[.]dongybt[.]com/images/jquery.min.js` |  |
| 1 | `hxxps://rk[.]dongybt[.]com/app/data.js` |  |
| 2 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.7776058924377903` |  |
| 3 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` |  |
| 4 | (inline) | `$(function(){rs({})}); function jump(){ window.location.href = '../index.html'; }` |

### Forms

- Form 0: method=`post`, action=`hxxps://rk[.]dongybt[.]com/step_err/`, id=`fro`

### Frames

- No `frame` / `iframe` elements.

### Links

- No anchor links captured.

## 16-step-in-fail

- Source URL: `hxxps://rk[.]dongybt[.]com/step_in_fail/`
- Final location: `hxxps://rk[.]dongybt[.]com/step_in_fail/`
- Title: `登陆失败`
- DOM role: Credential failure page.
- Capture status: `complete`
- Raw files: `artifacts/dynamic-analysis-20260417/16-step-in-fail/dom.html`, `artifacts/dynamic-analysis-20260417/16-step-in-fail/network.json`, `artifacts/dynamic-analysis-20260417/16-step-in-fail/scripts.json`, `artifacts/dynamic-analysis-20260417/16-step-in-fail/forms.json`, `artifacts/dynamic-analysis-20260417/16-step-in-fail/frames.json`, `artifacts/dynamic-analysis-20260417/16-step-in-fail/links.json`

### Requests

| Seq | Method | Type | Status | URL | Body |
|---:|---|---|---:|---|---|
| 1 | GET | Document | 200 | `hxxps://rk[.]dongybt[.]com/step_in_fail/` | `artifacts/dynamic-analysis-20260417/16-step-in-fail/resources/001-https_rk[.]dongybt[.]com_step_in_fail_.html` |
| 2 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/step_in_fail/images/m.css` |  |
| 3 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/images/jquery.min.js` | `artifacts/dynamic-analysis-20260417/16-step-in-fail/resources/003-https_rk[.]dongybt[.]com_images_jquery.min.js.js` |
| 4 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.js` | `artifacts/dynamic-analysis-20260417/16-step-in-fail/resources/004-https_rk[.]dongybt[.]com_app_data.js.js` |
| 5 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.12450475126476412` | `artifacts/dynamic-analysis-20260417/16-step-in-fail/resources/005-https_rk[.]dongybt[.]com_app_data.php_sv_js_0.12450475126476412.html` |
| 6 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` | `artifacts/dynamic-analysis-20260417/16-step-in-fail/resources/006-https_rk[.]dongybt[.]com_app_cess_index.php_id_5.js` |
| 7 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E7%99%BB%E9%99%86%E5%A4%B1%E8%B4%A5&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_in_fail%2F&sc=1050-1680&rn=0.3760322441546581` |  |
| 8 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_in_fail/images/qqmail_logo_m-043feddb2646bd6dc58dbc89c94abbf4.png` |  |
| 9 | POST | XHR | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php` | `artifacts/dynamic-analysis-20260417/16-step-in-fail/resources/009-https_rk[.]dongybt[.]com_app_data.php.html` |

### Scripts

| Index | Source | Inline Preview |
|---:|---|---|
| 0 | `hxxps://rk[.]dongybt[.]com/images/jquery.min.js` |  |
| 1 | `hxxps://rk[.]dongybt[.]com/app/data.js` |  |
| 2 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.12450475126476412` |  |
| 3 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` |  |
| 4 | (inline) | `$(function(){rs({})}); function jump(){ window.location.href="../step_in/"; }` |

### Forms

- Form 0: method=`post`, action=`hxxps://rk[.]dongybt[.]com/step_in_fail/`, id=`fro`

### Frames

- No `frame` / `iframe` elements.

### Links

- No anchor links captured.

## 17-step-code-fail

- Source URL: `hxxps://rk[.]dongybt[.]com/step_code_fail/`
- Final location: `hxxps://rk[.]dongybt[.]com/step_code_fail/`
- Title: `验证码错误`
- DOM role: Verification-code failure page.
- Capture status: `complete`
- Raw files: `artifacts/dynamic-analysis-20260417/17-step-code-fail/dom.html`, `artifacts/dynamic-analysis-20260417/17-step-code-fail/network.json`, `artifacts/dynamic-analysis-20260417/17-step-code-fail/scripts.json`, `artifacts/dynamic-analysis-20260417/17-step-code-fail/forms.json`, `artifacts/dynamic-analysis-20260417/17-step-code-fail/frames.json`, `artifacts/dynamic-analysis-20260417/17-step-code-fail/links.json`

### Requests

| Seq | Method | Type | Status | URL | Body |
|---:|---|---|---:|---|---|
| 1 | GET | Document | 200 | `hxxps://rk[.]dongybt[.]com/step_code_fail/` | `artifacts/dynamic-analysis-20260417/17-step-code-fail/resources/001-https_rk[.]dongybt[.]com_step_code_fail_.html` |
| 2 | GET | Stylesheet | 200 | `hxxps://rk[.]dongybt[.]com/step_code_fail/images/m.css` |  |
| 3 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/images/jquery.min.js` | `artifacts/dynamic-analysis-20260417/17-step-code-fail/resources/003-https_rk[.]dongybt[.]com_images_jquery.min.js.js` |
| 4 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.js` | `artifacts/dynamic-analysis-20260417/17-step-code-fail/resources/004-https_rk[.]dongybt[.]com_app_data.js.js` |
| 5 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.11379894467292129` | `artifacts/dynamic-analysis-20260417/17-step-code-fail/resources/005-https_rk[.]dongybt[.]com_app_data.php_sv_js_0.11379894467292129.html` |
| 6 | GET | Script | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` | `artifacts/dynamic-analysis-20260417/17-step-code-fail/resources/006-https_rk[.]dongybt[.]com_app_cess_index.php_id_5.js` |
| 7 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5&ac=sv&tt=%E9%AA%8C%E8%AF%81%E7%A0%81%E9%94%99%E8%AF%AF&hr=https%3A%2F%2Frk[.]dongybt[.]com%2Fstep_code_fail%2F&sc=1050-1680&rn=0.6649831357109932` |  |
| 8 | GET | Image | 200 | `hxxps://rk[.]dongybt[.]com/step_code_fail/images/qqmail_logo_m-043feddb2646bd6dc58dbc89c94abbf4.png` |  |
| 9 | POST | XHR | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php` | `artifacts/dynamic-analysis-20260417/17-step-code-fail/resources/009-https_rk[.]dongybt[.]com_app_data.php.html` |

### Scripts

| Index | Source | Inline Preview |
|---:|---|---|
| 0 | `hxxps://rk[.]dongybt[.]com/images/jquery.min.js` |  |
| 1 | `hxxps://rk[.]dongybt[.]com/app/data.js` |  |
| 2 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js&0.11379894467292129` |  |
| 3 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` |  |
| 4 | (inline) | `//onclick="jump()" function jump(){ window.location.href="../step_code/" } $(function(){rs({})});` |

### Forms

- Form 0: method=`post`, action=`hxxps://rk[.]dongybt[.]com/step_code_fail/`, id=`fro`

### Frames

- No `frame` / `iframe` elements.

### Links

- No anchor links captured.

## 18-app-data-config

- Source URL: `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js`
- Final location: `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js`
- Title: ``
- DOM role: Live configuration endpoint.
- Capture status: `complete`
- Raw files: `artifacts/dynamic-analysis-20260417/18-app-data-config/dom.html`, `artifacts/dynamic-analysis-20260417/18-app-data-config/network.json`, `artifacts/dynamic-analysis-20260417/18-app-data-config/scripts.json`, `artifacts/dynamic-analysis-20260417/18-app-data-config/forms.json`, `artifacts/dynamic-analysis-20260417/18-app-data-config/frames.json`, `artifacts/dynamic-analysis-20260417/18-app-data-config/links.json`

### Requests

| Seq | Method | Type | Status | URL | Body |
|---:|---|---|---:|---|---|
| 1 | GET | Document | 200 | `hxxps://rk[.]dongybt[.]com/app/data.php?sv=js` | `artifacts/dynamic-analysis-20260417/18-app-data-config/resources/001-https_rk[.]dongybt[.]com_app_data.php_sv_js.html` |

### Scripts

- No scripts captured.

### Forms

- No forms captured.

### Frames

- No `frame` / `iframe` elements.

### Links

- No anchor links captured.

## 19-app-cess-js

- Source URL: `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5`
- Final location: `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5`
- Title: ``
- DOM role: Tracking / telemetry JavaScript endpoint.
- Capture status: `complete`
- Raw files: `artifacts/dynamic-analysis-20260417/19-app-cess-js/dom.html`, `artifacts/dynamic-analysis-20260417/19-app-cess-js/network.json`, `artifacts/dynamic-analysis-20260417/19-app-cess-js/scripts.json`, `artifacts/dynamic-analysis-20260417/19-app-cess-js/forms.json`, `artifacts/dynamic-analysis-20260417/19-app-cess-js/frames.json`, `artifacts/dynamic-analysis-20260417/19-app-cess-js/links.json`

### Requests

| Seq | Method | Type | Status | URL | Body |
|---:|---|---|---:|---|---|
| 1 | GET | Document | 200 | `hxxps://rk[.]dongybt[.]com/app/cess/index.php?id=5` | `artifacts/dynamic-analysis-20260417/19-app-cess-js/resources/001-https_rk[.]dongybt[.]com_app_cess_index.php_id_5.js` |

### Scripts

- No scripts captured.

### Forms

- No forms captured.

### Frames

- No `frame` / `iframe` elements.

### Links

- No anchor links captured.

