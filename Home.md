http://www.geekpage.jp/web/google-maps-api/
div.table-responsive 响应式表格 响应式滚动条

table.table-striped 隔行换色

form
div.form-group 两个相邻form-group之间会换行并有间距
input.form-control

div.form-inline
对所有子元素的form-control其影响排成一行

form-groupにrowクラスを同様の機能が付与されます。なのでrowクラスを別途記述する必要はありません

String.format("<a href='javascript:tomailhistory(%s,%d)'>", datatime,i);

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
                    $('#asd').text("");
                    $(".userlist :checkbox:checked").each(function(){
                        var $user = $(this).next();
                        result+=$user.text()+',';
                    });

                    if(result!=""){
                        result=result.substring(0,result.lastIndexOf(','));
                    }
                    $('#asd').text(result);
                   // var $value=$(this).next();
                   // alert($value.text());
                });
            }
        );
    </script>
</head>
<body>
<div class="userlist">
    <input id="58" type="checkbox" name="58" />bumen1:<span>aa sir</span><br>
    <input id="59" type="checkbox" name="59" />bumen2:<span>bb sir </span><br>
    <input id="60" type="checkbox" name="59" />bumen3:<span>bb sir</span>
</div>

<div id="asd"></div>
</body>
</html>
