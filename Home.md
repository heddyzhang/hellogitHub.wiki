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
' 検索ボタンを押下時
' CreateDate:2018/07/06
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Private Sub cmdSearch_Click()
    Dim strZbn As String
    Dim strConvZbn As String
    Dim i_zbn As String
    Dim o_zbn1 As String
    Dim o_zbn2 As String
    Dim o_zbn3 As String
    Dim o_zbn3_pg As String
    Dim o_zbn4 As String
    Dim o_zbn4_pg As String
    Dim zbn As String
    Dim zbnPg As String
    
    On Error GoTo Err
        
    '図番変換前
    strZbn = Cells(ROW_図番_COND, COL_図番_COND).Value
    '図番に半角英数字以外が入力されている場合
    If Not IsHankaku(strZbn) Then
    
        MsgBox "図番は半角英数字を入力してください", vbOKOnly + vbCritical, MSG_TITLE
        '処理を中止する
        End
    End If
    
    '図番を大文字に変換する
    strConvZbn = StrConv(strZbn, vbUpperCase)
    '図番変換後
    Cells(ROW_図番_COND, COL_図番_COND).Value = strConvZbn
    
    'DB接続
    If Not DbConnect Then End
   
    '処理結果が「0」の場合
    If Exec_PKG_DDV99_SV_ZBN_CNV(i_zbn, o_zbn1, o_zbn2, o_zbn3, o_zbn3_pg, o_zbn4, o_zbn4_pg) = 0 Then
        
        '図番: 上記で取得した図番４
        zbn = o_zbn4
        'パートグループ: 上記で取得したパートグループ4
        zbnPg = o_zbn4_pg
    
    '処理結果が「0」以外の場合
    Else
        '図番：入力した図面番号の１桁目から９桁分
        zb = Mid$(strConvZbn, 1, 9)
        'パートグループ: 入力した図面番号の10桁目から4桁分
        pg = Mid$(strConvZbn, 10, 4)
    End If
        
    'DB切断
    DBClose
    
    Exit Sub
Err:
    MsgBox "検索ボタンを押下時エラーが発生しました。" & vbCrLf & Err.Description, vbOKOnly + vbCritical, MSG_TITLE
    'DB切断
    DBClose
End Sub




'----------------------------------------------------------------------------------------------------
' マスタ編集図番処理用モジュール
' CreateDate:2018/07/05
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Option Explicit

'行設定
Public Const ROW_図番_COND = 5
Private Const ROW_個品名称_COND = 7
Private Const ROW_個品名称英語_COND = 9
Private Const ROW_記事_COND = 11
Private Const ROW_FORMAT = 1                                '格式化行
Private Const ROW_START = 15                                '出力開始行

'カラム設定
Public Const COL_図番_COND = 5
Private Const COL_個品名称_COND = 5
Private Const COL_個品名称英語_COND = 5
Private Const COL_記事_COND = 5
Private Const COL_FORMAT_START = 26                         '格式化開始列
Private Const COL_FORMAT_END = 31                           '格式化終了列
Private Const COL_選択 = 2
Private Const COL_行 = 3
Private Const COL_図面番号 = 4
Private Const COL_個品名称 = 5
Private Const COL_個品名称英語 = 6
Private Const COL_記事 = 7

'隠しカラム設定
Private Const COL_HID_個品名称変更前 = 8
Private Const COL_HID_個品名称英語変更前 = 9
Private Const COL_HID_記事変更前 = 10
Private Const COL_HID_最終更新日 = 11
Private Const COL_HID_新規フラグ = 12
Private Const COL_HID_変更フラグ = 13



'----------------------------------------------------------------------------------------------------
' 初期化
' CreateDate:2018/07/05
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Public Sub initZbnChange()
    Dim i As Integer
   
    On Error GoTo Err

    '初期位置を設定
    Cells(ROW_図番_COND, COL_図番_COND).Select
    
    '検索条件は全て空欄とする
    '図面番号（検索条件）
    Cells(ROW_図番_COND, COL_図番_COND).Value = ""
    '個品名称（検索条件）
    Cells(ROW_個品名称_COND, COL_個品名称_COND).Value = ""
    '個品名称（英字）（検索条件）
    Cells(ROW_個品名称英語_COND, COL_個品名称英語_COND).Value = ""
    '記事（検索条件）
    Cells(ROW_記事_COND, COL_記事_COND).Value = ""
    
    '一覧内容をクリア
    Call clearData
    
    '空行設定
    Call createNewLines(ROW_START)
    
    Exit Sub
    
Err:
    MsgBox "英字変換マスタ初期化処理時エラーが発生しました。" & vbCrLf & Err.Description, vbOKOnly + vbCritical, MSG_TITLE
    End
End Sub

'----------------------------------------------------------------------------------------------------
' 一覧内容を空白にする
' CreateDate:2018/07/05
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Public Sub clearData()
    Dim endRow As Integer
    Dim endCol As Integer
    
    '最終行
    endRow = Worksheets(SHEET_ZBN_CHANGE).UsedRange.Rows.Count
    '最終列
    endCol = Worksheets(SHEET_ZBN_CHANGE).UsedRange.Columns.Count
    '内容をクリア
    Range(Cells(ROW_START, 1), Cells(endRow, endCol)).Clear
    '背景色をクリア
    Range(Cells(ROW_START, 1), Cells(endRow, endCol)).Interior.Color = RGB(216, 216, 216)
End Sub

'----------------------------------------------------------------------------------------------------
' 新規行作成
' CreateDate:2018/07/05
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Public Sub createNewLines(ByVal startRow As Integer)
    Dim i As Integer
    
    '新規入力できる行数を作成
    For i = startRow To startRow + INPUT_LINES - 1
        '格式化行を新規入力行へ貼り付け
        Range(Cells(ROW_FORMAT, COL_FORMAT_START), Cells(ROW_FORMAT, COL_FORMAT_END)).Copy Range(Cells(i, COL_選択), Cells(i, COL_記事))
        '行番号
        Cells(i, COL_行).Value = i - ROW_START + 1
        '新規フラグを「1」で設定
        Cells(i, COL_HID_新規フラグ).Value = 1
        '変更フラグを「0」で設定
        Cells(i, COL_HID_変更フラグ).Value = 0
    Next i

End Sub

'----------------------------------------------------------------------------------------------------
' 英字変換マスタ処理共通モジュール
' CreateDate:2018/07/05
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Option Explicit

'行設定

'カラム設定
Public Const SHEET_ZBN_CHANGE = "マスタ編集図番"    'マスタ編集図番シート名
Public Const INPUT_LINES = 5                        '新規で入力できる行数
Public Const MSG_TITLE = "英字変換マスタ処理"       'メッセージボックスのタイトル

'----------------------------------------------------------------------------------------------------
' '半角英数字かどうかのチェック
' CreateDate:2018/07/06
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Public Function IsHankaku(ByVal strText As String) As Boolean
    Dim cnt As Integer
    Dim asccode As Integer
    
    'ループカウント用変数に初期値1をセット
    cnt = 1
    
    '文字列の文字数分だけループ処理
    Do While cnt <= Len(strText)
    
        'Asc関数を使用して、任意の文字の文字コードを取得
        asccode = Asc(Mid(strText, cnt, 1))
        
        '取得した文字コードが半角英数字かどうかチェック
        If (asccode >= 48 And asccode <= 57) Or (asccode >= 65 And asccode <= 90) Or (asccode >= 97 And asccode <= 122) Then
        
            '半角英数字ならば
        
        Else
        
            '半角英数字以外であれば
            IsHankaku = False
            Exit Function
        End If
    
        'ループ用変数のカウントアップ
        cnt = cnt + 1
    
    Loop

    IsHankaku = True
End Function


'----------------------------------------------------------------------------------------------------
' 図番コンバート（THM_PKG_DDV99_SV.ZBN_CNV)を実行
    'I_ZBN   IN  画面上の図面番号　※大文字変換
    'O_ZBN1  OUT 図番１
    'O_ZBN2  OUT 図番２
    'O_ZBN3  OUT 図番３
    'O_ZBN3_PG   OUT パートグループ３
    'O_ZBN4  OUT 図番４
    'O_ZBN4_PG   OUT パートグループ４
    'O_RET   OUT 処理結果（0:正常,0以外:異常）
' CreateDate:2018/07/06
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Public Function Exec_PKG_DDV99_SV_ZBN_CNV(ByVal iZbn As String, ByVal o_zbn1 As String, ByRef o_zbn2 As String, ByRef o_zbn3 As String, ByRef o_zbn3_pg As String, ByRef o_zbn4 As String, ByRef o_zbn4_pg As String) As Integer

    On Error GoTo DBERR

     Dim myCmd As New ADODB.Command
     Dim ADOPrm As New ADODB.Parameter
     Dim myRs As New ADODB.Recordset
     
     'Commandオブジェクトの生成と設定
     myCmd.ActiveConnection = gCN
     myCmd.CommandType = adCmdStoredProc
     myCmd.CommandText = "THM_PKG_DDV99_SV.ZBN_CNV"
     
     'Parameteオブジェクトの生成と設定
     Set ADOPrm = myCmd.CreateParameter("I_ZBN", adVarChar, adParamInput, Len(iZbn), iZbn) '図面番号
     myCmd.Parameters.Append ADOPrm
     'myCmd.Parameters("I_ZBN").Value = UCase$(inZumenno)
     
     Set ADOPrm = myCmd.CreateParameter("O_ZBN1", adVarChar, adParamOutput, 13)            '図番１
     myCmd.Parameters.Append ADOPrm
     
     Set ADOPrm = myCmd.CreateParameter("O_ZBN2", adVarChar, adParamOutput, 13)            '図番２
     myCmd.Parameters.Append ADOPrm
    
     Set ADOPrm = myCmd.CreateParameter("O_ZBN3", adVarChar, adParamOutput, 13)            '図番３
     myCmd.Parameters.Append ADOPrm
    
     Set ADOPrm = myCmd.CreateParameter("O_ZBN3_PG", adVarChar, adParamOutput, 4)          'パートグループ３
     myCmd.Parameters.Append ADOPrm
    
     Set ADOPrm = myCmd.CreateParameter("O_ZBN4", adVarChar, adParamOutput, 13)            '図番４
     myCmd.Parameters.Append ADOPrm
    
     Set ADOPrm = myCmd.CreateParameter("O_ZBN4_PG", adVarChar, adParamOutput, 4)          'パートグループ４
     myCmd.Parameters.Append ADOPrm
    
     Set ADOPrm = myCmd.CreateParameter("O_RET", adInteger, adParamOutput)                 '処理結果
     myCmd.Parameters.Append ADOPrm
     
     'ストアドプロシジャの実行
     Set myRs = New ADODB.Recordset
     Set myRs = myCmd.Execute


     o_zbn1 = NVL(myCmd.Parameters("O_ZBN1"))
     o_zbn2 = NVL(myCmd.Parameters("O_ZBN2"))
     o_zbn3 = NVL(myCmd.Parameters("O_ZBN3"))
     o_zbn3_pg = NVL(myCmd.Parameters("O_ZBN3_PG"))
     o_zbn4 = NVL(myCmd.Parameters("O_ZBN4"))
     o_zbn4_pg = NVL(myCmd.Parameters("O_ZBN4_PG"))
     
     PKG_DDV99_SV_ZBN_CNV = myCmd.Parameters("O_RET").Value
     
     Exit Function
DBERR:

    MsgBox "図番コンバート（THM_PKG_DDV99_SV.ZBN_CNV)を実行時エラーが発生しました。" & vbCrLf & Err.Description, vbOKOnly + vbCritical, MSG_TITLE
    DBClose
    End
End Function
