Javaを使用したクレジット取引を提供するサーバ開発
与信後売上予約・与信即時売上（トークン）
3-D登録確認（トークン）
カード登録（トークン）
package jp.co.dnp.test.pssgw.payment.inputcheck;

import java.io.File;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.FileWriter;
import java.io.IOException;
import java.io.PrintWriter;
import java.io.StringWriter;
import java.lang.reflect.InvocationTargetException;
import java.nio.charset.StandardCharsets;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.text.SimpleDateFormat;
import java.util.ArrayList;
import java.util.Date;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Map.Entry;
import java.util.Set;

import jp.co.dnp.pssgw.payment.core.db.session.DatabaseSession;
import jp.co.dnp.pssgw.payment.core.db.session.DatabaseSessionImpl;
import jp.co.dnp.pssgw.payment.core.util.encrypt.EncryptModule;
import jp.co.dnp.pssgw.payment.core.util.encrypt.EncryptResult;
import jp.co.dnp.pssgw.payment.core.util.encrypt.EncryptionKeyType;
import jp.co.dnp.pssgw.payment.gw.PaymentException;
import jp.co.dnp.pssgw.payment.gw.PaymentRequest;
import jp.co.dnp.pssgw.payment.gw.PaymentResponse;
import jp.co.dnp.pssgw.payment.gw.service.paylogic.PaymentLogic;

import org.apache.commons.lang3.StringUtils;
import org.apache.poi.hssf.usermodel.HSSFWorkbook;
import org.apache.poi.poifs.filesystem.POIFSFileSystem;
import org.apache.poi.ss.usermodel.Sheet;
import org.apache.poi.ss.usermodel.Workbook;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;
import org.hibernate.SQLQuery;
import org.hibernate.Session;
import org.hibernate.Transaction;
import org.junit.Test;

public class InputCheckTestVer4 extends InputCheckTestBase {

    /**
     *
     *
     * 結果判定の項目と一致しているかどうを確認するバージョン。
     *
     *
     *
     *
     *
     *
     */

    // ------------------------------------------------------------------------------------------
    // 以下、各人のテスト環境に合わせて修正
    // ------------------------------------------------------------------------------------------
    private static final String TEST_ROOT_PATH = "C:\\temp\\pss-gw";

    // ------------------------------------------------------------------------------------------
    // 以下、テスト仕様書のフォーマットに合わせて修正
    // ------------------------------------------------------------------------------------------


    /** Excel シート名 (テストデータ). */
    private static final String EXCEL_SHEET_NAME_TESTDATA = "テストデータ（インターフェイス）_入力チェック用";
    //private static final String EXCEL_SHEET_NAME_TESTDATA = "テストデータ（インターフェイス）";

    /** Excel シート名 (期待値). */
    private static final String EXCEL_SHEET_NAME_EXPECTED = "期待結果（インターフェイス）_入力チェック用";
    //private static final String EXCEL_SHEET_NAME_EXPECTED = "期待結果（インターフェイス）";

    /** 特定のテストのみを実施したい場合に明記 */
    private static final String[] EXEC_TEST_ID = {
        "06-04-02-01-001"
        /*        "06-01-02-01-149"
        "08-8B1-002",
        "08-8B1-003",
        "08-8B1-004",
        "08-8B1-005",
        "08-8B1-006",
        "08-8B1-007",
        "08-8B1-008",
        "08-8B1-009",
        "08-8B1-010",
        "08-8B1-011",
        "08-8B1-012",
        "08-8B1-013",
        "08-8B1-014",
        "08-8B1-015",
        "08-8B1-016",
        "08-8B1-017",
        "08-8B1-018",
        "08-8B1-019",
        "08-8B1-022",
        "08-8B1-023"
*/    };

    /** Excel 項目名 行. */
    private static final int EXCEL_ROW_項目 = 9;

    /** Excel テストID 行、列. */
    private static final int EXCEL_COL_テストID = 4;

    /** Excel テストデータシートのテストデータ開始 行. */
    private static final int EXCEL_ROW_テストデータ開始位置 = 11;

    /** Excel テストデータシートのテストデータ開始 列. */
    private static final int EXCEL_COL_テストデータ開始位置 = 5;

    /** Excel 期待結果シートのテストデータ開始 行. */
    private static final int EXCEL_ROW_期待結果開始位置 = 10;

    /** Excel 期待結果シートのテストデータ開始 列. */
    private static final int EXCEL_COL_期待結果開始位置 = 5;

    /** Excel 値の確認を無視する項目の値(日時項目などで使用する). */
    private String NULL_VALUE = "null";

    /** Excel 値の確認を無視する項目の値(日時項目などで使用する). */
    private String IGNORE_TEST_VALUE = "★";

    /** Excel 値の確認で一致していないこと確認するために使用する. */
    private String NOT_EQUAL_TEST_VALUE = "☆";

    /** Excel シート名 (テストデータ). */
    // private static final String ERROR_MESSAGE_EXCEL =
    // "決済GWエラーコード・メッセージ定義書.xlsx";

    // ------------------------------------------------------------------------------------------
    // 以下、プログラム内で使用している内容のなので変更不要
    // ------------------------------------------------------------------------------------------

    /** 決済種別. */
    String PAYMENT_TYPE = null;

    /** 決済手段. */
    String PAYMENT_WAYS = null;

    /** 操作種別. */
    String OPERATION_TYPE = null;

    /** 実装クラス. */
    String IMPL_CLASSNAME = null;

    /** 結果判定項目. */
    String JUDGE_ITEM = null;

    /** Excel 項目マップ. */
    private static List<String> EXCEL_テストデータ項目名 = new ArrayList<String>();

    /** Excel 項目マップ. */
    private static List<String> EXCEL_期待結果項目名 = new ArrayList<String>();

    /** Excel 項目マップ. */
    private static Map<String, Map<String, String>> EXCEL_期待結果値 = new HashMap<>();

    /** Excel シート(テストデータ). */
    private Sheet sheetTestData = null;

    /** Excel シート(期待結果). */
    private Sheet sheetExpected = null;

    /** ログ */
    private StringBuilder sb = null;

    /** ログ */
    private StringBuilder sbSummary = null;

    /**
     * キー：単体テスト仕様書 ファイル名の一部
     * 値： String[] 決済種別、決済手段、操作種別、実装クラス、結果コード等の項目
     */
    private static final Map<String, String[]> map = new HashMap<>();
    static {

        // 実装クラス一覧.xlsでソースの断片をつくりコピペ
//        set("売上予約", "01", "01", "1404", "PaymentLogicCreditWebCaptureReserveCapsImpl", "ERRORID");
//        set("売上予約取消", "01", "01", "1405", "PaymentLogicCreditWebCaptureReserveCancelCapsImpl", "ERRORID");
//        set("売上予約日変更", "01", "01", "1406", "PaymentLogicCreditWebCaptureReserveChangeCapsImpl", "ERRORID");
//
//        set("与信・与信後売上予約", "01", "01", "1302", "PaymentLogicCreditDirectAuthCapsImpl", "ERRORID");
//        set("売上・売上日指定", "01", "01", "1402", "PaymentLogicCreditWebCaptureCapsImpl", "ERRORID");
//        set("与信取消", "01", "01", "1310", "PaymentLogicCreditWebAuthCancelCapsImpl", "ERRORID");
//        set("売上取消", "01", "01", "1409", "PaymentLogicCreditWebCaptureCancelCapsImpl", "ERRORID");
//        set("与信金額変更", "01", "01", "1501", "PaymentLogicCreditWebAuthChangeCapsImpl", "ERRORID");
//        set("売上金額変更", "01", "01", "1502", "PaymentLogicCreditWebCaptureChangeCapsImpl", "ERRORID");
//        set("ステータス確認", "01", "01", "1801", "PaymentLogicCreditOrderStatusImpl", "ERRORID");
          set("3-D登録確認（API-W0302-09）TOKEN用", "01", "01", "1102", "PaymentLogicCreditTdsEnrollVerifyMpiImpl", "ERRORID");
//        set("3-D認証結果確認", "01", "01", "1304", "PaymentLogicCreditTdsAuthVerifyMpiImpl", "ERRORID");
//        set("クレジットカード番号登録", "01", "01", "2101", "PaymentLogicCreditCardAddImpl", "ERRORID");
//        set("クレジットカード番号更新", "01", "01", "2102", "PaymentLogicCreditCardUpdateImpl", "ERRORID");
//        set("クレジットカード番号削除", "01", "01", "2103", "PaymentLogicCreditCardDeleteImpl", "ERRORID");
//        set("クレジットカード番号参照", "01", "01", "2104", "PaymentLogicCreditCardReferImpl", "ERRORID");

        //クレジット対面
//        set("B07_オーソリ売上", "01", "01", "1201", "PaymentLogicCreditCaptureCapsImpl", "IDENTIFICATIONCODE");
//        set("売上取消（API-P0302-02）", "01", "01", "1407", "PaymentLogicCreditCaptureCancelCapsImpl", "IDENTIFICATIONCODE");
//        set("返品（API-P0302-03）", "01", "01", "1410", "PaymentLogicCreditCaptureReturnCapsImpl", "IDENTIFICATIONCODE");
//        set("オーソリ予約（API-P0302-04）", "01", "01", "1301", "PaymentLogicCreditAuthoryReservationCapsImpl", "IDENTIFICATIONCODE");
//        set("オーソリ予約取消（API-P0302-05）", "01", "01", "1309", "PaymentLogicCreditAuthoryReservationCancelCapsImpl", "IDENTIFICATIONCODE");
//        set("承認後売上（API-P0302-06）", "01", "01", "1401", "PaymentLogicCreditApprovalCaptureCapsImpl", "IDENTIFICATIONCODE");
//        set("承認後売上取消（API-P0302-07）", "01", "01", "1408", "PaymentLogicCreditApprovalCaptureCancelCapsImpl", "IDENTIFICATIONCODE");
//        set("要求取消（API-P0302-09）", "01", "01", "1901", "PaymentLogicCreditRequestCancelCapsImpl", "IDENTIFICATIONCODE");
//        set("V2_銀聯（売上ギャザリング）", "01", "03", "1411", "PaymentLogicGinrenGatheringCapsImpl", "IDENTIFICATIONCODE");
//        set("V2_銀聯（取消ギャザリング）", "01", "03", "1412", "PaymentLogicGinrenGatheringCancelCapsImpl", "IDENTIFICATIONCODE");
//        set("要求取消（API-P0304-04）", "01", "03", "1901", "PaymentLogicGinrenRequestCancelCapsImpl", "IDENTIFICATIONCODE");
//        set("V2_オーソリ（IC認証要求）", "01", "01", "1311", "PaymentLogicCreditAuthoryIcAuthRequestCapsImpl", "IDENTIFICATIONCODE");
        //set("V2_オーソリアドバイス（取引承認）", "01", "01", "1312", "PaymentLogicCreditAuthoryAdviceDealApproveCapsImpl", "IDENTIFICATIONCODE");

//        set("残高照会_本編", "02", "01", "1101", "PaymentLogicPrepaidGetBalanceVtImpl", "RESULTCODE");
//        set("入金／チャージ_本編", "02", "01", "1201", "PaymentLogicPrepaidDepositVtImpl", "RESULTCODE");
//        set("入金／チャージ_本編", "02", "01", "1202", "PaymentLogicPrepaidDepositVtImpl", "RESULTCODE");
//        set("入金／チャージ_本編", "02", "01", "1205", "PaymentLogicPrepaidDepositVtImpl", "RESULTCODE");
//        set("購入額付与_本編", "02", "01", "1206", "PaymentLogicPrepaidPurchaseIncentiveVtImpl", "RESULTCODE");
//        set("入金取消_本編", "02", "01", "1203", "PaymentLogicPrepaidDepositCancelVtImpl", "RESULTCODE");
//        set("入金取消_本編", "02", "01", "1204", "PaymentLogicPrepaidDepositCancelVtImpl", "RESULTCODE");
//        set("入金取消_本編", "02", "01", "1207", "PaymentLogicPrepaidDepositCancelVtImpl", "RESULTCODE");
//        set("入金取消_本編", "02", "01", "1208", "PaymentLogicPrepaidDepositCancelVtImpl", "RESULTCODE");
//        set("利用_本編", "02", "01", "1211", "PaymentLogicPrepaidWithdrawVtImpl", "RESULTCODE");
//        set("利用取消_本編", "02", "01", "1212", "PaymentLogicPrepaidWithdrawCancelVtImpl", "RESULTCODE");
//        set("返品_本編", "02", "01", "1213", "PaymentLogicPrepaidSendbackVtImpl", "RESULTCODE");
//        set("返品取消_本編", "02", "01", "1215", "PaymentLogicPrepaidSendbackCancelVtImpl", "RESULTCODE");
//        set("アクティベート_本編", "02", "01", "1216", "PaymentLogicPrepaidActivateVtImpl", "RESULTCODE");
//        set("アクティベート_本編", "02", "01", "1217", "PaymentLogicPrepaidActivateVtImpl", "RESULTCODE");
//        set("要求取消_本編", "02", "01", "1901", "PaymentLogicPrepaidForceCancelVtImpl", "RESULTCODE");
//        set("バリュー移動_本編", "02", "01", "2104", "PaymentLogicPrepaidValueMoveVtImpl", "RESULTCODE");
//        set("カード無効化_本編", "02", "01", "2101", "PaymentLogicPrepaidCardInvalidVtImpl", "RESULTCODE");
//        set("カード有効化_本編", "02", "01", "2102", "PaymentLogicPrepaidCardValidVtImpl", "RESULTCODE");
//        set("カード清算_本編", "02", "01", "2103", "PaymentLogicPrepaidCardClearingVtImpl", "RESULTCODE");
//        set("カードステイタス確認_本編", "02", "01", "2105", "PaymentLogicPrepaidCardStatusCheckVtImpl", "RESULTCODE");
//        set("一部返品_本編", "02", "01", "1214", "PaymentLogicPrepaidPartialSendBackVtImpl", "RESULTCODE");

//        set("付与電文送信_本編", "03", "01", "1201", "PaymentLogicPointGrantPtImpl", "RESULTCODE");
//        set("付与取消電文送信_本編", "03", "01", "1202", "PaymentLogicPointGrantCancelPtImpl", "RESULTCODE");
//        set("加算電文送信_本編", "03", "01", "1203", "PaymentLogicPointAddPtImpl", "RESULTCODE");
//        set("利用電文送信_本編", "03", "01", "1213", "PaymentLogicPointUsePtImpl", "RESULTCODE");
//        set("利用取消電文送信_本編", "03", "01", "1214", "PaymentLogicPointUseCancelPtImpl", "RESULTCODE");
//        set("照会(DB記録)電文送信_本編", "03", "01", "1102", "PaymentLogicPointReferPtImpl", "RESULTCODE");
//        set("返品・訂正(金額)電文送信_本編", "03", "01", "1209", "PaymentLogicPointReturnCorrectionAmountPtImpl", "RESULTCODE");
//        set("返品・訂正(ポイント)電文送信_本編", "03", "01", "1210", "PaymentLogicPointReturnCorrectionPointPtImpl", "RESULTCODE");
//        set("来店ポイント電文送信_本編", "03", "01", "1205", "PaymentLogicPointVisitPointPtImpl", "RESULTCODE");
//        set("来店ポイント取消電文送信_本編", "03", "01", "1206", "PaymentLogicPointVisitPointCancelPtImpl", "RESULTCODE");
//        set("買上取消(障害時自動送信)電文送信_本編", "03", "01", "1901", "PaymentLogicPointRequestAddCancelPtImpl", "RESULTCODE");
//        set("還元取消(障害時自動送信)電文送信_本編", "03", "01", "1901", "PaymentLogicPointRequestUseCancelPtImpl", "RESULTCODE");
//        set("残高照会電文送信_本編", "03", "01", "1101", "PaymentLogicPointGetBalanceVtImpl", "RESULTCODE");
//        set("入金／チャージ電文送信_本編", "03", "01", "1203", "PaymentLogicPointDepositVtImpl", "RESULTCODE");
//        set("購入額付与電文送信_本編", "03", "01", "1201", "PaymentLogicPointPurchaseIncentiveVtImpl", "RESULTCODE");
//        set("入金取消電文送信_本編", "03", "01", "1202", "PaymentLogicPointDepositCancelVtImpl", "RESULTCODE");
//        set("入金取消電文送信_本編", "03", "01", "1204", "PaymentLogicPointDepositCancelVtImpl", "RESULTCODE");
//        set("アクティベート電文送信_本編", "03", "01", "1217", "PaymentLogicPointActivateVtImpl", "RESULTCODE");
//        set("ポイント利用電文送信_本編", "03", "01", "1213", "PaymentLogicPointPointUseVtImpl", "RESULTCODE");
//        set("ポイント利用取消電文送信_本編", "03", "01", "1214", "PaymentLogicPointPointUseCancelVtImpl", "RESULTCODE");
//        set("要求取消電文送信_本編", "03", "01", "1901", "PaymentLogicPointForceCancelVtImpl", "RESULTCODE");
//        set("ポイント照会_本編", "03", "02", "1101", "PaymentLogicPontaReferImpl", "RESULTCODE");
//        set("ポイント付与_本編", "03", "02", "1203", "PaymentLogicPontaGrantImpl", "RESULTCODE");
//        set("ポイント利用_本編", "03", "02", "1213", "PaymentLogicPontaUseImpl", "RESULTCODE");
//        set("ポイント付与利用_本編", "03", "02", "1215", "PaymentLogicPontaGrantUseImpl", "RESULTCODE");
//        set("ポイント付与キャンセル_本編", "03", "02", "1204", "PaymentLogicPontaGrantCancelImpl", "RESULTCODE");
//        set("ポイント利用キャンセル_本編", "03", "02", "1214", "PaymentLogicPontaUseCancelImpl", "RESULTCODE");
//        set("ポイント付与利用キャンセル_本編", "03", "02", "1216", "PaymentLogicPontaGrantUseCancelImpl", "RESULTCODE");
//        set("疎通確認（設置）", "00", "00", "1001", "PaymentLogicInstallConnectivityCheckImpl", "IDENTIFICATIONCODE");
//        set("疎通確認（日次）", "00", "00", "1002", "PaymentLogicConnectConfirmDailyImpl", "IDENTIFICATIONCODE");
//        set("クーポン情報取得", "00", "00", "1003", "PaymentLogicCouponAcquisitionImpl", "IDENTIFICATIONCODE");
//        set("日計処理チェック", "00", "00", "1004", "PaymentLogicDailyProcessCheckImpl", "IDENTIFICATIONCODE");
    }

    private static void set(String testSpecName, String paymentType, String paymentWays, String operationType, String impl, String resultCode) {

        map.put(testSpecName, new String[] {paymentType, paymentWays, operationType, impl, resultCode});
    }

    String mapkey = "";

    String timestamp = "";

    int count = 0;

    int ngcount = 0;

    int okcount = 0;

    private boolean isAppendFlush = false;

    @Test
    public void main() throws Exception {

        long start = System.currentTimeMillis();

        SimpleDateFormat sdf = new SimpleDateFormat("yyyy/MM/dd HH:mm:ss");
        timestamp = sdf.format(new Date());

        sbSummary = new StringBuilder();
        sbSummary.append(timestamp + System.lineSeparator());
        sbSummary.append("******************************************************************************************" + System.lineSeparator());
        sbSummary.append("サマリー" + System.lineSeparator());
        sbSummary.append(System.lineSeparator());
        sbSummary.append("※※注意※※" + System.lineSeparator());
        sbSummary.append("・○/●はOK/NGを表し、Excelに書かれた期待結果の結果コードとかレスポンスコードとかを表す項目とと同じかどうかという意味でのOK、NGです。" + System.lineSeparator());
        sbSummary.append("・期待結果シートの項目と一致していない項目がある場合は「注」としています。" + System.lineSeparator());
        sbSummary.append(System.lineSeparator());
        sbSummary.append("******************************************************************************************" + System.lineSeparator());

        File dir = new File(TEST_ROOT_PATH);
        File[] files = dir.listFiles();

        for (File file : files) {

            if (!file.isFile()) {
                continue;
            }

            sbSummary.append("------------------------------------------------------------------------------------------" + System.lineSeparator());
            sbSummary.append(file.getName() + System.lineSeparator());
            sbSummary.append("------------------------------------------------------------------------------------------" + System.lineSeparator());
            sbSummary.append("テストケースID\tOK/NG\t注意\t結果コード\t期待値\t結果コードのメッセージ内容" + System.lineSeparator());
            mainAPI単位(file);
        }

        long end = System.currentTimeMillis();

        SimpleDateFormat sdf2 = new SimpleDateFormat("HH:mm:ss.SSS");

        sbSummary.append("------------------------------------------------------------------------------------------" + System.lineSeparator());
        sbSummary.append("処理件数:" + String.format("%1$,3d", count) + "件( OK / NG = " + okcount + " / " + ngcount + ")" + " 開始:" + sdf.format(new Date(start)) + " 終了:" + sdf.format(new Date(end)) + " 処理時間:" + sdf2.format(new Date(end - start - 32400000)) + System.lineSeparator());

        // コンソール出力
        System.out.println(sbSummary.toString());
        flush(sbSummary.toString());
    }

    public void mainAPI単位(File file) throws Exception {

        init初期処理_実装クラス初期化(file);

        init初期処理_テスト仕様書読込(file);

        // テストデータの最終行までループ
        int r = EXCEL_ROW_テストデータ開始位置;
        String testId = Excel.CELLS(sheetTestData, r, EXCEL_COL_テストID);

        while (StringUtils.isNotEmpty(testId)) {

            // テスト実施可否
            if (check実行_テスト(testId) || EXEC_TEST_ID.length == 0) {

                // 入力チェックのテスト
                if (!is入力チェックテスト(testId)) {
                    continue;
                }

                // ログ用
                sb = new StringBuilder();
                writeln("------------------------------------------------------------------------------------------");
                writeln("ファイル名         :" + file.getName());
                writeln("テスト ID          :" + testId);

                PaymentResponse paymentResponse = null;
                try {

                    // 件数
                    count++;

                    // DB初期処理
                    // init初期処理_DB();

                    // 入力データ作成
                    PaymentRequest req = build決済共通リクエスト(r);

                    // // テスト実行
                    paymentResponse = execテスト実行(req);

                    // 結果評価
                    assert結果確認(paymentResponse, r, testId);

                } catch (PaymentException e) {
                    ngcount++;
                    sbSummary.append(testId + "\t" + "NG" + "\t！！！例外発生。" + System.lineSeparator());
                    System.out.println("！！！！！！！！！！例外発生！！！！！！！！！！");
                    e.printStackTrace();
                    writeln(e);
                } catch (Throwable t) {
                    ngcount++;
                    sbSummary.append(testId + "\t" + "NG" + "\t！！！例外発生。" + System.lineSeparator());
                    System.out.println("！！！！！！！！！！例外発生！！！！！！！！！！");
                    t.printStackTrace();
                    writeln(t);
                }
                writeln("------------------------------------------------------------------------------------------");
                // コンソール出力
                System.out.println(sb.toString());
                flush(sb.toString());
            }

            r++;
            testId = Excel.CELLS(sheetTestData, r, EXCEL_COL_テストID);
        }

    }


    private boolean check実行_テスト(String testId) {

        for (int i=0; i<EXEC_TEST_ID.length; i++) {

            if(EXEC_TEST_ID[i].equals(testId)) {
                return true;
            }
        }

        return false;
    }

    private void init初期処理_実装クラス初期化(File file) throws FileNotFoundException, IOException, InstantiationException, IllegalAccessException, ClassNotFoundException, IllegalArgumentException, InvocationTargetException, NoSuchMethodException, SecurityException {

        String filename = file.getName();
        mapkey = null;

        try {
            mapkey = filename.substring(filename.indexOf("_") + 1, filename.lastIndexOf("."));

//            mapkey = mapkey.replaceAll("（([A-Z0-9]|-)*）", "");
        } catch (StringIndexOutOfBoundsException e) {
            e.printStackTrace();
            throw new RuntimeException(e);

        }

        if (!map.containsKey(mapkey)) {
            throw new RuntimeException("ファイル名が処理できないファイル名になっています。このクラスのmap定義のところとファイル名を見比べてください。ファイル名:{" + mapkey + "}");
        }
        String[] arr = map.get(mapkey);

        // 決済種別
        PAYMENT_TYPE = arr[0];

        // 決済手段
        PAYMENT_WAYS = arr[1];

        // 操作種別
        OPERATION_TYPE = arr[2];

        String packageName = null;
        String type = PAYMENT_TYPE + PAYMENT_WAYS;
        switch (type) {
            case "0101":
                packageName = "jp.co.dnp.pssgw.payment.gw.service.paylogic.credit.impl.";
                break;
            case "0103":
                packageName = "jp.co.dnp.pssgw.payment.gw.service.paylogic.credit.impl.";
                break;
            case "0201":
                packageName = "jp.co.dnp.pssgw.payment.gw.service.paylogic.prepaid.impl.";
                break;
            case "0301":
                packageName = "jp.co.dnp.pssgw.payment.gw.service.paylogic.point.impl.";
                break;
            case "0302":
                packageName = "jp.co.dnp.pssgw.payment.gw.service.paylogic.ponta.impl.";
                break;
            case "0000":
                packageName = "jp.co.dnp.pssgw.payment.gw.service.paylogic.dealout.impl.";
                break;

        }
        IMPL_CLASSNAME = packageName + arr[3];

        // 結果判定項目
        JUDGE_ITEM = arr[4];
    }

    private void init初期処理_テスト仕様書読込(File file) throws FileNotFoundException, IOException, InstantiationException, IllegalAccessException, ClassNotFoundException {

        // 初期処理ワークブック
        // Excelワークブック読込

        String exName = file.getName();
        exName = exName.substring(exName.lastIndexOf(".") + 1);

        Workbook wb = null;
        if ("xls".equals(exName)) {
            POIFSFileSystem filein = new POIFSFileSystem(new FileInputStream(file.getPath()));
            wb = new HSSFWorkbook(filein);

        } else if ("xlsx".equals(exName) || "xlsm".equals(exName)) {
            wb = new XSSFWorkbook(file.getAbsolutePath());

        } else {
            throw new RuntimeException("ファイル拡張子が処理できるものではありません。ファイル名:" + file.getName());
        }

        // シート読込(テストデータ)
        sheetTestData = wb.getSheet(EXCEL_SHEET_NAME_TESTDATA);
        EXCEL_テストデータ項目名 = build項目名リスト(sheetTestData, EXCEL_ROW_項目, EXCEL_COL_テストデータ開始位置);

        // シート読込(期待結果)
        sheetExpected = wb.getSheet(EXCEL_SHEET_NAME_EXPECTED);
        if (sheetExpected == null) {
            throw new RuntimeException("！！！機会結果シート名が間違っていると思います。正しくは：" + EXCEL_SHEET_NAME_EXPECTED);
        }
        EXCEL_期待結果項目名 = build項目名リスト(sheetExpected, EXCEL_ROW_項目, EXCEL_COL_テストデータ開始位置);

        // Excel期待結果シートの内容を一旦Mapに格納
        int r = EXCEL_ROW_期待結果開始位置;
        String testId = Excel.CELLS(sheetExpected, r, EXCEL_COL_テストID);

        while (StringUtils.isNotEmpty(testId)) {
            Map<String, String> expectedSheetMap = new HashMap<>();
            for (int i = 0; i < EXCEL_期待結果項目名.size(); i++) {
                String val = Excel.CELLS(sheetExpected, r, i + EXCEL_COL_期待結果開始位置);
                expectedSheetMap.put(EXCEL_期待結果項目名.get(i), val);
            }

            EXCEL_期待結果値.put(testId, expectedSheetMap);

            r++;
            testId = Excel.CELLS(sheetExpected, r, EXCEL_COL_テストID);
        }
    }

    private List<String> build項目名リスト(Sheet sheet, int row, int col) {

        List<String> itemList = new ArrayList<String>();

        String data = Excel.CELLS(sheet, row, col);
        while (StringUtils.isNotEmpty(data)) {
            itemList.add(data);
            col++;
            data = Excel.CELLS(sheet, row, col);
        }
        return itemList;
    }

    /**
     * 決済共通リクエスト作成.
     *
     * @param r テスト行
     */
    private PaymentRequest build決済共通リクエスト(int r) throws PaymentException {

        sb.append("決済共通リクエスト :");

        // 決済手段クラス作成
        PaymentRequest paymentRequest = new PaymentRequest();

        //
        // Header paymentRequestHeader = new Header("" ,
        // PAYMENT_TYPE,PAYMENT_WAYS, OPERATION_TYPE);
        // paymentRequest.setHeader(paymentRequestHeader);

        if (paymentRequest.getValue(PaymentRequest.Keys.Common.PAYMENTTYPE) == null) {
            paymentRequest.putValue(PaymentRequest.Keys.Common.PAYMENTTYPE, PAYMENT_TYPE);
        }

        if (paymentRequest.getValue(PaymentRequest.Keys.Common.PAYMENTMEANS) == null) {
            paymentRequest.putValue(PaymentRequest.Keys.Common.PAYMENTMEANS, PAYMENT_WAYS);
        }

        if (paymentRequest.getValue(PaymentRequest.Keys.Common.OPERATIONTYPE) == null) {
            paymentRequest.putValue(PaymentRequest.Keys.Common.OPERATIONTYPE, OPERATION_TYPE);
        }

        if (paymentRequest.getValue(PaymentRequest.Keys.Common.VERSION) == null) {
            paymentRequest.putValue(PaymentRequest.Keys.Common.VERSION, "0.0.0");
        }

        // 対面フラグ
        if (paymentRequest.getValue(PaymentRequest.Keys.Secret.REAL_STORE) == null) {
            // paymentRequest.putValue(PaymentRequest.Keys.Secret.REAL_STORE, "0");
            paymentRequest.putValue(PaymentRequest.Keys.Secret.REAL_STORE, "1");
        }

        sb.append("PAYMENTTYPE=" + paymentRequest.getValue(PaymentRequest.Keys.Common.PAYMENTTYPE)
            + ", "
            + "PAYMENTMEANS="
            + paymentRequest.getValue(PaymentRequest.Keys.Common.PAYMENTMEANS)
            + ", "
            + "OPERATIONTYPE="
            + paymentRequest.getValue(PaymentRequest.Keys.Common.OPERATIONTYPE)
            + ", "
            + "VERSION="
            + paymentRequest.getValue(PaymentRequest.Keys.Common.VERSION)
            + ", ");

        // 入力データ作成
        for (int i = 0; i < EXCEL_テストデータ項目名.size(); i++) {

            PaymentRequest.Key key = null;
            String val = Excel.CELLS(sheetTestData, r, EXCEL_COL_テストデータ開始位置 + i);

            if ("AUTHBYPASSFLAG".equals(EXCEL_テストデータ項目名.get(i))) {

                key = PaymentRequest.Keys.Secret.CREDIT_AUTH_BYPASS;

            } else {

                String type = PAYMENT_TYPE + PAYMENT_WAYS;
                switch (type) {
                    case "0101":
                        key = PaymentRequest.Keys.Credit.map(EXCEL_テストデータ項目名.get(i));
                        break;
                    case "0103":
                        key = PaymentRequest.Keys.Credit.map(EXCEL_テストデータ項目名.get(i));
                        break;
                    case "0201":
                        key = PaymentRequest.Keys.Prepaid.map(EXCEL_テストデータ項目名.get(i));
                        break;
                    case "0301":
                        key = PaymentRequest.Keys.Point.map(EXCEL_テストデータ項目名.get(i));
                        break;
                    case "0302":
                        key = PaymentRequest.Keys.Point.map(EXCEL_テストデータ項目名.get(i));
                        break;
                    case "0000":
                        key = PaymentRequest.Keys.DealOut.map(EXCEL_テストデータ項目名.get(i));
                        break;

                }

            }

            if (NULL_VALUE.equals(val)) {
                val = null;
            }
            paymentRequest.putValue(key, val);
            // ログ用

            try {
                // ログ用

                sb.append(key.name() + "=" + val + ", ");
            } catch (Throwable t) {
                // System.out.println("sb:" + (sb == null));

                if (key == null) {
                    System.out.println("「テストデータ（インターフェイス）_入力チェック用」に書かれている項目がPaymetRequestのキーにありません。key:" + key);
                }

                throw t;
            }

        }

        //
        //
        // //TODO クレジット非対面のみ
        //
        // paymentRequest.putValue(PaymentRequest.Keys.Secret.CREDIT_AUTH_BYPASS,
        // "1");
        //

        // ログの改行

        writeln();

        return paymentRequest;
    }

    /**
     * テスト実行.
     *
     * @param paymentRequest 決済共通リクエスト
     * @throws ClassNotFoundException
     * @throws SecurityException
     * @throws NoSuchMethodException
     * @throws InvocationTargetException
     * @throws IllegalArgumentException
     * @throws IllegalAccessException
     * @throws InstantiationException
     */
    private PaymentResponse execテスト実行(PaymentRequest paymentRequest) throws PaymentException, InstantiationException, IllegalAccessException, IllegalArgumentException, InvocationTargetException, NoSuchMethodException, SecurityException, ClassNotFoundException {
        // 実装クラス

        PaymentResponse paymentResponse = null;
        DatabaseSessionImpl databaseSession = DatabaseSessionImpl.create();

        try {

            String sql = "";

            switch (mapkey) {
                case "与信・与信後売上予約":
                    sql = "update  tenant001.web_deal_tbl set operation_possible_flg = true , lock_flg = false ,error_count = 0 , web_deal_status_uid = 1, deal_operation_type_uid=2001,web_deal_result_status_uid=11 where order_no Like 'SET%';";
                    break;
                case "3-D登録確認":
                    sql = "update  tenant001.web_deal_tbl set operation_possible_flg = true , lock_flg = false ,error_count = 0 , web_deal_status_uid = 1, deal_operation_type_uid=2001,web_deal_result_status_uid=11 where order_no Like 'SET%';";
                    break;
                case "3-D認証結果確認":
                    sql = "update  tenant001.web_deal_tbl set operation_possible_flg = true , lock_flg = false ,error_count = 0 , web_deal_status_uid = 1, deal_operation_type_uid=2001,web_deal_result_status_uid=11 where order_no Like 'SET%';";
                    break;
                default:

            }

            if(!"".equals(sql)){
            Session session = databaseSession.getTenantSession(100000);
            Transaction tran = session.beginTransaction();
            SQLQuery query = session.createSQLQuery(sql);

            query.executeUpdate();
            session.flush();

            tran.commit();
            }
            PaymentLogic implClass = (PaymentLogic) Class.forName(IMPL_CLASSNAME).getConstructor(DatabaseSession.class).newInstance(databaseSession);

            paymentResponse = implClass.execute(paymentRequest);

        } finally {

            databaseSession.dispose();
        }

        return paymentResponse;
    }

    /**
     * 結果確認.
     *
     * @param paymentResponse 決済共通レスポンス
     * @param r テスト行
     * @param testId テストID
     */
    private void assert結果確認(PaymentResponse paymentResponse, int r, String testId) {

        if (!EXCEL_期待結果値.containsKey(testId)) {
            writeln("期待結果シートに該当のテストIDがありません。テストID:" + testId);
            sbSummary.append(testId + "\t" + "NG" + "\t！！！テスト仕様書の期待結果シートに該当のテストIDがありません。" + System.lineSeparator());
            return;
        }

        // エラー用リスト
        List<String> errorList = new ArrayList<>();

        // 決済共通リクエストのMap
        Map<PaymentResponse.Key, String> paymentResponseMap = null;
        String type = PAYMENT_TYPE + PAYMENT_WAYS;
        switch (type) {
            case "0101":
                paymentResponseMap = PaymentResponse.Keys.Credit.entry(paymentResponse);
                break;
            case "0103":
                paymentResponseMap = PaymentResponse.Keys.Credit.entry(paymentResponse);
                break;
            case "0201":
                paymentResponseMap = PaymentResponse.Keys.Prepaid.entry(paymentResponse);
                break;
            case "0301":
                paymentResponseMap = PaymentResponse.Keys.Point.entry(paymentResponse);
                break;
            case "0302":
                paymentResponseMap = PaymentResponse.Keys.Point.entry(paymentResponse);
                break;
            case "0000":
                paymentResponseMap = PaymentResponse.Keys.DealOut.entry(paymentResponse);
                break;

        }
/*
        // ログ用
        sb.append("決済共通レスポンス :");

        // 項目名・PaymentResponseのキーのMapの作成
        Map<String, PaymentResponse.Key> paymentResponseKeyMap = new HashMap<>();
        Set<Entry<PaymentResponse.Key, String>> set = paymentResponseMap.entrySet();
        for (Entry<PaymentResponse.Key, String> entry : set) {
            String key = entry.getKey().name();
            String value = entry.getValue();
            paymentResponseKeyMap.put(key, entry.getKey());

            // ログ用
            sb.append(key + "=" + value + ", ");
        }

        // ログの改行
        writeln();
*/
        // ログ用
        sb.append("決済共通レスポンス (キーマップ):");

        // 項目名・PaymentResponseのキーのMapの作成
        Map<String, PaymentResponse.Key> paymentResponseKeyMap = new HashMap<>();
        Set<Entry<PaymentResponse.Key, String>> set = paymentResponseMap.entrySet();
        for (Entry<PaymentResponse.Key, String> entry : set) {
            String key = entry.getKey().name();
            String value = entry.getValue();
            paymentResponseKeyMap.put(key, entry.getKey());

            // ログ用
            sb.append(key + "=" + value + ", ");
        }

        // ログの改行
        writeln();



        Map<String, String> expectedSheetMap = EXCEL_期待結果値.get(testId);

        // 項目数の確認は行わないように変更

        // // Excel期待結果シートのチェック 項目数が一致していない場合
        // if (EXCEL_期待結果項目名.size() != paymentResponseKeyMap.size()) {
        // errorList.add("Excelの期待結果とPaymentResponseの項目数が一致していません。");
        // }

        boolean judgeItem = false;
        String resultCode = null;
        String expectedResultCode = null;

        // Excel期待結果シート側の項目でループ
        for (String itemName : EXCEL_期待結果項目名) {

            // 項目名が一致していない
            if (!paymentResponseKeyMap.containsKey(itemName)) {

                // 期待結果シートの項目名が一致していない場合でも値が★の場合は、NGとしない。
                String expected2 = expectedSheetMap.get(itemName);
                if (expected2.startsWith(IGNORE_TEST_VALUE)) {
                    continue;
                }

                errorList.add("Excelの期待結果の項目(" + itemName + ")がPaymentResponseに存在しません。");
                continue;
            }

            // 値が一致していない
//          PaymentResponse.Key key = paymentResponseKeyMap.get(itemName);
//          String actual = paymentResponseMap.get(key);
            PaymentResponse.Key key = paymentResponseKeyMap.get(itemName);
          String actual = paymentResponse.getValue(key);
          String expected = expectedSheetMap.get(itemName);

            // ---------------------------------------------------------------------------------------------------
            // 結果項目の判定のみ
            // 期待結果とあっている。
            if (JUDGE_ITEM.equals(itemName)) {
                resultCode = actual;
                expectedResultCode = expected;

                // ★の場合
                if (expected.startsWith(IGNORE_TEST_VALUE)) {
                    judgeItem = true;
                }

                // 期待値とあっている
                if (StringUtils.equals(expected, StringUtils.defaultString(actual))) {
                    judgeItem = true;
                }

                // ☆で期待値と異なっている
                if (expected.startsWith(NOT_EQUAL_TEST_VALUE)) {
                    expected = expected.substring(1);
                    if (!StringUtils.equals(expected, StringUtils.defaultString(actual))) {
                        judgeItem = true;
                    }
                }
            }
            // ---------------------------------------------------------------------------------------------------

            if (expected.startsWith(IGNORE_TEST_VALUE)) {
                continue;
            }

            // NULL文字対応
            if (NULL_VALUE.equals(expected)) {
                expected = null;
            }

            // 期待結果の項目とあっていない
            if (!StringUtils.equals(expected, actual)) {

                // 期待結果の項目が☆から始まっている
                if (expected.startsWith(NOT_EQUAL_TEST_VALUE)) {
                    expected = expected.substring(1);

                    // 期待結果の項目が☆から始まっているのに値が一致している。
                    if (StringUtils.equals(expected, StringUtils.defaultString(actual))) {
                        String str = "☆の項目(" + itemName + ")の値が一致しています。";
                        str = StringUtils.rightPad(str, 50);
                        errorList.add(str + "" + "期待値:{" + expected + "} 実際:{" + actual + "}");
                    }

                    // ☆から始まっていない
                } else {
                    String str = "項目(" + itemName + ")の値が一致していません。";
                    str = StringUtils.rightPad(str, 50);
                    errorList.add(str + "" + "期待値:{" + expected + "} 実際:{" + actual + "}");
                }
            }

        }

        // 出力

        String judge = "";
        String message = "";

        judge = judgeItem ? "○" : "●";
        judge += "\t";
        judge += errorList.size() == 0 ? "" : "注";

        writeln("テスト結果         :" + judge);
        writeln("結果コード         :" + resultCode);

        if (judgeItem) {
            okcount++;
        } else {
            ngcount++;
        }

        if (errorList.size() != 0) {
            writeln("エラー内容         :");
            for (String error : errorList) {
                writeln("\t" + error);
            }
        }

        // ---------------------------------------------------------------------------------------------------
        // 結果項目の判定のみ
        // // 出力
        // PaymentResponse.Key judgeKey = paymentResponseKeyMap.get(JUDGE_ITEM);
        // String resultCode = paymentResponseMap.get(judgeKey);
        // String judge = "";
        // String message = "";
        // if (errorList.size() == 0) {
        // writeln("テスト結果         :OK");
        // judge = "OK";
        // okcount++;
        // } else {
        // writeln("テスト結果         :NG");
        // writeln("エラーコード       :" + resultCode);
        // writeln("エラー内容         :");
        // for (String error : errorList) {
        // writeln("\t" + error);
        // }
        // judge = "NG";
        // ngcount++;
        // }

        // 結果コードが返ってきているときはとりあえず出す。
        if (StringUtils.isNotEmpty(resultCode)) {
            message = "エラーコード：" + resultCode + " エラーメッセージが定義ファイルに定義されていません！！ ← {" + resultCode + "}が正常の結果コードの時は無視して下さい";
            LogMessageDetail log = getLogMessageDetail(resultCode);
            if (log != null) {
                message = log.getMessage();
            }
        }

        sbSummary.append(testId + "\t" + judge + "\t" + resultCode + "\t" + expectedResultCode + "\t" + message + System.lineSeparator());

    }

    private boolean is入力チェックテスト(String testId) {
        return true;
    }

    private void writeln() {
        sb.append(System.lineSeparator());
    }

    private void writeln(String str) {
        sb.append(str);
        sb.append(System.lineSeparator());
    }

    private void writeln(Throwable t) {
        // エラーのスタックトレースを表示
        StringWriter sw = new StringWriter();
        PrintWriter pw = new PrintWriter(sw);
        t.printStackTrace(pw);
        pw.flush();
        String str = sw.toString();
        sb.append(str);
        sb.append(System.lineSeparator());

    }

    private void flush(String str) throws IOException {
        File dir = new File(TEST_ROOT_PATH + "\\out");
        if (!dir.exists()) {
            dir.mkdir();

        }
        File result = new File(TEST_ROOT_PATH + "\\out\\result.txt");
        try (FileWriter fw = new FileWriter(result, isAppendFlush)) {
            fw.write(str);
            fw.flush();
        }

        isAppendFlush = true;
    }

    public void init初期処理_DB() throws Exception {

        try {

            String sql = "";

            switch (mapkey) {
                case "与信・与信後売上予約":
                    sql = "update  tenant001.web_deal_tbl set operation_possible_flg = true , lock_flg = false ,error_count = 0 , web_deal_status_uid = 1, deal_operation_type_uid=2001,web_deal_result_status_uid=11 where order_no Like 'SET%';";
                    break;
                case "3-D登録確認":
                    sql = "update  tenant001.web_deal_tbl set operation_possible_flg = true , lock_flg = false ,error_count = 0 , web_deal_status_uid = 1, deal_operation_type_uid=2001,web_deal_result_status_uid=11 where order_no Like 'SET%';";
                    break;
                case "3-D認証結果確認":
                    sql = "update  tenant001.web_deal_tbl set operation_possible_flg = true , lock_flg = false ,error_count = 0 , web_deal_status_uid = 1, deal_operation_type_uid=2001,web_deal_result_status_uid=11 where order_no Like 'SET%';";
                    break;
                default:
                    return;
            }

            DatabaseSession databaseSession = getDatabaseSession();

            Session session = databaseSession.getTenantSession(100000);
            Transaction tran = session.beginTransaction();
            SQLQuery query = session.createSQLQuery(sql);

            query.executeUpdate();
            session.flush();

            tran.commit();

        } catch (Throwable t) {
            t.printStackTrace();
        }
        // session.clear();
        // SessionDisposer.safeClose(session);

        //
        // Connection con = null;
        // Statement stmt = null;
        // try {
        //
        // con = connect();
        // stmt = con.createStatement();
        //
        // stmt.executeUpdate(sql);
        //
        //
        // // con.commit();
        //
        // } catch (Throwable e1) {
        // //con.rollback();
        // e1.printStackTrace();
        // fail(e1.getMessage());
        // return;
        // } finally{
        // if(stmt != null){
        // stmt.close();
        // stmt = null;
        // }
        // if(con != null){
        // con.close();
        // con = null;
        // }
        // }
    }

    public Connection connect() {

        String url = "jdbc:postgresql://localhost:5432/pssgw";

        try {
            Class.forName("org.postgresql.Driver");
            String userId = "postgres";
            String password = "postgres";

            return DriverManager.getConnection(url, userId, password);

        } catch (ClassNotFoundException e) {

            e.printStackTrace();
            throw new RuntimeException("driver load error.");

        } catch (SQLException e) {

            e.printStackTrace();
            throw new RuntimeException("connection open error.");
        }

    }

    // /**
    // * テスト用のデータベースコネクションを取得します。
    // *
    // * @return データベースコネクション
    // */
    // public static IDatabaseConnection getTestConnection(String schema) {
    // String driver = "org.postgresql.Driver";
    // String url = "jdbc:postgresql://localhost:5432/pssgw";
    // String userId = "postgres";
    // String password = "postgres";
    // // String schema = "common";
    //
    // JdbcDatabaseTester tester;
    //
    // IDatabaseConnection connection;
    // try {
    // tester = new JdbcDatabaseTester(driver, url, userId, password, schema);
    // connection = tester.getConnection();
    // } catch (Exception e) {
    // e.printStackTrace();
    // throw new RuntimeException(e);
    // }
    //
    // return connection;
    // }
    //
    // protected static void dbCleanUp(String path) throws Exception {
    // IDatabaseConnection connection = null;
    //
    // String dbpath =
    // "C:\\pleiades_PSS\\workspace\\test-project\\test\\java\\jp\\co\\dnp\\test\\pssgw\\payment\\inputcheck\\";
    //
    // System.out.println("テーブル初期化------------------------------------------------------------------------------------");
    //
    // try {
    //
    // connection = getTestConnection("tenant001");
    //
    // // うまくいかない
    // // for (String table : tables) {
    // // PreparedStatement ps =
    // // connection.getConnection().prepareStatement(
    // // "ALTER TABLE common." + table + " DISABLE TRIGGER ALL");
    // // ps.executeUpdate();
    // // }
    //
    // // データ削除
    // IDataSet csvDs = null;
    //
    // // csvのデータ削除
    //
    // csvDs = new CsvDataSet(new File(dbpath + "schema-tenant001\\"));
    //
    // for (String table : csvDs.getTableNames()) {
    // System.out.println("tenant001" + "." + table);
    // }
    //
    // DatabaseOperation.DELETE_ALL.execute(connection, csvDs);
    //
    // // csvのデータ追加
    // DatabaseOperation.REFRESH.execute(connection, csvDs);
    // } catch (Throwable t) {
    //
    // t.printStackTrace();
    //
    // } finally {
    // if (connection != null) {
    //
    // connection.close();
    // }
    // }
    //
    // }
}
