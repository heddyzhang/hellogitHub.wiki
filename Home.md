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


NVL( (SELECT MAX(CMD_COMMODITY_SEQ) FROM CSS_T_COMMODITY WHERE CMD_BUILDING_ID = ?) , 0) + 1 \n"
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

Public Sub setPtnCode(strPtnCode As String)
    Dim selectedIndex As Integer
    Dim i As Integer
    
    For i = 1 To ptnCodeList.Count
       If ptnCodeList(i) = strPtnCode Then
          selectedIndex = i
          Exit For
       End If
       
    Next ptnCode
    
    ThisWorkbook.Worksheets("登録").Shapes("ListBox_Pattern").DrawingObject.ListIndex = selectedIndex
End Sub