http://www.geekpage.jp/web/google-maps-api/
div.table-responsive 响应式表格 响应式滚动条

table.table-striped 隔行换色
https://books.google.co.jp/books?id=7TesDAAAQBAJ&pg=PA338&lpg=PA338&dq=rest+api+java+%E4%BE%8B%E5%AD%90&source=bl&ots=_VxpD0mZ9g&sig=Zmpf2kXWlKczidxjfFW90YiWPks&hl=ja&sa=X&ved=0ahUKEwi50_DfxeTQAhWCvLwKHdfRC6sQ6AEIMjAH#v=onepage&q=rest%20api%20java%20%E4%BE%8B%E5%AD%90&f=false
form
div.form-group 两个相邻form-group之间会换行并有间距
input.form-control

div.form-inline
对所有子元素的form-control其影响排成一行

form-groupにrowクラスを同様の機能が付与されます。なのでrowクラスを別途記述する必要はありません
libStringUtil.java　decodeVal　decodeValUrl
https://blog.csdn.net/cctcc/article/details/45012239 server.xml 加
https://weblabo.oscasierra.net/java-urlencode/ java.net.URLEncoder / URLDecoder を利用する例
http://xiewenbo.iteye.com/blog/1295749 encodeURIComponent编码2次
https://segmentfault.com/q/1010000014999881 二次编码
https://blog.csdn.net/lewky_liu/article/details/79353334 java笔记-如何判断字符串的编码
https://blog.csdn.net/wangshuang1631/article/details/53158304 iso8859

 String item = request.getParameterValues("param"); // HÃ©lÃ¨ne
  item = URLEncoder.encode( model.getNameItem(), "ISO-8859-1" ); // H%C3%A9l%C3%A8ne
  item = URLDecoder.decode( item, "UTF-8" ); // and finally : Hélène

		String str = toHTMLTXTString(request.getParameter("srchBikou"));
		//str = URLEncoder.encode(str, "UTF-8");
		String decodedResult = URLDecoder.decode(str, "UTF-8");
		System.out.println(decodedResult);
		String encode = "ISO-8859-1";
		try {
		    if (str.equals(new String(str.getBytes(encode), encode))) {
		        System.out.println(encode);
		    }
		} catch (final UnsupportedEncodingException e) {
		    e.printStackTrace();
		}

		encode = "UTF-8";
		try {
		    if (str.equals(new String(str.getBytes(encode), encode))) {
		        System.out.println(encode);
		    }
		} catch (final UnsupportedEncodingException e) {
		    e.printStackTrace();
		}

		str = new String(str.getBytes("ISO-8859-1"), "UTF-8");
		System.out.println(str);
//		PrintWriter out = response.getWriter();
//		out.println("<html>");
//		out.println("<body>");
//		out.println("<h1>Hello Servlet Get</h1>");
//		out.println("</body>");
//		out.println("</html>");

		response.sendRedirect("./redirect.jsp");


    		// 戻り先URL設定
    	     var name = "あ";

    	    var name = encodeURIComponent(encodeURIComponent(name));//二次编码

    	    <%= String strbikou = encodeURIComponent(encodeURIComponent("ああ"))；%>;

		var backUrl = "<%= request.getContextPath() %>/Demo1"
				+ "?srchBikou="+ strbikou;


    	     var strbikou = "<%= "ああああ" %>";

    	     strbikou = encodeURIComponent(encodeURIComponent(strbikou));//二次编码



		var backUrl = "<%= request.getContextPath() %>/Demo1"+ "?srchBikou="+ strbikou;

		alert(backUrl);


var backUrl = "<%= request.getContextPath() %>/Demo1"+ "?srchBikou="+ encodeURIComponent(encodeURIComponent("<%= "あ" %>"));