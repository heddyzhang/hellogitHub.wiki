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


'' 英字変換マスタ図番コレクション情報に変換
'' CreateDate:2018/07/06
'' UpdateDate:
''----------------------------------------------------------------------------------------------------
'Public Function convToChangeZbnCol(ByVal rs As ADODB.Recordset)
'    Dim colChangeMst As New Collection
'    Dim changeZbnItem As changeMstZbnItem
'
'    Do Until rs.EOF
'        '図番
'
'        '個品名称
'        changeZbnItem.bhnmei = NVL(rs.Fields("ZBN"))
'        '個品名称（英語）
'        changeZbnItem.bhnmeie = NVL(rs.Fields("ZBN"))
'        '記事
'
'        colChangeMst.Add Item:=changeZbnItem
'    Loop
'
'    Set convToChangeZbnCol = colChangeMst
'End Fun






