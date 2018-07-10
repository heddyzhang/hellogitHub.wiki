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
'----------------------------------------------------------------------------------------------------
' マスタ編集品名処理用モジュール
' CreateDate:2018/07/11
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Option Explicit

'行設定
Public Const ROW_個品名称_COND2 = 7
Public Const ROW_個品名称英語_COND2 = 9
Public Const ROW_記事_COND2 = 11
Public Const ROW_FORMAT2 = 1                                '格式化行
Public Const ROW_START2 = 15                                '出力開始行

'カラム設定
Public Const COL_個品名称_COND2 = 5
Public Const COL_個品名称英語_COND2 = 5
Public Const COL_記事_COND2 = 5
Public Const COL_FORMAT_START2 = 26                         '格式化開始列
Public Const COL_FORMAT_END2 = 31                           '格式化終了列
Public Const COL_選択2 = 2
Public Const COL_行2 = 3
Public Const COL_個品名称2 = 4
Public Const COL_個品名称英語2 = 5
Public Const COL_記事2 = 6

'隠しカラム設定
Public Const COL_HID_個品名称変更前 = 7
Public Const COL_HID_個品名称英語変更前 = 8
Public Const COL_HID_記事変更前 = 9
Public Const COL_HID_個品名称変更前検索用 = 10
Public Const COL_HID_個品名称英語変更前検索用 = 11
Public Const COL_HID_記事変更前検索用 = 12
Public Const COL_HID_最終更新日 = 13
Public Const COL_HID_新規フラグ = 14
Public Const COL_HID_変更フラグ = 15
Public Const COL_HID_選択フラグ = 16

'----------------------------------------------------------------------------------------------------
' 初期化
' CreateDate:2018/07/05
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Public Sub initZbnChange()
    Dim i As Integer
   
    On Error GoTo ErrorHandler
    
    'シートの保護を解除
    ActiveSheet.Unprotect
    
    '初期位置を設定
    Cells(ROW_個品名称_COND2, COL_個品名称_COND2).Select
    
    '検索条件は全て空欄とする
    '個品名称（検索条件）
    Cells(ROW_個品名称_COND2, COL_個品名称_COND2).Value = ""
    '個品名称（英字）（検索条件）
    Cells(ROW_個品名称英語_COND2, COL_個品名称英語_COND2).Value = ""
    '記事（検索条件）
    Cells(ROW_記事_COND2, COL_記事_COND2).Value = ""
    
    '一覧内容をクリア
    Call clearData
    
    '空行設定
    Call createNewLines(ROW_START2)
    
    'シートを保護
    ActiveSheet.Protect
    
    Exit Sub
    
ErrorHandler:
    MsgBox "英字変換マスタ初期化処理時エラーが発生しました。" & vbCrLf & Err.Description, vbOKOnly + vbCritical, MSG_TITLE
    End
End Sub

'----------------------------------------------------------------------------------------------------
' 新規行作成
' CreateDate:2018/07/10
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Public Sub createNewLinesBhn(ByVal startRow As Integer)
    Dim i As Integer
    
    '新規入力できる行数を作成
    For i = startRow To startRow + INPUT_LINES - 1
        '格式化行を新規入力行へ貼り付け
        Range(Cells(ROW_FORMAT2, COL_FORMAT_START2), Cells(ROW_FORMAT2, COL_FORMAT_END2)).Copy Range(Cells(i, COL_選択2), Cells(i, COL_記事2))
        '行番号
        Cells(i, COL_行2).Value = i - ROW_START + 1
        '行番号を編集不可
        Cells(i, COL_行2).Locked = True
        '個品名称を編集可能
        Cells(i, COL_個品名称2).Locked = False
        
        '新規フラグを「1」で設定
        Cells(i, COL_HID_新規フラグ2).Value = 1
        '変更フラグを「0」で設定
        Cells(i, COL_HID_変更フラグ2).Value = 0
    Next i

End Sub


