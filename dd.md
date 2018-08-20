https://dev.classmethod.jp/etc/java-util-sql-date-difference/
https://blog.csdn.net/yang5726685/article/details/78268506
https://blog.csdn.net/ITshu/article/details/1772786
https://stackoverflow.com/questions/24736427/how-to-get-date-from-a-resultset

	ps.setDate(3, new java.sql.Date(date.getTime())); 

	/**
	 * 日付型の文字列から日付型を変換(yyyy-MM-dd HH:mm:ss)
	 * @param dateInString
	 * @return
	 */
	public static Date formatDate(String dateInString) throws Exception {

		Date date = null;
		try {
			SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
			date = sdf.parse(dateInString);
		} catch (ParseException e) {
			// TODO 自動生成された catch ブロック
			throw e;
		}

		return date;

	}

	public static String getLastYM() {
		Calendar cal = Calendar.getInstance();
		// 月計算
		cal.add(Calendar.MONTH, -1);

		Date lastMonthDate = cal.getTime();
		SimpleDateFormat sdf = new SimpleDateFormat("yyyyMM");

		return sdf.format(lastMonthDate);
	}