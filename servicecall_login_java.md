# 用例场景（登录）Java实现范例

## 服务端

````java
public class SMLogin implements ServiceMethod {

	@Override
	public void execute(ServicePeer peer, Request req, Context ctx) {
		peer.beginTransaction();
		String key = "";
		if (true) {
			Random ro = new Random(System.currentTimeMillis());
			key = "" + ro.nextInt(99999999 - 10000000) + 10000000;

			Answer a = new Answer();
			a.setStatus(StatusConst.CONTINUE);
			ValueMap rs = a.sureResult();
			rs.put("Key", key);

			peer.writeAnswer(a, null);
		}

		if (true) {
			ServiceRequest sr = peer.readRequest(30 * 1000);

			Request req2 = sr.getRequest();
			Context ctx2 = sr.getContext();

			String user = req2.getString("User");
			String pass = req2.getString("Password");
			Answer a = new Answer();
			ValueMap rs = a.sureResult();
			if (user != null && pass != null && user.equals("test")
					&& pass.equals(key)) {
				rs.put("Done", true);
				rs.put("UID", 12345);
			} else {
				rs.put("Done", false);
				rs.put("Why", "user or pass invalid");
			}
			peer.writeAnswer(a, null);
		}
	}
}
````

## 客户端

````java
Client cl = ...
Address addr = ...

if (true) {
	Request req = new Request();
	Context ctx = new Context();

	Answer answer = cl.invoke(addr, req, ctx);
	answer.checkError();
	if (answer.isDone()) {
		ValueMap rs = answer.sureResult();
		key = rs.getString("Key");
	} else {
		...
	}
}
if (true) {
	Request req = new Request();
	req.put("User", user);
	req.put("Password", key);
	Context ctx = new Context();

	Answer answer = cl.invoke(addr, req, ctx);
	answer.checkError();
	...
}
````