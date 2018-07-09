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
全シート全選択、locked check のゾグ
createNewLines
        Cells(i, COL_行).Locked = True
        Cells(i, COL_図面番号).Locked = False

initZbnChange,doubleclick,search,update
ActiveSheet.Unprotect
ActiveSheet.protect

'----------------------------------------------------------------------------------------------------
' 英字変換マスタ存在チェック
' CreateDate:2018/07/06
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Private Function isExistChangeZbn(ByVal zbn As String, ByVal prtgrp As String) As Boolean
    Dim strSql As String
    Dim rs As New ADODB.Recordset
    
    '英字変換マスタ存在チェックするSQL文作成
    strSql = "SELECT COUNT(*) AS CNT FROM THM_RBNMA537 WHERE "

    '図番
    strSql = strSql & " ZBN = '" & zbn & "'"
    
    'パートグループ
    strSql = strSql & " AND PRTGRP = '" & prtgrp & "'"
         
    '英字変換マスタデータ件数取得
    Set rs = GetRecBySql(strSql)
    
    '該当データが存在する場合
    If rs.Fields("CNT") > 0 Then
        isExistChangeZbn = True
    Else
        isExistChangeZbn = False
    End If
End Function