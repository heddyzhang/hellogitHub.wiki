div.table-responsive 响应式表格 响应式滚动条

table.table-striped 隔行换色

form
div.form-group 两个相邻form-group之间会换行并有间距
input.form-control

div.form-inline
对所有子元素的form-control其影响排成一行

id="activity_${buildingListTarget.buildingId}"

//onBuildingTableClickに追加
//f.buildingName.value = buildingName;

buildingname = document.getElementById("selectedBuildingName").innerHTML;
window.opener.onBuildingTableClick(f.buildingId.value, "");

window.opener.funcRefActivity(f.buildingId.value);
		function funcRefActivity(buildingId){
			if(buildingId!= ""){

				var select = $(':hidden[name="selectList"]').val();
				document.getElementById("activity_" + buildingId).innerHTML = "<td class='td_center'><input type='button' class='btn btn-success btn-xs' value='有' onClick='return onBuildingTableClick(" + buildingId + ",\"" + buildingName + "\")'></td>"
			}
		}