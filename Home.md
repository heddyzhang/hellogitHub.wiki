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


	/**
	 * 添付書類　検索
	 * @param conn
	 * @param form
	 * @param request
	 * @throws Exception
	 */
	public void getAppend( Connection conn, ISCP2903Form form, HttpServletRequest request ) throws Exception {
		StringBuffer      sbSql          = new StringBuffer();
		ArrayList<String> whereValue     = new ArrayList<String>();
		CommonLogic       logic          = new CommonLogic();
		TableObject       table          = new GeneralPurposeMst();
		Vector<Object>    searchList     = new Vector<Object>();

		String itemCd2 = "";
		String itemCd3 = "";

		Integer lostAge         = 0; // 喪失時年齢(X歳)
		Integer retireAgeYears  = 0; // 退職日時点の年齢(X歳)
		Integer retireAgeMonth  = 0; // 退職日時点の年齢(Yヵ月)

		try{
			if ( "1".equals(form.getPensionReceive()) ){
				// 受給権あり

				if (form.getApplyContent().equals("1")) {
					// 申請内容　年金
					itemCd2 = "1";	// 全て年金
				}else if (form.getApplyContent().equals("2")) {
					// 申請内容　一時金
					itemCd2 = "3";	// 全て一時金
				}else if (form.getApplyContent().equals("3")) {
					// 申請内容　年金・一時金
					itemCd2 = "2";	// 一部一時金
				}
// TODO 連合会移換以外の場合 itemCd2を設定
				/*
				if ( "1".equals(form.getLifePen1ReceiveWay()) && "1".equals(form.getLifePen2ReceiveWay()) && !"4".equals(form.getDisLifePenReceiveWay()) && "1".equals(form.getLimitPenReceiveWay()) ){
					itemCd2 = "1";	// 全て年金
				}else if ( "2".equals(form.getLifePen1ReceiveWay()) && "2".equals(form.getLifePen2ReceiveWay()) && "4".equals(form.getDisLifePenReceiveWay()) && "3".equals(form.getLimitPenReceiveWay()) ){
					itemCd2 = "3";	// 全て一時金
				}else{
					itemCd2 = "2";	// 一部一時金
				}
				*/
// TODO 条件変更
				if ( !"3".equals(itemCd2) ){
					// 「全て一時金」以外
					retireAgeYears = Integer.parseInt( libStringUtil.Nvl(form.getRetireAgeYears(), "0") );
					retireAgeMonth = Integer.parseInt( libStringUtil.Nvl(form.getRetireAgeMonth(), "0") );
//					lostAge = ( retireAgeYears * 12 + retireAgeMonth - 8 ) / 12;	// ①X歳を月に換算、②Yヵ月と合算、③8ヵ月減算、④X歳に戻す
					lostAge = ( retireAgeYears * 12 + retireAgeMonth + 4 ) / 12;	// ①X歳を月に換算、②Yヵ月と合算、③4ヵ月加算、④X歳に戻す
					//
					// 終身年金開始年齢チェック
					if (itemCd3.equals("")){
						if ( !form.getStartAgeLifePen().equals("")) {
							// 終身年金開始年齢が指定されている場合
							if ( Integer.parseInt( form.getStartAgeLifePen() ) <= lostAge ) {
								// 終身年金開始年齢が退職時年齢+4ヶ月以下の場合
								if ( form.getContactOverseasLife().equals("1") ) {
									// 現住所の海外居住が選択されている場合
									itemCd3 = "3";
								}else{
									// 現住所の海外居住が選択されていない場合
									itemCd3 = "2";
								}
							}
						}
					}
					// 有期年金開始年齢チェック
					if (itemCd3.equals("")){
						if ( !form.getStartAgeLimitPen().equals("")) {
							// 有期年金開始年齢が指定されている場合
							if ( Integer.parseInt( form.getStartAgeLimitPen() ) <= lostAge ) {
								// 有期年金開始年齢が退職時年齢+4ヶ月以下の場合
								if ( form.getContactOverseasLife().equals("1") ) {
									// 現住所の海外居住が選択されている場合
									itemCd3 = "3";
								}else{
									// 現住所の海外居住が選択されていない場合
									itemCd3 = "2";
								}
							}
						}
					}
					if (itemCd3.equals("")){
						itemCd3 = "1";
					}
/*					if ( "".equals( form.getStartAgeLifePen() ) && lostAge >= Integer.parseInt( form.getStartAgeLimitPen() )
					|| ( lostAge >= Integer.parseInt( form.getStartAgeLifePen() ) && "".equals( form.getStartAgeLimitPen() ) )
					|| ( lostAge >= Integer.parseInt( form.getStartAgeLifePen() ) && lostAge >= Integer.parseInt( form.getStartAgeLimitPen() ) )
					){
						itemCd3 = "2";	// 退職日時点の年齢(Ｘ歳　Yヵ月)+4ヶ月≧選択年齢に達した場合

						if ( "1".equals( form.getContactOverseasLife() ) ){
							itemCd3 = "3";	// ご連絡先の海外居住にチェックがある場合
						}
					}else{
						itemCd3 = "1";
					}
*/
				}
			}else{
				// 受給権なし
				itemCd2 = form.getWithdrawLumpsumRcvWay();	// 脱退一時金受給方法
				itemCd3 = "";
			}

			// SELECT文作成
			sbSql.append( ISCP29Sql.GET_CODE_2903 );
			whereValue.add( "26" );
			whereValue.add( form.getPensionReceive() );	// ITEM_CD_1	受給権あり・なし
			whereValue.add( form.getPensionReceive() );	// ITEM_CD_1	受給権あり・なし
			whereValue.add( itemCd2 );	// ITEM_CD_2	年金・一時金
			whereValue.add( itemCd2 );	// ITEM_CD_2	年金・一時金
			whereValue.add( itemCd3 );	// ITEM_CD_3	退職年齢・海外居住
			whereValue.add( itemCd3 );	// ITEM_CD_3	退職年齢・海外居住
			whereValue.add( "" );	// ITEM_CD_4
			whereValue.add( "" );	// ITEM_CD_4
			whereValue.add( "" );	// ITEM_CD_5
			whereValue.add( "" );	// ITEM_CD_5

			searchList = logic.executeSQL(conn, sbSql.toString(), whereValue, table);

			// 1件以上存在する場合
			if( searchList.size() != 0 ){
				form.setAppendList( searchList );
			}else{
				form.setErrorFlg("1");
			}
		}catch( Exception e ){
			throw e;
		}
<!DOCTYPE html>
<html>
<head>
    <script language='javascript' src='http://ajax.googleapis.com/ajax/libs/jquery/1/jquery.min.js'></script>
    <script language='javascript' type='text/javascript'>

        $(document).ready(
            function()
            {
                $('.userlist :checkbox').click(function(){
                    var result="";
                    $('#a1').html("");
                    $(".userlist :checkbox:checked").each(function(){
                        var $user = $(this).next();
                        result+=$user.text()+',';
                    });

                    if(result!=""){
                        result=result.substring(0,result.lastIndexOf(','));
                        result+= "<BR>";
                    }
                    $('#a1').html(result);
                   // var $value=$(this).next();
                   // alert($value.text());
                });
            }
        );
        function test(){
            var result="";
            $('#a2').text("");
            $(".userlist2 :checkbox:checked").each(function(){
                var $user = $(this).next();
                result+=$user.text()+',';
            });

            if(result!=""){
                result=result.substring(0,result.lastIndexOf(','));
            }
            $('#a2').text(result);
            // var $value=$(this).next();
            // alert($value.text());
        }
    </script>
</head>
<body>
<div class="userlist">
    <input id="58" type="checkbox" name="58" />bumen1:<span>aa sir</span><br>
    <input id="59" type="checkbox" name="59" />bumen2:<span>bb sir</span><br>
    <input id="60" type="checkbox" name="59" />bumen3:<span>cc sir</span>
</div>
<div class="userlist2">
    <input id="8" type="checkbox" name="58" onclick = "test()"/>bumen3:<span>dd sir</span><br>
    <input id="9" type="checkbox" name="59" onclick = "test()"/>bumen4:<span>ee sir</span><br>
</div>
<span id="a1"></span><span id="a2"></span>mail text
</body>
</html>
    	String input = "one";

    	String[] arr = input.split(",");
    	List<> aa = new ArrayList();
    	for (String s : arr) {
    	    enntity = service.getuerlist(s);
    	    aa.add(enntity)
    	}
form.userlst = aa;

