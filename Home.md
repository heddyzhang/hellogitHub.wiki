<!DOCTYPE html>
<html lang="en">

<head>
	<meta charset="utf-8">
	<meta http-equiv="X-UA-Compatible" content="IE=edge">
	<meta name="viewport" content="width=device-width, initial-scale=1">
	<meta name="description" content="">
	<meta name="author" content="">
	<title>eCRM</title>

	<link rel="icon" href="../img/favicon_ecrm.ico" type="image/vnd.microsoft.icon" />
	<link href="../css/jquery.dataTables.min.css" rel="stylesheet" type="text/css">
	<link href="../css/select-multiple.css" media="screen" rel="stylesheet" type="text/css">
	<link href="../css/import.css" rel="stylesheet">

	<!-- MAP関連 -->
	<script type="text/javascript" src="http://maps.google.com/maps/api/js?language=ja"></script>
	<script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
<!--
	<script type="text/javascript" src="http://maps.google.com/maps/api/js?language=ja&key=AIzaSyC_oWJ_-doeD5D0CSDe4C0lj5fL0bSzVJU"></script>
	<script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
 -->
	<script src="../js/import.js"></script>
	<script src="../js/portamento.js"></script>
	<script src="../js/jquery.select-multiple.js" type="text/javascript"></script>
	<script src="../js/jquery.blockUI.js"></script>

	<!-- HTML5 Shim and Respond.js IE8 support of HTML5 elements and media queries -->
	<!-- WARNING: Respond.js doesn't work if you view the page via file:// -->
	<!--[if lt IE 9]>
				<script src="https://oss.maxcdn.com/libs/html5shiv/3.7.0/html5shiv.js"></script>
				<script src="https://oss.maxcdn.com/libs/respond.js/1.4.2/respond.min.js"></script>
		<![endif]-->

	<!-- AngularJSとWijmoのAngularディレクティブ -->

	<!--<c:set var="mapListSize" value="${mapList.size()}" /> -->
	<script type="text/javascript">
		jQuery.support.cors = true;
		var map;
		var marker = new Array();
		var infoWindows = new Array();
		var createWin = null;

		// 画面遷移前確認用フラグ
		var moveOk = "F";

		//button
		$(function() {

			// エラーメッセージ表示
			if($(':hidden[name="errorMessage"]').val() != null){
				if($(':hidden[name="errorMessage"]').val() != ""){
					$("input[name='command']").val("");
					ErrorDialog.show($(':hidden[name="errorMessage"]').val());
				}
			}

			// リスト表示切替
			$('input[name="hisFlg"]:radio').change(function() {
				<%-- 2017/10/24 変更フラグ取得方法見直し saito Add(s)--%>
				if(getChangeFlg(0)){
					if(confirm("建物一覧または活動一覧の変更が保存されていません。\n本当に移動しますか？")){
						//子画面を閉じた時に確認ダイアログが出ないようにする
						moveOk = "T";
					} else {
						//確認ダイアログでキャンセルボタン押下した時はラジオボタンを変更前の状態に戻す
						if($('input[name=hisFlg]:checked').val() == "T") {
							$('input[name=hisFlg]:eq(0)').prop("checked",true);
						} else {
							$('input[name=hisFlg]:eq(1)').prop("checked",true);
						}
						return false;
					}
				}
				<%-- 2017/10/24 変更フラグ取得方法見直し saito Add(e)--%>
				search();
			});

			// ダウンロードボタン
			$("#download").click(function(){
				$("input[name='command']").val("download");
				var f = document.getElementById("targetListForm");
				f.action = "${f:url('/targetList/excelFileDownload')}";
				f.submit();
			});

			// 活動履歴ダウンロードボタン 2016/08/25 Add
			$("#downloadActivity").click(function(){
				$("input[name='command']").val("download");
				var f = document.getElementById("targetListForm");
				f.action = "${f:url('/targetList/excelFileDownloadActivity')}";
				f.submit();
			});

			// 地図表示ボタン 2017/04/17 Add
			$("#showMap").click(function(){
				$.blockUI({message:'しばらくお待ちください'});// 2017/04/27 please wait表示
				setTimeout(function(){
				$("#table-area5").css('display', 'block');
				$("html,body").animate({scrollTop:$('#table-area5').offset().top - 80}, 600);
				$("#table-area6").css('display', 'block');
				$("#icon-up").show();
				$("#icon-down").hide();
				$(':hidden[name="select"]').val('');
				$(':hidden[name="mapFlg"]').val("1");
				initializeMap();
				},200);
			});

			//table
			$(document).ready(function() {
				// ターゲットリスト一覧
				$('#data_table').DataTable( {
					"paging": false,
					"bLengthChange": false,
					"ordering": false,
					"info": false,
			 		"searching": false,
					scrollCollapse: true,
					"autoWidth": false,
				 	"scrollY": '550px',
				 	"scrollX": true
				}).columns.adjust().draw();
				// 建物一覧
				$('#data_table2').DataTable( {
					       "paging": false,
					"bLengthChange": false,
					     "ordering": false,
					         "info": false,
					    "searching": false,
					 scrollCollapse: true,
						"autoWidth": false,//2017/09/21 add
					      "scrollY": '2520px',//2017/09/19 mod
					      "scrollX": true
				}).columns.adjust().draw();//2017/09/21 add

				// 活動一覧
				$('#data_table_history').DataTable( {
					       "paging": false,
					"bLengthChange": false,
					     "ordering": false,
					         "info": false,
					    "searching": false,
					 scrollCollapse: true,
					      "scrollY": '420px',//2017/10/25 幅調整 tshimizu Mod//430
					      "scrollX": true
				});
			});
			$("#table-area3").css('visibility', 'hidden');  // 一覧非表示
			$("#table-area4").css('visibility', 'hidden');  // 一覧非表示
			$("#table-area5").css('display', 'none');       // 地図非表示  (2017/04/17 Add)
			$("#table-area6").css('display', 'none');       // 地図非表示  (2017/04/17 Add)

			// 画面遷移前確認用
			$(document).ready(function(){
				$(window).on("beforeunload",function(e){
					//alert('★changeFlg=[' + getChangeFlg(0) + '] moveOk=[' + moveOk + ']');
					<%-- 2017/10/24 変更フラグ取得方法見直し saito Mod(s)--%>
					<%-- if($(':hidden[name="changeFlgTarget"]').val() == "true"){ --%>
					if(getChangeFlg(0)){
					<%-- 2017/10/24 変更フラグ取得方法見直し saito Mod(e)--%>
						if(moveOk != "T") {
							//2017/10/24 メッセージ変更 saito Mod(s)
							//return "建物一覧の変更が保存されていません。\n本当に移動しますか？";
							return "建物一覧または活動一覧の変更が保存されていません。\n本当に移動しますか？";
							//2017/10/24 メッセージ変更 saito Mod(e)
						}
					}

					//2017/10/24 beforeunload処理が2箇所にあるので1箇所に統合 saito Add(s)
		        	if(createWin != null) {
						createWin.close();
					}
					//2017/10/24 beforeunload処理が2箇所にあるので1箇所に統合 saito Add(e)
				});
			});
			$(window).bind('resize', function () {
		        $('#data_table').css('width', '100%');
		        $('#data_table').DataTable().columns.adjust().draw();
		        //2017/09/21 ズームアウト時比率リサイズ tshimizu Add(s)
		        funcAjax($(':hidden[name="targetListName"]').val());
		        $('#data_table2').css('width', '100%');
		        $('#data_table2').DataTable().columns.adjust().draw();
		        //2017/09/21 ズームアウト時比率リサイズ tshimizu Add(e)
		        //2017/10/25 活動一覧リサイズ設定 tshimizu Add(s)
		        funcBuildingAjax();
		        $('#data_table_history').css('width', '100%');
		        //2017/10/25 活動一覧リサイズ設定 tshimizu Add(e)

		    });

		});

		<%-- 2017/10/24 未保存の変更データがある時、確認ダイアログ表示 Add(s) --%>
		// 建物一覧と活動一覧に未保存の変更データが1件以上あるか？
		// @param flg (0=建物一覧と活動一覧、1=建物一覧のみ、2=活動一覧のみ)
		function getChangeFlg( flg ) {
			var rtnVal = false;
			var changeFlgMsg = "";
			var rowCountBuilding = data_table2.rows.length - 1;
			var rowCountHistory = data_table_history.rows.length - 1;
			if (flg == 0 || flg == 1) {
				changeFlgMsg = "建物[" + rowCountBuilding + "]＝";
				for (var k=0; k<rowCountBuilding; k++) {
					var changeFlg = $(':hidden[name="targetBuildingList['+ k +'].dataChangeFlg"]').val();
					if (changeFlg == "true") {
						rtnVal = true;
					}
					changeFlgMsg = changeFlgMsg + changeFlg + "/";
				}
			}
			if (flg == 0 || flg == 2) {
				changeFlgMsg = changeFlgMsg + "\n活動[" + rowCountHistory + "]＝";
				for (var k=0; k<rowCountHistory; k++) {
					var changeFlg = $(':hidden[name="targetHistoryList['+ k +'].dataChangeFlg"]').val();
					if (changeFlg == "true") {
						rtnVal = true;
					}
					changeFlgMsg = changeFlgMsg + changeFlg + "/";
				}
			}
			// デバッグ用メッセージ
			//alert(changeFlgMsg);
			//alert("rtnVal = " + rtnVal);

			return rtnVal;
		}
		<%-- 2017/10/24 未保存の変更データがある時、確認ダイアログ表示 Add(e) --%>

		function initializeMenu(){
			var sMenu = document.getElementById("sideMenu");
			sMenu.innerHTML = "<object width=\"100%\" height=\"100%\" type=\"text/html\" data=\"side-menu.html\"></object>";
		}

		function search() {
			var f = document.getElementById("targetListForm");
			$("input[name='command']").val("search");
			f.action = "<%=request.getContextPath()%>" + "/targetList/search";
	        f.submit();
		}

		<%-- 2017/09/15 絞り込み条件 変更 tshimizu Mod(s)--%>
		function Refiners(){
			<%-- 2017/10/24 変更フラグ取得方法見直し saito Mod(s)--%>
			<%-- if($(':hidden[name="changeFlgTarget"]').val() == "true"){ --%>
			if(getChangeFlg(0)){
			<%-- 2017/10/24 変更フラグ取得方法見直し saito Mod(e)--%>
	            ErrorDialog.show("変更中のデータがあります。\n先に更新を行ってください。");
	            return;
			} else {
				//funcBuildingUpdateAjax()
				funcAjax($(':hidden[name="targetListName"]').val());
			}
		}
		<%-- 2017/09/15 絞り込み条件 変更 tshimizu Mod(e)--%>

		// カレンダー設定
		var datepicker_option = {
			format: 'yyyy/mm/dd',
			language: 'ja',
			autoclose: true,
			clearBtn: true,
		};
		$(function() {
			$('.datepicker').datepicker(datepicker_option);
		});

		// チェックボックス
		$(function(){
			$('#allcheck').click(function(){
				if(this.checked){
					$('#data_table_body input').prop({'checked':'checked'});
				}else{
					$('#data_table_body input').prop({'checked':false});
				}
			});
		});

		// レコード選択
		function selRecode( idx ){
			return;

			var idTbl = document.getElementById('data_table_body');
			var tblRow = idTbl.rows[idx];

			$('#idTatemono').val( tblRow.cells[2].firstChild.data);
			$('#idAddress').val( tblRow.cells[3].firstChild.data);
			$('#idShokoki').val( tblRow.cells[4].firstChild.data);
			$('#idKucho').val( tblRow.cells[5].firstChild.data);
			$('#idDengen').val( tblRow.cells[6].firstChild.data);
		}

		function funcAddBuilding(len){
	        var f = document.getElementById("targetListForm");
	        var cnt = 0;
	        for(var i=0; i<len; i++){
	        	if($('input[name="targetList[' + i + '].chkFlg"]').prop('checked') == true) {
	        		cnt++;
	        		if(cnt >= 2) {
	        			ErrorDialog.show("追加の場合は、選択は1件のみです。");
			            return;
	        		}
	        		f.tarSeq.value = $(':hidden[name="targetList[' + i + '].tarSeq"]').val()

	        	}
	        }
	     // 更新時入力チェック
	        if(cnt == 0){
	            ErrorDialog.show("選択されておりません。");
	            return;
	        }
	        //moveOk = "T";		// 2017/10/24 未保存の変更データがある時、確認ダイアログ表示 Del
	        f.action = "<%=request.getContextPath()%>" + "/addTargetList/index";
	        f.submit();

		}

		<%-- 2017/04/12 システム改善17A_No2 (NPC)saito Mod(s) --%>
		// リスト削除ボタン
		function funcDel(len){
			var f = document.getElementById("targetListForm");

	        var cnt = 0;
	        var flgSameTargetUser = true;
    		//alert("loginUserName=" + f.loginBuRyakuUserName.value);
	        for(var i=0; i<len; i++){
	        	if($('input[name="targetList[' + i + '].chkFlg"]').prop('checked') == true) {
	        		cnt++;
	        		//alert("targetUserName=" + $('input[name="targetList[' + i + '].tarUserName"]').val());
	        		if (f.loginBuRyakuUserName.value != $('input[name="targetList[' + i + '].tarUserName"]').val()){
	        			flgSameTargetUser = false;
	        		}
	        	}
	        }

			<%-- 2017/04/26 管理者およびシステム管理者が削除可能 (NPC)saito Mod(s) --%>
			// 管理者でもターゲットリスト作成者以外はエラー
			// システム管理者はターゲットリスト作成者でなくても良い
	        if (f.loginRoleId.value == '01') {
	            ErrorDialog.show("管理者かつターゲットリスト作成者のみ、リスト削除可能です。");
	            return;
	        }
			else if (f.loginRoleId.value == '02') {
				if (flgSameTargetUser == false) {
		            ErrorDialog.show("管理者かつターゲットリスト作成者のみ、リスト削除可能です。");
		            return;
		        }
	        }
			<%-- 2017/04/26 管理者およびシステム管理者が削除可能 (NPC)saito Mod(e) --%>

			// 更新時入力チェック
	        if(cnt == 0){
	            ErrorDialog.show("選択されておりません。");
	            return;
	        }

			$("input[name='command']").val("delete");
			var f = document.getElementById("targetListForm");
			//moveOk = "T";		// 2017/10/24 未保存の変更データがある時、確認ダイアログ表示 Del
			ConfirmDialog.show('リストを削除します。', f,"${f:url('/targetList/delete')}");
		}
		<%-- 2017/04/12 システム改善17A_No2 (NPC)saito Mod(e) --%>

		<%-- 2017/04/12 システム改善17A_No2 (NPC)saito Mod(s) --%>
		// クローズボタン
		function funcClose(len){
			var f = document.getElementById("targetListForm");

	        var cnt = 0;
	        var flgSameTargetUser = true;
    		//alert("loginUserName=" + f.loginBuRyakuUserName.value);
	        for(var i=0; i<len; i++){
	        	if($('input[name="targetList[' + i + '].chkFlg"]').prop('checked') == true) {
	        		cnt++;
	        		//alert("targetUserName=" + $('input[name="targetList[' + i + '].tarUserName"]').val());
	        		if (f.loginBuRyakuUserName.value != $('input[name="targetList[' + i + '].tarUserName"]').val()){
	        			flgSameTargetUser = false;
	        		}
	        	}
	        }

			<%-- 2017/04/26 管理者およびシステム管理者が削除可能 (NPC)saito Mod(s) --%>
			// 管理者でもターゲットリスト作成者以外はエラー
			// システム管理者はターゲットリスト作成者でなくても良い
	        if (f.loginRoleId.value == '01') {
	            ErrorDialog.show("管理者かつターゲットリスト作成者のみ、クローズ可能です。");
	            return;
	        }
			else if (f.loginRoleId.value == '02') {
				if (flgSameTargetUser == false) {
		            ErrorDialog.show("管理者かつターゲットリスト作成者のみ、クローズ可能です。");
		            return;
		        }
	        }
			<%-- 2017/04/26 管理者およびシステム管理者が削除可能 (NPC)saito Mod(e) --%>


			// 更新時入力チェック
	        if(cnt == 0){
	            ErrorDialog.show("選択されておりません。");
	            return;
	        }

			var f = document.getElementById("targetListForm");
			//moveOk = "T";		// 2017/10/24 未保存の変更データがある時、確認ダイアログ表示 Del
			ConfirmDialog.show('リストをクローズします。', f,"${f:url('/targetList/close')}");
		}

		// ターゲットリストの建物追加ボタン
		function funcAddBuildingFromList(){
	        var f = document.getElementById("targetListForm");
	        //moveOk = "T";		// 2017/10/24 未保存の変更データがある時、確認ダイアログ表示 Del
	        f.action = "<%=request.getContextPath()%>" + "/addTargetList/index";
	        f.submit();

		}
		<%-- 2017/04/12 システム改善17A_No2 (NPC)saito Mod(e) --%>

		// セレクト
		// $(function(){
		//     $('.select').select2();
		// });
		//検索条件リセット
		 $(function(){
			 $(":reset").click(function(){
				$('form')[1].reset();
			 });
		 });

		//2017/10/24 beforeunload処理が2箇所にあるので1箇所に統合 saito Del(s)
		/*
		 $(document).ready(function(){
		        $(window).on("beforeunload",function(e){
					if(createWin != null) {
						createWin.close();
					}
		        });
		    });
		*/
		//2017/10/24 beforeunload処理が2箇所にあるので1箇所に統合 saito Del(e)

		$(function() {
			$("#btnNEW").click(function(){
				var f = document.getElementById("targetListForm");
				var w = ( $(window).width()-1200 ) / 2;
				var h = ( $(window).height()-500 ) / 2;

				// 2017/10/24 未保存の変更データがある時、確認ダイアログ表示 Add(s)
				<%-- 2017/10/24 変更フラグ取得方法見直し saito Mod(s)--%>
				<%-- if($(':hidden[name="changeFlgTarget"]').val() == "true"){ --%>
				if(getChangeFlg(0)){
				<%-- 2017/10/24 変更フラグ取得方法見直し saito Mod(e)--%>
					if(confirm("建物一覧または活動一覧の変更が保存されていません。\n本当に移動しますか？")){
						//子画面を閉じた時に確認ダイアログが出ないようにする
						moveOk = "T";
					} else {
						return false;
					}
				}
				// 2017/10/24 未保存の変更データがある時、確認ダイアログ表示 Add(e)

				createWin = window.open("<%=request.getContextPath()%>" + "/createTargetList/index", "create" ,"height=500,width=1200,left="+w+",top="+h);
				$.blockUI({
					message: null,
					baseZ: 9000
					});
			});

			// 新規登録ボタン
			$("#idCreate").click(function(){
				<%-- 2017/08/10 活動一覧の新規登録ボタンは画面遷移ではなく子画面呼出に修正 (NPC)saito Mod(s) --%>
				<%--
				$("input[name='command']").val("search");
		        var f = document.getElementById("targetListForm");
		        f.buildingId.value = $(':hidden[name="buildingId"]').val();
		        f.preScreen.value = "targetList";
		        f.action = "<%=request.getContextPath()%>" + "/activity/index";
		        f.submit();
		        --%>
				var url = "";
				var f = document.getElementById("targetListForm");
				var screenId = "AddActivity";	//呼元画面によって処理が異なる
				var buildingId = $(':hidden[name="buildingId"]').val();
				var tarSeq = $(':hidden[name="tarSeq"]').val();<%--2017/10/27 ターゲットリスト更新日時用 tshimizu Add --%>

				url = "/ecrm" + "/addActivity/index?screenId=" + screenId + "&buildingId=" + buildingId  + "&tarSeq=" + tarSeq ;<%--2017/10/27 ターゲットリスト更新日時用 tshimizu Mod --%>
				createWin = window.open(url,"AddActivity","width=1200,height=500,menubar=no,toolbar=no,resizable=yes");
				$.blockUI({
					message: null,
					baseZ: 9000
				});
		        <%-- 2017/08/10 活動一覧の新規登録ボタンは画面遷移ではなく子画面呼出に修正 (NPC)saito Mod(e) --%>
			});

			//前後スペース削除(全角半角対応)
			function jsTrim(val) {
				var ret = val;
				ret = ret.replace( /^[\s]*/, "" );
				ret = ret.replace( /[\s]*$/, "" );
				return ret;
			}

			// （建物一覧）更新ボタン
			$("#btnBuilding").click(function(){
				var rowCount = data_table2.rows.length - 1;
				<%-- 2017/10/24 変更フラグ取得方法見直し saito Mod(s)--%>
				<%-- if($(':hidden[name="changeFlgTarget"]').val() == "true"){ --%>
				if(getChangeFlg(0)){
				<%-- 2017/10/24 変更フラグ取得方法見直し saito Mod(e)--%>
					for(i = 0; i < rowCount; i++) {
						//概要チェック
						var val = document.getElementsByName("targetBuildingList["+ i + "].overView")[0];
						if (jsTrim( val.value ).length > 140) {
							ErrorDialog.show("概要は入力最大値を超えています");
							val.focus();
							return;
						}
					}
					confirmDialogShow();
				} else {
		            ErrorDialog.show("変更されておりません。");
		            return;
				}
			});
		});

		<%-- 2017/09/22 不要なため コメント tshimizu(s)
        function funcOnload() {
        	// 脈ソートボタン名を昇順降順で切り替える
        	funcBtnHopeFlgSort();
        }
             2017/09/22 不要なため コメント tshimizu(e) --%>

		// 確認ダイアログ表示
		function confirmDialogShow(){
			var f = document.getElementById("targetListForm");
			BootstrapDialog.show({
								size: BootstrapDialog.SIZE_SMALL,
								closable: false,
								title: '確認',
								message:'更新します。<br>よろしいですか？',
								buttons: [{
											label: 'OK',
											id: 'okButton',
											action: function (dialog) {
											dialog.close();
											funcBuildingUpdateAjax();
											}
								}, {
									label: 'キャンセル',
									action: function (dialog) {
									dialog.close();
									}
								}]
			});

		}

		// 建物一覧マウスオーバー
		function funcColorOver(row){
			if(row.cells[1].innerHTML != null && row.cells[1].innerHTML != ""
			&& row.cells[1].innerHTML != " " && row.cells[1].innerHTML != "　"){
				row.style.backgroundColor = "#FFA07A";
			}
		}

		// 建物一覧マウスアウト
		function funcColorOut(row, index){
			if(row.cells[1].innerHTML != null && row.cells[1].innerHTML != ""
			&& row.cells[1].innerHTML != " " && row.cells[1].innerHTML != "　"){
				if(index % 2 != 0){
					//奇数行
					row.style.backgroundColor = "#F9F9F9";
				}else{
					//偶数行
					row.style.backgroundColor = "#FFFFFF";
				}
			}
		}

		// 更新フラグ
	    function funcOnChange(){
	        $(':hidden[name="changeFlg"]').val("true");
	    }

	 // 更新フラグ
		function funcBuildingListChange(idx){
			<%-- 2017/10/24 変更フラグ取得方法見直し saito Del
			$(':hidden[name="changeFlgTarget"]').val("true");
			--%>
			$(':hidden[name="targetBuildingList[' + idx+ '].dataChangeFlg"]').val("true");
		}

	    //モーダル解除
	    function funcUnblock(){
	    	createWin = null;
	    	$.unblockUI();
	    	// 2017/01/05 再検索追加 子画面側から親画面側へ処理移動のため
	    	search();
	    }

        <%-- 2017/08/10 (NPC)saito Add(s) --%>
	    //モーダル解除（再検索なし）
	    function funcUnblockNotSearch(){
	    	createWin = null;
	    	$.unblockUI();
	    }
        <%-- 2017/08/10 (NPC)saito Add(e) --%>

		<%-- 2017/04/12 システム改善17A_No2 (NPC)saito Add(s) --%>
		//ユーザ選択画面表示
		function func_toUserSelect(v_tarSeq){
			var url = "";
			var screenId = "TargetList";	//呼元画面によって処理が異なる

			// 2017/10/24 未保存の変更データがある時、確認ダイアログ表示 Add(s)
			<%-- 2017/10/24 変更フラグ取得方法見直し saito Mod(s)--%>
			<%-- if($(':hidden[name="changeFlgTarget"]').val() == "true"){ --%>
			if(getChangeFlg(0)){
			<%-- 2017/10/24 変更フラグ取得方法見直し saito Mod(e)--%>
				if(confirm("建物一覧または活動一覧の変更が保存されていません。\n本当に移動しますか？")){
					//子画面を閉じた時に確認ダイアログが出ないようにする
					moveOk = "T";
				} else {
					return false;
				}
			}
			// 2017/10/24 未保存の変更データがある時、確認ダイアログ表示 Add(e)

			url = "/ecrm" + "/userSelect/index?screenId=" + screenId + "&tarSeq=" + v_tarSeq;
			createWin = window.open(url,"UserSelect","width=800,height=500,menubar=no,toolbar=no,resizable=yes");
				$.blockUI({
				message: null,
				baseZ: 9000
			});
		}
		<%-- 2017/04/12 システム改善17A_No2 (NPC)saito Add(e) --%>

		function onTableClick(seq,tarName,SelectList) {//2017/10/23 添付項目有無用(SelectList) tshimizu Add

			// 2017/10/24 未保存の変更データがある時、確認ダイアログ表示 Add(s)
			<%-- 2017/10/24 変更フラグ取得方法見直し saito Mod(s)--%>
			<%-- if($(':hidden[name="changeFlgTarget"]').val() == "true"){ --%>
			if(getChangeFlg(0)){
			<%-- 2017/10/24 変更フラグ取得方法見直し saito Mod(e)--%>
				if(confirm("建物一覧または活動一覧の変更が保存されていません。\n本当に移動しますか？")){
					//子画面を閉じた時に確認ダイアログが出ないようにする
					//moveOk = "T";
				} else {
					return false;
				}
			}
			// 2017/10/24 未保存の変更データがある時、確認ダイアログ表示 Add(e)

			$("#table-area4").css('visibility', 'hidden');  // 一覧非表示
			$("#table-area5").css('display', 'none');       // 地図非表示 2017/04/17 Add
			$("#table-area6").css('display', 'none');       // 地図非表示 2017/04/17 Add
			$(':hidden[name="select"]').val('');			// 地図非表示 2017/04/17 Add
			$(':hidden[name="mapFlg"]').val("0");           // 地図非表示 2017/04/17 Add
			// マーカークリア
			removerMakers();

			if(seq != "" && seq != "0"){

				var f = document.getElementById("targetListForm");
				$("input[name='command']").val("building");

				f.tarSeq.value = seq;
				f.selectList.value = SelectList;//2017/10/23 添付項目有無用 tshimizu Add
				f.tagCurrentPage.value = $(':hidden[name="tagCurrentPage"]').val();

				$("#table-area3").css('visibility', 'visible');
				$("html,body").animate({scrollTop:$('#table-area3').offset().top - 80}, 600);

				<%-- 2017/10/24 変更フラグ取得方法見直し saito Add(s)--%>
				// 活動一覧を空にする（裏で保持している活動一覧の変更フラグをリセットするため）
				$('#data_table_history tbody').html("");
				<%-- 2017/10/24 変更フラグ取得方法見直し saito Add(e)--%>

				// 活動履歴取得
				funcAjax(tarName);

			}
		}

		//2017/04/17 システム改善17A_No4 (NPC)saito Mod(s)
		//function onBuildingTableClick(buildingId) {
		function onBuildingTableClick(buildingId, buildingName) {
			if(buildingId != "" && buildingId != "0"){

				// 2017/10/24 未保存の変更データがある時、確認ダイアログ表示 Add(s)
				// 活動一覧に未保存があるか？
				if(getChangeFlg(2)){
					if(confirm("活動一覧の変更が保存されていません。\n本当に移動しますか？")){
					} else {
						return false;
					}
				}
				// 2017/10/24 未保存の変更データがある時、確認ダイアログ表示 Add(e)

				var f = document.getElementById("targetListForm");
				$("input[name='command']").val("history");

				f.buildingId.value = buildingId;

				$("html,body").animate({scrollTop:$('#table-area4').offset().top - 80}, 600);
				$("#table-area4").css('visibility', 'visible');

				//活動一覧の登録先に選択した建物名をセット
				if(buildingName != ""){
					document.getElementById("selectedBuildingName").innerHTML = buildingName;
				}

				// 活動履歴取得
				funcBuildingAjax();

			}
		}
		//2017/04/17 システム改善17A_No4 (NPC)saito Mod(e)

		function funcAjax(tarName){
			var f = document.getElementById("targetListForm");
			$("input[name='command']").val("building");
			f.tagCurrentPage.value = $(':hidden[name="tagCurrentPage"]').val();

			$.ajax({
				type: 'post',
				dataType: 'json',
				url: "${f:url('/targetList/toGetBuildingList')}",
				cache: false,
				data: $('#targetListForm').serializeArray(),
				success: function (json) {
					var $content = $('#data_table2 tbody');
					var wk_val = "";
					var count = 0;
					var seq = 0; // 2017/04/17 Add (NPC)masaki
					var activitycnt = 0;
					var element = document.getElementById("buildingSize");
					if(json[0].buildingId == "" || "<%= (String) session.getAttribute("download01Flg") %>" == 'F') {
						$("#download").prop("disabled", true);
						$("#showMap").prop("disabled", true);   // 2017/04/17 Add
					} else if ("<%= (String) session.getAttribute("download01Flg") %>" == 'T'){
						$("#download").prop("disabled", false);
						$("#showMap").prop("disabled", false);  // 2017/04/17 Add
					}
					if(json[0].buildingId == "" || $('input[name=hisFlg]:checked').val() === "T") {
						$("#btnBuilding").prop("disabled", true);
						if ($('input[name=hisFlg]:checked').val() === "T") {
							$("#btnAddFromList").prop("disabled", true);
						} else {
							$("#btnAddFromList").prop("disabled", false);
						}
						<%-- 2017/09/22不要なためコメント tshimizu(s)
						$("#btnHopeOn").prop("disabled", true);
						$("#btnHopeOff").prop("disabled", true);
						$("#btnHopeNull").prop("disabled", true);

						 //2017/08/31 17A_No97 (NPC)tshimizu Add(s)
						$("#btnProgressNull").prop("disabled", true);
						 //2017/08/31 17A_No97 (NPC)tshimizu Add(e)
						 2017/09/22不要なためコメント tshimizu(e) --%>

					} else {
						$("#btnBuilding").prop("disabled", false);
						$("#btnAddFromList").prop("disabled", false);
						<%-- 2017/09/22不要なためコメント tshimizu(s)
						$("#btnHopeOn").prop("disabled", false);
						$("#btnHopeOff").prop("disabled", false);
						$("#btnHopeNull").prop("disabled", false);

						//2017/08/31 17A_No97 (NPC)tshimizu Add(s)
						$("#btnProgressNull").prop("disabled", false);
						//2017/08/31 17A_No97 (NPC)tshimizu Add(e)
						  2017/09/22不要なためコメント tshimizu(e) --%>
					}
					for (var i =0; i<json.length; i++) {
						//wk_val = wk_val + "<tr>" // 2017/04/17 Upd (NPC)masaki
						seq  = i + 1;
						wk_val = wk_val + "<tr id='targetlist_tr_" + i + "' onClick='funcBuildingListClick(this, " + seq + ");' onMouseOver='funcColorOverTlist(this," + i + ")' onMouseOut='funcColorOutTlist(this," + i + ")'>"
										+ "<input type='hidden' name='targetBuildingList[" + i + "].seq' value='" + seq  + "'/>"
										+ "<input type='hidden' name='targetBuildingList[" + i + "].tabSeq' value='" + json[i].tabSeq  + "'/>"
						                + "<input type='hidden' name='targetBuildingList[" + i + "].buildingId' value='" + json[i].buildingId  + "'/>"
						                + "<input type='hidden' name='targetBuildingList[" + i + "].dataChangeFlg' value='false' class='dataChangeFlg'/>"
						               // + "<td><input type='text' class='responsible in_disp' readonly='readonly' value='" + json[i].buildingName +  "'></td>";
						               + "<input type='hidden' name='targetBuildingList[" + i + "].buildingName' value='" + json[i].buildingName  + "'/>" // 2017/04/01 Add ↓
						               + "<input type='hidden' name='targetBuildingList[" + i + "].latitude' value='" + json[i].latitude  + "'/>"
						               + "<input type='hidden' name='targetBuildingList[" + i + "].longitude' value='" + json[i].longitude  + "'/>"
						               + "<input type='hidden' name='targetBuildingList[" + i + "].pageCount' value='" + json[i].pageCount  + "'/>"       // 2017/04/01 Add ↑

						//2017/09/15 絞り込み条件 変更 tshimizu Mod(s)
						// 建物名
						wk_val = wk_val + "<td><div style='width:150px;white-space:pre-wrap;'>" + json[i].buildingName +"</div></td>";

						// 住所
						wk_val = wk_val + "<td><div style='width:100px;white-space:pre-wrap;'>" + json[i].address +  "</div></td>";
						//2017/09/15 絞り込み条件 変更 tshimizu Mod(e)
						// 活動列
						if(json[i].exsists == "T") {
							//2017/04/17 システム改善17A_No4 (NPC)saito Mod(s)
							//wk_val = wk_val + "<td class='text-center'><a href='javascript:onBuildingTableClick(" + json[i].buildingId + ");'>有</a></td>";
							//wk_val = wk_val + "<td class='text-center'><a href='javascript:onBuildingTableClick(" + json[i].buildingId + ",\"" + json[i].buildingName + "\");'>有</a></td>";
						    // 2017/09/22 td_center追加 shimizu Add
							wk_val = wk_val + "<td class='td_center'><input type='button' class='btn btn-success btn-xs' value='有' onClick='return onBuildingTableClick(" + json[i].buildingId + ",\"" + json[i].buildingName + "\")'></td>";
							//2017/04/17 システム改善17A_No4 (NPC)saito Mod(e)
							activitycnt++;
					    } else {
							//wk_val = wk_val + "<td></td>"; // 2017/04/12 Mod
							if(json[i].buildingId != ""){
							    // 2017/09/22 td_center追加 shimizu Add
								wk_val = wk_val + "<td class='td_center'><input type='button' class='btn btn-default btn-xs' value='－' onClick='return onBuildingTableClick(" + json[i].buildingId + ",\"" + json[i].buildingName + "\")'></td>";
							} else {
								wk_val = wk_val + "<td></td>"
							}
						}

						// 脈
						if(json[i].buildingId != ""){
							<%-- 2017/08/31 17A_No97 (NPC)tshimizu Mod(s) --%>
							if($('input[name=hisFlg]:checked').val() === "T") {
								// 2017/09/22 td_center追加 shimizu Add
								wk_val = wk_val + "<td><select name='targetBuildingList[" + i + "].hopeFlg' onchange='funcBuildingListChange(" + i + ")' class='td_center form-control hope ' Disabled='true'>";
							} else {
								// 2017/09/22 td_center追加 shimizu Add
								wk_val = wk_val + "<td><select name='targetBuildingList[" + i + "].hopeFlg' onchange='funcBuildingListChange(" + i + ")' class='td_center form-control hope '>";
							}
							<%-- 2017/08/31 17A_No97 (NPC)tshimizu Mod(e) --%>

							<%-- 2017/04/17 システム改善17A_No5 (NPC)saito Mod(s) --%>
							/*
							if(json[i].hopeFlg == 'T') {
								wk_val = wk_val + "<option value=''></option><option value='T' selected='selected'>脈有り</option><option value='F'>脈無し</option>";
							} else if(json[i].hopeFlg == 'F') {
								wk_val = wk_val + "<option value=''></option><option value='T'>脈有り</option><option value='F' selected='selected'>脈無し</option>";
							} else {
								wk_val = wk_val + "<option value='' selected='selected'></option><option value='T'>脈有り</option><option value='F'>脈無し</option>";
							}
							*/
							<%-- 2017/04/17 システム改善17A_No5 (NPC)saito Mod(e) --%>
							<%-- 2017/08/31 17A_No97 (NPC)tshimizu Mod(s) --%>
							if(json[i].hopeFlg == '0') {
								wk_val = wk_val + "<option value=''></option><option value='0' selected='selected'>0:脈無</option><option value='1'>1:脈有</option><option value='2'>2:条件付き（補助金）</option><option value='3'>3:条件付き（入札）</option>";
							} else if(json[i].hopeFlg == '1') {
								wk_val = wk_val + "<option value=''></option><option value='0'>0:脈無</option><option value='1' selected='selected'>1:脈有</option><option value='2'>2:条件付き（補助金）</option><option value='3'>3:条件付き（入札）</option>";
							} else if(json[i].hopeFlg == '2') {
								wk_val = wk_val + "<option value=''></option><option value='0'>0:脈無</option><option value='1'>1:脈有</option><option value='2' selected='selected'>2:条件付き（補助金）</option><option value='3'>3:条件付き（入札）</option>";
							} else if(json[i].hopeFlg == '3') {
								wk_val = wk_val + "<option value=''></option><option value='0'>0:脈無</option><option value='1'>1:脈有</option><option value='2'>2:条件付き（補助金）</option><option value='3' selected='selected'>3:条件付き（入札）</option>";
							} else {
								wk_val = wk_val + "<option value='' selected='selected'></option><option value='0'>0:脈無</option><option value='1'>1:脈有</option><option value='2'>2:条件付き（補助金）</option><option value='3'>3:条件付き（入札）</option>";
							}
							<%-- 2017/08/31 17A_No97 (NPC)tshimizu Mod(e) --%>

							wk_val = wk_val +  "</select></td>";
						} else {
							wk_val = wk_val + "<td></td>";
						}

						<%-- 2017/08/31 17A_No97 (NPC)tshimizu Add(s) --%>
						// 進捗
						if(json[i].buildingId != ""){
							if($('input[name=hisFlg]:checked').val() === "T") {
								wk_val = wk_val + "<td><select name='targetBuildingList[" + i + "].progressFlg' onchange='funcBuildingListChange(" + i + ")' class='td_center form-control hope' Disabled='true'>";
							} else {
								wk_val = wk_val + "<td><select name='targetBuildingList[" + i + "].progressFlg' onchange='funcBuildingListChange(" + i + ")' class='td_center form-control hope'>";
							}

							<%-- 2017/04/17 システム改善17A_No5 (NPC)saito Mod(s) --%>
							/*
							if(json[i].hopeFlg == 'T') {
								wk_val = wk_val + "<option value=''></option><option value='T' selected='selected'>脈有り</option><option value='F'>脈無し</option>";
							} else if(json[i].hopeFlg == 'F') {
								wk_val = wk_val + "<option value=''></option><option value='T'>脈有り</option><option value='F' selected='selected'>脈無し</option>";
							} else {
								wk_val = wk_val + "<option value='' selected='selected'></option><option value='T'>脈有り</option><option value='F'>脈無し</option>";
							}
							*/
							<%-- 2017/04/17 システム改善17A_No5 (NPC)saito Mod(e) --%>

							if(json[i].progressFlg == '1') {
								wk_val = wk_val + "<option value=''></option><option value='1' selected='selected'>1:初回訪問</option><option value='2'>2:再訪問</option><option value='3'>3:引合</option><option value='4'>4:現地調査</option><option value='5'>5:見積提示</option><option value='6'>6:条件交渉中</option><option value='7'>7:内示／受注</option>";
							} else if(json[i].progressFlg == '2') {
								wk_val = wk_val + "<option value=''></option><option value='1'>1:初回訪問</option><option value='2' selected='selected'>2:再訪問</option><option value='3'>3:引合</option><option value='4'>4:現地調査</option><option value='5'>5:見積提示</option><option value='6'>6:条件交渉中</option><option value='7'>7:内示／受注</option>";
							} else if(json[i].progressFlg == '3') {
								wk_val = wk_val + "<option value=''></option><option value='1'>1:初回訪問</option><option value='2'>2:再訪問</option><option value='3' selected='selected'>3:引合</option><option value='4'>4:現地調査</option><option value='5'>5:見積提示</option><option value='6'>6:条件交渉中</option><option value='7'>7:内示／受注</option>";
							} else if(json[i].progressFlg == '4') {
								wk_val = wk_val + "<option value=''></option><option value='1'>1:初回訪問</option><option value='2'>2:再訪問</option><option value='3'>3:引合</option><option value='4' selected='selected'>4:現地調査</option><option value='5'>5:見積提示</option><option value='6'>6:条件交渉中</option><option value='7'>7:内示／受注</option>";
							} else if(json[i].progressFlg == '5') {
								wk_val = wk_val + "<option value=''></option><option value='1'>1:初回訪問</option><option value='2'>2:再訪問</option><option value='3'>3:引合</option><option value='4'>4:現地調査</option><option value='5' selected='selected'>5:見積提示</option><option value='6'>6:条件交渉中</option><option value='7'>7:内示／受注</option>";
							} else if(json[i].progressFlg == '6') {
								wk_val = wk_val + "<option value=''></option><option value='1'>1:初回訪問</option><option value='2'>2:再訪問</option><option value='3'>3:引合</option><option value='4'>4:現地調査</option><option value='5'>5:見積提示</option><option value='6' selected='selected'>6:条件交渉中</option><option value='7'>7:内示／受注</option>";
							} else if(json[i].progressFlg == '7') {
								wk_val = wk_val + "<option value=''></option><option value='1'>1:初回訪問</option><option value='2'>2:再訪問</option><option value='3'>3:引合</option><option value='4'>4:現地調査</option><option value='5'>5:見積提示</option><option value='6'>6:条件交渉中</option><option value='7' selected='selected'>7:内示／受注</option>";
							} else {
								wk_val = wk_val + "<option value='' selected='selected'></option><option value='1'>1:初回訪問</option><option value='2'>2:再訪問</option><option value='3'>3:引合</option><option value='4'>4:現地調査</option><option value='5'>5:見積提示</option><option value='6'>6:条件交渉中</option><option value='7'>7:内示／受注</option>";
							}


							wk_val = wk_val +  "</select></td>";
						} else {
							wk_val = wk_val + "<td></td>";
						}
						<%-- 2017/08/31 17A_No97 (NPC)tshimizu Add(e) --%>

						//2017/09/15 絞り込み条件 変更 (概要の枠調整) tshimizu Mod(s)
						// 概要
						if(json[i].buildingId != "" && $('input[name=hisFlg]:checked').val() != "T"){
							wk_val = wk_val + "<td><textarea name='targetBuildingList[" + i + "].overView' onchange='funcBuildingListChange(" + i + ")'  class='overView' rows='3' cols='30' wrap='soft' maxlength='140' style='width:100%;white-space:pre-wrap;'>" + json[i].overView +  "</textarea></td>";
						} else {
							wk_val = wk_val + "<td><textarea name='targetBuildingList[" + i + "].overView' class='overView te_disp ' rows='3' cols='30' wrap='soft' readonly='readonly'  maxlength='140' style='width:100%;white-space:pre-wrap;'>" + json[i].overView +  "</textarea></td>";
						}
						//2017/09/15 絞り込み条件 変更 tshimizu Mod(e)

						//2017/10/12 成果物一覧画面製造 tshimizu Add(s)
						// 添付
						if(json[i].userFlg == "T"){//2017/10/23 添付項目有無用 tshimizu Add
							if(json[i].fileExsists == "T") {
								//2017/04/17 システム改善17A_No4 (NPC)saito Mod(s)
								//wk_val = wk_val + "<td class='text-center'><a href='javascript:onBuildingTableClick(" + json[i].buildingId + ");'>有</a></td>";
								//wk_val = wk_val + "<td class='text-center'><a href='javascript:onBuildingTableClick(" + json[i].buildingId + ",\"" + json[i].buildingName + "\");'>有</a></td>";
								wk_val = wk_val + "<td class='text-center'><input type='button' class='btn btn-success btn-xs' value='有' onClick='return funcFileMove(" + json[i].tabSeq + ", "+ json[i].buildingId + ")'></td>";
								//2017/04/17 システム改善17A_No4 (NPC)saito Mod(e)
								activitycnt++;
						    } else {
								//wk_val = wk_val + "<td></td>"; // 2017/04/12 Mod
								if(json[i].buildingId != ""){
									wk_val = wk_val + "<td class='text-center'><input type='button' class='btn btn-default btn-xs' value='－' onClick='return funcFileMove(" + json[i].tabSeq + ", "+ json[i].buildingId + ")'></td>";
								} else {
									wk_val = wk_val + "<td></td>"
								}
						    }
						}else{
							wk_val = wk_val + "<td></td>"//2017/10/23 添付項目有無用 tshimizu Add
						}
					    //2017/10/12 成果物一覧画面製造 tshimizu Add(e)

						wk_val = wk_val + "</tr>";
						if(json[i].buildingId != ""){
							count++;
						}
					}
					element.innerText = "ターゲットリスト ： " + tarName + "（総件数：" + count + "件）";
					<%-- 2017/10/24 変更フラグ取得方法見直し saito Del
					$(':hidden[name="changeFlgTarget"]').val("false");
					--%>
					$(':hidden[name="targetListName"]').val(tarName);
					$content.html( wk_val );
					//テーブルの建物一覧に紐付く活動が合計で1件もない場合には、活動一覧ダウンロードボタンを無効化する。
					if(activitycnt == 0 || "<%= (String) session.getAttribute("download01Flg") %>" == 'F') {
						$("#downloadActivity").prop("disabled", true);
					} else if ("<%= (String) session.getAttribute("download01Flg") %>" == 'T'){
						$("#downloadActivity").prop("disabled", false);
					}

				},
				error: function (XMLHttpRequest, textStatus, errorThrown) {
					//alert( "ERROR" + errorThrown.message );
					<%-- プルダウンの要素取得程度の処理なのでエラー処理はさせない想定 --%>
				}

			});
		}

		// 活動一覧変更
		function funcBuildingAjax(){
			var f = document.getElementById("targetListForm");
			$("input[name='command']").val("history");

			$.ajax({
				type: 'post',
				dataType: 'json',
				url: "${f:url('/targetList/toGetHistory')}",
				cache: false,
				data: $('#targetListForm').serializeArray(),
				success: function (json) {
					var $content = $('#data_table_history tbody');
					var wk_val = "";
					var count = 0;
					var element = document.getElementById("historySize");
					<%-- 2017/10/24 変更フラグ取得方法見直し saito Del
					var changeFlg = $(':hidden[name="changeFlgTarget"]').val(); //2017/04/25 更新フラグを保持
					--%>

					for (var i =0; i<json.length; i++)
					{
						// 2017/04/12 活動登録追加 Start
						//wk_val = wk_val + "<tr>"
						//				+ "<input type='hidden' name='seq" + i + "' value=" + json[i].buildingId  + "/>"
						//				+ "<td><input type='text' class='responsible in_disp' readonly='readonly' value='" + json[i].comName +  "'></td>"
						//				+ "<td><input type='text' class='responsible in_disp' readonly='readonly' value='" + json[i].subject +  "'></td>"
						//				+ "<td><input type='text' class='responsible in_disp' readonly='readonly' value='" + json[i].responsible +  "'></td>"
						//				+ "<td><input type='text' class='responsible in_disp' readonly='readonly' value='" + json[i].fromTo +  "'></td>"
						//				+ "<td><textarea name='list[" + i + "].overView' class='overView te_disp' rows='2' readonly='readonly' style='width:100%;white-space:pre-wrap;'>" + json[i].overView +  "</textarea></td>"
						//				+ "<td class='text_margin'>" + json[i].updateId + "</td>"<%-- 2017/03/28 項目追加--%>
						//				+ "<td class='td_center text_margin'>" + json[i].updateDate + "</td>"<%-- 2017/03/28 項目追加--%>
						//				+ "</tr>";
						wk_val = wk_val + "<tr onMouseOver='funcColorOver(this)' onMouseOut='funcColorOut(this," + i + ")'>"
										+ "<input type='hidden' name='targetHistoryList[" + i + "].seq' value='" + json[i].seq  + "'/>"
										+ "<input type='hidden' name='targetHistoryList[" + i + "].buildingId' value='" + json[i].buildingId  + "'/>"
										+ "<input type='hidden' name='targetHistoryList[" + i + "].dataChangeFlg' value='false' class='dataChangeFlg'/>";

						//件名
						if(json[i].buildingId != ""){
							wk_val = wk_val + "<td><input type='text' name='targetHistoryList[" + i + "].subject' value='" + json[i].subject +  "' onchange='funcHistoryListChange(" + i + ")' class='subject'></td>";
						} else {
							wk_val = wk_val + "<td></td>";
						}
						//担当者
						if(json[i].buildingId != ""){
							wk_val = wk_val + "<td><input type='text' name='targetHistoryList[" + i + "].responsible' value='" + json[i].responsible +  "' onchange='funcHistoryListChange(" + i + ")' class='responsible'></td>";
						} else {
							wk_val = wk_val + "<td></td>";
						}
						//開始時期
						if(json[i].buildingId != ""){
							wk_val = wk_val + "<td><input type='text' name='targetHistoryList[" + i + "].from' value='" + json[i].from +  "' onchange='funcHistoryListChange(" + i + ")' class='datepicker datefrom td_calendar'></td>";
						} else {
							wk_val = wk_val + "<td></td>";
						}
						<%-- 2017/08/17 開始時期→活動日、終了時期は削除 Del
						//終了時期
						if(json[i].buildingId != ""){
							wk_val = wk_val + "<td><input type='text' name='targetHistoryList[" + i + "].to' value='" + json[i].to +  "' onchange='funcHistoryListChange(" + i + ")' class='datepicker dateto td_calendar'></td>";
						} else {
							wk_val = wk_val + "<td></td>";
						}
						--%>
						//メモ
						if(json[i].buildingId != ""){
							wk_val = wk_val + "<td><textarea name='targetHistoryList[" + i + "].overView' rows='3' onchange='funcHistoryListChange(" + i + ")' style='width:100%;' class='overView'>" + json[i].overView +  "</textarea></td>";
						} else {
							wk_val = wk_val + "<td><textarea name='targetHistoryList[" + i + "].overView' rows='3' style='width:100%;' class='overView  te_disp' readonly='readonly'>" + json[i].overView +  "</textarea></td>";
						}
						//登録先
						// 2017/09/15 yamamoto 位置変更
						if(json[i].buildingId != ""){
							wk_val = wk_val + "<td class='text_margin'><input type='text' name='targetHistoryList[" + i + "].comName' class='responsible in_disp' readonly='readonly' value='" + json[i].comName +  "'></td>";
						} else {
							wk_val = wk_val + "<td></td>";
						}
						wk_val = wk_val + "<td class='text_margin'>" + json[i].updateId + "</td>"<%-- 2017/03/28 項目追加--%>
						wk_val = wk_val + "<td class='td_center text_margin'>" + json[i].updateDate + "</td>"<%-- 2017/03/28 項目追加--%>
						wk_val = wk_val + "</tr>";
						// 2017/04/12 活動登録追加 End
						if(json[i].buildingId != ""){
							count++;
						}
					}
					element.innerText = "活動一覧（総件数：" + count + "件）";
					$content.html( wk_val );
					//2017/04/12 Add Start
					historyCount = count;
					if(count ==0) {
						$("#btnActivity").prop("disabled", true);
					} else {
						$("#btnActivity").prop("disabled", false);
					}
					$('#data_table_history .datepicker').datepicker(datepicker_option);
					//2017/04/12 Add End
					//2017/04/25 Add End
					//datepickerを設定したタイミングで更新フラグが立ってしまうのでfalseに戻す
					<%-- 2017/10/24 変更フラグ取得方法見直し saito Del
					$(':hidden[name="changeFlgTarget"]').val(changeFlg);
					--%>
					for (var i =0; i<json.length; i++)
					{
						$(':hidden[name="targetHistoryList[' + i + '].dataChangeFlg"]').val("false");
					}
					//2017/04/25 Add Start
				},
				error: function (XMLHttpRequest, textStatus, errorThrown) {
					//alert( "ERROR" + errorThrown.message );
					<%-- プルダウンの要素取得程度の処理なのでエラー処理はさせない想定 --%>
				}
			});
		}

		function funcBuildingUpdateAjax(){
			var f = document.getElementById("targetListForm");
			$("input[name='command']").val("building");
			f.tagCurrentPage.value = $(':hidden[name="tagCurrentPage"]').val();
			var tarName = $(':hidden[name="targetListName"]').val();

			$.ajax({
				type: 'post',
				dataType: 'json',
				url: "${f:url('/targetList/toUpdateBuildingList')}",
				cache: false,
				data: $('#targetListForm').serializeArray(),
				success: function (json) {
					var $content = $('#data_table2 tbody');
					var wk_val = "";
					var count = 0;
					var activitycnt = 0;
					var element = document.getElementById("buildingSize");
					if(json[0].buildingId == "" || "<%= (String) session.getAttribute("download01Flg") %>" == 'F') {
						$("#download").prop("disabled", true);
						$("#showMap").prop("disabled", true);   // 2017/04/17 Add
					} else if ("<%= (String) session.getAttribute("download01Flg") %>" == 'T'){
						$("#download").prop("disabled", false);
						$("#showMap").prop("disabled", false);  // 2017/04/17 Add
					}
					if(json[0].buildingId == "" || $('input[name=hisFlg]:checked').val() === "T") {
						$("#btnBuilding").prop("disabled", true);
					} else {
						$("#btnBuilding").prop("disabled", false);
					}
					for (var i =0; i<json.length; i++) {
						wk_val = wk_val + "<tr>"
										+ "<input type='hidden' name='targetBuildingList[" + i + "].seq' value='" + (i + 1)  + "'/>"
										+ "<input type='hidden' name='targetBuildingList[" + i + "].tabSeq' value='" + json[i].tabSeq  + "'/>"
						                + "<input type='hidden' name='targetBuildingList[" + i + "].buildingId' value='" + json[i].buildingId  + "'/>"
						                //+ "<input type='hidden' name='targetBuildingList[" + i + "].overView' value='" + json[i].overView  + "'/>"<%--2017/10/5  概要更新用 tshimizu Add --%>
						                + "<input type='hidden' name='targetBuildingList[" + i + "].dataChangeFlg' value='false' class='dataChangeFlg'/>";
						               // + "<td><input type='text' class='responsible in_disp' readonly='readonly' value='" + json[i].buildingName +  "'></td>";

						//2017/09/15 絞り込み条件 変更 tshimizu Mod(s)
						//2017/10/17 width調整 tshimizu Mod(s)
						// 建物名
						wk_val = wk_val + "<td><div style='width:150px;white-space:pre-wrap;'>" + json[i].buildingName +"</div></td>";

						// 住所
						wk_val = wk_val + "<td><div style='width:100px;white-space:pre-wrap;'>" + json[i].address +  "</div></td>";
						//2017/10/17 width調整 tshimizu Mod(e)
						//2017/09/15 絞り込み条件 変更 tshimizu Mod(e)

						// 活動列
						if(json[i].exsists == "T") {
							//2017/04/17 システム改善17A_No4 (NPC)saito Mod(s)
							//wk_val = wk_val + "<td class='text-center'><a href='javascript:onBuildingTableClick(" + json[i].buildingId + ");'>有</a></td>";
							//wk_val = wk_val + "<td class='text-center'><a href='javascript:onBuildingTableClick(" + json[i].buildingId + ",\"" + json[i].buildingName + "\");'>有</a></td>";
							wk_val = wk_val + "<td class='text-center'><input type='button' class='btn btn-success btn-xs' value='有' onClick='return onBuildingTableClick(" + json[i].buildingId + ",\"" + json[i].buildingName + "\")'></td>";
							//2017/04/17 システム改善17A_No4 (NPC)saito Mod(e)
							activitycnt++;
					    } else {
							//wk_val = wk_val + "<td></td>"; // 2017/04/12 Mod
							if(json[i].buildingId != ""){
								wk_val = wk_val + "<td class='text-center'><input type='button' class='btn btn-default btn-xs' value='－' onClick='return onBuildingTableClick(" + json[i].buildingId + ",\"" + json[i].buildingName + "\")'></td>";
							} else {
								wk_val = wk_val + "<td></td>";
							}
					    }

						// 脈
						if(json[i].buildingId != ""){
							<%-- 2017/08/31 17A_No97 (NPC)tshimizu Mod(s) --%>
							wk_val = wk_val + "<td><select name='targetBuildingList[" + i + "].hopeFlg' onchange='funcBuildingListChange(" + i + ")' class='form-control hope'>";
							<%-- 2017/08/31 17A_No97 (NPC)tshimizu Mod(e) --%>

							<%-- 2017/04/17 システム改善17A_No5 (NPC)saito Mod(s) --%>
							/*
							if(json[i].hopeFlg == 'T') {
								wk_val = wk_val + "<option value=''></option><option value='T' selected='selected'>脈有り</option><option value='F'>脈無し</option>";
							} else if(json[i].hopeFlg == 'F') {
								wk_val = wk_val + "<option value=''></option><option value='T'>脈有り</option><option value='F' selected='selected'>脈無し</option>";
							} else {
								wk_val = wk_val + "<option value='' selected='selected'></option><option value='T'>脈有り</option><option value='F'>脈無し</option>";
							}
							*/
							<%-- 2017/04/17 システム改善17A_No5 (NPC)saito Mod(e) --%>

							<%-- 2017/08/31 17A_No97 (NPC)tshimizu Mod(s) --%>
							if(json[i].hopeFlg == '0') {
								wk_val = wk_val + "<option value=''></option><option value='0' selected='selected'>0:脈無</option><option value='1'>1:脈有</option><option value='2'>2:条件付き（補助金）</option><option value='3'>3:条件付き（入札）</option>";
							} else if(json[i].hopeFlg == '1') {
								wk_val = wk_val + "<option value=''></option><option value='0'>0:脈無</option><option value='1' selected='selected'>1:脈有</option><option value='2'>2:条件付き（補助金）</option><option value='3'>3:条件付き（入札）</option>";
							} else if(json[i].hopeFlg == '2') {
								wk_val = wk_val + "<option value=''></option><option value='0'>0:脈無</option><option value='1'>1:脈有</option><option value='2' selected='selected'>2:条件付き（補助金）</option><option value='3'>3:条件付き（入札）</option>";
							} else if(json[i].hopeFlg == '3') {
								wk_val = wk_val + "<option value=''></option><option value='0'>0:脈無</option><option value='1'>1:脈有</option><option value='2'>2:条件付き（補助金）</option><option value='3' selected='selected'>3:条件付き（入札）</option>";
							} else {
								wk_val = wk_val + "<option value='' selected='selected'></option><option value='0'>0:脈無</option><option value='1'>1:脈有</option><option value='2'>2:条件付き（補助金）</option><option value='3'>3:条件付き（入札）</option>";
							}
							<%-- 2017/08/31 17A_No97 (NPC)tshimizu Mod(e) --%>

							wk_val = wk_val +  "</select></td>";
						} else {
							wk_val = wk_val + "<td></td>";
						}

						<%-- 2017/08/31 17A_No97 (NPC)tshimizu Add(s) --%>
						// 進捗
						if(json[i].buildingId != ""){
							wk_val = wk_val + "<td><select name='targetBuildingList[" + i + "].progressFlg' onchange='funcBuildingListChange(" + i + ")' class='form-control hope'>";

							<%-- 2017/04/17 システム改善17A_No5 (NPC)saito Mod(s) --%>
							/*
							if(json[i].hopeFlg == 'T') {
								wk_val = wk_val + "<option value=''></option><option value='T' selected='selected'>脈有り</option><option value='F'>脈無し</option>";
							} else if(json[i].hopeFlg == 'F') {
								wk_val = wk_val + "<option value=''></option><option value='T'>脈有り</option><option value='F' selected='selected'>脈無し</option>";
							} else {
								wk_val = wk_val + "<option value='' selected='selected'></option><option value='T'>脈有り</option><option value='F'>脈無し</option>";
							}
							*/
							<%-- 2017/04/17 システム改善17A_No5 (NPC)saito Mod(e) --%>
							if(json[i].progressFlg == '1') {
								wk_val = wk_val + "<option value=''></option><option value='1' selected='selected'>1:初回訪問</option><option value='2'>2:再訪問</option><option value='3'>3:引合</option><option value='4'>4:現地調査</option><option value='5'>5:見積提示</option><option value='6'>6:条件交渉中</option><option value='7'>7:内示／受注</option>";
							} else if(json[i].progressFlg == '2') {
								wk_val = wk_val + "<option value=''></option><option value='1'>1:初回訪問</option><option value='2' selected='selected'>2:再訪問</option><option value='3'>3:引合</option><option value='4'>4:現地調査</option><option value='5'>5:見積提示</option><option value='6'>6:条件交渉中</option><option value='7'>7:内示／受注</option>";
							} else if(json[i].progressFlg == '3') {
								wk_val = wk_val + "<option value=''></option><option value='1'>1:初回訪問</option><option value='2'>2:再訪問</option><option value='3' selected='selected'>3:引合</option><option value='4'>4:現地調査</option><option value='5'>5:見積提示</option><option value='6'>6:条件交渉中</option><option value='7'>7:内示／受注</option>";
							} else if(json[i].progressFlg == '4') {
								wk_val = wk_val + "<option value=''></option><option value='1'>1:初回訪問</option><option value='2'>2:再訪問</option><option value='3'>3:引合</option><option value='4' selected='selected'>4:現地調査</option><option value='5'>5:見積提示</option><option value='6'>6:条件交渉中</option><option value='7'>7:内示／受注</option>";
							} else if(json[i].progressFlg == '5') {
								wk_val = wk_val + "<option value=''></option><option value='1'>1:初回訪問</option><option value='2'>2:再訪問</option><option value='3'>3:引合</option><option value='4'>4:現地調査</option><option value='5' selected='selected'>5:見積提示</option><option value='6'>6:条件交渉中</option><option value='7'>7:内示／受注</option>";
							} else if(json[i].progressFlg == '6') {
								wk_val = wk_val + "<option value=''></option><option value='1'>1:初回訪問</option><option value='2'>2:再訪問</option><option value='3'>3:引合</option><option value='4'>4:現地調査</option><option value='5'>5:見積提示</option><option value='6' selected='selected'>6:条件交渉中</option><option value='7'>7:内示／受注</option>";
							} else if(json[i].progressFlg == '7') {
								wk_val = wk_val + "<option value=''></option><option value='1'>1:初回訪問</option><option value='2'>2:再訪問</option><option value='3'>3:引合</option><option value='4'>4:現地調査</option><option value='5'>5:見積提示</option><option value='6'>6:条件交渉中</option><option value='7' selected='selected'>7:内示／受注</option>";
							} else {
								wk_val = wk_val + "<option value='' selected='selected'></option><option value='1'>1:初回訪問</option><option value='2'>2:再訪問</option><option value='3'>3:引合</option><option value='4'>4:現地調査</option><option value='5'>5:見積提示</option><option value='6'>6:条件交渉中</option><option value='7'>7:内示／受注</option>";
							}
						<%-- 2017/08/31 17A_No97 (NPC)tshimizu Add(e) --%>
							wk_val = wk_val +  "</select></td>";
						} else {
							wk_val = wk_val + "<td></td>";
						}


						//2017/09/15 絞り込み条件 変更 (概要の枠調整)tshimizu Mod(s)
						// 概要
						if(json[i].buildingId != ""){
							wk_val = wk_val + "<td><textarea name='targetBuildingList[" + i + "].overView' onchange='funcBuildingListChange(" + i + ")'  class='overView' rows='3' cols='30' wrap='soft' maxlength='140' style='width:100%;white-space:pre-wrap;'>" + json[i].overView +  "</textarea></td>";
						} else {
							wk_val = wk_val + "<td><textarea name='targetBuildingList[" + i + "].overView' class='overView te_disp' rows='3' cols='30' wrap='soft' readonly='readonly' maxlength='140' style='width:100%;white-space:pre-wrap;'>" + json[i].overView +  "</textarea></td>";
						}
						//2017/09/15 絞り込み条件 変更 tshimizu Mod(e)

						//2017/10/12 成果物一覧画面製造 tshimizu Add(s)
						// 添付
						if(json[i].fileExsists == "T") {
							//2017/04/17 システム改善17A_No4 (NPC)saito Mod(s)
							//wk_val = wk_val + "<td class='text-center'><a href='javascript:onBuildingTableClick(" + json[i].buildingId + ");'>有</a></td>";
							//wk_val = wk_val + "<td class='text-center'><a href='javascript:onBuildingTableClick(" + json[i].buildingId + ",\"" + json[i].buildingName + "\");'>有</a></td>";
							wk_val = wk_val + "<td class='text-center'><input type='button' class='btn btn-success btn-xs' value='有' onClick='return funcFileMove(" + json[i].tabSeq + ", "+ json[i].buildingId + ", \""+ tarName + "\", \"" + json[i].buildingName +"\")'></td>";
							//2017/04/17 システム改善17A_No4 (NPC)saito Mod(e)
					    } else {
							//wk_val = wk_val + "<td></td>"; // 2017/04/12 Mod
							if(json[i].buildingId != ""){
								wk_val = wk_val + "<td class='text-center'><input type='button' class='btn btn-default btn-xs' value='－' onClick='return funcFileMove(" + json[i].tabSeq + ", "+ json[i].buildingId + ", \""+ tarName + "\", \"" + json[i].buildingName +"\")'></td>";
							} else {
								wk_val = wk_val + "<td></td>"
							}
					    }
					    //2017/10/12 成果物一覧画面製造 tshimizu Add(e)

						wk_val = wk_val + "</tr>";
						if(json[i].buildingId != ""){
							count++;
						}
					}
					element.innerText = "ターゲットリスト ： " + tarName + "（総件数：" + count + "件）";
					<%-- 2017/10/24 変更フラグ取得方法見直し saito Del
					$(':hidden[name="changeFlgTarget"]').val("false");
					--%>
					$(':hidden[name="targetListName"]').val(tarName);
					$content.html( wk_val );
					//テーブルの建物一覧に紐付く活動が合計で1件もない場合には、活動一覧ダウンロードボタンを無効化する。
					if(activitycnt == 0 || "<%= (String) session.getAttribute("download01Flg") %>" == 'F') {
						$("#downloadActivity").prop("disabled", true);
					} else if ("<%= (String) session.getAttribute("download01Flg") %>" == 'T'){
						$("#downloadActivity").prop("disabled", false);
					}
					<%--2017/10/27 ターゲットリスト更新日時用 tshimizu Add(s) --%>
					var select = $(':hidden[name="selectList"]').val();
					document.getElementById("targetList[" + select + "]").innerText = json[0].updateDate;
					<%--2017/10/27 ターゲットリスト更新日時用 tshimizu Add(e) --%>

				},
				error: function (XMLHttpRequest, textStatus, errorThrown) {
					// エラーメッセージ表示
						ErrorDialog.show($(':hidden[name="errorMessage"]').val());
						return;
				}
			});
		}

		// ページ番号クリック
		function func_paging( page ){
			var f = document.getElementById("targetListForm");
			f.tagCurrentPage.value = page;
			if($(':hidden[name="changeFlg"]').val() == "true") {
				ConfirmDialog.show('変更は保存されません。', f,"${f:url('/targetList/search')}");
			} else {
				f.action = "${f:url('/targetList/search')}";
				f.submit();
			}
		}

		<%--2017/10/12 成果物一覧画面製造 tshimizu Add(s) --%>
		//成果物一覧画面遷移
		function funcFileMove(tabSeq,buildingId){

			// 2017/10/24 未保存の変更データがある時、確認ダイアログ表示 Add(s)
			// 活動一覧に未保存があるか？
			if(getChangeFlg(0)){
				if(confirm("建物一覧または活動一覧の変更が保存されていません。\n本当に移動しますか？")){
					//子画面を閉じた時に確認ダイアログが出ないようにする
					moveOk = "T";
				} else {
					return false;
				}
			}
			// 2017/10/24 未保存の変更データがある時、確認ダイアログ表示 Add(e)

			var url = "";
			url = "/ecrm/targetBuildingFile/index?tabSeq=" + tabSeq + "&buildingId=" + buildingId;
			createWin = window.open(url,"buildingFile","width=900px,height=600px,menubar=no,toolbar=no,resizable=yes");<%--2017/10/23 画面サイズ調整 tshimizu Mod--%>
			$.blockUI({
				message: null,
				baseZ: 9000
			});
		}

		function funcUI(){
			$.blockUI({
				message:null,
				baseZ:9000
			});
		}

		<%--2017/10/12 成果物一覧画面製造 tshimizu Add(e) --%>

		<%--2017/10/27 ターゲットリスト更新日時用 tshimizu Add(s) --%>
		function funcUpdateDate(updateDate){
			if(updateDate != ""){
				var select = $(':hidden[name="selectList"]').val();
				document.getElementById("targetList[" + select + "]").innerText = updateDate;
			}
		}
		<%--2017/10/27 ターゲットリスト更新日時用 tshimizu Add(s) --%>

		//----------------------------------------------------
		// グーグルマップ関係 2017/04/17 Add Start
		//----------------------------------------------------

		// 地図を表示
		function initializeMap() {
			var op={
				zoom:15,
				mapTypeId:google.maps.MapTypeId.ROADMAP,
				scaleControl:true
			};
			map = new google.maps.Map(document.getElementById("map_canvas"),op);

			// マーカークリア
			removerMakers();
			// マーカー設定
			putMaker();
			$.unblockUI();// 2017/04/27 please wait解除
		}

		// 取得した情報をマップ上に複数のマーカーを追加
		function putMaker(){

			var idRows = data_table2.rows.length - 1;
			//var idRows = Number(${mapListSize});	// マップリストの件数
			var content = "";		// 建物名
			var latitude = 0;		// 緯度
			var longitude = 0;		// 経度
			var pageCount = 0;		// 現在のページ数
			var selSeq = "";		// 選択している建物のSEQ
			var selId = $(':hidden[name="targetBuildingList[0].buildingId"]').val();
			//var selId = $(':hidden[name="buildingId"]').val();

			// マップリストの件数分マーカーを立てる
			for(var i = 1; i <= idRows; i++){
				buildingId	= $(':hidden[name="targetBuildingList[' + (i - 1) + '].buildingId"]').val();
				content		= $(':hidden[name="targetBuildingList[' + (i - 1) + '].buildingName"]').val();
				latitude	= $(':hidden[name="targetBuildingList[' + (i - 1) + '].latitude"]').val();
				longitude	= $(':hidden[name="targetBuildingList[' + (i - 1) + '].longitude"]').val();
				pageCount	= $(':hidden[name="targetBuildingList[' + (i - 1) + '].pageCount"]').val();

				if(buildingId == ""){
					break;
				}

				// １件目若しくは選択している建物のシーケンスを取得
				if(selSeq == "" && selId == buildingId){
					selSeq = i;

					// 緯度経度設定
					var obj = {
						position: new google.maps.LatLng(latitude, longitude), //マーカーを表示させる座標
						map     : map, //マーカーを表示させる地図
						icon    : "../img/blue-dot.png",
						zIndex  : 1031
					};
				}else{
					// 緯度経度設定
					var obj = {
						position: new google.maps.LatLng(latitude, longitude), //マーカーを表示させる座標
						map: map, //マーカーを表示させる地図
						icon: "../img/red-dot.png"
					};

				}

				// 緯度経度がnullの場合、0.0を設定
				if(latitude == ""){
					latitude = 0.0;
				}
				if(longitude == ""){
					longitude = 0.0;
				}
				var thisMaker = new google.maps.Marker(obj);
				marker.push(thisMaker);

				// 情報ウィンドウのオプション
				var infoWindowOption = {
					content: content
				};

				var infoWin = new google.maps.InfoWindow(infoWindowOption);
				infoWindows.push(infoWin);

				defInfoWindows(thisMaker, infoWin, selId, buildingId);

				// クリックイベント（マーカー情報、シーケンス、建物ID、ページ数）
				onMarkerClick(thisMaker, i , buildingId, pageCount,infoWin);

				// 選択クリア
				$('#targetlist_tr_' +  i).css('background-color', '#FFFFFF');
			}

			if(idRows != "0"){

//				if(selSeq == ""){
					selSeq = 0;
//				}

				//建物選択
				initBuilding(selSeq);
			}

			// 新しい選択行設定
			$(':hidden[name="select"]').val(1);
			// 選択行の色付け
			$('#targetlist_tr_0').css('background-color', '#E0FFFF');
		}

		// 建物選択
		function initBuilding(idx) {

			// 中心点変更
			map_latLong(idx);

			// マーカーの吹き出し制御
			map_initClick(idx);
		}

		// マーカーの吹き出し制御
		function map_initClick(idx) {

			// 全ての建物のウィンドウを閉じる。
			for (var i = 0; i < marker.length; i++){
				google.maps.event.trigger(marker[i], "mouseout");
			}
			// 選択した建物のウィンドウだけ開く。
			google.maps.event.trigger(marker[idx], "mouseover");
		}

		// 吹き出し表示
		function defInfoWindows(_marker, _infoWindows, selSeq, seq) {
			if(seq != selSeq){
				google.maps.event.addListener(_marker, 'mouseover' , function() {
					// 情報ウィンドウを配置する
					_infoWindows.open(map, _marker);
				});
				// マウスが離れたとき、吹き出しを消す。
				google.maps.event.addListener(_marker, 'mouseout' , function() {
					_infoWindows.close();
				});
			}else{
				google.maps.event.addListener(_marker, 'mouseover' , function() {
					// 情報ウィンドウを配置する
					_infoWindows.open(map, _marker);
				});
				google.maps.event.addListener(_marker, 'mouseout' , function() {
					_infoWindows.open(map, _marker);
				});
			}
		}

		// クリックイベント（マーカー情報、シーケンス、ページ数）
		function onMarkerClick(_marker, seq, page){
			google.maps.event.addListener(_marker, 'click'
				,function(){
					markerBuilding(seq, page);
				}
			);
		}

		// マーカーを削除
		function removerMakers() {
			for (var i=0; i<marker.length; i++) {
				marker[i].setMap(null);
			}
			marker = new Array();
			for (var i=0; i<infoWindows.length; i++) {
				infoWindows[i].setMap(null);
			}
			infoWindows = new Array();
		}

		// マーカー押下
		function markerBuilding(seq, page) {

//			var f = document.getElementById("targetListForm");

			// 選択した建物が現在ページの一覧にない場合
//			if(f.addCurrentPage.value != page){
//				f.select.value = seq;
//				func_paging(page);
//				return;
//			}

			// 建物一覧選択時と同様の処理を実行
			funcBuildingListClick(document.getElementById("targetlist_tr_" + seq), seq);

		}

		// GoogleMap表示領域変更
		// 大きく
/*
		function funcMapUp(){
			$("#map-up-div").hide();
			$("#map-down-div").show();
			$("#mapArea").removeClass("col-xs-7");
			$("#mapArea").addClass("col-xs-12");
			google.maps.event.trigger(map,'resize');
		}
		// 小さく
		function funcMapDown(){
			$("#map-up-div").show();
			$("#map-down-div").hide();
			$("#mapArea").removeClass("col-xs-12");
			$("#mapArea").addClass("col-xs-7");
			google.maps.event.trigger(map,'resize');
		};
*/
		// SEQから建物一覧のIndex取得
		function getIdx(seq){
			// 1ページ当たりの表示件数
			var pageMax = "<bean:message key='COUNT_PAGE' />";

			// SEQから建物一覧のIndex取得
			var idx = (seq-1)%pageMax;

			return idx;
		}

		// 中心点変更
		function map_latLong(idx) {

			var latitude = 0;		// 緯度
			var longitude = 0;		// 経度

			latitude	= $(':hidden[name="targetBuildingList[' + idx + '].latitude"]').val();
			longitude	= $(':hidden[name="targetBuildingList[' + idx + '].longitude"]').val();

			//中心点設定
			map.setCenter(new google.maps.LatLng(latitude, longitude));
		}

		// 吹き出し表示
		function defInfoWindowOnclick(idx, number) {

			// 前回選択したマーカー
			if(number == 1){
				google.maps.event.addListener(marker[idx], 'mouseover' , function() {
					// 情報ウィンドウを配置する
					infoWindows[idx].open(map, marker[idx]);
				});
				// マウスが離れたとき、吹き出しを消す。
				google.maps.event.addListener(marker[idx], 'mouseout' , function() {
					infoWindows[idx].close();
				});

				//画像変更
				marker[idx].setIcon("../img/red-dot.png");
				marker[idx].setZIndex(1);
			// 今回選択したマーカー
			}else{
				google.maps.event.addListener(marker[idx], 'mouseover' , function() {
					// 情報ウィンドウを配置する
					infoWindows[idx].open(map, marker[idx]);
				});
				google.maps.event.addListener(marker[idx], 'mouseout' , function() {
					// 情報ウィンドウを配置する
					infoWindows[idx].open(map, marker[idx]);
				});

				//ウィンドウを表示させる
				google.maps.event.trigger(marker[idx], "mouseover");

				//画像変更
				marker[idx].setIcon("../img/blue-dot.png");
				marker[idx].setZIndex(500);
			}
		}

		// ターゲットリスト選択（※ターゲットリストの選択処理はないためコメントアウト、地図のマーカー選択処理のみ残している）
		function funcBuildingListClick(obj, selSeq){

			// 元々選択されていたSeq
			var oldSelSeq = $(':hidden[name="select"]').val();
			if(oldSelSeq == ''){
				oldSelSeq = 1;
			}

//var aaa = $(':hidden[name="mapFlg"]').val();
//alert("oldSelSeq--"+oldSelSeq);
//alert("selSeq--"+selSeq);
//alert("mapFlg-->"+aaa);

			// 地図表示の場合
			if($(':hidden[name="mapFlg"]').val() == '1'){

				var seq1 = oldSelSeq - 1;
				// 選択クリア
				$('#targetlist_tr_' +  seq1).css('background-color', '#FFFFFF');
					// マーカーの吹き出しを閉じる＆色を変更
					infoWindows[oldSelSeq-1].close();
					defInfoWindowOnclick(oldSelSeq-1, 1);

				// 新しい選択行設定
				$(':hidden[name="select"]').val(selSeq);

				var seq2 = selSeq - 1;
				// 選択行の色付け
				$('#targetlist_tr_' + seq2).css('background-color', '#E0FFFF');

				// マーカーの吹き出し＆色設定
				defInfoWindowOnclick(selSeq-1, 2);

				// 中心点変更
				map_latLong(selSeq-1);
			}
			// 建物詳細変更
//			funcBuildingName(selSeq);
		}

		//----------------------------------------------------
		// 地図の表示非表示 2017/04/17 Add
		//----------------------------------------------------
		$(function() {
			//パネルのアイコン
			//$("#icon-up").hide();
			//開く
			$("#icon-down").click(function(){
				$("#icon-up").show();
				$("#icon-down").hide();
				$("html,body").animate({scrollTop:$('#accordion').offset().top-100}, 200);
				$("#table-area6").css('display', 'block');
			});

			//閉じる
			$("#icon-up").click(function(){
				$("#icon-up").hide();
				$("#icon-down").show();
				$("#table-area6").css('display', 'none');
			});
		});

		// ターゲットリストマウスオーバー
		function funcColorOverTlist(row,index){

			// 選択行は無視(ターゲットリストの場合のみ)
			if(row.id.indexOf('targetlist_tr_') != -1){
				if(index == getIdx($(':hidden[name="select"]').val())){
					return;
				}
			}

			row.style.backgroundColor = "#FFA07A";
		}

		// ターゲットリストマウスアウト
		function funcColorOutTlist(row, index){

			// 選択行は無視(ターゲットリストの場合のみ)
			if(row.id.indexOf('targetlist_tr_') != -1){
				if(index == getIdx($(':hidden[name="select"]').val())){
					return;
				}
			}

			if(index % 2 != 0){
				//奇数行
				row.style.backgroundColor = "#F9F9F9";
			}else{
				//偶数行
				row.style.backgroundColor = "#FFFFFF";
			}

		}
		<%-- 2017/04/17 Add End (NPC)masaki --%>


		// 2017/04/12 活動登録追加 Start
		var historyCount = 0;

		// 更新フラグ
		function funcHistoryListChange(idx){
			<%-- 2017/10/24 変更フラグ取得方法見直し saito Del
			$(':hidden[name="changeFlgTarget"]').val("true");
			--%>
			$(':hidden[name="targetHistoryList[' + idx+ '].dataChangeFlg"]').val("true");
		}

		//更新確認
		function historyUpdateCheck(){
			// 更新時入力チェック
			<%-- 2017/10/24 変更フラグ取得方法見直し saito Mod(s)--%>
			<%-- if($(':hidden[name="changeFlgTarget"]').val() == "false"){ --%>
			if(!getChangeFlg(0)){
			<%-- 2017/10/24 変更フラグ取得方法見直し saito Mod(e)--%>
				ErrorDialog.show("変更されておりません。");
				return;
			}

			for(i = 0; i < historyCount; i++) {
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
				//担当者チェック
				var val = document.getElementsByClassName("responsible")[i];
				if (jsTrim( val.value ).length > 150) {
					ErrorDialog.show("担当者は入力最大値を超えています");
					val.focus();
					return;
				}
				//契約期間チェック
				var datefrom = document.getElementsByClassName("datefrom")[i].value;
				<%-- 2017/08/17 開始時期→活動日、終了時期は削除 Del
				var dateto = document.getElementsByClassName("dateto")[i].value;
				if (datefrom > dateto) {
					ErrorDialog.show("入力された時期が不正です");
					val.focus();
					return;
				}
				--%>
				//概要チェック
				var val = document.getElementsByClassName("overView")[i];
				if (jsTrim( val.value ).length > 3000) {
					ErrorDialog.show("メモは入力最大値を超えています");
					val.focus();
					return;
				}
			}

			var f = document.getElementById("targetListForm");
			BootstrapDialog.show({
								size: BootstrapDialog.SIZE_SMALL,
								closable: false,
								title: '確認',
								message:'更新します。<br>よろしいですか？',
								buttons: [{
											label: 'OK',
											id: 'okButton',
											action: function (dialog) {
											dialog.close();
											funcHistoryUpdateAjax();
											}
								}, {
									label: 'キャンセル',
									action: function (dialog) {
									dialog.close();
									}
								}]
			});
		}

		//活動履歴更新
		function funcHistoryUpdateAjax(){
			var f = document.getElementById("targetListForm");
			$("input[name='command']").val("history");
			$.ajax({
				type: 'post',
				dataType: 'json',
				url: "${f:url('/targetList/toUpdateHistoryList')}",
				cache: false,
				data: $('#targetListForm').serializeArray(),
				success: function (json) {
					var $content = $('#data_table_history tbody');
					var wk_val = "";
					var count = 0;
					var element = document.getElementById("historySize");
					<%-- 2017/10/24 変更フラグ取得方法見直し saito Del
					var changeFlg = $(':hidden[name="changeFlgTarget"]').val(); //2017/04/25 更新フラグを保持
					--%>

					for (var i =0; i<json.length; i++)
					{
						wk_val = wk_val + "<tr onMouseOver='funcColorOver(this)' onMouseOut='funcColorOut(this," + i + ")'>"
									+ "<input type='hidden' name='targetHistoryList[" + i + "].seq' value='" + json[i].seq  + "'/>"
									+ "<input type='hidden' name='targetHistoryList[" + i + "].buildingId' value='" + json[i].buildingId  + "'/>"
									+ "<input type='hidden' name='targetHistoryList[" + i + "].dataChangeFlg' value='false' class='dataChangeFlg'/>";
						//件名
						if(json[i].buildingId != ""){
							wk_val = wk_val + "<td><input type='text' name='targetHistoryList[" + i + "].subject' value='" + json[i].subject +  "' onchange='funcHistoryListChange(" + i + ")' class='subject'></td>";
						} else {
							wk_val = wk_val + "<td></td>";
						}
						//担当者
						if(json[i].buildingId != ""){
							wk_val = wk_val + "<td><input type='text' name='targetHistoryList[" + i + "].responsible' value='" + json[i].responsible +  "' onchange='funcHistoryListChange(" + i + ")' class='responsible'></td>";
						} else {
							wk_val = wk_val + "<td></td>";
						}
						//開始時期
						if(json[i].buildingId != ""){
							wk_val = wk_val + "<td><input type='text' name='targetHistoryList[" + i + "].from' value='" + json[i].from +  "' onchange='funcHistoryListChange(" + i + ")' class='datepicker datefrom td_calendar'></td>";
						} else {
							wk_val = wk_val + "<td></td>";
						}
						<%-- 2017/08/17 開始時期→活動日、終了時期は削除 Del
						//終了時期
						if(json[i].buildingId != ""){
							wk_val = wk_val + "<td><input type='text' name='targetHistoryList[" + i + "].to' value='" + json[i].to +  "' onchange='funcHistoryListChange(" + i + ")' class='datepicker dateto td_calendar'></td>";
						} else {
							wk_val = wk_val + "<td></td>";
						}
						--%>
						//メモ
						if(json[i].buildingId != ""){
							wk_val = wk_val + "<td><textarea name='targetHistoryList[" + i + "].overView' rows='3' onchange='funcHistoryListChange(" + i + ")' style='width:100%;' class='overView'>" + json[i].overView +  "</textarea></td>";
						} else {
							wk_val = wk_val + "<td><textarea name='targetHistoryList[" + i + "].overView' rows='3' style='width:100%;' class='overView  te_disp' readonly='readonly'>" + json[i].overView +  "</textarea></td>";
						}
						// 2017/09/15 yamamoto 位置変更
						//登録先
						if(json[i].buildingId != ""){
							wk_val = wk_val + "<td class='text_margin'><input type='text' name='targetHistoryList[" + i + "].comName' class='responsible in_disp' readonly='readonly' value='" + json[i].comName +  "'></td>";
						} else {
							wk_val = wk_val + "<td></td>";
						}

						wk_val = wk_val + "<td class='text_margin'>" + json[i].updateId + "</td>"
						wk_val = wk_val + "<td class='td_center text_margin'>" + json[i].updateDate + "</td>"
						wk_val = wk_val + "</tr>";
						if(json[i].buildingId != ""){
							count++;
						}
					}
					element.innerText = "活動一覧（総件数：" + count + "件）";
					$content.html( wk_val );
					historyCount = count;
					if(count ==0) {
						$("#btnActivity").prop("disabled", true);
					} else {
						$("#btnActivity").prop("disabled", false);
					}
					$('#data_table_history .datepicker').datepicker(datepicker_option);
					//datepickerを設定したタイミングで更新フラグが立ってしまうのでfalseに戻す
					<%-- 2017/10/24 変更フラグ取得方法見直し saito Del
					$(':hidden[name="changeFlgTarget"]').val(changeFlg);
					--%>
					for (var i =0; i<json.length; i++)
					{
						$(':hidden[name="targetHistoryList[' + i + '].dataChangeFlg"]').val("false");
					}
					//2017/04/25 Add Start
					//2017/10/27 ターゲットリスト更新日時用 tshimizu Add(s)
					var select = $(':hidden[name="selectList"]').val();
					document.getElementById("targetList[" + select + "]").innerText = json[0].updateDate;
					//2017/10/27 ターゲットリスト更新日時用 tshimizu Add(e)

				},
				error: function (XMLHttpRequest, textStatus, errorThrown) {
					// エラーメッセージ表示
					ErrorDialog.show($(':hidden[name="errorMessage"]').val());
					return;
				}
			});
		}

		//前後スペース削除(全角半角対応)
		function jsTrim(val) {
			var ret = val;
			ret = ret.replace( /^[\s]*/, "" );
			ret = ret.replace( /[\s]*$/, "" );
			return ret;
		}
		// 2017/04/12 活動登録追加 End

<%-- 2017/10/19 17A_No85 Add Start --%>
		// ターゲットリスト関係者選択画面表示
		function func_toRelatedUserSelect(v_tarSeq){

			// 2017/10/24 未保存の変更データがある時、確認ダイアログ表示 Add(s)
			if(getChangeFlg(0)){
				if(confirm("建物一覧または活動一覧の変更が保存されていません。\n本当に移動しますか？")){
					//子画面を閉じた時に確認ダイアログが出ないようにする
					moveOk = "T";
				} else {
					return false;
				}
			}
			// 2017/10/24 未保存の変更データがある時、確認ダイアログ表示 Add(e)

			var url = "";
//2017/10/20 Chg<S>
//			url = "/ecrm" + "/targetRelatedUser/index?tarSeq=" + v_tarSeq + "&hisFlg=" + $('input[name=hisFlg]:checked').val();
			var screenId = "TargetList";
			url = "/ecrm" + "/targetRelatedUser/index?tarSeq=" + v_tarSeq + "&hisFlg=" + $('input[name=hisFlg]:checked').val() + "&screenId=" + screenId;
//2017/10/20 Chg<E>
			createWin = window.open(url,"targetRelatedUser","width=1200,height=500,menubar=no,toolbar=no,resizable=yes");
				$.blockUI({
				message: null,
				baseZ: 9000
			});
		}
<%-- 2017/10/19 17A_No85 Add End --%>
	</script>
	<style>
	.td_right_page{
		text-align: right;
		padding-right: 60px;
		vertical-align: middle;
	}
	</style>
</head>
<body ><%-- 2017/04/17 システム改善17A_No5 (NPC)saito Add --%><%--2017/09/22 onload="funcOnload();"不要なため削除 tshimizu --%>
	<div id="wrapper">
		<c:import url="/WEB-INF/view/common/header.jsp" />

		<!-- 【タイトル】 -->
		<div id="page-wrapper">
			<div class="row">
				<div class="col-xs-12">
					<h1 class="page-header">ターゲットリスト</h1>
				</div>
				<!-- /.col-xs-12 -->
			</div>
			<!-- /.row -->
			<!-- 【タイトル】 -->

			<!-- 【建物一覧】 -->
			<s:form target="_self" styleClass="form-horizontal col-xs-12 col-xs-offset-0" method="post" action="/targetList/" styleId="targetListForm">
				<div id="table-area" class="row">
					<div class="col-xs-12">
						<div class="panel panel-primary">
							<div class="panel-heading">
								ターゲットリスト一覧
							</div>
							<div class="panel-body">
								<div class="row">
									<div class="col-xs-5 label-nowrap">
                                    	<label class="radio-inline label-nowrap">
                                    	<html:radio property="hisFlg" value="F" />現行リスト</label>
                                        <label class="radio-inline label-nowrap">
                                        <html:radio property="hisFlg" value="T" />履歴リスト</label>
                                    </div>
									<!-- /.col-xs-1 -->
								</div>
								<!-- row -->
								<div class="table-responsive">
									<%-- 2017/09/22 レイアウト調整（class="table"削除）tshimizu--%>
									<table id="data_table" class="table-striped custom3 cell-border compact" cellspacing="0">
										<thead id="data_table_head">
											<tr>
												<th class="text-center label-nowrap th_checkbox" style="min-width:45px!important;max-width:45px!important;">&nbsp;&nbsp;選択</th>
												<th class="text-center" style="min-width:150px!important;">リスト名</th>
												<th class="text-center" style="min-width:100px!important;">作成者</th>
												<th class="text-center" style="min-width:100px!important;">関係者</th><%-- 2017/10/19 17A_No85 Add --%>
												<%-- 2017/08/18 「対応開始日／対応終了日」を「作成日／更新日」に変更 Mod(s) --%>
												<%--
												<th class="text-center" style="min-width:90px!important;">対応開始日</th><!-- 2016/12/19 文言変更 -->
												<th class="text-center" style="min-width:90px!important;">対応終了日</th><!-- 2016/12/19 文言変更 -->
												--%>
												<th class="text-center" style="min-width:90px!important;">作成日／更新日</th><!-- 2016/12/19 文言変更 -->
												<%-- 2017/08/18 「対応開始日／対応終了日」を「作成日／更新日」に変更 Mod(e) --%>
												<th class="text-center" style="min-width:300px!important;">詳細</th><!-- 2017/01/05 min-width追加 -->
											</tr>
										</thead>
										<tbody id="data_table_body">
											<c:forEach var="targetList" items="${targetList}" varStatus="status" >
												<tr onMouseOver="funcColorOver(this)" onMouseOut="funcColorOut(this,${status.count})">
													<td class="td_center"><html:checkbox name="targetList" property="chkFlg" indexed="true" onchange="funcOnChange()" /></td>
													<td><a href="#" onclick="return onTableClick('${f:h(targetList.tarSeq)}','${f:h(targetList.tarTitle)}','${status.index }');">${f:h(targetList.tarTitle)}</a></td><%--2017/10/23 添付項目有無用(status.index) tshimizu Add --%><%-- 2017/10/24 未保存の変更データがある時、確認ダイアログ表示 Mod --%>

													<%-- 2017/04/12 システム改善17A_No2 (NPC)saito Mod(s) --%>
													<%--<td>${f:h(targetList.tarUserName)}</td> --%>
													<td><a href="#" onclick="return func_toUserSelect('${f:h(targetList.tarSeq)}');">${f:h(targetList.tarUserName)}</a></td><%-- 2017/10/24 未保存の変更データがある時、確認ダイアログ表示 Mod --%>
													<%-- 2017/04/12 システム改善17A_No2 (NPC)saito Mod(e) --%>
<%-- 2017/10/19 17A_No85 Add Start --%>
													<td class="text-center">
														<c:if test="${targetList.tarRelatedUserFlg == 'T'}">
															<input type="button" class="btn btn-success btn-xs" value="有" onClick="return func_toRelatedUserSelect('${f:h(targetList.tarSeq)}');"><%-- 2017/10/24 未保存の変更データがある時、確認ダイアログ表示 Mod --%>
														</c:if>
														<c:if test="${targetList.tarRelatedUserFlg != 'T'}">
															<input type="button" class="btn btn-default btn-xs" value="－" onClick="return func_toRelatedUserSelect('${f:h(targetList.tarSeq)}');"><%-- 2017/10/24 未保存の変更データがある時、確認ダイアログ表示 Mod --%>
														</c:if>
													</td>
<%-- 2017/10/19 17A_No85 Add End --%>
													<%-- 2017/08/18 「対応開始日／対応終了日」を「作成日／更新日」に変更 Mod(s) --%>
													<%--
													<td class="text-center">${f:h(targetList.tarPeriodFrom)}</td>
													<td class="text-center">${f:h(targetList.tarPeriodTo)}</td>
													--%>
													<td class="text-center">${f:h(targetList.tarPeriodFrom)}<br>
													<div id="targetList[${status.index }]">${f:h(targetList.tarPeriodTo)}</div><%--2017/10/27 ターゲットリスト更新日時用 tshimizu Mod --%>

													<%-- 2017/08/18 「対応開始日／対応終了日」を「作成日／更新日」に変更 Mod(e) --%>
													<td class="text-center"><html:textarea name="targetList" property="tarActivity" styleClass="overView te_disp" indexed="true" readonly="true" rows="2" style="width:100%;"></html:textarea></td>
													<html:hidden name="targetList" property="tarSeq" indexed="true" />			    <!-- ターゲットリストSeq -->
													<html:hidden name="targetList" property="tarUserName" indexed="true" />			<!-- 作成者 -->
													<html:hidden name="targetList" property="tarTitle" indexed="true" />			<!-- ターゲットリスト名--><%--2017/10/12 成果物一覧画面製造 tshimizu Add --%>
													<html:hidden name="targetList" property="tarRelatedUserFlg" indexed="true" />			<!-- ユーザフラグ--><%--2017/10/23 添付項目有無用 tshimizu Add --%>
													<html:hidden name="targetList" property="tarPeriodTo" indexed="true" />			<!-- 更新日--><%--2017/10/27 ターゲットリスト更新日時用 tshimizu Add --%>
												</tr>
											</c:forEach>
										</tbody>
									</table>
								</div>
								<div class="row">
									<div class="col-xs-12 td_right_page">
										<p class="form-control-static">${tagPageLink}</p>
									</div>
								</div>
								<!-- /.table-responsive -->
								<div class="row">
									<div class="col-xs-2 for_br  col-xs-offset-2">
										<c:if test="${hisFlg != 'T' && target04Flg != 'F'}">
											<input type="button" id="btnNEW" class="btn btn-success btn-block" value="新規" />
										</c:if>
										<c:if test="${hisFlg == 'T' || target04Flg == 'F'}">
											<input type="button" id="btnNEW" class="btn btn-success btn-block" value="新規" disabled="disabled" onclick=""/>
										</c:if>
									</div>
									<%-- 2017/04/12 システム改善17A_No2 (NPC)saito Mod(s) --%>
									<div class="col-xs-3 for_br">
										<c:if test="${hisFlg != 'T' }">
											<input type="button" id="btnAdd" class="btn btn-success btn-block"  value="編集／建物追加" onclick="funcAddBuilding(${targetList.size()})"/>
										</c:if>
										<c:if test="${hisFlg == 'T' }">
											<input type="button" id="btnAdd" class="btn btn-success btn-block"  value="編集／建物追加" disabled="disabled" onclick=""/>
										</c:if>
									</div>
									<%-- 2017/04/12 システム改善17A_No2 (NPC)saito Mod(e) --%>
									<div class="col-xs-2 for_br">
										<c:if test="${hisFlg != 'T' && target04Flg != 'F'}">
											<input type="button" id="btnDEL" class="btn btn-success btn-block" value="リスト削除" onclick="funcDel(${targetList.size()})"/>
										</c:if>
										<c:if test="${hisFlg == 'T' || target04Flg == 'F'}">
											<input type="button" id="btnDEL" class="btn btn-success btn-block" value="リスト削除" disabled="disabled" onclick=""/>
										</c:if>
									</div>
									<div class="col-xs-2 for_br">
										<c:if test="${hisFlg != 'T' }">
											<input type="button" id="btnCLOSE" class="btn btn-success btn-block" value="クローズ" onclick="funcClose(${targetList.size()})"/>
										</c:if>
										<c:if test="${hisFlg == 'T' }">
											<input type="button" id="btnCLOSE" class="btn btn-success btn-block" value="クローズ" disabled="disabled" onclick=""/>
										</c:if>
									</div>
								</div>
								<!-- /.col-xs-2 -->

							</div>
							<!-- /.panel-body -->
						</div>
						<!-- /.panel -->
					</div>
					<!-- /.col-xs-6 -->
				</div>
				<!-- /.row -->
				<!-- 【建物一覧】 -->

				<!-- 【建物一覧】 -->
				<div id="table-area3" class="row">
					<div class="col-xs-12">
						<div class="panel panel-primary">
							<div class="panel-heading" id="buildingSize">
								建物一覧
							</div>
							<div class="panel-body">
								<div class="row">
									<div class="col-xs-7 btn-br">
									    <c:if test="${download01Flg == 'T' }">
										     <input type="button" id="download" class="btn btn-success btn-xs" style="margin-right:10px" value=" 建物一覧 ダウンロード " />
									    </c:if>
									    <c:if test="${download01Flg == 'F' }">
                                             <input type="button" id="download" class="btn btn-success btn-xs" style="margin-right:10px" value=" 建物一覧 ダウンロード " disabled="disabled" onclick=""/>
                                        </c:if>
                                        <c:if test="${download01Flg == 'T' }">
											<input type="button" id="downloadActivity" class="btn btn-success btn-xs" style="margin-right:10px" value=" 活動一覧 ダウンロード " />
									    </c:if>
									    <c:if test="${download01Flg == 'F' }">
                                        	<input type="button" id="downloadActivity" class="btn btn-success btn-xs" style="margin-right:10px" value=" 活動一覧 ダウンロード " disabled="disabled" onclick=""/>
                                        </c:if>
                                        <c:if test="${download01Flg == 'T' }">
										     <input type="button" id="showMap" class="btn btn-success btn-xs" style="width:100px" value=" 地図表示 " />
									    </c:if>
									    <c:if test="${download01Flg == 'F' }">
                                        	<input type="button" id="showMap" class="btn btn-success btn-xs" style="width:100px" value=" 地図表示 " disabled="disabled" onclick=""/>
                                        </c:if>
									</div>
									<div class="col-xs-5 td_right">
									<%--
										<p class="form-control-static" title="○　　：製品はすべて東芝製・保守はなし&#13;&#10;△　　：製品一部東芝製・保守なし&#13;&#10;▲　　：製品は他社・東芝が一部保守&#13;&#10;●　　：製品は他社・東芝がすべて保守&#13;&#10;○＋▲：製品はすべて東芝製・東芝が一部保守&#13;&#10;○＋●：製品はすべて東芝製・東芝がすべて保守&#13;&#10;△＋●：製品一部東芝製・東芝がすべて保守&#13;&#10;△＋▲：製品一部東芝製・東芝が一部保守&#13;&#10;×　　：すべて他社">○、△、▲、●、○＋▲、○＋●、△＋●、△＋▲、×</p>
									--%>
									</div>
									<!-- /.col-xs-12 -->
								</div>
								<!-- /.row -->
								<div class="table-responsive">
									<table id="data_table2" class="table-striped custom3 cell-border" cellspacing="0">
										<thead>
											<tr>
												<%--2017/09/15 絞り込み条件 変更 tshimizu Mod(s) --%>
												<th class="text-center" style="min-width:150px!important;max-width:45px!important;">建物名</th>
												<th class="text-center" style="min-width:100px!important;">住所</th>
												<th class="text-center" style="min-width:10px!important;">活動</th>
												<%-- 2017/08/31 17A_No97(幅調整) (NPC)tshimizu Mod(s) --%>
												<th class="text-center" style="min-width:130px!important;">
													脈有無
												<%-- 2017/08/31 17A_No97 (NPC)tshimizu Mod(e) --%>
													<select name='hopeRefiners' onchange='Refiners()' class='form-control'>
														<option value='' selected='selected'></option>
														<option value='ASC' >▲昇順</option>
														<option value='DESC'>▼降順</option>
														<option value='null'>空白</option>
														<option value='0'>0:脈無</option>
														<option value='1'>1:脈有</option>
														<option value='2'>2:条件付き（補助金）</option>
														<option value='3'>3:条件付き（入札）</option>
													</select>
												</th>
												<%-- 2017/08/31 17A_No97 (NPC)tshimizu Add(s) --%>
												<th class="text-center" style="min-width:130px!important;">
													進捗
													<select name='progressRefiners' onchange='Refiners()' class='form-control'>
														<option value='' selected='selected'></option>
														<option value='ASC' >▲昇順</option>
														<option value='DESC'>▼降順</option>
														<option value='null' >空白</option>
														<option value='1'>1:初回訪問</option>
														<option value='2'>2:再訪問</option>
														<option value='3'>3:引合</option>
														<option value='4'>4:現地調査</option>
														<option value='5'>5:見積提示</option>
														<option value='6'>6:条件交渉中</option>
														<option value='7'>7:内示/受注</option>
													</select>
												</th>
												<%-- 2017/08/31 17A_No97 (NPC)tshimizu Add(e) --%>
												<th class="text-center" style="min-width:400px!important;">概要（140字）</th>
												<%--2017/09/15 絞り込み条件 変更 tshimizu Mod(e) --%>
												<th class="text-center" style="min-width:10px!important;">添付</th>
											</tr>
										</thead>
										<tbody id="data_table2_body">
											<%--2017/09/15 絞り込み条件 変更 tshimizu Mod(s) --%>
											<tr style="height:430px">
												<td style="width:150px" class="td_center"></td>
												<td style="width:100px" class="td_center"></td>
												<td style="width:10px " class="td_center"><input type='text' class='responsible in_disp' readonly='readonly' value=''></td>
												<td style="width:130px" class="td_center"><input type='text' class='responsible in_disp' readonly='readonly' value=''></td>
												<td style="width:130px" class="td_center"><input type='text' class='responsible in_disp' readonly='readonly' value=''></td>
                                                <td style="width:400px" class="td_center"><textarea name="overView" rows="3"></textarea></td>
                                                <td style="width:10px"  class="td_center"></td>
											</tr>
											<%--2017/09/15 絞り込み条件 変更 tshimizu Mod(e) --%>
										</tbody>
									</table>
									<c:forEach var="comlist" items="${comDispList}" varStatus="status">
										<%-- <c:if test="${comlist.cmdDispFlg == 'T'}">--%>
											<html:hidden name="comlist" property="cmdDispFlg" indexed="true" />                      <!-- 表示Flg -->
										<%-- </c:if>--%>
									</c:forEach>
								</div>
								<!-- /.table-responsive -->
								<div class="row">
									<div class="col-xs-2 for_br  col-xs-offset-4">
										<input type="button" id="btnBuilding" class="btn btn-success btn-block" value="更新" />
									</div>
									<div class="col-xs-2 for_br">
										<input type="button" id="btnAddFromList" class="btn btn-success btn-block"  value="建物追加" onclick="funcAddBuildingFromList()"/>
									</div>
								</div>
							</div>
							<!-- /.panel-body -->
						</div>
						<!-- /.panel -->
					</div>
					<!-- /.col-xs-6 -->
				</div>
				<!-- 2017/04/17 Add Start -->
				<div id="table-area5" class="row">
					<div class="col-xs-12">
						<div class="panel panel-primary">
							<div class="panel-heading" id="accordion">
								<a data-toggle="collapse" href="#collapse1" class="link_font_col">
									<div id="icon-down" class="title-primary">
										<i class="fa fa-plus-circle"></i> 地図の表示
									</div>
									<!-- /.icon-down -->
									<div id="icon-up" class="title-primary">
										<i class="fa fa-minus-circle"></i> 地図の非表示
									</div>
									<!-- /.icon-up -->
								</a>
							</div>
							<!-- 【MAP】 -->
							<div id="table-area6" class="row">
								<div class="panel-body col-eq-height">
									<div id="map_canvas" style="width:100%;height:875px"></div>
								</div>
								<!-- /.panel-body -->
							</div>
							<!-- 【MAP】 -->
						</div>
					</div>
				</div>
				<!-- 2017/04/17 Add End -->
				<!-- 【活動履歴】 -->
				<div id="table-area4" class="row">
					<div class="col-xs-12">
						<div class="panel panel-primary">
							<div class="panel-heading" id="historySize">
							</div>
							<div class="panel-body">
								<div>
									<%-- 2017/04/17 システム改善17A_No4 (NPC)saito Mod(s) --%>
									<%--
									<div class="col-xs-2 btn-br">
										<input type="button" id="idCreate" class="btn btn-success btn-xs" style="margin-bottom:5px" value=" 新規登録 " />
									</div>
									--%>
									<div class="form-group">
										<div class="col-xs-1" style="">
											<input type="button" id="idCreate" class="btn btn-success btn-xs" style="margin-bottom:5px" value=" 新規登録 " />
										</div>
										<div class="col-xs-5">
											<table class="table table-striped custom3 cell-border compact" cellspacing="0">
												<thead>
													<tr>
														<th class="text-center label-nowrap" style="width:80px; height:1px">建物名</th>
														<td><div id="selectedBuildingName"></div></td>
													</tr>
												</thead>
											</table>
										</div>
									</div>
									<%-- 2017/04/12 システム改善17A_No4 (NPC)saito Mod(e) --%>
								</div>
								<!-- /.row -->
								<%-- 2017/04/25 メモの幅調整 Mod(s) --%>
								<div class="table-responsive">
									<table id="data_table_history" class="table table-striped custom3 cell-border " cellspacing="0">
										<thead>
											<tr>
												<th class="text-center label-nowrap" style="min-width:150px!important;">件名</th>
												<%-- 2017/03/28 名称変更
												<th class="text-center label-nowrap">担当者</th>
												--%>
												<%-- 2017/09/15 yamamoto 担当者（担当者）→担当者（活動者）に変更  --%>
												<th class="text-center label-nowrap"style="min-width:150px!important;">担当者（活動者）</th>
												<!-- 2017/04/12 活動登録追加 Start -->
												<!-- <th class="text-center label-nowrap">対応時期</th> -->
												<%-- 2017/08/17 開始時期→活動日、終了時期は削除 Mod(s) --%>
												<%--
												<th class="text-center label-nowrap" style="min-width:80px!important;">&nbsp;開始時期</th>
												<th class="text-center label-nowrap" style="min-width:80px!important;">&nbsp;終了時期</th>
												--%>
												<th class="text-center label-nowrap" style="min-width:80px!important;">&nbsp;活動日</th>
												<%-- 2017/08/17 開始時期→活動日、終了時期は削除 Mod(e) --%>
												<!-- 2017/04/12 活動登録追加 End -->
												<th class="text-center label-nowrap" style="min-width:600px!important;">メモ</th>
												<%-- 2017/09/15 yamamoto 登録先  位置変更 --%>
												<th class="text-center label-nowrap" style="min-width:100px!important;">登録先</th>
												<th class="text-center label-nowrap" style="min-width:100px!important;">更新者</th><%-- 2017/03/28 項目追加--%>
												<th class="text-center label-nowrap" style="min-width:100px!important;">更新日</th><%-- 2017/03/28 項目追加--%>
											</tr>
										</thead>
										<tbody id="data_table_history_body">
											<tr style="height:430px">
												<td style="min-width:150px!important;"></td>
												<td style="min-width:150px!important;"></td>
												<td style="min-width:80px!important;"></td><!-- 2017/04/12 Add -->
												<%-- 2017/08/17 開始時期→活動日、終了時期は削除 Del(s) --%>
												<%-- <td style="min-width:80px!important;"></td> --%>
												<%-- 2017/08/17 開始時期→活動日、終了時期は削除 Del(e) --%>
												<td style="min-width:600px!important;"><textarea name="overView" rows="3"></textarea></td>
												<%-- 2017/09/15 yamamoto 登録先  位置変更 --%>
												<td style="min-width:100px!important;"></td>
												<td style="min-width:100px!important;"></td><%-- 2017/03/28 項目追加--%>
												<td style="min-width:100px!important;"></td><%-- 2017/03/28 項目追加--%>
											</tr>
										</tbody>
									</table>
								</div>
								<%-- 2017/04/25 メモの幅調整 Mod(e) --%>
								<!-- /.table-responsive -->
								<!-- 2017/04/12 活動登録追加 Start -->
								<div class="row">
									<div class="col-xs-2 for_br  col-xs-offset-4">
										<input type="button" id="btnActivity" class="btn btn-success btn-block" value="更新"  onclick="historyUpdateCheck()" />
									</div>
								</div>
								<!-- 2017/04/12 活動登録追加 End -->
							</div>
						</div>
					</div>
				</div>
				<!-- /.row -->
				<html:hidden property="errorMessage"/>				<!-- エラーハンドリング対応 -->
				<html:hidden property="command"/>					<!-- コマンド -->
				<html:hidden property="tarSeq"/>					<!-- ターゲットリストSEQ -->
				<html:hidden property="buildingId"/>				<!-- 建物ID -->
				<html:hidden property="tagCurrentPage"/>			<!-- 現ページ -->
				<html:hidden property="changeFlg"/>            		<!-- 変更フラグ -->
				<html:hidden property="preScreen"/>					<!-- 前画面コード -->
				<html:hidden property="preHisFlg"/>					<!-- 前画面コード -->
				<!-- 2016/08/09 (TDS)商材詳細検索条件子画面追加対応 -->
				<html:hidden property="pcdExhighVoltage"/>          <!-- 特高 -->
				<html:hidden property="pcdHighPressure"/>           <!-- 高圧 -->
				<html:hidden property="pcdLowPressure"/>            <!-- 低圧 -->
				<html:hidden property="pcdMotor"/>                  <!-- モータ -->
				<html:hidden property="pcdPrivatePowerGeneration"/> <!-- 発電機 -->
				<html:hidden property="pcdCentralMonitoring"/>      <!-- 中央監視 -->
				<html:hidden property="pcdInstrumentation"/>        <!-- 計装 -->
				<html:hidden property="pcdTelemetry"/>              <!-- ﾃﾚﾒｰﾀ -->
				<html:hidden property="pcdWaterQualityMeter"/>      <!-- 水質計器 -->
				<html:hidden property="pcdLiftRopeway"/>            <!-- ﾘﾌﾄ･ﾛｰﾌﾟｳｪｲ -->
				<html:hidden property="pcdSludgeDryingMachine"/>    <!-- 汚泥乾燥機（車） -->
				<html:hidden property="pcdSolarPower"/>             <!-- 太陽光発電 -->
				<html:hidden property="pcdUps"/>                    <!-- UPS -->
				<html:hidden property="pcdDrive"/>                  <!-- ドライブ -->
				<html:hidden property="pcdOther"/>                  <!-- その他 -->
				<html:hidden property="andOr"/>						<!-- (TDS)商材AND OR -->
				<%-- 2017/04/12 システム改善17A_No2 (NPC)saito Add(s) --%>
				<html:hidden property="loginBuRyakuUserName"/>		<!-- ログイン者の組織略称＋ユーザ名 -->
				<html:hidden property="loginRoleId"/>				<!-- ログイン者の権限ID -->
				<%-- 2017/04/12 システム改善17A_No2 (NPC)saito Add(e) --%>
				<html:hidden property="hopeFlgSort"/>				<!-- 脈ソート --><%-- 2017/04/17 システム改善17A_No5 (NPC)saito Add --%>
				<html:hidden property="selectList"/>				<!-- ターゲットリスト選択シーケンス -->

				<input type="hidden" name="select" value="" />		<!-- 選択行 --><%-- 2017/04/17 (NPC)masaki Add --%>
				<input type="hidden" name="mapFlg" value="" />		<!-- 地図表示 --><%-- 2017/04/17 (NPC)masaki Add --%>
				<%-- <input type="hidden" name="changeFlgTarget" value="" /> --%>	<!-- 変更フラグ --><%-- 2017/10/24 変更フラグ取得方法見直し saito Del--%>
				<input type="hidden" name="targetListName" value="" />

			</s:form>
			<!-- 【建物一覧】 -->

			<div class="row">
				<div class="btn-br"></div>
			</div>

		</div>
		<!-- /.page-wrapper -->
	</div>
	<!-- /.wrapper -->
</body>

</html>


<!DOCTYPE html>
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

		<!-- MAP関連 2016/10/21 Add-->
		<!-- 社外用 -->
<!--
		    <script type="text/javascript" src="http://maps.google.com/maps/api/js?language=ja"></script>
			<script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
-->
		<!-- 社内用 -->
		<script type="text/javascript" src="http://maps.google.com/maps/api/js?language=ja&key=AIzaSyC_oWJ_-doeD5D0CSDe4C0lj5fL0bSzVJU"></script>
		<script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>

		<script src="../js/import.js"></script>
		<script src="../js/jquery.select-multiple.js" type="text/javascript"></script>
		<script src="../js/jquery.blockUI.js"></script>
		<!-- HTML5 Shim and Respond.js IE8 support of HTML5 elements and media queries -->
		<!-- WARNING: Respond.js doesn't work if you view the page via file:// -->
		<!--[if lt IE 9]>
		<script src="https://oss.maxcdn.com/libs/html5shiv/3.7.0/html5shiv.js"></script>
		<script src="https://oss.maxcdn.com/libs/respond.js/1.4.2/respond.min.js"></script>
		<![endif]-->

		<!-- AngularJSとWijmoのAngularディレクティブ -->

		<c:set var="listSize" value="${buildingListTarget.size()}" />
		<c:set var="mapListSize" value="${mapListTarget.size()}" />
		<style>
			.form-inline .input-group .input-group-addon {
				border-radius:5px!important;
				background-color: #d9edf7;
				border-color: #d9edf7;
				font-size: 13px;
				width: 180px;
				text-align: left;
				color: #333;
				padding: 10px;
				}
			.col-xs-left {
				position: relative;
				min-height: 1px;
				padding-left: 15px;
				float: left;
				width: 13%;
			}
			.col-xs-right {
				position: relative;
				min-height: 1px;
				padding-left: 15px;
				float: left;
				width: 13%;
			}
			.td_right_page{
				text-align: right;
				padding-right: 60px;
				vertical-align: middle;
			}
		</style>

		<script type="text/javascript">
			//----------------------------------------------------
			// 初期表示
			//----------------------------------------------------
			jQuery.support.cors = true;
			var map;					// 2016/10/21 Add
			var map2;					// 2017/04/17 Add
			var marker = new Array();	// 2016/10/21 Add
			var marker2 = new Array();	// 2017/04/17 Add
			var infoWindows = new Array();// 2016/10/21 Add
			var infoWindows2 = new Array();// 2017/04/17 Add

			// 画面遷移前確認用フラグ
			var moveOk = "F";

			var scaleSign = "";	// 初期値格納用<%-- 2017/05/11 Add--%>
			var floorSpaceSign = "";	// 初期値格納<%-- 2017/05/11 Add--%>

			// カレンダー設定
			var datepicker_option = {
				format: 'yyyy/mm/dd',
				language: 'ja',
				autoclose: true,
				clearBtn: true,
			};

			$(function() {


				// 画面の高さから背景色の幅と高さを計算する。
				var f = document.getElementById("addTargetListForm");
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
					var scroll = (document.body.scrollHeight > 0) ? (document.body.scrollHeight - 1) : 0;
					var window = (this.window.innerHeight > 0) ? (this.window.innerHeight - 1) : 0;
					var screen = (this.screen.height > 0) ? (this.screen.height - 1) : 0;

					f.scroll.value = scroll;
					f.window.value = window;
					f.screen.value = screen;

					if(scroll >= window && scroll >= screen){
						height = scroll - topOffset;
					}else if(window >= scroll && window >= screen){
						height = window - topOffset;
					}else{
						height = screen - topOffset;
					}

					f.height.value = height;
					var table = document.getElementById("table-area").clientHeight;

					if($(':hidden[name="styleFlg"]').val() == "1"){
						$("#page-wrapper").css("min-height", parseInt(height) + parseInt(table) + "px");
					}else{
						$("#page-wrapper").css("min-height", (height) + "px");
					}
				});

				var url = window.location;
				var element = $('ul.nav a').filter(function() {
					return this.href == url || url.href.indexOf(this.href) == 0;
				}).addClass('active').parent().parent().addClass('in').parent();
				if (element.is('li')) {
					element.addClass('active');
				}

				//パネルのアイコン
				$("#icon-up").hide();
				//開く
				$("#icon-down").click(function(){
					$("#icon-up").show();
					$("#icon-down").hide();
					$("html,body").animate({scrollTop:$('#accordion').offset().top-100}, 200);
					$(':hidden[name="searchOpenFlg"]').val("1");

					var height = 0;
					var scroll = f.scroll.value;
					var window = f.window.value;
					var screen = f.screen.value;

					if(scroll >= window && scroll >= screen){
						height = scroll - topOffset;
					}else if(window >= scroll && window >= screen){
						height = window - topOffset;
					}else{
						height = screen - topOffset;
					}
					var table = document.getElementById("table-area").clientHeight;
					$("#page-wrapper").css("min-height", (parseInt(height) + parseInt(table)) + "px");
				});

				//閉じる
				$("#icon-up").click(function(){
					$("#icon-up").hide();
					$("#icon-down").show();
					$(':hidden[name="searchOpenFlg"]').val("0");
					$("#page-wrapper").css("min-height", (f.height.value) + "px");

				});

				//検索ボタン
				$("#search").click(function(){
					$.blockUI({message:'しばらくお待ちください'});// 2017/04/27 please wait表示

					var f = document.getElementById("addTargetListForm");
					var datefromYear = f.compDateFromYear.value;
					var datefromMonth = f.compDateFromMonth.value;
					var datetoYear = f.compDateToYear.value;
					var datetoMonth = f.compDateToMonth.value;

					// 完成時期FROMチェック
					if( ( datefromYear != "" && datefromMonth == "" ) || ( datefromYear == "" && datefromMonth != "" ) ){
						ErrorDialog.show("完成時期FROMの年月は、両方入力および選択してください。");
						f.compDateFromYear.focus();
						$.unblockUI();	<%-- 2017/05/02 saito please wait解除 add --%>
						return;
					}

					// 完成時期TOチェック
					if( ( datetoYear != "" && datetoMonth == "" ) || ( datetoYear == "" && datetoMonth != "" ) ){
						ErrorDialog.show("完成時期TOの年月は、両方入力および選択してください。");
						f.compDateFromYear.focus();
						$.unblockUI();	<%-- 2017/05/02 saito please wait解除 add --%>
						return;
					}

					// 完成時期範囲チェック
					if( datefromYear + datefromMonth != "" && datetoYear + datetoMonth != "" ){
						if ( parseInt(datefromYear + datefromMonth) > parseInt(datetoYear + datetoMonth)) {
							ErrorDialog.show("完成時期の範囲を正しく入力してください。");
							f.compDateFromYear.focus();
							$.unblockUI();	<%-- 2017/05/02 saito please wait解除 add --%>
							return;
						}
					}

					var f = document.getElementById("addTargetListForm");
					copyValue();
					if($(':hidden[name="searchOpenFlg"]').val() == "1"){
						//詳細な検索条件が開かれたまま検索されたとき
						$(':hidden[name="styleFlg"]').val("1");
						$(':hidden[name="preStyleFlg"]').val("1");
					}else{
						//詳細な検索条件が閉じられたまま検索されたとき
						$(':hidden[name="styleFlg"]').val("0");
						$(':hidden[name="preStyleFlg"]').val("0");
					}
					f.addCurrentPage.value = 1;
					f.targetRef.value = 0; // 画面再表示後用 2016/09/07 Add
					f.resetFlg.value = 0; // 2016/07/08 Add
					f.select.value = "";	// 2016/10/24 Add
					moveOk = "T";
					f.action = "${f:url('/addTargetList/search')}";
					f.submit();
				});

				// リセットボタン
				$("#reset").click(function(){
					var f = document.getElementById("addTargetListForm");
					BootstrapDialog.show({
						size: BootstrapDialog.SIZE_SMALL,
						closable: false,
						title: '確認',
						message:'検索条件をリセットします。<br>よろしいですか？',
						buttons: [{
							label: 'OK',
							id: 'okButton',
							action: function (dialog) {
								dialog.close();
								funcConditionReset();
							}
						}, {
							label: 'キャンセル',
							action: function (dialog) {
								dialog.close();
							}
						}]
					});
				});

				// 登録ボタン
				$("#btnUpd").click(function(){
					$("input[name='command']").val("update");
					var f = document.getElementById("addTargetListForm");
					f.targetRef.value = 1; // 画面再表示後用 2016/09/07 Add
					<%-- 2017/04/27 全件チェックが付いているときはページング時に確認ダイアログ不要 (NPC)saito Mod(s) --%>
					// 登録時入力チェック
					//if($(':hidden[name="changeFlg"]').val() == "true"){
					if($(':hidden[name="changeFlg"]').val() == "true" || $(':checkbox[name="chkAllBuilding"]').prop("checked")){
						ConfirmDialog.show('変更を登録します。', f,"${f:url('/addTargetList/update')}");
					} else {
						//ErrorDialog.show("変更されておりません。");
						return;
					}
					<%-- 2017/04/27 全件チェックが付いているときはページング時に確認ダイアログ不要 (NPC)saito Mod(e) --%>
				 });

				// ダウンロードボタン
				$("#download").click(function(){
					$("input[name='command']").val("download");
					var f = document.getElementById("addTargetListForm");
					f.action = "${f:url('/addTargetList/excelFileDownload')}";
					f.submit();
				});

				// ダウンロードボタン(登録済建物一覧)
				$("#downloadTarget").click(function(){
					$("input[name='command']").val("download");
					var f = document.getElementById("addTargetListForm");
					f.action = "${f:url('/addTargetList/excelFileDownloadTarget')}";
					f.submit();
				});

				// 地図表示ボタン 2017/04/17 Add (NPC) masaki
				$("#showMap").click(function(){
					$.blockUI({message:'しばらくお待ちください'});// 2017/04/27 please wait表示
					setTimeout(function(){
					$("#table-area2").css('display', 'block');
					$("html,body").animate({scrollTop:$('#table-area2').offset().top - 80}, 600);
					$("#table-area3").css('display', 'block');
					$("#icon-close").show();
					$("#icon-open").hide();
					$(':hidden[name="select_2"]').val('');
					$(':hidden[name="mapFlg_2"]').val("1");
					$(':hidden[name="buildingIdTarget"]').val('');
					initializeMapOpen();
					},200);
				});

				// 地図初期表示 2017/04/17 Add (NPC) masaki
				$("#table-area2").css('display', 'none');       // 地図非表示  (2017/04/17 Add)
				$("#table-area3").css('display', 'none');       // 地図非表示  (2017/04/17 Add)
				$("#table-area4").css('display', 'none');		// 活動一覧非表示
				<%-- 2017/05/02 saito 活動一覧を子画面から自画面表示に修正 add(s) --%>
				$(':hidden[name="mapFlg_2"]').val("0");         // 地図非表示  (2017/04/17 Add)

				// 削除ボタン
				$("#btnDel").click(function(){
					$("input[name='command']").val("delete");
					$(':hidden[name="errorMessage"]').val("");
					var f = document.getElementById("addTargetListForm");
					f.targetRef.value = 1; // 画面再表示後用 2016/09/07 Add
					// 削除時入力チェック
					if($(':hidden[name="changeFlgTargetDel"]').val() == "true"){
						moveOk = "T";
						ConfirmDialog.show('対象を削除します。', f,"${f:url('/addTargetList/delete')}");
					} else {
						//ErrorDialog.show("変更されておりません。");
						return;
					}

				});

				//前後スペース削除(全角半角対応)
				function jsTrim(val) {
					var ret = val;
					ret = ret.replace( /^[\s]*/, "" );
					ret = ret.replace( /[\s]*$/, "" );
					return ret;
				}

				// 2017/04/12 システム改善17A_No2 (NPC)saito Mod(s)
				// 更新ボタン
				$("#btnTarUpdate").click(function(){
					var rowCount = Number(${listSize});
					$("input[name='command']").val("tarUpdate");
					$(':hidden[name="errorMessage"]').val("");
					var f = document.getElementById("addTargetListForm");
					f.targetRef.value = 1; // 画面再表示後用 2016/09/07 Add

					// ターゲットリスト（作成者、対応開始日、対応終了日、詳細）変更フラグ
					var changeTargetList = $(':hidden[name="changeFlgTargetList"]').val();
					// 登録済建物一覧変更フラグ
					var changeTargetUp   = $(':hidden[name="changeFlgTargetUp"]').val();
					//alert("★★★changeTargetList=" + changeTargetList + " / changeTargetUp=" + changeTargetUp );

					// 更新時入力チェック
					//if($(':hidden[name="changeTargetUp"]').val() == "true"){
					if(		changeTargetList == "true"
						||	changeTargetUp == "true"
					){
						if (changeTargetList == "true") {
							//詳細桁チェック
							//alert("詳細lenght="+jsTrim( $('[name=tarActivity]').val() ).length);
							if (jsTrim( $('[name=tarActivity]').val() ).length > 150) {
								ErrorDialog.show("詳細は入力最大値を超えています");
								return;
							}
						}
						if (changeTargetUp == "true") {
							for(i = 0; i < rowCount; i++) {
								//概要チェック
								var val = document.getElementsByName("buildingListTarget["+ i + "].overView")[0];
								if (jsTrim( val.value ).length > 140) {
									ErrorDialog.show("概要は入力最大値を超えています");
									val.focus();
									return;
								}
							}
						}
						moveOk = "T";
						ConfirmDialog.show('対象を更新します。', f,"${f:url('/addTargetList/updateTargetBuilding')}");
					} else {
						//ErrorDialog.show("変更されておりません。");
						return;
					}

				});
				// 2017/04/12 システム改善17A_No2 (NPC)saito Mod(e)

				// テーブル設定
				$(document).ready(function() {

					$('#data_table').DataTable( {
									"paging": false,
									"bLengthChange": false,
								 	"ordering": false,
									"info": false,
									"searching": false,
									scrollCollapse: true,
									"scrollY": '190px',
									"scrollX": true
					});
					$('#data_table_target').DataTable( {
								"paging": false,
								"bLengthChange": false,
							 	"ordering": false,
								"info": false,
								"searching": false,
								scrollCollapse: true,
								"scrollY": '390px', //2017/09/22 tshimizu mod
								"scrollX": true
					});
					//2017/09/21 ズームアウト時比率リサイズ tshimizu Add(s)
					$(window).bind('resize', function () {
				        $('#data_table_target').css('width', '100%');
				        $('#data_table_target').DataTable().columns.adjust().draw();
				    });
					//2017/09/21 ズームアウト時比率リサイズ tshimizu Add(e)
				});

				// 画面遷移前確認用
				$(document).ready(function(){
					$(window).on("beforeunload",function(e){
						if(($(':hidden[name="changeFlgTargetUp"]').val() == "true") || ($(':hidden[name="changeFlgTargetDel"]').val() == "true")){
							if(moveOk != "T") {
								return "建物一覧の変更が保存されていません。\n本当に移動しますか？";
							}
						}
					});
				});

				// カレンダー
				$('.datepicker').datepicker(datepicker_option);

				// 商材分類
				selectChange(f.commodity.value);

				// 商材分類コンボボックス変更時
				$('#commodity').change( function() {
					// 選択された値
					var select = $( this ).val();
					selectChange(select);
				});

				// 地域リスト取得
				$("#prefectures").change(function(){
					$.ajax({
						type: 'post',
						dataType: 'json',
						url: "${f:url('/addTargetList/toGetCityFromPref')}",
						cache: false,
						data: $('#addTargetListForm').serializeArray(),
						success: function (json) {
							$("#city").children().remove();
							$("#city").append("<option value=''></option>");
							for (var i = 0; i < json.length; i++) {
								$("#city").append("<option value=" + json[i].itemValue + ">" + json[i].itemLabel + "</option>");
							}
						},
						error: function (XMLHttpRequest, textStatus, errorThrown) {
							<%-- プルダウンの要素取得程度の処理なのでエラー処理はさせない想定 --%>
						}
					});
				});

				// 各社建物用途リスト取得
				$("#buildUse").change(function(){
					$.ajax({
						type: 'post',
						dataType: 'json',
						url: "${f:url('/addTargetList/toGetCompFromBuildUse')}",
						cache: false,
						data: $('#addTargetListForm').serializeArray(),
						success: function (json) {
							$("#buildUseComp").children().remove();
							$("#buildUseComp").append("<option value=''></option>");
							for (var i = 0; i < json.length; i++) {
								$("#buildUseComp").append("<option value=" + json[i].itemValue + ">" + json[i].itemLabel + "</option>");
							}
						},
						error: function (XMLHttpRequest, textStatus, errorThrown) {
							<%-- プルダウンの要素取得程度の処理なのでエラー処理はさせない想定 --%>
						}
					});
				});

				// ラジオボタン
				$( 'input[name="tenantFlg"]:radio' ).change( function() {
					var check = $( this ).val();

					if(check == 1){
						//有効化
						//テナントグループ会社名
						$(":input[name = 'tenantName']").removeAttr("disabled");
						//テナントグループ会社略称
						$(":input[name = 'tenantRyaku']").removeAttr("disabled");
					}else{
						//無効化
						//テナントグループ会社名
						$(":input[name = 'tenantName']").attr("disabled", "disabled");
						//テナントグループ会社略称
						$(":input[name = 'tenantRyaku']").attr("disabled", "disabled");

					}
				});

				// Enterキー押下対応 2016/08/08 Add
				$(document).on('keypress', function(e) {
					if( e.keyCode == 13){
						var target = $(e.target);
						if(!target.is("textarea")){
							//2017/10/27 ErrorDialog表示中はEnterKey無効 saito mod(s)
							//$("#search").trigger('click');
							if (!existErrorDialog) {
								$("#search").trigger('click');
							}
							//2017/10/27 ErrorDialog表示中はEnterKey無効 saito mod(e)
						}
					}
				});

				<%-- 2017/05/02 saito 活動一覧を子画面から自画面表示に修正 Add(s) --%>
				// 活動一覧 新規登録ボタン
				$("#idCreate").click(function(){
					//$("input[name='command']").val("search");
			        <%--var f = document.getElementById("addTargetListForm");
			        f.buildingId.value = $(':hidden[name="buildingId"]').val();
			        f.preScreen.value = "addTargetList";
			        f.action = "<%=request.getContextPath()%>" + "/addActivity/index";
			        f.submit();--%>
                  <%-- 2017/09/19 yamamoto 新規登録画面を自画面表示から子画面表示に変更 --%>
			        var url = "";
					var f = document.getElementById("addTargetListForm");
					var screenId = "AddActivity";	//呼元画面によって処理が異なる
					var buildingId = $(':hidden[name="buildingId"]').val();
					//2017/10/31 saito add(s)
					var tarSeq = $(':hidden[name="tarSeq"]').val();
					//2017/10/31 saito add(e)

					//2017/10/31 saito mod(s)
					//url = "/ecrm" + "/addActivity/index?screenId=" + screenId + "&buildingId=" + buildingId;
					url = "/ecrm" + "/addActivity/index?screenId=" + screenId + "&buildingId=" + buildingId + "&tarSeq=" + tarSeq;
					//2017/10/31 saito mod(e)
					createWin = window.open(url,"AddActivity","width=1200,height=500,menubar=no,toolbar=no,resizable=yes");
					$.blockUI({
						message: null,
						baseZ: 9000
					});
				});
				<%-- 2017/05/02 saito 活動一覧を子画面から自画面表示に修正 Add(e) --%>

				scaleSign = $("#scaleSign option:eq(0)").val();	// 初期値格納<%-- 2017/05/11 Add--%>
				floorSpaceSign = $("#floorSpaceSign option:eq(0)").val();	// 初期値格納<%-- 2017/05/11 Add--%>
			});

			// オンロード処理
			function funcOnload(){
				$.unblockUI();// 2017/04/27 please wait解除

				var f = document.getElementById("addTargetListForm");

				// ラジオボタン
				if($(':hidden[name="tenantFlg"]').val() != null){
					if($(':hidden[name="tenantFlg"]').val() != ""){
						var check = $(':hidden[name="tenantFlg"]').val();

						if(check == 1){
							//有効化
							//テナントグループ会社名
							$(":input[name = 'tenantName']").removeAttr("disabled");
							//テナントグループ会社略称
							$(":input[name = 'tenantRyaku']").removeAttr("disabled");
						}else{
							//無効化
							//テナントグループ会社名
							$(":input[name = 'tenantName']").attr("disabled", "disabled");
							//テナントグループ会社略称
							$(":input[name = 'tenantRyaku']").attr("disabled", "disabled");
						}
					}
				}

				// エラーメッセージ表示
				if($(':hidden[name="errorMessage"]').val() != null){
					if($(':hidden[name="errorMessage"]').val() != ""){
						$("input[name='command']").val("");
						ErrorDialog.show($(':hidden[name="errorMessage"]').val());
						return;
					}
				}

				// 2016/10/21 Add
				initializeMap();

				//選択行の色づけ
				var seq = $(':hidden[name="select"]').val();
				if(seq != ""){
					// 建物一覧選択時と同様の処理を実行
					funcBuildingListClick(document.getElementById("buirding_tr_" + seq), seq);
				}
				putCircle(); // 2017/09/27 システム改善17A_No42 Add

				<%-- 2017/04/12 システム改善17A_No7 (NPC)saito Add(s) --%>
				//建物一覧全チェックフラグ
				changeChkAllBuilding();
				<%-- 2017/04/12 システム改善17A_No7 (NPC)saito Add(e) --%>

				<%-- 2017/04/17 システム改善17A_No5 (NPC)saito Add(s)
				// 脈ソートボタン名を昇順降順で切り替える
	        	funcBtnHopeFlgSort();
				2017/04/17 システム改善17A_No5 (NPC)saito Add(s) --%>

				f.targetCurrentPage.value = 1; <%-- 2017/04/17 (NPC)masaki Add --%>
			}

			//----------------------------------------------------
			// 検索条件関係
			//----------------------------------------------------

			// 商材分類コンボボックスとの連動
			function selectChange(select){

				//一度全てのコンボボックスを使用不可にする。
				$("#sElevator").attr("disabled", "disabled");
				$("#hElevator").attr("disabled", "disabled");
				$("#sAircon").attr("disabled", "disabled");
				$("#hAircon").attr("disabled", "disabled");
				$("#sPower").attr("disabled", "disabled");
				$("#hPower").attr("disabled", "disabled");
				$("#sLight").attr("disabled", "disabled");
				$("#hLight").attr("disabled", "disabled");
				$("#sOther").attr("disabled", "disabled");
				$("#hOther").attr("disabled", "disabled");
				// 2016/07/11 Add
				$("#sEms").attr("disabled", "disabled");
				$("#hEms").attr("disabled", "disabled");


				//選択したものによって使用可否がかわる。
				switch (select){
					case '01':
						//昇降機
						$("#sElevator").removeAttr("disabled");
						$("#hElevator").removeAttr("disabled");
						break;
					case '02':
						//空調
						$("#sAircon").removeAttr("disabled");
						$("#hAircon").removeAttr("disabled");
						break;
					case '03':
						//電源
						$("#sPower").removeAttr("disabled");
						$("#hPower").removeAttr("disabled");
						break;
					case '04':
						//照明制御
						$("#sLight").removeAttr("disabled");
						$("#hLight").removeAttr("disabled");
						break;
					case '05':
						// 2016/07/11 Add
						// 2017/08/17 EMSとその他を入れ替え Chg
						//EMS
						$("#sEms").removeAttr("disabled");
						$("#hEms").removeAttr("disabled");
						break;
					case '06':
						// 2017/08/17 Chg
						//その他
						$("#sOther").removeAttr("disabled");
						$("#hOther").removeAttr("disabled");
						break;
					default	:
						//選択無し
						$("#sElevator").removeAttr("disabled");
						$("#hElevator").removeAttr("disabled");
						$("#sAircon").removeAttr("disabled");
						$("#hAircon").removeAttr("disabled");
						$("#sPower").removeAttr("disabled");
						$("#hPower").removeAttr("disabled");
						$("#sLight").removeAttr("disabled");
						$("#hLight").removeAttr("disabled");
						$("#sOther").removeAttr("disabled");
						$("#hOther").removeAttr("disabled");
						// 2016/07/11 Add
						$("#sEms").removeAttr("disabled");
						$("#hEms").removeAttr("disabled");
						break;
				}
			}

			// リセットボタン押下時
			function funcConditionReset(){
				var f = document.getElementById("addTargetListForm");
				f.buildingSearchName.value = "";
				f.prefectures.value = "";
				f.city.value = "";
				f.address.value = "";
				f.compDateFromYear.value = "";
				f.compDateFromMonth.value = "";
				f.compDateToYear.value = "";
				f.compDateToMonth.value = "";
				f.progressYear.value = "";
				f.commodity.value = "";
				f.point.value = "";
				f.range.value = "5";
				f.sElevator.value = "";
				f.sAircon.value = "";
				f.sPower.value = "";
				f.sLight.value = "";
				f.sOther.value = "";
				// 2016/07/11 Add 2017/08/17 Chg
				f.sEms.value = "";
				f.hElevator.value = "";
				f.hAircon.value = "";
				f.hPower.value = "";
				f.hLight.value = "";
				f.hOther.value = "";
				// 2016/07/11 Add 2017/08/17 Chg
				f.hEms.value = "";
				f.buildUse.value = "";
				f.scale.value = "";
				f.scaleSign.value = scaleSign;<%-- 2017/05/11 Mod --%>
				f.resetFlg.value = 1;
				// 2017/04/13 Add
				f.floorSpace.value = "";
				f.floorSpaceSign.value = floorSpaceSign;<%-- 2017/05/11 Mod --%>
				f.sOwner.value = "";
				f.sMainte.value = "";
				// 2016/07/05 Add
				f.buildUseComp.value = "";
				//0216/07/07 Add
				f.tenantName.value = "";
				f.tenantRyaku.value = "";
				f.tenantFlg.value = "3";
				//テナント有り無しラジオボタンを無しに設定
				f.tenantFlg[2].checked = true;
				//テナントグループ会社名
				$(":input[name = 'tenantName']").attr("disabled", "disabled");
				//テナントグループ会社略称
				$(":input[name = 'tenantRyaku']").attr("disabled", "disabled");
				//地図表示ラジオボタンを表示に設定
				f.mapFlg[0].checked = true;
				// 2017/03/28 紐付前名称検索の対応 Add
				// 紐付前名称検索チェックボックスの初期化
				f.chkPeggingBuildingName.checked = false;

				// 2016/08/10 (TDS)商材詳細検索条件子画面対応 Add
				f.pcdExhighVoltage.value = "";
				f.pcdHighPressure.value = "";
				f.pcdLowPressure.value = "";
				f.pcdMotor.value = "";
				f.pcdPrivatePowerGeneration.value = "";
				f.pcdCentralMonitoring.value = "";
				f.pcdInstrumentation.value = "";
				f.pcdTelemetry.value = "";
				f.pcdWaterQualityMeter.value = "";
				f.pcdLiftRopeway.value = "";
				f.pcdSludgeDryingMachine.value = "";
				f.pcdSolarPower.value = "";
				f.pcdUps.value = "";
				f.pcdDrive.value = "";
				f.pcdOther.value = "";
				$('input[name=exsFlg]').val(['A']);
				// 2016/09/08 AND OR 対応
				f.andOr.value = "O";
				// 2016/09/07 項目追加 Add
				f.AO.value = "";
				f.GC.value = "";
				f.SC.value = "";
				// 2017/08/17 距離円表示 Add
				f.ido.value = "0.0";
				f.keido.value = "0.0";

				// 追加各社建物用途リセット用
				$.ajax({
					type: 'post',
					dataType: 'json',
					url: "${f:url('/addTargetList/toResetBuildUseList')}",
					cache: false,
					data: $('#addTargetListForm').serializeArray(),
					success: function (json) {
					},
					error: function (XMLHttpRequest, textStatus, errorThrown) {
						//alert( "ERROR" + errorThrown.message );
						<%-- プルダウンの要素取得程度の処理なのでエラー処理はさせない想定 --%>
					}
				});
			}

			// 検索条件退避
			function copyValue(){
				var f = document.getElementById("addTargetListForm");
				f.preBuildingSearchName.value = f.buildingSearchName.value;
				f.prePrefectures.value = f.prefectures.value;
				f.preCity.value = f.city.value;
				f.preAddress.value =f.address.value;
				f.preCompDateFromYear.value = f.compDateFromYear.value;
				f.preCompDateFromMonth.value = f.compDateFromMonth.value;
				f.preCompDateToYear.value = f.compDateToYear.value;
				f.preCompDateToMonth.value = f.compDateToMonth.value;
				f.preProgressYear.value = f.progressYear.value;
				f.prePoint.value = f.point.value;
				f.preRange.value = f.range.value;
				f.preCommodity.value = f.commodity.value;
				f.preSElevator.value = f.sElevator.value;
				f.preSAircon.value = f.sAircon.value;
				f.preSPower.value = f.sPower.value;
				f.preSLight.value = f.sLight.value;
				f.preSOther.value = f.sOther.value;
				// 2016/07/11 Add 2017/08/17 Chg
				f.preSEms.value = f.sEms.value;
				f.preHElevator.value = f.hElevator.value;
				f.preHAircon.value = f.hAircon.value;
				f.preHPower.value = f.hPower.value;
				f.preHLight.value = f.hLight.value;
				f.preHOther.value = f.hOther.value;
				// 2016/07/11 Add 2017/08/17 Chg
				f.preHEms.value = f.hEms.value;
				f.preBuildUse.value = f.buildUse.value;
				f.preScale.value = f.scale.value;
				f.preScaleSign.value = f.scaleSign.value;
				// 2017/04/13 Add
				f.preFloorSpace.value = f.floorSpace.value;
				f.preFloorSpaceSign.value = f.floorSpaceSign.value;
				f.preSOwner.value = f.sOwner.value;
				f.preSMainte.value = f.sMainte.value;
				// 2016/07/05 Add
				f.preBuildUseComp.value = f.buildUseComp.value;
				// 2016/07/07 Add
				f.preTenantName.value = f.tenantName.value;
				f.preTenantRyaku.value = f.tenantRyaku.value;
				f.preTenantFlg.value = f.tenantFlg.value;
				// 2017/08/17 距離円表示 Add
				f.preIdo.value = f.ido.value;
				f.preKeido.value = f.keido.value;
			}

			// 更新フラグ
			function funcOnChange(){
				$(':hidden[name="changeFlg"]').val("true");
			}

			// 登録済みリスト用更新フラグ
			function funcOnChangeTargetUp(idx){
				$(':hidden[name="buildingListTarget[' + idx+ '].dataChangeFlg"]').val("true");
				$(':hidden[name="changeFlgTargetUp"]').val("true");
				funcOnChange();
			}

			<%-- 2017/04/12 システム改善17A_No7 (NPC)saito Add(s) --%>
			// 登録済みリスト用更新フラグ
			function funcOnChangeTargetList(){
				$(':hidden[name="changeFlgTargetList"]').val("true");
			}
			<%-- 2017/04/12 システム改善17A_No7 (NPC)saito Add(e) --%>

			// 登録済みリスト用削除フラグ
			function funcOnChangeTargetDel(idx){
				$(':hidden[name="buildingListTarget[' + idx+ '].dataChangeFlg"]').val("true");
				$(':hidden[name="changeFlgTargetDel"]').val("true");
				funcOnChange();
			}

			/**
			 * TDS商材検索条件子画面表示 2016/08/09 Add
			 */
			function func_toTDSSearch(){
				var pcdExhighVoltage = $(':hidden[name="pcdExhighVoltage"]').val();
				var pcdHighPressure = $(':hidden[name="pcdHighPressure"]').val();
				var pcdLowPressure = $(':hidden[name="pcdLowPressure"]').val();
				var pcdMotor = $(':hidden[name="pcdMotor"]').val();
				var pcdPrivatePowerGeneration = $(':hidden[name="pcdPrivatePowerGeneration"]').val();
				var pcdCentralMonitoring = $(':hidden[name="pcdCentralMonitoring"]').val();
				var pcdInstrumentation = $(':hidden[name="pcdInstrumentation"]').val();
				var pcdTelemetry = $(':hidden[name="pcdTelemetry"]').val();
				var pcdWaterQualityMeter = $(':hidden[name="pcdWaterQualityMeter"]').val();
				var pcdLiftRopeway = $(':hidden[name="pcdLiftRopeway"]').val();
				var pcdSludgeDryingMachine = $(':hidden[name="pcdSludgeDryingMachine"]').val();
				var pcdSolarPower = $(':hidden[name="pcdSolarPower"]').val();
				var pcdUps = $(':hidden[name="pcdUps"]').val();
				var pcdDrive = $(':hidden[name="pcdDrive"]').val();
				var pcdOther = $(':hidden[name="pcdOther"]').val();
				var andOr = $(':hidden[name="andOr"]').val();
				var url = "";
				url = "<%=request.getContextPath()%>" + "/tdsSearch/index?pcdExhighVoltage=" + pcdExhighVoltage
																		+ "&pcdHighPressure="  + pcdHighPressure
																		+ "&pcdLowPressure="  + pcdLowPressure
																		+ "&pcdMotor="  + pcdMotor
																		+ "&pcdPrivatePowerGeneration="  + pcdPrivatePowerGeneration
																		+ "&pcdCentralMonitoring="  + pcdCentralMonitoring
																		+ "&pcdInstrumentation="  + pcdInstrumentation
																		+ "&pcdTelemetry="  + pcdTelemetry
																		+ "&pcdWaterQualityMeter="  + pcdWaterQualityMeter
																		+ "&pcdLiftRopeway="  + pcdLiftRopeway
																		+ "&pcdSludgeDryingMachine="  + pcdSludgeDryingMachine
																		+ "&pcdSolarPower="  + pcdSolarPower
																		+ "&pcdUps="  + pcdUps
																		+ "&pcdDrive="  + pcdDrive
																		+ "&pcdOther="  + pcdOther
																		+ "&andOr=" + andOr
																		;
				createWin = window.open(url,"tdsSearch","width=1200,height=600,menubar=no,toolbar=no,resizable=yes");

				$.blockUI({
					message: null,
					baseZ: 9999
				});
			}

			/**
			 * 建物用途検索条件子画面表示 2016/10/12 Add
			 */
			function func_toBuildUse(){
				var url = "";
				url = "<%=request.getContextPath()%>" + "/buildUse/index?"
																		;
				createWin = window.open(url,"BuildUse","width=1200,height=600,menubar=no,toolbar=no,resizable=yes");

				$.blockUI({
					message: null,
					baseZ: 9999
				});
			}

			<%-- 2017/05/02 saito 活動一覧を子画面から自画面表示に修正 Mod(s) --%>
			/**
			 * 活動画面表示
			 */
			function onBuildingTableClick(buildingId, buildingName){
//				var url = "";
//				url = "<%=request.getContextPath()%>" + "/childActivity/index?buildingId=" + buildingId;
//				createWin = window.open(url,"childActivity","width=1200,height=600,menubar=no,toolbar=no,resizable=yes");
//
//				$.blockUI({
//					message: null,
//					baseZ: 9999
//				});
				if(buildingId != "" && buildingId != "0"){
					var f = document.getElementById("addTargetListForm");
					$("input[name='command']").val("history");
					f.buildingId.value = buildingId;
					$("#table-area4").css('display', 'block');
					$("#table-area4").css('visibility', 'visible');
					$("html,body").animate({scrollTop:$('#table-area4').offset().top - 80}, 600);
					//活動一覧の登録先に選択した建物名をセット
					if(buildingName != ""){
					document.getElementById("selectedBuildingName").innerHTML = buildingName;
					}
					// 活動履歴取得
					funcBuildingAjax();
				}
			}
			<%-- 2017/05/02 saito 活動一覧を子画面から自画面表示に修正 Mod(e) --%>

			<%-- 2017/05/02 saito 活動一覧を子画面から自画面表示に修正 Add(s) --%>
			// 活動一覧変更
			function funcBuildingAjax(){
				var f = document.getElementById("addTargetListForm");
				$("input[name='command']").val("history");

				$.ajax({
					type: 'post',
					dataType: 'json',
					url: "${f:url('/addTargetList/toGetHistory')}",
					cache: false,
					data: $('#addTargetListForm').serializeArray(),
					success: function (json) {
						var $content = $('#data_table_history tbody');
						var wk_val = "";
						var count = 0;
						var element = document.getElementById("historySize");
						var changeFlg = $(':hidden[name="changeFlgTarget"]').val(); //2017/04/25 更新フラグを保持

						for (var i =0; i<json.length; i++)
						{
							// 2017/04/12 活動登録追加 Start
							//wk_val = wk_val + "<tr>"
							//				+ "<input type='hidden' name='seq" + i + "' value=" + json[i].buildingId  + "/>"
							//				+ "<td><input type='text' class='responsible in_disp' readonly='readonly' value='" + json[i].comName +  "'></td>"
							//				+ "<td><input type='text' class='responsible in_disp' readonly='readonly' value='" + json[i].subject +  "'></td>"
							//				+ "<td><input type='text' class='responsible in_disp' readonly='readonly' value='" + json[i].responsible +  "'></td>"
							//				+ "<td><input type='text' class='responsible in_disp' readonly='readonly' value='" + json[i].fromTo +  "'></td>"
							//				+ "<td><textarea name='list[" + i + "].overView' class='overView te_disp' rows='2' readonly='readonly' style='width:100%;white-space:pre-wrap;'>" + json[i].overView +  "</textarea></td>"
							//				+ "<td class='text_margin'>" + json[i].updateId + "</td>"<%-- 2017/03/28 項目追加--%>
							//				+ "<td class='td_center text_margin'>" + json[i].updateDate + "</td>"<%-- 2017/03/28 項目追加--%>
							//				+ "</tr>";
							wk_val = wk_val + "<tr onMouseOver='funcColorOver(this)' onMouseOut='funcColorOut(this," + i + ")'>"
											+ "<input type='hidden' name='targetHistoryList[" + i + "].seq' value='" + json[i].seq  + "'/>"
											+ "<input type='hidden' name='targetHistoryList[" + i + "].buildingId' value='" + json[i].buildingId  + "'/>"
											+ "<input type='hidden' name='targetHistoryList[" + i + "].dataChangeFlg' value='false' class='dataChangeFlg'/>";
							<%--2017/09/15 yamamoto 登録先位置変更--%>
							//件名
							if(json[i].buildingId != ""){
								wk_val = wk_val + "<td><input type='text' name='targetHistoryList[" + i + "].subject' value='" + json[i].subject +  "' onchange='funcHistoryListChange(" + i + ")' class='subject'></td>";
							} else {
								wk_val = wk_val + "<td></td>";
							}
							//担当者
							if(json[i].buildingId != ""){
								wk_val = wk_val + "<td><input type='text' name='targetHistoryList[" + i + "].responsible' value='" + json[i].responsible +  "' onchange='funcHistoryListChange(" + i + ")' class='responsible'></td>";
							} else {
								wk_val = wk_val + "<td></td>";
							}
							//開始時期
							if(json[i].buildingId != ""){
								wk_val = wk_val + "<td><input type='text' name='targetHistoryList[" + i + "].from' value='" + json[i].from +  "' onchange='funcHistoryListChange(" + i + ")' class='datepicker datefrom td_calendar'></td>";
							} else {
								wk_val = wk_val + "<td></td>";
							}
							<%-- 2017/08/17 開始時期→活動日、終了時期は削除 DEL
							//終了時期
							if(json[i].buildingId != ""){
								wk_val = wk_val + "<td><input type='text' name='targetHistoryList[" + i + "].to' value='" + json[i].to +  "' onchange='funcHistoryListChange(" + i + ")' class='datepicker dateto td_calendar'></td>";
							} else {
								wk_val = wk_val + "<td></td>";
							}
							--%>
							//メモ
							if(json[i].buildingId != ""){
								wk_val = wk_val + "<td><textarea name='targetHistoryList[" + i + "].overView' rows='3' onchange='funcHistoryListChange(" + i + ")' style='width:100%;' class='overView'>" + json[i].overView +  "</textarea></td>";
							} else {
								wk_val = wk_val + "<td><textarea name='targetHistoryList[" + i + "].overView' rows='3' style='width:100%;' class='overView  te_disp' readonly='readonly'>" + json[i].overView +  "</textarea></td>";
							}
							//登録先
							if(json[i].buildingId != ""){
								wk_val = wk_val + "<td class='text_margin'><input type='text' name='targetHistoryList[" + i + "].comName' class='responsible in_disp' readonly='readonly' value='" + json[i].comName +  "'></td>";
							} else {
								wk_val = wk_val + "<td></td>";
							}
							wk_val = wk_val + "<td class='text_margin'>" + json[i].updateId + "</td>"<%-- 2017/03/28 項目追加--%>
							wk_val = wk_val + "<td class='td_center text_margin'>" + json[i].updateDate + "</td>"<%-- 2017/03/28 項目追加--%>
							wk_val = wk_val + "</tr>";
							// 2017/04/12 活動登録追加 End
							if(json[i].buildingId != ""){
								count++;
							}
						}
						element.innerText = "活動一覧（総件数：" + count + "件）";
						$content.html( wk_val );
						//2017/04/12 Add Start
						historyCount = count;
						if(count ==0) {
							$("#btnActivity").prop("disabled", true);
						} else {
							$("#btnActivity").prop("disabled", false);
						}
						$('#data_table_history .datepicker').datepicker(datepicker_option);
						//2017/04/12 Add End
						//2017/04/25 Add End
						//datepickerを設定したタイミングで更新フラグが立ってしまうのでfalseに戻す
						$(':hidden[name="changeFlgTarget"]').val(changeFlg);
						for (var i =0; i<json.length; i++)
						{
							$(':hidden[name="targetHistoryList[' + i + '].dataChangeFlg"]').val("false");
						}
						$.unblockUI();<%-- 2017/09/19 yamamoto please wait解除追加 --%>
						//2017/04/25 Add Start
					},
					error: function (XMLHttpRequest, textStatus, errorThrown) {
						//alert( "ERROR" + errorThrown.message );
						<%-- プルダウンの要素取得程度の処理なのでエラー処理はさせない想定 --%>
					}
				});
			}

			//活動一覧 更新確認
			function historyUpdateCheck(){
				// 更新時入力チェック
				if($(':hidden[name="changeFlgTarget"]').val() == "false"){
					ErrorDialog.show("変更されておりません。");
					return;
				}

				for(i = 0; i < historyCount; i++) {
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
					//担当者チェック
					var val = document.getElementsByClassName("responsible")[i];
					if (jsTrim( val.value ).length > 150) {
						ErrorDialog.show("担当者は入力最大値を超えています");
						val.focus();
						return;
					}
					<%-- 2017/08/17 開始時期→活動日、終了時期は削除 DEL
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
					var val = document.getElementsByClassName("overView")[i];
					if (jsTrim( val.value ).length > 3000) {
						ErrorDialog.show("メモは入力最大値を超えています");
						val.focus();
						return;
					}
				}

				var f = document.getElementById("addTargetListForm");
				BootstrapDialog.show({
									size: BootstrapDialog.SIZE_SMALL,
									closable: false,
									title: '確認',
									message:'更新します。<br>よろしいですか？',
									buttons: [{
												label: 'OK',
												id: 'okButton',
												action: function (dialog) {
												dialog.close();
												funcHistoryUpdateAjax();
												}
									}, {
										label: 'キャンセル',
										action: function (dialog) {
										dialog.close();
										}
									}]
				});
			}

			//活動履歴更新
			function funcHistoryUpdateAjax(){
				var f = document.getElementById("addTargetListForm");
				$("input[name='command']").val("history");f.tagCurrentPage.value = $(':hidden[name="tagCurrentPage"]').val();
				var tarName = $(':hidden[name="targetListName"]').val();
				$.ajax({
					type: 'post',
					dataType: 'json',
					url: "${f:url('/addTargetList/toUpdateHistoryList')}",
					cache: false,
					data: $('#addTargetListForm').serializeArray(),
					success: function (json) {
						var $content = $('#data_table_history tbody');
						var wk_val = "";
						var count = 0;
						var element = document.getElementById("historySize");
						var changeFlg = $(':hidden[name="changeFlgTarget"]').val(); //2017/04/25 更新フラグを保持

						for (var i =0; i<json.length; i++)
						{
							wk_val = wk_val + "<tr onMouseOver='funcColorOver(this)' onMouseOut='funcColorOut(this," + i + ")'>"
										+ "<input type='hidden' name='targetHistoryList[" + i + "].seq' value='" + json[i].seq  + "'/>"
										+ "<input type='hidden' name='targetHistoryList[" + i + "].buildingId' value='" + json[i].buildingId  + "'/>"
										+ "<input type='hidden' name='targetHistoryList[" + i + "].dataChangeFlg' value='false' class='dataChangeFlg'/>";
							<%--2017/09/15 yamamoto 登録先位置変更--%>
							//件名
							if(json[i].buildingId != ""){
								wk_val = wk_val + "<td><input type='text' name='targetHistoryList[" + i + "].subject' value='" + json[i].subject +  "' onchange='funcHistoryListChange(" + i + ")' class='subject'></td>";
							} else {
								wk_val = wk_val + "<td></td>";
							}
							//担当者
							if(json[i].buildingId != ""){
								wk_val = wk_val + "<td><input type='text' name='targetHistoryList[" + i + "].responsible' value='" + json[i].responsible +  "' onchange='funcHistoryListChange(" + i + ")' class='responsible'></td>";
							} else {
								wk_val = wk_val + "<td></td>";
							}
							//開始時期
							if(json[i].buildingId != ""){
								wk_val = wk_val + "<td><input type='text' name='targetHistoryList[" + i + "].from' value='" + json[i].from +  "' onchange='funcHistoryListChange(" + i + ")' class='datepicker datefrom td_calendar'></td>";
							} else {
								wk_val = wk_val + "<td></td>";
							}
							//終了時期
							<%-- 2017/08/17 開始時期→活動日、終了時期は削除 DEL
							if(json[i].buildingId != ""){
								wk_val = wk_val + "<td><input type='text' name='targetHistoryList[" + i + "].to' value='" + json[i].to +  "' onchange='funcHistoryListChange(" + i + ")' class='datepicker dateto td_calendar'></td>";
							} else {
								wk_val = wk_val + "<td></td>";
							}
							--%>
							//メモ
							if(json[i].buildingId != ""){
								wk_val = wk_val + "<td><textarea name='targetHistoryList[" + i + "].overView' rows='3' onchange='funcHistoryListChange(" + i + ")' style='width:100%;' class='overView'>" + json[i].overView +  "</textarea></td>";
							} else {
								wk_val = wk_val + "<td><textarea name='targetHistoryList[" + i + "].overView' rows='3' style='width:100%;' class='overView  te_disp' readonly='readonly'>" + json[i].overView +  "</textarea></td>";
							}
							//登録先
							if(json[i].buildingId != ""){
								wk_val = wk_val + "<td class='text_margin'><input type='text' name='targetHistoryList[" + i + "].comName' class='responsible in_disp' readonly='readonly' value='" + json[i].comName +  "'></td>";
							} else {
								wk_val = wk_val + "<td></td>";
							}
							wk_val = wk_val + "<td class='text_margin'>" + json[i].updateId + "</td>"
							wk_val = wk_val + "<td class='td_center text_margin'>" + json[i].updateDate + "</td>"
							wk_val = wk_val + "</tr>";
							if(json[i].buildingId != ""){
								count++;
							}
						}
						element.innerText = "活動一覧（総件数：" + count + "件）";
						$content.html( wk_val );
						historyCount = count;
						if(count ==0) {
							$("#btnActivity").prop("disabled", true);
						} else {
							$("#btnActivity").prop("disabled", false);
						}
						$('#data_table_history .datepicker').datepicker(datepicker_option);
						//datepickerを設定したタイミングで更新フラグが立ってしまうのでfalseに戻す
						$(':hidden[name="changeFlgTarget"]').val(changeFlg);
						for (var i =0; i<json.length; i++)
						{
							$(':hidden[name="targetHistoryList[' + i + '].dataChangeFlg"]').val("false");
						}
						//2017/04/25 Add Start
					},
					error: function (XMLHttpRequest, textStatus, errorThrown) {
						// エラーメッセージ表示
						ErrorDialog.show($(':hidden[name="errorMessage"]').val());
						return;
					}
				});
			}

			// 更新フラグ
			function funcHistoryListChange(idx){
				$(':hidden[name="changeFlgTarget"]').val("true");
				$(':hidden[name="targetHistoryList[' + idx+ '].dataChangeFlg"]').val("true");
			}

			//前後スペース削除(全角半角対応)
			function jsTrim(val) {
				var ret = val;
				ret = ret.replace( /^[\s]*/, "" );
				ret = ret.replace( /[\s]*$/, "" );
				return ret;
			}
			<%-- 2017/05/02 saito 活動一覧を子画面から自画面表示に修正 Add(e) --%>

			/**
			 * 地域複数選択画面表示 2017/03/14 Add
			 */
			function func_toCitySelect(){
				var url = "";
				url = "<%=request.getContextPath()%>" + "/citySelect/index?"
																		;
				createWin = window.open(url,"CitySelect","width=1200,height=600,menubar=no,toolbar=no,resizable=yes");

				$.blockUI({
					message: null,
					baseZ: 9999
				});
			}

			//モーダル解除
			function funcUnblock(){
				createWin = null;
				url = null;
				$.unblockUI();
			}
			//2017/09/27 子画面閉じた後 UI解除 yamamoto Add(s)
		    //モーダル解除（再検索なし）
		    function funcUnblockNotSearch(){
		    	createWin = null;
		    	$.unblockUI();
		    }
		    //2017/09/27 子画面閉じた後 UI解除 yamamoto Add(e)

			// 新規登録ボタン
			function func_toActivityPage(buildingId){
				$("input[name='command']").val("search");
		        var f = document.getElementById("addTargetListForm");
		        f.buildingId.value = buildingId;
		        f.preScreen.value = "addTargetList";
		        f.preSearchOpenFlg.value = $(':hidden[name="searchOpenFlg"]').val();
		        f.action = "<%=request.getContextPath()%>" + "/activity/index";
		        f.submit();
			}

			//----------------------------------------------------
			// 建物一覧関係
			//----------------------------------------------------
			// 前画面に戻る
			function func_toPreScreen(){
				var f = document.getElementById("addTargetListForm");
				f.action = "<%=request.getContextPath()%>" + "/targetList/index";
				f.submit();
			}

			// ページ番号クリック（建物一覧）
			function func_paging( page ){
				var f = document.getElementById("addTargetListForm");
				if($(':hidden[name="changeFlg"]').val() == "true") {

					<%-- 2017/04/12 変更あり状態で登録前にページングをしてもページ切替するよう修正 (NPC)saito Add(s) --%>
					f.addCurrentPage.value = page;

					ConfirmDialog.show('変更は保存されません。', f,"${f:url('/addTargetList/search')}");
				} else {
					f.targetRef.value = 0; // 画面再表示後用 2016/09/07 Add
					f.addCurrentPage.value = page;
					f.action = "${f:url('/addTargetList/search')}";
					f.submit();
				}
			}

			// ページ番号クリック（登録済み建物一覧）
			function func_pagingTarget( page ){
				var f = document.getElementById("addTargetListForm");
				f.targetRef.value = 1; // 画面再表示後用 2016/09/07 Add
				f.targetCurrentPage.value = page;
				if($(':hidden[name="changeFlg"]').val() == "true") {
					ConfirmDialog.show('変更は保存されません。', f,"${f:url('/addTargetList/searchTarget')}");
					moveOk = "T";
				} else {
					f.action = "${f:url('/addTargetList/searchTarget')}";
					f.submit();
				}
			}

			// 建物一覧マウスオーバー
			function funcColorOver(row,index){

				// 選択行は無視(建物一覧の場合のみ)
				if(row.id.indexOf('buirding_tr_') != -1){
					if(index == getIdx($(':hidden[name="select"]').val())){
						return;
					}
				}

				row.style.backgroundColor = "#FFA07A";
			}

			// 建物一覧マウスアウト
			function funcColorOut(row, index){

				// 選択行は無視(建物一覧の場合のみ)
				if(row.id.indexOf('buirding_tr_') != -1){
					if(index == getIdx($(':hidden[name="select"]').val())){
						return;
					}
				}

				if(index % 2 != 0){
					//奇数行
					row.style.backgroundColor = "#F9F9F9";
				}else{
					//偶数行
					row.style.backgroundColor = "#FFFFFF";
				}

			}

			//数値チェック
<%--			function funcInpCheck(obj){ 2017/05/10 数値チェックで桁数4桁以上をチェックしていた不具合を修正 --%>
			function funcInpCheck(obj, length){
				if( obj.value == null || obj.value == "" ){
					return;
				}
				if( func_CkNum(obj.value, length, 0, 0, 0, 1, 0) != 0 ){
					alert("数値を入力してください。");
					var objJquery = $(obj);
					setTimeout(function(){
						objJquery.focus();
						obj.value = "";
					}, 1);
				}
			}


			// 建物一覧選択
			function funcBuildingListClick(obj, selSeq){

				// 元々選択されていたSeq
				var oldSelSeq = $(':hidden[name="select"]').val();
				if(oldSelSeq != ''){
					// 選択クリア
					$('#buirding_tr_' + oldSelSeq).css('background-color', '#FFFFFF');
					// 地図表示の場合
					if($(':hidden[name="mapFlg"]').val() == '1'){
						// マーカーの吹き出しを閉じる＆色を変更
						infoWindows[oldSelSeq-1].close();
						defInfoWindowOnclick(oldSelSeq-1, 1);
					}
				}

				// 新しい選択行設定
				$(':hidden[name="select"]').val(selSeq);

				// 選択行の色付け
				$('#buirding_tr_' + selSeq).css('background-color', '#E0FFFF');

				// 地図表示の場合
				if($(':hidden[name="mapFlg"]').val() == '1'){
					// マーカーの吹き出し＆色設定
					defInfoWindowOnclick(selSeq-1, 2);

					// 中心点変更
					map_latLong(selSeq-1);
				}
				// 建物詳細変更
				funcBuildingName(selSeq);
			}

			<%-- 2017/04/12 システム改善17A_No7 (NPC)saito Add(s) --%>
			//建物一覧全チェックON/OFF処理
			function changeChkAllBuilding() {
				if ($(':checkbox[name="chkAllBuilding"]')) {
					var chkAllBuilding = $(':checkbox[name="chkAllBuilding"]').prop("checked");
					var listSize = ${buildingList.size()};
					for(i = 0; i < listSize; i++) {
						if (chkAllBuilding) {
							document.getElementsByName("buildingList["+ i + "].deleteFlg")[0].checked = true;
						} else {
							document.getElementsByName("buildingList["+ i + "].deleteFlg")[0].checked = false;
						}
					}
				}
			}

			//建物一覧の対象チェックボックス押下処理
			function funcChangeDeleteFlg(obj) {
				if (obj.checked == false) {
					document.getElementsByName("chkAllBuilding")[0].checked = false;
				}
			}
			<%-- 2017/04/12 システム改善17A_No7 (NPC)saito Add(e) --%>

			//----------------------------------------------------
			// グーグルマップ関係 2016/10/21 Add
			//----------------------------------------------------

			// 地図を表示
			function initializeMap() {
				// 地図非表示なら何もしない
				if($(':hidden[name="mapFlg"]').val() != '1'){
					return;
				}

				var op={
					zoom:15,
					mapTypeId:google.maps.MapTypeId.ROADMAP,
					scaleControl:true
				};
				map = new google.maps.Map(document.getElementById("map_canvas"),op);
				// マーカー設定
				putMaker();
				// 2017/09/27 システム改善17A_No42 Del putCircle(); // 2017/08/17 Add
			}

			// 取得した情報をマップ上に複数のマーカーを追加
			function putMaker(){

				// 検索件数
				var totalCnt = 0;
				if($(':hidden[name="addTotalCount"]').val() != 0){
					totalCnt = Number($(':hidden[name="addTotalCount"]').val());
				}
				console.log('totalCnt===' + totalCnt);
				if(totalCnt == 0){
					return;
				}

				// 選択中のSEQ
				var selSeq = $(':hidden[name="select"]').val();
				console.log('selSeq===' + selSeq);

				// 検索件数分LOOP
				for(var idx = 0; idx < totalCnt; idx ++){

					// マップリスト情報
					var seq	= $(':hidden[name="mapList[' + idx + '].seq"]').val();
					var buildingId	= $(':hidden[name="mapList[' + idx + '].buildingId"]').val();
					var content		= $(':hidden[name="mapList[' + idx + '].buildingName"]').val();
					var latitude	= $(':hidden[name="mapList[' + idx + '].latitude"]').val();
					var longitude	= $(':hidden[name="mapList[' + idx + '].longitude"]').val();
					var pageCount	= $(':hidden[name="mapList[' + idx + '].pageCount"]').val();

					// 選択しているシーケンスを取得
					if(selSeq == seq){
						// 緯度経度設定
						var obj = {
							position: new google.maps.LatLng(latitude, longitude), //マーカーを表示させる座標
							map     : map, //マーカーを表示させる地図
							icon    : "../img/blue-dot.png",
							zIndex  : 1031
						};
					}else{
						// 緯度経度設定
						var obj = {
							position: new google.maps.LatLng(latitude, longitude), //マーカーを表示させる座標
							map: map, //マーカーを表示させる地図
							icon: "../img/red-dot.png"
						};
					}

					// マーカー設定
					var thisMaker = new google.maps.Marker(obj);
					marker.push(thisMaker);
					var infoWindowOption = {
							content: content
						};
					var infoWin = new google.maps.InfoWindow(infoWindowOption);
					infoWindows.push(infoWin);
					defInfoWindows(thisMaker, infoWin, selSeq, seq);

					// クリックイベント（マーカー情報、シーケンス、建物ID、ページ数）
					onMarkerClick(thisMaker, seq, pageCount);
				}

				// 初期設定
				initBuilding(selSeq - 1);

			}

			// 建物選択
			function initBuilding(idx) {

				// 中心点変更
				map_latLong(idx);

				// マーカーの吹き出し制御
				map_initClick(idx);
			}

			// マーカーの吹き出し制御
			function map_initClick(idx) {

				// 全ての建物のウィンドウを閉じる。
				for (var i = 0; i < marker.length; i++){
					google.maps.event.trigger(marker[i], "mouseout");
				}
				// 選択した建物のウィンドウだけ開く。
				google.maps.event.trigger(marker[idx], "mouseover");
			}

			// 吹き出し表示
			function defInfoWindows(_marker, _infoWindows, selSeq, seq) {
				if(seq != selSeq){
					google.maps.event.addListener(_marker, 'mouseover' , function() {
						// 情報ウィンドウを配置する
						_infoWindows.open(map, _marker);
					});
					// マウスが離れたとき、吹き出しを消す。
					google.maps.event.addListener(_marker, 'mouseout' , function() {
						_infoWindows.close();
					});
				}else{
					google.maps.event.addListener(_marker, 'mouseover' , function() {
						// 情報ウィンドウを配置する
						_infoWindows.open(map, _marker);
					});
					google.maps.event.addListener(_marker, 'mouseout' , function() {
						_infoWindows.open(map, _marker);
					});
				}
			}

			// クリックイベント（マーカー情報、シーケンス、ページ数）
			function onMarkerClick(_marker, seq, page){
				google.maps.event.addListener(_marker, 'click'
					,function(){
						markerBuilding(seq, page);
					}
				);
			}

			// マーカーを削除
			function removerMakers() {
				for (var i=0; i<marker.length; i++) {
					marker[i].setMap(null);
				}
				marker = new Array();
			}

			// マーカー押下
			function markerBuilding(seq, page) {

				var f = document.getElementById("addTargetListForm");

				// 選択した建物が現在ページの一覧にない場合
				if(f.addCurrentPage.value != page){
					f.select.value = seq;
					func_paging(page);
					return;
				}

				// 建物一覧選択時と同様の処理を実行
				funcBuildingListClick(document.getElementById("buirding_tr_" + seq), seq);

			}

			// GoogleMap表示領域変更
			// 大きく
			function funcMapUp(){
				$("#map-up-div").hide();
				$("#map-down-div").show();
				$("#buildingData").hide();
				$("#mapArea").removeClass("col-xs-7");
				$("#mapArea").addClass("col-xs-12");
				google.maps.event.trigger(map,'resize');
			}
			// 小さく
			function funcMapDown(){
				$("#map-up-div").show();
				$("#map-down-div").hide();
				$("#buildingData").show();
				$("#mapArea").removeClass("col-xs-12");
				$("#mapArea").addClass("col-xs-7");
				google.maps.event.trigger(map,'resize');
			};

			// SEQから建物一覧のIndex取得
			function getIdx(seq){
				// 1ページ当たりの表示件数
				var pageMax = "<bean:message key='COUNT_PAGE' />";

				// SEQから建物一覧のIndex取得
				var idx = (seq-1)%pageMax;

				return idx;
			}


			// 中心点変更
			function map_latLong(idx) {

				var latitude = 0;		// 緯度
				var longitude = 0;		// 経度

				latitude	= $(':hidden[name="mapList[' + idx + '].latitude"]').val();
				longitude	= $(':hidden[name="mapList[' + idx + '].longitude"]').val();

				//中心点設定
				map.setCenter(new google.maps.LatLng(latitude, longitude));
			}

			// 吹き出し表示
			function defInfoWindowOnclick(idx, number) {
				<%-- 2017/09/27 17A_No42 Add Start --%>
				var ido = parseFloat($(':hidden[name="ido"]').val());
				var keido = parseFloat($(':hidden[name="keido"]').val());
				var latitude= parseFloat($(':hidden[name="mapList[' + idx + '].latitude"]').val());
				var longitude= parseFloat($(':hidden[name="mapList[' + idx + '].longitude"]').val());
				if((ido===latitude) && (keido===longitude)){
					// 前回選択したマーカー
					if(number == 1){
						google.maps.event.addListener(marker[idx], 'mouseover' , function() {infoWindows[idx].open(map, marker[idx]);});
						google.maps.event.addListener(marker[idx], 'mouseout' , function() {infoWindows[idx].close();});
						//画像の深度のみ変更
						marker[idx].setZIndex(1);

					// 今回選択したマーカー
					}else{
						google.maps.event.addListener(marker[idx], 'mouseover' , function() {infoWindows[idx].open(map, marker[idx]);});
						google.maps.event.addListener(marker[idx], 'mouseout' , function() {infoWindows[idx].open(map, marker[idx]);});
						google.maps.event.trigger(marker[idx], "mouseover");
						//画像の深度のみ変更
						marker[idx].setZIndex(500);
					}
				} else {
					<%-- 2017/09/27 17A_No42 Add End --%>
					// 前回選択したマーカー
					if(number == 1){
						google.maps.event.addListener(marker[idx], 'mouseover' , function() {
							// 情報ウィンドウを配置する
							infoWindows[idx].open(map, marker[idx]);
						});
						// マウスが離れたとき、吹き出しを消す。
						google.maps.event.addListener(marker[idx], 'mouseout' , function() {
							infoWindows[idx].close();
						});

						//画像変更
						marker[idx].setIcon("../img/red-dot.png");
						marker[idx].setZIndex(1);
					// 今回選択したマーカー
					}else{
						google.maps.event.addListener(marker[idx], 'mouseover' , function() {
							// 情報ウィンドウを配置する
							infoWindows[idx].open(map, marker[idx]);
						});
						google.maps.event.addListener(marker[idx], 'mouseout' , function() {
							// 情報ウィンドウを配置する
							infoWindows[idx].open(map, marker[idx]);
						});

						//ウィンドウを表示させる
						google.maps.event.trigger(marker[idx], "mouseover");

						//画像変更
						marker[idx].setIcon("../img/blue-dot.png");
						marker[idx].setZIndex(500);
					}
				}<%-- 2017/09/27 17A_No42 Add --%>
			}

			// 拠点からの距離(円) 2017/08/17 Add
			function putCircle(){
				var ido = parseFloat($(':hidden[name="ido"]').val());
				var keido = parseFloat($(':hidden[name="keido"]').val());
				if((ido == 0) && (keido == 0)) {
					return;
				}
				var hankei = parseFloat($("#range").val()) * 1000;
				var opt = new google.maps.Circle({
						map: map,
						strokeColor: '#FF0000',
						fillOpacity: 0.0,
						center: new google.maps.LatLng(ido,keido),
						radius: hankei
					});

				var mapSeq = -1; // 2017/09/25 システム改善17A_No42 Add
				var makerFlg = false;
				var totalCnt = 0;
				if($(':hidden[name="addTotalCount"]').val() != 0){
					totalCnt = Number($(':hidden[name="addTotalCount"]').val());
				}
				if (totalCnt > 0) {
					// 検索件数分LOOP
					for(var idx = 0; idx < totalCnt; idx ++){
						// マップリスト情報
						var latitude	= parseFloat($(':hidden[name="mapList[' + idx + '].latitude"]').val());
						var longitude	= parseFloat($(':hidden[name="mapList[' + idx + '].longitude"]').val());
						if ((latitude == ido) && (longitude == keido)) {
							mapSeq = idx; // 2017/09/25 システム改善17A_No42 Add
							makerFlg = true;
							break;
						}
					}
				}
				if (! makerFlg){
					var obj = {
						position: new google.maps.LatLng(ido, keido), //マーカーを表示させる座標
						map: map, //マーカーを表示させる地図
						icon: "../img/yellow-dot.png" // 2017/09/27 17A_No42 Chg icon: "../img/red-dot.png"
					};
					// マーカー設定
					var thisMaker = new google.maps.Marker(obj);
					marker.push(thisMaker);

					// 2017/09/27 システム改善17A_No42 Add<S>
					var addr = $(':input[name="point"]').val();
					var infoWindowOption = {
						content: addr
					};
					var infoWin = new google.maps.InfoWindow(infoWindowOption);
					infoWindows.push(infoWin);
					google.maps.event.addListener(thisMaker, 'mouseover' , function() {
						infoWin.open(map, thisMaker);
					});
					google.maps.event.addListener(thisMaker, 'mouseout' , function() {
						infoWin.close();
					});
					google.maps.event.addListener(thisMaker, 'click' , function(){
						map.setCenter(new google.maps.LatLng(ido, keido));
					});
				} else {
					marker[mapSeq].setIcon("../img/yellow-dot.png");
					// 2017/09/27 システム改善17A_No42 Add<E>
				}
				// 2017/09/27 システム改善17A_No42 Add<S>
				// 地図の縮尺を変更
				if ($("#range").val() === "5"){
					map.setZoom(13);
				}
				if ($("#range").val() === "10"){
					map.setZoom(12);
				}
				if ($("#range").val() === "50"){
					map.setZoom(10);
				}
				// 指定住所に中心点を移動
				map.setCenter(new google.maps.LatLng(ido, keido));
				// 2017/09/27 システム改善17A_No42 Add<E>
			}
			//----------------------------------------------------
			// 建物詳細関係
			//----------------------------------------------------

			// 建物詳細一覧変更
			function funcBuildingName(seq){

				// SEQから建物一覧のIndex取得
				var idx = getIdx(seq);


				// ビル名
				$('#infoName').text($(':hidden[name="buildingList[' + idx + '].buildingName"]').val());
				// 住所
				$('#infoAddress').text($(':hidden[name="buildingList[' + idx + '].address"]').val());
				// 完成時期
				$('#infoDate').text($(':hidden[name="buildingList[' + idx + '].completionDate"]').val());
				// 施主
				$('#infoOwner').text($(':hidden[name="buildingList[' + idx + '].owner"]').val());
				// 2016/08/29 項目追加
				// A/O
				$('#infoAO').text($(':hidden[name="buildingList[' + idx + '].AO"]').val());
				// G/C
				$('#infoGC').text($(':hidden[name="buildingList[' + idx + '].GC"]').val());
				// S/C
				$('#infoSC').text($(':hidden[name="buildingList[' + idx + '].SC"]').val());
				// 管理会社
				$('#infoCompany').text($(':hidden[name="buildingList[' + idx + '].managementCompany"]').val());

				// 昇降機
				if($(':hidden[name="buildingList[' + idx + '].elevator"]').val() != null && $(':hidden[name="buildingList[' + idx + '].elevator"]').val() != ""){
					text = $(':hidden[name="buildingList[' + idx + '].elevator"]').val();
					$('#infoFrontElevator').text(funcTextSliceFront(text));
					$('#infoBackElevator').text(funcTextSliceBack(text));
				}

				// 電源
				if($(':hidden[name="buildingList[' + idx + '].powerSupply"]').val() != null && $(':hidden[name="buildingList[' + idx + '].powerSupply"]').val() != ""){
					text = $(':hidden[name="buildingList[' + idx + '].powerSupply"]').val();
					$('#infoFrontPower').text(funcTextSliceFront(text));
					$('#infoBackPower').text(funcTextSliceBack(text));
				}
				// 空調
				if($(':hidden[name="buildingList[' + idx + '].airConditioning"]').val() != null && $(':hidden[name="buildingList[' + idx + '].airConditioning"]').val() != ""){
					text = $(':hidden[name="buildingList[' + idx + '].airConditioning"]').val();
					$('#infoFrontAir').text(funcTextSliceFront(text));
					$('#infoBackAir').text(funcTextSliceBack(text));
				}
				// 照明制御
				if($(':hidden[name="buildingList[' + idx + '].illumination"]').val() != null && $(':hidden[name="buildingList[' + idx + '].illumination"]').val() != ""){
					text = $(':hidden[name="buildingList[' + idx + '].illumination"]').val();
					$('#infoFrontIllumi').text(funcTextSliceFront(text));
					$('#infoBackIllumi').text(funcTextSliceBack(text));
				}
				// EMS 2017/08/17 Add
				if($(':hidden[name="buildingList[' + idx + '].ems"]').val() != null && $(':hidden[name="buildingList[' + idx + '].ems"]').val() != ""){
					text = $(':hidden[name="buildingList[' + idx + '].ems"]').val();
					$('#infoFrontEms').text(funcTextSliceFront(text));
					$('#infoBackEms').text(funcTextSliceBack(text));
				}
				// その他設備
				if($(':hidden[name="buildingList[' + idx + '].other"]').val() != null && $(':hidden[name="buildingList[' + idx + '].other"]').val() != ""){
					text = $(':hidden[name="buildingList[' + idx + '].other"]').val();
					$('#infoFrontOther').text(funcTextSliceFront(text));
					$('#infoBackOther').text(funcTextSliceBack(text));
				}

				// その他付帯情報
				$('#infoSupple').text($(':hidden[name="buildingList[' + idx + '].supplementaryInfo"]').val());
				// テナント
				if($(':hidden[name="buildingList[' + idx + '].tenantFlg"]').val() != null && $(':hidden[name="buildingList[' + idx + '].tenantFlg"]').val() != ""){
					text = $(':hidden[name="buildingList[' + idx + '].tenantFlg"]').val();
					switch (text){
					case 'T' :
						tenantFlg = "テナント有";
						$('#infoTenantFlg').text("");
						var buildingId = $(':hidden[name="buildingList[' + idx + '].buildingId"]').val();
						$('#infoTenantFlg').append("<a href ='javascript:func_toTenant(\""+ buildingId +"\")'>" + tenantFlg + "</a>");
						break;
					case 'F' :
						tenantFlg = "テナント無";
								$('#infoTenantFlg').text(tenantFlg);
						break;
					default :
						break;
					}
				}else{
					$('#infoTenantFlg').text("テナント無");
				}

				// 昇降機保守契約先
				$('#infoElevatorMainte').text($(':hidden[name="buildingList[' + idx + '].elevatorMainte"]').val());
				// 電源保守契約先
//				$('#infoPowerMainte').text($(':hidden[name="buildingList[' + idx + '].powerMainte"]').val());
				$('#infoPowerMainte').text($(':hidden[name="buildingList[' + idx + '].powerSupplyMainte"]').val());
				// 空調保守契約先
//				$('#infoAirMainte').text($(':hidden[name="buildingList[' + idx + '].airMainte"]').val());
				$('#infoAirMainte').text($(':hidden[name="buildingList[' + idx + '].airConditioningMainte"]').val());
				// 照明制御保守契約先
//				$('#infoIllumiMainte').text($(':hidden[name="buildingList[' + idx + '].illumiMainte"]').val());
				$('#infoIllumiMainte').text($(':hidden[name="buildingList[' + idx + '].illuminationMainte"]').val());
				// EMS保守契約先 2017/08/17 Add
				$('#infoEmsMainte').text($(':hidden[name="buildingList[' + idx + '].emsMainte"]').val());
				// その他保守契約先
				$('#infoOtherMainte').text($(':hidden[name="buildingList[' + idx + '].otherMainte"]').val());
				// 建物用途
				$('#infoBduName').text($(':hidden[name="buildingList[' + idx + '].bduName"]').val());

				// 2016/07/06 (TDS)商材詳細対応追加 Start
				// 建物区分が'03'の時のみ、(TDS)商材詳細部分の詳細を表示できるようにする -> 2017/05/08 '03'以外も表示する
				if($(':hidden[name="buildingList[' + idx + '].commodityFlg"]').val() != null && $(':hidden[name="buildingList[' + idx + '].commodityFlg"]').val() != ""){
					// TDS商材
					text = $(':hidden[name="buildingList[' + idx + '].commodityFlg"]').val();
					switch (text){
						case 'T' :
							commodityFlg = "詳細有";
							$('#infoCommodityFlg').text("");
							$('#infoCommodityFlg').append("<a href ='javascript:func_toChildCommodityDetail(" + idx + ");'>" + commodityFlg + "</a>");
							break;
						case 'F' :
							commodityFlg = "詳細無";
									$('#infoCommodityFlg').text(commodityFlg);
							break;
						default :
							break;
					}
				}else{
					$('#infoCommodityFlg').text("詳細無");
				}
<%-- 2017/05/08 商材詳細子画面表示に変更 Start
				if ($(':hidden[name="buildingList[' + idx + '].buildingKbn"]').val() == '03') {
					// 2016/08/09 (TDS)商材詳細子画面化につき変更
					if($(':hidden[name="buildingList[' + idx + '].commodityFlg"]').val() =='T') {
						// (TDS)商材詳細部分の詳細有(+)を表示
						$('#detailLinkShow').show();
						// (TDS)商材詳細部分の詳細有(-)、詳細無、詳細表示部分を非表示
						$('#detailLinkHide').hide();
						$('#detailLinkNone').hide();
						$('#detailArea').hide();
						// 取得した詳細パラメータを各対応項目に表示
						// 特高
						$('#infoExhighVoltage').text($(':hidden[name="buildingList[' + idx + '].pcdExhighVoltage"]').val());
						// 高圧
						$('#infoHighPressure').text($(':hidden[name="buildingList[' + idx + '].pcdHighPressure"]').val());
						// 低圧
						$('#infoLowPressure').text($(':hidden[name="buildingList[' + idx + '].pcdLowPressure"]').val());
						// モータ
						$('#infoMotor').text($(':hidden[name="buildingList[' + idx + '].pcdMotor"]').val());
						// 発電機
						$('#infoPrivatePowerGeneration').text($(':hidden[name="buildingList[' + idx + '].pcdPrivatePowerGeneration"]').val());
						// 中央監視
						$('#infoCentralMonitoring').text($(':hidden[name="buildingList[' + idx + '].pcdCentralMonitoring"]').val());
						// 計装
						$('#infoInstrumentation').text($(':hidden[name="buildingList[' + idx + '].pcdInstrumentation"]').val());
						// ﾃﾚﾒｰﾀ
						$('#infoTelemetry').text($(':hidden[name="buildingList[' + idx + '].pcdTelemetry"]').val());
						// 水質計器
						$('#infoWaterQualityMeter').text($(':hidden[name="buildingList[' + idx + '].pcdWaterQualityMeter"]').val());
						// ﾘﾌﾄ･ﾛｰﾌﾟｳｪｲ
						$('#infoLiftRopeway').text($(':hidden[name="buildingList[' + idx + '].pcdLiftRopeway"]').val());
						// 汚泥乾燥機（車）
						$('#infoSludgeDryingMachine').text($(':hidden[name="buildingList[' + idx + '].pcdSludgeDryingMachine"]').val());
						// 太陽光発電
						$('#infoSolarPower').text($(':hidden[name="buildingList[' + idx + '].pcdSolarPower"]').val());
						// UPS
						$('#infoUps').text($(':hidden[name="buildingList[' + idx + '].pcdUps"]').val());
						// ドライブ
						$('#infoDrive').text($(':hidden[name="buildingList[' + idx + '].pcdDrive"]').val());
						// その他
						$('#infoOther').text($(':hidden[name="buildingList[' + idx + '].pcdOther"]').val());
					} else {
						// (TDS)商材詳細部分の詳細無を表示
						$('#detailLinkNone').show();
						// (TDS)商材詳細部分の詳細有(+)、詳細有(-)、詳細表示部分を非表示、
						$('#detailLinkShow').hide();
						$('#detailLinkHide').hide();
						$('#detailArea').hide();
					}
				} else {
					// (TDS)商材詳細部分の詳細無を表示
					$('#detailLinkNone').show();
					// (TDS)商材詳細部分の詳細有(+)、詳細有(-)、詳細表示部分を非表示、
					$('#detailLinkShow').hide();
					$('#detailLinkHide').hide();
					$('#detailArea').hide();
				}
 2017/05/08 商材詳細子画面表示に変更 End --%>
			}

			/**
			 * 商材詳細画面(表示モード)表示 2017/05/08 Add
			 */
			function func_toChildCommodityDetail(idx){
				var buildingId = $(':hidden[name="buildingList['+idx+'].buildingId"]').val();
				var commoditySeq = "";
				var listIndex = "";
				var detailList = "";
				var displayType = "F";
				if(idx) {
					listIndex = idx;
				}
				var url = "";
				url = "<%=request.getContextPath()%>"
					+ "/childCommodityDetail/index?buildingId="
					+ buildingId + "&commoditySeq=" + commoditySeq + "&listIndex=" + listIndex + "&detailList=" + detailList + "&displayType=" + displayType;
				createWin = window.open(url,"childCommodityDetail","width=600,height=400,menubar=no,toolbar=no,resizable=yes");

				$.blockUI({
					message: null,
					baseZ: 9999
				});
			}

			function funcTextSliceFront(text){

				var front = "";

				switch (text.slice(0,1)){
				case '1' :
					//front = "納入有"; 2016/07/05 Mod
					front = "○";
					break;
				case '2' :
					front = "△";
					break;
				case '3' :	//2017/04/12 Add 他社と情報無しを分ける
					front = "×";
					break;
				default :
					//front = "納入無"; 2016/07/05 Mod
					//front = "×";2017/04/12 Mod
					front = "－";	//2017/04/12 Mod
					break;
				}

				return front;
			}

			function funcTextSliceBack(text){

				var back = "";

				switch (text.slice(1,2)){
				case '1' :
					//back = "保守有"; 2016/07/05 Mod
					back = "○";
					break;
				case '2' :
					back = "△";
					break;
				case '3' :	//2017/04/12 Add 他社と情報無しを分ける
					back = "×";
					break;
				default :
					//back = "保守無"; 2016/07/05 Mod
					//back = "×"; 2017/04/12 Mod
					back = "－";	//2017/04/12 Mod
					break;
				}

				return back;
			}

			// 商材詳細情報表示制御 2016/07/06 Add
			$(document).ready(function(){
				$('#detailLinkHide').hide();
				$('#detailLinkNone').hide();
				$('#detailArea').hide();
				/*
				//子画面監視用
				$(window).on("beforeunload",function(e){
					if(createWin != null) {
						createWin.close();
					}
				});
				*/
			});

			$(function() {
				$('#detailLinkShow').click(function(){
					$('#detailLinkHide').show();
					$('#detailLinkShow').hide();
					$('#detailArea').show(100);
				});
				$('#detailLinkHide').click(function(){
					$('#detailLinkShow').show();
					$('#detailLinkHide').hide();
					$('#detailArea').hide(100);
				});
			});
			/**
			 * テナント有子画面表示
			 */
			function func_toTenant(buildingId){
				var url = "";
				url = "<%=request.getContextPath()%>" + "/tenant/index?buildingId=" + buildingId;
				window.open(url,"tenant","width=800,height=400,menubar=no,toolbar=no,resizable=yes");

			}

			<%-- 2017/04/12 システム改善17A_No2 (NPC)saito Add(s) --%>
			//ユーザ選択画面表示
			function func_toUserSelect(){
				var url = "";
				var screenId = "AddTargetList";	//呼元画面によって処理が異なる

				url = "/ecrm" + "/userSelect/index?screenId=" + screenId;
				createWin = window.open(url,"UserSelect","width=800,height=500,menubar=no,toolbar=no,resizable=yes");
					$.blockUI({
					message: null,
					baseZ: 9999
				});
			}
			<%-- 2017/04/12 システム改善17A_No2 (NPC)saito Add(e) --%>

			<%-- 2017/09/15 絞り込み条件 変更 tshimizu Add(s)--%>
			function Refiners(){
				var f = document.getElementById("addTargetListForm");
				f.targetRef.value = 1; // 画面再表示後用 2016/09/07 Add
				// ターゲットリスト（作成者、対応開始日、対応終了日、詳細）変更フラグ
				var changeTargetList = $(':hidden[name="changeFlgTargetList"]').val();
				// 登録済建物一覧変更フラグ
				var changeTargetUp   = $(':hidden[name="changeFlgTargetUp"]').val();

				if(changeTargetList == "true"
					||changeTargetUp == "true"
				){
		            ErrorDialog.show("変更中のデータがあります。\n先に更新を行ってください。");
				} else {
					f.action = "${f:url('/addTargetList/searchTarget')}";
					f.submit();
				}
			}
			<%-- 2017/09/15 絞り込み条件 変更 tshimizu Add(e)--%>

			<%-- 2017/04/17 システム改善17A_No5 (NPC)saito Add(s)
			// 脈ソートボタン名を昇順降順で切り替える
			function funcBtnHopeFlgSort() {
				if ($(':hidden[name="hopeFlgSort"]').val() == "DESC") {
					document.getElementById("btnHopeFlgSort").value = "脈 ▲";
				} else {
					document.getElementById("btnHopeFlgSort").value = "脈 ▼";
				}
			}
			 2017/04/17 システム改善17A_No5 (NPC)saito Add(e) --%>

			 <%--2017/10/12 成果物一覧画面製造 tshimizu Add(s) --%>
			//成果物一覧画面遷移
			function funcFileMove(tabSeq,buildingId){
				var url = "";
				url = "/ecrm/targetBuildingFile/index?tabSeq=" + tabSeq + "&buildingId=" + buildingId;
				createWin = window.open(url,"buildingFile","width=900px,height=600px,menubar=no,toolbar=no,resizable=yes");<%--2017/10/23 画面サイズ調整 tshimizu Mod--%>
				$.blockUI({
					message: null,
					baseZ: 9000
				});
			}

			function funcUI(){
				$.blockUI({
					message:null,
					baseZ:9000
				});
			}
			<%--2017/10/12 成果物一覧画面製造 tshimizu Add(e) --%>

			<%-- 2017/04/17 システム改善17A_No12 (NPC)masaki Add(s) --%>
			//----------------------------------------------------
			// グーグルマップ関係 2017/04/17 Add
			//----------------------------------------------------
			// 地図を表示
			function initializeMapOpen() {
				var op={
					zoom:15,
					mapTypeId:google.maps.MapTypeId.ROADMAP,
					scaleControl:true
				};
				map2 = new google.maps.Map(document.getElementById("map_canvas3"),op);
				// マーカークリア
				removerMakersOpen();
				// マーカー設定
				putMakerOpen();
				$.unblockUI();// 2017/04/27 please wait解除
			}

			// 取得した情報をマップ上に複数のマーカーを追加
			function putMakerOpen(){

				var idRows = Number(${mapListSize});	// マップリストの件数
				var seq = 1;
				var content = "";		// 建物名
				var latitude = 0;		// 緯度
				var longitude = 0;		// 経度
				var pageCount = 0;		// 現在のページ数
				var selSeq = "";		// 選択している建物のSEQ
				selSeq = $(':hidden[name="select_2"]').val();
				var selId = $(':hidden[name="buildingIdTarget"]').val();
				if(selId == ""){
					selId = $(':hidden[name="buildingListTarget[0].buildingId"]').val();
				}
//alert("idRows-->"+idRows);
//alert("selId-->"+selId);
//alert("selSeq-->"+selSeq);
				// マップリストの件数分マーカーを立てる
				for(var i = 1; i <= idRows; i++){
					seq			= $(':hidden[name="mapListTarget[' + (i - 1) + '].seq"]').val();
					buildingId	= $(':hidden[name="mapListTarget[' + (i - 1) + '].buildingId"]').val();
					content		= $(':hidden[name="mapListTarget[' + (i - 1) + '].buildingName"]').val();
					latitude	= $(':hidden[name="mapListTarget[' + (i - 1) + '].latitude"]').val();
					longitude	= $(':hidden[name="mapListTarget[' + (i - 1) + '].longitude"]').val();
					pageCount	= $(':hidden[name="mapListTarget[' + (i - 1) + '].pageCount"]').val();

					if(buildingId == ""){
						break;
					}

					// １件目若しくは選択している建物のシーケンスを取得
					if(selSeq == "" && selId == buildingId){
						selSeq = i;

						// 緯度経度設定
						var obj = {
							position: new google.maps.LatLng(latitude, longitude), //マーカーを表示させる座標
							map     : map2, //マーカーを表示させる地図
							icon    : "../img/blue-dot.png",
							zIndex  : 1031
						};
					}else{
						// 緯度経度設定
						var obj = {
							position: new google.maps.LatLng(latitude, longitude), //マーカーを表示させる座標
							map: map2, //マーカーを表示させる地図
							icon: "../img/red-dot.png"
						};

					}

					// 緯度経度がnullの場合、0.0を設定
					if(latitude == ""){
						latitude = 0.0;
					}
					if(longitude == ""){
						longitude = 0.0;
					}
					var thisMaker2 = new google.maps.Marker(obj);
					marker2.push(thisMaker2);

					// 情報ウィンドウのオプション
					var infoWindowOption = {
						content: content
					};

					var infoWin2 = new google.maps.InfoWindow(infoWindowOption);
					infoWindows2.push(infoWin2);

					defInfoWindows2(thisMaker2, infoWin2, selId, buildingId);

					// クリックイベント（マーカー情報、シーケンス、建物ID、ページ数）
					//onMarkerClick2(thisMaker2, seq, pageCount);
					onMarkerClick2(thisMaker2, seq, selId, pageCount);

					// 選択クリア
					$('#buirding_tr2_' + i).css('background-color', '#FFFFFF');
				}

				if(idRows != "0"){

//alert("selSeq-->"+selSeq);
					//建物選択
					initBuildingOpen(selSeq-1);
				}

				// 新しい選択行設定
				$(':hidden[name="select_2"]').val(selSeq);
				// 選択行の色付け
				var num = selSeq - 1;
				$('#buirding_tr2_' + selSeq).css('background-color', '#E0FFFF');
			}

			// 建物選択
			function initBuildingOpen(idx) {

				// 中心点変更
				map_latLongOpen(idx);

				// マーカーの吹き出し制御
				map_initClickOpen(idx);
			}

			// マーカーの吹き出し制御
			function map_initClickOpen(idx) {

				// 全ての建物のウィンドウを閉じる。
				for (var i = 0; i < marker2.length; i++){
					google.maps.event.trigger(marker2[i], "mouseout");
				}
				// 選択した建物のウィンドウだけ開く。
				google.maps.event.trigger(marker2[idx], "mouseover");
			}

			// 吹き出し表示
			function defInfoWindows2(_marker2, _infoWindows2, selSeq, seq) {
				if(seq != selSeq){
					google.maps.event.addListener(_marker2, 'mouseover' , function() {
						// 情報ウィンドウを配置する
						_infoWindows2.open(map2, _marker2);
					});
					// マウスが離れたとき、吹き出しを消す。
					google.maps.event.addListener(_marker2, 'mouseout' , function() {
						_infoWindows2.close();
					});
				}else{
					google.maps.event.addListener(_marker2, 'mouseover' , function() {
						// 情報ウィンドウを配置する
						_infoWindows2.open(map2, _marker2);
					});
					google.maps.event.addListener(_marker2, 'mouseout' , function() {
						_infoWindows2.open(map2, _marker2);
					});
				}
			}

			// クリックイベント（マーカー情報、シーケンス、ページ数）
			function onMarkerClick2(_marker2, seq, buildingId, page){
				google.maps.event.addListener(_marker2, 'click'
					,function(){
						markerBuilding2(seq, buildingId, page);
					}
				);
			}

			// マーカーを削除
			function removerMakersOpen() {
				for (var i=0; i<marker2.length; i++) {
					marker2[i].setMap(null);
				}
				marker2 = new Array();
				for (var i=0; i<infoWindows2.length; i++) {
					infoWindows2[i].setMap(null);
				}
				infoWindows2 = new Array();
			}

			// マーカー押下
			function markerBuilding2(seq, buildingId, page) {

				var f = document.getElementById("addTargetListForm");

//var bbb = $(':hidden[name="targetCurrentPage"]').val();
//alert("page-->"+page);
//alert("targetCurrentPage-->"+bbb);
				// 選択した建物が現在ページの一覧にない場合
/*
				if(f.targetCurrentPage.value != page){
					f.select_2.value = seq;
					func_pagingTarget(page);
					return;
				}
*/
				// 登録済建物一覧選択時と同様の処理を実行
				funcBuildingListClick_2(document.getElementById("buirding_tr2_" + seq), seq, buildingId);

			}


			// GoogleMap表示領域変更
			// 大きく
/*
			function funcMapClose(){
				$("#map-close-div").hide();
				$("#map-open-div").show();
				$("#mapArea3").removeClass("col-xs-7");
				$("#mapArea3").addClass("col-xs-12");
				google.maps.event.trigger(map2,'resize');
			}
			// 小さく
			function funcMapDown(){
				$("#map-up-div").show();
				$("#map-down-div").hide();
				$("#mapArea3").removeClass("col-xs-12");
				$("#mapArea3").addClass("col-xs-7");
				google.maps.event.trigger(map2,'resize');
			};
*/
			// SEQから建物一覧のIndex取得
//			function getIdx(seq){
//				// 1ページ当たりの表示件数
//				var pageMax = "<bean:message key='COUNT_PAGE' />";
//
//				// SEQから建物一覧のIndex取得
//				var idx = (seq-1)%pageMax;
//
//				return idx;
//			}

			// 中心点変更
			function map_latLongOpen(idx) {

				var latitude = 0;		// 緯度
				var longitude = 0;		// 経度

				latitude	= $(':hidden[name="mapListTarget[' + idx + '].latitude"]').val();
				longitude	= $(':hidden[name="mapListTarget[' + idx + '].longitude"]').val();

				//中心点設定
				map2.setCenter(new google.maps.LatLng(latitude, longitude));
			}

			// 吹き出し表示
			function defInfoWindowOnclickOpen(idx, number) {
				// 前回選択したマーカー
				if(number == 1){
					google.maps.event.addListener(marker2[idx], 'mouseover' , function() {
						// 情報ウィンドウを配置する
						infoWindows2[idx].open(map2, marker2[idx]);
					});
					// マウスが離れたとき、吹き出しを消す。
					google.maps.event.addListener(marker2[idx], 'mouseout' , function() {
						infoWindows2[idx].close();
					});

					//画像変更
					marker2[idx].setIcon("../img/red-dot.png");
					marker2[idx].setZIndex(1);
				// 今回選択したマーカー
				}else{
					google.maps.event.addListener(marker2[idx], 'mouseover' , function() {
						// 情報ウィンドウを配置する
						infoWindows2[idx].open(map2, marker2[idx]);
					});
					google.maps.event.addListener(marker2[idx], 'mouseout' , function() {
						// 情報ウィンドウを配置する
						infoWindows2[idx].open(map2, marker2[idx]);
					});

					//ウィンドウを表示させる
					google.maps.event.trigger(marker2[idx], "mouseover");

					//画像変更
					marker2[idx].setIcon("../img/blue-dot.png");
					marker2[idx].setZIndex(500);
				}
			}

			// 登録済建物一覧選択（※建物一覧の選択処理はないためコメントアウト、地図のマーカー選択処理のみ残している）
			function funcBuildingListClick_2(obj, selSeq, selBuildingId){

				var f = document.getElementById("addTargetListForm");
				f.buildingIdTarget.value = selBuildingId;	// 建物ID

				// 元々選択されていたSeq
				var oldSelSeq = $(':hidden[name="select_2"]').val();
				if(oldSelSeq == ''){
					oldSelSeq = 1;
				}

//var aaa = $(':hidden[name="mapFlg_2"]').val();
//alert("oldSelSeq--"+oldSelSeq);
//alert("selSeq--"+selSeq);
//alert("mapFlg-->"+aaa);

				// 地図表示の場合
				if($(':hidden[name="mapFlg_2"]').val() == '1'){

					// 選択クリア
					$('#buirding_tr2_' + oldSelSeq).css('background-color', '#FFFFFF');
						// マーカーの吹き出しを閉じる＆色を変更
						infoWindows2[oldSelSeq-1].close();
						defInfoWindowOnclickOpen(oldSelSeq-1, 1);

					// 新しい選択行設定
					$(':hidden[name="select_2"]').val(selSeq);

					// 選択行の色付け
					$('#buirding_tr2_' + selSeq).css('background-color', '#E0FFFF');

					// マーカーの吹き出し＆色設定
					defInfoWindowOnclickOpen(selSeq-1, 2);

					// 中心点変更
					map_latLongOpen(selSeq-1);
				}
				// 建物詳細変更
//				funcBuildingName(selSeq);
			}

			// 建物一覧マウスオーバー
			function funcColorOver_2(row,index){

				// 選択行は無視(建物一覧の場合のみ)
				if(row.id.indexOf('buirding_tr2_') != -1){
					if(index == getIdx($(':hidden[name="select_2"]').val())){
						return;
					}
				}

				row.style.backgroundColor = "#FFA07A";
			}

			// 建物一覧マウスアウト
			function funcColorOut_2(row, index){

				// 選択行は無視(建物一覧の場合のみ)
				if(row.id.indexOf('buirding_tr2_') != -1){
					if(index == getIdx($(':hidden[name="select_2"]').val())){
						return;
					}
				}

				if(index % 2 != 0){
					//奇数行
					row.style.backgroundColor = "#F9F9F9";
				}else{
					//偶数行
					row.style.backgroundColor = "#FFFFFF";
				}

			}
			//----------------------------------------------------
			// 地図の表示非表示 2017/04/17 Add
			//----------------------------------------------------
			$(function() {
				//パネルのアイコン
				//$("#icon-close").hide();
				//開く
				$("#icon-open").click(function(){
// 2017/05/02 saito 地図の表示/非表示処理修正 mod(s)
//					$("#icon-open").show();
//					$("#icon-close").hide();
// 2017/05/02 saito 地図の表示/非表示処理修正 mod(e)
					$("#icon-close").show();
					$("#icon-open").hide();
					$("html,body").animate({scrollTop:$('#accordion2').offset().top-100}, 200);
					$("#table-area3").css('display', 'block');
				});

				//閉じる
				$("#icon-close").click(function(){
					$("#icon-close").hide();
					$("#icon-open").show();
					$("#table-area3").css('display', 'none');
				});
			});
			<%-- 2017/04/17 システム改善17A_No12 (NPC)masaki Add(e) --%>

		</script>
		<c:if test="${ searchOpenFlg == 0 && buildingList.size() > 0}">
			<script type="text/javascript">
				//検索結果有り、詳細検索条件折り畳み
				$(function() {
					$("#table-area").css('visibility', 'visible');
					$("#icon-up").hide();
					$("#icon-down").show();
					//閉じる
					$('#collapse1').collapse('hide');
					var targetOffset = $('#table-area').offset().top;
					var f = document.getElementById("addTargetListForm");
					if (f.targetRef.value != '1') {
						$('html,body').animate({scrollTop: targetOffset}, 1000);
					}
					// 2016/10/24 Add<S>
					$("#table-area1").css('visibility', 'visible');
					$("#map-up-div").show();
					$("#map-down-div").hide();
					// 2016/10/24 Add<E>
				});
			</script>
		</c:if>
		<c:if test="${ searchOpenFlg == 1 && buildingList.size() > 0}">
			<script type="text/javascript">
				//検索結果有り、詳細検索条件開く
				$(function() {
					$("#table-area").css('visibility', 'visible');
					$("#icon-up").show();
					$("#icon-down").hide();
					//開く
					$('#collapse1').collapse('show');
					var targetOffset = $('#table-area').offset().top + 550;
					var f = document.getElementById("addTargetListForm");
					if (f.targetRef.value != '1') {
						$('html,body').animate({scrollTop: targetOffset}, 1000);
					}
					// 2016/10/24 Add<S>
					$("#table-area1").css('visibility', 'visible');
					$("#map-up-div").show();
					$("#map-down-div").hide();
					// 2016/10/24 Add<E>
				});
			</script>
		</c:if>
		<c:if test="${ searchOpenFlg == 0 && buildingList.size() == 0}">
			<script type="text/javascript">
				//検索結果無し、詳細検索条件折りたたみ
				$(function() {
					$("#table-area").css('visibility', 'hidden');
					$("#icon-up").hide();
					$("#icon-down").show();
					//閉じる
					$('#collapse1').collapse('hide');
					// 2016/10/24 Add<S>
					$("#table-area1").css('visibility', 'hidden');
					$("#map-up-div").hide();
					$("#map-down-div").show();
					// 2016/10/24 Add<E>
				});
			</script>
		</c:if>
		<c:if test="${ searchOpenFlg == 1 && buildingList.size() == 0 }">
			<script type="text/javascript">
				//検索結果無し、詳細検索条件開く
				$(function() {
					$("#table-area").css('visibility', 'hidden');
					$("#icon-up").show();
					$("#icon-down").hide();
					//開く
					$('#collapse1').collapse('show');
					// 2016/10/24 Add<S>
					$("#table-area1").css('visibility', 'hidden');
					$("#map-up-div").hide();
					$("#map-down-div").show();
					// 2016/10/24 Add<E>
				});
			</script>
		</c:if>
		<c:if test="${ command == 'delete' }">
			<script type="text/javascript">
				//検索結果無し、詳細検索条件開く
				$(function() {
					$("#table-area").css('visibility', 'hidden');
					$("#icon-up").show();
					$("#icon-down").hide();
					//開く
					$('#collapse1').collapse('show');
				});
			</script>
		</c:if>


<%-- 2017/10/19 17A_No85 Add Start --%>
	<script type="text/javascript">
		// ターゲットリスト関係者選択画面表示
		function func_toRelatedUserSelect(v_tarSeq){
			var url = "";
//2017/10/20 Chg<S>
//				url = "/ecrm" + "/targetRelatedUser/index?tarSeq=" + v_tarSeq + "&hisFlg=" + $('input[name=hisFlg]:checked').val();
			var screenId = "AddTargetList";
			url = "/ecrm" + "/targetRelatedUser/index?tarSeq=" + v_tarSeq + "&hisFlg=F&screenId=" + screenId;
//2017/10/20 Chg<E>
			createWin = window.open(url,"targetRelatedUser","width=1200,height=500,menubar=no,toolbar=no,resizable=yes");
				$.blockUI({
				message: null,
				baseZ: 9000
			});
		}
	</script>
<%-- 2017/10/19 17A_No85 Add End --%>
	</head>
	<body onLoad="funcOnload()">
		<div id="wrapper">
			<!-- Header -->
			<c:import url="/WEB-INF/view/common/header.jsp" />

			<!-- 【タイトル】 -->
			<div id="page-wrapper">
				<div class="row">
					<div class="col-xs-12">
						<h1 class="page-header">ターゲットリスト追加</h1>
						<div class="col-xs-2 col-xs-offset-10 bottun_padding">
							<a href="javascript:func_toPreScreen()" class="btn btn-success btn-block button_header">戻る</a>
						</div>
					</div>
				</div>
				<!-- 【タイトル】 -->
				<s:form target="_self" styleClass="form-horizontal col-xs-12 col-xs-offset-0" method="post" action="/addTargetList/" styleId="addTargetListForm">
				<!-- 【ヘッダー】 -->
					<div class="row">
						<div class="col-xs-12">
							<div class="table-responsive">
								<font color="red">作成者、詳細の内容を修正した場合は、「更新」ボタンを押下してください。</font><%-- 2017/04/12 システム改善17A_No2 (NPC)saito Add --%>
								<table id="data_list" class="table table-striped custom2 cell-border compact" cellspacing="0">
									<thead>
										<tr>
											<th class="text-center">リスト名</th>
											<th class="text-center">作成者</th>
											<th class="text-center" style="min-width:100px!important;">関係者</th><%-- 2017/10/19 17A_No85 Add --%>
											<%-- 2017/08/18 「対応開始日／対応終了日」を「作成日／更新日」に変更 Mod(s) --%>
											<%--
											<th class="text-center">対応開始日</th><!-- 2016/12/19 文言変更 -->
											<th class="text-center">対応終了日</th><!-- 2016/12/19 文言変更 -->
																						--%>
											<th class="text-center">作成日／更新日</th>
											<%-- 2017/08/18 「対応開始日／対応終了日」を「作成日／更新日」に変更 Mod(e) --%>
											<th class="text-center">詳細</th>
										</tr>
									</thead>
									<tbody>
										<tr>
											<%-- 2017/04/12 システム改善17A_No2 (NPC)saito Mod(s) --%>
											<td>${f:h(tarTitle)}</td>
											<td><a href ='javascript:func_toUserSelect(); funcOnChangeTargetList();'><div id="lblTarUserName">${f:h(tarUserName)}</div></a></td>
<%-- 2017/10/19 17A_No85 Add Start --%>
											<td class="text-center">
												<c:if test="${tarRelatedUserFlg == 'T'}">
<%-- 2017/10/20 Chg<S>
													<input type="button" class="btn btn-success btn-xs" value="有" onClick="javascript:func_toRelatedUserSelect('${f:h(tarSeq)}'); funcOnChangeTargetList();">
--%>
													<input type="button" id="related" class="btn btn-success btn-xs" value="有" onClick="javascript:func_toRelatedUserSelect('${f:h(tarSeq)}'); funcOnChangeTargetList();">
<%-- 2017/10/20 Chg<E> --%>
												</c:if>
												<c:if test="${tarRelatedUserFlg != 'T'}">
<%-- 2017/10/20 Chg<S>
													<input type="button" class="btn btn-default btn-xs" value="－" onClick="javascript:func_toRelatedUserSelect('${f:h(tarSeq)}'); funcOnChangeTargetList();">
--%>
													<input type="button" id="related" class="btn btn-default btn-xs" value="－" onClick="javascript:func_toRelatedUserSelect('${f:h(tarSeq)}'); funcOnChangeTargetList();">
<%-- 2017/10/20 Chg<E> --%>
												</c:if>
												<html:hidden property="tarRelatedUserFlg" />
											</td>
<%-- 2017/10/19 17A_No85 Add End --%>
											<%-- 2017/08/18 「対応開始日／対応終了日」を「作成日／更新日」に変更 Mod(s) --%>
											<%--
											<td class="text-center"><html:text property="tarPeriodFrom" styleClass="form-control datepicker phone-number-menu-new datefromInsert" onclick="funcOnChangeTargetList()" /></td>
											<td class="text-center"><html:text property="tarPeriodTo" styleClass="form-control datepicker phone-number-menu-new datefromInsert" onclick="funcOnChangeTargetList()" /></td>
											--%>
											<td class="text-center">${f:h(tarPeriodFrom)}<br>${f:h(tarPeriodTo)}</td>
											<%-- 2017/08/18 「対応開始日／対応終了日」を「作成日／更新日」に変更 Mod(e) --%>
											<td class="text-center"><html:textarea property="tarActivity" styleClass="" rows="2" style="width:100%;" onchange="funcOnChangeTargetList()"></html:textarea><%-- 2017/08/17 位置変更　</td> --%>
											<html:hidden property="tarTitle"/>
											<html:hidden property="tarUserName"/>
											<html:hidden property="tarPeriodFrom"/>
											<html:hidden property="tarPeriodTo"/>
											<html:hidden property="tarActivity"/>
											<html:hidden property="tarSeq"/>
											</td><%-- 2017/08/17 位置変更 --%>
											<%-- 2017/04/12 システム改善17A_No2 (NPC)saito Mod(e) --%>
										</tr>
									</tbody>
								</table>
							</div>
							<!-- /.table-responsive -->
						</div>
						<!-- /.col-xs-12 -->
					</div>
					<div id="table-area_target" class="row">
						<div class="col-xs-12">
							<div class="panel panel-primary">
								<div class="panel-heading">
									登録済建物一覧（総件数：${f:h(targetTotalCount)}件）
								</div>
								<div class="panel-body">
									<div class="row">
										<!-- 2017/04/17 Upd Start -->
										<div class="col-xs-4 btn-br">
											<c:if test="${download01Flg == 'T' && f:h(targetTotalCount) > 0 }">
												 <input type="button" id="downloadTarget" class="btn btn-success btn-xs" style="width:150px;margin-right:10px" value=" ダウンロード " />
											</c:if>
											<c:if test="${download01Flg == 'F' || f:h(targetTotalCount) <= 0 }">
												 <input type="button" id="downloadTarget" class="btn btn-success btn-xs" style="width:150px;margin-right:10px" value=" ダウンロード " disabled="disabled" onclick=""/>
											</c:if>
	                                        <c:if test="${download01Flg == 'T' && f:h(targetTotalCount) > 0 }">
											     <input type="button" id="showMap" class="btn btn-success btn-xs" style="width:100px" value=" 地図表示 " />
										    </c:if>
										    <c:if test="${download01Flg == 'F' || f:h(targetTotalCount) <= 0 }">
	                                        	<input type="button" id="showMap" class="btn btn-success btn-xs" style="width:100px" value=" 地図表示 " disabled="disabled" onclick=""/>
	                                        </c:if>
										</div>
										<!-- 2017/04/17 Upd End -->
									</div>
									<%--
									<div class="row">
										<div class="col-xs-12 td_right">
											<p class="form-control-static" title="○　　：製品はすべて東芝製・保守はなし&#13;&#10;△　　：製品一部東芝製・保守なし&#13;&#10;▲　　：製品は他社・東芝が一部保守&#13;&#10;●　　：製品は他社・東芝がすべて保守&#13;&#10;○＋▲：製品はすべて東芝製・東芝が一部保守&#13;&#10;○＋●：製品はすべて東芝製・東芝がすべて保守&#13;&#10;△＋●：製品一部東芝製・東芝がすべて保守&#13;&#10;△＋▲：製品一部東芝製・東芝が一部保守&#13;&#10;×　　：すべて他社">○、△、▲、●、○＋▲、○＋●、△＋●、△＋▲、×</p>
										</div>
										<!-- /.col-xs-12 -->
									</div>
									--%>
									<!-- /.row -->
									<div class="table-responsive">
										<table id="data_table_target" class="table-striped custom3 cell-border compact" cellspacing="0">
											<thead>
												<tr>
													<%-- 2017/09/15 絞り込み条件 変更 tshimizu Mod(s)--%>
													<th class="text-center label-nowrap com-title" style="min-width:15px!important;">対象</th>
													<th class="text-center label-nowrap com-title" style="min-width:150px!important;max-width:45px!important;">建物名</th>
													<th class="text-center label-nowrap com-title" style="min-width:100px!important;">住所</th>
													<%--
													<c:forEach var="comlist" items="${comDispList}" varStatus="status">
														<c:if test="${comlist.cmdDispFlg == 'T'}">
															<th class="text-center label-nowrap com-title" style="60px">&nbsp;&nbsp;${f:h(comlist.cmdName)}</th>
														</c:if>
													</c:forEach>
													--%>
													<th class="text-center com-title label-nowrap" style="min-width:20px!important;">&nbsp;&nbsp;活動</th>
													<th class="text-center com-title" style="min-width:130px!important;">
														脈有無
														<html:select styleClass="form-control" property="hopeRefiners" onchange="Refiners()">
															<html:option value=''></html:option>
															<html:option value='ASC' >▲昇順</html:option>
															<html:option value='DESC'>▼降順</html:option>
															<html:option value='null' >空白 </html:option>
															<html:option value='0'>0:脈無</html:option>
															<html:option value='1'>1:脈有</html:option>
															<html:option value='2'>2:条件付き（補助金）</html:option>
															<html:option value='3'>3:条件付き（入札）</html:option>
														</html:select>
													</th>
													<th class="text-center com-title" style="min-width:130px!important">
														進捗
														<html:select styleClass="form-control" property="progressRefiners" onchange="Refiners()">
															<html:option value=''></html:option>
															<html:option value='ASC' >▲昇順</html:option>
															<html:option value='DESC'>▼降順</html:option>
															<html:option value='null' >空白</html:option>
															<html:option value='1'>1:初回訪問</html:option>
															<html:option value='2'>2:再訪問</html:option>
															<html:option value='3'>3:引合</html:option>
															<html:option value='4'>4:現地調査</html:option>
															<html:option value='5'>5:見積提示</html:option>
															<html:option value='6'>6:条件交渉中</html:option>
															<html:option value='7'>7:内示/受注</html:option>
														</html:select>
													</th>
													<th class="text-center com-title" style="min-width:380px!important;">概要(140字)</th>
													<%-- 2017/09/15 絞り込み条件 変更 tshimizu Mod(e)--%>
													<th class="text-center com-title" style="min-width:20px!important">添付</th><%--2017/10/12 成果物一覧画面製造 tshimizu Add --%>
												</tr>
											</thead>
											<tbody id="data_table_body_target">
												<c:forEach var="buildingListTarget" items="${buildingListTarget}" varStatus="status">
													<tr id="buirding_tr2_${buildingListTarget.seq}" onClick="funcBuildingListClick_2(this, ${buildingListTarget.seq}, ${buildingListTarget.buildingId});" onMouseOver="funcColorOver_2(this,${status.index})" onMouseOut="funcColorOut_2(this,${status.index})">
														<td class="td_center" ><html:checkbox name="buildingListTarget" property="deleteFlg" indexed="true" onchange="funcOnChangeTargetDel(${status.index})"/></td>
<%-- 2017/09/15 絞り込み条件 変更 tshimizu Mod(s)--%>
														<td><div style="min-width:150px!important;max-width:45px!important;white-space:pre-wrap;">${f:h(buildingListTarget.buildingName)}</div></td>
														<td><div style="min-width:100px!important;white-space:pre-wrap;">${f:h(buildingListTarget.address)}</div></td>
														<td class='text-center' style="min-width:20px!important;">
<%-- 2017/04/12 活動登録変更 Update Start
															<c:if test="${buildingListTarget.activityFlg == 'T'}">
																<a href="javascript:func_toChildActivity('${f:h(buildingListTarget.buildingId)}');">有</a>
															</c:if>
															<c:if test="${buildingListTarget.activityFlg != 'T'}">
																&nbsp;
															</c:if>
--%>
<%-- 2017/04/12 活動登録変更 Update End --%>
															<c:if test="${buildingListTarget.activityFlg == 'T'}">
																<input type="button" class="btn btn-success btn-xs" value="有" onClick="javascript:onBuildingTableClick('${f:h(buildingListTarget.buildingId)}','${f:h(buildingListTarget.buildingName)}');">
															</c:if>
															<c:if test="${buildingListTarget.activityFlg != 'T'}">
																<input type="button" class="btn btn-default btn-xs" value="－" onClick="javascript:onBuildingTableClick('${f:h(buildingListTarget.buildingId)}','${f:h(buildingListTarget.buildingName)}');">
															</c:if>
														</td>
														<td class='center' style="min-width:120px!important;">
															<%-- 2017/08/31 17A_No97 (NPC)tshimizu Mod(s) --%>
															<html:select name="buildingListTarget" styleClass="form-control hope" property="hopeFlg" indexed="true" onchange="funcOnChangeTargetUp(${status.index})">
															<%-- 2017/08/31 17A_No97 (NPC)tshimizu Mod(e) --%>
																<html:option value=""></html:option>
																<%-- 2017/04/17 システム改善17A_No5 (NPC)saito Mod(s) --%>
																<html:option value='0'>0:脈無</html:option>
																<html:option value='1'>1:脈有</html:option>
																<html:option value='2'>2:条件付き（補助金）</html:option>
																<html:option value='3'>3:条件付き（入札）</html:option>
																<%-- 2017/08/31 17A_No97 (NPC)tshimizu Mod(s) Delete
																<html:option value='2'>2:初回訪問</html:option>
																<html:option value='3'>3:引合</html:option>
																<html:option value='4'>4:現地調査</html:option>
																<html:option value='5'>5:見積提示</html:option>
																<html:option value='6'>6:条件交渉中</html:option>
																<html:option value='7'>7:内示／受注</html:option>
																	 2017/08/31 17A_No97 (NPC)tshimizu Mod(e) --%>
																<%-- 2017/04/17 システム改善17A_No5 (NPC)saito Mod(e) --%>
															</html:select>
														</td>
														<%-- 2017/08/31 17A_No97 (NPC)tshimizu Add(s) --%>
														<td style="min-width:120px!important;">
															<html:select name="buildingListTarget" styleClass="form-control hope" property="progressFlg" indexed="true" onchange="funcOnChangeTargetUp(${status.index})">
																<html:option value=""></html:option>
																<html:option value='1'>1:初回訪問</html:option>
																<html:option value='2'>2:再訪問</html:option>
																<html:option value='3'>3:引合</html:option>
																<html:option value='4'>4:現地調査</html:option>
																<html:option value='5'>5:見積提示</html:option>
																<html:option value='6'>6:条件交渉中</html:option>
																<html:option value='7'>7:内示／受注</html:option>
															</html:select>
														</td>
														<%-- 2017/08/31 17A_No97 (NPC)tshimizu Add(e) --%>
														<td style="min-width:380px!important;">
															<html:textarea name="buildingListTarget" property="overView" styleClass="overView"  indexed="true" onchange="funcOnChangeTargetUp(${status.index})" rows="3" cols="30" style="width:100%;white-space:pre-wrap;"></html:textarea>
<%-- 2017/09/15 絞り込み条件 変更 tshimizu Mod(e)--%>
<%-- 2017/08/17 位置変更										</td> --%>
														<html:hidden name="buildingListTarget" property="buildingId" indexed="true" />                <!-- 建物ID -->
														<html:hidden name="buildingListTarget" property="buildingName" indexed="true" />              <!-- 建物名 --><%-- 2017/05/02 saito 活動一覧を子画面から自画面表示に修正 add --%>
														<html:hidden name="buildingListTarget" property="preDeleteFlg" indexed="true" />              <!-- 変更前削除フラグ -->
														<html:hidden name="buildingListTarget" property="buildingName" indexed="true" />			  <!-- 建物名 -->
														<html:hidden name="buildingListTarget" property="address" indexed="true" />				      <!-- 住所 -->
														<html:hidden name="buildingListTarget" property="himoFlg" indexed="true" />				      <!-- 紐付フラグ  -->
														<html:hidden name="buildingListTarget" property="elevator" indexed="true" />				  <!-- 昇降機 -->
														<html:hidden name="buildingListTarget" property="airConditioning" indexed="true" />		      <!-- 空調 -->
														<html:hidden name="buildingListTarget" property="powerSupply" indexed="true" />			      <!-- 電源 -->
														<html:hidden name="buildingListTarget" property="illumination" indexed="true" />			  <!-- 照明制御 -->
														<html:hidden name="buildingListTarget" property="ems" indexed="true" />					  <!-- EMS 2017/08/17 Add -->
														<html:hidden name="buildingListTarget" property="other" indexed="true" />					  <!-- その他 -->
														<html:hidden name="buildingListTarget" property="com1" indexed="true" />                      <!-- EMS -->
														<html:hidden name="buildingListTarget" property="com2" indexed="true" />                      <!-- 追加商材2 -->
														<html:hidden name="buildingListTarget" property="com3" indexed="true" />                      <!-- 追加商材3 -->
														<html:hidden name="buildingListTarget" property="com4" indexed="true" />                      <!-- 追加商材4 -->
														<html:hidden name="buildingListTarget" property="com5" indexed="true" />                      <!-- 追加商材5 -->
														<html:hidden name="buildingListTarget" property="com6" indexed="true" />                      <!-- 追加商材6 -->
														<html:hidden name="buildingListTarget" property="com7" indexed="true" />                      <!-- 追加商材7 -->
														<html:hidden name="buildingListTarget" property="com8" indexed="true" />                      <!-- 追加商材8 -->
														<html:hidden name="buildingListTarget" property="com9" indexed="true" />                      <!-- 追加商材9 -->
														<html:hidden name="buildingListTarget" property="com10" indexed="true" />                     <!-- 追加商材10 -->
														<html:hidden name="buildingListTarget" property="dataChangeFlg" indexed="true" styleClass="dataChangeFlg"/>             <!-- 個別変更フラグ -->
														<%-- 2017/04/17 (NPC)masaki Add Start--%>
														<html:hidden name="buildingListTarget" property="latitude" indexed="true" />                  <!-- 緯度 -->
														<html:hidden name="buildingListTarget" property="longitude" indexed="true" />                 <!-- 経度 -->
														<html:hidden name="buildingListTarget" property="pageCount" indexed="true" />                 <!-- ページ番号 -->
<%-- 2017/08/17 位置変更 Chg Start
<--														<c:forEach var="mapListTarget" items="${mapListTarget}" varStatus="idx"  > -->
<--															<html:hidden name="mapListTarget" property="seq" indexed="true" /> -->
<--															<html:hidden name="mapListTarget" property="buildingId" indexed="true" /> -->
<--															<html:hidden name="mapListTarget" property="buildingName" indexed="true" /> -->
<--															<html:hidden name="mapListTarget" property="latitude" indexed="true" /> -->
<--															<html:hidden name="mapListTarget" property="longitude" indexed="true" /> -->
<--															<html:hidden name="mapListTarget" property="pageCount" indexed="true" /> -->
<--														</c:forEach>
 --%>
														</td><%-- 2017/08/17 位置変更 Chg End --%>
														<%-- 2017/04/17 (NPC)masaki Add End--%>
														<%--2017/10/12 成果物一覧画面製造 tshimizu Add(s) --%>
														<td class='text-center'  style="min-width:20px!important;">
															<c:if test="${buildingListTarget.userFlg == 'T'}"><%-- 2017/10/31 Add --%>
															<c:if test="${buildingListTarget.fileFlg == 'T'}">
																<input type='button' class='btn btn-success btn-xs' value='有' onClick="javascript:funcFileMove('${f:h(buildingListTarget.tabSeq)}','${f:h(buildingListTarget.buildingId)}');">
															</c:if>
															<c:if test="${buildingListTarget.fileFlg != 'T'}">
																<input type='button' class='btn btn-default btn-xs' value='－' onClick="javascript:funcFileMove('${f:h(buildingListTarget.tabSeq)}','${f:h(buildingListTarget.buildingId)}');">
															</c:if>
															</c:if><%-- 2017/10/31 Add --%>
														</td>
														<%--2017/10/12 成果物一覧画面製造 tshimizu Add(e) --%>

													</tr>
												</c:forEach>
											</tbody>
										</table>
<%-- 2017/08/17 位置変更 Chg Start --%>
														<c:forEach var="mapListTarget" items="${mapListTarget}" varStatus="idx"  >
															<html:hidden name="mapListTarget" property="seq" indexed="true" />
															<html:hidden name="mapListTarget" property="buildingId" indexed="true" />
															<html:hidden name="mapListTarget" property="buildingName" indexed="true" />
															<html:hidden name="mapListTarget" property="latitude" indexed="true" />
															<html:hidden name="mapListTarget" property="longitude" indexed="true" />
															<html:hidden name="mapListTarget" property="pageCount" indexed="true" />
														</c:forEach>
<%-- 2017/08/17 位置変更 Chg End --%>
									</div>
									<!-- /.table-responsive -->
									<div class="row">
										<div class="col-xs-12 td_right_page">
											<p class="form-control-static">${targetPageLink}</p>
										</div>
									</div>
									<div class="row">
										<div class="col-xs-2 col-xs-offset-4">
											<input type="button" id="btnTarUpdate" class="btn btn-success btn-block" value="更新" />
										</div>
										<div class="col-xs-2">
											<input type="button" id="btnDel" class="btn btn-success btn-block" value="削除" />
										</div>
									</div>
								</div>
							</div>
						</div>
					</div>
					<!-- 2017/04/17 Add Start -->
					<div id="table-area2" class="row">
						<div class="col-xs-12">
							<div class="panel panel-primary">
								<div class="panel-heading" id="accordion2">
									<a data-toggle="collapse" href="#table-area3" class="link_font_col">
										<div id="icon-open" class="title-primary">
											<i class="fa fa-plus-circle"></i> 地図の表示
										</div>
										<!-- /.icon-open -->
										<div id="icon-close" class="title-primary">
											<i class="fa fa-minus-circle"></i> 地図の非表示
										</div>
										<!-- /.icon-close -->
									</a>
								</div>
								<!-- 【MAP】 -->
								<div id="table-area3" class="row">
									<div class="panel-body col-eq-height">
										<div id="map_canvas3" style="width:100%;height:875px"></div>
									</div>
									<!-- /.panel-body -->
								</div>
								<!-- 【MAP】 -->
							</div>
						</div>
					</div>

					<%-- 2017/05/02 saito 活動一覧を子画面から自画面表示に修正 add(s) --%>
					<!-- 【活動履歴】 -->
					<div id="table-area4" class="row">
						<div class="col-xs-12">
							<div class="panel panel-primary">
								<div class="panel-heading" id="historySize">
								</div>
								<div class="panel-body">
									<div>
										<div class="form-group">
											<div class="col-xs-1" style="">
												<input type="button" id="idCreate" class="btn btn-success btn-xs" style="margin-bottom:5px" value=" 新規登録 " />
											</div>
											<div class="col-xs-5">
												<table class="table table-striped custom3 cell-border compact" cellspacing="0">
													<thead>
														<tr>
															<th class="text-center label-nowrap" style="width:80px; height:1px">建物名</th>
															<td><div id="selectedBuildingName"></div></td>
														</tr>
													</thead>
												</table>
											</div>
										</div>
										<%-- 2017/04/12 システム改善17A_No4 (NPC)saito Mod(e) --%>
									</div>
									<!-- /.row -->
									<div class="table-responsive" style="height:200px;">
										<table id="data_table_history" class="table table-striped custom3 cell-border " cellspacing="0">
											<thead>
												<tr>
													<%--2017/09/15 yamamoto 登録先位置変更--%>
													<th class="text-center label-nowrap" style="min-width:150px!important;">件名</th>
													<%-- 2017/09/15 yamamoto 担当者（登録者）→担当者（活動者）に変更  --%>
													<th class="text-center label-nowrap"style="min-width:150px!important;">担当者（活動者）</th>
													<%-- 2017/08/17 開始時期→活動日、終了時期は削除 Mod(s) --%>
													<th class="text-center label-nowrap" style="min-width:80px!important;">&nbsp;活動日</th>
													<%--<th class="text-center label-nowrap" style="min-width:80px!important;">&nbsp;終了時期</th>--%>
													<%-- 2017/08/17 開始時期→活動日、終了時期は削除 Mod(e) --%>
													<th class="text-center label-nowrap" style="min-width:600px!important;">メモ</th>
													<th class="text-center label-nowrap" style="min-width:100px!important;">登録先</th>
													<th class="text-center label-nowrap" style="min-width:100px!important;">更新者</th><%-- 2017/03/28 項目追加--%>
													<th class="text-center label-nowrap" style="min-width:100px!important;">更新日</th><%-- 2017/03/28 項目追加--%>
												</tr>
											</thead>
											<tbody id="data_table_history_body">
												<tr>
													<%--2017/09/15 yamamoto 登録先位置変更--%>
													<td style="min-width:150px!important;"></td>
													<td style="min-width:150px!important;"></td>
													<td style="min-width:80px!important;"></td>
													<%--<td style="min-width:80px!important;"></td>--%><%-- 2017/08/17 開始時期→活動日、終了時期は削除 DEL --%>
													<td style="min-width:600px!important;"><textarea name="overView" rows="3"></textarea></td>
													<td style="min-width:100px!important;"></td>
													<td style="min-width:100px!important;"></td>
													<td style="min-width:100px!important;"></td>
												</tr>
											</tbody>
										</table>
									</div>
									<div class="row">
										<div class="col-xs-2 for_br  col-xs-offset-4">
											<input type="button" id="btnActivity" class="btn btn-success btn-block" value="更新"  onclick="historyUpdateCheck()" />
										</div>
									</div>
								</div>
							</div>
						</div>
					</div>
					<%-- 2017/05/02 saito 活動一覧を子画面から自画面表示に修正 add(e) --%>

					<!-- 2017/04/17 Add End -->
					<!-- 【検索条件】 -->
					<div class="row">
						<div class="col-xs-12">
							<div class="panel panel-primary">
								<div class="panel-heading">検索条件</div>
								<div class="panel-body">
									<div class="row">
										<div class="col-xs-12">
											<div class="form-group">
												<label class="col-xs-1 control-label select_label">登録区分</label>
												<div class="col-xs-5">
													<label class="radio-inline label-nowrap">
														<html:radio property="exsFlg" value="A" />全て</label>
													<label class="radio-inline label-nowrap">
														<html:radio property="exsFlg" value="F" />未登録</label>
													<label class="radio-inline label-nowrap">
														<html:radio property="exsFlg" value="T" />登録済</label>
												</div>
												<!-- /.col-xs-3 -->
											</div>

											<div class="form-group">
												<label class="col-xs-1 control-label  label-nowrap">建物名</label>
												<div class="col-xs-7">
													<html:text styleClass="form-control" property="buildingSearchName" />
												</div>
												<div class="col-xs-2">
													<input type="button" id="search" class="btn btn-success btn-block" value=" 検索 " />
												</div>
												<div class="col-xs-2">
													<input type="button" id="reset" class="btn btn-default btn-block" value="リセット">
												</div>
											</div>
										</div>
									</div>
									<!-- 【検索条件】 -->

									<!-- 【詳細な検索条件】 -->
									<div class="row">
										<div class="col-xs-12">
											<div class="panel panel-primary">
												<div class="panel-heading" id="accordion">
													<a data-toggle="collapse" href="#collapse1" class="link_font_col">
														<div id="icon-down" class="title-primary">
															<i class="fa fa-plus-circle"></i> 詳細な検索条件
														</div>
														<!-- /.icon-down -->
														<div id="icon-up" class="title-primary">
															<i class="fa fa-minus-circle"></i> 詳細な検索条件
														</div>
														<!-- /.icon-up -->
													</a>
												</div>
												<!-- /.panel-heading -->
												<div id="collapse1" class="panel-collapse collapse">
													<div class="panel-body">
														<div class="row">
															<div class="col-xs-12">
																<div class="form-group">
																	<label class="col-xs-2 control-label select_label">地域</label>
																	<div class="row">
																		<div class="col-xs-2">
																			<html:select styleId="prefectures" styleClass="select form-control" property="prefectures">
																				<html:optionsCollection property="prefecturesList" value="key" label="value" />
																			</html:select>
																		</div>
																		<div class="col-xs-2">
																			<html:select styleId="city" styleClass="select form-control" property="city">
																				<html:optionsCollection property="cityList" value="key" label="value" />
																			</html:select>
																		</div>
																	</div>
																</div>
																<!-- 2017/03/14 地域複数選択対応 Add Start-->
																<div class="form-group label-nowrap">
																	<label class="col-xs-2 control-label select_label"></label>
																	<div class="col-xs-10 label-nowrap">
																		<a href ='javascript:func_toCitySelect()'>地域複数選択画面</a>
																	</div>
																</div>
																<!-- 2017/03/14 地域複数選択対応 Add End-->
																<div class="form-group">
																	<label class="col-xs-2 control-label select_label">住所</label>
																	<div class="col-xs-8">
																		<html:text styleClass="form-control" property="address" />
																	</div>
																</div>
																<!-- 2016/08/08 Move To Start -->
																<div class="form-group">
																	<label class="col-xs-2 control-label select_label">建物用途</label>
																	<div class="col-xs-10">
																		<html:select styleId="buildUse" styleClass="select form-control commodity_select" property="buildUse">
																			<html:optionsCollection property="buildUseList" value="key" label="value" />
																		</html:select>
																		<!-- 2016/07/05 各社建物用途検索対応 Add Start-->
																			&nbsp;各社建物用途：
																			<html:select styleId="buildUseComp" styleClass="select form-control commodity_select" property="buildUseComp">
																				<html:optionsCollection property="buildUseCompList" value="key" label="value" />
																			</html:select>
																		<!-- 2016/07/05 各社建物用途検索対応 Add End-->
																	</div>
																</div>
																<div class="form-group">
																	<label class="col-xs-2 control-label select_label">追加建物用途</label>
																	<div class="col-xs-10">
																		<a href ='javascript:func_toBuildUse()'>建物用途検索条件設定子画面</a>
																	</div>
																</div>
																<!-- 2016/08/08 Move To End -->
																<div class="form-group">
																	<label class="col-xs-2 control-label select_label">完成時期</label>
																	<div class="col-xs-10">
																		<html:text styleClass="form-inline date-number-text form-control text-mode" property="compDateFromYear" maxlength="4" onblur="funcInpCheck(this, 4);" />&nbsp;年<%-- 2017/05/10 数値チェックで桁数4桁以上をチェックしていた不具合を修正 --%>
																		<html:select styleId="compDateFromMonth" styleClass="form-control day_select" property="compDateFromMonth">
																			<html:optionsCollection property="fromMonthList" value="key" label="value" />
																		</html:select>&nbsp;～&nbsp;
																		<html:text styleClass="form-inline date-number-text form-control text-mode" property="compDateToYear" maxlength="4" onblur="funcInpCheck(this, 4);" />&nbsp;年<%-- 2017/05/10 数値チェックで桁数4桁以上をチェックしていた不具合を修正 --%>
																		<html:select styleId="compDateToMonth" styleClass="form-control day_select" property="compDateToMonth">
																			<html:optionsCollection property="toMonthList" value="key" label="value" />
																		</html:select>
																	</div>
																</div>
																<div class="form-group">
																	<label class="col-xs-2 control-label select_label  label-nowrap">完成からの経過年数</label>
																	<div class="col-xs-10">
																		<html:text styleClass="form-control date-number-text text-mode" maxlength="4" property="progressYear" onblur="funcInpCheck(this, 4);" />&nbsp;年<%-- 2017/05/10 数値チェックで桁数4桁以上をチェックしていた不具合を修正 --%>
																	</div>
																</div>
																<div class="form-group">
																	<label class="col-xs-2 control-label form-control-static select_label  label-nowrap">指定住所からの距離</label>
																	<div class="col-xs-5">
																		<html:text styleClass="form-control" property="point" />
																	</div>から
																	<html:select styleId="range" styleClass="form-control day_select" property="range">
																		<html:optionsCollection property="rangeList" value="key" label="value" />
																	</html:select>&nbsp;以内
																</div>
																<div class="form-group">
																	<label class="col-xs-2 control-label select_label">商材分類</label>
																	<div class="col-xs-10">
																		<html:select styleId="commodity" styleClass="select form-control commodity_select" property="commodity">
																			<html:optionsCollection property="commodityList" value="key" label="value" />
																		</html:select>
																	</div>
																	<!-- /.col-xs-8 -->
																</div>
																<!-- /.form-group -->
																<div class="form-group label-nowrap">
																	<label class="col-xs-2 control-label select_label">製品</label>
																	<div class="col-xs-10">
																		昇降機：
																		<html:select styleId="sElevator" styleClass="select form-control commodity_select selectbox_right" property="sElevator">
																			<html:optionsCollection property="sElevatorList" value="key" label="value" />
																		</html:select>
																		&nbsp;&nbsp;空調：
																		<html:select styleId="sAircon" styleClass="select form-control commodity_select row-10" property="sAircon">
																			<html:optionsCollection property="sAirconList" value="key" label="value" />
																		</html:select>
																		&nbsp;電気設備：
																		<html:select styleId="sPower" styleClass="select form-control commodity_select" property="sPower">
																			<html:optionsCollection property="sPowerList" value="key" label="value" />
																		</html:select>
																	</div>
																</div>
																<div class="form-group label-nowrap">
																	<label class="col-xs-2 control-label select_label"></label>
																	<div class="col-xs-10">
																		照明制御：
																		<html:select styleId="sLight" styleClass="select form-control commodity_select" property="sLight">
																			<html:optionsCollection property="sLightList" value="key" label="value" />
																		</html:select>
<%-- 2017/08/17 Add Start --%>
																		&nbsp;&nbsp;EMS：&nbsp;&nbsp;
																		<html:select styleId="sEms" styleClass="select form-control commodity_select" property="sEms">
																			<html:optionsCollection property="sEmsList" value="key" label="value" />
																		</html:select>
<%-- 2017/08/17 Add End --%>
																		&nbsp;その他：&nbsp;&nbsp;
																		<html:select styleId="sOther" styleClass="select form-control commodity_select" property="sOther">
																			<html:optionsCollection property="sOtherList" value="key" label="value" />
																		</html:select>
																		<%--
																		&nbsp;EMS：
																		<html:select styleId="sEms" styleClass="select form-control commodity_select" property="sEms">
																			<html:optionsCollection property="sEmsList" value="key" label="value" />
																		</html:select>
																		--%>
																	</div>
																</div>
																<div class="form-group label-nowrap">
																	<label class="col-xs-2 control-label select_label">保守</label>
																	<div class="col-xs-10">
																		昇降機：
																		<html:select styleId="hElevator" styleClass="select form-control commodity_select selectbox_right" property="hElevator">
																			<html:optionsCollection property="hElevatorList" value="key" label="value" />
																		</html:select>
																		&nbsp;&nbsp;空調：
																		<html:select styleId="hAircon" styleClass="select form-control commodity_select row-10" property="hAircon">
																			<html:optionsCollection property="hAirconList" value="key" label="value" />
																		</html:select>
																		&nbsp;電気設備：
																		<html:select styleId="hPower" styleClass="select form-control commodity_select" property="hPower">
																			<html:optionsCollection property="hPowerList" value="key" label="value" />
																		</html:select>
																	</div>
																</div>
																<div class="form-group label-nowrap">
																	<label class="col-xs-2 control-label select_label"></label>
																	<div class="col-xs-10">
																		照明制御：
																		<html:select styleId="hLight" styleClass="select form-control commodity_select" property="hLight">
																			<html:optionsCollection property="hLightList" value="key" label="value" />
																		</html:select>
<%-- 2017/08/17 Add Start --%>
																		&nbsp;&nbsp;EMS：&nbsp;&nbsp;
																		<html:select styleId="hEms" styleClass="select form-control commodity_select" property="hEms">
																			<html:optionsCollection property="hEmsList" value="key" label="value" />
																		</html:select>
<%-- 2017/08/17 Add End --%>
																		&nbsp;その他：&nbsp;&nbsp;
																		<html:select styleId="hOther" styleClass="select form-control commodity_select" property="hOther">
																			<html:optionsCollection property="hOtherList" value="key" label="value" />
																		</html:select>
																		<%--
																		&nbsp;EMS：
																		<html:select styleId="hEms" styleClass="select form-control commodity_select" property="hEms">
																			<html:optionsCollection property="hEmsList" value="key" label="value" />
																		</html:select>
																		--%>
																	</div>
																</div>
																<!-- 2016/08/08 Move From Start -->
																<%--
																<div class="form-group">
																	<label class="col-xs-2 control-label select_label">建物用途</label>
																	<div class="col-xs-10">
																		<html:select styleId="buildUse" styleClass="select form-control commodity_select" property="buildUse">
																			<html:optionsCollection property="buildUseList" value="key" label="value" />
																		</html:select>
																		&nbsp;各社建物用途：
																		<html:select styleId="buildUseComp" styleClass="select form-control commodity_select" property="buildUseComp">
																			<html:optionsCollection property="buildUseCompList" value="key" label="value" />
																		</html:select>
																	</div>
																</div>
																--%>
																<!-- 2016/08/08 Move From End -->
																<!-- 2016/08/09 (TDS)商材詳細検索条件子画面対応Add Start -->
																<div class="form-group">
																	<label class="col-xs-2 control-label select_label">(TDS)商材分類</label>
																	<a href ='javascript:func_toTDSSearch()'>詳細検索条件設定子画面</a>
																</div>
																<!-- 2016/08/09 (TDS)商材詳細検索条件子画面対応Add End -->
																<div class="form-group">
																	<label class="col-xs-2 control-label select_label label-nowrap">規模感（フロア数）</label>
																	<div class="row">
																		<div class="col-xs-2">
																		<html:text styleClass="form-control text-mode" onblur="funcInpCheck(this, 3);" maxlength="3" property="scale" /><%-- 2017/05/10 数値チェックで桁数4桁以上をチェックしていた不具合を修正 --%>
																		</div>
																		<div class="col-xs-2">
																			<html:select styleId="scaleSign" styleClass="select form-control" property="scaleSign">
																				<html:optionsCollection property="scaleSignList" value="key" label="value" />
																			</html:select>
																		</div>
																	</div>
																</div>
																<!-- 2017/04/13 項目追加 Start -->
																<div class="form-group">
																	<label class="col-xs-2 control-label select_label label-nowrap">建物延床面積（㎡）</label>
																	<div class="row">
																		<div class="col-xs-2">
																				<html:text styleClass="form-control text-mode" maxlength="6" property="floorSpace" onblur="funcInpCheck(this, 6);" /><%-- 2017/05/10 数値チェックで桁数4桁以上をチェックしていた不具合を修正 --%>
																		</div>
																		<div class="col-xs-2">
																			<html:select styleId="floorSpaceSign" styleClass="select form-control" property="floorSpaceSign">
																				<html:optionsCollection property="floorSpaceSignList" value="key" label="value" />
																			</html:select>
																		</div>
																	</div>
																</div>
																<div class="form-group">
																	<label class="col-xs-2 control-label select_label label-nowrap">施主</label>
																	<div class="col-xs-8">
																		<html:text styleClass="form-control" property="sOwner" />
																	</div>
																</div>
																<!-- 2017/04/13 項目追加 End -->
																<!-- 2016/09/07 項目追加 Start -->
																<div class="form-group">
																	<label class="col-xs-2 control-label select_label label-nowrap">A/O</label>
																	<div class="col-xs-8">
																		<html:text styleClass="form-control" property="AO" />
																	</div>
																</div>
																<div class="form-group">
																	<label class="col-xs-2 control-label select_label label-nowrap">G/C</label>
																	<div class="col-xs-8">
																		<html:text styleClass="form-control" property="GC" />
																	</div>
																</div>
																<div class="form-group">
																	<label class="col-xs-2 control-label select_label label-nowrap">S/C</label>
																	<div class="col-xs-8">
																		<html:text styleClass="form-control" property="SC" />
																	</div>
																</div>
																<!-- 2016/09/07 項目追加 End -->
																<!-- 2017/04/13 項目追加 Start -->
																<div class="form-group">
																	<label class="col-xs-2 control-label select_label label-nowrap">保守契約先</label>
																	<div class="col-xs-8">
																		<html:text styleClass="form-control" property="sMainte" />
																	</div>
																</div>
																<!-- 2017/04/13 項目追加 End -->
																<div class="form-group">
																	<label class="col-xs-2 control-label select_label label-nowrap">テナントグループ会社名</label>
																	<div class="col-xs-8">
																		<html:text styleClass="form-control" property="tenantName" />
																	</div>
																</div>
																<div class="form-group">
																	<label class="col-xs-2 control-label select_label label-nowrap">テナントグループ会社略称</label>
																	<div class="col-xs-2">
																		<html:text styleClass="form-control" property="tenantRyaku"/>
																	</div>
																</div>
																<div class="form-group form-inline">
																	<label class="col-xs-2 control-label select_label label-nowrap">テナント有り無し</label>
																	<div class="col-xs-2 label-nowrap">
																		<label class="radio-inline label-nowrap">
																		<html:radio property="tenantFlg" value="1" />有り</label>
																		<label class="radio-inline label-nowrap">
																		<html:radio property="tenantFlg" value="2" />無し</label>
																		<label class="radio-inline label-nowrap">
																		<html:radio property="tenantFlg" value="3" />両方</label>
																	</div>
																</div>
																<div class="form-group form-inline">
																	<label class="col-xs-2 control-label select_label label-nowrap">地図表示</label>
																	<div class="col-xs-2 label-nowrap">
																		<label class="radio-inline label-nowrap">
																		<html:radio property="mapFlg" value="1" />表示</label>
																		<label class="radio-inline label-nowrap">
																		<html:radio property="mapFlg" value="2" />非表示</label>
																	</div>
																</div>
																<!-- 2017/03/28 紐付前名称検索の対応 Add Start -->
																<div class="form-group form-inline">
																	<label class="col-xs-2 control-label select_label label-nowrap">紐付前名称を含む検索</label>
																	<div class="col-xs-4">
																		<label class="checkbox-inline">
																		<html:checkbox property="chkPeggingBuildingName" />　</label>
																	</div>
																</div>
																<!-- 2017/03/28 紐付前名称検索の対応 Add End-->
															</div>
														</div>
													</div>
												</div>
											</div>
										</div>
									</div>
									<!-- 【詳細な検索条件】 -->
								</div>
							</div>
						</div>
					</div>
					<!-- 【建物一覧】 -->
					<div id="table-area" class="row">
						<div class="col-xs-12">
							<div class="panel panel-primary">
								<div class="panel-heading">
									建物一覧（総件数：${f:h(addTotalCount)}件）
								</div>
								<div class="panel-body">
									<div class="row">
										<div class="col-xs-2 btn-br">
											<c:if test="${download01Flg == 'T' }">
												 <input type="button" id="download" class="btn btn-success btn-block btn-xs" value=" ダウンロード " />
											</c:if>
											<c:if test="${download01Flg == 'F' }">
												 <input type="button" id="download" class="btn btn-success btn-block btn-xs" value=" ダウンロード " disabled="disabled" onclick=""/>
											</c:if>
										</div>
										<div class="col-xs-10 td_right">
										<!-- 2017/04/12 凡例追加 Start -->
										<!--
											<p class="form-control-static" title="○　　：製品はすべて東芝製・保守はなし&#13;&#10;△　　：製品一部東芝製・保守なし&#13;&#10;▲　　：製品は他社・東芝が一部保守&#13;&#10;●　　：製品は他社・東芝がすべて保守&#13;&#10;○＋▲：製品はすべて東芝製・東芝が一部保守&#13;&#10;○＋●：製品はすべて東芝製・東芝がすべて保守&#13;&#10;△＋●：製品一部東芝製・東芝がすべて保守&#13;&#10;△＋▲：製品一部東芝製・東芝が一部保守&#13;&#10;×　　：すべて他社">○、△、▲、●、○＋▲、○＋●、△＋●、△＋▲、×</p>
										-->
											<p class="form-control-static" title="○　　：製品はすべて東芝製・保守はなし&#13;&#10;△　　：製品一部東芝製・保守なし&#13;&#10;▲　　：製品は他社・東芝が一部保守&#13;&#10;●　　：製品は他社・東芝がすべて保守&#13;&#10;○＋▲：製品はすべて東芝製・東芝が一部保守&#13;&#10;○＋●：製品はすべて東芝製・東芝がすべて保守&#13;&#10;△＋●：製品一部東芝製・東芝がすべて保守&#13;&#10;△＋▲：製品一部東芝製・東芝が一部保守&#13;&#10;×　　：すべて他社&#13;&#10;－　　：情報無し">○、△、▲、●、○＋▲、○＋●、△＋●、△＋▲、×、－</p>
										<!-- 2017/04/12 凡例追加 End -->										</div>
										<!-- /.col-xs-12 -->
									</div>
									<!-- /.row -->
									<div class="table-responsive">
										<table id="data_table" class="table table-striped custom3 custom6 cell-border compact" cellspacing="0">
											<thead>
												<tr>
													<th class="text-center label-nowrap com-title th_checkbox"><html:checkbox property="chkAllBuilding" indexed="false" onchange="changeChkAllBuilding();"/>&nbsp;対象</th><%-- 2017/04/17 システム改善17A_No7 (NPC)saito Mod --%>
													<th class="text-center label-nowrap com-title">建物名</th>
													<th class="text-center label-nowrap com-title">住所</th>
													<th class="text-center label-nowrap com-title">&nbsp;ターゲットリスト</th>
													<c:forEach var="comlist" items="${comDispList}" varStatus="status">
														<c:if test="${comlist.cmdDispFlg == 'T'}">
														<th class="text-center label-nowrap com-title" style="width:60px;min-width:60px">&nbsp;&nbsp;${f:h(comlist.cmdName)}</th>
													</c:if>
													</c:forEach>
												</tr>
											</thead>
											<tbody id="data_table_body">
												<c:forEach var="buildingList" items="${buildingList}" varStatus="status">
													<tr id="buirding_tr_${buildingList.seq}"  onClick="funcBuildingListClick(this, ${buildingList.seq});" onMouseOver="funcColorOver(this,${status.index})" onMouseOut="funcColorOut(this,${status.index})">
														<td class="td_center"><html:checkbox name="buildingList" property="deleteFlg" indexed="true" onchange="funcChangeDeleteFlg(this); funcOnChange();"/></td>
														<td>${f:h(buildingList.buildingName)}</td>
														<td>${f:h(buildingList.address)}</td>
														<td>
															<c:if test="${buildingList.cnt <= 0}">
																&nbsp;
															</c:if>
															<c:if test="${buildingList.cnt > 0}">
																<c:forEach var="targetListOther" items="${buildingList.targetListOther}" varStatus="statusTarget">
																	${f:h(targetListOther.tarTitle)}<br>
																</c:forEach>
															</c:if>
														</td>
														<c:if test="${comDispList[0].cmdDispFlg == 'T' }">
															<td class="text-center">
																<c:if test="${buildingList.buildingId == '0'}">
																	&nbsp;
																</c:if>
																<c:if test="${buildingList.buildingId != '0'}">
																	<c:choose>
																		<c:when test="${buildingList.elevator == '11'}">○＋●</c:when>
																		<c:when test="${buildingList.elevator == '12'}">○＋▲</c:when>
																		<c:when test="${buildingList.elevator == '13'}">○</c:when>
																		<c:when test="${buildingList.elevator == '21'}">△＋●</c:when>
																		<c:when test="${buildingList.elevator == '22'}">△＋▲</c:when>
																		<c:when test="${buildingList.elevator == '23'}">△</c:when>
																		<c:when test="${buildingList.elevator == '31'}">●</c:when>
																		<c:when test="${buildingList.elevator == '32'}">▲</c:when>
																		<c:when test="${buildingList.elevator == '33'}">×</c:when>
																		<c:otherwise>-</c:otherwise>
																	</c:choose>
																</c:if>
															</td>
															</c:if>
															<c:if test="${comDispList[1].cmdDispFlg == 'T' }">
															<td class="text-center">
																<c:if test="${buildingList.buildingId == '0'}">
																	&nbsp;
																</c:if>
																<c:if test="${buildingList.buildingId != '0'}">
																	<c:choose>
																		<c:when test="${buildingList.airConditioning == '11'}">○＋●</c:when>
																		<c:when test="${buildingList.airConditioning == '12'}">○＋▲</c:when>
																		<c:when test="${buildingList.airConditioning == '13'}">○</c:when>
																		<c:when test="${buildingList.airConditioning == '21'}">△＋●</c:when>
																		<c:when test="${buildingList.airConditioning == '22'}">△＋▲</c:when>
																		<c:when test="${buildingList.airConditioning == '23'}">△</c:when>
																		<c:when test="${buildingList.airConditioning == '31'}">●</c:when>
																		<c:when test="${buildingList.airConditioning == '32'}">▲</c:when>
																		<c:when test="${buildingList.airConditioning == '33'}">×</c:when>
																		<c:otherwise>-</c:otherwise>
																	</c:choose>
																</c:if>
															</td>
															</c:if>
															<c:if test="${comDispList[2].cmdDispFlg == 'T' }">
															<td class="text-center">
																<c:if test="${buildingList.buildingId == '0'}">
																	&nbsp;
																</c:if>
																<c:if test="${buildingList.buildingId != '0'}">
																	<c:choose>
																		<c:when test="${buildingList.powerSupply == '11'}">○＋●</c:when>
																		<c:when test="${buildingList.powerSupply == '12'}">○＋▲</c:when>
																		<c:when test="${buildingList.powerSupply == '13'}">○</c:when>
																		<c:when test="${buildingList.powerSupply == '21'}">△＋●</c:when>
																		<c:when test="${buildingList.powerSupply == '22'}">△＋▲</c:when>
																		<c:when test="${buildingList.powerSupply == '23'}">△</c:when>
																		<c:when test="${buildingList.powerSupply == '31'}">●</c:when>
																		<c:when test="${buildingList.powerSupply == '32'}">▲</c:when>
																		<c:when test="${buildingList.powerSupply == '33'}">×</c:when>
																		<c:otherwise>-</c:otherwise>
																	</c:choose>
																</c:if>
															</td>
														</c:if>
														<c:if test="${comDispList[3].cmdDispFlg == 'T' }">
															<td class="text-center">
																<c:if test="${buildingList.buildingId == '0'}">
																	&nbsp;
																</c:if>
																<c:if test="${buildingList.buildingId != '0'}">
																	<c:choose>
																		<c:when test="${buildingList.illumination == '11'}">○＋●</c:when>
																		<c:when test="${buildingList.illumination == '12'}">○＋▲</c:when>
																		<c:when test="${buildingList.illumination == '13'}">○</c:when>
																		<c:when test="${buildingList.illumination == '21'}">△＋●</c:when>
																		<c:when test="${buildingList.illumination == '22'}">△＋▲</c:when>
																		<c:when test="${buildingList.illumination == '23'}">△</c:when>
																		<c:when test="${buildingList.illumination == '31'}">●</c:when>
																		<c:when test="${buildingList.illumination == '32'}">▲</c:when>
																		<c:when test="${buildingList.illumination == '33'}">×</c:when>
																		<c:otherwise>-</c:otherwise>
																	</c:choose>
																</c:if>
															</td>
														</c:if>
<%-- 2017/08/17 EMSとその他を入れ替え Chg Start --%>
														<c:if test="${comDispList[4].cmdDispFlg == 'T' }">
															<td class="text-center">
																<c:if test="${buildingList.buildingId == '0'}">
																	&nbsp;
																</c:if>
																<c:if test="${buildingList.buildingId != '0'}">
																	<c:choose>
																		<c:when test="${buildingList.ems == '11'}">○＋●</c:when>
																		<c:when test="${buildingList.ems == '12'}">○＋▲</c:when>
																		<c:when test="${buildingList.ems == '13'}">○</c:when>
																		<c:when test="${buildingList.ems == '21'}">△＋●</c:when>
																		<c:when test="${buildingList.ems == '22'}">△＋▲</c:when>
																		<c:when test="${buildingList.ems == '23'}">△</c:when>
																		<c:when test="${buildingList.ems == '31'}">●</c:when>
																		<c:when test="${buildingList.ems == '32'}">▲</c:when>
																		<c:when test="${buildingList.ems == '33'}">×</c:when>
																		<c:otherwise>-</c:otherwise>
																	</c:choose>
																</c:if>
															</td>
														</c:if>
														<c:if test="${comDispList[5].cmdDispFlg == 'T' }">
															<td class="text-center">
																<c:if test="${buildingList.buildingId == '0'}">
																		&nbsp;
																</c:if>
																<c:if test="${buildingList.buildingId != '0'}">
																	<c:choose>
																		<c:when test="${buildingList.other == '11'}">○＋●</c:when>
																		<c:when test="${buildingList.other == '12'}">○＋▲</c:when>
																		<c:when test="${buildingList.other == '13'}">○</c:when>
																		<c:when test="${buildingList.other == '21'}">△＋●</c:when>
																		<c:when test="${buildingList.other == '22'}">△＋▲</c:when>
																		<c:when test="${buildingList.other == '23'}">△</c:when>
																		<c:when test="${buildingList.other == '31'}">●</c:when>
																		<c:when test="${buildingList.other == '32'}">▲</c:when>
																		<c:when test="${buildingList.other == '33'}">×</c:when>
																		<c:otherwise>-</c:otherwise>
																	</c:choose>
																</c:if>
															</td>
														</c:if>
<%-- 2017/08/17 EMSとその他を入れ替え Chg End --%>
														<html:hidden name="buildingList" property="buildingId" indexed="true" />				<!-- 建物ID -->
														<html:hidden name="buildingList" property="preDeleteFlg" indexed="true" />				<!-- 変更前削除フラグ -->
														<html:hidden name="buildingList" property="buildingName" indexed="true" />			    <!-- 建物名 -->
														<html:hidden name="buildingList" property="address" indexed="true" />				    <!-- 住所 -->
														<html:hidden name="buildingList" property="himoFlg" indexed="true" />				    <!-- 紐付フラグ -->
														<html:hidden name="buildingList" property="elevator" indexed="true" />				    <!-- 昇降機 -->
														<html:hidden name="buildingList" property="airConditioning" indexed="true" />		    <!-- 空調 -->
														<html:hidden name="buildingList" property="powerSupply" indexed="true" />			    <!-- 電源 -->
														<html:hidden name="buildingList" property="illumination" indexed="true" />			    <!-- 照明制御 -->
														<html:hidden name="buildingList" property="ems" indexed="true" />					    <!-- EMS 2017/08/17 Add -->
														<html:hidden name="buildingList" property="other" indexed="true" />					    <!-- その他 -->
														<html:hidden name="buildingList" property="com1" indexed="true" />                      <!-- EMS -->
														<html:hidden name="buildingList" property="com2" indexed="true" />                      <!-- 追加商材2 -->
														<html:hidden name="buildingList" property="com3" indexed="true" />                      <!-- 追加商材3 -->
														<html:hidden name="buildingList" property="com4" indexed="true" />                      <!-- 追加商材4 -->
														<html:hidden name="buildingList" property="com5" indexed="true" />                      <!-- 追加商材5 -->
														<html:hidden name="buildingList" property="com6" indexed="true" />                      <!-- 追加商材6 -->
														<html:hidden name="buildingList" property="com7" indexed="true" />                      <!-- 追加商材7 -->
														<html:hidden name="buildingList" property="com8" indexed="true" />                      <!-- 追加商材8 -->
														<html:hidden name="buildingList" property="com9" indexed="true" />                      <!-- 追加商材9 -->
														<html:hidden name="buildingList" property="com10" indexed="true" />                     <!-- 追加商材10 -->
														<html:hidden name="buildingList" property="cnt" indexed="true" />                       <!-- ターゲットリストカウント -->
														<!-- 2016/10/24 Add<S> -->
														<html:hidden name="buildingList" property="seq" indexed="true" />						<!-- seq -->
														<html:hidden name="buildingList" property="completionDate" indexed="true" />		    <!-- 完成時期 -->
														<html:hidden name="buildingList" property="owner" indexed="true" />					    <!-- 施主 -->
														<html:hidden name="buildingList" property="managementCompany" indexed="true" />		    <!-- 管理会社 -->
														<html:hidden name="buildingList" property="supplementaryInfo" indexed="true" />		    <!-- その他付帯情報 -->
														<html:hidden name="buildingList" property="tenantFlg" indexed="true" />				    <!-- 東芝テナントフラグ -->
														<html:hidden name="buildingList" property="elevatorMainte" indexed="true" />		    <!-- 昇降機の保守契約先 -->
														<html:hidden name="buildingList" property="airConditioningMainte" indexed="true" />	    <!-- 空調の保守契約先 -->
														<html:hidden name="buildingList" property="powerSupplyMainte" indexed="true" />		    <!-- 電源の保守契約先 -->
														<html:hidden name="buildingList" property="illuminationMainte" indexed="true" />	    <!-- 照明制御の保守契約先 -->
														<html:hidden name="buildingList" property="emsMainte" indexed="true" />			    <!-- EMSの保守契約先 2017/08/17 Add -->
														<html:hidden name="buildingList" property="otherMainte" indexed="true" />			    <!-- その他の保守契約先 -->
														<html:hidden name="buildingList" property="latitude" indexed="true" />				    <!-- 緯度 -->
														<html:hidden name="buildingList" property="longitude" indexed="true" />				    <!-- 経度 -->
														<html:hidden name="buildingList" property="pageCount" indexed="true" />				    <!-- ページ数 -->
														<html:hidden name="buildingList" property="bduName" indexed="true" />				    <!-- 建物用途 -->
														<html:hidden name="buildingList" property="buildingKbn" indexed="true" />               <!-- 建物区分 -->
														<html:hidden name="buildingList" property="commodityFlg" indexed="true"/>				<!-- TDS商材存在フラグ 2016/08/04 Add-->
														<html:hidden name="buildingList" property="AO" indexed="true" />					    <!-- A/O -->
														<html:hidden name="buildingList" property="GC" indexed="true" />					    <!-- G/C -->
														<html:hidden name="buildingList" property="SC" indexed="true" />					    <!-- S/C -->
<%-- 2017/05/08 商材詳細子画面化により削除 Start
														<html:hidden name="buildingList" property="pcdExhighVoltage" indexed="true" />          <!-- 特高 -->
														<html:hidden name="buildingList" property="pcdHighPressure" indexed="true" />           <!-- 高圧 -->
														<html:hidden name="buildingList" property="pcdLowPressure" indexed="true" />            <!-- 低圧 -->
														<html:hidden name="buildingList" property="pcdMotor" indexed="true" />                  <!-- モータ -->
														<html:hidden name="buildingList" property="pcdPrivatePowerGeneration" indexed="true" /> <!-- 発電機 -->
														<html:hidden name="buildingList" property="pcdCentralMonitoring" indexed="true" />      <!-- 中央監視 -->
														<html:hidden name="buildingList" property="pcdInstrumentation" indexed="true" />        <!-- 計装 -->
														<html:hidden name="buildingList" property="pcdTelemetry" indexed="true" />              <!-- ﾃﾚﾒｰﾀ -->
														<html:hidden name="buildingList" property="pcdWaterQualityMeter" indexed="true" />      <!-- 水質計器 -->
														<html:hidden name="buildingList" property="pcdLiftRopeway" indexed="true" />            <!-- ﾘﾌﾄ･ﾛｰﾌﾟｳｪｲ -->
														<html:hidden name="buildingList" property="pcdSludgeDryingMachine" indexed="true" />    <!-- 汚泥乾燥機（車） -->
														<html:hidden name="buildingList" property="pcdSolarPower" indexed="true" />             <!-- 太陽光発電 -->
														<html:hidden name="buildingList" property="pcdUps" indexed="true" />                    <!-- UPS -->
														<html:hidden name="buildingList" property="pcdDrive" indexed="true" />                  <!-- ドライブ -->
														<html:hidden name="buildingList" property="pcdOther" indexed="true" />                  <!-- その他 -->
 2017/05/08 商材詳細子画面化により削除 End --%>
														<!-- 2016/10/24 Add<E> -->
													</tr>
												</c:forEach>
											</tbody>
										</table>
									</div>
									<!-- /.table-responsive -->
									<div class="row">
										<div class="col-xs-12 td_right_page">
											<p class="form-control-static">${addPageLink}</p>
										</div>
									</div>
									<div class="row">
										<div class="col-xs-2 for_br  col-xs-offset-5">
											<input type="button" id="btnUpd" class="btn btn-success btn-block" value="登録" />
										</div>
									</div>
								</div>
							</div>
						</div>
					</div>
					<!-- 【建物一覧】 -->

					<!-- 【MAP】 2016/10/21 Add -->
					<div id="table-area1" class="row">
						 <!-- 【MAP】 -->
						 <div class="col-xs-7" id="mapArea">
							<div class="panel panel-primary ">
								<div class="panel-heading heading-max">
									<div class="row">
										<div class="col-xs-3">
											建物MAP
										</div>
										<div class="col-xs-9 td_right">
											<c:if test="${mapFlg == '1' }">
												<a id="map-up-div"  href="javascript:funcMapUp()"><i class="fa fa-chevron-circle-right fa-white" aria-hidden="true"></i></a>
												<a id="map-down-div"  href="javascript:funcMapDown()"><i class="fa fa-chevron-circle-left fa-white" aria-hidden="true"></i></a>
											</c:if>
										</div>
									</div>
								</div>
								<div class="panel-body col-eq-height">
									<div id="map_canvas" style="width:100%;height:875px"></div>
								</div>
								<!-- /.panel-body -->
							</div>
							<!-- /.panel -->

						</div>
						<!-- /.col-xs-7 -->
						<!-- 【MAP】 -->

						<!-- 【建物詳細】 -->
						<div class="col-xs-5 " id="buildingData">
							<div class="panel panel-primary ">
								<div class="panel-heading heading-max">
									建物詳細
								</div>
								<div class="panel-body col-eq-height">
									<div class="row">
										<div class="col-xs-12">
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon" style="height:55px;">ビル名</div>
														<div class="form-control-static row-min" id="infoName"></div>
													</div>
												</div>
											</div>
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon" style="height:55px;">住所</div>
														<div class="form-control-static row-min" id="infoAddress"></div>
													</div>
												</div>
											</div>
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">完成時期</div>
														<div class="form-control-static row-min" id="infoDate"></div>
													</div>
												</div>
											</div>
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">施主</div>
														<div class="form-control-static row-min" id="infoOwner"></div>
													</div>
												</div>
											</div>
											<!-- 2016/08/29 項目追加 Start -->
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">A/O</div>
														<div class="form-control-static row-min" id="infoAO"></div>
													</div>
												</div>
											</div>
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">G/C</div>
														<div class="form-control-static row-min" id="infoGC"></div>
													</div>
												</div>
											</div>
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">S/C</div>
														<div class="form-control-static row-min" id="infoSC"></div>
													</div>
												</div>
											</div>
											<!-- 2016/08/29 項目追加 End -->
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">管理会社</div>
														<div class="form-control-static row-min" id="infoCompany"></div>
													</div>
												</div>
											</div>
											<!--<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">昇降機納入有無<br>保守管理有無</div>
														<div class="row-min" id="infoFrontElevator">
														</div>
														<div class="row-min" id="infoBackElevator">
														</div>
													</div>
												</div>
											</div>
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">電源納入有無<br>保守管理有無</div>
														<div class="row-min" id="infoFrontPower"></div>
														<div class="row-min" id="infoBackPower"></div>
													</div>
												</div>
											</div>
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">空調納入有無<br>保守管理有無</div>
														<div class="row-min" id="infoFrontAir"></div>
														<div class="row-min" id="infoBackAir"></div>
													</div>
												</div>
											</div>
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">照明制御納入有無<br>保守管理有無</div>
														<div class="row-min" id="infoFrontIllumi"></div>
														<div class="row-min" id="infoBackIllumi"></div>
													</div>
												</div>
											</div>
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">その他納入有無<br>保守管理有無</div>
														<div class="row-min" id="infoFrontOther"></div>
														<div class="row-min" id="infoBackOther"></div>
													</div>
												</div>
											</div>-->
											<!--2016/07/05 Add Start -->
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">昇降機納入有無</div>
														<div class="form-control-static row-min row-min-width" id="infoFrontElevator"></div>
													</div>
													<div class="input-group">
														<div class="input-group-addon">保守管理有無</div>
														<div class="form-control-static row-min row-min-width" id="infoBackElevator"></div>
													</div>
												</div>
											</div>
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">電気設備納入有無</div>
														<div class="form-control-static row-min row-min-width" id="infoFrontPower"></div>
													</div>
													<div class="input-group">
														<div class="input-group-addon">保守管理有無</div>
														<div class="form-control-static row-min row-min-width" id="infoBackPower"></div>
													</div>
												</div>
											</div>
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">空調納入有無</div>
														<div class="form-control-static row-min row-min-width" id="infoFrontAir"></div>
													</div>
													<div class="input-group">
														<div class="input-group-addon">保守管理有無</div>
														<div class="form-control-static row-min row-min-width" id="infoBackAir"></div>
													</div>
												</div>
											</div>
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">照明制御納入有無</div>
														<div class="form-control-static row-min row-min-width" id="infoFrontIllumi"></div>
													</div>
													<div class="input-group">
														<div class="input-group-addon">保守管理有無</div>
														<div class="form-control-static row-min row-min-width" id="infoBackIllumi"></div>
													</div>
												</div>
											</div>
<%-- 2017/08/17 Add Start --%>
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">EMS納入有無</div>
														<div class="form-control-static row-min row-min-width" id="infoFrontEms"></div>
													</div>
													<div class="input-group">
														<div class="input-group-addon">保守管理有無</div>
														<div class="form-control-static row-min row-min-width" id="infoBackEms"></div>
													</div>
												</div>
											</div>
<%-- 2017/08/17 Add End --%>
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">その他納入有無</div>
														<div class="form-control-static row-min row-min-width" id="infoFrontOther"></div>
													</div>
													<div class="input-group">
														<div class="input-group-addon">保守管理有無</div>
														<div class="form-control-static row-min row-min-width" id="infoBackOther"></div>
													</div>
												</div>
											</div>
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">（TDS）商材詳細</div>
														<p class="form-control-static row-min" id="infoCommodityFlg">
														</p>
<%--
														<div class="form-control-static row-min">
                                                          <a id="detailLinkShow">詳細有<i class="fa fa-plus-circle"></i></a>
                                                          <a id="detailLinkHide">詳細有<i class="fa fa-minus-circle"></i></a>
                                                          <div id="detailLinkNone">詳細無</div>
                                                        </div>
--%>
													</div>
												</div>
											</div>
<%-- 2017/05/08 商材詳細子画面化により削除 Start
											<div id="detailArea" class="detail-area">
												<div class="form-inline">
													<div class="form-group">
														<div class="input-group">
															<div class="input-group-addon row-style">特高</div>
															<div class="form-control-static row-min row-min-width-TDS" id="infoExhighVoltage"></div>
														</div>
														<div class="input-group">
															<div class="input-group-addon  row-style">高圧</div>
															<div class="form-control-static row-min row-min-width-TDS" id="infoHighPressure"></div>
														</div>
													</div>
												</div>
												<div class="form-inline">
													<div class="form-group">
														<div class="input-group">
															<div class="input-group-addon row-style">低圧</div>
															<div class="form-control-static row-min row-min-width-TDS" id="infoLowPressure"></div>
														</div>
														<div class="input-group">
															<div class="input-group-addon row-style">モータ</div>
															<div class="form-control-static row-min row-min-width-TDS" id="infoMotor"></div>
														</div>
													</div>
												</div>
												<div class="form-inline">
													<div class="form-group">
														<div class="input-group">
															<div class="input-group-addon row-style">発電機</div>
															<div class="form-control-static row-min row-min-width-TDS" id="infoPrivatePowerGeneration"></div>
														</div>
														<div class="input-group">
															<div class="input-group-addon row-style">中央監視</div>
															<div class="form-control-static row-min row-min-width-TDS" id="infoCentralMonitoring"></div>
														</div>
													</div>
												</div>
												<div class="form-inline">
													<div class="form-group">
														<div class="input-group">
															<div class="input-group-addon row-style">計装</div>
															<div class="form-control-static row-min row-min-width-TDS" id="infoInstrumentation"></div>
														</div>
														<div class="input-group">
															<div class="input-group-addon row-style">ﾃﾚﾒｰﾀ</div>
															<div class="form-control-static row-min row-min-width-TDS" id="infoTelemetry"></div>
														</div>
													</div>
												</div>
												<div class="form-inline">
													<div class="form-group">
														<div class="input-group">
															<div class="input-group-addon row-style">水質計器</div>
															<div class="form-control-static row-min row-min-width-TDS" id="infoWaterQualityMeter"></div>
														</div>
														<div class="input-group">
															<div class="input-group-addon row-style">ﾘﾌﾄ･ﾛｰﾌﾟｳｪｲ</div>
															<div class="form-control-static row-min row-min-width-TDS" id="infoLiftRopeway"></div>
														</div>
													</div>
												</div>
												<div class="form-inline">
													<div class="form-group">
														<div class="input-group">
															<div class="input-group-addon row-style">汚泥乾燥機（車）</div>
															<div class="form-control-static row-min row-min-width-TDS" id="infoSludgeDryingMachine"></div>
														</div>
														<div class="input-group">
															<div class="input-group-addon row-style">太陽光発電</div>
															<div class="form-control-static row-min row-min-width-TDS" id="infoSolarPower"></div>
														</div>
													</div>
												</div>
												<div class="form-inline">
													<div class="form-group">
														<div class="input-group">
															<div class="input-group-addon row-style">UPS</div>
															<div class="form-control-static row-min row-min-width-TDS" id="infoUps"></div>
														</div>
														<div class="input-group">
															<div class="input-group-addon row-style">ドライブ</div>
															<div class="form-control-static row-min row-min-width-TDS" id="infoDrive"></div>
														</div>
													</div>
												</div>
												<div class="form-inline">
													<div class="form-group">
														<div class="input-group">
															<div class="input-group-addon row-style">その他</div>
															<div class="form-control-static row-min row-min-width-TDS" id="infoOther"></div>
														</div>
													</div>
												</div>
											</div>
 2017/05/08 商材詳細子画面化により削除 End --%>
											<!--2016/07/05 Add End -->
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">その他付帯情報</div>
														<p class="row-min" id="infoSupple">
														</p>
													</div>
												</div>
											</div>
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">東芝テナント有無</div>
														<p class="form-control-static row-min" id="infoTenantFlg">
														</p>
													</div>
												</div>
											</div>
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">昇降機保守契約先</div>
														<p class="form-control-static row-min" id="infoElevatorMainte">
														</p>
													</div>
												</div>
											</div>
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">電気設備保守契約先</div>
														<p class="form-control-static row-min" id="infoPowerMainte">
														</p>
													</div>
												</div>
											</div>
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">空調保守契約先</div>
														<div class="form-control-static row-min" id="infoAirMainte"></div>
													</div>
												</div>
											</div>
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">照明制御保守契約先</div>
														<div class="form-control-static row-min" id="infoIllumiMainte"></div>
													</div>
												</div>
											</div>
<%-- 2017/08/17 Add Start --%>
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">EMS保守契約先</div>
														<div class="form-control-static row-min" id="infoEmsMainte"></div>
													</div>
												</div>
											</div>
<%-- 2017/08/17 Add End --%>
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">その他保守契約先</div>
														<div class="form-control-static row-min" id="infoOtherMainte"></div>
													</div>
												</div>
											</div>
											<div class="form-inline">
												<div class="form-group">
													<div class="input-group">
														<div class="input-group-addon">建物用途</div>
														<div class="form-control-static row-min" id="infoBduName"></div>
													</div>
												</div>
											</div>
										</div>
									</div>
								</div>
							</div>
						</div>
					</div>
					<!-- 【建物詳細】 -->

					<div class="row">
						<div class="btn-br"></div>
					</div>
					<!-- Hidden -->
					<input type="hidden" name="scroll" value="" />		<!-- スクロールバーの高さ -->
					<input type="hidden" name="window" value="" />		<!-- ウィンドウの高さ -->
					<input type="hidden" name="screen" value="" />		<!-- スクリーンの高さ -->
					<input type="hidden" name="height" value="" />		<!-- 高さ -->
					<html:hidden property="errorMessage"/>				<!-- エラーハンドリング対応 -->
					<html:hidden property="buildingId"/>				<!-- 建物ID -->
					<html:hidden property="select" />					<!-- 選択行 -->
					<html:hidden property="preScreen"/>					<!-- 前画面コード -->
					<html:hidden property="styleFlg"/>					<!-- スタイルシート用フラグ -->
					<html:hidden property="searchOpenFlg" />			<!-- 「詳細な検索条件」状態用フラグ -->
					<html:hidden property="addCurrentPage"/>			<!-- 現ページ -->
					<html:hidden property="addTotalCount"/>				<!-- 総件数 -->
					<html:hidden property="preStyleFlg"/>				<!-- スタイルシート用フラグ（保持） -->
					<html:hidden property="preSearchOpenFlg" />			<!-- 「詳細な検索条件」状態用フラグ（保持） -->
					<html:hidden property="resetFlg"/>					<!-- リセットフラグ -->
					<html:hidden property="preBuildingSearchName"/>		<!-- 建物名（保持） -->
					<html:hidden property="prePrefectures"/>			<!-- 地域（都道府県）（保持） -->
					<html:hidden property="preCity"/>						<!-- 地域（市区町村）（保持） -->
					<html:hidden property="preAddress"/>				<!-- 住所（保持） -->
					<html:hidden property="preCompDateFromYear"/>		<!-- 完成時期FromYear（保持） -->
					<html:hidden property="preCompDateFromMonth"/>		<!-- 完成時期FromMonth（保持） -->
					<html:hidden property="preCompDateToYear"/>			<!-- 完成時期ToYear（保持） -->
					<html:hidden property="preCompDateToMonth"/>		<!-- 完成時期ToMonth（保持） -->
					<html:hidden property="preProgressYear"/>			<!-- 完成からの経過年数（保持） -->
					<html:hidden property="prePoint"/>					<!-- 拠点からの距離(拠点)（保持） -->
					<html:hidden property="preRange"/>					<!-- 拠点からの距離(km)（保持） -->
					<html:hidden property="preCommodity"/>				<!-- 商材分類（保持） -->
					<html:hidden property="preSElevator"/>				<!-- 商材（昇降機）（保持） -->
					<html:hidden property="preSAircon"/>				<!-- 商材（空調）（保持） -->
					<html:hidden property="preSPower"/>					<!-- 商材（電気設備）（保持） -->
					<html:hidden property="preSLight"/>					<!-- 商材（照明制御）（保持） -->
					<html:hidden property="preSOther"/>					<!-- 商材（その他）（保持） -->
					<html:hidden property="preSEms"/>              		<!-- 商材（EMS）（保持）2016/07/11 Add -->
					<html:hidden property="preHElevator"/>				<!-- 保守（昇降機）（保持） -->
					<html:hidden property="preHAircon"/>				<!-- 保守（空調）（保持） -->
					<html:hidden property="preHPower"/>					<!-- 保守（電気設備）（保持） -->
					<html:hidden property="preHLight"/>					<!-- 保守（照明制御）（保持） -->
					<html:hidden property="preHOther"/>					<!-- 保守（その他）（保持） -->
					<html:hidden property="preHEms"/>               	<!-- 保守（EMS）（保持）2016/07/11 Add -->
					<html:hidden property="preBuildUse"/>				<!-- 建物用途（保持） -->
					<html:hidden property="preScale"/>					<!-- 規模感（内容）（保持） -->
					<html:hidden property="preScaleSign"/>				<!-- 規模感（等号）（保持） -->
					<html:hidden property="preSelect"/>					<!-- 選択行（保持） -->
					<html:hidden property="preBuildUseComp"/>       	<!-- 各社建物用途（保持）2016/07/05 Add -->
					<html:hidden property="preFloorSpace"/>				<!-- 建物延床面積(㎡)（内容）（保持）2017/04/13 Add -->
					<html:hidden property="preFloorSpaceSign"/>			<!-- 建物延床面積(㎡)（等号）（保持）2017/04/13 Add -->
					<html:hidden property="preSOwner"/>					<!-- 施主（保持）2017/04/13 Add -->
					<html:hidden property="preSMainte"/>				<!-- 保守契約先（保持）2017/04/13 Add -->
					<html:hidden property="tenantFlg"/>             	<!-- テナント有り無し 2016/07/07 Add -->
					<html:hidden property="preTenantName"/>         	<!-- テナントグループ会社名（保持）2016/07/07 Add -->
					<html:hidden property="preTenantRyaku"/>        	<!-- テナントグループ会社略称（保持）2016/07/07 Add -->
					<html:hidden property="preTenantFlg"/>          	<!-- テナント有り無し（保持）2016/07/07 Add -->
					<html:hidden property="mapFlg"/>                	<!-- 地図表示(遷移用) 2016/07/14 Add -->
					<input type="hidden" name="changeFlg" value="" />	<!-- 変更フラグ -->
					<input type="hidden" name="changeFlgTargetDel" value="" />	<!-- 変更フラグ (登録済建物一覧削除用)-->
					<input type="hidden" name="changeFlgTargetUp" value="" />	<!-- 変更フラグ (登録済建物一覧更新用)-->
					<input type="hidden" name="changeFlgTargetList" value="" />	<!-- 変更フラグ (ターゲットリストの作成者、対応開始日、対応終了日、詳細の更新用)--><%-- 2017/04/12 システム改善17A_No2 (NPC)saito Add --%>
					<html:hidden property="tagCurrentPage"/>			<!-- 現ページ(保持) -->
					<html:hidden property="preHisFlg"/>					<!-- 検索区分（保持） -->
					<!-- 2016/08/09 (TDS)商材詳細検索条件子画面追加対応 -->
					<html:hidden property="pcdExhighVoltage"/>          <!-- 特高 -->
					<html:hidden property="pcdHighPressure"/>           <!-- 高圧 -->
					<html:hidden property="pcdLowPressure"/>            <!-- 低圧 -->
					<html:hidden property="pcdMotor"/>                  <!-- モータ -->
					<html:hidden property="pcdPrivatePowerGeneration"/> <!-- 発電機 -->
					<html:hidden property="pcdCentralMonitoring"/>      <!-- 中央監視 -->
					<html:hidden property="pcdInstrumentation"/>        <!-- 計装 -->
					<html:hidden property="pcdTelemetry"/>              <!-- ﾃﾚﾒｰﾀ -->
					<html:hidden property="pcdWaterQualityMeter"/>      <!-- 水質計器 -->
					<html:hidden property="pcdLiftRopeway"/>            <!-- ﾘﾌﾄ･ﾛｰﾌﾟｳｪｲ -->
					<html:hidden property="pcdSludgeDryingMachine"/>    <!-- 汚泥乾燥機（車） -->
					<html:hidden property="pcdSolarPower"/>             <!-- 太陽光発電 -->
					<html:hidden property="pcdUps"/>                    <!-- UPS -->
					<html:hidden property="pcdDrive"/>                  <!-- ドライブ -->
					<html:hidden property="pcdOther"/>                  <!-- その他 -->
					<html:hidden property="andOr"/>						<!-- (TDS)商材AND OR -->
					<!-- 2016/09/07 Add -->
					<html:hidden property="targetCurrentPage"/>			<!-- 現ページ(ターゲット登録済み一覧) -->
					<html:hidden property="targetTotalCount"/>			<!-- 総件数(ターゲット登録済み一覧) -->
					<html:hidden property="targetPageLink"/>			<!-- ページング(ターゲット登録済み一覧) -->
					<html:hidden property="addPageLink"/>				<!-- ページング(検索結果一覧) -->
					<html:hidden property="targetRef"/>					<!-- ターゲット登録済み一覧部分更新用 -->
					<html:hidden property="buildingIdTarget"/>			<!-- 選択している建物ID(ターゲット登録済み一覧) -->
					<!-- 2016/10/21 Add -->
					<html:hidden property="hopeFlgSort"/>				<!-- 脈ソート --><%-- 2017/04/17 システム改善17A_No5 (NPC)saito Add --%>
					<c:forEach var="mapList" items="${mapList}" varStatus="idx"  >
						<html:hidden name="mapList" property="seq" indexed="true" />
						<html:hidden name="mapList" property="buildingId" indexed="true" />
						<html:hidden name="mapList" property="buildingName" indexed="true" />
						<html:hidden name="mapList" property="latitude" indexed="true" />
						<html:hidden name="mapList" property="longitude" indexed="true" />
						<html:hidden name="mapList" property="pageCount" indexed="true" />
						<html:hidden name="mapList" property="preDeleteFlg" indexed="true" /><%-- 2017/04/17 システム改善17A_No5 (NPC)saito Add --%>
					</c:forEach>
					<input type="hidden" name="select_2" value="" />	<!-- 選択行 --><%-- 2017/04/17 (NPC)masaki Add --%>
					<input type="hidden" name="mapFlg_2" value="" />	<!-- 地図表示 --><%-- 2017/04/17 (NPC)masaki Add --%>
					</div>

<%-- 2017/08/17 Add Start --%>
					<html:hidden property="ido"/><!-- 拠点からの距離(緯度) -->
					<html:hidden property="keido"/><!-- 拠点からの距離(経度) -->
					<html:hidden property="preIdo"/>
					<html:hidden property="preKeido"/>
<%-- 2017/08/17 Add End --%>
				</s:form>
			</div>
			<!-- /.page-wrapper -->
		</div>
		<!-- /.wrapper -->
	</body>
</html>
