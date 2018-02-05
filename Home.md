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
