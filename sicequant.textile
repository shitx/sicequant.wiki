Welcome to the sicequant wiki!

2020-07-08
1 与其他人沟通记录
1.1 与wenwei沟通
	自己写了个简单框架，跑历史回测
	期货：ricequant(eric弄的),joinquant
	股票：跑策略，手动下单
	交易信号：啥时候买入卖出？
	基金：etf，手动下，长期跟进
1.2 与haotian沟通
	接口调用权限申请流程：交易所只和券商、机构合作，需几十万一年：http://www.szsi.cn/cpfw/fwsq/hq/sfbz-2.htm
	接口调用权限申请其他思路：去券商开通账号（跟你开户的券商申请程序交易接口，ctp(期货)之类的，我用的是咱们在汇迪一起开户的国元期货，券商的话我不推荐国元 据说有好多别的期货佣金更低，你最好多问几家.
	注意：haotian开通的是期货交易账号，所以只可申请期货的程序交易。如开通股票交易账号，有可能可以申请股票交易权限）
1.3 与凤羽沟通
	历史数据可以用joinquant的。tushare也靠谱。

2 要解决的问题。继续补充
2.1 历史数据
	jointquant。免费，支持分钟级交易行情数据。tik数据需付费。邮件沟通中。 - https://www.joinquant.com/help/api/help?name=JQData#%E8%8E%B7%E5%8F%96%E4%BA%A4%E6%98%93%E8%A1%8C%E6%83%85%E6%95%B0%E6%8D%AE
	问题：每天有100万条记录的限制。按分钟级算，每支股票每天1440，可支持1000000/1440=694支股票。暂时先注册4个账号。保证每天可获取到最常用的2000支股票。
	tushare。免费，haotian用过。但貌似只支持日级交易数据。 - https://tushare.pro/document/2?doc_id=244
	秒级tik数据：可以考虑淘宝购买。80每月。
	存储：可以考虑用mysql, DolphinDB - https://zhuanlan.zhihu.com/p/49069873
2.2 回测
	框架可以自己写
2.3 策略
	待开展
2.4 交易
	接口调用权限。参考haotian1.2的思路，多和几家券商聊一下，开通账号，申请程序交易接口权限
