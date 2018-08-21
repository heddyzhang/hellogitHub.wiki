https://dev.classmethod.jp/etc/java-util-sql-date-difference/
https://blog.csdn.net/yang5726685/article/details/78268506
https://blog.csdn.net/ITshu/article/details/1772786
https://stackoverflow.com/questions/24736427/how-to-get-date-from-a-resultset

private static java.sql.Date getCurrentSqlDate() {
    java.util.Date today = new java.util.Date();
    return new java.sql.Date(today.getTime());
}

	  @Test
	    public void testDate() {
	        SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd hh:mm:ss");
	        Date date1;
			try {
				int i = dateCheck("2009-12-31 12:11:01.322", "2009-12-31 12:11:01.322");
				assertThat(i, is(0));

			} catch (Exception e) {
				// TODO 自動生成された catch ブロック
				e.printStackTrace();
			}



	    }

	    public int dateCheck(String strDate1, String strDate2) throws Exception {
	    	if (strDate1 == null && strDate2 == null) return 0;

	    	if (strDate1 == null) return -1;

	    	if (strDate2 == null) return 1;

	    	try {
		    	SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd hh:mm:ss");
	    		Date date1 = sdf.parse(strDate1);
				Date date2 = sdf.parse(strDate2);

		        System.out.println("date1 : " + sdf.format(date1));
		        System.out.println("date2 : " + sdf.format(date2));

		        if (date1.compareTo(date2) > 0) {
		        	return 1;
		        } else if (date1.compareTo(date2) < 0) {
		        	return -1;
		        } else {
		        	return 0;
		        }
			} catch (ParseException e) {
				// TODO 自動生成された catch ブロック
				throw e;
			}
	    }

List<String> myList = new ArrayList<String>();
myList.add("Apple");
myList.add("Banana");
myList.add("Orange");
Object[] myArray = myList.toArray();
for (Object myObject : myArray) {
   System.out.println(myObject);
}