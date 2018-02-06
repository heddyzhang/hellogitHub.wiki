active.jsp<!DOCTYPE html>
<html lang="en">
	<head>
		<meta charset="utf-8">
		<meta http-equiv="X-UA-Compatible" content="IE=edge">
		<meta name="viewport" content="width=device-width, initial-scale=1">
		<meta name="description" content="">
		<meta name="author" content="">
		<title>eCRM</title>

		<link rel="icon" href="../img/favicon_ecrm.ico" type="image/vnd.microsoft.icon" />
		<c:import url="/WEB-INF/view/common/common_js.jsp" />
		<c:import url="/WEB-INF/view/common/common_meta.jsp" />
		<c:import url="/WEB-INF/view/common/common_css.jsp" />

		<!-- HTML5 Shim and Respond.js IE8 support of HTML5 elements and media queries -->
		<!-- WARNING: Respond.js doesn't work if you view the page via file:// -->
		<!--[if lt IE 9]>
			<script src="https://oss.maxcdn.com/libs/html5shiv/3.7.0/html5shiv.js"></script>
			<script src="https://oss.maxcdn.com/libs/respond.js/1.4.2/respond.min.js"></script>
		<![endif]-->

		<!-- AngularJSとWijmoのAngularディレクティブ -->

	<c:set var="listSize" value="${tableActivityList.size()}" />
	<script type="text/javascript">
		//----------------------------------------------------
		// 初期表示
		//----------------------------------------------------
		jQuery.support.cors = true;
		// カレンダー設定
		var datepicker_option = {
			format: 'yyyy/mm/dd',
			language: 'ja',
			autoclose: true,
			clearBtn: true,
		};

		$(function(){

			// 画面の高さから背景色の幅と高さを計算する。
			$(window).bind("load resize", function() {
				topOffset = 50;
				width = (this.window.innerWidth > 0) ? this.window.innerWidth : this.screen.width;
				if (width < 768) {
					$('div.navbar-collapse').addClass('collapse');
					topOffset = 100; // 2-row-menu
				} else {
					$('div.navbar-collapse').removeClass('collapse');
				}
				var height = 0;
				var scroll = (this.document.body.scrollHeight > 0) ? (this.document.body.scrollHeight - 1) : 0;
				var window = (this.window.innerHeight > 0) ? (this.window.innerHeight - 1) : 0;
				var screen = (this.screen.height > 0) ? (this.screen.height - 1) : 0;

				if(scroll >= window && scroll >= screen){
					height = scroll - topOffset;
				}else if(window >= scroll && window >= screen){
					height = window - topOffset;
				}else{
					height = screen - topOffset;
				}
				$("#page-wrapper").css("min-height", (height) + "px");
			});

			$(':hidden[name="changeFlg"]').val("false");

			var url = window.location;
			var element = $('ul.nav a').filter(function() {
				return this.href == url || url.href.indexOf(this.href) == 0;
			}).addClass('active').parent().parent().addClass('in').parent();
			if (element.is('li')) {
				element.addClass('active');
			}

			 // テーブル設定
			$(document).ready(function() {

				$('#data_table').DataTable( {
				          "paging": false,
				   "bLengthChange": false,
				        "ordering": false,
				            "info": false,
				       "searching": false,
				    scrollCollapse: true,
				         "scrollY": '400px',
				         "scrollX": true
				});

// 			     $('#data_list').DataTable( {
// 					       "paging": false,
// 					"bLengthChange": false,
// 					     "ordering": false,
// 					         "info": false,
// 					    "searching": false,
// 					 scrollCollapse: true,
// 					      "scrollY": '50px',
// 					      "scrollX": true
// 				});
				//2017/10/26 活動一覧リサイズ設定 tshimizu Add(s)
				$(window).bind('resize', function () {
			        $('#data_table').css('width', '100%');
			        $('#data_table').DataTable().columns.adjust().draw();
			    });
				//2017/10/26 活動一覧リサイズ設定 tshimizu Add(e)
			});

			// カレンダー
			$('.datepicker').datepicker(datepicker_option);

			$('#datetimepicker1').datepicker(datepicker_option);
			$('#datetimepicker2').datepicker(datepicker_option);
			$('#datetimepicker3').datepicker(datepicker_option);
			$('#datetimepicker4').datepicker(datepicker_option);

			$('#dateRec1').datepicker(datepicker_option);
			$('#dateRec2').datepicker(datepicker_option);
			$('#dateRec3').datepicker(datepicker_option);

			// 活動履歴ダウンロードボタン 2016/08/25 Add
			$("#downloadActivity").click(function(){
				$("input[name='command']").val("download");
				var f = document.getElementById("activity");
				f.action = "${f:url('/activity/excelFileDownloadActivity')}";
				f.submit();
			});

		});

		function funcOnload(){
			$(':hidden[name="changeFlg"]').val("false");

			// エラーメッセージ表示
			if($(':hidden[name="errorMessage"]').val() != ""){
				ErrorDialog.show($(':hidden[name="errorMessage"]').val());
				var f = document.getElementById("activity");
				f.errorMessage.value = "";
			}
		}

		//----------------------------------------------------
		// 登録関係
		//----------------------------------------------------
		//登録時入力チック
		function insertCheck() {
			var val = document.getElementsByClassName("subjectInsert")[0];
			if(jsTrim( val.value ).length == 0){
				ErrorDialog.show("件名は必須入力です");
				val.focus();
				return;
			} else if (jsTrim( val.value ).length > 300) {
				ErrorDialog.show("件名は入力最大値を超えています");
				val.focus();
				return;
			}
			var val = document.getElementsByClassName("responsibleInsert")[0];
			if (jsTrim( val.value ).length > 150) {
// 2017/03/28 名称変更
//				ErrorDialog.show("担当者は入力最大値を超えています");
				<%-- 2017/09/25 担当者（登録者）→担当者（活動者）に変更
				ErrorDialog.show("担当者（登録者）は入力最大値を超えています");
								--%>
				ErrorDialog.show("担当者（活動者）は入力最大値を超えています");
				val.focus();
				return;
			}
			var datefrom = document.getElementsByClassName("datefromInsert")[0].value;
			<%-- 2017/08/17 開始時期→活動日、終了時期は削除 DEL(s)
			var dateto = document.getElementsByClassName("datetoInsert")[0].value;
			if (datefrom > dateto) {
				ErrorDialog.show("入力された時期が不正です");
				val.focus();
				return;
			}
			--%>
			var val = document.getElementsByClassName("overViewInsert")[0];
			if (jsTrim( val.value ).length > 3000) {
				// 概要→メモ変更 2016/10/06
				//ErrorDialog.show("概要は入力最大値を超えています");
				ErrorDialog.show("メモは入力最大値を超えています");
				val.focus();
				return;
			} else {
				var f = document.getElementById("activity");
				ConfirmDialog.show('登録します。', f,"${f:url('/activity/insert')}");
			}
		}

		//活動一覧入力チック
		//前後スペース削除(全角半角対応)
		function jsTrim(val) {
			var ret = val;
			ret = ret.replace( /^[\s]*/, "" );
			ret = ret.replace( /[\s]*$/, "" );
			return ret;
		}

		//----------------------------------------------------
		// 更新関係
		//----------------------------------------------------
		function updateCheck() {
			var f = document.getElementById("activity");
			var rowCount = Number(${listSize});

			// 更新時入力チェック
			if($(':hidden[name="changeFlg"]').val() == "false"){
				ErrorDialog.show("変更されておりません。");
				return;
			}

			for(i = 0; i < rowCount; i++) {
				var kbn = document.getElementsByName("tableActivityList["+i+"].creatKbn");
				if("02" == kbn[0].value){
					//件名チェック
					var val = document.getElementsByClassName("subject")[i];
					if(jsTrim( val.value ).length == 0){
						ErrorDialog.show("件名は必須入力です");
						val.focus();
						return;
					} else if (jsTrim( val.value ).length > 300) {
						ErrorDialog.show("件名は入力最大値を超えています");
						val.focus();
						return;
					}
					//担当者（活動者）チェック
					var val = document.getElementsByClassName("responsible")[i];
					if (jsTrim( val.value ).length > 150) {
// 2017/03/28 名称変更
//						ErrorDialog.show("担当者は入力最大値を超えています");
				        <%-- 2017/09/25 担当者（登録者）→担当者（活動者）に変更
						ErrorDialog.show("担当者（登録者）は入力最大値を超えています");
						--%>
						ErrorDialog.show("担当者（活動者）は入力最大値を超えています");
						val.focus();
						return;
					}
					<%-- 2017/08/17 開始時期→活動日、終了時期は削除 DEL(s)
					//契約期間チェック
					var datefrom = document.getElementsByClassName("datefrom")[i].value;
					var dateto = document.getElementsByClassName("dateto")[i].value;
					if (datefrom > dateto) {
						ErrorDialog.show("入力された時期が不正です");
						val.focus();
						return;
					}
					--%>
					//概要チェック
				var val = document.getElementsByClassName("overView")[0];
					if (jsTrim( val.value ).length > 3000) {
						// 概要→メモ変更 2016/10/06
						//ErrorDialog.show("概要は入力最大値を超えています");
						ErrorDialog.show("メモは入力最大値を超えています");
						val.focus();
						return;
					}
				}
			}
			var f = document.getElementById("activity");
			ConfirmDialog.show('更新を行います。', f,"${f:url('/activity/update')}");
		}

		//----------------------------------------------------
		// 建物一覧関係
		//----------------------------------------------------
	    // 前画面に戻る
	    function func_toPreScreen(){
			var f = document.getElementById("activity");
			var pre = f.preScreen.value;
			if(pre == "buildingMap"){
				f.returnFlg.value = 1;
			}
			f.action = "<%=request.getContextPath()%>" + "/" + pre + "/index";
			f.submit();
	    }

		// ページ番号クリック
		function func_paging( page ){
			var f = document.getElementById("activity");
			f.currentPageA.value = page;
			f.action = "${f:url('/activity/index')}";
			f.submit();
		}

		// 更新フラグ
		function funcOnChange(){
			$(':hidden[name="changeFlg"]').val("true");
		}

		// 建物一覧マウスオーバー
		function funcColorOver(row){
			if(row.cells[2].innerHTML != null && row.cells[2].innerHTML != ""
			&& row.cells[2].innerHTML != " " && row.cells[2].innerHTML != "　"){
				row.style.backgroundColor = "#FFA07A";
			}
		}

		// 建物一覧マウスアウト
		function funcColorOut(row, index){
			if(row.cells[2].innerHTML != null && row.cells[2].innerHTML != ""
			&& row.cells[2].innerHTML != " " && row.cells[2].innerHTML != "　"){
				if(index % 2 != 0){
					//奇数行
					row.style.backgroundColor = "#F9F9F9";
				}else{
					//偶数行
					row.style.backgroundColor = "#FFFFFF";
				}
			}
		}

<%-- 2017/10/30 リンク追加 Add Start --%>
		function func_targetList(){
			var f = document.getElementById("activity");
			f.action = "<%=request.getContextPath()%>" + "/targetList/index";
			f.submit();
		}
<%-- 2017/10/30 リンク追加 Add End --%>
		</script>
		<style>
			.td_right_page{
				text-align: right;
				padding-right: 60px;
				vertical-align: middle;
			}

			.bottun_padding{
				padding-right :150px;
			}

			.text_margin{
				vertical-align : middle;
			}

			.border-list{
				border-top: 1px solid #ddd;
 				border-right: 1px solid #ddd;
			}

		</style>
	</head>
	<body onload="funcOnload()">
		<div id="wrapper">
		<!-- Header -->
			<c:import url="/WEB-INF/view/common/header.jsp" />
			<!-- 【タイトル】 -->
			<div id="page-wrapper">
				<div class="row">
					<div class="col-xs-12">
						<h1 class="page-header">活動登録</h1>
						<div class="col-xs-2 col-xs-offset-10 bottun_padding">
							<a href="javascript:func_toPreScreen()" class="btn btn-success btn-block button_header">戻る</a>
						</div>
					</div>
				</div>
				<!-- 【タイトル】 -->
				<!-- 【ヘッダー】 -->
				<s:form target="_self" styleClass="form-horizontal col-xs-12 col-xs-offset-0" method="post" action="/activity/" styleId="activity">
					<div class="row">
						<div class="col-xs-12">
							<div class="table-responsive">
								<table id="data_list" class="table table-striped custom3 cell-border compact">
									<thead>
										<tr>
											<th class="text-center com-title">建物名</th>
											<th class="text-center com-title">住所</th>
											<!-- <th class="text-center">昇降機</th>
											<th class="text-center">空調</th>
											<th class="text-center">電源</th>
											<th class="text-center">照明制御</th>
											<th class="text-center">その他</th>-->
											<c:forEach var="comlist" items="${comDispList}" varStatus="status">
                                                <c:if test="${comlist.cmdDispFlg == 'T'}">
                                                    <th class="text-center com-title" style="width:80px">&nbsp;${f:h(comlist.cmdName)}</th>
                                                </c:if>
                                            </c:forEach>
                                            <%-- 2017/08/23 ターゲットリスト項目 追加 Mod(s) --%>
                                            <th class="text-center com-title">&nbsp;&nbsp;ターゲット<br>&nbsp;&nbsp;リスト</th>
											<%-- 2017/08/23 ターゲットリスト項目 追加 Mod(e) --%>
										</tr>
									</thead>
									<tbody>
										<tr>
											<td class="border-list">
												${f:h(buildingName)}
												<html:hidden property="buildingName"/>
											</td>
											<td class="border-list">
												${f:h(address)}
												<html:hidden property="address"/>
											</td>
											<c:if test="${comDispList[0].cmdDispFlg == 'T' }">
												<td class="text-center border-list">
													<c:choose>
														<c:when test="${elevator == 11}">○＋●</c:when>
														<c:when test="${elevator == 12}">○＋▲</c:when>
														<c:when test="${elevator == 13}">○</c:when>
														<c:when test="${elevator == 21}">△＋●</c:when>
														<c:when test="${elevator == 22}">△＋▲</c:when>
														<c:when test="${elevator == 23}">△</c:when>
														<c:when test="${elevator == 31}">●</c:when>
														<c:when test="${elevator == 32}">▲</c:when>
														<c:when test="${elevator == 33}">×</c:when>
														<c:otherwise>-</c:otherwise>
													</c:choose>
												</td>
											</c:if>
											<c:if test="${comDispList[1].cmdDispFlg == 'T' }">
												<td class="text-center border-list">
													<c:choose>
														<c:when test="${airConditioning == 11}">○＋●</c:when>
														<c:when test="${airConditioning == 12}">○＋▲</c:when>
														<c:when test="${airConditioning == 13}">○</c:when>
														<c:when test="${airConditioning == 21}">△＋●</c:when>
														<c:when test="${airConditioning == 22}">△＋▲</c:when>
														<c:when test="${airConditioning == 23}">△</c:when>
														<c:when test="${airConditioning == 31}">●</c:when>
														<c:when test="${airConditioning == 32}">▲</c:when>
														<c:when test="${airConditioning == 33}">×</c:when>
														<c:otherwise>-</c:otherwise>
													</c:choose>
												</td>
											</c:if>
											<c:if test="${comDispList[2].cmdDispFlg == 'T' }">
												<td class="text-center border-list">
													<c:choose>
														<c:when test="${powerSupply == 11}">○＋●</c:when>
														<c:when test="${powerSupply == 12}">○＋▲</c:when>
														<c:when test="${powerSupply == 13}">○</c:when>
														<c:when test="${powerSupply == 21}">△＋●</c:when>
														<c:when test="${powerSupply == 22}">△＋▲</c:when>
														<c:when test="${powerSupply == 23}">△</c:when>
														<c:when test="${powerSupply == 31}">●</c:when>
														<c:when test="${powerSupply == 32}">▲</c:when>
														<c:when test="${powerSupply == 33}">×</c:when>
														<c:otherwise>-</c:otherwise>
													</c:choose>
												</td>
											</c:if>
											<c:if test="${comDispList[3].cmdDispFlg == 'T' }">
												<td class="text-center border-list">
													<c:choose>
													<c:when test="${illumination == 11}">○＋●</c:when>
													<c:when test="${illumination == 12}">○＋▲</c:when>
													<c:when test="${illumination == 13}">○</c:when>
													<c:when test="${illumination == 21}">△＋●</c:when>
													<c:when test="${illumination == 22}">△＋▲</c:when>
													<c:when test="${illumination == 23}">△</c:when>
													<c:when test="${illumination == 31}">●</c:when>
													<c:when test="${illumination == 32}">▲</c:when>
													<c:when test="${illumination == 33}">×</c:when>
													<c:otherwise>-</c:otherwise>
													</c:choose>
												</td>
											</c:if>
<%-- 2017/08/17 EMSとその他を入れ替え Chg Start --%>
											<c:if test="${comDispList[4].cmdDispFlg == 'T' }">
												<td class="text-center border-list">
													<c:choose>
														<c:when test="${ems == 11}">○＋●</c:when>
														<c:when test="${ems == 12}">○＋▲</c:when>
														<c:when test="${ems == 13}">○</c:when>
														<c:when test="${ems == 21}">△＋●</c:when>
														<c:when test="${ems == 22}">△＋▲</c:when>
														<c:when test="${ems == 23}">△</c:when>
														<c:when test="${ems == 31}">●</c:when>
														<c:when test="${ems == 32}">▲</c:when>
														<c:when test="${ems == 33}">×</c:when>
														<c:otherwise>-</c:otherwise>
													</c:choose>
												</td>
											</c:if>
											<c:if test="${comDispList[5].cmdDispFlg == 'T' }">
												<td class="text-center border-list">
													<c:choose>
														<c:when test="${other == 11}">○＋●</c:when>
														<c:when test="${other == 12}">○＋▲</c:when>
														<c:when test="${other == 13}">○</c:when>
														<c:when test="${other == 21}">△＋●</c:when>
														<c:when test="${other == 22}">△＋▲</c:when>
														<c:when test="${other == 23}">△</c:when>
														<c:when test="${other == 31}">●</c:when>
														<c:when test="${other == 32}">▲</c:when>
														<c:when test="${other == 33}">×</c:when>
														<c:otherwise>-</c:otherwise>
													</c:choose>
												</td>
											</c:if>
<%-- 2017/08/17 EMSとその他を入れ替え Chg End --%>
                                            	<%-- 2017/08/23 ターゲットリスト項目 追加 Mod(s) --%>
												<td class="text-center">
													<c:if test="${targetCount > '0'}">
<%-- 2017/10/30 リンク追加 Chg Start --%>
<%-- 														<div title=${targetList}>有</div> --%>
														<div title=${targetList}><a href="javascript:func_targetList()">有</a></div>
<%-- 2017/08/17 リンク追加 Chg End --%>
													</c:if>
												</td>
												<%-- 2017/08/23 ターゲットリスト項目 追加  Mod(e) --%>
										</tr>
									</tbody>
								</table>
							</div>
						</div>
					</div>
					<!-- /.row -->
					<!-- 【ヘッダー】 -->
					<!-- 【活動履歴】 -->
					<div id="table-area" class="row for_br">
						<div class="col-xs-12">
							<div class="panel panel-primary">
								<div class="panel-heading">
									活動一覧（総件数：${totalCountA}件）
								</div>
								<div class="panel-body">
									<div class="row">
										<div class="col-xs-2 btn-br">
											<c:if test="${download01Flg == 'T' && listSize > 0}">
										    	<input type="button" id="downloadActivity" class="btn btn-success btn-xs" style="margin-bottom:5px" value=" ダウンロード " />
									    	</c:if>
									    	<c:if test="${download01Flg == 'F' || listSize == 0}">
                                            	<input type="button" id="downloadActivity" class="btn btn-success btn-xs" style="margin-bottom:5px" value=" ダウンロード " disabled="disabled" onclick=""/>
                                        	</c:if>
                                        </div>
									</div>
									<!-- /.row -->
									<div class="table-responsive">
										<table id="data_table" class="table table-striped custom3 custom6 cell-border compact">
											<thead>
												<tr>
													<%-- 2017/04/25 メモの幅調整 Mod(s) --%>
													<th class="text-center th_checkbox" style="min-width:30px!important;">&nbsp;&nbsp;削除</th>
													<th class="text-center" style="min-width:140px!important;">&nbsp;&nbsp;件名</th>
													<%-- 2017/09/25 担当者（登録者）→担当者（活動者）に変更
													<th class="text-center" style="min-width:140px!important;">&nbsp;&nbsp;担当者（登録者）</th>--%>
													<th class="text-center" style="min-width:140px!important;">&nbsp;&nbsp;担当者（活動者）</th>
													<%-- 2017/08/17 開始時期→活動日、終了時期は削除 Mod(s) --%>
													<th class="text-center" style="min-width:80px!important;">&nbsp;&nbsp;活動日</th>
													<%-- <th class="text-center" style="min-width:80px!important;">&nbsp;&nbsp;終了時期</th> --%>
													<%-- 2017/08/17 開始時期→活動日、終了時期は削除 Mod(e) --%>
													<%-- 概要→メモ変更 2016/10/06
													<th class="text-center">&nbsp;&nbsp;概要</th>
													--%>
													<th class="text-center" style="min-width:600px!important;">&nbsp;&nbsp;メモ</th>
													<th class="text-center" style="min-width:100px!important;">&nbsp;&nbsp;登録先</th>
													<th class="text-center" style="min-width:100px!important;">&nbsp;&nbsp;更新者</th><%-- 2017/03/28 項目追加--%>
													<th class="text-center" style="min-width:100px!important;">&nbsp;&nbsp;更新日</th><%-- 2017/03/28 項目追加--%>
													<%-- 2017/04/25 メモの幅調整 Mod(e) --%>
												</tr>
											</thead>
											<tbody id="data_table_body">
												<c:forEach var="tableActivityList" items="${tableActivityList}" varStatus="status" >
													<tr onMouseOver="funcColorOver(this)" onMouseOut="funcColorOut(this,${status.count})">
														<%--<c:if test="${tableActivityList.creatKbn == '02' && authActivityFlg != 'F'}">--%>
														<c:if test="${tableActivityList.creatKbn == '02' && insert03Flg != 'F'}">
															<td class="td_center text_margin"><html:checkbox name="tableActivityList" property="deleteFlg" indexed="true" onchange="funcOnChange()" /></td>
														</c:if>
														<%--<c:if test="${tableActivityList.creatKbn != '02' || authActivityFlg == 'F'}">--%>
														<c:if test="${tableActivityList.creatKbn != '02' || insert03Flg == 'F'}">
															<td></td>
														</c:if>
														<html:hidden name="tableActivityList" property="creatKbn" indexed="true"/>
														<html:hidden name="tableActivityList" property="comName" indexed="true"/>
														<html:hidden name="tableActivityList" property="buildingId" indexed="true"/>
														<html:hidden name="tableActivityList" property="seq" indexed="true"/>
														<%--<c:if test="${tableActivityList.creatKbn == '02' && authActivityFlg != 'F'}">--%>
														<c:if test="${tableActivityList.creatKbn == '02' && insert03Flg != 'F'}">
															<td><html:text name="tableActivityList" property="subject" styleClass="subject" indexed="true" onchange="funcOnChange()"/></td>
														</c:if>
														<%--<c:if test="${tableActivityList.creatKbn != '02' || authActivityFlg == 'F'}">--%>
														<c:if test="${tableActivityList.creatKbn != '02' || insert03Flg == 'F'}">
															<td>${f:h(tableActivityList.subject)}<html:hidden property="subject" styleClass="subject"/></td>
														</c:if>
														<%--<c:if test="${tableActivityList.creatKbn == '02' && authActivityFlg != 'F'}">--%>
                                                        <c:if test="${tableActivityList.creatKbn == '02' && insert03Flg != 'F'}">
															<td><html:text name="tableActivityList" property="responsible" styleClass="responsible" indexed="true" onchange="funcOnChange()"/></td>
														</c:if>
														<%--<c:if test="${tableActivityList.creatKbn != '02' || authActivityFlg == 'F'}">--%>
                                                        <c:if test="${tableActivityList.creatKbn != '02' || insert03Flg == 'F'}">
															<td>${f:h(tableActivityList.responsible)}<html:hidden property="responsible" styleClass="responsible"/></td>
														</c:if>
														<%--<c:if test="${tableActivityList.creatKbn == '02' && authActivityFlg != 'F'}">--%>
                                                        <c:if test="${tableActivityList.creatKbn == '02' && insert03Flg != 'F'}">
															<td><html:text name="tableActivityList" property="from" styleClass="datepicker datefrom td_calendar" indexed="true" onchange="funcOnChange()"/></td>
														</c:if>
														<%--<c:if test="${tableActivityList.creatKbn != '02' || authActivityFlg == 'F'}">--%>
                                                        <c:if test="${tableActivityList.creatKbn != '02' || insert03Flg == 'F'}">
															<td>${f:h(tableActivityList.from)}<html:hidden property="from" styleClass="datefrom"/></td>
														</c:if>
														<%-- 2017/08/17 開始時期→活動日、終了時期は削除 Del(s) --%>
														<%--<c:if test="${tableActivityList.creatKbn == '02' && authActivityFlg != 'F'}">--%>
														<%--
                                                        <c:if test="${tableActivityList.creatKbn == '02' && insert03Flg != 'F'}">
															<td><html:text name="tableActivityList" property="to" styleClass="datepicker dateto td_calendar" indexed="true" onchange="funcOnChange()"/></td>
														</c:if>
														--%>
														<%--<c:if test="${tableActivityList.creatKbn != '02' || authActivityFlg == 'F'}">--%>
														<%--
                                                        <c:if test="${tableActivityList.creatKbn != '02' || insert03Flg == 'F'}">
															<td>${f:h(tableActivityList.to)}<html:hidden property="to" styleClass="dateto"/></td>
														</c:if>
														--%>
														<%-- 2017/08/17 開始時期→活動日、終了時期は削除 Del(e) --%>
														<%--<c:if test="${tableActivityList.creatKbn == '02' && authActivityFlg != 'F'}">--%>
                                                        <c:if test="${tableActivityList.creatKbn == '02' && insert03Flg != 'F'}"><!-- 更新可能 -->
															<td><html:textarea name="tableActivityList" property="overView" styleClass="overView"  indexed="true" onchange="funcOnChange()" rows="3" style="width:100%;"></html:textarea></td>
														</c:if>
														<%--<c:if test="${tableActivityList.creatKbn != '02' || authActivityFlg == 'F'}">--%>
                                                        <c:if test="${tableActivityList.creatKbn != '02' || insert03Flg == 'F'}"><!-- 更新不可 -->
															<td><html:textarea name="tableActivityList" property="overView" styleClass="overView te_disp" indexed="true" readonly="true" rows="3" style="width:100%;"></html:textarea></td>
														</c:if>
														<td class="text_margin">${f:h(tableActivityList.comName)}</td>
														<td class="text_margin">${f:h(tableActivityList.updateId)}</td><%-- 2017/03/28 項目追加--%>
														<td class="td_center text_margin"><fmt:formatDate value="${tableActivityList.updateDate}" pattern="yyyy/MM/dd" /></td><%-- 2017/03/28 項目追加--%>
													</tr>
												</c:forEach>
											</tbody>
										</table>
									</div>
									<!-- /.table-responsive -->
									<div class="row">
										<div class="col-xs-12 td_right_page">
											${pageLinkA}
										</div>
										<!-- /.col-xs-12 -->
									</div>
									<div class="col-xs-2 col-xs-offset-5">
										<%--<c:if test="${authActivityFlg != 'F' && updateButton != '0'}"> --%>
										<c:if test="${insert03Flg != 'F' && updateButton != '0'}">
											<input type="button" id="btnUpdate" class="btn btn-success btn-block" value="更新" onclick="updateCheck()"/>
										</c:if>
										<%--<c:if test="${authActivityFlg == 'F' || updateButton == '0'}">--%>
										<c:if test="${insert03Flg == 'F' || updateButton == '0'}">
											<input type="button" id="btnUpdate" class="btn btn-success btn-block" value="更新" disabled="disabled" onclick=""/>
										</c:if>
									</div>
								</div>
							</div>
						</div>
					</div>
					<!-- 【活動履歴】 -->

					<!-- 【活動登録】 -->
					<div id="table-area2" class="row">
						<div class="col-xs-12">
							<div class="panel panel-primary">
								<div class="panel-heading">
								活動登録
								</div>
								<div class="panel-body">
									<!-- 【活動編集】 -->
									<div class="row">
										<div class="col-xs-12">
											<div class="form-group form-group-input">
												<div class="col-xs-12">
													<label for="id" class="col-xs-2 alert alert-form-label">件名</label>
													<div class="col-xs-10 form-inline form-input-area">
													<html:text property="insertSubject" styleClass="form-control file_width_more subjectInsert" />
													</div>
												</div>
											</div>

											<div class="form-group form-group-input">
												<div class="col-xs-12">
													<%-- 2017/03/28 名称変更
													<label for="id" class="col-xs-2 alert alert-form-label">担当者</label>
													--%>
													<%-- 2017/09/25 担当者（登録者）→担当者（活動者）に変更
													<label for="id" class="col-xs-2 alert alert-form-label">担当者（登録者）</label>
													--%>
													<label for="id" class="col-xs-2 alert alert-form-label">担当者（活動者）</label>
													<div class="col-xs-10 form-inline form-input-area">
														<html:text property="insertResponsible" styleClass="form-control file_width_more responsibleInsert" />
													</div>
												</div>
											</div>

											<div class="form-group form-group-input">
												<div class="col-xs-12">
													<label for="id" class="col-xs-2 alert alert-form-label">活動日</label><%-- 2017/08/17 開始時期→活動日、終了時期は削除 Mod --%>
													<div class="col-xs-10 form-inline form-input-area">
														<html:text property="insertFrom" styleClass="form-control datepicker phone-number-menu-new datefromInsert"/>
														<%-- 2017/08/17 開始時期→活動日、終了時期は削除 Del(s)
														<label>～</label>
														<html:text property="insertTo" styleClass="form-control datepicker phone-number-menu-new datetoInsert"/>
														--%>
													</div>
												</div>
											</div>
											<div class="form-group form-group-input">
												<div class="col-xs-12">
													<%-- 概要→メモ変更 2016/10/06
													<label for="id" class="col-xs-2 alert alert-form-label">概要<br>&nbsp;</label>
													--%>
													<label for="id" class="col-xs-2 alert alert-form-label">メモ<br>&nbsp;</label>
													<div class="col-xs-10 form-inline form-input-area">
														<html:textarea property="insertOverView" styleClass="form-control file_width_more overViewInsert"></html:textarea>
													</div>
												</div>
											</div>
										</div>
										<!-- /.col-xs-12 -->
									</div>
									<!-- /.row -->
									<!-- 【活動編集】 -->
									<div class="col-xs-2 col-xs-offset-5 for_br">
										<%--<c:if test="${authActivityFlg != 'F'}">--%>
										<c:if test="${insert03Flg != 'F'}">
											<input type="button" id="btnInsert" class="btn btn-success btn-block" value="新規登録" onclick="insertCheck()"/>
										</c:if>
										<%--<c:if test="${authActivityFlg == 'F'}">--%>
                                        <c:if test="${insert03Flg == 'F'}">
											<input type="button" id="btnInsert" class="btn btn-success btn-block" value="新規登録" disabled="disabled" onclick=""/>
										</c:if>
									</div>
								</div>
							</div>
						</div>
					</div>
					<!-- 【活動登録】 -->
					<html:hidden property="errorMessage"/>			<!-- エラーハンドリング対応 -->
					<html:hidden property="buildingId"/>			<!-- 建物ID -->
					<html:hidden property="userId"/>				<!-- ログインユーザＩＤ -->
					<%--<html:hidden property="authActivityFlg"/>--%>		<!-- 活動登録権限 -->
					<html:hidden property="insert03Flg"/>           <!-- 活動登録権限 2016/07/04 Mod-->
					<html:hidden property="updateButton"/>			<!-- 更新ボタン制御用 -->
					<html:hidden property="changeFlg"/>				<!-- 変更フラグ -->
					<html:hidden property="totalCountA"/>				<!-- 総件数 -->
					<html:hidden property="currentPageA"/>			<!-- 現ページ -->
					<html:hidden property="pageLinkA"/>				<!-- 総ページ数 -->
					<html:hidden property="preScreen"/>				<!-- 前画面コード -->
					<html:hidden property="returnFlg"/>				<!-- リターンフラグ -->
					<html:hidden property="preStyleFlg"/>			<!-- スタイルシート用フラグ（保持）-->
					<html:hidden property="preMapOpenFlg" />			<!-- 「詳細な検索条件」状態用フラグ（保持） -->
					<html:hidden property="preSearchOpenFlg" />			<!-- 「詳細な検索条件」状態用フラグ（保持） -->
					<html:hidden property="prePageCount"/>			<!-- 現ページ（保持） -->
					<html:hidden property="resetFlg"/>				<!-- リセットフラグ -->
					<html:hidden property="preBuildingSearchName"/>	<!-- 建物名（保持） -->
					<html:hidden property="prePrefectures"/>		<!-- 地域（都道府県）（保持） -->
					<html:hidden property="preCity"/>				<!-- 地域（市区町村）（保持） -->
					<html:hidden property="preAddress"/>			<!-- 住所（保持） -->
					<html:hidden property="preCompDateFromYear"/>	<!-- 完成時期FromYear（保持） -->
					<html:hidden property="preCompDateFromMonth"/>	<!-- 完成時期FromMonth（保持） -->
					<html:hidden property="preCompDateToYear"/>		<!-- 完成時期ToYear（保持） -->
					<html:hidden property="preCompDateToMonth"/>	<!-- 完成時期ToMonth（保持） -->
					<html:hidden property="preProgressYear"/>		<!-- 完成からの経過年数（保持） -->
					<html:hidden property="prePoint"/>				<!-- 拠点からの距離(拠点)（保持） -->
					<html:hidden property="preRange"/>				<!-- 拠点からの距離(km)（保持） -->
					<html:hidden property="preCommodity"/>			<!-- 商材分類（保持） -->
					<html:hidden property="preSElevator"/>			<!-- 商材（昇降機）（保持） -->
					<html:hidden property="preSAircon"/>			<!-- 商材（空調）（保持） -->
					<html:hidden property="preSPower"/>				<!-- 商材（電源）（保持） -->
					<html:hidden property="preSLight"/>				<!-- 商材（照明制御）（保持） -->
					<html:hidden property="preSOther"/>				<!-- 商材（その他）（保持） -->
					<html:hidden property="preSEms"/>               <!-- 商材（EMS）（保持）2016/07/11 Add -->
					<html:hidden property="preHElevator"/>			<!-- 保守（昇降機）（保持） -->
					<html:hidden property="preHAircon"/>			<!-- 保守（空調）（保持） -->
					<html:hidden property="preHPower"/>				<!-- 保守（電源）（保持） -->
					<html:hidden property="preHLight"/>				<!-- 保守（照明制御）（保持） -->
					<html:hidden property="preHOther"/>				<!-- 保守（その他）（保持） -->
					<html:hidden property="preHEms"/>               <!-- 保守（EMS）（保持）2016/07/11 Add -->
					<html:hidden property="preBuildUse"/>			<!-- 建物用途（保持） -->
					<html:hidden property="preScale"/>				<!-- 規模感（内容）（保持） -->
					<html:hidden property="preScaleSign"/>			<!-- 規模感（等号）（保持） -->
					<html:hidden property="preBuildingId"/>			<!-- 建物ID（保持） -->
					<html:hidden property="preSelect"/>				<!-- 選択行（保持） -->
					<html:hidden property="totalPageCnt"/>			<!-- 総ページ数（保持） -->
					<html:hidden property="currentPage"/>			<!-- 現ページ（保持） -->
					<html:hidden property="totalCount"/>			<!-- 総件数（保持） -->
					<html:hidden property="tenantFlg"/>             <!-- テナント有り無し 2016/07/07 Add -->
                    <html:hidden property="tenantName"/>            <!-- テナントグループ会社名 2016/07/07 Add -->
                    <html:hidden property="tenantRyaku"/>           <!-- テナントグループ会社略称 2016/07/07 Add -->
                    <html:hidden property="tarSeq"/>
				</s:form>
			</div>
			<!-- /.page-wrapper -->
		</div>
		<!-- /.wrapper -->
	</body>
</html>
