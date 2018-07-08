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
' マスタ編集図番処理用モジュール
' CreateDate:2018/07/05
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Option Explicit

'行設定
Public Const ROW_図番_COND = 5
Public Const ROW_個品名称_COND = 7
Public Const ROW_個品名称英字_COND = 9
Public Const ROW_記事_COND = 11
Public Const ROW_FORMAT = 1                                '格式化行
Public Const ROW_START = 15                                '出力開始行

'カラム設定
Public Const COL_図番_COND = 5
Public Const COL_個品名称_COND = 5
Public Const COL_個品名称英字_COND = 5
Public Const COL_記事_COND = 5
Public Const COL_FORMAT_START = 26                         '格式化開始列
Public Const COL_FORMAT_END = 31                           '格式化終了列
Public Const COL_選択 = 2
Public Const COL_行 = 3
Public Const COL_図面番号 = 4
Public Const COL_個品名称 = 5
Public Const COL_個品名称英語 = 6
Public Const COL_記事 = 7

'隠しカラム設定
Public Const COL_HID_個品名称変更前 = 8
Public Const COL_HID_個品名称英語変更前 = 9
Public Const COL_HID_記事変更前 = 10
Public Const COL_HID_個品名称変更前検索用 = 11
Public Const COL_HID_個品名称英語変更前検索用 = 12
Public Const COL_HID_記事変更前検索用 = 13
Public Const COL_HID_最終更新日 = 14
Public Const COL_HID_新規フラグ = 15
Public Const COL_HID_変更フラグ = 16
Public Const COL_HID_選択フラグ = 17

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
    Cells(ROW_個品名称英字_COND, COL_個品名称英字_COND).Value = ""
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
' 英字変換マスタ取得
' CreateDate:2018/07/06
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Public Function getChangeMstZbn(ByVal zbn As String, ByVal prtgrp As String, ByVal bhnmei As String, ByVal bhnmeie As String, ByVal kiji As String) As ADODB.Recordset
    Dim strSql As String
    
    '英字変換マスタ図番を検索するSQL文作成
    strSql = "SELECT ZBN, PRTGRP, BHNMEI, BHNMEIE, KIJI, BHNMEI_SEARCH, BHNMEIE_SEARCH, KIJI_SEARCH, "
    strSql = strSql & " NVL(TO_CHAR(UPDTYMD,'YYYYMMDDHHMMSS'), TO_CHAR(CRATYMD,'YYYYMMDDHHMMSS')) UPDTYMD "
    strSql = strSql & " FROM THM_RBNMA537 WHERE 1 = 1 "
    
    '検索条件
    '図番
    If zbn <> "" Then
        strSql = strSql & " AND ZBN LIKE '%" & zbn & "%'"
    End If
    
    'パートグループ
    '設定した図番が「V」で始まる以外場合
    If prtgrp <> "" And Mid(zbn, 1, 1) <> "V" Then
        strSql = strSql & " AND PRTGRP LIKE '%" & prtgrp & "%'"
    End If
    
    '個品名称
    If bhnmei <> "" Then
        strSql = strSql & " AND BHNMEI_SEARCH LIKE '%" & bhnmei & "%'"
    End If
    
    '個品名称（英字）
    If bhnmeie <> "" Then
        strSql = strSql & " AND BHNMEIE_SEARCH LIKE '%" & bhnmeie & "%'"
    End If
    
    '記事
    If kiji <> "" Then
        strSql = strSql & " AND KIJI_SEARCH LIKE '%" & kiji & "%'"
    End If
    
    'ソート順
    strSql = strSql & " ORDER BY ZBN, PRTGRP"
        
    '英字変換マスタ取得
    Set getChangeMstZbn = GetRecBySql(strSql)
    
End Function

'----------------------------------------------------------------------------------------------------
' 一覧表示
' CreateDate:2018/07/06
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Public Sub dispChangeMstZbn(ByVal rs As ADODB.Recordset)
    Dim i As Integer
    Dim curRow As Integer
    i = 1
    '出力行
    curRow = ROW_START
  
    '英字変換マスタ図番情報を一覧に表示
    Do Until rs.EOF
    
        '格式化行を出力行へ貼り付け
        Range(Cells(ROW_FORMAT, COL_FORMAT_START), Cells(ROW_FORMAT, COL_FORMAT_END)).Copy Range(Cells(curRow, COL_選択), Cells(curRow, COL_記事))
        
        '行番号
        Cells(curRow, COL_行).Value = i
        '図面番号
        Cells(curRow, COL_図面番号).Value = rs.Fields("ZBN") & rs.Fields("PRTGRP")
    
        '個品名称
        Cells(curRow, COL_個品名称).Value = rs.Fields("BHNMEI")
        '個品名称英語
        Cells(curRow, COL_個品名称英語).Value = rs.Fields("BHNMEIE")
        '記事
        Cells(curRow, COL_記事).Value = rs.Fields("KIJI")
        '個品名称変更前
        Cells(curRow, COL_HID_個品名称変更前).Value = rs.Fields("BHNMEI")
        '個品名称英語変更前
        Cells(curRow, COL_HID_個品名称英語変更前).Value = rs.Fields("BHNMEIE")
        '記事変更前
        Cells(curRow, COL_HID_記事変更前).Value = rs.Fields("KIJI")
         '個品名称変更前検索用
        Cells(curRow, COL_HID_個品名称変更前検索用).Value = rs.Fields("BHNMEI_SEARCH")
        '個品名称英語変更前
        Cells(curRow, COL_HID_個品名称英語変更前検索用).Value = rs.Fields("BHNMEIE_SEARCH")
        '記事変更前
        Cells(curRow, COL_HID_記事変更前検索用).Value = rs.Fields("KIJI_SEARCH")
        '最終更新日
        Cells(curRow, COL_HID_最終更新日).Value = rs.Fields("UPDTYMD")
        '新規フラグ「0」
        Cells(curRow, COL_HID_新規フラグ).Value = 0
        '変更フラグ「0」
        Cells(curRow, COL_HID_変更フラグ).Value = 0
                
        '次出力行
        curRow = ROW_START + i
        '次行番号
        i = i + 1
        rs.MoveNext
    Loop
    
    '空行設定
    Call createNewLines(curRow)
    
End Sub

'----------------------------------------------------------------------------------------------------
' 仕掛りデータ存在チェック
' CreateDate:2018/07/06
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Public Function isExistShikakei(ByVal zbn As String, ByVal prtgrp As String) As Boolean
    Dim strSql As String
    Dim rs As New ADODB.Recordset
    
    '仕掛りデータ存在チェックするSQL文作成
    strSql = "SELECT COUNT(*) AS CNT FROM THM_RBDBA541 WHERE "

    '図番
    strSql = strSql & " ZBN = '" & zbn & "'"
    'パートグループ
    strSql = strSql & " AND PRTGRP = '" & prtgrp & "'"
          
    '仕掛りデータ件数取得
    Set rs = GetRecBySql(strSql)
    
    '対象データが存在する場合
    If rs.Fields("CNT") > 0 Then
        isExistShikakei = True
    Else
        isExistShikakei = False
    End If
End Function

'----------------------------------------------------------------------------------------------------
' 行データを英字変換マスタ（図番）対象に変換(削除時DB更新用)
' CreateDate:2018/07/06
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Public Function convZbnDataByDel(ByVal zbn As String, ByVal prtgrp As String, ByVal iRow As Integer) As ChangeMstZbn
    Dim changeMstItem As New ChangeMstZbn
    
    '図番
    changeMstItem.zbn = zbn
    '図番：PG
    changeMstItem.prtgrp = prtgrp
    '個品名称変更前
    changeMstItem.bhnmeiOld = Cells(iRow, COL_HID_個品名称変更前)
    '個品名称（英語）変更前
    changeMstItem.bhnmeieOld = Cells(iRow, COL_HID_個品名称英語変更前)
    '記事変更前
    changeMstItem.kijiOld = Cells(iRow, COL_HID_記事変更前)
    '個品名称変更前（検索用）
    changeMstItem.bhnmeiSearchOld = Cells(iRow, COL_HID_個品名称変更前検索用)
    '個品名称変更前（英語）（検索用）
    changeMstItem.bhnmeieSearchOld = Cells(iRow, COL_HID_個品名称英語変更前検索用)
    '記事変更前（検索用）
    changeMstItem.kijiSearchOld = Cells(iRow, COL_HID_記事変更前検索用)

    Set convZbnDataByDel = changeMstItem
    
End Function

'----------------------------------------------------------------------------------------------------
' 選択対象データの削除処理
' CreateDate:2018/07/06
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Public Sub deleteZbn(ByVal selColl As Collection)
    Dim i As Integer
    
    'トランザクションの処理を開始
    gCN.BeginTrans
    
    On Error GoTo Err
    For i = 0 To selColl.Count
        '排他チェック
        If Not haitaZbnChk() Then
            MsgBox "既に変更されています", vbOKOnly + vbCritical, MSG_TITLE
            GoTo Err
        Else
            '英字変換マスタ（図番)を削除
            If Not deleteMA537 Then
                GoTo Err
            End If
        End If
    Next
    
    'コミット
    gCN.CommitTrans
    
    Exit Sub
Err:
    gCN.RollbackTrans 'ロールバック
    MsgBox "削除処理時エラーが発生しました。", vbOKOnly + vbCritical, MSG_TITLE
    End
End Sub

'----------------------------------------------------------------------------------------------------
' 排他チェック
' CreateDate:2018/07/06
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Public Function haitaZbnChk(ByVal zbn As String, ByVal prtgrp As String, ByVal updtymd As String) As Boolean
    Dim strSql As String
    Dim rs As New ADODB.Recordset
    
    '英字変換マスタ（図番)検索するSQL文作成
    strSql = "SELECT NVL(TO_CHAR(UPDTYMD,'YYYYMMDDHHMMSS'), TO_CHAR(CRATYMD,'YYYYMMDDHHMMSS')) UPDTYMD FROM THM_RBDBA537 WHERE "

    '図番
    strSql = strSql & " ZBN = '" & zbn & "'"
    'パートグループ
    strSql = strSql & " AND PRTGRP = '" & prtgrp & "'"
    'レコードをロック
    strSql = strSql & " FOR UPDATE"
    
    'THM_RBDBA537データ件数を取得
    Set rs = GetRecBySql(strSql)
    
    '対象データが存在しない場合
    If rs.Count = 0 Then
        haitaChk = False
        Exit Function
    End If
    
    '対象データが存在する場合、最終更新日付が異なる場合
    If updtymd <> rs.Fields("UPDTYMD") Then
        haitaChk = False
        Exit Function
    End If
    
    haitaChk = True
End Function

'----------------------------------------------------------------------------------------------------
' THM_RBNMA537削除
' CreateDate:2018/07/06
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Public Function deleteMA537(ByVal zbn As String, ByVal prtgrp As String) As Boolean
    Dim strSql As String
    
    On Error GoTo DBERR
    
    '英字変換マスタ（図番)削除するSQL文作成
    strSql = "DELETE FROM THM_RBNMA537 "
    strSql = strSql & " WHERE  ZBN    = '" & zbn & "'"
    strSql = strSql & "   AND  PRTGRP = '" & prtgrp & "'"
    
    '英字変換マスタ（図番)削除
    Call gCN.Execute(strSql, rcaf)

    deleteMA537 = True
    Exit Function
    
DBERR:
    MsgBox "THM_RBNMA537削除時エラーが発生しました。" & vbCrLf & Err.Description, vbOKOnly + vbCritical, MSG_TITLE

    deleteMA537 = False
End Function



'----------------------------------------------------------------------------------------------------
' 英字変換マスタ図番クラスモジュール
' CreateDate:2018/07/06
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Option Explicit
    
Public zbn                       As String '図番
Public prtgrp                    As String '図番：PG
Public bhnmei                    As String '個品名称
Public bhnmeie                   As String '個品名称（英語）
Public kiji                      As String '記事
Public bhnmeiSearch              As String '個品名称（検索用）
Public bhnmeieSearch             As String '個品名称（英語）（検索用）
Public kijiSearch                As String '記事（検索用）
Public bhnmeiOld                 As String '個品名称変更前
Public bhnmeieOld                As String '個品名称（英語）変更前
Public kijiOld                   As String '記事変更前
Public bhnmeiSearchOld           As String '個品名称変更前（検索用）
Public bhnmeieSearchOld          As String '個品名称変更前（英語）（検索用）
Public kijiSearchOld             As String '記事変更前（検索用）
Public updtymd                   As String '最終更新日


'----------------------------------------------------------------------------------------------------
' マスタ編集図番用シート
' CreateDate:2018/07/06
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Option Explicit


'----------------------------------------------------------------------------------------------------
' 検索ボタンを押下時
' CreateDate:2018/07/06
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Private Sub cmdSearch_Click()
    Dim strZbn As String
    Dim strConvZbn As String
    Dim strConvBhnmei  As String
    Dim strConvBhnmeie As String
    Dim strConvKiji As String
    Dim i_zbn As String
    Dim o_zbn1 As String
    Dim o_zbn2 As String
    Dim o_zbn3 As String
    Dim o_zbn3_pg As String
    Dim o_zbn4 As String
    Dim o_zbn4_pg As String
    Dim zbn As String
    Dim prtgrp As String
    Dim rs As New ADODB.Recordset
    On Error GoTo Err
        
    '一覧内容をクリア
    Call clearData
    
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
    
    '個品名称
    '半角文字を全角文字に変換する
    strConvBhnmei = StrConv(Cells(ROW_個品名称_COND, COL_個品名称_COND).Value, vbWide)
    '小文字を大文字に変換する
    strConvBhnmei = StrConv(strConvBhnmei, vbUpperCase)
    '個品名称変換後
    Cells(ROW_個品名称_COND, COL_個品名称_COND).Value = strConvBhnmei
    
    '記事について
    '半角文字を全角文字に変換する
    strConvBhnmeie = StrConv(Cells(ROW_個品名称英字_COND, COL_個品名称英字_COND).Value, vbWide)
    '小文字を大文字に変換する
    strConvBhnmeie = StrConv(strConvBhnmeie, vbUpperCase)
    '個品名称英字変換後
    Cells(ROW_個品名称英字_COND, COL_個品名称英字_COND).Value = strConvBhnmeie
    
    '記事について
    '半角文字を全角文字に変換する
    strConvKiji = StrConv(Cells(ROW_記事_COND, COL_記事_COND).Value, vbWide)
    '小文字を大文字に変換する
    strConvKiji = StrConv(strConvKiji, vbUpperCase)
    '記事変換後
    Cells(ROW_記事_COND, COL_記事_COND).Value = strConvKiji
    
    'DB接続
    If Not DbConnect Then End
   
    '図番が入力されている場合、図番変換処理を行う
    If strConvZbn <> "" Then
        
        '処理結果が「0」の場合
        If Exec_PKG_DDV99_SV_ZBN_CNV(strConvZbn, o_zbn1, o_zbn2, o_zbn3, o_zbn3_pg, o_zbn4, o_zbn4_pg) = 0 Then
            
            '図番: 上記で取得した図番４
            zbn = o_zbn4
            'パートグループ: 上記で取得したパートグループ4
            prtgrp = o_zbn4_pg
        
        '処理結果が「0」以外の場合
        Else
            '図番：入力した図面番号の１桁目から９桁分
            zbn = Mid(strConvZbn, 1, 9)
            'パートグループ: 入力した図面番号の10桁目から4桁分
            prtgrp = Mid(strConvZbn, 10, 4)
        End If
    End If
 
    '英字変換マスタ取得
    Set rs = getChangeMstZbn(zbn, prtgrp, strConvBhnmei, strConvBhnmeie, strConvKiji)
    
    '一覧表示
    Call dispChangeMstZbn(rs)
    
    'DB切断
    DBClose
    
    Exit Sub
Err:
    MsgBox "検索ボタンを押下時エラーが発生しました。" & vbCrLf & Err.Description, vbOKOnly + vbCritical, MSG_TITLE
    'DB切断
    DBClose
End Sub

'----------------------------------------------------------------------------------------------------
' 削除ボタンを押下時
' CreateDate:2018/07/06
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Private Sub btnDelete_Click()
    Dim curRow As Integer
    Dim isExistFlg As Boolean
    Dim iRet As Integer
    Dim zbn As String
    Dim prtgrp As String
    Dim i_zbn As String
    Dim o_zbn1 As String
    Dim o_zbn2 As String
    Dim o_zbn3 As String
    Dim o_zbn3_pg As String
    Dim o_zbn4 As String
    Dim o_zbn4_pg As String
    Dim selChangeMstCol As Collection

    On Error GoTo Err
    Set selChangeMstCol = New Collection
    
    '仕掛りデータ存在フラグ
    isExistFlg = False
    'データ開始行
    curRow = ROW_START
    
    'DB接続
    If Not DbConnect Then End
    
    'データ開始行から、最終行まで繰り返す
    Do Until Cells(curRow, COL_行).Value = ""
    
        '選択されている場合で新規フラグが１の場合
        If Cells(curRow, COL_HID_選択フラグ).Value = "1" And Cells(curRow, COL_HID_新規フラグ).Value = "1" Then
        
            MsgBox "追加行は削除できません", vbOKOnly + vbCritical, MSG_TITLE
            '処理を中止
            End
        End If
        
        'データが選択された場合
        If COL_HID_選択フラグ = "1" Then
        
            '選択した図面番号
            i_zbn = Cells(curRow, COL_図面番号).Value
            '図番変換処理
            '処理結果が「0」の場合
            If Exec_PKG_DDV99_SV_ZBN_CNV(i_zbn, o_zbn1, o_zbn2, o_zbn3, o_zbn3_pg, o_zbn4, o_zbn4_pg) = 0 Then
                
                '図番: 上記で取得した図番４
                zbn = o_zbn4
                'パートグループ: 上記で取得したパートグループ4
                prtgrp = o_zbn4_pg
            
            '処理結果が「0」以外の場合
            Else
                '図番：選択した図面番号の１桁目から９桁分
                zbn = Mid(i_zbn, 1, 9)
                'パートグループ: 選択した図面番号の10桁目から4桁分
                prtgrp = Mid(i_zbn, 10, 4)
            End If
            
            '仕掛りデータ存在チェック
            If isExistShikakei(zbn, prtgrp) Then
                '仕掛中データあり
                isExistFlg = True
                Exit Do
            End If
            
        End If
        
        '変換後の英字変換マスタ情報をコレクションに格納
        selChangeMstCol.Add convZbnDataByDel(zbn, prtgrp, curRow)
        
        '次の行へ
        curRow = curRow + 1
    Loop
    
    '1件も選択されていない場合
    If selChangeMstCol.Count = 0 Then
        
        MsgBox "削除対象データが選択されておりません", vbOKOnly + vbCritical, MSG_TITLE
        '処理を中止
        End
    End If
    
    '一つでも仕掛中データがある場合
    If isExistFlg Then
        iRet = MsgBox("選択された図番の仕掛中のデータが存在します。選択された図番を英字変換マスタから削除してよろしいですか？", vbOKCancel + vbDefaultButton2, MSG_TITLE)
    '一つも仕掛中データがない場合
    Else
        iRet = MsgBox("選択された図番を英字変換マスタから削除してよろしいですか？", vbOKCancel + vbDefaultButton2, MSG_TITLE)
    End If
    
    'DB切断
    Call DBClose
    Exit Sub
Err:
    MsgBox "削除ボタンを押下時エラーが発生しました。" & vbCrLf & Err.Description, vbOKOnly + vbCritical, MSG_TITLE
    'DB切断
    DBClose
End Sub

'----------------------------------------------------------------------------------------------------
' 行選択
' CreateDate:2018/07/06
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Private Sub Worksheet_BeforeDoubleClick(ByVal Target As Range, Cancel As Boolean)
    If Target.Column = COL_選択 Then
        If ActiveSheet.Cells(Target.Row, 3) <> "" Then
            If ActiveSheet.Cells(Target.Row, COL_HID_選択フラグ) = "1" Then
                ActiveSheet.Cells(Target.Row, COL_HID_選択フラグ) = ""
                Call ChangeLoneColor(Target.Row, 0)
            Else
                ActiveSheet.Cells(Target.Row, COL_HID_選択フラグ) = "1"
                Call ChangeLoneColor(Target.Row, 1)
            End If
        End If
    End If
    Cancel = True
    End Sub

'----------------------------------------------------------------------------------------------------
' 行の背景色を変える
' CreateDate:2018/07/06
' UpdateDate:
'----------------------------------------------------------------------------------------------------
Private Sub ChangeLoneColor(ByVal r As Long, ByVal sw As Integer)
    If sw = 1 Then 'ON
        With Range(Cells(r, COL_選択), Cells(r, COL_記事)).Interior
            .Pattern = xlSolid
            .PatternColorIndex = xlAutomatic
            .ThemeColor = xlThemeColorLight2
            .TintAndShade = 0.799981688894314
            .PatternTintAndShade = 0
        End With
    Else            'off
        Range(Cells(r, COL_選択), Cells(r, COL_記事)).Interior.Pattern = xlNone
        Range(Cells(r, COL_選択), Cells(r, COL_記事)).Interior.TintAndShade = 0
        Range(Cells(r, COL_選択), Cells(r, COL_記事)).Interior.PatternTintAndShade = 0
    End If

End Sub


